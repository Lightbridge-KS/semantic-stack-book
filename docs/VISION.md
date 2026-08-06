---
summary: Direction and non-negotiable invariants for The Semantic Stack book.
read_when: Before adding, removing, or reordering chapters; before writing chapter prose; when deciding whether material belongs in the conceptual spine or the case study.
---

# Vision — The Semantic Stack

*Principles and Primitives for Engineering with AI Agents.*

## Direction

A book that names the components of the new machinery of software-making — semantic
context, model, harness, artifact, and the feedback loop between them — and argues
one thesis: **the durable principles of programming survive the agentic era,
transposed into new primitives.** SSOT becomes canonical homes and proxies;
dependency inversion becomes owning the context; DRY becomes decisions-not-
competence; deep modules become skills; memory hierarchy becomes context economics.

The book exists first to deepen, sharpen, and widen the author's own framing —
and, through that, to serve any human or AI who engineers with agents.

## Audience

Two audiences, one surface:

- **Humans** who build with AI agents and want a principled frame, not a tool tour.
- **AI agents** — the book is written to be loaded as context. Chapters must be
  self-contained enough to be excerpted into a context window and still carry
  their meaning.

## Non-negotiable invariants

1. **Principles over primitives.** The conceptual spine (Parts I–IV) must survive
   any single harness, model, or vendor. Harness-specific, perishable material is
   quarantined into the clearly-dated Case Study part — never woven into the spine.
2. **Decisions, not competence.** The book never re-teaches what capable models
   already know (how to code, how to reason). It records framings, criteria, and
   conventions — the things no model can learn from pretraining.
3. **Every claim cashed.** Each principle chapter grounds itself in at least one
   worked, real example. No principle ships as pure assertion.
4. **Self-demonstrating.** The book is written with the workflow it describes —
   human authoring context and steering, agent drafting, human exercising taste —
   and says so where it matters.
5. **History rhymes, honestly.** Old principles are credited to their sources
   (Ousterhout, Karpathy, Conway, Sutton, Clean Architecture lineage). The book
   claims transposition, not invention.
6. **Two audiences, one surface.** Structure and prose must serve a human reading
   linearly and an agent loading one chapter cold.

## Settled decisions

- **Voice** (settled 2026-08-07): neutral voice throughout the spine (Parts I–IV);
  first-person in the Case Study, where the author's lived experience is the
  evidence.
- **Case-study exposure** (settled 2026-08-07): the author's sensitive config is
  never included — no private repo contents, names, or internals. The *strategy*
  is fair game and is folded into the case study: Git and GitHub repos as the
  context castle — canonical, versioned homes for context, proxied into each
  harness.

## Success criteria

- The author can hand this book to a colleague starting agentic engineering and
  have it replace a semester of scattered blog posts.
- An agent given one chapter as context behaves measurably closer to the book's
  conventions.
- Rereading in two years, the spine still holds even if every named tool has been
  replaced.
