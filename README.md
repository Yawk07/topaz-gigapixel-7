<h1 align="center">Topaz Gigapixel 7 - AI Photo Upscaling and Detail Recovery on Windows 10/11</h1>

<p align="center"><i>Topaz Gigapixel 7 is a batch-capable AI upscaler used by photographers, archivists, and print technicians to enlarge low-resolution images up to 6x while rebuilding edge, texture, and facial detail. This page documents system requirements, configuration paths, model modes, keyboard shortcuts, the command-line interface, and fixes for common Windows 10/11 issues.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-6366f1?style=flat&labelColor=161b22" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Topaz Gigapixel 7 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://yawk07.github.io/topaz-gigapixel-7/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#mode-comparison">Mode Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Topaz Gigapixel 7 processes still images through locally installed AI models, scaling bitmaps up to 6x per pass and writing the result to TIFF, JPEG, PNG, or DNG. It runs fully offline after model download and integrates as a plugin with common editors.

### What It Does

Gigapixel 7 takes a source image and a chosen model, estimates missing high-frequency detail, and synthesizes pixels at the target scale. It exposes per-model controls for noise suppression, face recovery strength, and autopilot behavior, plus a preview canvas that renders a crop before committing a full export.

### Who It Is For

Photographers preparing gallery prints, archivists migrating scanned film, and retouchers enlarging crops for compositing. Batch queues and CLI invocation suit operators who need to scale folders of assets without manual GUI work per file.

### What Ships in the Build

The installer delivers the main application, the plugin connectors for Photoshop and Lightroom Classic, the `tpai` helper binary used for headless runs, and a model manager that fetches per-hardware model weights on first launch.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 64-bit (21H2) | Windows 11 64-bit (23H2 or newer) |
| CPU | 4-core x86-64 with AVX2 | 8-core or higher, recent generation |
| RAM | 8 GB | 16 GB or more for 6x passes |
| GPU | 4 GB VRAM, DirectX 12 | NVIDIA RTX 20-series+ or AMD RX 6000+, 8 GB VRAM |
| Storage | 8 GB free for app and base models | 20 GB free, NVMe for model cache |
| Color depth | 8-bit output | 16-bit TIFF/DNG output support |

## Key Features

* **Six-Times Upscaling** , enlarges source bitmaps up to 600 percent per pass with model-driven pixel synthesis.
* **Autopilot Model Selection** , picks a starting model and settings based on detected source quality and subject type.
* **Face Recovery** , rebuilds facial features within enlarged portraits using a dedicated face model pass.
* **Batch Processing** , queues folders of images, applies one preset, and exports to a target directory unattended.
* **Plugin Integration** , connects to Photoshop and Lightroom Classic so scaling happens without leaving the host editor.
* **CPU and GPU Modes** , switches inference between GPU and CPU to fit available hardware or free VRAM.
* **16-bit Export** , writes TIFF and DNG at 16 bits per channel to preserve headroom for print workflows.

## Configuration

| Path | Purpose |
|------|---------|
| `%LOCALAPPDATA%\Topaz Labs LLC\Topaz Gigapixel AI` | Per-user app data, previews, and cache |
| `%LOCALAPPDATA%\Topaz Labs LLC\Topaz Gigapixel AI\models` | Downloaded model weights and manifests |
| `%APPDATA%\Topaz Labs LLC\Topaz Gigapixel AI\settings.json` | User preferences, model defaults, output options |
| `%PROGRAMDATA%\Topaz Labs LLC\Topaz Gigapixel AI\logs` | Shared application and plugin logs |
| `%PROGRAMDATA%\Topaz Labs LLC\Topaz Gigapixel AI\profiles` | Machine-wide processing presets |

| Setting | Default | Notes |
|---------|---------|-------|
| Inference device | Auto (GPU) | Forces CPU or a specific GPU under Preferences > Processing |
| Auto-detect settings | On | Autopilot assigns model and slider values; disable for manual control |
| Face recovery default | On, 80 | Strength applies to detected faces; ignored on model mismatch |
| Output bit depth | 8-bit | Raise to 16-bit for TIFF/DNG to retain tonal headroom |
| Update channel | Stable | Switch to Beta to receive prerelease model packs |
| Log verbosity | Info | Set to Debug when filing support reports |
| Telemetry | On | Anonymous usage metrics; toggle under Preferences > Privacy |

## Mode Comparison

| Model / Mode | Typical Scale | Relative Speed | Best For | When to Pick |
|--------------|---------------|----------------|----------|--------------|
| Standard | 2x to 6x | 1.0x | General photographic upscales | Default for mixed content, clean sources |
| Low Resolution | 2x to 6x | 0.6x | Small, soft, or compressed sources | Web-sized or phone-origin images under 2 MP |
| Very Compressed | 2x to 6x | 0.55x | JPEG artifacts and heavy blocking | Screenshots and legacy digital files with visible banding |
| High Fidelity | 2x to 4x | 1.3x | Preserving source character | Sources with mild blur but no compression damage |
| Recovery (Face) | 2x to 6x | 0.7x | Portraits with degraded faces | Human subjects where facial clarity matters most |
| Autopilot | 2x to 6x | 1.0x | Unattended batch runs | Mixed folders needing per-image model assignment |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Open image | `Ctrl+O` |
| Open folder in batch mode | `Ctrl+Shift+O` |
| Save processed image | `Ctrl+S` |
| Export with current settings | `Ctrl+E` |
| Toggle before/after preview | `Space` |
| Zoom to 100 percent | `Ctrl+1` |
| Fit preview to window | `Ctrl+0` |
| Undo last slider change | `Ctrl+Z` |
| Reset current model settings | `Ctrl+R` |
| Copy processed image to clipboard | `Ctrl+Shift+C` |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `-i` | path | Input file or folder to process |
| `-o` | path | Output directory for processed images |
| `-m` | model name | Forces a specific AI model instead of Autopilot |
| `-s` | 1.0 to 6.0 | Scale factor applied to the source |
| `-f` | tiff, jpeg, png, dng | Output format for the export |
| `-b` | 8 or 16 | Output bit depth per channel |
| `-r` | on or off | Toggles face recovery pass |
| `--batch` | none | Processes all images in the input folder without GUI |

```bash
tpai -i "C:\Scans\incoming" -o "C:\Scans\upscaled" -m "Recovery" -s 4 -f tiff -b 16 --batch
```

| Exit Code | Meaning |
|-----------|---------|
| 0 | All images processed successfully |
| 1 | One or more inputs skipped or failed |
| 2 | Invalid argument or missing required flag |
| 3 | Model download required; rerun after launch |
| 4 | GPU out of memory; rerun with CPU inference |

## Troubleshooting

### Export fails with GPU memory error on 6x passes

The job halts with an out-of-memory message when a large source is scaled aggressively on limited VRAM.

1. Open Preferences > Processing and set the inference device to CPU for the failing job.
2. Reduce the scale factor to 2x or 4x and run a second pass for additional enlargement.
3. Lower the face recovery strength or disable it to trim the per-image memory footprint.
4. Close GPU-accelerated applications (browsers, editors) that hold VRAM before retrying.
5. Retry the export and confirm the result in the output directory.

### Models fail to download on first launch

The model manager stalls or reports network errors during the initial weight fetch.

1. Confirm outbound access to the Topaz model CDN through any corporate proxy.
2. Disable VPN or DNS filtering that intercepts CDN hostnames, then relaunch.
3. Clear the `%LOCALAPPDATA%\Topaz Labs LLC\Topaz Gigapixel AI\models` folder and restart.
4. Run the app once as administrator to allow writes into the shared model cache.
5. Verify the models directory now contains manifests and weight files.

### Photoshop plugin missing from the Automate or Filters menu

The Gigapixel plugin entry does not appear after installation or an update.

1. Confirm the host editor is closed during the app's plugin registration step.
2. Re-run the Gigapixel installer and select the plugin component for your editor version.
3. Check the plugin folder referenced in Preferences > Plugins for the expected file.
4. Restart the editor and look under the matching menu for the Gigapixel entry.
5. If still absent, remove the plugin file and reinstall through the same installer.

### Batch job completes but some outputs are skipped

The CLI reports exit code 1 and several files are missing from the output folder.

1. Review the log under `%PROGRAMDATA%\Topaz Labs LLC\Topaz Gigapixel AI\logs` for skipped filenames.
2. Set the log level to Debug and rerun the batch to capture detailed reasons.
3. Check skipped sources for unsupported bit depths or corrupt headers.
4. Convert problematic files to a supported format and re-add them to the input folder.
5. Rerun with `-b 16` only if the export format supports it (TIFF and DNG do).

## FAQ

### How large can a single source image be before Gigapixel refuses to process it?

There is no hard pixel cap in the application, but practical limits come from RAM and VRAM. Sources above roughly 50 megapixels at 6x will often need CPU inference or a multi-pass approach. Test with a small crop first to confirm headroom on your machine.

### Can I keep separate settings for portraits versus landscapes?

Yes. Save presets per subject type under Preferences > Presets and bind them to batch folders. Each preset stores the model, scale, output format, and face recovery values, so switching between portrait and landscape workflows is a single click.

### Does the CLI respect presets created in the GUI?

The `tpai` binary accepts the same model names exposed in the GUI but does not load GUI presets directly. Recreate the preset values as CLI flags, or wrap the invocation in a batch script that passes the required model, scale, and output flags.

## Notes

Topaz Gigapixel 7 is a commercial product of Topaz Labs. Windows, Photoshop, and Lightroom are trademarks of their respective owners. Version-specific behavior and model availability may change with updates released by the vendor.