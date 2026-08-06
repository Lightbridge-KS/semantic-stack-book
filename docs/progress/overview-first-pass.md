---
summary: Progress tracker for the first full writing pass (all 23 chapters) plus GitHub/Netlify publish.
read_when: Resuming writing work on the book; checking what is landed vs pending; before deviating from the approved outline (log it in the Decision Log here).
---

# Overview — First Full Writing Pass

Seeded from the approved plan (2026-08-07). Links up: [VISION](../VISION.md) — invariants
bind every chapter; this tracker never restates them.

## Milestones

- [x] **M0 — Foundations**: this tracker, `references.bib` (real citations), `README.md` — SHA: `1731c0f`
- [x] **M1 — Preface + Part I: The Shift** — SHA: `030e3f3`
  - [x] `index.qmd` (Preface)
  - [x] `contents/shift/history-rhymes.qmd`
  - [x] `contents/shift/attention.qmd`
- [ ] **M2 — Part II: Anatomy** — SHA: _
  - [ ] `contents/anatomy/stack-at-a-glance.qmd` (anchor; Mermaid stack diagram)
  - [ ] `contents/anatomy/semantic-context.qmd`
  - [ ] `contents/anatomy/model.qmd`
  - [ ] `contents/anatomy/harness.qmd`
  - [ ] `contents/anatomy/artifact.qmd`
  - [ ] `contents/anatomy/feedback-loop.qmd` (Mermaid flywheel)
- [ ] **M3 — Part III: Old Principles, New Primitives** — SHA: _
  - [ ] `contents/principles/ssot.qmd`
  - [ ] `contents/principles/owning-the-context.qmd` (Mermaid DIP arrows)
  - [ ] `contents/principles/decisions-not-competence.qmd`
  - [ ] `contents/principles/deep-modules.qmd`
  - [ ] `contents/principles/context-economics.qmd` (Mermaid hierarchy)
  - [ ] `contents/principles/determinism-boundary.qmd`
  - [ ] `contents/principles/proofs-to-confidence.qmd`
  - [ ] `contents/principles/agent-experience.qmd`
  - [ ] `contents/principles/conways-law.qmd`
  - [ ] `contents/principles/aging-gradients.qmd`
- [ ] **M4 — Part IV: The Human Role** — SHA: _
  - [ ] `contents/human/taste-and-verification.qmd`
  - [ ] `contents/human/steering.qmd`
- [ ] **M5 — Part V: Case Study** (first-person) — SHA: _
  - [ ] `contents/case-study/context-castle.qmd` (Mermaid castle-and-proxies map)
- [ ] **M6 — Publish**: GitHub (`Lightbridge-KS/semantic-stack-book`, public) + Netlify (`semantic-stack-lightbridge.netlify.app`) — SHA: _

## Now / Next

- **Now:** M2 — Part II: Anatomy.
- **Next:** M3 — Part III: Principles.

## Confirmed contracts

- Voice: neutral in Parts I–IV; first-person only in the Case Study (VISION, settled 2026-08-07).
- Depth: ~600–1000 words per chapter (user-confirmed 2026-08-07).
- Case study: strategy only (Git/GitHub repos as context castle); never sensitive config, private repo names, or internals.
- Every structural deviation from the approved outline gets a Decision Log entry here.
- Milestone gate: `quarto render` clean before each commit; SHA recorded above after landing.

## Deferred

- CI auto-deploy on push (GitHub Actions); this pass deploys via Netlify CLI manually.
- PDF format (HTML-only for now).
- Cover image.
- Populated glossary / index pages.

## Open questions

- License: content vs code licensing (e.g. CC BY for prose, MIT for snippets) — user taste call, not blocking this pass.

## Decision Log

Evolutionary changes made while writing — *what changed + why*. Structural deviations
from the approved outline land here the moment they're made.

- 2026-08-07 — Tracker created; outline as approved, no deviations yet.
- 2026-08-07 — (M1) Folded Knuth's literate programming into *History Rhymes* as "An
  older rhyme": the economics of a second intelligent reader finally work — semantic
  context as literate programming's wager paying out. Reason: the scaffold's
  existing Knuth citation turned out to be load-bearing, not decoration.
- 2026-08-07 — (M1) Named the human-attention/model-attention trade as the era's
  "unit of account" in *Where Attention Gravitates*, so Part III chapters can refer
  to a single economic frame instead of re-arguing it.
