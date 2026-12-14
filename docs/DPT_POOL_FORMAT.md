# DPT pool file format

Self-contained spec of the JSON written by **Export pool** in `dpt.html` (double-pulse-test sweep),
for tools and agents that read these files without running the page. Source of truth:
`exportJson` / `importJson`, `draft`, `param`, `shotCurrent`, `rows` in `js/dpt/pool.js`.
Example file: `samples/V2_DPT_Pool_30_10_Latest.json` (567 shots).
(Analyzer session files `{app: 'scope-screenshot-analyzer'}` are a different format: `docs/SESSION_FORMAT.md`.)

**The file holds raw data only.** No metrics (slew rate, overshoot, ringing, current, ...) are stored;
the page recomputes them from the CSV text on every load with `App.dpt.edges.analyze` (`js/dpt/edges.js`).

## Top level

```js
{
  app: 'dpt-pool',          // importers reject anything else
  version: 1,
  name: 'NOR45A24 Rg sweep',   // pool name shown at the top of the page; optional ('' or missing = unnamed)
  settings: { ringWindow: 5e-8, dvdtWindow: 2e-9 },   // analysis windows in s (see "Metrics")
  batches: [ batch, ... ],  // one per loaded folder
  shots:   [ shot, ... ]    // all shots of all folders
}
```

All numbers are SI (s, V, A, Ω, Hz).

## batch (one folder)

```js
{
  id: 'mvtgrt40lkflu0',
  name: 'NOR45A24',                       // folder name (user-editable)
  params: [ { key: 'VCC', text: '24V', value: 24, unit: 'V' }, ... ],
  roles: { sw: 'C1', cur: 'C3' },         // which channel is the switch node / the current probe
  added: 1793273552928                    // ms since epoch; folders are ordered by this
}
```

- `params`: the folder's test conditions (guessed from the folder name, edited by the user).
  `value` is the parsed number (SI, prefix applied: `'1M'` → `1000000`), or `null` when `text` is
  not numeric (e.g. a device name); then use `text`. `unit` may be `''`. Keys are free-form
  (`Rg`, `VCC`, `RLR`, ...) and may differ between folders; a folder can lack a key others have.
- `roles.cur` may be `''` (no current channel).

## shot (one capture)

```js
{
  id: 'mvtgrt40nju99p',
  batchId: 'mvtgrt40lkflu0',              // -> batch.id
  label: 'S01',                           // file name before "_C<n>"
  files: [ { name: 'S01_C1.CSV', text: 'in s,C1 in V\r\n-2.708E-07,-1.08887E+00\r\n...' },
           { name: 'S01_C3.CSV', text: 'in s,C3 in A\r\n...' } ],
  current: null,                          // user override of the shot current in A, else null
  hidden: false                           // user unticked it: excluded from plots / table
}
```

The page sorts shots by folder (`added`) and then naturally by `label` (`S2` < `S10`).

### Reading the channels

Each file is the scope's CSV export as text (line endings `\r\n` or `\n`):
- Line 1 is a header, e.g. `in s,C1 in V`: first column time, then values; `C3 in A` = channel C3 in amperes.
- Then rows `time,value[,value...]`, comma-separated, numbers in `1.234E-07` notation.
- Sampling is uniform: `dt` = difference of consecutive times, `t0` = first time (scope time base, trigger ≈ 0).

**Channel id:** if a file has one value column and its name matches `<label>[_- ]C<n>.<ext>` (also `CH<n>`),
the channel is `C<n>` whatever the header says. Otherwise ids come from the header (`C1 in V` → C1), or by
column position C1..C4. If two files yield the same id, the first wins.

The switch-node waveform of a shot is channel `batch.roles.sw`, the current waveform `batch.roles.cur`.

### Derived values the page shows (recompute them)

- **Shot current I** = `shot.current` if not null, else the plain mean of the whole current channel.
- **Row parameters** = `I`, `Folder` (= `batch.name`), plus each `batch.params` entry as `value` (or `text` if `value` is null).
- **Repeats**: shots with the same `label` in different folders whose parameters are all equal are repeat
  runs of one test point (the page can collapse them to mean ± σ or min–max).

## Metrics

Not in the file. Definitions (per switching edge; a double pulse gives `rise1`, `fall1`, `rise2`, ...)
are the table in `README.md`, section "DPT sweep", and the implementation is `analyze()` in
`js/dpt/edges.js`, using `settings.ringWindow` and `settings.dvdtWindow`. To match the page's numbers
exactly, port that function rather than writing a new edge detector; it smooths with 3 points, finds edges
relative to a robust noise estimate, and measures every edge between its own settled levels.

## Python reader

Tested on `samples/V2_DPT_Pool_30_10_Latest.json`.

```python
import json, re, numpy as np

SHOT_RE = re.compile(r'^(.*?)[_\- ]?(?:C|CH)([1-4])\.(csv|txt|tsv|dat)$', re.I)

def read_csv(text):
    lines = [l for l in text.splitlines() if l.strip()]
    head = [h.strip() for h in lines[0].split(',')]
    data = np.array([[float(x) for x in l.split(',')] for l in lines[1:]])
    t = data[:, 0]
    cols = []
    for k, h in enumerate(head[1:], 1):
        m = re.match(r'(\S+)\s+in\s+(\S+)', h)
        cols.append((m.group(1) if m else f'C{k}', m.group(2) if m else '', data[:, k]))
    return t[0], t[1] - t[0], cols

def load_pool(path):
    pool = json.load(open(path, encoding='utf-8'))
    batches = {b['id']: b for b in pool['batches']}
    shots = []
    for sh in pool['shots']:
        b = batches[sh['batchId']]
        ch = {}
        for f in sh['files']:
            t0, dt, cols = read_csv(f['text'])
            m = SHOT_RE.match(f['name'])
            for cid, unit, v in cols:
                cid = f'C{m.group(2)}' if m and len(cols) == 1 else cid
                ch.setdefault(cid, dict(t0=t0, dt=dt, unit=unit, v=v))
        sw, cur = ch.get(b['roles']['sw']), ch.get(b['roles']['cur'])
        I = sh['current'] if sh['current'] is not None else (cur['v'].mean() if cur else None)
        params = {p['key']: p['value'] if p['value'] is not None else p['text'] for p in b['params']}
        shots.append(dict(folder=b['name'], label=sh['label'], hidden=sh['hidden'],
                          I=I, params=params, sw=sw, cur=cur, channels=ch))
    return pool['settings'], shots
```
