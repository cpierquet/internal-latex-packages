# papermono-otf

Support of the **Paper Mono** fonts (v1.000, OpenType, 8 weights) for `LuaLaTeX` and `XeLaTeX`, in the spirit of `intelonemono-otf` and `mplus1code-otf`.

- Fonts: <https://paper.design/mono> and <https://github.com/paper-design/paper-mono>, SIL Open Font License 1.1.
- Fonts are **not** bundled: install the 8 OTF files (`PaperMono-Thin`, `-ExtraLight`, `-Light`, `-Regular`, `-Medium`, `-SemiBold`, `-Bold`, `-ExtraBold`) or put them in a `fonts/` folder of your TeX tree.
- The version of the package follows the version of the fonts (1.000).

## Features of the fonts

- No italic: the italic is a synthetic slant (`AutoFakeSlant=0.2`, set in the fontspec files).
- Ligatures ("coding ligatures") are in `ss01` and are **not** active by default: two versions of the config files, without (`PaperMono*`) and with (`PaperMonoCode*`) ligatures.
- `ss02` duospace glyphs (alternate M, W, AE, OE...), `ss03` narrow space, `ss04` small arrows, `cv01` single-story `a`, `zero` slashed zero.
- Also `frac`, `numr`, `dnom`, `sups`, `subs`, `sinf`, `ordn`, `case`.

## Files

- `tex/papermono-otf.sty` : package
- `tex/PaperMono.fontspec` (Regular), `-Thin`, `-ExtraLight`, `-Light`, `-Medium`, `-SemiBold`, `-Bold`, `-ExtraBold` : no ligatures
- `tex/PaperMonoCode.fontspec` (Regular), `-Thin`, ... `-ExtraBold` : ligatures (`StylisticSet=1`)
- `doc/papermono-otf-doc.tex` : documentation (`lualatex`)

Bold is mapped three weights further (limited to Bold): Thin to Regular, ExtraLight to Medium, Light to SemiBold, Regular/Medium/SemiBold/Bold to Bold, ExtraBold to ExtraBold.

## Usage

```latex
\usepackage{papermono-otf}                      % default monofont = Regular, no ligatures
\usepackage[code,weight=Light]{papermono-otf}   % Light, with ligatures
\usepackage[nott]{papermono-otf}                % only fontspec files + font families, no default monofont
```

| Option | Effect |
|---|---|
| `weight=...` | weight of the default monofont: `Thin`, `ExtraLight`, `Light`, `Regular` (default), `Medium`, `SemiBold`, `Bold`, `ExtraBold` |
| `code` (alias `lig`) | ligatures (`StylisticSet=1`) for the default monofont |
| `zero` | slashed zero (`Numbers=SlashedZero`) |
| `nott` | does not set the default monofont (only fontspec files and families) |
| `scale=...` | scale (default `MatchLowercase`) |
| `StylisticSet`, `CharacterVariant`, `RawFeature` | other fontspec features |

Families (always defined): `\papermono`, `\papermonothin`, `\papermonoextralight`, `\papermonolight`, `\papermonomedium`, `\papermonosemibold`, `\papermonobold`, `\papermonoextrabold` (no ligatures) and the same with `code` after `papermono` (`\papermonocode`, `\papermonocodethin`, ...) with ligatures.

With fontspec only:

```latex
\usepackage{fontspec}
\setmonofont{PaperMono}[Scale=MatchLowercase]        % no ligatures
\setmonofont{PaperMonoCode}[Scale=MatchLowercase]    % ligatures
\setmonofont{PaperMono-Light}[Scale=MatchLowercase]
```

## License

Package files: LPPL 1.3 or later.
