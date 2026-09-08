---
name: cv-content
description: What to write in this CV and why — 2026 hiring reality (AI/ATS screening first, human second), bullet formulas, quantification, keyword strategy without stuffing, AI-fluency signals, seniority calibration, what's obsolete, and a pre-send review checklist. Use when adding or rewriting anything in src/sections/*.tex, tailoring the CV to a job posting, judging whether a bullet earns its line, or reviewing CV wording. For LaTeX mechanics, use the `latex` skill instead.
---

# CV content practices (software engineering, 2026)

`latex` skill = how to typeset. This skill = what to say.

## The two readers

1. **A machine, first.** Nearly all mid/large employers run AI-assisted ATS screening;
   rejection happens in under a second, before any human. Enterprise ATS (Workday,
   Greenhouse, Lever) added AI-content classifiers in late 2025 — generic
   LLM-boilerplate phrasing gets scored down into a lower-priority queue.
2. **A human, second, for ~10 seconds.** They scan for three things: **system scale**
   (users, requests, data volume), **decision ownership** (you chose the architecture,
   not just implemented it), and **measurable impact**.

Every edit must survive both. Machine-friendly and human-boring is a rejection; punchy
and unparseable never reaches the human.

## The bullet formula

**Action verb + what you built + technology + measurable impact.**

Answer one question per bullet: *what changed because you were there?*

> Redesigned authentication service using OAuth 2.0 and Redis, reducing login latency
> from 800ms to 90ms for 2M+ daily users.

Rules:
- **Lead with the verb.** Strong, specific: architected, redesigned, shipped,
  standardized, automated, scaled, decommissioned, mentored, migrated, cut. Banned:
  "responsible for", "worked on", "helped with", "involved in", "utilized".
- **One achievement per bullet.** If it needs "and" twice, split or cut it.
- **Name the technology explicitly** — it doubles as the keyword hit.
- **End on the number.** A bullet with no scale and no outcome is a job description,
  not an achievement — cut it or find the number.
- 5–8 bullets for the current role, 3–5 for prior ones, fewer as roles age.

## Quantification

Reach for these when a bullet has no obvious metric:

| Axis | Examples |
| --- | --- |
| Scale | users, RPS, daily requests, data volume, services, repos, domains, team size |
| Performance | p99/p95 latency, throughput, build time, cold start |
| Reliability | uptime, error rate, MTTD/MTTR, defect escape rate |
| Velocity | deploy frequency, lead time, review turnaround, onboarding time |
| Cost | infra spend, license spend, headcount-hours saved |
| Quality | coverage ratio, incidents prevented, flake rate |

Prefer **before → after** ("800ms to 90ms") over a bare percentage. Ranges and
approximations are fine (`~15,000+`, `7--10`) — precision theater is not. Never invent
a number; an honest scale figure beats a fabricated percentage, and you will be asked
about it in the interview.

## Keywords without stuffing

- **Exact, canonical names.** "PostgreSQL" not "Postgres", "Kubernetes" not "K8s",
  "React" not "frontend frameworks". Abbreviation in parentheses if you want both.
- **Mirror the job posting's own vocabulary** when tailoring — that's the matching
  surface — then back each term with a quantified result.
- **A skill must appear in context**, not only in the skills list. A term in `skills.tex`
  with zero support in `experience.tex` reads as padding to a semantic matcher.
- **Density cap.** Keyword stuffing (~7%+ density, repeated term walls, hidden text)
  trips spam heuristics and buries the score. `skills.tex` here is already dense —
  when adding a technology, consider removing a stale one rather than appending.

## AI fluency (2026-specific)

Hiring managers now actively scan for it, and the bar has moved from "uses AI tools" to
"delivered a measured outcome with them".

- Weak: "Used Claude Code and Cursor daily."
- Strong: "Integrated Claude Code into the squad's review loop, automating scaffolding
  and first-pass review and cutting context-switching overhead across 3 services."

Applies to both consuming AI tooling and building AI systems (LLM APIs, MCP, RAG,
vector stores). At least one bullet should carry it; more than two starts reading as a
theme rather than a skill unless applying to AI-specific roles.

## Seniority calibration

Impact scope must match the title claimed:

| Level | Scope the bullets should show |
| --- | --- |
| Mid | feature/system ownership, delivered on a team |
| Senior | system and team level — design decisions, cross-service work, mentoring |
| Staff+ | org-wide, cross-team, standards and platform leverage; depth supports, doesn't dominate |

Overreaching ("architected the platform" for a ticket-taking role) is the fastest
credibility loss in an interview. Under-claiming is equally costly — surface
architecture and leadership work that got buried in implementation detail.

## Structure and what's obsolete

Current section order (`heading → summary → skills → experience → projects →
education → languages`) is deliberate: skills before experience feeds the scanner and
the recruiter's first look. Keep experience reverse-chronological.

**Summary:** 3–4 lines. Level + years + primary domain + what you actually do. Not an
objective, never "seeking opportunities to leverage".

**Cut on sight:**

| Out | Why |
| --- | --- |
| Objective statements | wasted lines, zero keyword value |
| "References available upon request" | assumed; they'll ask |
| Photo, skill-rating bars, icon grids, columns | unparseable, no information content |
| Soft-skill adjectives ("passionate", "team player", "detail-oriented") | unverifiable filler |
| Pre-2015 roles in full detail | compress to one line or drop |
| GPA (once past ~3 years experience), high school | noise |
| Full street address | city + region is enough |

**Length:** one page. This CV is one page by design — see the overflow ladder in the
`latex` skill (cut words first). Two pages only if the extra page is all quantified
senior/staff impact, never to fit older roles.

**Links:** every link in `heading.tex` must resolve and must show evidence. A GitHub
profile with real commit history, a README that explains the architecture, or a live
deploy is the one signal AI-generated applications can't fake. A dead or empty link is
worse than no link.

## Tailoring to a posting

Don't rewrite the whole CV. Change the smallest surface:

1. `summary.tex` — align the opening line to the role's framing.
2. `skills.tex` — reorder categories so the posting's stack leads; add exact terms it
   names *if true*, drop irrelevant ones to keep density down.
3. `experience.tex` — reorder bullets within a role so the matching work is first.
4. Leave dates, titles, and companies alone.

Keep `main` as the canonical version; tailor on a branch if the change is throwaway.

## Anti-boilerplate

LLM-default phrasing is a scored negative in 2026 ATS and instantly visible to humans.
Avoid: "leveraged", "spearheaded" (in every bullet), "cutting-edge", "robust and
scalable solutions", "seamlessly integrated", "in today's fast-paced environment",
tricolons of adjectives, and em-dash-heavy rhythm. Concrete nouns and numbers read as
human because only the person who did the work knows them.

## Review checklist

- [ ] Every experience bullet has a number or a named scale
- [ ] Every bullet leads with a strong verb; no "responsible for"
- [ ] Technologies named exactly and canonically
- [ ] Each skill in `skills.tex` appears in context somewhere in experience/projects
- [ ] At least one AI-fluency bullet with an outcome, not a tool list
- [ ] Claimed scope matches the claimed level
- [ ] No objective, no soft-skill filler, no obsolete sections
- [ ] Links resolve and lead to real evidence
- [ ] Still one page (`latex` skill: build + overfull check)
- [ ] Nothing you can't defend in an interview

## Source note

2026 hiring-trend material is dominated by resume-tool SEO content with weak
methodology. The claims above are the ones that recur across independent sources and
match observable ATS behavior. Treat specific statistics as directional, not precise,
and prefer the underlying mechanism (machine screens first, human scans for scale and
impact) over any single quoted number.
