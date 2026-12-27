# vibe42-otf

LaTeX support (LuaLaTeX / XeLaTeX, via `fontspec`) for the **Vibe42 Sans**, **Vibe42 Sans Rounded**
and **Vibe42 Mono** typefaces (OTF, v1.105): https://github.com/vibe42-ai/vibe42-fonts
Fonts: SIL Open Font License 1.1. Package: LPPL 1.3 or later. (C) 2026 C. Pierquet.

## Installation
* fonts (`Vibe42*.otf`) -> `texmf/fonts/opentype/public/vibe42/`
* `tex/*` (sty + `.fontspec`) -> `texmf/tex/latex/vibe42-otf/`

## Usage
```latex
\usepackage{vibe42-otf}                  % Vibe42 Sans as \sffamily, Vibe42 Mono as \ttfamily
\usepackage[rounded]{vibe42-otf}         % Sans Rounded as \sffamily
\usepackage[weight=Light]{vibe42-otf}    % Light sans + Light mono (global)
\usepackage[nott,nosf]{vibe42-otf}       % only fontspec files and font families
```

## Options
| option | effect |
|---|---|
| `rounded` | Sans Rounded instead of Sans as the default sans font |
| `weight=<w>` | global weight of the default sans and mono fonts: `Light`, `Regular` (default), `Text`, `Medium`, `SemiBold`, `Bold` (case-insensitive). `\textbf` gives SemiBold for Light, Bold otherwise |
| `scale=<x>` | scale of the sans and mono fonts (default `MatchLowercase`) |
| `nott` | do not set the default monospaced font |
| `nosf` | do not set the default sans serif font |

## Font families (always defined, whatever the options)
* Sans: `\vibesans`, `\vibesanslight`, `\vibesanstext`, `\vibesansmedium`, `\vibesanssemibold`,
  `\vibesansbold`, `\vibesanssemicondensed`, `\vibesanscondensed`
* Sans Rounded: `\vibesansrounded`, `\vibesansroundedlight`, `...text`, `...medium`, `...semibold`,
  `...bold`, `\vibesansroundedsemicondensed`, `\vibesansroundedcondensed`
* Mono: `\vibemono`, `\vibemonolight`, `\vibemonotext`, `\vibemonomedium`, `\vibemonosemibold`, `\vibemonobold`

The 42 `.fontspec` files give, for every width and weight, the upright, italic, bold and bold italic
faces: `Vibe42Sans`, `Vibe42SansSemiCondensed`, `Vibe42SansCondensed`, `Vibe42SansRounded`,
`Vibe42SansRoundedSemiCondensed`, `Vibe42SansRoundedCondensed`, `Vibe42Mono` (+ `-Light`, `-Text`,
`-Medium`, `-SemiBold`, `-Bold`), e.g. `\setmainfont{Vibe42SansCondensed-Light}`.

## Notes
* The fonts are small (about 190 glyphs for Sans and Sans Rounded, 333 for Mono): French is covered,
  but not the usual math symbols (`± ≤ ≥ ≠ ∞ √ π`), nor the fi / fl ligatures.
* Mono has no ligature (no GSUB table); Sans only has `tnum` (tabular figures) and kerning.
* `gen.py` regenerates the `.fontspec` files (table `BOLD_OF` = bold weight paired with each weight).
