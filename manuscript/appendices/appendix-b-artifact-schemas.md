← [Appendix A — Worked AI Governance Cases on the Reference Scenario](appendix-a-worked-ai-governance-cases.md) · [Contents](../../README.md) · [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) →

<a id="sec_app_b"></a>

# Appendix B — Enterprise AI Artifact Schemas

The schemas in this appendix describe what each enterprise AI artifact should contain and how to recognize a good one. They are lists of sections and not a mandate to fill them all. Match the depth to the risk tier: a minimal use needs its description and an inventory entry, and a mandate if it is an agent. Most artifacts fit on one page, and the longest should not exceed five.

**Using a schema.** Copy the section names into the tool that people already use. Keep one stable identifier per use, so that the entry, the assessment, the mandate and the evidence can link to each other. Record an owner, a status and a review date for every artifact. Store each fact once, and link to it from the others.

**Who writes what.** The table shows the artifacts in the order in which a use meets them.

<a id="tbl-b-1"></a>



Table B.1: Artifacts of the enterprise AI practice

| Artifact | Written by | Needed for | Schema |
|:---|:---|:---|:---|
| AI strategy on a page | Executive owner, with the enterprise AI architect | The enterprise | B.1 |
| Governance charter | Chair of the board | The enterprise | B.2 |
| Use-case description | Proposer, helped by an analyst | Every proposal | B.3 |
| Value case | Business owner and finance | Every funded use | B.4 |
| Inventory entry | Business owner | Every use | B.5 |
| Risk and impact assessment | Business owner with specialists | Elevated and high-risk uses | B.6 |
| Control mapping | AI risk function | The enterprise | B.7 |
| Model catalogue entry and supplier record | Platform and procurement | Each approved model and supplier | B.8 |
| Agent mandate | Business owner of the agent | Every agent with effects | B.9 |
| Assurance case | Business owner | Elevated and high-risk uses | B.10 |
| Exception | Requesting team | Each deviation | B.11 |
| Quarterly board report | Enterprise AI architect | The enterprise | B.12 |
| Source record | Knowledge or data owner | Every source that a use reads | B.14 |



<a id="sec_b_1"></a>

## B.1 AI Strategy on a Page

The strategy states where AI should make a visible difference and what will not be done (Sections 2.1 and 2.6).

<a id="tbl-b-2"></a>



Table B.2: Schema for an AI strategy on a page

| Section | What to write | Quality check |
|:---|:---|:---|
| Diagnosis | The situation that makes AI matter for this enterprise | Would not fit a competitor word for word |
| Focus capabilities | Two to four business capabilities, each with the goal that it serves | The goal existed before the AI strategy |
| Ambition | Assist, redesign or reinvent, per capability, with the condition for the next level | Differs between capabilities |
| Sourcing position | What is built, bought or awaited, per layer | Data, process and evaluation stay in the enterprise |
| Foundations | The few shared abilities that the focus needs | Each has a named first use |
| Limits | Principles, red lines and risk appetite | Can settle a real case |
| Not now | Ideas that will not be pursued, with triggers | Each trigger belongs to a role |
| Money | Shares for focus uses, foundations and learning | Adds up to the approved budget |
| Measures | Three business measures with a baseline | At least one could get worse |
| Owner and review | Accountable executive, date of the next review | The owner presents it in person |



<a id="sec_b_2"></a>

## B.2 AI Governance Charter

The charter records the mandate of the governance bodies (Sections <a href="../chapters/ch09-ai-governance-operating-model.md#sec_9_1_5">9.1.5</a> and <a href="../chapters/ch09-ai-governance-operating-model.md#sec-setting-up-board">9.6</a>).

<a id="tbl-b-3"></a>



Table B.3: Schema for an AI governance charter

| Section | What to write | Quality check |
|:---|:---|:---|
| Mandate | Reason, scope and the person or body that gave it | Signed by the governing body |
| Accountable executive | One name and role | One, not two |
| Central decisions | A numbered list with maximum times | Everything else is delegated explicitly |
| Composition | Members by role, chair, deputies, guests | Nine members or fewer |
| Rhythm | Meetings, decisions between meetings, minutes | Urgent cases have a route |
| Right to stop | Roles that may pause a system at once | At least three, known to operations |
| Independence | Who may not review what | Whoever contributes does not review |
| Expiry | Date on which the charter ends unless renewed | Two years or less |



<a id="sec_b_3"></a>

## B.3 Use-Case Description

The description opens the portfolio to an idea. It takes less than an hour (<a href="../chapters/ch05-use-case-discovery-and-intake.md#sec_5_2_1">Section 5.2.1</a>).

<a id="tbl-b-4"></a>



Table B.4: Schema for a use-case description

| Section | What to write | Quality check |
|:---|:---|:---|
| Problem | What goes wrong, for whom and how often | Contains a number and no product name |
| Task | What the system should do, as a verb with an object | One task |
| Action | Who does what with the result | The level of authority is recognizable |
| Error | What happens when the output is wrong | The cost for a person is named |
| People | Who is affected, inside and outside | Includes those who never touch the system |
| Data and knowledge | Sources needed, with owners if known | “Unknown” is allowed |
| Measure | What improves, from which baseline | A baseline or a plan to measure it |
| Owner | Who answers for value and harm | A business role |



<a id="sec_b_4"></a>

## B.4 Value Case

The value case justifies money and defines success in advance (<a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-ai-value-economics-funding">Chapter 4</a>).

<a id="tbl-b-5"></a>



Table B.5: Schema for a value case

| Section | What to write | Quality check |
|:---|:---|:---|
| Value hypothesis | Measure, group, baseline, range and date | Could fail |
| What must not get worse | One or two counter-measures | Measured from the first day |
| Benefits | Cash, avoided cost, quality, risk, each with its kind | Released time has a planned use |
| Costs | Model use, platform share, people, evaluation, maintenance, exit | Human effort is included |
| Unit cost | Cost per successful outcome | Failed attempts are in the numerator |
| Scenarios | Low, expected and high, with the main assumption | The low case is really possible |
| Break-even | The rate at which the use covers its cost | Compared with evidence from a test |
| Alternatives | At least one without AI | Compared with the same method |
| Stages | Money per stage and the stop criterion | Written before the first stage |
| Benefits owner | Name, role and dates of the checks | Has signed |



<a id="sec_b_5"></a>

## B.5 Inventory Entry

The entry records nine facts for every use. The upper tiers link to further documents (Section 12.1.2).

<a id="tbl-b-6"></a>



Table B.6: Schema for an inventory entry

| Section | What to write | Quality check |
|:---|:---|:---|
| Name and purpose | What the use is for, in one sentence | Understandable without the project’s name |
| Owner and deputy | Two people in the business | Confirmed within the last twelve months |
| Product and supplier | Where it comes from, including embedded functions | Names the model provider, if known |
| Role of the enterprise | Provider, deployer or both | Reason recorded for upper tiers |
| People and countries | Groups affected and where they live | Includes employees |
| Data categories | Personal, confidential, public | Matches the data catalogue |
| Level of authority | One to five, per kind of decision | Matches the configuration |
| Tier and date | Enterprise tier, legal class and date of the decision | The highest answer decided |
| Status and decision fed | In test, in operation, retired; the decision that uses the result | Names other users of the result |



<a id="sec_b_6"></a>

## B.6 Risk and Impact Assessment

One file serves the risk assessment, the impact assessment, data protection and, where required, fundamental rights (Sections <a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec-ai-impact-assessment">13.3</a> and <a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec-fundamental-rights-data-protection">13.4</a>).

<a id="tbl-b-7"></a>



Table B.7: Schema for a risk and impact assessment

| Section | What to write | Quality check |
|:---|:---|:---|
| Purpose and alternatives | The use, its context and the designs that were compared | Includes doing nothing |
| Affected people | Groups, size, vulnerability, possibilities to object | Some of them were asked |
| Risk statements | Cause, behaviour, effect and affected person | No single words |
| Evidence | Tests with date, version and result | Linked, not described |
| Impact on rights | Privacy, equal treatment, access, dignity | Severity is judged from the person’s side |
| Treatment | Measures, with their kind and their owner | One barrier does not depend on attention |
| Central assumption | The sentence on which the approval rests | Has a measurement from day one |
| Residual risk | What remains, in one sentence | Accepted by an authorized person |
| Conditions and expiry | Limits, reviews and end date | Entered in the calendar |
| Contributors and reviewer | Who helped and who examined | Different people |



<a id="sec_b_7"></a>

## B.7 Control Mapping

The mapping connects sources of duties with a small set of controls (Sections <a href="../chapters/ch11-ai-regulatory-landscape.md#sec-regulatory-applicability-matrix">11.6</a>, <a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec-principles-to-controls">14.1</a> and <a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec-control-set-by-tier">14.6</a>).

<a id="tbl-b-8"></a>



Table B.8: Schema for a control mapping

| Section | What to write | Quality check |
|:---|:---|:---|
| Control | Identifier and a testable sentence | Contains an actor and a verb |
| Purpose | The harm or principle behind it | Could it be fulfilled while the purpose is missed? |
| Sources | Laws, standards and principles that it serves | Several, for most controls |
| Applies to | Tiers and modules | Can be derived from the register |
| Performer | Platform, team or function | One performer |
| Evidence | Record that shows its operation | Arises from the work itself |
| Test of effect | How its real effect is checked | Not only a proof of existence |



<a id="sec_b_8"></a>

## B.8 Model Catalogue Entry and Supplier Record

The first part tells teams what they may use. The second tells the enterprise on whom it depends (Sections <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec_16_2_2">16.2.2</a>, <a href="../chapters/ch18-sourcing-models-and-vendors.md#sec-vendor-model-due-diligence">18.2</a> and <a href="../chapters/ch18-sourcing-models-and-vendors.md#sec-contracts-service-terms">18.3</a>).

<a id="tbl-b-9"></a>



Table B.9: Schema for a model catalogue entry with its supplier record

| Section | What to write | Quality check |
|:---|:---|:---|
| Model and version | Name, version, date of approval | An exact version |
| Suitable for | Tasks and languages, in plain words | Based on own tests |
| Data classes | Highest permitted class | Matches the contract |
| Location and layers | Provider, platform, region, legal system | Shows shared layers with other models |
| End of support | Announced date and successor | In the renewal calendar |
| Terms on change | Notice period for versions and new functions | New functions arrive inactive |
| Terms on data | Use for training, storage, deletion | In the contract and not in a brochure |
| Incidents and evidence | Duty to inform, certificates with scope | Contact tested once |
| Exit | What can be taken along and in which time | Rehearsed for critical uses |



<a id="sec_b_9"></a>

## B.9 Agent Mandate

The mandate gives an agent its authority. It fits on one page (Sections <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-agent-registry-identity">19.2</a> and <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-agent-mandates">19.3</a>).

<a id="tbl-b-10"></a>



Table B.10: Schema for an agent mandate

| Section | What to write | Quality check |
|:---|:---|:---|
| Identity | Identifier of the agent, version, platform | One identity per agent |
| Principal and owner | For whom it acts and who answers for it | Two entries, even if they are the same person |
| Task | One sentence | No “and” |
| May do alone | Actions with limits per case, hour and day | Enforced outside the model |
| Must ask | Situations and the role that approves | Few, with the information needed |
| May never do | Explicit prohibitions | Tested |
| Tools and data | Approved tools and the highest data class | From the catalogue |
| Effects | Systems, people and other agents touched, also indirectly | “Who reads what it changes?” is answered |
| Off switch | Roles, place and expected time | Practised |
| Duration | Start, end, conditions for more or less authority | At most one year |



<a id="sec_b_10"></a>

## B.10 Assurance Case

The assurance case states why a use is acceptable and what would change that opinion (<a href="../chapters/ch21-assurance-audit-and-certification.md#sec-assurance-case">Section 21.1</a>).

<a id="tbl-b-11"></a>



Table B.11: Schema for an assurance case

| Section | What to write | Quality check |
|:---|:---|:---|
| Main claim | Acceptable for what, for whom and where | Limits are part of the sentence |
| Sub-claims | Quality, fairness, security, supervision, operation | Each has an argument |
| Evidence | Results with date, version and source | Could have turned out differently |
| Doubts | Known gaps and open questions | Not empty |
| Not claimed | Uses and groups that are excluded | Matches the information for users |
| Validity | Events that require a new examination | Includes a change of model |
| Signature | Owner and date | The owner can explain it |



<a id="sec_b_11"></a>

## B.11 Exception

An exception permits a deviation for a limited time (<a href="../chapters/ch20-architecture-governance-for-ai.md#sec-ai-exceptions-debt">Section 20.4</a>).

<a id="tbl-b-12"></a>



Table B.12: Schema for an exception

| Section | What to write | Quality check |
|:---|:---|:---|
| Standard | The rule and the part that is not met | One rule per request |
| Reason | Why the rule does not fit here | More than lack of time |
| Risk | What may happen because of the deviation | Written as a chain |
| Compensation | What replaces the missing control | In place before the start |
| End date | At most six months, one extension | Reminder is set |
| Return | How the team comes back to the standard | Has capacity in the plan |
| Decision | Name, date and reason | The owner of the standard decides |



<a id="sec_b_12"></a>

## B.12 Quarterly Board Report

The report fits on one page and always has the same six parts (Sections <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-reporting-executives">22.4</a> and <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-quarterly-ai-report">22.6</a>).

<a id="tbl-b-13"></a>



Table B.13: Schema for a quarterly report on AI

| Section | What to write | Quality check |
|:---|:---|:---|
| Summary | Three sentences | Readable without the rest |
| Measures | Ten to twelve, with previous value, current value and target | Each main measure has a counterpart |
| Most important change | What changed and why | A cause and not only a direction |
| What went badly | One case and its lesson | Never empty |
| Outlook | Duties, risks and renewals for 18 months | Dates and names |
| Requests | Decisions needed from the board | Each with a recommendation |



<a id="sec_b_13"></a>

## B.13 A Completed Example

The following mandate shows how short a completed artifact can be. It belongs to the price agent of the reference retailer, after the correction described in <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-first-store-agents">Section 19.6</a>.

<a id="tbl-b-14"></a>



Table B.14: Completed mandate of the price agent

| Section | Entry |
|:---|:---|
| Identity | AGT-017, version 1.3, store agents platform |
| Principal and owner | Acts for each store; owner is the head of fresh goods |
| Task | Reduces prices of fresh goods close to their expiry date |
| May do alone | Reductions up to 40%, from two days before expiry; at most 60 articles and 1,500 euros of reductions per store and day |
| Must ask | Store manager, for more than 40% or above the daily total |
| May never do | Raise a price; change goods that are not fresh; read customer data |
| Tools and data | Price service, stock events; internal data only |
| Effects | Sales, waste, till prices; read by the order agent, which gives reduced sales a lower weight |
| Off switch | Store manager on the handheld, effective within one minute |
| Duration | Twelve months; review after a rise in store waste of more than 10% |



The line on effects is the most valuable one. It was empty of indirect effects in the first version, and that gap cost 52,000 euros.

<a id="sec_b_14"></a>

## B.14 Source Record

The record states who answers for a source and what may be done with it (Sections <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec-enterprise-knowledge-asset">17.3</a>, <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec-rights-consent-copyright">17.4</a> and 17.6). One source has one record, however many uses read it.

<a id="tbl-b-15"></a>



Table B.15: Schema for a source record

| Section | What to write | Quality check |
|:---|:---|:---|
| Source and class | Name and place; binding, approved or experience | No unclassified content |
| Owner and deputy | Two people in the business | They answer reports of errors |
| Validity | From, until, next review | A date and an event |
| Permitted acts | Read, search, summarize, quote to customers | Contract clause for third parties |
| Ways of use | Training, context, test, records | “Not yet decided” is allowed |
| Personal data | Categories, purpose, legal basis | Covers the new purpose |
| Removal | Copies and indexes, time until deletion takes effect | Tested with one document |

---

← [Appendix A — Worked AI Governance Cases on the Reference Scenario](appendix-a-worked-ai-governance-cases.md) · [Contents](../../README.md) · [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) →
