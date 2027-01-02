# communitysans

Support of the **Community Sans** fonts (OpenType, 4 weights with true italics, version 1.000) for `LuaLaTeX` and `XeLaTeX`, in the spirit of `mpluscode-otf` and `cascadiamono-otf`.

- Fonts: <https://github.com/clementrog/community-sans> (release 1.0, files `CommunitySans-*.otf`), SIL Open Font License 1.1.
- Fonts are **bundled** in the folder `fonts/`: the 8 OTF files (`Regular`, `Medium`, `SemiBold`, `Bold`, each with its italic), under the SIL Open Font License 1.1 (see `fonts/OFL.txt`).

The version of the package follows the version of the fonts (1.000).

## What these fonts are

A sans serif typeface, Latin only (about 280 glyphs per file, no Greek, no Cyrillic). French is fully covered.

- kerning (`kern`), but no OpenType substitution features (no ligatures, no small capitals, no oldstyle or tabular figures);
- true italics (not a synthetic slant);
- **missing glyphs in text mode**: `° × ÷ ± − § ¶ © ® ™ • † ‡ ² ³ ¹ ≤ ≥ ≠ №`. In maths mode, the symbols come from the maths font.

## Files

- `fonts/` : the 8 OTF files and `OFL.txt`
- `tex/communitysans.sty` : package (options `weight`, `scale`, `default`, `main`, `nosf`)
- `tex/CommunitySans.fontspec` (Regular), `CommunitySans-Medium.fontspec`, `CommunitySans-SemiBold.fontspec`
- `doc/communitysans-doc.tex` : documentation (`lualatex`)
- `communitysans-test.tex` : short test

Bold is `Bold` for the three weights (Regular, Medium, SemiBold).

## Usage

```latex
\usepackage{communitysans}                 % \setsansfont{CommunitySans} (Regular)
\usepackage[default]{communitysans}        % + sans serif as the default family
\usepackage[main]{communitysans}           % also the main (roman) font
\usepackage[weight=Medium]{communitysans}  % Medium (or SemiBold)
\usepackage[nosf]{communitysans}           % only fontspec files + families
```

| Option | Effect |
|---|---|
| `weight=...` | `Regular` (default), `Medium`, `SemiBold` |
| `scale=...` | scale factor (default `1`) |
| `default` (alias `sfdefault`) | sans serif family as default family |
| `main` (alias `rmfont`) | also sets the main font |
| `nosf` | does not call `\setsansfont` |

Families (always defined): `\communitysans`, `\communitysansmedium`, `\communitysanssemibold`.

With fontspec only:

```latex
\usepackage{fontspec}
\setsansfont{CommunitySans}
\setmainfont{CommunitySans-Medium}
```

## License

The package is distributed under the LaTeX Project Public License 1.3c or later; the fonts under the SIL Open Font License 1.1.
