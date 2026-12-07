# Oroboro Studio Plugin Panel SDK

Design the **device panel** Oroboro Studio shows for your plugin: the card in its device
chain, with your knobs where you want them, and displays drawn from your parameters and your
plugin's sound: an envelope, a filter curve, an EQ's curve with a handle on each band, an
oscillator's or LFO's wave, a compressor's curve, an XY pad, a delay's echoes, a spectrum, a
scope, level meters.

Without a panel, Studio shows a plugin's parameters as a list and eight remote controls a
page. With one, your CLAP, VST3 or Audio Unit plugin looks at home in the chain, like Studio's
own devices.

A panel is a **data file** (`.oropanel`, JSON). Nothing in it runs, so it works on every
platform Studio does (Windows, macOS, Linux, iPad) and needs no review or signing. Studio draws
it with its own widgets: each knob automates, maps to a macro and learns MIDI like any knob of
Studio's, and follows the user's theme.

## Quick start

```bash
oropanel new "My Synth" com.me.mysynth       # a starter my-synth.oropanel
oropanel check my-synth.oropanel             # is it one Studio can draw?
oropanel install my-synth.oropanel           # into your panels folder
```

Then in Studio: **Settings > Extensions > Look again**, and add your plugin to a track.

`oropanel` is the SDK's command-line tool. Download the archive for your computer from the
[releases](https://github.com/OroboroModular/OroboroStudioPluginPanelSDK/releases) (Windows,
macOS or Linux; x86-64 or ARM64, the Mac's one for both), and put its `bin` folder on your
`PATH`. It reads a panel with Oroboro Studio's own code for the format, which is built into it,
so what it says is what Studio will do.

## A panel

```json
{
  "panel": 1,
  "name": "My Synth",
  "plugins": ["com.me.mysynth"],
  "rows": [
    { "groups": [
      { "title": "Filter", "items": [
        { "type": "filter", "cutoff": 12, "resonance": 13 },
        { "type": "knob", "param": 12, "label": "CUTOFF" },
        { "type": "knob", "param": 13, "label": "RESO" },
        { "type": "select", "param": "Filter Type", "options": ["LP", "HP", "BP"] }
      ]},
      { "title": "Amp", "items": [
        { "type": "envelope", "attack": 20, "decay": 21, "sustain": 22, "release": 23 },
        { "type": "switch", "param": 3, "label": "ON" }
      ]}
    ]}
  ]
}
```

- `plugins`: your plugin's CLAP id, its VST3 class id, its Audio Unit's
  `type:subtype:manufacturer` (`aumu:MySy:Acme`, the codes as in its `Info.plist`, case
  counting), or all of them (one panel serves every format).
- A widget names its parameter by the plugin's own **parameter id** (a number), or by its name.
- A parameter this version of your plugin doesn't have is left out; the rest still shows.

### Displays (format 2)

With `"panel": 2` a panel draws displays from your parameters and from your plugin's sound:

```json
"items": [
  { "type": "eq", "spectrum": "output", "bands": [
    { "shape": "lowcut", "freq": 1, "slope": 24 },
    { "freq": { "param": 11, "range": [20, 20000], "scale": "log" },
      "gain": { "param": 12, "range": [-18, 18] }, "q": 13 }
  ]},
  { "type": "wave", "shape": { "param": "Osc Wave", "options": ["sine", "saw", "pulse"] }, "width": "Pulse Width" },
  { "type": "transfer", "threshold": 30, "ratio": 31 },
  { "type": "spectrum" }, { "type": "scope" }, { "type": "meter" }
]
```

Their handles and drags turn your parameters as the knobs do, so automation, macros and MIDI
learn reach them too. A value read in a unit (a band's frequency in Hz) takes the parameter
alone, when its text says the unit ("1.2 kHz") or its range is in the unit; else give its
`range`.

The guide: [docs/panel-format.md](docs/panel-format.md).

## Examples

- [examples/](examples/): panels to start from. `example-synth.oropanel` and `two-rows.oropanel`
  use format 1's widgets; `example-eq.oropanel` and `example-wave-synth.oropanel` show format 2's
  displays.
- [OroboroStudioPluginPanels](https://github.com/OroboroModular/OroboroStudioPluginPanels):
  Oroboro's panels for Serum 2 and Zebra3, as published in the Community Library: real
  plugins' parameter ids, a filter curve with the plugin's sound behind it, an envelope, a
  meter and the synths' macros, each on a few short rows.

## What's inside

```
bin/oropanel                the command-line tool (in the release archives)
docs/                       the guides
examples/                   panels to start from
schema/oropanel.schema.json the format as a JSON Schema (for your editor)
```

## Shipping a panel

- **With your plugin's installer:** copy the file into the user's panels folder:
  - Windows: `%APPDATA%\Oroboro\Oroboro Studio\panels\`
  - macOS: `~/Library/Application Support/Oroboro/Oroboro Studio/panels/`
  - Linux: `~/.local/share/Oroboro/Oroboro Studio/panels/`
- **By hand:** users drop the file there themselves, or run `oropanel install`.
- **In an extension:** an Oroboro Studio extension's package can carry panels in its `panels/`
  folder (see OroboroStudioExtensionSDK).

When two panels name the same plugin, the user's own folder wins over panels that came with
Studio or with an extension.

## When a panel isn't enough

A panel lays out Studio's widgets and displays. For drawing of your own (a wavetable's frames,
a modulation matrix), write an extension with OroboroStudioExtensionSDK.

## Versions

The panel format is version 2 (`"panel": 2`): version 1's widgets, and the displays version 2
added. Write the lowest version your items need (`oropanel check` says when a file needs 2), so
an older Studio still reads it. Later versions only add widgets and fields, so a panel you write
today keeps working. Studio skips a panel made for a newer format and says so in Settings >
Extensions. See [CHANGELOG.md](CHANGELOG.md).

## Licence

The SDK's source files (the guide, the JSON Schema, the examples) are MIT: see
[LICENSE](LICENSE). The `oropanel` program in the release archives' `bin/` has a licence of its
own, `bin/LICENSE.txt`: it's free to use, including for panels for plugins you sell. It has
Oroboro Studio's own code for the panel format built in, whose source isn't published. The
panels you make are yours.
