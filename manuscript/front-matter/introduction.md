← [Document Control](document-control.md) · [Contents](../../README.md) · [The Enterprise AI Architect Role](enterprise-ai-architect-role.md) →

<a id="sec_introduction"></a>

# Introduction

<a id="B_sec_purpose_manuscript_fron_1248837e54"></a>

## Purpose

This handbook is a practitioner reference for the use of artificial intelligence across a whole enterprise. It covers the decisions that no single project can take: where AI should make a difference, which uses receive money, who may decide, what every team shares and how anybody knows that it works. It is written to be consulted: while setting up a strategy, reviewing a portfolio, preparing a board paper or answering an auditor. It does not need to be read from cover to cover.

Most enterprises do not lack AI. They have more of it than they know. Employees use general assistants, suppliers add AI functions to products that were bought years ago, and several teams build something similar at the same time. What is missing is a shared answer to simple questions. Which uses exist? Who answers for each one? Which of them earn more than they cost? What happens on the day a model changes or fails? This handbook gives the enterprise AI architect the methods to answer those questions, and to change the answers when they are wrong.

<a id="B_sec_objectives_manuscript_f_303ac823e6"></a>

## Objectives

The handbook aims to help an enterprise AI architect, or whoever carries that responsibility:

<div class="rc2-list-group">

1.  Turn a business strategy into an AI strategy of one page, with an ambition, a sourcing position and principles that decide something.
2.  Find, describe, select, fund and stop AI uses as one portfolio, with evidence instead of enthusiasm.
3.  Redesign work, decision rights and roles together with the people whose work changes.
4.  Set up proportionate governance: bodies, a management system, an inventory, risk tiers, assessments and controls that follow current regulation.
5.  Design the shared foundations: a reference architecture, an AI platform, data and knowledge, sourcing and a governed population of agents.
6.  Prove that all of this works, report it honestly to a board and renew it as models and rules change.

</div>

<a id="B_sec_scope_manuscript_front__4f6f16a613"></a>

## Scope

**In scope.** AI strategy, ambition and risk appetite. The enterprise AI capability model and maturity. Value, cost, funding and FinOps for AI. Intake, experiments, prioritization and portfolio management. AI in value streams, decision rights and business continuity. Roles, literacy, consultation and adoption. The governance operating model and the AI management system. The EU AI Act, data protection, liability and rules outside the European Union, seen from the enterprise. Inventory, classification, risk and impact assessment, and responsible AI controls. The enterprise AI reference architecture, the shared platform, data and knowledge foundations, sourcing and the enterprise architecture of agents. Architecture governance, assurance, audit, certification, metrics, board reporting and evolution.

**Out of scope.** The design of one AI system, such as its retrieval, prompts, evaluation, guardrails and operation, which the *AI Systems Architecture Handbook* covers. The engineering of software with models and coding agents, which the *AI Software Engineering Handbook* covers. The security design of AI systems, which [Chapter 20 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security) covers, and the response to incidents that involve AI, which [Chapter 21 of the *Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch21-detection-response-ai.md#sec-detection-response-ai) covers. The training of large models, the mathematics of machine learning, product-specific configuration, and legal advice. Laws are described so that architects recognize their consequences. They are not interpreted here.

<a id="B_sec_enterprise_ai_and_the_t_0934a1259f"></a>

## Enterprise AI and the Three Trilogies

This handbook opens a third trilogy. The architecture trilogy decides what an organization builds, at the level of the enterprise, the solution and the system. The security trilogy protects what was built, from design through delivery to operation. The AI trilogy follows the same descent from the enterprise to the code, for systems whose behaviour is learned and not written.

The starting point of this book is one chapter of the *Enterprise Architecture Handbook*. [Chapter 22](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-enterprise-ai) explains in one chapter what an enterprise architect must know about AI. This book needs twenty-three, because AI touches strategy, money, people, law, platforms and suppliers at the same time.

<a id="tbl-0-3"></a>



Table 0.3: The three books of the AI trilogy

|  | Enterprise AI governance (this book) | AI systems architecture | AI software engineering |
|:---|:---|:---|:---|
| Question | Where should AI be used, under which rules and on which foundations? | How is one AI system designed so that it is useful and safe? | How is software built with models and with coding agents? |
| Time horizon | Quarters to years | Weeks to months | Hours to iterations |
| Typical artifacts | Strategy, portfolio, inventory, assessments, platform, board report | Architecture description, evaluation plan, threat model, operating limits | Code, prompts, tests, evaluation suites, agent instructions |
| Primary readers | Enterprise architects, executives, risk and audit | Solutions and AI architects, product owners | Engineers, team leads, platform teams |



The books meet at seams. The risk tier set here decides how much evidence a system team produces. The platform described here supplies the gateway and the test service that the system uses. The incidents found in operation return here and change a policy. <a href="../chapters/ch01-enterprise-ai-foundations.md#sec_1_4_4">Section 1.4.4</a> names four such seams and gives each one an owner.

Where a topic belongs to another book, this handbook describes what the enterprise must decide or provide and then names the book that continues. A cross-reference never replaces an explanation.

<a id="B_sec_audience_and_prerequisi_3d2fd5ef43"></a>

## Audience and Prerequisites

The primary readers are enterprise architects and those who take on the new role of enterprise AI architect. Heads of AI, chief data officers and chief information officers use the book to organize AI. Risk, privacy, legal and audit professionals use it to govern AI together with architecture. Business executives use single chapters to prepare decisions.

<a id="tbl-0-4"></a>



Table 0.4: The handbook as a reference for each role and reader

| Profile | What they use the handbook for | Start with |
|:---|:---|:---|
| Enterprise AI architect | The whole field and its connections | The Enterprise AI Architect Role; Chapters <a href="../chapters/ch01-enterprise-ai-foundations.md#sec-enterprise-ai-foundations">1</a>–<a href="../chapters/ch03-ai-capability-model-and-maturity.md#sec-ai-capability-model-and-maturity">3</a> |
| Chief or enterprise architect | AI in the target, the roadmap and reviews | Chapters <a href="../chapters/ch01-enterprise-ai-foundations.md#sec-enterprise-ai-foundations">1</a>, <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec-enterprise-ai-reference-architecture">15</a>, <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec-shared-ai-platform-strategy">16</a>, <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-architecture-governance-ai">20</a> and <a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-evolving-ai-architecture">23</a> |
| Business executive or sponsor | Ambition, value and decision rights | Chapters <a href="../chapters/ch02-ai-strategy-and-ambition.md#sec-ai-strategy-and-ambition">2</a>, <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-ai-value-economics-funding">4</a> and <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec-ai-business-architecture">7</a> |
| Portfolio or product manager | Intake, selection, gates and stopping | Chapters <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-ai-value-economics-funding">4</a>–<a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-portfolio-prioritization-roadmap">6</a> and <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-metrics-board-reporting">22</a> |
| Head of AI or platform owner | Platform, evaluation, agents and suppliers | Chapters <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec-enterprise-ai-reference-architecture">15</a>–<a href="../chapters/ch19-enterprise-agent-architecture.md#sec-enterprise-agent-architecture">19</a> |
| Data or knowledge owner | Data, rights and knowledge for AI | Chapters <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec-ai-inventory-risk-tiering">12</a> and <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec-data-knowledge-foundations">17</a> |
| Human resources and change lead | Roles, literacy, consultation and adoption | <a href="../chapters/ch08-workforce-skills-and-change.md#sec-workforce-skills-change">Chapter 8</a>; <a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec-assessing-candidate-screening">Section 13.6</a> |
| Risk, privacy or legal professional | Regulation, tiers, assessments and controls | Chapters <a href="../chapters/ch09-ai-governance-operating-model.md#sec-ai-governance-operating-model">9</a>–<a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec-responsible-ai-controls">14</a>; <a href="../appendices/appendix-g-standards-frameworks-and-regulations.md#sec_app_g">Appendix G</a> |
| Internal auditor | Evidence, audit methods and certification | Chapters <a href="../chapters/ch10-ai-management-system.md#sec-ai-management-system">10</a>, <a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec-responsible-ai-controls">14</a> and <a href="../chapters/ch21-assurance-audit-and-certification.md#sec-assurance-audit-certification">21</a>; <a href="../appendices/appendix-d-review-checklist.md#sec_app_d">Appendix D</a> |
| Board member | What to ask and what to expect in return | Sections <a href="../chapters/ch09-ai-governance-operating-model.md#sec-mandate-accountability">9.1</a>, <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-reporting-executives">22.4</a> and <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-quarterly-ai-report">22.6</a> |



Readers should know the basics of enterprise architecture: capabilities, value streams, portfolios and roadmaps. The *Enterprise Architecture Handbook* explains them. Knowledge of machine learning is helpful and not required. No industry, cloud provider or model supplier is assumed. Special terms are explained where they first appear and listed in the glossary (<a href="../appendices/appendix-h-glossary.md#sec_app_h">Appendix H</a>).

<a id="B_sec_structure_of_the_handbo_09372fb5d4"></a>

## Structure of the Handbook

The chapters are grouped in five parts, each answering one question.

<a id="tbl-0-5"></a>



Table 0.5: Parts of the handbook

| Part | Chapters | Question |
|:---|:---|:---|
| I — Strategy and Direction | <a href="../chapters/ch01-enterprise-ai-foundations.md#sec-enterprise-ai-foundations">1</a>–<a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-ai-value-economics-funding">4</a> | What should AI do for the enterprise, and what is it worth? |
| II — Portfolio and Business Architecture | <a href="../chapters/ch05-use-case-discovery-and-intake.md#sec-use-case-discovery-intake">5</a>–<a href="../chapters/ch08-workforce-skills-and-change.md#sec-workforce-skills-change">8</a> | Which uses are chosen, and how do work and people change? |
| III — Governance, Risk and Regulation | <a href="../chapters/ch09-ai-governance-operating-model.md#sec-ai-governance-operating-model">9</a>–<a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec-responsible-ai-controls">14</a> | Who decides, under which rules and with which controls? |
| IV — Enterprise Platforms and Foundations | <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec-enterprise-ai-reference-architecture">15</a>–<a href="../chapters/ch19-enterprise-agent-architecture.md#sec-enterprise-agent-architecture">19</a> | What do all teams share, and on whom does it depend? |
| V — Assurance and Evolution | <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-architecture-governance-ai">20</a>–<a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-evolving-ai-architecture">23</a> | How is it proved, reported and renewed? |



- **The Enterprise AI Architect Role** describes how the role works and with whom.
- **Part I (Chapters <a href="../chapters/ch01-enterprise-ai-foundations.md#sec-enterprise-ai-foundations">1</a>–<a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-ai-value-economics-funding">4</a>)** covers foundations and terms, strategy and ambition, capabilities and maturity, and value, economics and funding.
- **Part II (Chapters <a href="../chapters/ch05-use-case-discovery-and-intake.md#sec-use-case-discovery-intake">5</a>–<a href="../chapters/ch08-workforce-skills-and-change.md#sec-workforce-skills-change">8</a>)** covers discovery and intake, the portfolio and its roadmap, AI in the business architecture, and workforce, skills and change.
- **Part III (Chapters <a href="../chapters/ch09-ai-governance-operating-model.md#sec-ai-governance-operating-model">9</a>–<a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec-responsible-ai-controls">14</a>)** covers the operating model of governance, the management system and regulation. It then covers the inventory and risk tiers, assessment, and responsible AI controls.
- **Part IV (Chapters <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec-enterprise-ai-reference-architecture">15</a>–<a href="../chapters/ch19-enterprise-agent-architecture.md#sec-enterprise-agent-architecture">19</a>)** covers the reference architecture, the shared platform, data and knowledge, sourcing, and the enterprise architecture of agents.
- **Part V (Chapters <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-architecture-governance-ai">20</a>–<a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-evolving-ai-architecture">23</a>)** covers architecture governance, assurance and certification, metrics and board reporting, and evolution.
- **Conclusions** draw the principles together. **Appendices <a href="../appendices/appendix-a-worked-ai-governance-cases.md#sec_app_a">A</a>–<a href="../appendices/appendix-d-review-checklist.md#sec_app_d">D</a>** provide the worked cases with the canonical facts, artifact schemas, reference models and a review checklist. **Appendices <a href="../appendices/appendix-e-pattern-and-anti-pattern-catalog.md#sec_app_e">E</a>–<a href="../appendices/appendix-i-answers-to-the-review-questions.md#sec_app_i">I</a>** provide patterns and anti-patterns, a decision catalog, the standards and regulations cited, the glossary and the answers to the review questions. **References** list the sources.

Every chapter follows the same anatomy. It opens with when to use it and a key takeaway. Its sections are made of units that say what a concept is, what it is for, what it includes and why it is needed. Each section adds an example, a common pitfall and a decision table. A worked example with a failure, a review checklist, a chapter review and further reading close the chapter.

<a id="B_sec_how_to_use_this_handboo_f1e279ff61"></a>

## How to Use This Handbook

Rows follow the reading sequence of the handbook.

<a id="tbl-0-6"></a>



Table 0.6: Reading routes by need

| If you need to… | Start with |
|:---|:---|
| Agree on what counts as AI and what is governed | <a href="../chapters/ch01-enterprise-ai-foundations.md#sec-enterprise-ai-foundations">Chapter 1</a> |
| Write or repair an AI strategy | <a href="../chapters/ch02-ai-strategy-and-ambition.md#sec-ai-strategy-and-ambition">Chapter 2</a> |
| Find out which capability blocks progress | <a href="../chapters/ch03-ai-capability-model-and-maturity.md#sec-ai-capability-model-and-maturity">Chapter 3</a> |
| Judge a business case or explain an AI invoice | <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-ai-value-economics-funding">Chapter 4</a> |
| Handle a flood of ideas and supplier offers | <a href="../chapters/ch05-use-case-discovery-and-intake.md#sec-use-case-discovery-intake">Chapter 5</a> |
| Decide what to fund, sequence and stop | <a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-portfolio-prioritization-roadmap">Chapter 6</a> |
| Decide what a machine may decide | <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec-ai-business-architecture">Chapter 7</a> |
| Prepare people and their representatives | <a href="../chapters/ch08-workforce-skills-and-change.md#sec-workforce-skills-change">Chapter 8</a> |
| Set up an AI governance board | <a href="../chapters/ch09-ai-governance-operating-model.md#sec-ai-governance-operating-model">Chapter 9</a> |
| Build a management system or prepare ISO/IEC 42001 | Chapters <a href="../chapters/ch10-ai-management-system.md#sec-ai-management-system">10</a> and <a href="../chapters/ch21-assurance-audit-and-certification.md#sec-assurance-audit-certification">21</a> |
| Find out which laws apply to a use | <a href="../chapters/ch11-ai-regulatory-landscape.md#sec-ai-regulatory-landscape">Chapter 11</a> |
| Discover and classify the AI that already exists | <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec-ai-inventory-risk-tiering">Chapter 12</a> |
| Assess a sensitive use, such as recruitment | <a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec-ai-risk-impact-assessment">Chapter 13</a> |
| Turn principles into working controls | <a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec-responsible-ai-controls">Chapter 14</a> |
| Draw a reference architecture that teams will use | <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec-enterprise-ai-reference-architecture">Chapter 15</a> |
| Bring scattered model access together | <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec-shared-ai-platform-strategy">Chapter 16</a> |
| Prepare documents and data for AI | <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec-data-knowledge-foundations">Chapter 17</a> |
| Choose a model supplier, or a second one | <a href="../chapters/ch18-sourcing-models-and-vendors.md#sec-sourcing-models-vendors">Chapter 18</a> |
| Bring agents under control | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-enterprise-agent-architecture">Chapter 19</a> |
| Speed up reviews without losing control | <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-architecture-governance-ai">Chapter 20</a> |
| Report AI to the board | <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-metrics-board-reporting">Chapter 22</a> |
| Plan three years in a field that changes monthly | <a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-evolving-ai-architecture">Chapter 23</a> |
| Review a use or the whole practice against a checklist | <a href="../appendices/appendix-d-review-checklist.md#sec_app_d">Appendix D</a> |
| Check your answers to the review questions | <a href="../appendices/appendix-i-answers-to-the-review-questions.md#sec_app_i">Appendix I</a> |



<a id="B_sec_conventions_manuscript__75c5338a5e"></a>

## Conventions

**Normative language.** *Must* marks a condition without which the stated claim does not hold. *Should* marks a recommended default that may be overridden with a recorded reason. *May* marks an option.

**The use.** This book governs uses and not models. A use is an AI system with a purpose, a context and a business owner (<a href="../chapters/ch01-enterprise-ai-foundations.md#sec_1_2_5">Section 1.2.5</a>). When the text counts AI, it counts uses.

**Numbers.** All targets and figures of the reference scenario are illustrative. They show how to reason and must be calibrated to each organization. Figures from research are cited with their source and, where it matters, with their limits.

**Law and standards.** Laws are cited to show their consequences for architecture, in the version in force or published in December 2026. Dates that lie in the future are marked as such. Readers should confirm current duties with their legal function.

**Products.** Frameworks, protocols and products are named as labelled examples. The handbook endorses no supplier and names no model of a supplier in its recommendations.

**Cross-references.** References such as “<a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-balancing-portfolio">Section 6.2</a>” point within this handbook. References to the books of the other trilogies name the book and link to the exact section in its published edition. References to the sibling AI books name the book and the topic it continues.

**Sources.** Each chapter lists its further reading. The References bring all sources together.

<a id="B_sec_reference_scenario_manu_7393a6c2e6"></a>

## Reference Scenario

All handbooks of the three trilogies use the same organization. This one uses the fictitious, mid-size omnichannel retailer of the *Enterprise Architecture Handbook*. Its assumptions are fixed:

- The retailer sells through about 220 stores (180 own and 40 from an acquired chain), a web shop, a mobile app and a marketplace. It has about 7,200 employees, a contact centre with 230 agents, four distribution centres and about 150 applications.
- It operates in the European Union, so the <span data-source="eu-regulation-2024-1689">AI Act</span>, data protection law and the rights of employee representatives apply. The acquired chain joined the group on 1 November 2024. The retailer also supplies 62 franchise stores.
- It has a working architecture practice, a security architecture and a data organization, which the companion books describe. AI is added to them and does not start on an empty field.
- At the beginning of this book, nobody knows how many AI uses exist. An IT list has 12 entries. A systematic search finds 47: 19 embedded in products, 9 adopted by employees and 19 built or commissioned.
- Of 31 proposals for new uses, 12 are funded. Its AI budget is 3.0 million euros a year.

The facts that [Chapter 22 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-enterprise-ai) published are inherited. Each chapter adds facts of its own, and also at least one failure. <a href="../appendices/appendix-a-worked-ai-governance-cases.md#sec_app_a">Appendix A</a> assembles the examples into cases and lists the canonical facts of the scenario.

---

← [Document Control](document-control.md) · [Contents](../../README.md) · [The Enterprise AI Architect Role](enterprise-ai-architect-role.md) →
