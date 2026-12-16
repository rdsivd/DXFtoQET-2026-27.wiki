# DXF to QElectroTech Converter – GUI User Guide

**Author:** Ronny Desmedt  
**Repository:** https://github.com/rdsivd/DXFtoQET-2026-27  
**Audience:** Windows and Linux GUI users  
**Status:** Development-version guide. Some project conversion features are experimental.

> **Version:** Check the title bar or **Help → About** for the installed version. It is read from `dxfqet/__init__.py`. This guide covers features developed up to v0.56.0; availability depends on the updates actually installed.

## 1. Purpose

The application converts AutoCAD DXF drawings into **QElectroTech elements (`.elmt`)**. It also includes an experimental mode for converting DXF drawings with frames and title blocks into **QElectroTech projects (`.qet`)**.

Features include batch processing, nested AutoCAD blocks, geometry optimization, HATCH outlines, attribute information, previews and QET collections.

**Important:** Always inspect generated elements and projects in QElectroTech. The internal preview does not replace the QET Element Editor.

## 2. Starting the application

### From Python source

Open the project folder in Visual Studio Code and run in PowerShell:

```powershell
cd "C:\Users\Ronny.Desmedt\OneDrive\DXF_QET_Converter"
.\.venv\Scripts\python.exe run.py
```

### From a Windows build

Launch `DXF_QET_Converter.exe` from the distribution folder. For a **OneDir** build, keep the `_internal` folder alongside the executable.

## 3. GUI overview

| Section | Purpose |
|---|---|
| **Source files** | Select DXF files and ZIP sources for `.elmt` conversion. |
| **Source DXF projectfiles** | Add project DXFs, analyze drawing frames and generate `.qet` projects. |
| **Conversion settings** | Configure output folder, scale, overwrite behavior and other options. |
| **Results** | Inspect conversion results and generated QET elements. |
| **Generated QET element** | Preview a converted `.elmt` file. |
| **Collection element** | Preview elements from QET collections. |
| **QET project viewer** | Open a QET project and switch between folios. |
| **Process log** | Follow progress, warnings and errors. |

Tab order may differ between versions.

<img width="1257" height="868" alt="image" src="https://github.com/user-attachments/assets/83faad11-ed02-46ff-b8c5-0e261a7503b9" />


## 4. Adding DXF sources

1. Open **Source files**.
2. Select **Add files** for individual DXFs or **Add folder** for a directory.
3. Enable **Include subfolders** to scan nested directories.
4. Enable **Include DXF files in ZIP archives** to process DXFs stored inside ZIP files.
5. Review the source tree. The folder path appears once, with DXF files underneath.

<img width="1255" height="866" alt="image" src="https://github.com/user-attachments/assets/fafd4c05-0f11-47a5-a0d7-82c9a8fb8788" />


### Selecting files

- **DXF checkbox:** include or exclude one file.
- **Folder checkbox:** select or deselect all DXF files beneath the folder.
- **Selection counter:** shows total and selected files.
- **Remove selected:** removes entries from the list, not from disk.
- **Clear DXF list:** clears all listed sources.

### Opening a DXF in AutoCAD or another CAD application

- **Single-click:** display the internal DXF preview.
- **Double-click:** open the DXF in the configured external CAD application.
- Under **Conversion settings → DXF application**, browse for an executable such as `acad.exe`. Leaving the field empty uses the operating system's default DXF file association.

## 5. Conversion settings

<img width="1262" height="871" alt="image" src="https://github.com/user-attachments/assets/c18e91bf-4330-466c-a8e9-3ad6b08f0b63" />


### Output directory

Choose a destination with **Browse**. Use **Open output folder** to open it in File Explorer.

### Scale

The agreed conversion ratio for drawing geometry is:

**1 AutoCAD unit = 2 QET drawing units.**

Set **Scale = 2.0000**, unless you deliberately need another factor. Original AutoCAD INSERT scale factors are also respected. **QET title blocks** use a separate grid with fixed and relative column widths; do not multiply those percentages by the element scale.

### Overwrite existing

- **Off:** existing output files are not replaced.
- **On:** existing output files may be overwritten. Back up manually edited QET files first.

Use **Save settings** to retain your configuration and **Cancel changes** to restore previously loaded settings.

## 6. Converting DXF to QET elements (`.elmt`)

1. Add DXF sources under **Source files**.
2. Check the required files or folders.
3. Verify the output directory and **acad 1 mm = qet 2px **.
4. Enable **Overwrite existing** if appropriate.
5. Start batch conversion.
6. Review **Process log** and **Results**.
7. Open the generated element in the **QET Element Editor** to verify its appearance.

<img width="1257" height="866" alt="image" src="https://github.com/user-attachments/assets/8c548f4a-144c-4ba1-8aa4-eee2753da88d" />

### View QET collection

<img width="1271" height="872" alt="image" src="https://github.com/user-attachments/assets/9b3db4cd-30f8-460f-8c93-932e18253f0c" />


### Geometry and text

- Nested INSERTs are processed using the existing block transformations.
- Connected line segments may be merged during geometry optimization.
- Depending on the installed version, HATCH entities may be exported as outlines without fill.
- Text rotation and alignment are processed separately. QET should recognize **Left / Center / Right** and **Top / Middle / Bottom** alignment.

### AutoCAD attributes

`ATTRIB` values are mapped to QET information fields. Unsupported characters in attribute names are normalized when needed, for example `PHYSICAL_ADD.` becomes `physical_add`. Custom fields are registered in native QET `elementInformations` and `customInformations` XML sections.

<img width="1266" height="872" alt="image" src="https://github.com/user-attachments/assets/7fa0e30a-ad41-4c39-bdfd-91cbcb4160b9" />

<img width="728" height="660" alt="image" src="https://github.com/user-attachments/assets/3fd19d20-0173-4f1a-9d1a-307431e67ca9" />


## 7. Source DXF projectfiles: converting DXF to `.qet`

<img width="1260" height="868" alt="image" src="https://github.com/user-attachments/assets/f8417e2d-4bc0-4fac-84c1-c90cb10e1a24" />


> **Experimental:** Project conversion does not yet reproduce every original AutoCAD/EPLAN drawing perfectly. Verify folio layout, symbol positions and missing geometry.

1. Open **Source DXF projectfiles**.
2. Select **Add DXF project files**.
3. Enter **Frame block names**, initially `EPLFRAME`. Separate multiple names with commas.
4. Select **Analyze frames and layers**.
5. Inspect the process log and the JSON analysis report in the output folder.
6. Select **Convert to QET projects**.
7. Open the generated `.qet` file with **Open QET project** or directly in QElectroTech.

### Frames, title blocks and folios

- Each recognized drawing frame can produce a separate QET folio.
- The frame is used to build a native QET **title block template**, not an electrical symbol.
- The title block grid uses fixed widths (`px`) and relative widths (`r25%`, etc.).
- The QET drawing area has its origin at the upper-left corner `(0,0)`.
- The project converter reuses existing DXF → ELMT functionality for blocks and symbols.

### Known limitations

- Original AutoCAD title-block cell geometry may not be reproduced exactly.
- Standalone DXF lines, text and dimensions may be missing from project output.
- Assigning symbols to frames in multi-frame DXFs has not been fully validated.
- Native QET 0.200 layer serialization is not fully implemented, although AutoCAD layers are inventoried during analysis.

## 8. Previews and collections

- **DXF source:** inspect the original drawing geometry.
- **Generated QET element:** inspect the output before opening it in QET.
- **Collection element:** browse elements in User and Company collections.
- **QET project viewer:** open a `.qet` project, select folios and use zoom/pan controls.
- **Element properties:** inspect and edit supported type and information fields of selected `.elmt` files. Saving modifies the file; keep a backup when necessary.

## 9. Process log

| Button | Action |
|---|---|
| **Save log** | Save log messages to a file. |
| **Clear log** | Clear the visible log. |
| **Copy log** | Copy log messages to the clipboard. |

The three buttons appear side by side.

### Message types

- `[OK]`: conversion completed.
- `[WARNING]`: output created, but a limitation or discrepancy was detected.
- `[ERROR]`: conversion failed for that file.
- `[SKIPPED]`: file was skipped, for example because output already exists.
- `[INFO]`: supplementary details such as imported attributes.

For **No supported geometry**, check Modelspace, Paperspace and block definitions. For **Unexpected geometry tag**, check the QET XML validator and converter version.

## 10. Help and application information

Open **Help → About DXF to QET Converter** to see:

- Application purpose and installed version.
- Author: **Ronny Desmedt**.
- GitHub repository: https://github.com/rdsivd/DXFtoQET-2026-27
- Application icon.
- **Create desktop shortcut**, which creates a Windows desktop shortcut.

## 11. Troubleshooting

| Issue | Check or remedy |
|---|---|
| DXF files not listed | Check folder, subfolder and ZIP options, and file extension. |
| File not converted | Check its checkbox and **Overwrite existing**. |
| Text misplaced | Compare CAD anchor, INSERT/basepoint and QET hotspot. Do not change verified rotations without evidence. |
| Element too large or small | Check **Scale = 2.0000** and INSERT scale factors. |
| Incomplete QET project | Review frame analysis, symbol counts, warnings and project viewer. |
| EXE does not launch | Test `python run.py`; check PyInstaller resources and Qt dependencies. |
| Project missing from GitHub | Check `git status`, commit and push to `origin/main`. |

## 12. Safe operation

- Prefer DXF and ZIP inputs from trusted sources.
- Verify that the installed security update enforces the expected input limits.
- Do not publish confidential customer drawings, credentials, `.venv` or personal settings in a public GitHub repository.
- Exclude `archief/`, `build/`, `dist/` and local settings using `.gitignore`.
- Back up the project before updates or overwriting QET collection elements.

## 13. Versioning and development

The central version number is defined in:

```python
# dxfqet/__init__.py
__version__ = "0.56.0"  # Example; check the installed version
```

The title bar and About dialog use this value. Rebuild the Windows EXE to distribute an updated application version.

---

**Project:** [DXFtoQET-2026-27](https://github.com/rdsivd/DXFtoQET-2026-27)  
**Author:** Ronny Desmedt  
**Documentation status:** GUI user guide; project conversion is under development.
