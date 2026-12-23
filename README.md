# gb4e-emulate-mod

Numbered linguistic examples for LaTeX in the style of
[gb4e](https://ctan.org/pkg/gb4e), built on
[enumitem](https://ctan.org/pkg/enumitem).

This is a modified version of Alan Munn's
[gb4e-emulate](https://github.com/amunn/gb4e-emulate). It keeps the gb4e
lists and commands (`exe`, `xlist`, `\ex`, `\exi`, `\exr`, `\exp`, `\sn`,
glosses) and adds commands for discussing examples at length:

| Command | What it does |
| --- | --- |
| `\exr*{key}` | shows an earlier example again, number and content |
| `\exrc{key}`, `\exrc*{key}` | quotes an earlier example in running text, with or without quotation marks |
| `\talk[Name]{line}`, `\extalk[Name]{line}` | a line of dialogue, unnumbered or numbered |
| `namedex` environment | an example with a name and an optional source |
| `\breakex{text}` | a comment line between the items of a list |
| `\exnln[key]{text}` | numbers a phrase inside running text |

Items with a custom label (`\exi`, `\exr`, `\exp`, `\sn`) don't use up an
example number, and `\ref` to one prints its label.

## Example

```latex
\documentclass{article}
\usepackage{gb4e-emulate-mod}
\begin{document}

\begin{exe}
  \ex\label{ex:cat} The cat sat on the mat.
  \ex\label{ex:salt} At the dinner table:
    \begin{xlist}
      \talk[Ann]{Can you pass the salt?}
      \talk[Ben]{Here you go.}
    \end{xlist}
  \ex[*]{Cat the mat on sat the.}
\end{exe}

Later on, (\ref{ex:cat}) again, without retyping it:
\begin{exe}
  \exr*{ex:cat}
\end{exe}
In running text: \exrc{ex:cat}

\end{document}
```

The manual, [gb4e-emulate-mod-doc.pdf](gb4e-emulate-mod-doc.pdf), shows
every command with its output. A complete sample document is in
[gb4e-emulate-mod-example.tex](gb4e-emulate-mod-example.tex).

## Installation

The package is one file. Copy `gb4e-emulate-mod.sty` next to your
document, or into `tex/latex/gb4e-emulate-mod/` in your personal texmf
tree. On Overleaf, upload it to the project.

## Requirements

- LaTeX from June 2023 or later.
- The packages `enumitem`, `cgloss4e` (part of the gb4e bundle) and
  `csquotes`. The package loads them itself. All three are in TeX Live
  and MiKTeX.
- Optional: `hyperref`, `cleveref` and `nameref`. They are used if your
  document loads them, before or after this package.

If you load `enumitem` or `csquotes` with options, load them before this
package. Don't load gb4e or gb4e-emulate in the same document.

## Files

| File | Contents |
| --- | --- |
| `gb4e-emulate-mod.sty` | the package |
| `gb4e-emulate-mod-doc.pdf` | the manual |
| `gb4e-emulate-mod-doc.tex` | source of the manual |
| `gb4e-emulate-mod-example.tex` | a sample document |
| `CHANGELOG.md` | changes between versions |
| `LICENSE` | the LaTeX Project Public License, version 1.3c |

To rebuild the manual, run `latexmk -pdf gb4e-emulate-mod-doc.tex`.

## License and credits

Copyright 2026 Devin Morse.

This work may be distributed and/or modified under the conditions of the
[LaTeX Project Public License](https://www.latex-project.org/lppl.txt),
either version 1.3c of this license or (at your option) any later
version. The text of the license is in [LICENSE](LICENSE). The work has
the LPPL maintenance status "maintained". The Current Maintainer is Devin
Morse.

This package is a modified version of gb4e-emulate version 1.0
(2010/07/31), copyright 2010 by Alan Munn, which is distributed under the
LPPL, version 1.3 or later, and is based on code in gb4e by Craig
Thiersch, Hans-Peter Kolb and Alexis Dimitriadis. The changes are listed
at the top of `gb4e-emulate-mod.sty` and in the manual. The unmodified
gb4e-emulate is at <https://github.com/amunn/gb4e-emulate>.

The authors of gb4e-emulate and gb4e do not maintain or support this
package. Please report problems at
<https://github.com/devinsmorse/gb4e-emulate-mod/issues>.
