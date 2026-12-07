# The panel format

A panel is a UTF-8 JSON file with the extension `.oropanel`.

## The file

| Field | | |
|---|---|---|
| `panel` | required | The format's version: `1`, or `2` for the displays it added (below) |
| `name` | required | The panel's name, shown in Settings |
| `author` | optional | Who made it |
| `plugins` | required | The plugins it is for (see below) |
| `width` | optional | Its width in points, 160 to 900. Left out: what its widest row needs |
| `rows` | required | 1 to 4 rows, top to bottom |

Unknown fields are an error, so a typo doesn't pass silently.

### `plugins`

Each entry is one plugin, as a project names it:

- a **CLAP** plugin: its id, such as `com.me.mysynth`;
- a **VST3** plugin: its class id, 32 hex digits, with or without dashes
  (`ABCDEF01-2345-6789-ABCD-EF0123456789`);
- an **Audio Unit** (version 2 or 3, on the Mac and the iPad): its component description,
  `type:subtype:manufacturer`, each a four-character code, as in the unit's `Info.plist`
  (`AudioComponents`): `aumu:MySy:Acme`. The type is `aumu` (an instrument), `aufx` (an
  effect), `aumf` (a music effect), `aumi` (a MIDI processor) or `augn` (a generator). A code
  that isn't four printable characters is written as 8 hex digits (`aufx:00010203:Acme`).

A CLAP id and a VST3 class id are compared without regard to case or dashes. An Audio Unit's
codes are compared **exactly**: case counts (`Acme` isn't `acme`), and a space in a code
(`Ab  `) is part of it.

List all three to serve every format, as long as their parameters have the same ids or names:

```json
"plugins": ["com.me.mysynth", "ABCDEF01-2345-6789-ABCD-EF0123456789", "aumu:MySy:Acme"]
```

An Audio Unit's parameters are known by their addresses (Studio's ids for them are the
addresses where those fit in 32 bits). If a format numbers its parameters differently, name
them by their names, or make a panel for each format.

Audio Units need no new format version: an older Studio passes them over.

## Layout

A card in Studio's device chain is about 150 to 200 points tall, and as wide as the panel asks.

- A **row** holds groups side by side. Rows share the height by their `weight` (1 when left out).
- A **group** holds items side by side, under an optional `title`.
- An **item** is one widget or display. Its width is `span` units; one unit is 76 points, the
  width of a knob with its name and value. Each kind has its own width when `span` is left out.

Rows stretch to the panel's width, up to one and a half times their natural size. If a row needs
more than the panel has, its items are squeezed, and `oropanel check` says so.

```json
{ "weight": 2, "groups": [ { "title": "Osc", "items": [ ... ] } ] }
```

Limits: 4 rows, 8 groups a row, 16 items a group.

## Parameters

A widget names its parameter with `"param"`:

- a **number**: the plugin's own parameter id (a CLAP parameter's `id`, a VST3 parameter's
  `ParamID`, an Audio Unit parameter's address). This is the stable way.
- a **string**: the parameter's name as the plugin gives it, without regard to case.

A parameter the plugin doesn't have (another version of it) leaves its place dimmed. If none of
a panel's parameters exist, Studio says so in the card instead of drawing it.

While the plugin isn't playing (audio off, or the plugin missing), the card says the panel shows
when it does.

### Values in a unit

The displays of format 2 read some parameters in a unit: an EQ band's frequency in Hz and its
gain in dB, a compressor's threshold in dB and its ratio, a delay's time in seconds. Such a
field takes the parameter alone (a number or a name), or an object saying what its knob's
travel means:

```json
"freq": { "param": 11, "range": [20, 20000], "scale": "log" }
```

| Field | | |
|---|---|---|
| `param` | required | The parameter, as above |
| `range` | optional | The value at the knob's lowest and highest, in the unit; reversed is fine |
| `scale` | optional | How the knob runs between them: `linear` (the default) or `log` (both ends above 0) |

With a `range`, Studio reads the knob's place over it, exactly, both ways. Without one it reads,
in this order:

1. the number in the value's text as the plugin writes it, when it says the unit: `1.2 kHz`,
   `440 Hz`, `-6.0 dB`, `350 ms`, `1.2 s`, `4:1`; a Q, a ratio as a bare number;
2. the plugin's own number, when its range is one the unit can have (a CLAP plugin's cutoff
   from 20 to 20000, a gain from -24 to +24; never 0 to 1);
3. the knob's place over the usual range: 20 Hz to 20 kHz (log), ±24 dB, a Q of 0.1 to 18 (log),
   a threshold of -60 to 0 dB, a ratio of 1 to 20 (log), a knee of 0 to 24 dB, a time of 1 ms
   to 2 s (log).

So give a `range` for a VST3, whose parameters run from 0 to 1, when its texts don't say the
unit. A **share** (a feedback, a pulse width, a morph, a phase, a level) is always the knob's
place, 0 to 1, or the `range` over it (`[0, 1.2]` for a feedback that goes to 120 %).

### Choices read from a parameter

An EQ band's shape, a cut's slope and a wave's shape are fixed in the file, or read from a
parameter: an object with the parameter and its `options` in the order of its values.

```json
"shape": "bell"
"shape": { "param": 10, "options": ["bell", "lowshelf", "highshelf", "notch"] }
```

A stepped parameter's first value is the first option; a continuous one is split evenly
between them.

## Items

Every item has `"type"`, and may have `"span"`.

| Type | Fields | Width | |
|---|---|---|---|
| `knob` | `param`, `label` | 1 | A knob with its name and value |
| `slider` | `param`, `label` | 2 | A sideways slider |
| `switch` | `param`, `label` | 1 | An on/off button, for a parameter with two values |
| `select` | `param`, `label`, `options` | 1.5 to 4 | One button a value, for a stepped parameter with few values |
| `label` | `text` | 2 | Words |
| `envelope` | `attack`, `decay`, `sustain`, `release` | 2.5 | The envelope's shape, drawn from those parameters |
| `filter` | `cutoff`, `resonance`, `shape` | 2.5 | A filter curve; drag it sideways for the cutoff, up and down for the resonance |
| `space` | | 1 | Nothing |

Format 2 (`"panel": 2`) adds:

| Type | Fields | Width | |
|---|---|---|---|
| `eq` | `bands`, `range`, `spectrum` | 4 | An EQ's curve, a handle on each band |
| `wave` | `shape`, `width`, `morph`, `morph_to`, `phase`, `level`, `cycles` | 2 | An oscillator's or LFO's wave |
| `transfer` | `threshold`, `ratio`, `knee`, `mode` | 2.5 | A compressor's, expander's or limiter's curve |
| `xy` | `x`, `y`, `label` | 2 | Two parameters on one pad |
| `delay` | `time`, `feedback` | 3 | A delay's echoes |
| `spectrum` | `source` | 3 | The plugin's sound as a spectrum, live |
| `scope` | `source`, `time` | 2.5 | The plugin's sound as a wave, live |
| `meter` | `source` | 0.5 (1 for both) | Level meters, live |

- `label` on a widget is its name on the panel. Left out, it is the parameter's own name.
- `select`'s `options` name its buttons. Left out, they are the plugin's own names for the
  values. A parameter with more than 12 values shows its first 12: use a knob for those.
- `envelope` needs at least one of its four parameters. The stages are drawn from where each
  parameter stands in its range, not in seconds: it shows the shape, not exact times.
- `filter`'s `shape` is `lowpass` (the default), `highpass` or `bandpass`. The curve is a
  two-pole response placed by the cutoff parameter's position in its range.

### `eq`

```json
{ "type": "eq", "range": 18, "spectrum": "output", "bands": [
  { "shape": "lowcut", "freq": 1, "slope": { "param": 2, "options": [12, 24, 48] } },
  { "shape": { "param": 10, "options": ["bell", "lowshelf", "highshelf"] },
    "freq": { "param": 11, "range": [20, 20000], "scale": "log" },
    "gain": { "param": 12, "range": [-18, 18] }, "q": 13, "on": 14 }
]}
```

- `bands`: 1 to 16, each with:
  - `shape`: `bell` (the default; also `peak`), `lowshelf`, `highshelf`, `lowcut` (or
    `highpass`), `highcut` (or `lowpass`), `notch`, `bandpass`, `off`; or read from a parameter;
  - `freq` (required, Hz), `gain` (dB: a bell's and a shelf's), `q` (0.707 when left out): values
    in a unit;
  - `slope`: a cut's, in dB an octave, 6 to 96 in sixes (12 when left out), or read from a
    parameter;
  - `on`: its on/off parameter (on when left out).
- `range`: the gain axis, ± that many dB, 1 to 48 (12 when left out).
- `spectrum`: the plugin's sound behind the curve: `output`, `input` or `both` (left out: none).

The curve is each band's response summed (an analog band of its shape: what it does, not the
plugin's exact maths). Drag a band's handle: its frequency sideways, its gain up and down (a
cut, a notch or a band pass stays on the 0 dB line). Alt + drag, the wheel or a pinch: its Q.
Double-click: its gain to 0 dB. Right-click: its shape, on or off, and each of its parameters'
automation, macro and MIDI learn.

### `wave`

```json
{ "type": "wave", "shape": { "param": "Osc Wave", "options": ["sine", "triangle", "saw", "pulse"] },
  "width": "Pulse Width", "morph": 5, "morph_to": "square", "cycles": 2 }
```

- `shape`: `sine`, `triangle`, `saw` (rising), `ramp` (falling), `square`, `pulse`, `random`
  (a sample and hold's steps; also `sh`, `s&h`), `noise`, `off`; or read from a parameter.
- `width`: a pulse's width, a triangle's peak (0.5 the middle); `morph`: from `shape` towards
  `morph_to` (the next of sine, triangle, saw, square, pulse when left out); `phase`: where the
  cycle starts; `level`: how tall it is. Each a share.
- `cycles`: how many cycles across, 0.25 to 8 (1 when left out).

Drag it: sideways its width (else its phase), up and down its morph (else its level). A click
steps a shape read from a parameter to its next option.

### `transfer`

```json
{ "type": "transfer", "threshold": 30, "ratio": 31, "knee": { "param": 32, "range": [0, 24] } }
```

- `threshold` (required, dB), `ratio` (4 when left out), `knee` (dB wide, 0 when left out):
  values in a unit.
- `mode`: `compress` (the default: above the threshold, by the ratio), `expand` (below it) or
  `limit` (nothing over it).

The level coming into the plugin rides the curve as a dot. Drag the handle at the knee
sideways for the threshold, the one at the curve's end up and down for the ratio.

### `xy`

```json
{ "type": "xy", "x": "Morph X", "y": "Morph Y", "label": "MORPH" }
```

`x` across and `y` up, each a parameter's whole range. Press or drag anywhere on the pad.

### `delay`

```json
{ "type": "delay", "time": { "param": 60, "range": [0.001, 2], "scale": "log" }, "feedback": 61 }
```

`time` (required, seconds) and `feedback` (a share). The echoes are drawn on a time axis, each
as loud as the feedback leaves it. Drag the handle on the second echo: sideways its time, up and
down the feedback (without a feedback, the handle is on the first, and moves sideways).

### `spectrum`, `scope`, `meter`

```json
{ "type": "spectrum", "source": "both" }
{ "type": "scope", "time": 20 }
{ "type": "meter", "source": "output" }
```

They show the plugin's sound as it plays: `source` is `output` (the default: the sound after the
plugin, as its chain carries it), `input` (the sound going into it) or `both` (a scope shows one).

- `spectrum`: 20 Hz to 20 kHz, 0 to -90 dB; the input faint, the output in the theme's accent.
- `scope`: the sound over `time` milliseconds (1 to 100; 20 when left out), held still where it
  rises through zero.
- `meter`: left and right, -60 to +6 dB, each with its peak held a moment.

Studio listens only while the panel shows, and costs the plugin nothing it can hear.

## What comes with every widget

Because Studio draws the panel with the card's own knobs, each widget has, without you doing
anything:

- automation and automation recording;
- macros and remote pages (right-click);
- MIDI learn (right-click);
- double-click to reset, Shift for fine moves;
- the plugin keeps the value, and Studio saves it with the plugin's state, as for any of its
  parameters;
- the user's theme and touch sizes on iPad;
- the full parameter list beside the panel, from the card's menu.

The displays' drags are the same parameters: what they move automates, maps and learns as the
knobs do (right-click a handle, a wave or the pad).

## Checking

```bash
oropanel check my.oropanel
```

reads the file as Studio does and prints what's wrong, or what you should look at (a row too
wide, an id that looks like none of a CLAP id, a VST3 class id and an Audio Unit's, an Audio
Unit of a type Studio doesn't host, a file of version 1 using format 2's displays).

`schema/oropanel.schema.json` describes the format for editors that check JSON as you type.

## Where Studio looks

In this order; the first panel naming a plugin wins:

1. the user's folder (`<data>/Oroboro/Oroboro Studio/panels/`);
2. `Panels/` beside Oroboro Studio's program;
3. the `panels/` folders of the extensions switched on.

Studio reads them when it starts and when Settings > Extensions > Look again is pressed.
Settings lists the panels found and names any file it couldn't read.
