# NexusBank

**From Developer to Software Architect: Practical Software Design in the Age of AI**

NexusBank is an educational software architecture project by Ant101. It uses
an illustrative banking system to connect architectural decisions with
hands-on development. The series approaches the same system from two
perspectives: a developer implementing and testing features, and an architect
considering boundaries, quality requirements, and trade-offs.

> **Project status:** The current materials describe the proposed design and
> learning roadmap. A runnable NexusBank banking application has not yet been
> implemented here. This is a learning project, not production banking software.

## What you'll learn

- Reason about architecture in context rather than choosing a pattern by trend.
- Model system context, containers, components, and a sample deposit flow.
- Design around business capabilities and make dependencies explicit.
- Evaluate operational, structural, security, integrity, and auditability
  requirements and their trade-offs.
- Record decisions and their consequences using Architecture Decision Records
  (ADRs).
- Use AI as an assistant while people remain responsible for reviewing and
  verifying its output.

## Proposed architecture

The initial system is planned as a **modular monolith** for branch teller
workflows, organized around capabilities such as customers, accounts,
transactions, and compliance. The illustrative design includes a browser-based
teller interface, a Java core application, and JDBC persistence.

For the core ledger, the design prioritizes **data integrity and auditability**
over raw low latency. One proposed deposit flow commits the account, ledger, and
audit changes together before reporting success. These are design goals that
must be implemented and verified, not guarantees of the current project.

To make the wiring and boundaries visible, the initial application is planned
for **Java 21+ without external frameworks**. It will explore the JDK's HTTP
server, JDBC, explicit dependency wiring, and the Java Platform Module System
(JPMS). Module exports can protect non-exported internals, but cannot prevent
every form of coupling. This framework constraint applies to the banking
application, not to the tools used to build the presentation.

## Learning roadmap

| Stage | Focus |
| --- | --- |
| 1 | Architectural thinking: system context, quality characteristics, domain boundaries, and decision records. |
| 2 | Explore layered architecture, then build a modular monolith with explicit wiring and compile-time module boundaries. |
| 3–4 | Explore event-driven design and high-throughput scaling, including simulated fraud detection and alerts. |
| 5–6 | Explore a distributed ecosystem with simulated mobile, ATM, and interbank wire channels. |

Later stages are educational goals; their implementation details may evolve as
the project develops.


