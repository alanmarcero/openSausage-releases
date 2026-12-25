# openSausage

A four-stage audio effect plugin that chains saturation, stereo reverb, rising pitch shift, and stereo width behind four coordinated global algorithms.

[Download latest release](https://github.com/alanmarcero/openSausage-releases/releases/latest) | [Install with OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest) | [All plugins](https://alanmarcero.com/plugins)

![openSausage](docs/screenshots/preview.png)

## Features

openSausage processes audio through four series modules (`Sausage` -> `Space` -> `Rise` -> `Width`), each with an independent bypass switch, followed by `Wet Trim` (-24.0 to +12.0 dB), optional ADAA `Soft Clip`, `Rack Mix` (0 to 100%), and `Master Bypass`.

- `Sausage`: 4x oversampled saturation (`Fatness`, `Color`), parallel `Saturation Mix`, stereo-linked `Dynamics` compression with gain-reduction readout, and `Saturation Focus` (`Neutral`, `Keep Low`, `Keep High`).
- `Space`: Stereo reverb with `Mix`, `Size`, and `Pre-Delay` (0.0 to 100 ms).
- `Rise`: Upward pitch shift up to +12.0 semitones with `Mix` and `Rise Length` (`Free` or tempo-synced `1`, `2`, `4`, `8`, or `16 Bars` sweeps; 120 BPM internal clock in standalone).
- `Width`: Mid-preserving stereo widener (`Width`, `Spread`) whose added side signal cancels on mono summing.

The global `Algorithm` selector switches processing across all four modules at once using a 20 ms dual-engine crossfade:

| Algorithm | Sausage | Space | Rise | Width |
| --- | --- | --- | --- | --- |
| `Classic` | Tanh saturation + compression | 8-line FDN reverb | WSOLA pitch shift | Paired stereo delays |
| `Velvet` | ADAA soft saturation | Dark 8-line FDN hall | WSOLA rise with long fades | Allpass decorrelation |
| `Punch` | ADAA hard-clip saturation | Tight 8-line FDN room | WSOLA rise with short fades | 250 Hz high-passed bass-safe width |
| `Prism` | ADAA sine wavefolder | Bright 8-line FDN hall | WSOLA rise with filtered cross-channel feedback | LFO-modulated stereo width |

Supports mono and stereo layouts with a fixed 174-sample latency. Includes 48 factory recipes across 7 genres (Uplifting, Rolling, Progressive, Psy, Tech, Bass & Breaks, and Classic), searchable user presets with favorites under `Documents/Alan Marcero/openSausage/Presets`, input/output meters, Undo/Redo, A/B compare (`Copy A to B`, `Copy B to A`), right-click `Lock Param`, right-click MIDI CC (0-127) mapping, and a resizable window.

## Screenshots

Classic algorithm with active saturation, space, rise, and width settings:

![openSausage Classic algorithm](docs/screenshots/openSausage-classic.png)

Velvet algorithm (Soft Saturation, Dark Hall, Smooth Rise, Diffuse Width):

![openSausage Velvet algorithm](docs/screenshots/openSausage-velvet.png)

Punch algorithm (Hard-Clip Saturation, Tight Room, Clean Rise, Bass-Safe Width):

![openSausage Punch algorithm](docs/screenshots/openSausage-punch.png)

Prism algorithm (Wavefold Saturation, Bright Hall, Feedback Rise, Moving Width):

![openSausage Prism algorithm](docs/screenshots/openSausage-prism.png)

Uplifting / Lift Off recipe in Prism mode with active metering and +10.2 st rise:

![openSausage Lift Off preset](docs/screenshots/openSausage-lift-off.png)

Bypassed section state showing per-module bypass indicators:

![openSausage bypassed modules](docs/screenshots/openSausage-bypassed.png)

## Installation

Install with [OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest) (recommended) to download and place plugin binaries automatically.

For manual installation on Windows x64, download `openSausage-Windows-x64.zip` from the [latest GitHub Release](https://github.com/alanmarcero/openSausage-releases/releases/latest), extract it, and copy the files you need:

- VST3 (`package/VST3/openSausage.vst3`): `C:\Program Files\Common Files\VST3`
- Standalone (`package/Standalone/openSausage.exe`): run from any folder

If macOS release archives are published later, standard plugin folders are `/Library/Audio/Plug-Ins/VST3` and `/Library/Audio/Plug-Ins/Components` (AU). Rescan plugins in your DAW after copying files.

## Platform status

All plugins in this collection are in beta, and features or parameters may change between releases. Prebuilt GitHub releases currently target Windows x64; macOS and Linux builds are not yet kept up to date. Source code is available at [alanmarcero/openSausage](https://github.com/alanmarcero/openSausage).

## License

GNU Affero General Public License v3.0 (AGPL-3.0). JUCE remains under its own license.
