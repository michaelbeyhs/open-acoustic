# Licensing notice

open-acoustic uses two licenses, and some material in the repository is not covered by either.

## Code: PolyForm Noncommercial 1.0.0
All source code — the Remote, the touch views, the link and preset modules, the scripts and tools (`.html`, `.js`, `.css`, `.py`, `.cpp` …) — is licensed under the **PolyForm Noncommercial License 1.0.0** ([`LICENSE`](LICENSE)).

In short: you may use, change and share it for any noncommercial purpose, such as personal use, hobby projects, research, education, non-profits and government. Commercial use, such as selling it or building it into a paid product or service, needs a separate license: ask the copyright holder.

Required Notice: Copyright (c) 2026 michaelbeyhs (https://github.com/michaelbeyhs/open-acoustic)

## Documentation: CC BY-NC 4.0
The written documentation — everything in `docs/` except the firmware images listed below, plus the Markdown write-ups elsewhere in the repository (`README.md`, `TODO.md`, `tools/*.md`, `legacy/**/*.md`) — is licensed under **Creative Commons Attribution-NonCommercial 4.0 International** ([`docs/LICENSE`](docs/LICENSE)). You may share and adapt it with credit, for noncommercial purposes.

## Not covered: third-party material
The following belongs to its respective owners. It is included only for interoperability and research, and **neither license above applies to it**:

- **TC-Helicon firmware graphics and fonts**: the pictures in `tools/pa-images.js`, everything in `graphics/`, and the firmware images in `docs/img/` (`bitmaps-*`, `fonts-*`, `images-*-contact-sheet.png`). They were extracted from the Play Acoustic firmware and are TC-Helicon's (Music Tribe). Screenshots of the Remote and the views (`docs/img/pa-remote.jpg`, `docs/img/views-collage.jpg`) show some of these pictures.
- **Firmware text**: `data/strings-1.4.00-24bit.txt` and the `strings*.txt` files in `legacy/v1/`, which are strings extracted from the firmware.
- **`stock/oddeyez/manifest.json`**: the firmware manifest published by the oddeyez.se editor, kept as a record.

The parameter and menu tables (`data/`, `tools/pa-menus.js`) describe facts about how the stock firmware behaves. The code and the way they're organised are covered by the code license; no claim is made on the facts themselves.

No proprietary firmware binaries or disassembly are distributed in this repository.

## Trademarks
"Play Acoustic", "Play Electric" and "TC-Helicon" are trademarks of their respective owner, used here only to describe what the software works with. This is an unofficial community project, not affiliated with, endorsed or supported by TC-Helicon or Music Tribe.

## Contributing
Contributions are accepted on the terms in [`CONTRIBUTING.md`](CONTRIBUTING.md).
