# materialdesign-icons

> A LaTeX package to use the Material Design icons of Google (`@material-design-icons/svg` 0.14.15) — Un package LaTeX pour utiliser les icônes Material Design

**Status: internal (v0.1.0) — not on CTAN yet.**

## Content

2122 icons, each one in 5 styles (same names, same page in each PDF): `filled` (default), `outlined`, `round`, `sharp`, `twotone`.
Icons are pages of PDF files (`materialdesign-icons-<style>-all.pdf`, about 4 MB in total) and follow the current text colour (the secondary layer of `twotone` keeps its 30 % transparency). The list of icons is in `materialdesign-icons-list.def` (read by the package, except with the option `nolist`).

## Usage

```latex
\usepackage{materialdesign-icons}
...
\materialdesignicon{home}  \materialdesignicon[style=outlined]{home}
\textcolor{red}{\materialdesignicon[style=twotone,height=1cm]{favorite}}
```

Direct macros: `\materialdesigniconfilled`, `\materialdesigniconoutlined`, `\materialdesigniconround`, `\materialdesigniconsharp`, `\materialdesignicontwotone`. See `doc/materialdesign-icons-doc.tex`.

## Licences

- Package (`materialdesign-icons.sty`, documentation): LaTeX Project Public License v1.3c.
- Icons: Material Design icons by Google, Apache License 2.0 (see `LICENSE-MATERIAL-ICONS`).
