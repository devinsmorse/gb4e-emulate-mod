# Changelog

## 1.1 (2026-12-23)

### Fixed

- `\cref` to a list of examples that contains both a range and something
  else printed "??". It now prints, for instance, "(1)–(3), (5), and (7)".
- `\cref` ignored which example a sub-example belongs to: (1), (3), (6a)
  came out as "(1), (6a), and (3)", and (1), (2), (3), (6a), (6b), (6c)
  as "(1)–(6c)". Sub-examples now sort after their parent example, also
  under a re-displayed example (`\exr`).
- `\cref` to an in-line sub-example (`\exnln`) had no format of its own.

## 1.0 (2026-12-23)

First standalone release. The package was previously two files inside a
larger project: a modified copy of gb4e-emulate 1.0 and an add-on file
loaded on top of it.

### Changed

- The two files are now one, `gb4e-emulate-mod.sty`, loaded as
  `\usepackage{gb4e-emulate-mod}`.
- The package loads everything it needs: `enumitem`, `cgloss4e` and
  `csquotes`. The `inline` option of `enumitem` is no longer needed.
- `hyperref` and `cleveref` are optional. Without `hyperref`, references
  to custom-labelled items no longer fail. The `\cref` formats are set
  whenever `cleveref` is loaded, before or after this package.
- Internal names now start with `gbemod`. The helper commands
  `\stripbrackets`, `\savecounter`, `\restorecounter` and `\exold`, and
  the counters `exictr` and `savedcountervalue`, are no longer defined.
- `\ifexilabel` and `\ifexiref` are renamed `\exilabel` and `\exiref`.
- In re-displayed examples (`\exr*`, `\exrc`), `\label` and `\footnote`
  are switched off, and the new hook `gb4e-emulate-mod/repeat` switches
  off anything else. Project-specific commands are no longer switched
  off by the package.
- The package writes nothing to the `.aux` file under `\nofiles`, and a
  document that stops loading the package still reads its old `.aux`
  file without errors.

### Removed

- `\Copy` and `\Paste`. Use `\exr*` or `\exrc` instead.
- The commented-out automath code of gb4e.

### Fixed

- A custom-labelled item (`\exi`, `\exr`, `\talk`, ...) inside a sub-list
  could reset or shift the numbering of the list around it: the next
  example could restart at (1), or sub-examples could be lettered "s."
  instead of "b.".
- `\ref` to an `\exi{(X)}` item printed "(X)" instead of "X", and `\cref`
  printed "((X))".
- After `\breakex`, a `\ref` to a sub-example of a re-displayed example
  printed the number of the latest example instead of the re-displayed
  one.
- A `\ref` to a sub-example of a custom-labelled item (such as `\exr`)
  printed the wrong parent label if an earlier item of the same sub-list
  also had a custom label (for example a `\talk` line).
- `\talk`, `\exi`, `\exr`, `\exp` and `\sn` inside `xlista`, `xlisti`,
  `xlistn`, `xlistA` and `xlistI` gave a "Counter too large" error.
