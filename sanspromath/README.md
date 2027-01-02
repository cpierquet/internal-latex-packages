# Sans Pro Math

[![build](https://github.com/jkulesza/sans-pro-math/actions/workflows/build.yml/badge.svg)](https://github.com/jkulesza/sans-pro-math/actions/workflows/build.yml)

An OpenType math font family in the style of Source Sans Pro, for LuaLaTeX and
XeLaTeX. Six weights: ExtraLight, Light, Regular, Semibold, Bold, Black.
Each release includes `specimen.pdf`, with samples and the full symbol list.

## Install

### LaTeX

Download `sanspromath.zip` from the
[Releases page](https://github.com/jkulesza/sans-pro-math/releases) and unpack it into
your personal texmf tree:

```sh
unzip sanspromath.zip -d "$(kpsewhich -var-value TEXMFHOME)"
```

The text fonts come from TeX Live's `sourcesans` package (`sourcesanspro` in TeX Live 2025
and earlier); the package uses whichever is installed.

### Other applications

Download `SansProMath-otf.zip` from the same page and install the `.otf` files as you
would any font. They carry an OpenType MATH table, so applications whose equation editor
supports one can use them as the equation font. In Microsoft Word, open
the Equation Options dialog from the Conversions group of the Equation tab and set the
default font for math regions. Use Source Sans Pro itself for
body text: these fonts have no kerning.

## Use

```latex
\usepackage{sanspromath}                 % text and math in Source Sans, Regular
\usepackage[weight=light]{sanspromath}   % extralight light regular semibold bold black
\usepackage[text=false]{sanspromath}     % math only; keep your own text font
\usepackage[math-style=ISO]{sanspromath} % other options go to unicode-math
```

Load `amsmath` before it.

## Contents

* 2,331 of the 2,437 characters unicode-math defines, in every weight.
* Latin, Greek and digits come from Source Sans Pro 3.006 (upright, italic, bold).
  Operators, relations, arrows, delimiters, shapes, blackboard bold and script are
  original drawings whose strokes follow each weight.
* `\mathbf` uses a heavier weight: Semibold for ExtraLight and Light, Bold for
  Regular, Black for Semibold and Bold.

## Limits

* No Fraktur, so `\mathfrak` prints nothing. `\Re` and `\Im` are set as "Re" and "Im".
  To borrow Fraktur from another font, add after loading the package:
  `\setmathfont{STIXTwoMath-Regular.otf}[range={frak,bffrak}]`
* In Black, `\mathbf` and `\boldmath` look the same as normal: no heavier weight exists.
* The two Arabic math operators (U+1EEF0, U+1EEF1) are missing.
* In heavy weights, symbols with many stacked strokes use thinner strokes to stay open.
* `\mathtt` letters are Source Sans shapes on a fixed width, not a true monospace design.

## Build

The fonts are generated, so they are not stored in the repository.

```sh
make fonts                  # build all six weights into fonts/
make -j4 check test         # font integrity; typesetting in both engines
make specimen               # docs/specimen.pdf
make install                # copy fonts and package into your texmf tree
make dist                   # both zip files, in dist/
```

Needs Python 3.10+ and TeX Live with `unicode-math`. The letters come from Source Sans Pro
3.006, which TeX Live 2025 and earlier include as `sourcesanspro`. With a later TeX Live,
download [release 3.006R](https://github.com/adobe-fonts/source-sans/tree/3.006R/OTF) and set
`SOURCE_SANS_DIR` to its `OTF` folder.

CI runs the same steps on every push, building with TeX Live 2025 and then testing the
result with the current TeX Live. To publish a release, set `VERSION` in
`sources/build.py` and push the matching tag, for example `v1.000`.

## License

SIL Open Font License 1.1 (`OFL.txt`). "Source" is a Reserved Font Name of Adobe, so
modified versions, including this one, may not use it in their font name.
