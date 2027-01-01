# ZK Sans

**ZK Sans** adalah keluarga font sans serif geometris dengan bentuk bersih, bukaan lega, dan sudut luar yang dibulatkan sangat tipis.

## Status Varian

| Varian | Bobot | Versi | Status | Cakupan |
| --- | --- | --- | --- | --- |
| **Medium** | 500 | 1.002 | Selesai | 205 karakter Unicode (203 SVG + spasi `U+0020` & `U+00A0`) |
| **Regular** | 400 | — | Direncanakan | — |
| **Bold** | 700 | — | Direncanakan | — |

## Isi Repositori

```text
ZK-Sans/
├── Medium/
│   ├── ZK Sans Medium.ttf     # Desktop / umum (TrueType)
│   ├── ZK Sans Medium.otf     # Desktop / desain (OpenType CFF)
│   ├── ZK Sans Medium.woff2   # Web (@font-face)
│   ├── ZK Sans Medium.sfd     # Sumber FontForge
│   └── U+*.svg                # 203 sumber vektor per Unicode
├── Regular/                   # Placeholder untuk varian Regular
├── Bold/                      # Placeholder untuk varian Bold
├── OFL.txt                    # Lisensi SIL Open Font License 1.1
└── README.md
```

## Metrik Dasar (Medium 1.002)

- **Units per em:** 1000
- **Ascent / Descent:** 780 / 220
- **Cap Height:** 727
- **x-Height:** 531
- **Cakupan utama:** A–Z, a–z, angka 0–9, tanda baca, operator & panah, simbol mata uang (`€`, `₩`, `₫`, `₹`, dll.), ekstensi Latin beraksen (`æ`, `Æ`, `ß`, `ı`, dll.), serta set superscript lengkap (`⁰¹²³⁴⁵⁶⁷⁸⁹⁺⁻⁼⁽⁾ⁿ`).

## Penggunaan

### Desktop
Unduh dan instal `Medium/ZK Sans Medium.ttf` atau `Medium/ZK Sans Medium.otf`.

### Web (`@font-face`)
```css
@font-face {
  font-family: "ZK Sans";
  src: url("ZK%20Sans%20Medium.woff2") format("woff2"),
       url("ZK%20Sans%20Medium.ttf") format("truetype");
  font-weight: 500;
  font-style: normal;
  font-display: swap;
}
```

## Atribusi & Lisensi

ZK Sans dikembangkan dengan **Inter** sebagai acuan awal, serta mengambil referensi bentuk untuk beberapa karakter dari **Outfit** dan **Google Sans**.

- **Inter** — © The Inter Project Authors (SIL Open Font License 1.1)
- **Outfit** — © The Outfit Project Authors (SIL Open Font License 1.1)
- **Google Sans** — © Google (SIL Open Font License 1.1)

Proyek ini dirilis di bawah lisensi **SIL Open Font License, Version 1.1**. Lihat [OFL.txt](OFL.txt) untuk detail lengkap.
