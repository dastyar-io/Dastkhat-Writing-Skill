# Persian fonts: catalog, pairing, embedding

All fonts here are SIL OFL — free for commercial use, embedding allowed.
Bundled families live in `assets/fonts/`. The rest need
`scripts/download_fonts.py` (requires GitHub access — will NOT work in
offline/allowlisted sandboxes; in that case use only what's bundled, or ask
the user to drop TTFs into the project folder).

## Catalog

| Font | Personality | Use for | Avoid for | Weights |
|---|---|---|---|---|
| **Dastkhat Bar** ★bundled, default display | Geometric, modern, dots merged into bars; recognizably Persian-made | Titles, headings, covers, posters, slides, social images, logos | Long body paragraphs (use Vazirmatn) | 4 bundled (Regular, Medium, Bold, Black); 9 + variable upstream |
| **Vazirmatn** ★bundled | Neutral, clean, contemporary; the Persian Inter | Body text, UI, documents, anything | — (the safe default) | 9 (Thin–Black) |
| **Lalezar** ★bundled | Loud, friendly, poster/tabloid display | Headlines, covers, banners, campaign titles | Body text, long headings | 1 |
| **Shabnam** | Softer, rounder Vazir sibling | Body alternative, friendly docs | — | 5 + FD variants |
| **Sahel** | Modern, slightly condensed | Headings, dashboards, UI labels | Dense long-form body | 3 + FD |
| **Samim** | Sober text face tuned for reading | Long reports, articles, books | Display sizes | 3 + FD |
| **Parastoo** | Bookish, literary, mild serif flavor | Formal letters, literary/academic docs | Modern tech branding | 2 + FD |
| **Tanha** | Thin, elegant, airy display | Pull quotes, elegant covers, invitations | Body text (too light) | 1 |
| **Gandom** | Warm, rounded, approachable | Casual brochures, kids/food/lifestyle content | Corporate formal docs | 2 + FD |

("FD" variants ship with built-in Farsi digit glyphs mapped to ASCII digits —
prefer real Persian digit characters instead; see orthography.md.)

Sources (for `download_fonts.py` or manual download):
- Dastkhat Bar: github.com/dastyar-io/dastkhat-font (latest release; also
  Dots, Diamond, Round, Mono and FaNum/NoEn builds)
- Vazirmatn: github.com/rastikerdar/vazirmatn (also on Google Fonts)
- Lalezar: fonts.google.com/specimen/Lalezar (github.com/BornaIz/Lalezar)
- Others: github.com/rastikerdar/{shabnam,sahel,samim,parastoo,tanha,gandom}-font

## Pairings that work

| Deliverable | Headings | Body |
|---|---|---|
| **Default: any visual or document** | **Dastkhat Bar Bold/Black** | **Vazirmatn Regular** |
| Business proposal / invoice | Dastkhat Bar Bold | Vazirmatn Regular |
| Marketing one-pager, poster, social image | Dastkhat Bar Black (or Lalezar) | Vazirmatn |
| Slides | Dastkhat Bar Bold | Vazirmatn |
| Long report / whitepaper | Vazirmatn Bold | Samim or Vazirmatn |
| Product docs / dashboard | Sahel Bold | Shabnam or Vazirmatn |
| Literary / formal letter | Parastoo Bold | Parastoo |
| Elegant cover + quote | Tanha (display) | Vazirmatn |

One display font per document, maximum. When in doubt: Dastkhat Bar for
headings, Vazirmatn for body, weights for hierarchy.

## Dastkhat Bar: names per format

The bundled files register under these names (checked in the font's name
table). Use them exactly, or the renderer silently substitutes another font:

| File | Family name (Word, LibreOffice, PIL) | CSS |
|---|---|---|
| DastkhatBar-Regular.ttf | `Dastkhat Bar` (regular) | `font-family:"Dastkhat Bar"; font-weight:400` |
| DastkhatBar-Bold.ttf | `Dastkhat Bar` + bold on | `font-weight:700` |
| DastkhatBar-Medium.ttf | `Dastkhat Bar Medium` | `font-weight:500` |
| DastkhatBar-Black.ttf | `Dastkhat Bar Black` | `font-weight:900` |

In docx/pptx, a heading in Black weight is the font name `Dastkhat Bar Black`
(not `Dastkhat Bar` + bold). Set it on both latin and cs (`hint: "cs"`).
Never use the FaNum build for documents that contain URLs, codes or prices in
Latin digits: it draws every 0–9 as Persian. Type real Persian digits instead.

```css
@font-face{font-family:"Dastkhat Bar";src:url("fonts/DastkhatBar-Regular.ttf");font-weight:400}
@font-face{font-family:"Dastkhat Bar";src:url("fonts/DastkhatBar-Medium.ttf");font-weight:500}
@font-face{font-family:"Dastkhat Bar";src:url("fonts/DastkhatBar-Bold.ttf");font-weight:700}
@font-face{font-family:"Dastkhat Bar";src:url("fonts/DastkhatBar-Black.ttf");font-weight:900}
h1,h2,h3{font-family:"Dastkhat Bar","Vazirmatn",Tahoma,sans-serif}
```

Online pages: Dastkhat is not on Google Fonts. Copy the files (or the
upstream `Webfonts/` folder with `dastkhat.css`) next to the page.

## Typography rules for Persian

- **Line height:** Persian needs more leading than Latin — 1.6–2.0 in CSS,
  `line: 312+` (≥1.3) in docx, more for headings. Tight leading clips
  ascenders and dots.
- **Size:** Persian x-height runs small; bump body ~1pt/10% over the Latin
  equivalent (11–12pt docx body, 16–18px web).
- **Never letter-space** (`letter-spacing`/character spacing) — Persian letters
  join; tracking tears the joins apart. Not even for headings. Use size/weight/
  color for emphasis instead.
- **Never fake bold/italic.** Use real weights. Italic barely exists in Persian
  type; for emphasis inside a sentence use «گیومه» (orthography.md §4.1); bold
  is for headings.
- **Kashida (کشیده):** justification by stretching connections. Word processors
  do it automatically with justify; don't insert manual ـ characters.
- **Justified text** is traditional for print Persian body; START-aligned
  (ragged left) is fine for web and modern docs. Headings: never justify.

## Embedding per format

### docx (docx-js / python-docx)
Font name exactly as the family name: `"Vazirmatn"`, `"Lalezar"`.
Always with `hint: "cs"` (docx-js) or `w:rFonts w:cs=` (python-docx) — see
docx-pdf.md. The font must be installed on the converting machine
(`bash scripts/install_fonts.sh`) or LibreOffice substitutes DejaVu.

### HTML / CSS
```css
@font-face {
  font-family: "Vazirmatn";
  src: url("fonts/Vazirmatn-Regular.woff2") format("woff2"),
       url("fonts/Vazirmatn-Regular.ttf") format("truetype");
  font-weight: 400; font-display: swap;
}
body {
  font-family: "Vazirmatn", "Segoe UI", Tahoma, sans-serif; /* Tahoma = classic Persian-safe fallback */
  line-height: 1.8;
}
```
Online pages can use Google Fonts (`family=Vazirmatn:wght@100..900` or
`family=Lalezar`); offline/PDF-print pages must reference local files —
copy them from `assets/fonts/`.

### pptx
Set the font on both latin and cs typefaces of every run (see pptx.md).
PowerPoint font embedding is unreliable cross-platform; if the deck must
travel, export a PDF (with fonts installed) alongside it.

### Checking a glyph exists (before using any symbol)
```python
from fontTools.ttLib import TTFont
cmap = TTFont("assets/fonts/Vazirmatn-Regular.ttf").getBestCmap()
ok = all(ord(c) in cmap for c in "•·۱۲۳؟،؛«»٪٬")
```
Known result for the bundled fonts (Dastkhat Bar checked too): • · and all Persian punctuation/digits are
present; ▪ ■ ✓ ● ◆ are NOT (they silently fall back to DejaVu in PDFs). Check
before using anything fancier than • — `verify_pdf.py` will catch the fallback
after the fact, but checking first is cheaper.
