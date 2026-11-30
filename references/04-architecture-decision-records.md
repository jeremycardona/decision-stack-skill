# Architecture Decision Records — The Ship's Log

**Source:** Michael Nygard, "Documenting Architecture Decisions" (2011), ThoughtWorks Radar
**Layer Role:** Capture the context, rationale, and consequences of every significant architectural decision.
**Applies to:** Any decision that has lasting impact — bounded context boundaries, aggregate design, technology choices, pattern selections.

---

## Core Philosophy

> "Why did we do it this way?"

Six months from now, you will look at a piece of code and wonder. If you're lucky, you remember. If you wrote an ADR, you *know*. ADRs are **decision archaeology for future-you** — a record not just of *what* was decided but *why*, and what alternatives were considered and rejected.

On a long-lived, complex project built solo, ADRs serve a second purpose: they are a **thinking tool**. The act of writing an ADR forces you to articulate trade-offs you were holding implicitly. The structure itself prompts you to consider alternatives you might have skipped.

---

## ADR Structure

Every ADR follows the same lightweight template:

```yaml
# ADR-NNNN: Title

## Status
Proposed | Accepted | Deprecated | Superseded by ADR-NNNN

## Context
What's the problem? What constraints do we have? What background does the reader need?

## Decision
What did we decide? What does the change look like?

## Consequences
What becomes easier? What becomes harder? What trade-offs did we accept?

## Alternatives Considered
- Option A (pros/cons)
- Option B (pros/cons)
- Why the chosen option won
```

---

## ADR Lifecycle

```mermaid
flowchart LR
    P[Proposed] -->|Reviewed & accepted| A[Accepted]
    P -->|Rejected| R[Rejected]
    A -->|New context emerges| S[Superseded]
    A -->|No longer relevant| D[Deprecated]
    S --> N[New ADR]
    D -.->|May be revived| P

    style P fill:#2d3748,stroke:#718096,color:#e2e8f0
    style A fill:#2d3748,stroke:#718096,color:#e2e8f0
    style R fill:#2d3748,stroke:#718096,color:#e2e8f0
    style S fill:#2d3748,stroke:#718096,color:#e2e8f0
    style D fill:#2d3748,stroke:#718096,color:#e2e8f0
    style N fill:#2d3748,stroke:#718096,color:#e2e8f0
```

---

## When to Write an ADR

Write an ADR when any of these are true:

- The decision affects multiple bounded contexts
- The decision is hard to reverse (cost > 1 week to undo)
- You chose between two or more genuinely viable alternatives
- You established or changed a network of bounded contexts
- You added a dependency (library, service, tool)
- You defined or refined the ubiquitous language
- You chose an aggregate boundary or consistency model
- You made a trade-off that future-you might question

**When NOT to write an ADR:**
- Personal coding style preferences (tabs vs spaces)
- Trivial implementation details for a single function
- Temporary decisions that will be reverted in days

---

## ADR Numbering & Storage

```
docs/adr/
├── index.md                    # Master list with status summary
├── adr-0001-initial-project-scope.md
├── adr-0002-primary-language.md
├── adr-0003-bounded-context-customer-and-character.md
└── ...
```

Number sequentially. Never reuse a number. Use lowercase-hyphenated filenames matching the title.

The `index.md` serves as an at-a-glance map:

```markdown
# Architecture Decision Records

| # | Title | Status | Date |
|---|---|---|---|
| 0001 | Initial Project Scope | Accepted | 2026-05-26 |
| 0002 | Primary Language | Accepted | 2026-05-26 |
| 0003 | Separate Customer and Character Bounded Contexts | Accepted | 2026-05-27 |
| 0004 | Pricing as a Service vs Aggregates | Proposed | 2026-05-28 |
```

---

## Context Map + ADRs

```mermaid
flowchart TB
    subgraph Context_Map["Bounded Context Map"]
        C1[Ordering] --- C2[Payment]
        C2 --- C3[Inventory]
        C1 --- C4[Customer]
        C4 --- C5[Character]
        C3 --- C6[Location]
    end

    subgraph ADR_Log["ADR Log"]
        A1[ADR-0001<br/>Initial scope]
        A2[ADR-0003<br/>Customer vs Character boundary]
        A3[ADR-0007<br/>Inventory consistency model]
        A4[ADR-0012<br/>Pricing rule evaluation]
    end

    C1 -.-> A2
    C4 -.-> A2
    C5 -.-> A2
    C3 -.-> A3

    style Context_Map fill:#2d3748,stroke:#718096,color:#e2e8f0
    style ADR_Log fill:#2d3748,stroke:#718096,color:#e2e8f0
    style A1 fill:#2d3748,stroke:#718096,color:#e2e8f0
    style A2 fill:#2d3748,stroke:#718096,color:#e2e8f0
    style A3 fill:#2d3748,stroke:#718096,color:#e2e8f0
    style A4 fill:#2d3748,stroke:#718096,color:#e2e8f0
```

---

## Example: First ADR for This Project

```markdown
# ADR-0001: Framework Stack for Project Decision-Making

## Status
Accepted

## Context
This project is a long-lived, complex hybrid cafe + online store built from scratch.
We need decision-making frameworks that guide how we discover problems, organize
domain knowledge, and construct solutions. Without explicit frameworks, decisions
become ad-hoc and inconsistent over time.

## Decision
Adopt a three-layer framework stack with a companion practice:

1. **Design Thinking** (Stanford d.school) — discovery layer
2. **Domain-Driven Design** (Evans) — organization layer
3. **The Lighter Task** (progressive overload heuristic) — construction layer
4. **Architecture Decision Records** (Nygard) — companion logging practice

See `docs/frameworks/` for detailed reference guides.

## Consequences
Positive:
- Every decision can be traced to which framework guided it
- Consistent vocabulary for discussing trade-offs
- Frameworks are documented, so they're explicit and examinable

Negative:
- Upfront investment in learning/following frameworks
- Risk of dogmatic adherence — frameworks are tools, not rules

## Alternatives Considered
- No frameworks (rejected: ad-hoc decisions don't scale to long-lived projects)
- Only Design Thinking (rejected: lacks architectural guidance)
- Scrum/Agile ceremonies (rejected: focuses on process, not domain model)
```

---

## Interfacing with Other Layers

| Layer | Relationship |
|---|---|
| **Design Thinking** | Record the POV shifts. "ADR-0013: Reframed employee interface problem from 'faster checkout' to 'reduced context-switching between stations'" |
| **DDD** | Every bounded context boundary should have an ADR. Every aggregate design choice deserves at least consideration for one. |
| **The Lighter Task** | Record the weight progression. "ADR-0008: Chose initial `String`-based `OrderId` knowing we'd newtype later per The Lighter Task." |

---

## Principles to Hold

1. **Write them in the moment.** A week later, you've already forgotten the alternatives you considered. Write the ADR *when you make the decision*, not when you clean up.
2. **Keep them lightweight.** One paragraph per section is often enough. They're not essays.
3. **Supersede, don't delete.** When a decision is out of date, mark it Superseded by ADR-NNNN. The old record still holds context.
4. **Link to code where useful.** A reference to a specific module or file makes the ADR actionable.
5. **Don't ADR everything.** The litmus test: "Will future-me care about this six months from now?" If no, skip it.

---

## References

- Michael Nygard — "Documenting Architecture Decisions" (original blog post, 2011)
- ThoughtWorks Technology Radar — ADRs appear in multiple editions
- Joel Parker Henderson — "ADR GitHub organization" (templates and tooling)
- https://adr.github.io/
