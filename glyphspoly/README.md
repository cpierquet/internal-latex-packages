# glyphspoly

> A LaTeX package to use the Glyphs Poly color icons (860 icons) — Un package LaTeX pour utiliser les icônes colorées Glyphs Poly (860 icônes)

---

## Installation

### Manual installation

1. Download the [repository](https://github.com/cpierquet/latex-packages/tree/main/glyphspoly) (click *Code > Download ZIP*, or clone it).
2. Place `glyphspoly.sty`, `glyphspoly-list.def` and `glyphspoly-all.pdf` in a directory where LaTeX can find it, for example:
   - **TeX Live / Linux**: `~/texmf/tex/latex/glyphspoly/`
   - **MiKTeX / Windows**: `C:\Users\<user>\AppData\Roaming\MiKTeX\tex\latex\glyphspoly\`
   - **macOS (MacTeX)**: `~/Library/texmf/tex/latex/glyphspoly/`
3. Refresh the filename database:
   - TeX Live: `mktexlsr` or `texhash`
   - MiKTeX: `initexmf --update-fndb`

### Requirements

- Only the `graphicx` package is loaded (the key handling relies on `expl3`, part of the LaTeX kernel).
- A LaTeX kernel from October 2020 or later (TeX Live 2021 or later).
- Works with pdfLaTeX, LuaLaTeX and XeLaTeX.

---

## Quick start

```latex
\usepackage{glyphspoly}
```

```latex
Inline \glyphspolyicon{rocket} version, and \glyphspolyicon[height=2em]{rocket} a bigger one.
```

The icons are colored (fixed colors): they do not follow the text color. By default the icon has the size of the text and is aligned on the line; the size can be set with the `height` key, for example `\glyphspolyicon[height=2em]{rocket}`.
All the icon names (case sensitive, for example `graduationCap`), their page in the PDF file and the largest `trim` value that crops nothing are listed in the documentation.

The border of the icons (about 12 units on the 80 grid for the median icon) can be cropped with the key `trim`, for one icon or for the whole document:

```latex
\glyphspolyicon[trim=6]{cloud}       % for one icon
\glyphspolydefaulttrim{6}            % at any time (global)
```

The list of the icons can be skipped with the option `nolist` (then, an icon is created by hand with its page):

```latex
\usepackage[nolist]{glyphspoly}
\defineGlyphsPoly{12}{heart}
```

---

## Author & License

| | |
|---|---|
| **Author** | Cédric Pierquet |
| **Email** | cpierquet@outlook.fr |
| **License (package)** | Released under the [LaTeX Project Public License v1.3c](http://www.latex-project.org/lppl.txt) or later |
| **License (icons)** | [MIT](https://github.com/gorango/glyphs/blob/main/license) — © 2018 Goran Spasojevic |
| **Source** | https://github.com/gorango/glyphs (set `core`, style `poly`, version 0.8.12) |
