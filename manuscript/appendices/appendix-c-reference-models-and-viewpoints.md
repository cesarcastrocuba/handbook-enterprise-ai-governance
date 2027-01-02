← [Appendix B — Enterprise AI Artifact Schemas](appendix-b-artifact-schemas.md) · [Contents](../../README.md) · [Appendix D — Enterprise AI Review Checklist](appendix-d-review-checklist.md) →

<a id="sec_app_c"></a>

# Appendix C — Reference Models and Viewpoints

This appendix collects the reference models that the chapters use and the viewpoints through which enterprise AI is shown to its stakeholders. The models are starting points to adapt. An enterprise that adopts all of them unchanged has probably not discussed any of them. Each model names the section that explains it.

<a id="sec_c_1"></a>

## C.1 A Minimal Metamodel for Enterprise AI

AI becomes governable when a few things are recorded with stable identifiers and clear relations. The metamodel is the minimum that answers the questions to which this book keeps returning. Which uses depend on this model? Which decision does this result feed? Who answers for it?

<a id="tbl-c-1"></a>



Table C.1: Minimal metamodel for enterprise AI

| Element | Description | Key relations |
|:---|:---|:---|
| Business capability | What the enterprise is able to do | Is improved by uses; carries an ambition |
| Use | An AI system with a purpose, a context and an owner | Serves a capability; has a tier; feeds decisions |
| Decision | A recurring choice in the business | Is fed by uses; has a level of machine authority |
| AI system | Software that infers and that realizes one or more uses | Uses models, sources and tools |
| Model | A trained artefact in an exact version | Comes from a provider; has an end of support |
| Agent | A system that chooses steps and causes effects | Acts for a principal under a mandate |
| Source | Data or knowledge with an owner and permitted acts | Is read by systems; has a validity |
| Risk | A chain of cause, behaviour, effect and person | Belongs to a use; is treated by controls |
| Control | A testable sentence with a performer | Applies to tiers and modules; serves duties |
| Duty | A requirement from law, standard, contract or principle | Is met by controls; depends on role and country |
| Evidence | A dated record from a test or from operation | Supports a claim about a use |
| Incident | An event with harm or near harm | Concerns uses; changes a default |



Four relations deserve special care, because they are missing in most registers:

- **Use feeds decision.** Without it, five harmless helpers can form one credit assessment (Section 20.6).
- **Model runs in region.** Without it, two providers look independent (<a href="../chapters/ch18-sourcing-models-and-vendors.md#sec-second-model-provider">Section 18.6</a>).
- **Agent changes what another agent reads.** Without it, loops remain invisible (<a href="../chapters/ch19-enterprise-agent-architecture.md#sec-first-store-agents">Section 19.6</a>).
- **Source permits act.** Without it, a text that may be read is also quoted (<a href="../chapters/ch17-data-and-knowledge-foundations.md#sec-product-knowledge-ready">Section 17.6</a>).

The metamodel extends the repository of enterprise architecture and does not need a new tool. Applications, contracts, data sets and identities already exist there or in connected registers (<a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec_12_1_4">Section 12.1.4</a>).

<a id="sec_c_2"></a>

## C.2 The Enterprise AI Capability Map

The map contains twelve capabilities in three groups (<a href="../chapters/ch03-ai-capability-model-and-maturity.md#sec_3_1_2">Section 3.1.2</a>). The table adds the chapters that build each capability, and a first sign that it is missing.

<a id="tbl-c-2"></a>



Table C.2: Enterprise AI capabilities and signs of their absence

| Group | Capability | Built in chapters | First sign that it is missing |
|:---|:---|:---|:---|
| Direct | Strategy and portfolio | 2, 6 | No proposal has ever been stopped |
| Direct | Policy and risk tiers | 9, 12, 14 | Teams ask the same question every week |
| Direct | Value management | 4, 22 | Savings that finance cannot find |
| Direct | Sourcing | 18 | A model change is learned from a blog |
| Enable | Data and knowledge | 17 | Correct answers from an outdated document |
| Enable | Platform | 15, 16 | Keys on credit cards |
| Enable | Evaluation | 16, 21 | “It looked good in the demonstration” |
| Enable | Engineering and delivery | 20, 23 | A prompt change needs a project |
| Enable | Skills and change | 8 | Licences without use |
| Assure | Inventory and classification | 12 | The list has fewer entries than the supplier contracts suggest |
| Assure | Monitoring and incidents | 21 | Customers report errors first |
| Assure | Audit and reporting | 21, 22 | Evidence is collected in the week before the audit |



Levels of maturity are defined through evidence and not through adjectives. The five levels used in this book are summarized below (<a href="../chapters/ch03-ai-capability-model-and-maturity.md#sec-assessing-ai-maturity">Section 3.2</a>).

<a id="tbl-c-3"></a>



Table C.3: Levels of maturity as testable statements

| Level | In general | Test |
|:---|:---|:---|
| 1 Ad hoc | Depends on individuals | Would it continue if two people left? |
| 2 Repeatable | Done in several uses, each in its own way | Can one recent case be shown? |
| 3 Defined | One agreed way, used by all relevant uses | Does a random case confirm it? |
| 4 Managed | Measured and steered by results | Which number changed a practice in the past year? |
| 5 Adaptive | Improves from experience and outside change | How quickly did the last failure change it? |



<a id="sec_c_3"></a>

## C.3 The Lifecycle and Its Four Decision Points

A use has a life of its own around the lives of its models and systems (<a href="../chapters/ch01-enterprise-ai-foundations.md#sec-enterprise-ai-lifecycle">Section 1.5</a>). Four decision points connect all chapters.

<a id="tbl-c-4"></a>



Table C.4: The four decision points of a use

| Decision point | Question | Decided by | Main evidence |
|:---|:---|:---|:---|
| Fund | Is it worth learning more, or building it? | Portfolio owner | Description, value case, result of the test |
| Release | May it reach real people? | Business owner; the board for high-risk uses | Assessment, evaluation, supervision, fallback |
| Re-evaluate | Is it still what we approved? | Business owner | Current evaluation, incidents, changes, benefits |
| Retire | Should it end, and how? | Business owner and portfolio owner | Value, alternatives, data to delete, people affected |



Re-evaluation follows a calendar by tier and also a list of events. The events are a change of purpose, data, model, users, authority, law or supplier, and an incident. A new user of the result is the event that is forgotten most often (<a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec-classifying-forty-seven">Section 12.6</a>).

<a id="sec_c_4"></a>

## C.4 Tiers, Authority and Oversight

Three scales describe how carefully a use must be treated. They are often confused, and they answer different questions.

<a id="tbl-c-5"></a>



Table C.5: Three scales that must not be mixed

| Scale | Question | Values | Section |
|:---|:---|:---|:---|
| Legal class | What does the law require? | Prohibited, high-risk, transparency duties, no specific duties | <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec-classifying-ai-act">12.3</a> |
| Enterprise tier | How much control do we want? | Prohibited, high-risk, elevated, minimal | <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec-enterprise-risk-tiers">12.4</a> |
| Machine authority | How far may it go alone? | 1 informs to 5 acts alone | <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec_7_2_2">7.2.2</a> |



A use can be elevated without any duty from the <span data-source="eu-regulation-2024-1689">AI Act</span>. An agent with high authority can still be minimal if its effects are trivial. As a rule, the highest individual answer decides the tier, and points are never added up. The control profiles then follow.

<a id="tbl-c-6"></a>



Table C.6: Control profiles of the reference retailer

| Tier | Assessment | Release | Re-evaluation | Controls |
|:---|:---|:---|:---|:---|
| Minimal | Tier questions, declaration | Automatic, with samples | Yearly | 4 |
| Elevated | Risk assessment, test set | Business owner with specialists | Half-yearly and on change | 17, plus modules |
| High-risk | Risk and impact assessment, independent test | AI governance board | Quarterly and on change | All 31 |



Human oversight counts as a control only when five conditions are fulfilled: competence, information, time, authority and motivation (<a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec_14_4_3">Section 14.4.3</a>). It is tested with planted errors, and the share that is found becomes a figure in the board report.

<a id="sec_c_5"></a>

## C.5 The Reference Architecture

The architecture has five layers and one cross-cutting column (<a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec-layers-building-blocks">Section 15.1</a>). The table shows what is usually shared and what stays with the use.

<a id="tbl-c-7"></a>



Table C.7: Shared and local parts of the reference architecture

| Layer | Usually shared | Usually local |
|:---|:---|:---|
| Experience | Hand-over to a person, notices, design components | Channels, conversation design |
| Orchestration | Templates, workflow engine, agent runtime | Business logic, prompts |
| Model access | Gateway, catalogue, limits, fallback | Choice among approved models |
| Knowledge and tools | Retrieval service, tool catalogue | Selection of sources, meaning of tools |
| Data and systems | Data products, events, core services | Data that only this use needs |
| Cross-cutting | Identity, evaluation service, observation, register, records | Test cases, thresholds, supervision |



Every connection between two blocks carries four values: freshness, response time, availability and completeness (<a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec_15_3_3">Section 15.3.3</a>). Every input carries one of three marks: trusted, limited or untrusted. A use that reads untrusted content acts only within limits that the executing service enforces. Beyond them, a person confirms (<a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec_15_4_2">Section 15.4.2</a>).

Four patterns cover most uses. The *AI Systems Architecture Handbook* describes their design in [Section 3.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch03-solution-patterns-and-selection.md#sec-catalogue-of-patterns).

<a id="tbl-c-8"></a>



Table C.8: Patterns and the first question for each

| Pattern | Enterprise question to ask first | Example at the retailer |
|:---|:---|:---|
| Embedded function | Did we decide to activate it? | Call summaries in the service suite |
| Grounded assistant | Who owns the sources? | Store assistant |
| Prediction service | Who else uses the result? | Fresh-food forecast |
| Acting agent | Which mandate does it have, and who reads what it changes? | Price agent |



<a id="sec_c_6"></a>

## C.6 The Bodies and Their Decisions

Governance follows the three lines (<a href="../chapters/ch09-ai-governance-operating-model.md#sec-three-lines-challenge">Section 9.3</a>). The table is the summary that most readers need.

<a id="tbl-c-9"></a>



Table C.9: Bodies, roles and the limits of their decisions

| Body or role | Line | Decides | Does not decide |
|:---|:---|:---|:---|
| Governing body | Above | Ambition, risk appetite, accountable executive | Individual uses |
| AI governance board | Second, with business members | The central decision list | Prompts, tools, tone |
| Business owner | First | Release of elevated uses, benefits, retirement | Own exceptions |
| Enterprise AI architect | First, in support | Proposals for standards and reference architecture | Risk on behalf of others |
| AI risk and privacy | Second | Methods, challenge, lower tier than the rule | Design of the use |
| Internal audit | Third | Its own programme and opinion | Anything it will later audit |
| Employee representatives | Outside the lines | Rights under law and agreements | Technical design |



<a id="sec_c_7"></a>

## C.7 Viewpoints

A viewpoint answers the questions of one audience. Seven are enough for most enterprises. Each one is generated from the metamodel as far as possible, because a view that is drawn by hand becomes outdated within a quarter.

<a id="tbl-c-10"></a>



Table C.10: Viewpoints for enterprise AI

| Viewpoint | Audience | Question answered | Typical form |
|:---|:---|:---|:---|
| Direction | Governing body, executives | Where should AI matter, and what will not be done? | Strategy page, capability map with ambition |
| Portfolio | Sponsors, finance | What do we fund, and what does it bring? | Matrix of value and tier, waves, stop list |
| Decision | Process owners, employees | Who decides what? | List of decisions with authority levels |
| Responsibility | Legal, risk, audit | Which duties apply, and who fulfils them? | Matrix from facts to duties to controls |
| Platform | Architects, engineers | What can I use, and how do I connect? | Reference architecture, golden paths |
| Dependency | Procurement, continuity | What fails together? | Layers from application to region |
| Evidence | Board, auditors, customers | How do we know that it works? | Assurance cases, one-page report |



Three rules keep the views useful. Show one question per picture. Write the date and the source on it. Mark what is not known, since an empty field in the dependency view has started better conversations than any complete one.

<a id="sec_c_8"></a>

## C.8 Crosswalk to Published Frameworks

The functions of this book can be read together with published frameworks. The crosswalk helps a reader who comes from one of them. It is an orientation and not a claim of conformity.

<a id="tbl-c-11"></a>



Table C.11: Crosswalk to published frameworks

| This book | NIST AI RMF 1.0 | ISO/IEC 42001:2023 | EU AI Act (Regulation (EU) 2024/1689) |
|:---|:---|:---|:---|
| Direction (Chapters <a href="../chapters/ch01-enterprise-ai-foundations.md#sec-enterprise-ai-foundations">1</a>–<a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-ai-value-economics-funding">4</a>) | Govern | Clauses 4 to 6: context, leadership, planning | Article 4: AI literacy as context |
| Portfolio and business (5–8) | Map | Clause 8: operation | Article 26: use according to instructions, oversight, informing workers |
| Governance and tiers (9, 10, 12) | Govern, Map | Clauses 5 and 6; Annex A on policies and organization | Articles 5 and 6, Annex III |
| Assessment (13) | Map, Measure | Risk and impact assessment in clauses 6 and 8 | Articles 9 and 27 |
| Controls (14) | Manage | Annex A | Articles 10, 13, 14 and 50 |
| Platform and suppliers (15–19) | Map, Manage | Annex A on resources, data and third parties | Articles 25 and 53 |
| Assurance (20, 21) | Measure | Clause 9: performance evaluation | Articles 17, 43 and 72 |
| Metrics and evolution (22, 23) | Measure, Manage | Clauses 9 and 10: evaluation, improvement | Articles 72 and 73 |

---

← [Appendix B — Enterprise AI Artifact Schemas](appendix-b-artifact-schemas.md) · [Contents](../../README.md) · [Appendix D — Enterprise AI Review Checklist](appendix-d-review-checklist.md) →
