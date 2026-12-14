# Third-party notices

PDFOSC itself is licensed under the [ISC License](LICENSE). Copyright ChiliBytes.

The files named here are the license texts published by the projects that
wrote them. `scripts/stage-licenses.sh` copies that set next to the app.
`scripts/shipped-licenses.sh` is the list.

## Pdfium

- **Component:** `libpdfium` / `pdfium.dll`, loaded at runtime (on Windows the DLL is embedded in `pdfosc.exe`)
- **Copyright:** Copyright 2014 The PDFium Authors. The same file also carries the Apache License 2.0.
- **License:** [PDFIUM-LICENSE.txt](licenses/PDFIUM-LICENSE.txt), the `LICENSE` file published at [pdfium.googlesource.com/pdfium](https://pdfium.googlesource.com/pdfium/+/refs/heads/main/LICENSE)
- BSD-3-Clause for the PDFium Authors, then Apache-2.0
- **Binaries we ship:** the Pdfium builds of [bblanchon/pdfium-binaries](https://github.com/bblanchon/pdfium-binaries) release `chromium/7749`: `assets/pdfium.dll` (embedded in the Windows exe), `assets/libpdfium.dylib` and `assets/libpdfium-x86_64.dylib` (macOS app), and `assets/libpdfium.so` (next to `pdfosc` in the Linux tarball `PDFOSC-linux-x64.tar.gz`).
- **Packaging license:** [PDFIUM-BINARIES-LICENSE.txt](licenses/PDFIUM-BINARIES-LICENSE.txt). It starts with the package `LICENSE`, the MIT license of Benoit Blanchon (Copyright 2014-2025). It then carries the texts from the package's `licenses/` folder for the libraries compiled into Pdfium: abseil, AGG, fast_float, FreeType, ICU, lcms, libjpeg-turbo, OpenJPEG, libpng, libtiff, LLVM libc, simdutf, zlib, and Pdfium itself.

## pdfium-render

- **Crate:** [pdfium-render](https://crates.io/crates/pdfium-render) 0.8.37
- **License:** MIT OR Apache-2.0. The texts are [MIT.txt](licenses/MIT.txt) and [Apache-2.0.txt](licenses/Apache-2.0.txt).

## Ubuntu fonts

- **Files:** `assets/fonts/Ubuntu-Medium.ttf` and `assets/fonts/Ubuntu-Bold.ttf`, version 0.83. egui also embeds Ubuntu Light.
- **Copyright:** Copyright 2010, 2011 Canonical Ltd.
- **License:** Ubuntu Font Licence Version 1.0, the text that ships with the fonts: [assets/fonts/LICENCE.txt](assets/fonts/LICENCE.txt). Current licence: [canonical.com/legal/font-licence](https://canonical.com/legal/font-licence).

## Fonts embedded by egui 0.37

- **Hack** (regular): [Hack-LICENSE.md](licenses/Hack-LICENSE.md), the license file of [source-foundry/Hack](https://github.com/source-foundry/Hack/blob/master/LICENSE.md). MIT, Copyright 2018 Source Foundry Authors. It includes the Bitstream Vera license, Copyright 2003 Bitstream, Inc., and the note that the DejaVu work was committed to the public domain.
- **Ubuntu Light:** under the Ubuntu Font Licence, see "Ubuntu fonts" above.
- **`egui-icons.ttf`:** a subset of [emoji-icon-font](https://github.com/jslegers/emoji-icon-font) with five logo glyphs. MIT, Copyright (c) 2014 John Slegers. Text: [MIT.txt](licenses/MIT.txt).

## Rust crates

Most crates are MIT, Apache-2.0, or MIT OR Apache-2.0. PDFOSC uses those under MIT or Apache-2.0. The texts are [MIT.txt](licenses/MIT.txt) ([Open Source Initiative](https://opensource.org/license/mit)) and [Apache-2.0.txt](licenses/Apache-2.0.txt) ([apache.org/licenses/LICENSE-2.0](https://www.apache.org/licenses/LICENSE-2.0.txt), Version 2.0, January 2004).

`r-efi` is MIT OR Apache-2.0 OR LGPL-2.1-or-later. The binary uses MIT or Apache-2.0.

`self_cell` is Apache-2.0 OR GPL-2.0-only. The binary uses it under Apache-2.0. `rustls` is Apache-2.0 OR ISC OR MIT and is used under MIT or Apache-2.0. Crates that offer Zlib, Unlicense, BSD or 0BSD as an alternative are used under MIT or Apache-2.0.

These crates use another current license. The text in `licenses/` is the one published by that license’s steward.

| Component | Copyright | License file |
| --- | --- | --- |
| `tiny-skia`, `tiny-skia-path` | Copyright (c) 2011 Google Inc. All rights reserved. Copyright (c) 2020 Yevhenii Reizner All rights reserved. | [BSD-3-Clause.txt](licenses/BSD-3-Clause.txt) |
| `subtle` | Copyright (c) 2016-2017 Isis Agora Lovecruft, Henry de Valence. All rights reserved. Copyright (c) 2016-2024 Isis Agora Lovecruft. All rights reserved. | [BSD-3-Clause.txt](licenses/BSD-3-Clause.txt) |
| `arrayref` | Copyright (c) 2015 David Roundy \<roundyd@physics.oregonstate.edu\> All rights reserved. | [BSD-2-Clause.txt](licenses/BSD-2-Clause.txt) |
| `clipboard-win`, `error-code` (Douman) | Boost Software License 1.0, 17 August 2003 | [BSL-1.0.txt](licenses/BSL-1.0.txt) ([boost.org](https://www.boost.org/LICENSE_1_0.txt)) |
| ICU4X data used by the UI (`icu_normalizer` and the crates it pulls), and `unicode-ident` and `unicode-properties` (the Unicode data part, with MIT OR Apache-2.0 for the code) | Copyright © 1991-2026 Unicode, Inc. | [Unicode-3.0.txt](licenses/Unicode-3.0.txt) ([unicode.org/license.txt](https://www.unicode.org/license.txt)) |
| `option-ext` 0.2.0 | Simon Ochsenreither. Source: [github.com/soc/option-ext](https://github.com/soc/option-ext) and [crates.io/crates/option-ext/0.2.0](https://crates.io/crates/option-ext/0.2.0) | [MPL-2.0.txt](licenses/MPL-2.0.txt) ([mozilla.org](https://www.mozilla.org/media/MPL/2.0/index.txt)) |
| `webpki-roots` (CA data used by `ureq`) | Community Data License Agreement, Permissive, Version 2.0 | [CDLA-Permissive-2.0.txt](licenses/CDLA-Permissive-2.0.txt) |
| `foldhash` | Copyright (c) 2024 Orson Peters | [Zlib.txt](licenses/Zlib.txt) |
| `slotmap` | Copyright (c) 2021 Orson Peters \<orsonpeters@gmail.com\> | [Zlib.txt](licenses/Zlib.txt) |
| `untrusted` 0.9.0 | Copyright 2015-2016 Brian Smith. | [untrusted-ISC.txt](licenses/untrusted-ISC.txt) (ISC) |
| `rustls-webpki` 0.103.15 | Copyright 2015 Brian Smith. | [rustls-webpki-ISC.txt](licenses/rustls-webpki-ISC.txt) (ISC) |
| `libloading` 0.8.9, 0.9.0 | Copyright © 2015, Simonas Kazlauskas | [libloading-ISC.txt](licenses/libloading-ISC.txt) (ISC) |
| `ring` 0.17.14 | Copyright 2015-2025 Brian Smith. BoringSSL code in ring is Apache-2.0. | [ring-ISC.txt](licenses/ring-ISC.txt) and [Apache-2.0.txt](licenses/Apache-2.0.txt) |

`Zlib.txt` is the license file of [zlib](https://github.com/madler/zlib/blob/develop/LICENSE), Copyright (C) 1995-2026 Jean-loup Gailly and Mark Adler. `foldhash` and `slotmap` use those terms under the copyrights in the table.

The crate set and the license each crate declares are in `Cargo.lock`. Crate sources are on [crates.io](https://crates.io).
