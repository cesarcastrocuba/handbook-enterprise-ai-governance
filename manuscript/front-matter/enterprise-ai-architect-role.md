← [Introduction](introduction.md) · [Contents](../../README.md) · [1. Enterprise AI Foundations](../chapters/ch01-enterprise-ai-foundations.md) →

<a id="sec_the_enterprise_ai_architect_role"></a>

# The Enterprise AI Architect Role

The enterprise AI architect is accountable for the coherence of AI across the enterprise. The uses that are funded should follow the strategy. The foundations that teams share should fit those uses. The rules should be proportionate, and the evidence should show that they work. The role stands between communities that rarely share a language. Executives speak of ambition and value, engineers of models and tests, lawyers of duties, and employees of what happens to their work. The enterprise AI architect translates between them and turns their concerns into decisions.

The role is new and the work is not entirely new. Enterprise architects have always connected strategy with change. AI adds a component whose behaviour is estimated and not specified. Its supplier can change it within weeks, and its effects reach people directly. This section describes how the role works. The rest of the handbook describes the knowledge that it applies.

<a id="B_sec_responsibilities_and_ac_9b17b5eda8"></a>

## Responsibilities and Accountabilities

<div class="rc2-list-group">

1.  **Direction.** Help the executive owner to write an AI strategy that stops some proposals. Keep it connected with capabilities and risk appetite (Chapters <a href="../chapters/ch01-enterprise-ai-foundations.md#sec-enterprise-ai-foundations">1</a>–<a href="../chapters/ch03-ai-capability-model-and-maturity.md#sec-ai-capability-model-and-maturity">3</a>).
2.  **Value.** Make value hypotheses, costs and break-even points comparable across uses, so that money follows evidence (<a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-ai-value-economics-funding">Chapter 4</a>).
3.  **Portfolio.** Run the intake and the portfolio view, show dependencies and scarce people, and prepare decisions to continue, change or stop (Chapters <a href="../chapters/ch05-use-case-discovery-and-intake.md#sec-use-case-discovery-intake">5</a> and <a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-portfolio-prioritization-roadmap">6</a>).
4.  **Business design.** Place uses in value streams, and propose who decides what. Make sure that the business can work when the AI is absent (Chapters <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec-ai-business-architecture">7</a> and <a href="../chapters/ch08-workforce-skills-and-change.md#sec-workforce-skills-change">8</a>).
5.  **Governance.** Prepare the decisions of the AI governance board, keep the inventory complete enough to trust, and connect tiers with controls (Chapters <a href="../chapters/ch09-ai-governance-operating-model.md#sec-ai-governance-operating-model">9</a>–<a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec-responsible-ai-controls">14</a>).
6.  **Foundations.** Own the enterprise AI reference architecture and shape the platform, knowledge, sourcing and agent registry around real uses (Chapters <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec-enterprise-ai-reference-architecture">15</a>–<a href="../chapters/ch19-enterprise-agent-architecture.md#sec-enterprise-agent-architecture">19</a>).
7.  **Evidence.** Turn standards into golden paths, and see that evidence arises from the work and withstands an audit (Chapters <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-architecture-governance-ai">20</a> and <a href="../chapters/ch21-assurance-audit-and-certification.md#sec-assurance-audit-certification">21</a>).
8.  **Reporting and renewal.** Give the board an honest page every quarter. Watch the signals that would change the plan, and reserve capacity for renewal (Chapters <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-metrics-board-reporting">22</a> and <a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-evolving-ai-architecture">23</a>).

</div>

The architect is accountable for the quality of these designs and of the information behind the decisions. The architect does not own the benefit of a use, which belongs to its business owner. Nor does the architect accept a risk on behalf of somebody else. When a use goes ahead against advice, the task is to make sure that the decision was taken knowingly. It needs a person who may take it and a date for its review.

<a id="B_sec_working_with_the_busine_9d86b99f7f"></a>

## Working with the Business, Risk and Employees

**Executives and business owners.** The accountable executive for AI owns the strategy. Each use has one business owner. The architect gives both of them comparable options and names consequences in their terms, such as shorter waiting times, wrong refunds or a fine. A good sign is that a business owner explains the limits of the use without help.

**Risk, privacy and legal.** These functions own their frameworks and challenge the first line independently. The architect supplies facts about systems early and in one file, so that a team answers each question once. The line between help and approval stays visible. <a href="../chapters/ch09-ai-governance-operating-model.md#sec-ai-governance-operating-model">Chapter 9</a> shows what happens when the same specialist writes an assessment and reviews it.

**Employees and their representatives.** AI changes work, and those who do the work know where a design will fail. The architect brings them in before the design is finished. At the reference retailer, a framework agreement of five pages with the works council shortened every later consultation on low-risk uses (<a href="../chapters/ch08-workforce-skills-and-change.md#sec-employee-consultation-trust">Section 8.4</a>).

**Internal audit.** Audit gives independent assurance and takes no part in decisions. The architect helps by designing evidence that audit can test without interviews, and by disclosing known gaps first.

<a id="B_sec_working_with_architects_73bb14df05"></a>

## Working with Architects, Platform Teams and Suppliers

AI is an aspect of every architecture. The enterprise AI architect supplies direction and depth. The other architects own the designs in which AI is used. The following table shows a typical allocation (R responsible, A accountable, C consulted, I informed).

<a id="tbl-0-7"></a>



Table 0.7: Typical allocation of enterprise AI activities

| Activity | Enterprise AI architect | Chief architect and domain architects | AI platform owner | Business owner of the use |
|:---|:---|:---|:---|:---|
| AI strategy and ambition | R | C | C | C |
| AI portfolio and roadmap | R | C | C | C |
| Value case and benefits of one use | C | I | C | A |
| Inventory entry | C | I | I | A |
| Risk tier, confirmed by the domain AI lead | C | I | I | R |
| Enterprise AI reference architecture | A | C | R | I |
| AI platform and its service levels | C | C | A | I |
| Design of one AI system | C | C | C | C |
| Architecture standards for AI | A | R | C | I |
| Choice of strategic model providers | R | C | R | I |
| Registry rules for agents | A | C | R | I |
| Mandate of one agent | C | I | C | A |
| Quarterly report on AI to the board | R | C | C | C |



Where no A appears in a row, another role holds the accountability. It is the owner of the AI strategy, the chair of the AI governance board or, for the risk tier, the domain AI lead. For the design of one system, it is its solutions or AI architect, described in the *AI Systems Architecture Handbook*. This architect also brings evidence back from operation. The security architect designs the protection of AI systems ([Chapter 20 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security)). The data organization owns data governance and extends it to knowledge.

Suppliers deserve a deliberate relationship. The architect meets the strategic providers twice a year about announced changes, end dates and incidents, together with procurement. The architect reads release notes for new AI functions, because they are where many uses begin (<a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec_12_2_3">Section 12.2.3</a>).

<a id="B_sec_ai_in_the_decision_cycl_e40e217b1a"></a>

## AI in the Decision Cycles of the Enterprise

Influence comes from being present in existing cycles. Separate AI events rarely change a budget.

- **Strategy and budget.** The yearly review of the one-page strategy and its shares for focus uses, foundations and learning (Chapters <a href="../chapters/ch02-ai-strategy-and-ambition.md#sec-ai-strategy-and-ambition">2</a> and <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-ai-value-economics-funding">4</a>).
- **Quarterly portfolio review.** Decisions at gates, released capacity and the board page (Chapters 6 and 22).
- **Start of an initiative.** Tier, route, golden path and the few questions that need a person (Chapters <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec-ai-inventory-risk-tiering">12</a> and <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-architecture-governance-ai">20</a>).
- **Design authority.** AI questions inside the existing architecture review and not in another body (Chapters <a href="../chapters/ch09-ai-governance-operating-model.md#sec-ai-governance-operating-model">9</a> and <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-architecture-governance-ai">20</a>).
- **Procurement and renewal of contracts.** Clauses on data, change and exit, and the activation of embedded AI functions (<a href="../chapters/ch18-sourcing-models-and-vendors.md#sec-sourcing-models-vendors">Chapter 18</a>).
- **Releases and model changes.** Evaluation on the enterprise’s own cases before a change reaches users (Chapters <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec-shared-ai-platform-strategy">16</a> and <a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-evolving-ai-architecture">23</a>).
- **Audits and incidents.** Evidence, corrections and lessons that change a default (Chapters <a href="../chapters/ch21-assurance-audit-and-certification.md#sec-assurance-audit-certification">21</a> and 23).

A typical week follows from this list. It holds an hour of preparation for the board and several short conversations with product owners. It also holds a look at the platform’s figures and time for one deeper design question. The calendar of an architect who only attends AI meetings should be a warning.

<a id="B_sec_competencies_and_career_fb609e7a8b"></a>

## Competencies and Career Paths

The role combines architecture with enough knowledge of AI to judge evidence. The following competencies distinguish those who do it well:

- **Statistical common sense.** Asking for the baseline, the sample and the cost of errors before discussing a result. Knowing that 94% correct says nothing without the consequence of the other 6%.
- **Business judgement.** Seeing where a cheaper prediction or a faster text changes a flow, and where it only moves a queue.
- **Architectural judgement.** Deciding what is shared, what stays local and what should not be built at all.
- **Regulatory literacy.** Recognizing a role, a tier and a prohibited practice early enough to call a lawyer.
- **Attention to people.** Listening to agents, buyers and store staff, and designing oversight that a tired person can perform.
- **Clear writing.** Producing one page where others produce forty.
- **Calm.** Neither chasing announcements nor dismissing them, and testing on own cases.

People come to the role on different paths. Each one brings a strength and a gap.

<a id="tbl-0-8"></a>



Table 0.8: Paths into the role

| Origin | Brings | Usually needs to develop |
|:---|:---|:---|
| Enterprise architecture | Capabilities, roadmaps, influence | Evaluation of models, probability, cost of tokens |
| Data science or engineering | Models, tests, data | Business design, governance, writing for executives |
| Solutions architecture | Design of whole systems, integration | Portfolio thinking and work with risk functions |
| Risk, privacy or audit | Duties, evidence, independence | Technical depth and a sense of what helps teams |
| Business or product management | Value, customers, change | Architecture and limits of the technology |



The first ninety days follow a useful order. Listen to ten business owners. Find out what is already in use. Publish a simple route for low-risk uses, so that the role is known for an answer and not for a rule. Bring one decision to the board and take it through to its result. A complete framework can wait. From this role, people move to chief architect, to head of AI or to a business function that AI has changed.

In a small organization, the role may take two days a week and belong to the enterprise architect. In a large group, it leads a few domain AI architects. Creating the position matters less than giving somebody the time and a named sponsor.

<a id="B_sec_anti_patterns_manuscrip_871cf82c30"></a>

## Anti-Patterns

- **The evangelist.** Measures success in presentations and pilots. Nobody hears from this person when a use should be stopped.
- **The gatekeeper.** Counts refused proposals. Teams learn to call their systems “automation”, and the private tools multiply.
- **The model expert.** Compares models for weeks, while nobody has written down the task, the baseline or the owner.
- **The framework collector.** Maps every standard to every other one. No control changes because of it.
- **The solo artist.** Holds the inventory, the contacts and the reasons in one head. The practice ends with the next job offer.
- **The absent architect.** Draws the platform and does not see how it is used. Teams build a second one beside it.
- **The borrowed owner.** Accepts risks and benefits that belong to a business owner. When something goes wrong, the business was never involved.

The role is successful when it becomes slightly boring. Uses are registered without a campaign, a model changes on a planned day, and a board member asks a good question about a bad number. Behind such an ordinary quarter lies a great deal of design. This handbook describes that design.

---

← [Introduction](introduction.md) · [Contents](../../README.md) · [1. Enterprise AI Foundations](../chapters/ch01-enterprise-ai-foundations.md) →
