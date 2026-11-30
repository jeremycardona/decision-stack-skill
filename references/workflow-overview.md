# Workflow Overview — The Full Stack

**What it is:** How Design Thinking, Domain-Driven Design, The Lighter Task, and ADRs fit together as a unified approach to building this project.

---

## The Stack

```mermaid
flowchart TB
    subgraph Stack["Framework Stack"]
        L1["Discovery Layer<br/>Design Thinking<br/>Empathize → Define → Ideate → Prototype → Test"]
        L2["Organization Layer<br/>Domain-Driven Design<br/>Strategic: Bounded Contexts · Ubiquitous Language<br/>Tactical: Aggregates · Entities · Value Objects"]
        L3["Construction Layer<br/>The Lighter Task<br/>Base Case → Add Weight → Compile → Iterate"]
    end

    subgraph Companion["Companion Practice"]
        ADR["Architecture Decision Records<br/>Context → Decision → Consequences<br/>Written alongside every layer"]
    end

    L1 -->|Defines the problem| L2
    L2 -->|Models the domain| L3
    L1 -.->|Validates the solution| L3

    ADR -.->|Records decisions from| L1
    ADR -.->|Documents boundaries from| L2
    ADR -.->|Captures weight progression from| L3

    style L1 fill:#2d3748,stroke:#718096,color:#e2e8f0
    style L2 fill:#2d3748,stroke:#718096,color:#e2e8f0
    style L3 fill:#2d3748,stroke:#718096,color:#e2e8f0
    style ADR fill:#2d3748,stroke:#718096,color:#e2e8f0
```

---

## How a Feature Flows Through the Stack

```mermaid
flowchart TB
    START([Need or idea arises]) --> DT1

    subgraph DT["Design Thinking Cycle"]
        DT1[Empathize<br/>Observe users, gather stories]
        DT2[Define<br/>Synthesize → POV problem statement]
        DT3[Ideate<br/>Brainstorm solutions]
        DT4[Prototype<br/>Build low-res to test question]
        DT5[Test<br/>Put in front of users, refine]
        DT1 --> DT2 --> DT3 --> DT4 --> DT5
        DT5 -.->|Reframe| DT2
        DT5 -.->|New ideas| DT3
    end

    DT5 -->|Validated POV| DDD1

    subgraph DDD["DDD Cycle"]
        DDD1[Which bounded context?<br/>Map POV to domain]
        DDD2[Define or refine<br/>ubiquitous language]
        DDD3[Design aggregates<br/>Entities · Value Objects · Events]
        DDD1 --> DDD2 --> DDD3
    end

    DDD3 --> LT1

    subgraph LT["Lighter Task Cycle"]
        LT1[Session 1: Base case<br/>Minimum compilable model]
        LT2[Session 2: Add one plate<br/>Better types or error handling]
        LT3[Session 3: Add one plate<br/>State machine or validation]
        LTN[Session N: Full weight<br/>Production-ready aggregate]
        LT1 --> LT2 --> LT3 --> LTN
    end

    LTN -->|Working software| DT5

    ADR1[ADR written<br/>for each decision] -.-> DT
    ADR2[ADR written<br/>for context boundaries] -.-> DDD
    ADR3[ADR written<br/>for progression steps] -.-> LT

    style START fill:#4a5568,stroke:#718096,color:#e2e8f0
    style DT1 fill:#2d3748,stroke:#718096,color:#e2e8f0
    style DT2 fill:#2d3748,stroke:#718096,color:#e2e8f0
    style DT3 fill:#2d3748,stroke:#718096,color:#e2e8f0
    style DT4 fill:#2d3748,stroke:#718096,color:#e2e8f0
    style DT5 fill:#2d3748,stroke:#718096,color:#e2e8f0
    style DDD1 fill:#2d3748,stroke:#718096,color:#e2e8f0
    style DDD2 fill:#2d3748,stroke:#718096,color:#e2e8f0
    style DDD3 fill:#2d3748,stroke:#718096,color:#e2e8f0
    style LT1 fill:#2d3748,stroke:#718096,color:#e2e8f0
    style LT2 fill:#2d3748,stroke:#718096,color:#e2e8f0
    style LT3 fill:#2d3748,stroke:#718096,color:#e2e8f0
    style LTN fill:#2d3748,stroke:#718096,color:#e2e8f0
    style ADR1 fill:#4a5568,stroke:#718096,color:#e2e8f0
    style ADR2 fill:#4a5568,stroke:#718096,color:#e2e8f0
    style ADR3 fill:#4a5568,stroke:#718096,color:#e2e8f0
```

---

## Decision-Making: Which Framework to Use When

```mermaid
flowchart LR
    Q{What kind of<br/>decision is this?}

    Q -->|"We don't understand<br/>the user or problem"| DT[Use Design Thinking]
    Q -->|"We know the problem<br/>but not how to organize it"| DDD[Use DDD]
    Q -->|"We know what to build<br/>but need to build it"| LT[Use The Lighter Task]
    Q -->|"We chose something<br/>that has trade-offs"| ADR[Write an ADR]

    DT -->|Output: POV| DDD
    DDD -->|Output: Aggregate design| LT
    LT -->|Output: Working code| DONE([Done for now])
    ADR --> DONE

    style Q fill:#4a5568,stroke:#718096,color:#e2e8f0
    style DT fill:#2d3748,stroke:#718096,color:#e2e8f0
    style DDD fill:#2d3748,stroke:#718096,color:#e2e8f0
    style LT fill:#2d3748,stroke:#718096,color:#e2e8f0
    style ADR fill:#2d3748,stroke:#718096,color:#e2e8f0
    style DONE fill:#4a5568,stroke:#718096,color:#e2e8f0
```

---

## Project Structure

The frameworks themselves are documented here. The ADRs live alongside the code.

```
project/
├── docs/
│   ├── frameworks/           ← You are here
│   │   ├── 01-design-thinking.md
│   │   ├── 02-domain-driven-design.md
│   │   ├── 03-the-lighter-task.md
│   │   ├── 04-architecture-decision-records.md
│   │   └── workflow-overview.md
│   └── adr/                  ← Decision records live here
│       └── index.md
├── src/                      ← Rust source (DDD-structured modules)
│   ├── ordering/
│   ├── payment/
│   ├── inventory/
│   ├── customer/
│   ├── character/
│   ├── employee/
│   ├── location/
│   └── ...
├── Cargo.toml
└── ...
```

---

## Working Session Pattern

A typical working session follows this rhythm:

1. **Check-in** — Re-read the last ADR if one was written. Orient to where we are.
2. **Design Thinking (if needed)** — Are we still solving the right problem? Anything new from test feedback?
3. **DDD modeling** — What aggregate are we building? What are its boundaries? What language do we use?
4. **Lighter Task rep** — Write the code. Add one plate. Compile. Test.
5. **ADR (if warranted)** — Did we make a significant choice? Write it down.
6. **Check-out** — Update the ADR index, summarize where we are.

---

## The Long Route

These frameworks are designed for a project that will be built over months and years, not weeks. The trade-off:

| Short-term cost | Long-term gain |
|---|---|
| Frameworks take time to learn and apply | Consistent, predictable decision quality |
| ADRs slow you down on day one | Day-300-you knows why every choice was made |
| DDD modeling adds up-front thinking before coding | The architecture scales without collapsing |
| Lighter Task feels slow on early sessions | No rewrites from lifting too heavy too fast |

This is the Long Route. It's slower in the beginning, faster in the middle, and you can still work with the code at the end.
