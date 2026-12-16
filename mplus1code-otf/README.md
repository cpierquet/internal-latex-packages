# mplus1code-otf

Support of the **M PLUS 1 Code LIG** fonts (OpenType, 7 weights, version 74.020) for `LuaLaTeX` and `XeLaTeX`, in the spirit of `intelonemono-otf` and `cascadiamono-otf`.

- Fonts: <https://github.com/coz-m/MPLUS_FONTS> (folder `fonts/MPLUS1CodeLIG`), SIL Open Font License 1.1.
- Fonts are **not** bundled: install the 7 OTF files (`MPLUS1CodeLIG-Thin`, `-ExtraLight`, `-Light`, `-Regular`, `-Medium`, `-SemiBold`, `-Bold`) or put them in a `fonts/` folder of your TeX tree.

The version of the package follows the version of the fonts (74.020).

## Features

- `calt` ligatures, on by default, disabled with `Contextuals=AlternateOff` (package option `nolig`).
- `ss01` (`zero.std`), `cv01` (`zero.dot`, dotted zero), `cv02` (standard `M`, `W`, `w`; package option `stdmw`).
- No italic in the fonts: the italic is a synthetic slant (`AutoFakeSlant=0.2`, set in the fontspec files).

## Files

- `tex/mplus1code-otf.sty` : package (options `weight`, `nolig`, `stdmw`, `nott`, `scale`...)
- `tex/MPLUS1CodeLIG.fontspec` (Regular), `-Thin`, `-ExtraLight`, `-Light`, `-Medium`, `-SemiBold`, `-Bold`
- `doc/mplus1code-otf-doc.tex` : documentation (`lualatex`)

Bold is mapped three weights further (limited to Bold): Thin to Regular, ExtraLight to Medium, Light to SemiBold, others to Bold.

## Usage

```latex
\usepackage{mplus1code-otf}                      % default monofont = Regular, with ligatures
\usepackage[nolig,weight=Light]{mplus1code-otf}  % Light, without ligatures
\usepackage[nott]{mplus1code-otf}                % only fontspec files + font families, no default monofont
```

Options:

| Option | Effect |
|---|---|
| `weight=...` | weight of the default monofont: `Thin`, `ExtraLight`, `Light`, `Regular` (default), `Medium`, `SemiBold`, `Bold` |
| `nolig` (alias `noligatures`) | disables the ligatures (`Contextuals=AlternateOff`) |
| `stdmw` | standard `M`, `W`, `w` (`CharacterVariant=2`) |
| `nott` | does not set the default monofont (only fontspec files and families) |
| `scale=...` | scale (default `MatchLowercase`) |
| `StylisticSet`, `CharacterVariant`, `RawFeature` | other fontspec features |

Families (always defined): `\mplusonecode` (Regular), `\mplusonecodethin`, `\mplusonecodeextralight`, `\mplusonecodelight`, `\mplusonecodemedium`, `\mplusonecodesemibold`, `\mplusonecodebold`.

With fontspec only:

```latex
\usepackage{fontspec}
\setmonofont{MPLUS1CodeLIG}[Scale=MatchLowercase]                          % ligatures
\setmonofont{MPLUS1CodeLIG}[Scale=MatchLowercase,Contextuals=AlternateOff] % no ligatures
\setmonofont{MPLUS1CodeLIG-Light}[Scale=MatchLowercase]
```

## License

Package files: LPPL 1.3 or later.
