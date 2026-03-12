# AC3 Model Ripping Project — Session Log 1
*Date: 2026-03-12*

---

## Tools Used

- **PowerISO** — Opened and extracted the AC3 disc image, revealing root structure
- **HxD** — Hex editor used for manual inspection of ISO filesystem, SLUS executable, and raw binary headers
- **7-Zip** — Attempted ISO archive opening (unsuccessful, format not recognized)
- **QuickBMS** — Extracted contents of `ac3data.bin` using a community-sourced BMS script specific to Armored Core 3
- **Python 3** — Used via command line to dump hex headers from extracted `.dat` files in bulk
- **Command Line Interface (CLI)** — Used throughout for running QuickBMS, generating file listings, and executing Python scripts
- **Visual Studio Code** — Code editor used for script writing and file inspection
- **Claude (Anthropic)** — AI assistant used for real-time hex analysis, format identification, research, and workflow guidance throughout the session

---

## Methods & Findings

**Disc Structure**
The AC3 disc image contains standard PS2 system folders (IOP, DRIVER, ads, movie), the game executable `SLUS_204.35`, and a single large asset container `ac3data.bin` (approximately 710MB). All game assets are packed inside `ac3data.bin`.

**Archive Extraction**
A pre-existing QuickBMS script for AC3 was located via ZenHAX forums. The script uses a base offset of `0x10000` and sector-aligned offsets multiplied by `0x800`. Running it against `ac3data.bin` produced 2,884 files with extensions: `.dat`, `.sdb`, `.vap`, `.txt`, `.lzma`, and `.nfc`.

**File Classification**
A bulk header dump of all `.dat` files was generated using Python. Analysis of the first 32 bytes of each file identified two model-type signatures by their embedded ASCII tags: `MHD` and `OMD`. A total of 253 suspected model files were identified — 242 MHD type and 11 OMD type.

**Container Format**
Each `.dat` file is a self-contained package with a TOC at offset `0x00` listing named sub-blocks. Confirmed sub-block types found in MHD files: `MHD`, `OMD`, `TM2`, `MI2`, `OTH`, `OMP`, `TMP`, `MIP`, `OTP`. OMD files contain `omd`, `mix`, and `tmx` blocks. Textures (TIM2/TMX format) are bundled within the same file as geometry.

**Geometry Data**
The `OMD` sub-block contains raw IEEE 754 float vertex data. Vertex entries appear to be 16 bytes each — three floats for XYZ position plus a W component of 1.0. The value `0x43000000` (128.0f) appears as a scaling constant consistent with PS2 VU/VIF geometry conventions.
