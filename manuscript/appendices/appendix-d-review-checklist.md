← [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) · [Contents](../../README.md) · [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) →

<a id="sec_app_d"></a>

# Appendix D — Enterprise AI Review Checklist

This appendix turns the review criteria of the book into checklists for architecture boards, AI governance boards and auditors (Sections <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-ai-architecture-reviews">20.2</a> and <a href="../chapters/ch21-assurance-audit-and-certification.md#sec-internal-audit-ai">21.3</a>). It has three parts. D.1 and D.2 decide how deep a review should be. D.3 to <a href="#sec_d_9">D.9</a> examine one use. <a href="#sec_d_10">D.10</a> to <a href="#sec_d_12">D.12</a> examine the practice as a whole.

**How to use the checklists.** Select by tier and novelty and not by habit. A minimal use on a golden path answers D.2 and nothing else. An elevated use with a new pattern is reviewed against D.3 to <a href="#sec_d_9">D.9</a>, without D.8 if it is not an agent. With a known pattern, only its deviations are reviewed. The team prepares the evidence. The conversation takes about an hour and concentrates on the open items. A high-risk use receives all of <a href="#sec_d_3">D.3</a> to <a href="#sec_d_9">D.9</a>, by people who did not help to build it. Ask for evidence and not for confirmation: the second column names a record that would exist if the answer were yes. Close with at most five findings, each with a reason, an owner and a date (Section 20.2.4).

**Combined reviews.** AI questions belong in the review that already takes place. For general architecture, combine these lists with the checklists of the *Enterprise Architecture Handbook* and the *Solutions Architecture Handbook*. For the protection of AI systems, use the *Security Architecture Handbook* ([Chapter 20](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security)). A team should answer each question once.

<a id="sec_d_1"></a>

## D.1 Depth of Review

Two questions decide the depth. How much harm can the use do? How much of it is new to the enterprise?

<a id="tbl-d-1"></a>



Table D.1: Depth of review by tier and novelty

|  | Known pattern | New pattern, model kind or data class |
|:---|:---|:---|
| **Minimal tier** | Automatic checks, samples | Conversation of 30 minutes |
| **Elevated tier** | Review of deviations only | Review with D.3 to <a href="#sec_d_9">D.9</a> |
| **High-risk tier** | Full review with D.3 to <a href="#sec_d_9">D.9</a> | Full review, plus a limited trial |



A first conversation takes place before the first test, when a change is still cheap (Section 20.2.2). A second one precedes the release. A review that takes place only at the end produces exceptions instead of improvements.

<a id="sec_d_2"></a>

## D.2 Triage Questions

The questions take ten minutes. One answer in the right column is enough for more than the automatic path.

<a id="tbl-d-2"></a>



Table D.2: Triage questions for AI uses

| Question | Automatic path if | More if | Section |
|:---|:---|:---|:---|
| Which decision does the result feed? | None, or one with trivial effect | A decision about a person, money or safety | <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-fast-path-low-risk">20.6</a> |
| Which other uses feed the same decision? | None | Two or more | <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-fast-path-low-risk">20.6</a> |
| Who notices an error? | Only the user, at once | Customers, applicants, employees | <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec_12_4_2">12.4.2</a> |
| What may it do alone? | Inform or draft | Act, or recommend to outsiders | <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec_7_2_2">7.2.2</a> |
| Which data does it read? | Public or internal | Personal, confidential, third-party | <a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec_14_5_2">14.5.2</a>, <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec-rights-consent-copyright">17.4</a> |
| Does it read content from outside? | No | Yes, and it can also act | <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec_15_4_2">15.4.2</a> |
| Is a prohibited practice or a high-risk area near? | Clearly not | Employment, credit, education, biometrics, emotion | <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec-classifying-ai-act">12.3</a> |
| Is the pattern new here? | No | Yes | <a href="../chapters/ch20-architecture-governance-for-ai.md#sec_20_2_1">20.2.1</a> |



<a id="sec_d_3"></a>

## D.3 Purpose, Value and Ownership

<a id="tbl-d-3"></a>



Table D.3: Purpose, value and ownership checklist

| Item | Evidence | Section |
|:---|:---|:---|
| The task, the action and the owner are described on one page | Use-case description (<a href="appendix-b-artifact-schemas.md#sec_b_3">Appendix B.3</a>) | <a href="../chapters/ch05-use-case-discovery-and-intake.md#sec-describing-use-case">5.2</a> |
| The use serves a goal of the strategy, or is openly financed as learning | Link to focus capability or experiment fund | <a href="../chapters/ch02-ai-strategy-and-ambition.md#sec-business-strategy-to-ai-strategy">2.1</a>, <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-funding-models-ai">4.4</a> |
| At least one solution without AI was compared | Comparison with the same method | <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec_4_3_4">4.3.4</a>, <a href="../chapters/ch05-use-case-discovery-and-intake.md#sec-when-ai-is-not-the-answer">5.4</a> |
| A baseline existed before the introduction | Measurement with a date | <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec_4_1_3">4.1.3</a> |
| The break-even rate is known, and the test reached it | Value case and test result | <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec_4_3_2">4.3.2</a> |
| A benefits owner has agreed on what happens with released time | Signature, staffing plan | <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec_4_4_5">4.4.5</a> |
| A measure shows what must not get worse | Counterpart in the dashboard | <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec_4_1_5">4.1.5</a>, <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-misleading-metrics">22.5</a> |
| Stop criteria were written before the test | Dated experiment sheet | <a href="../chapters/ch05-use-case-discovery-and-intake.md#sec_5_5_3">5.5.3</a> |



<a id="sec_d_4"></a>

## D.4 Work, Decisions and People

<a id="tbl-d-4"></a>



Table D.4: Work, decisions and people checklist

| Item | Evidence | Section |
|:---|:---|:---|
| Each decision has a level of machine authority and an accountable role | Decision list | <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec-decision-rights">7.2</a> |
| The step after the AI has capacity for its output | Volumes before and after | <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec_7_1_3">7.1.3</a> |
| Reviewers have competence, information, time, authority and motivation | Test with planted errors | <a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec_14_4_3">14.4.3</a>, <a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec_14_4_5">14.4.5</a> |
| Supervision is planned as work | Hours in the staffing plan | <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec_7_3_4">7.3.4</a> |
| Customers know that they are dealing with AI and can reach a person | Monthly test as a customer | <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec_7_4_1">7.4.1</a>, <a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec_14_3_1">14.3.1</a> |
| Employees and representatives were informed before the design was final | Dated information, agreement | <a href="../chapters/ch08-workforce-skills-and-change.md#sec-employee-consultation-trust">8.4</a> |
| Nobody is assessed through usage data from any system | List of reports and their recipients | <a href="../chapters/ch08-workforce-skills-and-change.md#sec_8_4_3">8.4.3</a> |
| The business can work without the use, and has practised it | Report of the last exercise | <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec-business-continuity-without-ai">7.5</a> |



<a id="sec_d_5"></a>

## D.5 Classification, Law and Risk

<a id="tbl-d-5"></a>



Table D.5: Classification, law and risk checklist

| Item | Evidence | Section |
|:---|:---|:---|
| The inventory entry is complete and names who uses the result | Entry confirmed by the owner | <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec-what-inventory-records">12.1</a>, <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec-classifying-forty-seven">12.6</a> |
| Prohibited practices were examined, also for supplier updates | Written answer with date | <a href="../chapters/ch11-ai-regulatory-landscape.md#sec_11_1_2">11.1.2</a>, <a href="../chapters/ch11-ai-regulatory-landscape.md#sec-regulatory-applicability-matrix">11.6</a> |
| The role of the enterprise and possible changes of it are recorded | Role with reason | <a href="../chapters/ch11-ai-regulatory-landscape.md#sec-roles-value-chain">11.2</a> |
| The class under the AI Act has a written reason | Classification record | <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec_12_3_5">12.3.5</a> |
| Data protection, consumer, labour and sector rules were included | Extract of the legal matrix | <a href="../chapters/ch11-ai-regulatory-landscape.md#sec-data-protection-ai">11.3</a>, <a href="../chapters/ch11-ai-regulatory-landscape.md#sec-liability-consumer-sector">11.4</a> |
| Risks are written as chains with an affected person | Risk statements | <a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec_13_1_5">13.1.5</a> |
| Affected people were heard | Notes of the conversations | <a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec_13_3_4">13.3.4</a> |
| The central assumption is measured from the first day | Indicator with threshold | <a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec_13_5_5">13.5.5</a> |
| Residual risk is accepted by an authorized person, with an end date | Signed sentence | <a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec_13_5_3">13.5.3</a> |
| Exclusions of AI in the insurance are known in writing | Answer of the insurer | <a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec_13_5_1">13.5.1</a> |



<a id="sec_d_6"></a>

## D.6 Data and Knowledge

<a id="tbl-d-6"></a>



Table D.6: Data and knowledge checklist

| Item | Evidence | Section |
|:---|:---|:---|
| Every source has an owner in the business | Name per source | <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec_17_3_2">17.3.2</a> |
| Permitted acts are recorded: read, search, summarize, quote | Field per source, clause for third parties | <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec-rights-consent-copyright">17.4</a>, <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec-product-knowledge-ready">17.6</a> |
| Users receive only content that they may see in the source | Test with two identities | <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec_15_4_1">15.4.1</a>, <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec_17_1_5">17.1.5</a> |
| Freshness fits the decision | Value on the connection | <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec_15_3_3">15.3.3</a> |
| Quality was examined per group and not on average | Results by group | <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec-data-quality-representativeness">17.5</a> |
| Deletion reaches indexes and stored answers in a defined time | Test with one document | <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec_17_2_4">17.2.4</a>, <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec_17_3_5">17.3.5</a> |
| Personal data in prompts, logs and test sets have a purpose and an end | Retention rule in operation | <a href="../chapters/ch11-ai-regulatory-landscape.md#sec_11_3_1">11.3.1</a>, <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec_17_4_1">17.4.1</a> |



<a id="sec_d_7"></a>

## D.7 Architecture, Platform and Suppliers

<a id="tbl-d-7"></a>



Table D.7: Architecture, platform and supplier checklist

| Item | Evidence | Section |
|:---|:---|:---|
| The use follows a pattern, and deviations are named | Reference and list of deviations | <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec_15_1_4">15.1.4</a>, <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec-using-governing-reference">15.5</a> |
| Models are reached through the gateway with the identity of the use | Record in the gateway | <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec-model-access-gateways">16.2</a> |
| Business rules are enforced in services and not in the prompt | Test that tries to break a rule | <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec-integration-landscape">15.3</a> |
| Untrusted content triggers actions only within limits that the service enforces | Test with an injected instruction above the limit | <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec_15_4_2">15.4.2</a> |
| Quality is tested with owned cases in each release | Last run with version | <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec-shared-evaluation-observability">16.3</a> |
| A critical use has a tested alternative that shares no critical layer | Comparison by layer, last switch | <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec_16_4_3">16.4.3</a>, <a href="../chapters/ch18-sourcing-models-and-vendors.md#sec-concentration-sovereignty-exit">18.4</a> |
| The catalogue entry names model, version and channel, and the terms of that channel were checked | Catalogue entry, terms | <a href="../chapters/ch18-sourcing-models-and-vendors.md#sec_18_1_4">18.1.4</a> |
| The supplier announces changes, and somebody reads the notices | Role, last notice | <a href="../chapters/ch18-sourcing-models-and-vendors.md#sec_18_3_2">18.3.2</a> |
| New AI functions of the supplier arrive inactive | Clause or configuration | <a href="../chapters/ch18-sourcing-models-and-vendors.md#sec_18_5_2">18.5.2</a> |
| Costs are visible per use, and every identity has a limit | Report of the platform | <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-finops-for-ai">4.5</a> |



<a id="sec_d_8"></a>

## D.8 Agents

The items apply to every system that chooses its steps and causes effects (<a href="../chapters/ch19-enterprise-agent-architecture.md#sec_19_1_1">Section 19.1.1</a>).

<a id="tbl-d-8"></a>



Table D.8: Agent checklist

| Item | Evidence | Section |
|:---|:---|:---|
| Agents of all providers can be cut off by withdrawing identity and tokens | Last exercise, with time | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec_19_5_6">19.5.6</a> |
| Purchases by agents carry a mandate and a unique order number | Test order, refused duplicate | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec_19_4_6">19.4.6</a> |
| Extensions come from one examined catalogue | Central settings, last withdrawal | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec_19_4_7">19.4.7</a> |
| Building without code has zones with approved connectors | Settings of the platform, one refused connection | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec_19_2_6">19.2.6</a> |
| The agent has its own identity, a principal and an owner | Entry in the registry | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-agent-registry-identity">19.2</a> |
| A mandate states actions, limits, totals and duration | One page, signed | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec_19_3_1">19.3.1</a> |
| Limits are enforced outside the model | Rejected action in the record | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec_19_3_2">19.3.2</a> |
| Totals over many small actions are limited | Limit per hour and day | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-agent-mandates">19.3</a> |
| Tools come from the approved catalogue in a fixed version | List of tools | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec_19_4_2">19.4.2</a> |
| Direct and indirect effects on others were examined | Answer to “who reads what it changes?” | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec_19_5_2">19.5.2</a>, <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-first-store-agents">19.6</a> |
| The off switch works within the promised time | Date and time of the last exercise | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec_19_3_5">19.3.5</a> |
| A business measure of the whole process has an owner | Name in the report | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-first-store-agents">19.6</a> |



<a id="sec_d_9"></a>

## D.9 Operation, Evidence and Change

<a id="tbl-d-9"></a>



Table D.9: Operation, evidence and change checklist

| Item | Evidence | Section |
|:---|:---|:---|
| An assurance case states claim, evidence, doubts and limits | Case of three to five pages | <a href="../chapters/ch21-assurance-audit-and-certification.md#sec-assurance-case">21.1</a> |
| Behaviour is observed, and alarms reach a person | Last alarm and reaction | <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec_16_3_3">16.3.3</a> |
| Supervision records arise during the work, with a protected time | Sample of ten records | <a href="../chapters/ch21-assurance-audit-and-certification.md#sec-first-certification-audit">21.6</a> |
| AI incidents have classes, a channel and prepared deadlines | Last near miss reported | <a href="../chapters/ch21-assurance-audit-and-certification.md#sec-post-market-monitoring">21.5</a> |
| Events that require a new evaluation are defined | List, last triggered event | <a href="../chapters/ch01-enterprise-ai-foundations.md#sec_1_5_4">1.5.4</a>, <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec-keeping-inventory-current">12.5</a> |
| The end of support of the model is in the calendar | Entry with date and capacity | <a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-model-platform-change">23.3</a> |
| The use can be retired, with data and access removed | Retirement steps | <a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec_6_5_4">6.5.4</a>, <a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec_23_3_5">23.3.5</a> |



<a id="sec_d_10"></a>

## D.10 Review of the Practice: Direction and Portfolio

The following lists examine the enterprise once a year. The answers should come from two or three real cases and not from the opinion of the people responsible.

<a id="tbl-d-10"></a>



Table D.10: Review of direction and portfolio

| Item | Evidence | Section |
|:---|:---|:---|
| The strategy fits on one page and has stopped proposals | Three proposals answered with *Not now* | <a href="../chapters/ch02-ai-strategy-and-ambition.md#sec-strategy-one-page">2.6</a> |
| Each decision to wait has a trigger that a role observes | Last look at the triggers | <a href="../chapters/ch02-ai-strategy-and-ambition.md#sec_2_4_4">2.4.4</a> |
| Maturity levels are supported by cases | Random case per level | <a href="../chapters/ch03-ai-capability-model-and-maturity.md#sec-assessing-ai-maturity">3.2</a> |
| Foundations have named first and second uses | Roadmap | <a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec_6_4_2">6.4.2</a> |
| Proposals receive an answer within the promised time | Median and longest time | <a href="../chapters/ch05-use-case-discovery-and-intake.md#sec_5_3_5">5.3.5</a> |
| Uses are stopped, and their money moves within the quarter | Last stopped use | <a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-stopping-retiring">6.5</a> |
| Scarce roles appear on the roadmap | Hours per person and month | <a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec_6_4_4">6.4.4</a> |
| Confirmed benefits are separated from estimates | Report | <a href="../chapters/ch22-metrics-and-board-reporting.md#sec_22_2_3">22.2.3</a> |



<a id="sec_d_11"></a>

## D.11 Review of the Practice: Governance and Foundations

<a id="tbl-d-11"></a>



Table D.11: Review of governance and foundations

| Item | Evidence | Section |
|:---|:---|:---|
| One executive answers for AI governance, and everybody knows who may stop a system | Question to five managers | <a href="../chapters/ch09-ai-governance-operating-model.md#sec-mandate-accountability">9.1</a> |
| Each recurring decision has one decider and a time | Decision list, median time | <a href="../chapters/ch09-ai-governance-operating-model.md#sec-bodies-roles-decision-rights">9.2</a> |
| Contributors do not review their own work | Two fields in the register | <a href="../chapters/ch09-ai-governance-operating-model.md#sec_9_3_3">9.3.3</a> |
| The inventory estimates what is still unknown | Number with method | <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec_12_2_5">12.2.5</a> |
| Every control has been tested for its effect | Date of the last test | <a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec-control-set-by-tier">14.6</a> |
| The approved route is faster than the forbidden one | Measured time of both | <a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec_14_5_4">14.5.4</a> |
| Teams choose the platform voluntarily | Share without obligation, reasons for not using it | <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec_16_1_5">16.1.5</a> |
| Common changes pass through the tests of all uses | Last change of a common rule | <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec-consolidating-model-accesses">16.6</a> |
| Concentration is reported by model, platform and region | Figure in the board report | <a href="../chapters/ch18-sourcing-models-and-vendors.md#sec-concentration-sovereignty-exit">18.4</a> |
| Uses are grouped by the decision that they feed | View in the register | <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-fast-path-low-risk">20.6</a> |



<a id="sec_d_12"></a>

## D.12 Review of the Practice: Assurance and Evolution

<a id="tbl-d-12"></a>



Table D.12: Review of assurance and evolution

| Item | Evidence | Section |
|:---|:---|:---|
| Audit examines the completeness of the register and not only its content | Audit plan | <a href="../chapters/ch21-assurance-audit-and-certification.md#sec-internal-audit-ai">21.3</a> |
| Gaps are disclosed and not filled in afterwards | One example | <a href="../chapters/ch21-assurance-audit-and-certification.md#sec-first-certification-audit">21.6</a> |
| Public statements name the scope of a certificate | Text on the website | <a href="../chapters/ch10-ai-management-system.md#sec-one-system-two-standards">10.6</a> |
| The board report contains something that went badly | Last four reports | <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-reporting-executives">22.4</a> |
| Main measures have a counterpart | Pairs in the report | <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-misleading-metrics">22.5</a> |
| Those who feel the consequences receive the report | Distribution list | <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-quarterly-ai-report">22.6</a> |
| Lessons have changed a default | List of changed defaults | <a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec_23_4_2">23.4.2</a> |
| Capacity for renewal is reserved before new work is planned | Share in the plan | <a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec_23_3_3">23.3.3</a> |



An enterprise that can show evidence for half of <a href="#sec_d_10">D.10</a> to <a href="#sec_d_12">D.12</a> is further than most. The missing half is a better agenda for the next year than any general maturity model.

---

← [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) · [Contents](../../README.md) · [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) →
