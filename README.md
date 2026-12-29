# Enterprise Architecture Case Study: Banking

[Leia em português](README.pt-BR.md)

Enterprise architecture challenge for a bank whose portfolio is mostly credit, with capabilities built in silos and little reuse across products. The analysis goes from the business problem to the target architecture and migration plan, using TOGAF ADM, Domain-Driven Design (DDD), and Architecture Decision Records (ADRs).

This repository contains architecture documentation, not application code. The detailed documents are in Portuguese.

## The Problem

- Capabilities built in silos, with low reuse
- Legacy systems affecting the value chain
- Difficulty evolving and launching new products
- An open question: would buying a Core Banking platform solve part of this?

## The Decision

Two scenarios were evaluated: **Payment Accounts** and **Cashback with Partners**.

[ADR-002](docs/adr/ADR-002-decisao-cenario-transformacao-arquitetural.md) adopts **Cashback with Partners** as the first transformation scenario. The reason is architectural, not commercial: it addresses the existing bottlenecks while reusing the Customer, Product, and Transaction capabilities. Core Banking remains a separate decision, to be assessed through a capability fit/gap analysis.

| Bottleneck | Architectural response |
| --- | --- |
| Siloed capabilities | Reusable Building Blocks |
| Low reuse | Shared Customer, Product, and Transaction capabilities |
| Legacy dependency | Anti-Corruption Layer (ACL), adapters, and coexistence |
| Implicit integrations | APIs, events, and contracts |
| Coupled rules | Explicit Rules and Eligibility |
| Heterogeneous partners | Partner Management and adapters |

## The Transition

```text
AS-IS -> TA-1 Isolation -> TA-2 Benefits + Rules -> TA-3 Eligibility + Partner -> TA-4 Consolidation -> TO-BE
```

Transition architectures avoid a big bang replacement of the legacy systems.

## Main Artifacts

| Topic | Documents |
| --- | --- |
| Strategy and Motivation | [Payment Accounts](docs/TOGAF/01-strategy-motivation/strategy-motivation-cenario-1-conta-pagamentos.md), [Cashback](docs/TOGAF/01-strategy-motivation/strategy-motivation-cenario-2-cashback.md) |
| Business Architecture | [Payment Accounts](docs/TOGAF/02-business-architecture/business-architecture-conta-pagamentos.md), [Cashback](docs/TOGAF/02-business-architecture/business-architecture-cashback-parcerias.md) |
| Requirements | [Functional](docs/requisitos/requisitos-funcionais.md), [Non-functional](docs/requisitos/requisitos-nao-funcionais.md) |
| Domain (DDD) | [Bounded Contexts](docs/dominio/bounded-contexts-geral-e-cenarios.md), [Context Map](docs/dominio/context-map-as-is-e-cenarios.md), [Ubiquitous Language](docs/dominio/linguagem-ubiqua.md) |
| Architecture | [AS-IS](docs/arquitetura/arquitetura-atual-as-is.md), [Bottlenecks and TO-BE](docs/arquitetura/estrangulamentos-to-be-arquitetura-intermediaria.md), [Building Blocks](docs/arquitetura/building-blocks-cashback-parcerias.md) |
| Decisions | [ADR-001](docs/adr/ADR-001-cenarios-conta-pagamentos-cashback.md), [ADR-002](docs/adr/ADR-002-decisao-cenario-transformacao-arquitetural.md), [Architecture board](docs/banca-arquitetura-ia/banca-arquitetura-cenarios.md) |
| Proposals | [AIP-001](docs/aip/AIP-001-conta-de-pagamentos.md), [AIP-002](docs/aip/AIP-002-cashback-parcerias.md) |
| Implementation and Migration | [Implementation Architecture](docs/TOGAF/05-implementation-migration/implementation-architecture-togaf.md), [Migration Plan](docs/TOGAF/05-implementation-migration/migration-plan-togaf.md) |

## About the AIPs

An **Architecture Improvement Proposal (AIP)** is a convention created for this project, inspired by Bitcoin Improvement Proposals. An AIP proposes a change, and an ADR records the decision. It is not an official TOGAF artifact.
