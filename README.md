# Fusion 2.5 Asset Ripper

A browser-based experimental resource scanner for compiled Clickteam Fusion 2.5 and Multimedia Fusion 2 games.

**Made by ChatGPT.**

## Open it

Open [index.html](./index.html) in a modern browser such as Chrome or Edge. The app processes selected files locally in the browser. It uses [fflate](https://github.com/101arrowz/fflate) from jsDelivr for ZIP reading and writing, so an internet connection is needed to load that library.

## Features

- Load multiple EXE, DAT, MFA, ZIP, and BIN files.
- Scan for recognizable embedded PNG, JPEG, GIF, BMP, WAV, MP3, OGG, WebP, and MP4 data.
- Inspect recovered image, audio, and video resources.
- Download individual resources.
- Export recovered resources as a ZIP archive.
- No game files are uploaded to a server by this app.

## Test reference

**Test game: [MAHB Horror remake](https://github.com/CJTG999/fusion-2.5-asset-ripper)**

The MAHB game files were used as the project's initial investigation/test case. An earlier manual inspection of the associated `MAHB.dat` identified and recovered 31 MP4 video resources. That result demonstrates that recoverable media exists in the sample data; it does **not** mean this browser scanner has been fully validated against every MAHB resource or that it can reproduce the earlier extraction automatically.

## Important limitations

This is an experimental signature-based resource scanner, **not a complete Fusion decompiler**.

- Fusion's proprietary data structures and compression methods are not comprehensively implemented.
- Resources that are compressed, encrypted, fragmented, or stored in undocumented structures may not be detected.
- A detected file signature does not guarantee that every recovered file is complete or playable.
- The app does not reconstruct original MFA projects, event logic, object properties, or frame layouts.
- The scanner may miss valid resources and may occasionally identify false positives.
- Very large game files can use substantial browser memory.

Keep an untouched backup of the original game files. Only inspect files you have permission to analyze.

## Technology

- HTML, CSS, and vanilla JavaScript
- [fflate](https://github.com/101arrowz/fflate) for ZIP operations

## Credits

Created by **ChatGPT** for the `CJTG999/fusion-2.5-asset-ripper` project.
