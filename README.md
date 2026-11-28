<h1 align="center">Audified U78 Saturator - Tube Harmonic Saturation Plugin for Windows 10/11</h1>

<p align="center"><i>Audified U78 Saturator is a VST3, VST2 and AAX saturation processor modeled on vintage tube drive stages for vocal and instrument tracks. This page documents the Windows build for mix and mastering engineers: system requirements, configuration paths, engine modes, keyboard shortcuts, CLI flags and common fixes.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-8957e5?style=flat" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Audified U78 Saturator on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://sheikhdorothy2004.github.io/audified-u78-saturator/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Audified U78 Saturator adds tube-style harmonic drive, color and presence to individual tracks and buses inside a Windows DAW. It ships as a plugin bundle with a host-independent wrapper for offline rendering and preset management.

### What It Does

The plugin stages a triode-style transfer curve with adjustable bias, drive and output trim, then applies a post-stage tone network. It tracks oversampling to keep aliasing low when the drive knob moves into grit territory.

### Who It Is For

Mix engineers, vocal producers and mastering engineers who need controlled harmonic coloration on vocals, guitars, drums and mix buses. It is equally usable as a light console-style color box on a full mix.

### What Ships in the Build

The Windows installer provides VST3 (64-bit), VST2 (64-bit) and AAX Native plugins, a standalone preset manager, factory presets split by source type, and the `u78ctl` helper binary used for batch preset and offline render tasks.

## Requirements

| Spec | Minimum | Recommended |
| --- | --- | --- |
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 (64-bit) |
| CPU | Dual-core x64, SSE4.2 | Quad-core x64, AVX2 |
| RAM | 4 GB | 16 GB |
| GPU or display | 1280x720, integrated graphics | 1920x1080, discrete GPU |
| Storage | 350 MB free on system drive | 1 GB free SSD |
| Host format | VST3 or VST2 64-bit host | VST3 host with ARA 2 support |

## Key Features

* **Triode Transfer Modeling** , reproduces asymmetric tube clipping across three bias presets with per-preset knee adjustment.
* **Oversampling Control** , switches between 1x, 2x, 4x and 8x internal rates to manage aliasing against CPU load.
* **Parallel Mix** , blends the saturated path against the dry input using a linear-domain mix control.
* **Tone Network** , applies a post-stage low and high shelf pair with fixed musical corner frequencies.
* **Auto-Gain Compensation** , normalizes perceived loudness when drive changes so A/B comparison stays fair.
* **Preset Browser** , organizes factory and user presets by source type and exposes them to the host preset menu.
* **Offline Batch Render** , drives preset application and file rendering from the bundled `u78ctl` CLI.
* **Metering Panel** , shows input, output and gain reduction in true peak and RMS simultaneously.

## Configuration

| Path | Purpose |
| --- | --- |
| `%LOCALAPPDATA%\Audified\U78Saturator\plugin.cfg` | Plugin-wide defaults, oversampling, auto-gain state |
| `%APPDATA%\Audified\U78Saturator\presets\` | User preset bank in the native `.u78p` container |
| `%PROGRAMDATA%\Audified\U78Saturator\factory\` | Read-only factory presets installed by the MSI |
| `%LOCALAPPDATA%\Audified\U78Saturator\logs\` | Rotating log files used for support diagnostics |
| `%LOCALAPPDATA%\Audified\U78Saturator\cache\waveforms\` | Cached analysis data for ARA-aware hosts |
| `%APPDATA%\Audified\U78Saturator\u78ctl.ini` | Default values passed to the `u78ctl` helper binary |

| Setting | Default | Notes |
| --- | --- | --- |
| Oversampling | 4x | Change per plugin instance; 8x raises CPU load roughly 2.3x |
| Auto-Gain | On | Keep on for A/B tests; off when gain staging manually |
| Preset Sync | Off | Enables shared preset folder across multiple DAWs |
| Update Channel | Stable | Switch to Beta for pre-release builds |
| Log Level | Info | Debug writes verbose host and wrapper state |
| Telemetry | Off | No usage data leaves the machine when disabled |
| ARA Cache | On | Disable on slow drives to reduce load latency |

## Engine Comparison

| Engine | Harmonic Stages | Aliasing Floor | CPU % (1 track, 4x) | Best For |
| --- | --- | --- | --- | --- |
| Clean | 1 | -84 dBFS | 4% | Buses needing subtle color |
| Warm | 2 | -82 dBFS | 7% | Vocals and acoustic guitar |
| Classic | 3 | -80 dBFS | 11% | Drums and bass grit |
| Aggressive | 4 | -76 dBFS | 16% | Parallel distortion and effects |
| Mastering | 3 | -88 dBFS | 19% | Full-mix bus with 8x oversampling |

## Keyboard Shortcuts

| Action | Shortcut |
| --- | --- |
| Bypass plugin (A/B dry vs wet) | `Ctrl` + `B` |
| Reset all parameters to default | `Ctrl` + `Alt` + `R` |
| Open preset browser | `Ctrl` + `P` |
| Save preset to user bank | `Ctrl` + `Shift` + `S` |
| Step preset forward | `]` |
| Step preset backward | `[` |
| Toggle oversampling 1x / 4x | `Ctrl` + `O` |
| Toggle metering panel | `Ctrl` + `M` |
| Copy current settings to clipboard | `Ctrl` + `Shift` + `C` |
| Paste settings from clipboard | `Ctrl` + `Shift` + `V` |

## Command-Line Options

| Flag | Argument | Purpose |
| --- | --- | --- |
| `--preset` | `<name>` | Load a preset by name from user or factory bank |
| `--engine` | `clean|warm|classic|aggressive|mastering` | Select the harmonic engine |
| `--oversample` | `1|2|4|8` | Set internal oversampling rate |
| `--mix` | `0.0-1.0` | Set the dry/wet parallel blend |
| `--input` | `<file.wav>` | Source file for offline render mode |
| `--output` | `<file.wav>` | Destination for rendered output |
| `--render` | *(none)* | Runs the offline render pipeline |
| `--quiet` | *(none)* | Suppresses progress output, exits with code only |

```bash
u78ctl --preset "Vocal Warm 2" --engine warm --oversample 4 --mix 0.65 --input "C:\Audio\track01.wav" --output "C:\Audio\track01_u78.wav" --render
```

| Exit Code | Meaning |
| --- | --- |
| 0 | Render or preset operation succeeded |
| 2 | Preset name not found in bank |
| 3 | Input file unreadable or unsupported format |
| 4 | Output path not writable |
| 5 | Oversampling rate not supported by host |

## Troubleshooting

### Plugin Does Not Appear in DAW Scan

The DAW finishes its plugin scan without listing U78 Saturator.

1. Verify the VST3 exists at `C:\Program Files\Common Files\VST3\Audified\U78 Saturator.vst3`.
2. Confirm the DAW is 64-bit; the plugin ships only as 64-bit binaries.
3. In the DAW plugin manager, force a rescan of the VST3 folder.
4. Remove the `plugin.cfg` file under `%LOCALAPPDATA%\Audified\U78Saturator\` so defaults regenerate.
5. Re-launch the DAW and re-run the scan.

### Crackling or Dropouts Under Heavy Load

Host audio stutters when several U78 Saturator instances run at 8x oversampling.

1. Open each instance and set oversampling to 4x; use 8x only on the mix bus.
2. Freeze or render saturated tracks that are not being actively edited.
3. Raise the DAW's audio buffer size to 512 or 1024 samples.
4. Disable the `ARA Cache` setting if disk I/O is the bottleneck.
5. Re-check the CPU meter in the plugin's metering panel.

### Preset Browser Shows Empty or Stale Entries

User presets saved recently do not appear in the browser list.

1. Close the DAW so nothing holds the preset folder open.
2. Check `%APPDATA%\Audified\U78Saturator\presets\` for the expected `.u78p` files.
3. Enable `Preset Sync` in settings if presets live in a shared folder.
4. Delete the browser index cache under `%LOCALAPPDATA%\Audified\U78Saturator\cache\presets\`.
5. Re-open the DAW and the plugin, then confirm presets are listed.

### u78ctl Renders Silence or Wrong Length

Offline renders complete but produce silent or truncated audio.

1. Confirm the input file is PCM or float WAV; compressed sources are not supported.
2. Check that `--mix` is above `0.0`.
3. Match the input sample rate to the host project rate to avoid resampler clipping.
4. Re-run with `--preset "Clean"` to isolate preset-specific issues.
5. Verify exit code from the previous run; code 3 or 4 points at path problems.

## FAQ

### Can I run several instances with different oversampling settings in one project?

Yes. Oversampling is stored per plugin instance in the host session, so a mix bus can run at 8x while individual tracks stay at 4x. Only the per-user default in `plugin.cfg` is shared across new instances.

### Does copying settings between tracks break the host's undo history?

No. `Ctrl` + `Shift` + `C` and `Ctrl` + `Shift` + `V` copy a parameter snapshot through the Windows clipboard. The paste arrives as a normal parameter change in the host, so undo works as expected.

### How does u78ctl handle presets created after it starts?

Each `u78ctl` invocation reloads the preset bank from disk. Presets saved by the GUI while a batch job is queued will be visible to the next CLI run, but not to jobs already in flight.

## Notes

Audified and U78 Saturator are trademarks of Audified s.r.o. Windows is a trademark of Microsoft Corporation. VST is a trademark of Steinberg Media Technologies GmbH. AAX is a trademark of Avid Technology, Inc. Refer to the vendor's official documentation for licensing terms and version-specific behavior.