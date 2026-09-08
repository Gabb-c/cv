---
name: latex
description: LaTeX authoring and debugging rules for this CV repo — file boundaries (main.tex / config.tex / sections/), LuaLaTeX + fontspec constraints, escaping and typography, spacing without magic \vspace, package order, one-page overflow fixes, and the build/verify loop. Use when editing any .tex file, adding a section or macro, changing fonts/packages/layout, fixing an overfull box or compile error, or reviewing a LaTeX diff.
---

# LaTeX practices (this repo)

Engine is **LuaLaTeX** (`% !TEX program = lualatex` in `src/main.tex`). CI compiles with
`-halt-on-error -file-line-error -interaction=nonstopmode`, so any error or unescaped
character breaks the release. Verify locally before committing.

## File boundaries

Respect them; a change in the wrong file is a review finding.

| File | Holds | Never holds |
| --- | --- | --- |
| `src/main.tex` | `\documentclass`, `\usepackage`, font setup, `\input` list | content, macros, lengths |
| `src/config.tex` | page setup, colors, `\hypersetup`, `\titleformat`, lengths, `\newcommand` | `\usepackage`, content |
| `src/sections/*.tex` | content only, via the `\resume*` macros | package loads, macro definitions, raw `\vspace` |

Each section file is `\input` inside `document`: no preamble commands, no
`\begin{document}`, no `\documentclass`. Add a new section by creating
`src/sections/<name>.tex` and adding one `\input{sections/<name>}` line to `main.tex`
in the order it should print.

## Language rules

**Escape these in text:** `\% \& \_ \# \$ \{ \} \textasciitilde{} \textasciicircum{}`,
and `\textbackslash{}`. Unescaped `%` silently eats the rest of the line — the most
common way to lose a bullet's tail without an error. Unescaped `&` inside a
`tabular*` shifts a column; elsewhere it's a hard error.

**Dashes are semantic:** `-` hyphen (`test-to-source`), `--` numeric/date range
(`Aug. 2025 -- Present`, `7--10`), `---` em dash. Never a lone `-` for a range.

**Non-breaking space** `~` where a break reads badly: `Figure~1`, `p99~response`,
`AWS~Lambda`. Ties are cheap; use them for short unit pairs.

**Quotes:** `` `` `` and `''`, never `"`. Ellipsis: `\dots`, not `...`.

**Never use obsolete forms** — they break font selection under `fontspec`:

| Don't | Do |
| --- | --- |
| `\bf`, `\it`, `\sc`, `\rm` | `\textbf{}`, `\textit{}`, `\textsc{}`, `\textrm{}` |
| `$$ … $$` | `\[ … \]` |
| `\centerline{}` | `\begin{center}…\end{center}` |
| `\newline`, `\\` for paragraph breaks | blank line |
| `\usepackage[T1]{fontenc}`, `inputenc` | nothing — LuaLaTeX is UTF-8/OpenType native |

**Prefer semantic macros to inline formatting.** If a section file starts repeating
markup, that's a `\newcommand` in `config.tex`, not copy-paste. Macro names follow the
existing `\resumeX` prefix. Use `\newcommand`, never `\def`; use `\renewcommand` only to
override a known existing command (as `\labelitemii` does).

**End macro-body lines with `%`** when the line break would inject an unwanted space.
Blank lines inside a macro body start a new paragraph — never leave one there.

## Spacing

Named lengths in `config.tex` (`\resumeItemVSep`, `\resumeSubVSep`, `\resumeListVSep`)
are the tuning surface. To change spacing, change a length — do not sprinkle `\vspace`
in section files.

- Vertical gaps between list items: `enumitem` keys (`itemsep`, `topsep`, `parsep`,
  `leftmargin`), not stacked `\vspace`.
- New magic number in `config.tex` → give it a `\newlength` name.
- `\raggedright` is set globally: do not re-justify locally, it reintroduces overfull
  boxes that `microtype` was tuned to avoid.

## Packages

- Load in `main.tex` only, one `\usepackage` per line, options in brackets.
- **`hyperref` stays last** (`% always last` comment is load-bearing). `bookmark`,
  if ever added, is the single exception that goes after it.
- Justify every new package: what it provides, why an existing one can't. `geometry`,
  `titlesec`, `enumitem`, `tabularx`, `microtype`, `xcolor`, `fontawesome5`,
  `polyglossia`, `fontspec` already cover layout, lists, tables, spacing and icons.
- LuaLaTeX-only: use `fontspec`/`polyglossia`, not `babel` + legacy font encodings.
  Don't add a package that requires pdfTeX-only primitives.
- Fonts are loaded by file (`Extension = .otf`, `UprightFont = *-Regular`, …) so the CI
  container resolves them. A new face must exist in `texlive-alpine` or the build fails
  — check before switching.

## PDF output

`\hypersetup` in `config.tex` carries `pdftitle`/`pdfauthor`/`pdfsubject`/`pdfkeywords`.
Keep them current when the CV's content changes; recruiters' ATS reads them.

- `pdf.setminorversion(7)` (LuaLaTeX) / `\pdfgentounicode=1` (pdfTeX fallback) exist so
  the PDF's text extracts cleanly. Don't remove them.
- Every glyph must come from a real text font — text rendered as an image or as a math
  symbol is invisible to text extraction.
- `colorlinks = true` (no boxed rules) is deliberate; keep link color = `accent`.

## Build and verify

```sh
cd src && latexmk -lualatex -file-line-error -halt-on-error -interaction=nonstopmode main.tex
```

Mirrors CI. Then **read the log** — a clean exit is not a clean build:

```sh
grep -nE 'Overfull|Underfull|LaTeX Warning|Font .*Warning' src/main.log
```

Target: zero `Overfull \hbox` (text spilling into the margin), zero undefined
references. `Underfull \vbox` is expected under `\raggedbottom` — ignore it.

Artifacts (`main.aux`, `.log`, `.fdb_latexmk`, `.out`, `.pdf`) are build output; don't
commit them. `latexmk -c` cleans them.

## Fixing overflow (the recurring one)

The CV must stay one page. In order of preference:

1. **Cut words.** Shorter bullet > typographic trick. This is a CV.
2. `~` / rephrase to fix a bad break on a long unbreakable token (URL, `Kubernetes`).
3. Tune the shared length in `config.tex` — affects the whole document consistently.
4. `\hyphenation{}` or `\-` for a specific word TeX won't break.

Never: shrink `\baselineskip` ad hoc, drop the font size below 10pt, widen `geometry`
margins past 0.5in, or wrap content in `\resizebox`. Never silence a box warning
without changing the layout.

## Reading errors

`-file-line-error` prints `file.tex:LINE: message`. Read the *first* error; the rest
cascade.

| Message | Cause |
| --- | --- |
| `Undefined control sequence` | typo, or macro used before `config.tex` defines it |
| `Missing $ inserted` | unescaped `_`, `^`, or `&` in text |
| `Misplaced alignment tab character &` | bare `&` outside a table |
| `Paragraph ended before \x was complete` | blank line inside a macro argument |
| `Package fontspec Error: font not found` | face missing from the TeX distribution |
| output silently truncated | unescaped `%` swallowing the line |

## Before committing

- [ ] `latexmk` run with the CI flags succeeds
- [ ] No `Overfull \hbox`, no `LaTeX Warning`, still one page
- [ ] Escaping checked on new text (`% & _ # $`), ranges use `--`
- [ ] No `\usepackage` outside `main.tex`, no `\vspace`/macro outside `config.tex`
- [ ] `hyperref` still last; `\hypersetup` metadata still accurate
- [ ] Build artifacts not staged
