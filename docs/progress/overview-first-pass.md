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
- [x] **M2 — Part II: Anatomy** — SHA: `6ac5002`
  - [x] `contents/anatomy/stack-at-a-glance.qmd` (anchor; Mermaid stack diagram)
  - [x] `contents/anatomy/semantic-context.qmd`
  - [x] `contents/anatomy/model.qmd`
  - [x] `contents/anatomy/harness.qmd`
  - [x] `contents/anatomy/artifact.qmd`
  - [x] `contents/anatomy/feedback-loop.qmd` (Mermaid flywheel)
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

- **Now:** M3 — Part III: Principles (III.1–III.5, then III.6–III.10).
- **Next:** M4 — Part IV: The Human Role.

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
- 2026-08-07 — (M2) Added an "Using the analogy honestly" section to the anchor
  chapter, stating the computing analogy's three failure points (stochastic
  processor, steering memory, OS that spawns processors). Reason: an analogy this
  load-bearing needs declared limits or careful readers will distrust the whole frame.
- 2026-08-07 — (M2) Introduced "negative marginal value" as a named property of
  context in *Semantic Context*. Reason: the concept recurs in at least three
  Part III chapters; naming it once in Anatomy lets them reference instead of re-derive.
- 2026-08-07 — (M2) Framed the flywheel's distillation step as *editorial, not
  mechanical* — bridging directly into Part III/IV themes of judgment. Reason:
  keeps the anatomy honest about where automation ends.
