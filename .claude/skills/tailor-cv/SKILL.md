---
name: tailor-cv
description: Produce a job-specific version of this CV on its own git branch — parse the posting, diff it against the current CV, reorder and rewrite what already exists, and interview the user only for gaps that need new information. Creates a branch and a commit, so invoke ONLY on an explicit request to tailor, adapt, or rewrite the CV for a named role or posting ("/tailor-cv", "tailor my CV for this job", "adapt the resume to this JD", "make a version for this React/Node role"), and only when the posting text or URL is supplied or the user is ready to supply it. Do NOT invoke to merely discuss a job, critique CV wording, or edit a section on request — use `cv-content` for wording and `latex` for typesetting.
---

# Tailor CV to a posting

`main` stays canonical. Every tailored version lives on its own branch and is never
merged back.

## 0. Inputs

Need the posting. Accept pasted text, a file, or a URL (fetch it). If only a role title
was given ("react/node position"), ask for the posting text before anything else — a
title alone can't drive a gap analysis.

Also capture: company name, role title, seniority. Used for the branch name and the
tailoring target.

## 1. Branch first

```sh
git switch -c tailor/<company>-<role>
```

kebab-case, e.g. `tailor/acme-senior-react-node`. Never edit `main` in place. If the
working tree is dirty, stop and ask.

## 2. Extract the posting's demand profile

Read the posting and write down, in the scratchpad:

- **Must-have stack** — exact terms the posting uses (React, Node.js, TypeScript…).
- **Nice-to-have stack.**
- **Domain/problem** — what the team actually builds (payments, streaming, internal
  platform), and the scale if stated.
- **Level signals** — what scope of ownership is expected.
- **Its vocabulary** — the posting's own phrasing, which is the matching surface.

## 3. Gap analysis against the current CV

Read `src/sections/*.tex`. For each must-have and nice-to-have, classify:

| Class | Meaning | Action |
| --- | --- | --- |
| **Covered & prominent** | present and near the top of its section | leave alone |
| **Covered but buried** | present, but late in a list or in an old role | reorder — no question needed |
| **Present but vague** | the work exists, wording hides the match | rewrite — no question needed if the facts are already on the CV |
| **Plausible but absent** | the user likely did this; the CV doesn't say | **ask** |
| **Genuinely absent** | no evidence anywhere | don't invent; note as a gap in the summary |

Produce the classified list before touching any file.

## 4. Apply the straightforward changes directly

No question needed for:

- Reordering `skills.tex` categories and terms so the posting's stack leads.
- Reordering bullets within a role so the matching work comes first.
- Reordering `projects.tex` entries.
- Renaming a technology to the posting's exact canonical term (Postgres → PostgreSQL).
- Splitting an existing bullet that buries the relevant work inside a compound
  sentence.
- Retuning `summary.tex`'s opening line to the role's framing, using facts already on
  the CV.
- Dropping a nice-to-have-irrelevant term to keep keyword density down.

All of these are re-expressing information already on the CV. Just do them.

## 5. Interview — only for real gaps

Use `AskUserQuestion`. Rules:

- **Batch.** Up to 4 questions per call, grouped; don't drip one at a time.
- **Every option must be a concrete candidate answer**, drafted from the user's real
  history on the CV — not "yes/no". The user should be able to pick one and be done.
- **One decision per question.** Header ≤12 chars.
- **Ask only what changes the output.** If both answers produce the same edit, don't
  ask.
- **Never fabricate.** Options are hypotheses to confirm, and every option must be
  something the user could plausibly have done given what's already on the CV. If they
  say no to all of them, the gap stays a gap.

Good shape:

> **Question:** Your React work at Telus is listed as "Built and shipped React-based
> web frontends". What scale can you attach to it?
> **Header:** React scale
> - *"…across 4 apps consumed by 22 backend domains"* — reuses the BFF domain count
>   already on the CV
> - *"…serving ~15k daily users"* — traffic figure
> - *"…shared component library adopted by 3 squads"* — leverage framing
> - *No reliable number* — keep the bullet qualitative

Bad shape: "Do you have React experience?" (already answerable from the CV), "Tell me
about your Node.js work" (open-ended, not a decision).

Typical gap questions worth asking:
- Missing metric for a now-central bullet.
- Whether an unlisted side project / internal tool used the posting's stack.
- Which of two real roles better demonstrates the required scope.
- Depth on a nice-to-have that only appears as a word in `skills.tex`.
- Whether a claimed level matches what the posting expects.

Ask in one or two rounds. If a follow-up depends on an answer, that's a second call —
don't pre-ask hypotheticals.

## 6. Apply the answers

Rewrite through `cv-content`'s rules: verb + what + technology + measurable impact, one
achievement per bullet, canonical technology names, no boilerplate phrasing. Keep the
user's own words for anything factual.

Honesty gate: nothing goes in that the user didn't confirm. A tailored CV that
overstates is worse than one that under-matches — it fails at the interview instead of
at the filter.

## 7. Verify

Per the `latex` skill:

```sh
cd src && latexmk -lualatex -file-line-error -halt-on-error -interaction=nonstopmode main.tex
grep -nE 'Overfull|LaTeX Warning' src/main.log
```

Must still be **one page** with zero overfull boxes. Tailoring adds words — when it
overflows, cut the bullets least relevant to *this* posting first; that's the whole
point of a tailored version.

Update `\hypersetup`'s `pdfsubject`/`pdfkeywords` in `config.tex` to match the target
role.

## 8. Commit and report

One commit on the branch:

```
feat(cv): tailor for <role> at <company>
```

Then report to the user:
- What was reordered or rewritten, and why (mapped to the posting's terms).
- What was added from their answers.
- **Remaining gaps** — must-haves with no evidence, stated plainly. This is the most
  useful part of the output: it tells them what to prepare for the interview or skip.
- Page/build status.

Do not merge to `main`, and do not push unless asked.

## Reusing a branch

If a `tailor/*` branch for the same company already exists, switch to it and update
rather than branching again. To tailor for a new posting, always branch fresh from
`main` — never stack one tailoring on top of another.
