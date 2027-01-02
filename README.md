<div align="center">

# ZK Sans

**A clean, geometric sans-serif typeface with open apertures and subtly softened corners.**

[![Latest Release](https://img.shields.io/github/v/release/zkcantcode/ZK-Sans?include_prereleases&label=release&color=25A36F)](https://github.com/zkcantcode/ZK-Sans/releases)
[![License: OFL-1.1](https://img.shields.io/badge/license-OFL--1.1-111111)](OFL.txt)
![Glyphs](https://img.shields.io/badge/characters-205-663399)
![Formats](https://img.shields.io/badge/formats-TTF%20%7C%20OTF%20%7C%20WOFF2-4169E1)

[Download](#download) · [Installation](#installation) · [Web Usage](#web-usage) · [Character Set](#character-set) · [Roadmap](#roadmap) · [License](#license)

</div>

---

## Overview

ZK Sans is a geometric sans-serif typeface designed for interfaces, branding, and display typography. It pairs the clarity and even rhythm of a modern UI face with a friendlier geometric character, built on a foundation of **Inter** with selected letterforms informed by **Outfit** and **Google Sans**.

### Design Characteristics

- **Geometric construction.** Round, near-circular bowls in `o`, `c`, `e`, `O`, and `C`, balanced against straight, confident stems.
- **Open apertures.** Generous counters and openings keep text legible at small sizes and on low-resolution screens.
- **Softened corners.** Outer corners carry a very subtle rounding that reads as crisp at text sizes and warm at display sizes.
- **Clean terminals.** Curve terminals are cut perpendicular to the stroke for a tidy, consistent finish.
- **Considered details.** Carefully tuned bowl joins in `b d p q`, distinctive `a`, `g`, and `ß`, and a complete superscript set for numerals and math.

## Family

| Style | Weight | PostScript Name | Version | Status |
| --- | :---: | --- | :---: | --- |
| Regular | 400 | `ZKSans-Regular` | — | 🗓️ Planned |
| **Medium** | **500** | `ZKSans-Medium` | **1.004** | ✅ Released |
| Bold | 700 | `ZKSans-Bold` | — | 🗓️ Planned |

## Download

Download a font directly from the [Medium folder](Medium/) using the links below, or browse [GitHub Releases](https://github.com/zkcantcode/ZK-Sans/releases).

| Format | File | Recommended Use |
| --- | --- | --- |
| **OTF** | [ZKSans-Medium.otf](Medium/ZKSans-Medium.otf) | Desktop design apps (Figma, Adobe, Affinity) |
| **TTF** | [ZKSans-Medium.ttf](Medium/ZKSans-Medium.ttf) | General desktop use, Office apps, games, embedded |
| **WOFF2** | [ZKSans-Medium.woff2](Medium/ZKSans-Medium.woff2) | Websites and web apps (`@font-face`) |

> [!TIP]
> Install **either** the OTF or the TTF on your system — not both — to avoid duplicate font entries.

## Installation

<details>
<summary><strong>Windows</strong></summary>

1. Download `ZKSans-Medium.otf` (or `.ttf`).
2. Right-click the file and choose **Install** (or **Install for all users**).
3. Restart any open applications to see the font.

</details>

<details>
<summary><strong>macOS</strong></summary>

1. Download `ZKSans-Medium.otf` (or `.ttf`).
2. Double-click the file to open **Font Book**.
3. Click **Install Font**.

</details>

<details>
<summary><strong>Linux</strong></summary>

```bash
mkdir -p ~/.local/share/fonts
cp "ZKSans-Medium.otf" ~/.local/share/fonts/
fc-cache -f -v
```

</details>

## Web Usage

Self-host the WOFF2 file alongside your site assets:

```css
@font-face {
  font-family: "ZK Sans";
  src: url("/fonts/ZKSans-Medium.woff2") format("woff2"),
       url("/fonts/ZKSans-Medium.ttf") format("truetype");
  font-weight: 500;
  font-style: normal;
  font-display: swap;
}

body {
  font-family: "ZK Sans", system-ui, -apple-system, "Segoe UI", sans-serif;
  font-weight: 500;
}
```

> [!NOTE]
> The WOFF2 file is roughly **56% smaller** than the TTF (≈15.5 KiB vs. ≈35.5 KiB), making it the preferred format for the web.

## Character Set

ZK Sans Medium 1.004 covers **205 Unicode characters** (203 drawn glyphs plus `U+0020` space and `U+00A0` no-break space).

| Block | Count | Highlights |
| --- | :---: | --- |
| Basic Latin | 94 + space | `A–Z` `a–z` `0–9` and all ASCII punctuation & symbols |
| Latin-1 Supplement | 65 + NBSP | Accented vowels (`À Á Â Ä Å`, `é è ê ë`, `ñ ç ø`…), `Æ æ ß`, `© ® § ¶ ° ± × ÷`, `¢ £ ¥`, `¼ ½ ¾`, `« »` |
| Latin Extended-A | 1 | `ı` |
| General Punctuation | 11 | `– — ‘ ’ “ ” † ‡ • … ‰` |
| Superscripts | 13 | `⁰ ⁴ ⁵ ⁶ ⁷ ⁸ ⁹ ⁺ ⁻ ⁼ ⁽ ⁾ ⁿ` (with `¹ ² ³` from Latin-1) |
| Currency Symbols | 5 | `€ ₩ ₫ ₹ ฿` |
| Letterlike Symbols | 1 | `™` |
| Arrows | 5 | `← ↑ → ↓ ↔` |
| Mathematical Operators | 8 | `∑ − √ ∞ ≈ ≠ ≤ ≥` |

**OpenType features:** `kern` (pair kerning via GPOS).

## Font Metrics

| Metric | Value |
| --- | ---: |
| Units per em | 1000 |
| Ascender / Descender | 960 / −240 |
| Line gap | 0 |
| Cap height | 727 |
| x-height | 531 |
| Win ascent / descent | 968 / 242 |

## Repository Structure

```text
ZK-Sans/
├── Medium/
│   ├── ZKSans-Medium.otf      # OpenType (CFF) — compiled
│   ├── ZKSans-Medium.ttf      # TrueType — compiled
│   ├── ZKSans-Medium.woff2    # Web font — compressed
│   └── Sources/
│       ├── ZK Sans Medium.sfd  # FontForge source
│       └── SVG/                # 203 individual glyphs
├── Regular/                    # Reserved for the Regular style
├── Bold/                       # Reserved for the Bold style
├── OFL.txt                     # SIL Open Font License 1.1
└── README.md
```

The [SVG folder](Medium/Sources/SVG/) contains one file per drawn glyph. Each filename includes its Unicode code point and glyph name, such as `U+0041_A.svg` for A and `U+20AC_Euro.svg` for €.

## Building from Source

The master source is the [FontForge file](Medium/Sources/ZK%20Sans%20Medium.sfd).

1. Open the `.sfd` file in [FontForge](https://fontforge.org/) and use **File → Generate Fonts…** to export `ZKSans-Medium.otf` and `ZKSans-Medium.ttf` into `Medium/`.
2. For version 1.004, set the OS/2 typo and hhea ascender to 960, descender to −240 and line gap to 0 in both exports. Enable USE_TYPO_METRICS in OS/2 (bit 7 of fsSelection). The SFD contains the earlier metrics.
3. Generate the WOFF2 web font with [fontTools](https://github.com/fonttools/fonttools):

   ```bash
   pip install fonttools brotli
   python -m fontTools.ttLib.woff2 compress -o "Medium/ZKSans-Medium.woff2" "Medium/ZKSans-Medium.ttf"
   ```

## Roadmap

- [x] **Medium** (500) — core Latin, punctuation, symbols, currency, superscripts
- [x] TTF, OTF, and WOFF2 builds
- [ ] **Regular** (400)
- [ ] **Bold** (700)
- [ ] Expanded Latin coverage (remaining Western & Central European accents)
- [ ] Variable font (`wght` axis) once all masters are compatible

## Contributing & Feedback

Bug reports, glyph suggestions, and rendering issues are welcome. Please open an [issue](https://github.com/zkcantcode/ZK-Sans/issues) and include screenshots, the affected characters, and your OS/app where possible.

## Credits

Designed by **ZK** ([@zkcantcode](https://github.com/zkcantcode)).

ZK Sans builds on the work of these open-source typefaces:

- **[Inter](https://github.com/rsms/inter)** — © The Inter Project Authors. Licensed under SIL OFL 1.1.
- **[Outfit](https://github.com/Outfitio/Outfit-Fonts)** — © The Outfit Project Authors. Licensed under SIL OFL 1.1.
- **Google Sans** — © Google LLC. Licensed under SIL OFL 1.1.

ZK Sans is an independent project and is not affiliated with or endorsed by the authors of the typefaces above.

## License

ZK Sans is licensed under the **[SIL Open Font License, Version 1.1](OFL.txt)**.

You are free to use, study, modify, and redistribute the fonts — including for commercial projects — as long as the fonts are not sold by themselves and any derivative versions remain under the same license. See [OFL.txt](OFL.txt) and the [OFL FAQ](https://openfontlicense.org) for details.
