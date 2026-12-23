# Editorial brief — *Enterprise AI Governance Handbook*

| Field | Value |
| --- | --- |
| Status | **Approved** — Gate 1, 2026-12-23 |
| Version | 0.1 |
| Date | 2026-12-23 |
| Repository | `handbook-enterprise-ai-governance` |
| Catalog slug | `enterprise-ai-governance-handbook` |
| Cross-book key | `AIG` |
| Decision owner | Project owner |
| Related documents | [Outline](outline.md) · [`AGENTS.md`](../../AGENTS.md) |

## 1. Approval status

The owner chose the titles of the AI trilogy and created its three repositories on 2026-12-23, and asked for
the books to be written. Merging the pull request that adds this brief and its outline approves both (Gates
1 and 2). It approves no chapter text.

## 2. Purpose

This is the first book of an AI trilogy that follows the architecture and security trilogies. Its subtitle
is *Strategy, Platforms and Assurance*. Chapter 22 of the *Enterprise Architecture Handbook* gives
enterprise AI one chapter: strategy, portfolio, governance, shared platforms and AI in the architecture
practice. That places AI in the enterprise but does not design how it is directed. This book does: which AI
the enterprise wants, which uses it funds, who decides and under which rules, what every AI system shares,
and how the enterprise proves that it all works.

The *AI Systems Architecture Handbook* (key `AIS`) designs one AI system inside these rules. The *AI
Software Engineering Handbook* (key `AIE`) builds the software. This book sets the policy, the tier, the
platform and the evidence that both of them use.

The trilogy has one book per level: enterprise, solution and software. This one works at the enterprise
level, beside the *Enterprise Architecture Handbook*. The level orders the trilogy; it is not part of the
title.

## 3. Reader and reader promise

**Primary readers:**

- enterprise architects and heads of architecture;
- chief AI, data and technology officers;
- AI governance, risk, compliance and audit professionals;
- portfolio, product and platform leaders who fund or run AI;
- solution and software architects who must work inside AI rules.

Readers know the basics of software delivery and have used an AI assistant. No machine learning background,
vendor, cloud provider or industry is assumed.

**After reading, the reader can:**

1. set an AI strategy with an explicit ambition, principles and sourcing posture;
2. build a capability model, a value case and a funded portfolio of use cases;
3. set up an AI governance operating model and an AI management system;
4. inventory, classify and assess AI systems against regulation and enterprise risk tiers;
5. define the shared platform, knowledge foundations, sourcing and agent architecture;
6. govern, audit, measure and evolve AI across the enterprise.

**Reader promise.** *This book teaches how to direct AI across an enterprise, from strategy to evidence, so
that good uses scale and unacceptable ones stop.*

## 4. Scope

**In scope:**

- Strategy and Direction: Enterprise AI Foundations, AI Strategy and Ambition, AI Capability Model and
  Maturity, AI Value, Economics and Funding;
- Portfolio and Business Architecture: Use-Case Discovery and Intake, Portfolio Prioritization and Roadmap,
  AI in the Business Architecture, Workforce, Skills and Change;
- Governance, Risk and Regulation: AI Governance Operating Model, The AI Management System, The AI
  Regulatory Landscape, AI Inventory, Classification and Risk Tiering, AI Risk and Impact Assessment,
  Responsible AI Policies and Controls;
- Enterprise Platforms and Foundations: Enterprise AI Reference Architecture, Shared AI Platform Strategy,
  Data and Knowledge Foundations, Sourcing Models and Vendors, Enterprise Agent Architecture;
- Assurance and Evolution: Architecture Governance for AI, Assurance, Audit and Certification, Metrics and
  Board Reporting, Evolving the Enterprise AI Architecture.

**Out of scope** (linked where another book covers it):

- the design of one AI system, its retrieval, evaluation and operation — *AI Systems Architecture Handbook*;
- code, prompts, tests and coding agents — *AI Software Engineering Handbook*;
- AI threats and security controls in depth — *Security Architecture Handbook*, Chapter 20;
- enterprise architecture practice in general — *Enterprise Architecture Handbook*;
- legal advice: regulation is explained for architects, not interpreted for a case.

## 5. Editorial stance

- **Vendor-neutral.** Products, models and providers appear only as labelled examples.
- **Durable first.** Each chapter teaches the decision before the current technique, and dates every fact
  that will age: standards, regulation, protocols and study results.
- **Decision-oriented.** Every section closes with an example, a common pitfall and a decision trade-off.
- **Deeper, not repeated.** A topic that a published book covers is treated here in more depth and linked.
  Back-links from the published books arrive in their next review edition.
- **Evidence over assertion.** No invented sources, measurements or validation claims. Where studies
  disagree, the book says so and gives the limits of each.
- **Readable.** Sentences of 25 words at most and chapters of similar length.

## 6. Structure and length

Five parts and 23 chapters, plus front matter, appendices A–H and references. The full outline is in
[`outline.md`](outline.md).

| Part | Chapters | Question |
| --- | --- | --- |
| I — Strategy and Direction | 1–4 | What does the enterprise want from AI, and what must it be able to do? |
| II — Portfolio and Business Architecture | 5–8 | Which uses deserve investment, and how do they change the business? |
| III — Governance, Risk and Regulation | 9–14 | Who decides, under which rules, and how are risks treated? |
| IV — Enterprise Platforms and Foundations | 15–19 | What should every AI system share? |
| V — Assurance and Evolution | 20–23 | How does the enterprise know it works, and how does it keep up? |

The first edition is planned to the level of the six published books, measured on their `main` branches
on 2026-12-23.

| Measure | Range of the six books | Target for this book |
| --- | --- | --- |
| Words | 167,644 to 207,369 | 170,000 or more |
| Words per chapter | 5,500 to 14,000 | 6,500 to 8,000 |
| Figures | 122 to 147 | 125 or more |
| Tables | 175 to 307 | 190 or more, at most five columns |
| Callouts | 299 to 371 | 300 or more |
| References | 111 to 205 | 160 or more |

Each chapter has five content sections of four to five units, a worked example, a chapter review and
further reading. Every unit follows *Definition · Purpose · What it includes · Why it is needed*. Every
section closes with an *Example* on the reference scenario, a *Common Pitfall* and a *Decision &
Trade-off*. Every section has at least one figure from the first draft.

## 7. Reference scenario

The fictitious **mid-size omnichannel retailer** of the other two trilogies, unnamed in the books: about
150 applications, 180 stores, a web storefront and marketplaces. The AI facts already published are
inherited. EA 22.2 records 47 AI systems, 19 of them inside purchased products and 9 employee tools used
without approval; of 31 proposed use cases, 12 were funded and 6 were stopped. The knowledge assistant of
SA 19.9 and the order-support assistant of SW 25.6 are the same systems here. New facts are fixed in a
canonical table in Appendix A.

## 8. Sources

The trilogy starts from a catalogue of 246 references, with at least three for every chapter; they are
listed per chapter in [`outline.md`](outline.md). Each source is opened before it is cited, its edition is
checked, and one that cannot be confirmed is dropped. Standards behind a paywall are cited by number and
public abstract, never paraphrased as if they had been read. Quotations and figures need a rights check.

## 9. Owner decisions

| Date | Decision | Evidence |
| --- | --- | --- |
| 2026-12-23 | Titles of the three AI books; the enterprise, solution and software level is a label, not part of a title | Owner's answer on the decision card in the project thread |
| 2026-12-23 | Public repositories, created by the owner; writing starts | Owner's messages in the project thread |
| 2026-12-23 | The brief and outline are approved; every chapter pull request of the three AI books merges once its checks are green. Releases and the catalog need a separate decision | Owner's answer on the decision card in the project thread |
