# Session export file format (analyzer)

Self-contained spec of the JSON written by **Export session** in `index.html`, for tools and agents
that read these files without running the app. Source of truth: `exportSession` / `importSession`
in `js/state.js`, `pack` / `unpack` in `js/series.js`, `tAt` / `vAt` in `js/calibrate.js`.
(DPT pool files `{app: 'dpt-pool'}` are a different format, see `js/dpt/pool.js`.)

## Top level

```js
{
  app: 'scope-screenshot-analyzer',   // importers reject anything else
  version: 1 | 2,                      // 2 = at least one blob is packed (see below)
  exportedAt: '2026-11-07T12:34:56.000Z',
  docs: [ doc, ... ]                   // in strip order; no active doc / UI prefs are exported
}
```

All units are SI (s, V, A). One `doc` = one screenshot, one CSV recording or one merged view.

## Doc

| Field | Meaning |
|---|---|
| `id` | random id (re-generated on import, don't rely on it) |
| `name` | file name or user-given name |
| `kind` | `'image'` (screenshot) or `'series'` (CSV / merged view) |
| `blob` | data URL of the source file (see "Blobs"); `null` for merged views |
| `width, height` | image px; for series the **virtual image**: `width` = sample count `n`, `height` = 800 |
| `addedAt` | ms since epoch |
| `layoutId, layoutName` | detected scope layout (e.g. `'rtb2004'`), `null` = manual calibration |
| `calib` | pixel ↔ physical mapping, see below |
| `status` | `{ time: {tdiv, tCenter}, channels: {C1: {vdiv, zeroY}}, grid }`, each `'ok'`/`'warn'`/`'manual'` (auto-detection confidence) |
| `notes` | array of strings, detection / parsing notes |
| `raw` | raw OCR strings (screenshots), diagnostics only |
| `chNames` | optional `{ C1: 'Vout', ... }` user channel names |
| `axisCh` | series: channel whose scale labels the y axis |
| `cursors` | `{ x1, x2, sel, periods, probe }`, see below |
| `userNotes` | free text typed by the user (`''` if none) |
| `parts` | merged views only: `[{ name, blob, shift, map }]`, see below |

Fields may be missing or `null` in older files; treat them as optional.

### `calib`

```js
{
  grid:     { left, right, top, bottom, hdiv, vdiv },   // graticule in image px, hdiv/vdiv = number of divisions
  time:     { tdiv, tCenter },                           // s/div, time at the horizontal grid centre
  channels: { C1: { on, vdiv, unit, zeroY }, ... },      // scale per div, unit ('V', 'A', ...), y px of the 0 level
  persistence, persistChannel,                           // screenshot was in persistence (colour-graded) mode
  selected                                               // channel whose scale the axis shows
}
```

Conversions (image px → physical), identical for screenshots and series:

```
pxPerDivX = (right - left) / hdiv        pxPerDivY = (bottom - top) / vdiv
t(x)      = tCenter + (x - (left + right) / 2) / pxPerDivX * tdiv
v(ch, y)  = (channels[ch].zeroY - y) / pxPerDivY * channels[ch].vdiv
```

For series docs `calib.time` maps sample index → time exactly (`t(i) = t0 + i * dt` of the
series), while `channels[].vdiv / zeroY` are only the *display* scale, not needed to read samples.

### `cursors`

- `x1`, `x2`: cursor positions in **image px** (series: virtual sample index; may be fractional).
  Times are `t(x1)`, `t(x2)`; Δt = `t(x2) - t(x1)`. Always set (new docs get defaults at 40 % / 60 % of the grid).
- `sel`: `1` or `2`, keyboard target.
- `periods`: `null`, or multi-period mode `{ p0, x1 }`: `p0` = length of one reference period in image px
  (period = `p0 * pxPerDivX⁻¹ * tdiv`), `x1` = cursor-1 anchor in image px.
- `probe`: ids of the channels the cursors read (`['C1', 'C3']`); missing = app default.

Values at a cursor are **not stored**; recompute them from the samples (series) or, for screenshots,
the app re-extracts traces from the image pixels (`js/traces.js`), which an outside tool would have to redo.

## Blobs

Every `blob` (doc or part) is a data URL `data:<mime>;base64,<payload>`:

| MIME | Content |
|---|---|
| `image/png` (etc.) | the original screenshot file |
| `text/csv`, `text/plain`, ... or empty | the original CSV/TXT text (may be UTF-16 for LTspice exports) |
| `application/x-scope-series-f32` | packed samples, bit-exact float32 ("lossless" export) |
| `application/x-scope-series-q16` | packed samples, 16-bit quantised ("compact" export); max error per column in the header and in `doc.notes` |

The original CSV conventions: first column time, up to 4 more columns; headers like `C1 in V`,
`C3 in A` give names and units. Channels map to ids `C1..C4` in column order.

### Packed series

After base64-decoding, the payload is **gzip**. Decompressed layout:

```
bytes 0..3   'SSA1'
bytes 4..7   uint32 little-endian: header length H
bytes 8..8+H header JSON { enc: 'f32'|'q16', t0, dt, n, notes, cols: [{ id, name, unit, lo?, step?, err? }] }
then         per column (in header order), its n samples split into byte planes:
             all byte-0s, then all byte-1s, ... (4 planes for f32, 2 for q16)
```

Sample `i` is at time `t0 + i * dt`.
- `f32`: reassemble each sample's 4 bytes as a little-endian uint32 `x[i]`; the float32 bits are the
  running XOR `u[i] = x[0] ^ ... ^ x[i]`.
- `q16`: reassemble uint16 `d[i]`; `q[i] = (d[0] + ... + d[i]) mod 65536`; value = `lo + q[i] * step`.

Python reference:

```python
import base64, gzip, json, struct, numpy as np

def unpack(data_url):
    raw = gzip.decompress(base64.b64decode(data_url.split(',', 1)[1]))
    assert raw[:4] == b'SSA1'
    hl = struct.unpack('<I', raw[4:8])[0]
    h = json.loads(raw[8:8 + hl]); n = h['n']; off = 8 + hl
    k = 4 if h['enc'] == 'f32' else 2
    cols = {}
    for c in h['cols']:
        b = np.frombuffer(raw[off:off + k * n], np.uint8).reshape(k, n).T.copy(); off += k * n
        if k == 4:
            v = np.bitwise_xor.accumulate(b.view('<u4').ravel()).view('<f4')
        else:
            v = c['lo'] + np.cumsum(b.view('<u2').ravel(), dtype=np.uint16) * c['step']
        cols[c['id']] = dict(name=c['name'], unit=c['unit'], v=v)
    t = h['t0'] + np.arange(n) * h['dt']
    return t, cols
```

## Merged views

`kind: 'series'`, `blob: null`, `parts: [{ name, blob, shift, map }]`:
- `blob`: each recording's own file (CSV text or packed, as above).
- `shift`: time offset in s added to that recording's times; `parts[0]` is the reference (shift 0).
- `map`: `{ sourceColumnId: viewChannelId }`, e.g. `{ C1: 'C1', C3: 'C2' }`; unmapped columns are not shown.

The view's virtual sample grid spans all shifted parts at the finest `dt`:
`t0 = min(part t0 + shift)`, `dt = min(part dt)`, so `t(x) = t0 + x * dt` (equals the `calib.time`
formula). Cursor `x` is an index on this grid, not into any single part's samples; to read part
column `c` at cursor `x`, use index `(t(x) - (part.t0 + shift)) / part.dt` with linear interpolation.
