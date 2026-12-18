# CLAUDE.md

Agent context for working on the `spii-1a-values-and-principles` repository.

## What this repo is

The feedback and issue tracker for SPII deliverable 1A, Values and Principles — and, since
2026-09-17, also the home of the deliverable's actual content: `index.html` carries the outcome
table (three values, five principles, version July 8, 2026), a journalistic story on how it was
formed from a July 1, 2026 national consultation, the earlier draft maturity matrix this
framework grew out of, and a full transparency archive of every source file under
`data/consultation/` (originals plus converted `.md`/`.csv`/`.pdf` copies). See
`data/consultation/README.md` for what's in the archive and how the conversions were made, and
`data/README.md` for the maturity-matrix CSV's own provenance. Since 2026-09-29 it also carries a
draft POSI+SPII merged v0.5 proposal (the SPII principles presented as an extension of POSI v2.0; since the working group's 2026-10-01 decision, POSI v2.0 itself is the official framework in the 1B tool and POSI+SPII is to be discussed with the POSI community): an overlap
analysis, the merged 37-principle framework and its four-level maturity matrix, in the `#posi-spii`
and `#posi-spii-maturity-matrix` sections, with `data/posi-spii/*.csv` as their source of truth — see
`data/posi-spii/README.md`. `.claude/skills/spii-maturity-levels/SKILL.md` is the guidance used to
write level descriptions; use it for any further level text. Application code beyond this static
page is still out of scope.

## Two pages (2026-12-18)

`index.html` shows the principles SPII uses: POSI v2.0 with the three complementary SPII principles, with for each
POSI principle its level descriptions, ideas and examples. It renders them from the framework file of the Principles
Alignment Self-Assessment Tool (`spii-1b-principles-alignment-tool/data/frameworks/posi-v2.0.json`), so the page and
the tool show the same texts: change the texts there. Everything about the process is on `archive.html` ("How it
was made"): the outcome of the July 2026 consultation, the story, the POSI+SPII v0.5 proposal and both maturity
matrices, and the source archive. `index.html` sends old links to those sections (`#outcome`, `#posi-spii`, …)
there. The page opens with *Why these principles* (the purpose, the choice for POSI after the consultation, the tool, SPII's help texts) and shows first the principles SPII added, then POSI's sections; the tags *POSI v2.0* and *Added by SPII* keep POSI's own text apart from SPII's additions and help. Both pages have the design system's Contents button (`SPII.toc`, `data-spii-toc`). Keep the AI disclosure
on both pages.

## Issue template

`.github/ISSUE_TEMPLATE/feedback.yml` collects name, organisation, role, and "representing
infrastructure" alongside the feedback itself, so the origin of each issue stays traceable. See
`AGENTS.md` for how to process incoming issues.

## Way of working

See the "Way of working" section on
[spii-overview](https://surf-ori.github.io/spii-overview/#way-of-working) for the full process: a
curator triages each issue and records the outcome (accepted, rejected, or already covered)
directly on the issue with a short rationale before closing it. Curators are not yet assigned for
this deliverable. Until one is, leave issues open for a human curator rather than closing them on
your own judgement.

## AI-generated content

If an agent drafts a closing comment or decision on an issue here, that comment is
public-interest text about a policy deliverable. Follow the `eu-ai-act-transparency-label-for-ai-generated-content` skill:
say plainly in the comment that it was drafted with AI assistance, mirroring the disclosure
already on the spii-overview page. `index.html` itself carries the same kind of disclosure
(`.ai-disclosure` badge in the hero) for its own AI-drafted "how these were formed" story — update
its wording, not remove it, once a named person has actually reviewed that text end to end.

## Conventions

- English throughout.
- No code changes are expected in this repo beyond `.github/` configuration and these context
  files.

## Look and navigation

`index.html` loads the [SPII design system](https://surf-ori.github.io/spii-design-system/) (`spii.css`, `spii-nav.js`): the shared top bar with the menu to the other SPII sites and the theme choice, the floating Feedback button (it opens `.github/ISSUE_TEMPLATE/feedback.yml` with the text in the `feedback` field), the favicon and this deliverable's hexagon and accent colour (`data-accent` on `<html>`). The page's own dark tokens apply under `:root[data-theme="dark"]` and, for "system", under the dark-mode media query. Without the design system the page keeps working in the SPII green.
