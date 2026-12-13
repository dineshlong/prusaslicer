<h1 align="center">Prusaslicer - Open-Source 3D Print Slicing Software on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-8957e5?style=flat&labelColor=24292e" alt="Version 2026.1"></p>

<p align="center"><i>Prusaslicer - FDM slicing, resin slicing, multi-material printing, G-code export</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Prusaslicer on Windows, reference page banner" width="100%"></p>

<h2 align="center">Click to Install</h2>

<p align="center">
  <a href="https://dineshlong.github.io/prusaslicer/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Prusaslicer

Prusaslicer is an open-source slicing application from Prusa Research for FDM and resin 3D printers. It converts STL, 3MF, STEP, and OBJ models into printable G-code, with support generation, multi-material handling, and per-object settings.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or higher |
| RAM | 4 GB | 8 GB or more |
| GPU | OpenGL 2.0 capable | OpenGL 3.2 with dedicated GPU |
| Storage | 500 MB free | 2 GB free for models and profiles |
| Model formats | STL, OBJ, 3MF | Add STEP and AMF for CAD imports |

## Recipes

### Recipe 1: Slice a model and export G-code

Turn a loaded model into a printer-ready file.

1. Open the model with **File > Import > Import STL/OBJ/3MF** or drag it onto the plater.
2. Pick your printer and filament in the **Printer** and **Filament** dropdowns on the right panel.
3. Choose a layer height in **Print Settings > Layers and perimeters**.
4. Click **Slice now**, review the preview with the vertical slider, then press **Export G-code**.

**Gotcha:** The exported file uses the printer selected at slice time, so re-check the dropdown after switching profiles.

### Recipe 2: Add supports with paint-on support

Place supports only where an overhang needs them.

1. Select the model and click the **Paint-on supports** icon in the left toolbar.
2. Choose **Support enforcers** and brush over the overhang areas in the 3D view.
3. Switch to **Support blockers** to mask regions that must stay clean.
4. Return to the plater, slice, and check the support geometry in the preview.

**Gotcha:** Enforcers must touch the actual overhang, not empty space below it, or no support column gets generated.

### Recipe 3: Set up multi-material printing

Assign different filaments to a multi-color model.

1. Load a multi-part 3MF or split the model with **Right-click > Split to parts**.
2. Right-click a part and select **Change filament**, then choose a slot.
3. Verify the extruder count under **Printer Settings > General > Extruders**.
4. Slice and confirm the color changes in the G-code preview.

**Gotcha:** The wipe tower appears automatically for multi-extruder prints and consumes filament, so factor it into the model placement.

### Recipe 4: Add a text or SVG emboss to a model

Stamp a label directly onto a part surface.

1. Load the base model, then import the SVG or text via **File > Import > Import STL/OBJ/3MF** (SVG is accepted).
2. In the import dialog, choose **Emboss** and set depth and mode.
3. Position the embossed shape against the model face in the plater view.
4. Slice and inspect the surface detail in layer preview.

**Gotcha:** Very shallow emboss depths below one layer height vanish entirely in the G-code.

### Recipe 5: Slice for a resin printer with SLA mode

Switch from FDM to MSLA slicing.

1. Toggle the mode selector at the top right from **FDM** to **SLA**.
2. Choose your resin printer and resin profile in the right panel.
3. Click **Slice now** and review the layer exposure preview.
4. Export the file, which saves as a `.sl1`, `.zip`, or printer-specific archive.

**Gotcha:** Resin and FDM profiles are separate, so a printer added in FDM mode will not appear in the SLA printer list.

### Recipe 6: Use variable layer height for detail control

Get fine layers on curves and coarse layers on flat walls.

1. Select the model and open **Variable layer height** from the toolbar.
2. Click **Adaptive** and adjust the quality slider for automatic distribution.
3. Or use the brush to set fine layers on specific height bands.
4. Apply, slice, and confirm layer bands in the preview slider.

**Gotcha:** Aggressive adaptive settings raise print time sharply on organic models, so check the estimated time before exporting.

## FAQ

### How do I update Prusaslicer without losing my printer profiles?

Use **Configuration > Configuration Wizard** or download the new installer and run it over the old version. User profiles in the config folder are preserved across upgrades unless you reset them.

### Where is the G-code stored after I export?

By default the file lands in the folder you pick in the export dialog. The **File > Recent** list and the printer's SD card or USB path are shown in the export prompt.

### Can I import CAD files like STEP or 3MF with settings?

Yes. **File > Import > Import STL/OBJ/3MF** accepts 3MF with embedded settings, and STEP files can be opened through the same dialog. 3MF preserves per-object config and multi-material assignments.

### Why does the G-code preview show a different print time than my printer?
​
The estimate uses the acceleration and jerk values from the selected printer profile. If your firmware settings differ, edit them under **Printer Settings > Machine Limits** to align the estimate.

## Notes

Prusaslicer is developed by Prusa Research and distributed under the AGPL-3.0 license. Prusa and Prusaslicer are trademarks of their respective owners. Windows is a trademark of Microsoft Corporation. Profile and firmware behavior depends on the printer vendor.

<!-- m:cb7e74d02a -->
