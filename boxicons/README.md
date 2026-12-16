# boxicons

> A LaTeX package to use the free [Boxicons](https://boxicons.com) icons (`@boxicons/core` 3.0.0) — Un package LaTeX pour utiliser les icônes gratuites Boxicons

**Status: internal (v0.1.0) — not on CTAN yet.**

## Content

| Pack | Icons | Key |
| --- | --- | --- |
| Basic (regular) | 1884 | *(default)* |
| Filled (regular) | 1884 | `filled` |
| Brands (regular) | 295 | `brands` |

Icons are provided as pages of PDF files (`boxicons-basic-all.pdf`, `boxicons-filled-all.pdf`, `boxicons-brands-all.pdf`) and follow the current text colour. The list of the icons is in `boxicons-list.def` (read by the package, except with the option `nolist`).

## Usage

```latex
\usepackage{boxicons}
...
\boxicon{acorn}  \boxicon[filled]{acorn}  \boxicon[brands]{github}
\boxicon[height=2em]{heart}  \textcolor{red}{\boxicon[filled]{heart}}
```

Direct macros: `\boxiconbasic`, `\boxiconfilled`, `\boxiconbrand`. See `doc/boxicons-doc.pdf` (compile `doc/boxicons-doc.tex`).

## Licences

- Package (`boxicons.sty`, documentation): LaTeX Project Public License v1.3c.
- Icons: free icons of [Boxicons](https://boxicons.com), distributed under the *Boxicons Free License* (<https://docs.boxicons.com/license/free>) — attribution to Boxicons is required (provided by this README and the documentation). The `@boxicons/core` npm package itself is MIT-licensed (see `LICENSE-BOXICONS-CORE`).
- Brand logos remain the property of their respective owners.
- The *Pro* icons (other weights, rounded/sharp styles, duotone) are **not** included.
