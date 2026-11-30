# Design Thinking — Discovery Layer

**Source:** Stanford d.school / Hasso Plattner Institute of Design
**Layer Role:** Understand the problem and the people we're designing for.
**Applies to:** Feature discovery, customer experience design, role & interface design, problem reframing.

---

## Core Philosophy

> "To create meaningful innovations, you need to know your users and care about their lives."

Design Thinking is a human-centered, iterative method for solving complex problems. It insists that you understand the people you're designing for *before* you commit to a solution. In the context of this project — a hybrid internet cafe + online store with RPG-inspired roles and customer tiers — it ensures every feature is grounded in real human need, not architectural speculation.

---

## The Five Modes

### 🔍 Empathize
Understand your users through observation, engagement, and immersion.

- **Observe** — Watch behavior in context. Notice the disconnect between what people say and what they do.
- **Engage** — Have conversations, not interviews. Ask "why?" until you hit something real.
- **Watch & Listen** — Have users walk through their tasks physically. Let artifacts and environment prompt deeper questions.

### 🎯 Define
Synthesize findings into a meaningful, actionable problem statement — your **Point of View** (POV).

A good POV:
- Provides focus and frames the problem
- Inspires your team
- Saves you from building something that tries to be everything to everyone

Structure: **[User] needs [need] because [insight]**

### 💡 Ideate
Go wide. Generate a broad range of possibilities before narrowing.

- Defer judgment — separate generation from evaluation
- Use "How Might We..." questions as springboards
- Brainstorm, bodystorm, mindmap, sketch
- Carry multiple ideas forward, not just one consensus pick

### 🛠 Prototype
Build to think. Create low-resolution, cheap artifacts that answer specific questions.

- A prototype can be a wall of post-its, a storyboard, a role-play, or a minimal UI
- Identify a variable — what are you actually testing with this prototype?
- Don't get attached. Build fast, learn faster.

### 🧪 Test
Put prototypes in front of users. Listen more than you explain.

- Show, don't tell — let the user interpret the prototype
- Test as if you know you're wrong
- Ask users to compare multiple options
- Refine your solution AND your POV

---

## Process Flow

```mermaid
flowchart TB
    E[Empathize<br/>Observe · Engage · Immerse]
    D[Define<br/>Synthesize → POV]
    I[Ideate<br/>Generate → Diverge]
    P[Prototype<br/>Build → Learn]
    T[Test<br/>Validate → Refine]

    E --> D
    D --> I
    I --> P
    P --> T

    T -.->|Reframe POV| D
    T -.->|New ideas| I
    T -.->|Refine prototype| P

    style E fill:#2d3748,stroke:#718096,color:#e2e8f0
    style D fill:#2d3748,stroke:#718096,color:#e2e8f0
    style I fill:#2d3748,stroke:#718096,color:#e2e8f0
    style P fill:#2d3748,stroke:#718096,color:#e2e8f0
    style T fill:#2d3748,stroke:#718096,color:#e2e8f0
```

> **Note:** This is not a strict linear pipeline. You cycle through modes. Early cycles are broad (what's the right problem?), later cycles narrow (is this the right detail?).

---

## Application to This Project

| Phase | What it looks like here |
|---|---|
| Empathize | Talk to real customers in their context. Watch how they order, pay, wait. Talk to staff about friction points. Interview online buyers. |
| Define | "The Counter Staff member needs a simplified interface that maps to their shift role because they rotate between stations and can't afford context-switch overhead." |
| Ideate | Brainstorm role-specific UI concepts. How might we make a Packer's screen nothing but scan, weigh, label? How might a VIP feel recognized without awkwardness? |
| Prototype | A paper mockup of the Cashier interface. A role-played customer interaction with tier behaviors. A terminal rep of a single order flow. |
| Test | Put the paper mockup in front of an actual counter worker. Watch where they hesitate. Ask why. |

---

## Interfacing with Other Layers

| Layer | Relationship |
|---|---|
| **DDD** | Design Thinking defines *what problem* to solve; DDD defines *how to model* the domain that solves it. Empathy insights directly inform bounded context boundaries. |
| **The Lighter Task** | Each Design Thinking cycle produces a problem small enough to attack with a lightweight base case. Test feedback drives the next iteration. |
| **ADRs** | Key decisions made during Define (POV framing) and Test (POV reframing) should be recorded as ADRs so future-you knows why the problem scope shifted. |

---

## References

- Stanford d.school Design Thinking Process Guide: https://web.stanford.edu/~mshanks/MichaelShanks/files/509554.pdf
- "Change by Design" — Tim Brown, IDEO
- "Design Thinking: Understanding the Process" — d.school bootcamp bootleg
