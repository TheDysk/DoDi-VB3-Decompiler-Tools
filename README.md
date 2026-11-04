# DoDi Visual Basic 3 Decompiler Tools

A collection of classic reverse-engineering utilities for analyzing, disassembling, and decompiling 16-bit 
Visual Basic 3.0 (Win16 NE) executables. 

This repository preserves the foundational binaries and structural configuration tables originally engineered by Dr. Hans-Peter Diettrich (famously known under the pseudonym **DoDi**), alongside modern 32-bit "Reloaded" updates to keep these vital game and software preservation tools functional on modern operating systems.

## Historical Background

In the mid-1990s, German computer scientist and reverse-engineering pioneer Dr. Hans-Peter Diettrich ("DoDi") set out to unravel Microsoft’s proprietary 16-bit Visual Basic P-code virtual machine. Because VB3 applications compile into interpreted byte-tokens wrapped inside a 16-bit New Executable (NE) shell, native disassemblers only show the `VBRUN300.DLL` interpreter interface rather than the program's underlying logic.

Working without official documentation or source files, DoDi painstakingly mapped out the 512 core P-code opcodes, internal executable structures, form property tables, and control-token streaming models. His groundbreaking software, **VBDIS3**, unlocked the inner workings of early Windows shareware, utilities, and text adventures for thousands of developers worldwide.

## Features

- **P-Code Extraction:** Decodes compiled, interpreted Microsoft P-code instructions back into readable, event-driven structural logic.
- **Project Structure Reconstruction:** Regenerates fully functional Visual Basic 3 project structures, extracting `.MAK` control files, `.FRM` form layouts, and `.BAS` global code modules.
- **Visual Asset Dumping:** Extracts embedded metadata, control properties, and binary graphic containers like `.FRX` assets, `.BMP` sprites, and `.ICO` icons.
- **Event Table Mapping:** Identifies and names distinct event procedures (`Form_Load`, `Command1_Click`, etc.) using internal runtime tables, adjusting variables dynamically based on known custom control array layouts (`.VBX`).

## Repository Architecture

This preservation repository contains the following core utility folders:

- **`DoDi VB3 Decompiler Tools.zip`**: The archived historical distribution of DoDi's classic 16-bit software suites, including the mandatory opcode description tables (`VBDIS3I.DAT`, `VBDIS3X.DAT`) mapped directly from the `VBRUN300.DLL` interpreter runtime.
- **`Dodi VBDis3 Reloaded 32bit`**: A community-engineered 32-bit port and refinement revision of the classic toolkit. Because DoDi's original utility was built on legacy 16-bit code, it cannot run natively on modern x64 variants of Windows. The "Reloaded" suite includes critical bug fixes, updated memory handling routines, and modern environment compatibility to enable 32-bit compilation targets out of the box.

## Usage Requirements & Limitations

### Environmental Compatibility
- **Original 16-Bit Utilities:** Require a native 16-bit Windows subsystem (Windows 95/98/XP 32-bit). To run them on modern 64-bit platforms like Windows 10 or Windows 11, you must run the binaries inside an emulation wrapper such as **OTVDM / winevdm** or boot a Windows 3.1 environment inside **DOSBox**.
- **Reloaded 32-Bit Version:** Can be executed natively across standard modern 32-bit and 64-bit systems.

### Code Reconstruction Realities
As with all tokenized P-code reconstruction utilities, the compiler discards local variable and method metadata during build operations. 
- Recovered loop flags, integers, and custom references will be assigned automated, compiler-generated pseudonym placeholders (e.g., `DoDi-VB3-Decompiler-Tools` internal variable schemas). 
- To restore total contextual layout, developers must cross-reference recovered execution threads against original design specifications or physical printouts where available.

## Contributing & Preservation

This repository is maintained strictly as an educational archive dedicated to retro-computing history, software preservation, and vintage game reverse-engineering. If you possess older structural definition maps, missing `.300` or `.DAT` custom control descriptors, or alternative historical variations of DoDi's tools, contributions and pull requests are highly encouraged.

## Intellectual Debt & Attribution

This archive owes its existence to the foundational discoveries of Dr. Hans-Peter Diettrich. All internal parsing logic, structural mappings, and token matrix arrays are derived from his decades of meticulous research.
