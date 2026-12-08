# Changelog

## [Unreleased]

## [0.1.1] - 2026-12-08

- The macOS archive of `oropanel`: the build for Apple silicon and Intel Macs passes its check (it
  read the two in one order only), so the release has it beside the Windows and Linux ones.

## [0.1.0] - 2026-12-07

- The SDK is the **Oroboro Studio Plugin Panel SDK** now (`OroboroStudioPluginPanelSDK`; it was
  OroboroStudioPluginSDK): it makes plugin panels. Panels can be published in the Community
  Library at oroboro.space, where Oroboro Studio finds them by the plugins they name.
- `oropanel` comes built, in the release's archives for Windows, macOS and Linux, beside the
  SDK's files, with a licence of its own (`bin/LICENSE.txt`: free to use). It has Oroboro
  Studio's own code for the panel format built in, whose source isn't published; the SDK's
  source files stay MIT.

- Panel format 2: displays drawn from a plugin's parameters, `eq` (its bands' curves summed, a
  handle on each to drag), `wave` (an oscillator's or LFO's wave, its shape fixed or read from a
  parameter, with width, morph, phase and level), `transfer` (a compressor's, expander's or
  limiter's curve, with handles on its threshold and ratio), `xy` (two parameters on a pad) and
  `delay` (its echoes); and from the plugin's sound, live: `spectrum`, `scope` and `meter` (an
  `eq` can show the spectrum behind its curve). A value in a unit (Hz, dB, seconds) takes the
  parameter alone or with the `range` its knob runs over; a choice (a band's shape, a cut's
  slope, a wave) is fixed or read from a parameter with its `options`.
- `plugins` names Audio Units too: `type:subtype:manufacturer` as four-character codes
  (`aufx:Gain:Acme`), compared exactly, case and all. One file can name a plugin's CLAP, VST3 and
  Audio Unit.
- `oropanel check` says which format each plugin id is, what of the plugin's sound a panel shows,
  a malformed Audio Unit id or one of a type Studio doesn't host, and a version 1 file that uses
  format 2's displays. `oropanel new` writes the lowest version its items need.
- Two more examples: `example-eq.oropanel` (an EQ's curve with handles, the spectrum behind it,
  a scope and meters) and `example-wave-synth.oropanel` (a wave, a filter, an envelope, an LFO, an
  XY pad, a delay's echoes); the JSON Schema covers format 2.
- The first version: the panel format (version 1) with knobs, sliders, switches, selectors,
  labels, an envelope display and a filter curve; `oropanel` (new, check, install, where); two
  example panels; a JSON Schema of the format.
