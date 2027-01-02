# mingcute-icons

> A LaTeX package to use the [MingCute](https://www.mingcute.com) icons (2263 icons, regular and filled) — Un package LaTeX pour utiliser les icônes MingCute (2263 icônes, regular et filled)

---

## Installation

### Manual installation

1. Download the [repository](https://github.com/cpierquet/latex-packages/tree/main/mingcute-icons) (click *Code > Download ZIP*, or clone it).
2. Place `mingcute-icons.sty`, `mingcute-icons-list.def`, `mingcute-icons-regular-all.pdf` and `mingcute-icons-filled-all.pdf` in a directory where LaTeX can find it, for example:
   - **TeX Live / Linux**: `~/texmf/tex/latex/mingcute-icons/`
   - **MiKTeX / Windows**: `C:\Users\<user>\AppData\Roaming\MiKTeX\tex\latex\mingcute-icons\`
   - **macOS (MacTeX)**: `~/Library/texmf/tex/latex/mingcute-icons/`
3. Refresh the filename database:
   - TeX Live: `mktexlsr` or `texhash`
   - MiKTeX: `initexmf --update-fndb`

### Requirements

- Only the `graphicx` package is loaded (the key handling relies on `expl3`, part of the LaTeX kernel since 2020).
- Works with pdfLaTeX, LuaLaTeX and XeLaTeX.

---

## Usage

```latex
\usepackage{mingcute-icons}
...
Inline \mingcuteicon{alarm-1} version, \mingcuteicon[filled]{star} filled version,
and \textcolor{red}{\mingcuteicon[height=2em]{alarm-1}} a bigger red one.
```

The icons take the current text color. Keys: `filled`, `height`, `strut`, `dstrut`, `trim`. See `doc/mingcute-icons-doc.tex` for the complete documentation and the list of the icons.

### Option `nolist`

By default the list of all the icons (`mingcute-icons-list.def`) is loaded. With `\usepackage[nolist]{mingcute-icons}` it is not loaded, and the icons are declared by hand, with their page in the PDF files (the two PDF files have the same numbering):

```latex
\usepackage[nolist]{mingcute-icons}
\defineMingcuteIconRegular{<page>}{<name>}   % page in mingcute-icons-regular-all.pdf
\defineMingcuteIconFilled{<page>}{<name>}    % page in mingcute-icons-filled-all.pdf
```

---

## License and attribution

The package is released under the LaTeX Project Public License v1.3c or later. The icons are provided by [MingCute](https://github.com/mingcute-design/mingcute-icons) (MingCute Design) under the Apache-2.0 license.

The icon `loading` (gradient) is black in the PDF and does not follow the text color.
