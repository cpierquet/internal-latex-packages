# mplus1code-otf

Support of the **M PLUS 1 Code LIG** fonts (OpenType, 7 weights) for `LuaLaTeX` and `XeLaTeX`, in the spirit of `intelonemono-otf` and `cascadiamono-otf`.

- Fonts: <https://github.com/coz-m/MPLUS_FONTS> (folder `fonts/MPLUS1CodeLIG`), SIL Open Font License 1.1 (v74.020)
- Fonts are **not** bundled: install the 7 OTF files (`MPLUS1CodeLIG-Thin`, `-ExtraLight`, `-Light`, `-Regular`, `-Medium`, `-SemiBold`, `-Bold`) or put them in a `fonts/` folder of your TeX tree.

## Features

- `calt` ligatures, on by default, disabled with `Contextuals=AlternateOff` (package option `noligatures`).
- `ss01` (`zero.std`), `cv01` (`zero.dot`, dotted zero), `cv02` (standard `M`, `W`, `w`; package option `stdmw`).
- No italic in the fonts: the italic is a synthetic slant (`AutoFakeSlant=0.2`, set in the fontspec files).

## Files

- `tex/mplus1code-otf.sty` : package (options `scale`, `noligatures`, `stdmw`)
- `tex/MPLUS1CodeLIG.fontspec` (Regular), `-Thin`, `-ExtraLight`, `-Light`, `-Medium`, `-SemiBold`, `-Bold`
- `doc/mplus1code-otf-doc.tex` : documentation (`lualatex`)

Bold is mapped three weights further (limited to Bold): Thin to Regular, ExtraLight to Medium, Light to SemiBold, others to Bold.

## Usage

```latex
\usepackage{fontspec}
\setmonofont{MPLUS1CodeLIG}[Scale=MatchLowercase]                          % ligatures
\setmonofont{MPLUS1CodeLIG}[Scale=MatchLowercase,Contextuals=AlternateOff] % no ligatures
\setmonofont{MPLUS1CodeLIG-Light}[Scale=MatchLowercase]
```

or

```latex
\usepackage[scale=MatchLowercase,noligatures,stdmw]{mplus1code-otf}
{\mplusonecode Text} {\mplusonecodelight Text} {\mplusonecodesemibold Text}
```

Families: `\mplusonecode` (Regular), `\mplusonecodethin`, `\mplusonecodeextralight`, `\mplusonecodelight`, `\mplusonecodemedium`, `\mplusonecodesemibold`, `\mplusonecodebold`.

## License

Package files: LPPL 1.3 or later.
