---
ADR: 0001
Title: Record architecture decisions
Status: Accepted
Date: 2026-04-08
Author: Josue Ramirez
---

# ADR-0001: Record architecture decisions

## Status

Accepted — 2026-04-02

## Context
Healing Journal is a solo portforio to showcase software architecture and 
engineering judgement,not just show writen code. I will make decisions that:

- model the development of the project
- are dificult to reverse later
- will be invisible in the code

Without a written recod of these decisions:

- Future-me  will forget *why* I did it in a certain way
- People will see *what* I build but not what I take inconsideration to 
  and my mental process  
- The project will accumulate complexity with out explanation or guidance

Simple inmutable record files will solve this.
## Desicion
I will use **Architecture Decision Records (ARRs)** to document every concerning decision, 
folowing the light version of Michael Nygard's format

### Format
Each ADR is a single Markdown file with the following sections:

- **Status** — Proposed, Accepted, Deprecated, or Superseded by ADR-NNNN.
- **Context** — The forces at play, the problem, the constraints.
- **Decision** — What was decided, stated in active voice.
- **Alternatives considered** — At least one real alternative, with
  a one-line reason it was rejected.
- **Consequences** — Split into Positive, Negative, Neutral, and
  Risks & Mitigations.
### Location and naming

- All ADRs live in `docs/adr/`.
- Filenames use the pattern `NNNN-kebab-case-title.md`, where NNNN
  is a zero-padded sequential number starting at 0001.
- Numbers are never reused, even if an ADR is deprecated.
- A `docs/adr/README.md` index lists all ADRs with their status
  and one-line summary.

### Lifecycle

- ADRs start as **Proposed** when drafted.
- They become **Accepted** once the decision is committed to and
  implemented (or scheduled to be).
- They become **Superseded by ADR-NNNN** when a new ADR replaces
  them. The old ADR is updated *only* to change its status and add
  a link to the superseding ADR. Its body is never edited.
- ADRs are never deleted.

### Stylistic principles to apply in every ADR

### Principle 1: Active voice, present/future tense for the decision
- **Bad:** "It was decided that ADRs would be used."
- **Good:** "I will use Architecture Decision Records."

### Principle 2: First person is fine for solo projects
For a team, "we" is the convention. For a portfolio project, **"I" is more
honest** and reads better. Don't fake a "we" — reviewers can tell.

### Principle 3: One decision per ADR
If you find yourself writing "and also we'll..." in the Decision section, you
have two ADRs. Split them.

### Principle 4: Write it before the code, not after
Retroactive ADRs are rationalizations, not decisions. Real value comes from
writing the ADR *before* you commit to the implementation.

### Principle 5: Length discipline
- ADR-0001 can be 1.5–2 pages because it's establishing the practice.
- Every other ADR should be **1 page or less**.

### Principle 6: Cross-link aggressively
Every ADR that builds on another should reference it: "(see ADR-0007 for the
domain model that motivates this)."

## Alternatives considered
- **No decoumentation.** Rejected: defeats the purpose of the project as a porfolio piece
- **external tool (Notion,etc).** Rejected: dificult for developers knowing if ard event exist
- 

## Consequence
### Positive
- Every significant change is recorded in shell light for  future engineers
- Forces clarification *before* writing code

### Negative
- write ADR takes time - 40 minutes per decision without
 taking count investigation phase
- Tendency to over document everything
