---
name: decision-stack
description: >-
  Decision and construction method for any product or feature: Design Thinking
  (discovery) -> Domain-Driven Design (organization) -> The Lighter Task
  (construction), with Architecture Decision Records (ADRs) for every significant
  choice. Use when starting a feature, modelling a domain, deciding between
  options, or planning incremental build steps. Reference docs in references/.
---

# decision-stack

Work in this order. Do not skip a layer, and do not write code while the problem is undefined.

## Step 0: pick the layer

- We don't understand the user or the problem -> **Design Thinking** (references/01-design-thinking.md)
- We know the problem but not how to organize it -> **DDD**, strategic first (contexts, ubiquitous language), then tactical (aggregates) (references/02-domain-driven-design.md)
- We know what to build -> **The Lighter Task**: base case, add one weight, compile, repeat (references/03-the-lighter-task.md)
- We chose something with trade-offs -> write an **ADR** (references/04-architecture-decision-records.md)

Full chain and session pattern: references/workflow-overview.md.

## Design Thinking

Empathize (watch real users), Define (a Point of View: "[User] needs [need] because [insight]"), Ideate ("How might we..."), Prototype the cheapest thing that answers one question, Test with real users.

## ADRs

Write one when a decision affects several contexts, is hard to reverse, had real alternatives, or sets a boundary. Template: Status, Context, Decision, Consequences, Alternatives Considered. Status moves Proposed -> Accepted | Rejected | Superseded.

## Rules

- Every rep must compile: if a change breaks the build, it is too heavy; step back one weight.
- Safety > Functionality > Intuition.
- Design discussion before technology choices.
