← [Conclusions](../back-matter/conclusions.md) · [Contents](../../README.md) · [Appendix B — Enterprise AI Artifact Schemas](appendix-b-artifact-schemas.md) →

<a id="sec_app_a"></a>

# Appendix A — Worked AI Governance Cases on the Reference Scenario

The chapters develop the AI practice of the reference retailer one concern at a time. This appendix assembles those steps into cases that cross chapters. A.1 describes the organization and its AI practice. A.2 follows one use from idea to renewal. A.3 follows one high-risk use. <a href="#sec_a_4">A.4</a> follows the foundations that all uses share. A.5 follows agents, where limits of single systems were not enough. A.6 brings the failures together, since they carry most of the lessons. <a href="#sec_a_7">A.7</a> lists the canonical facts, and A.8 is an index of cases by chapter.

All figures are illustrative. They describe a fictitious company and are not benchmarks.

<a id="sec_a_1"></a>

## A.1 The Reference Organization

**Context.** The reference retailer is the fictitious, mid-size omnichannel retailer of the companion trilogies. It sells through about 220 stores (180 own and 40 from an acquired chain), a web shop, a mobile app and a marketplace. It has about 7,200 employees. A contact centre with 230 agents answers about 2.6 million contacts a year, of which 600,000 concern orders. The company runs about 150 applications, supplies 62 franchise stores and hires staff in nine countries.

**Starting point.** Three events in one quarter raised the question of AI governance. Two departments asked for the same assistant. A supplier had activated AI in the human resources suite. Internal audit asked for a list of AI systems and received one with 12 entries that nobody trusted (<a href="../chapters/ch01-enterprise-ai-foundations.md#sec-foundations-worked-example">Section 1.6</a>).

**Strategy.** The chief operating officer owns an AI strategy of one page. It focuses on customer order service, on forecasting and replenishment, and on product content. It states seven principles, four red lines and a list called *Not now* (<a href="../chapters/ch02-ai-strategy-and-ambition.md#sec-strategy-one-page">Section 2.6</a>). The AI budget is 3.0 million euros a year: 60% for focus uses, 25% for foundations and 15% for literacy and experiments (<a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-thirty-one-to-twelve">Section 6.6</a>).

**Practice.** One enterprise AI architect works with an AI hub of seven people and part-time AI leads in three domains (<a href="../chapters/ch03-ai-capability-model-and-maturity.md#sec-organizing-ai-capabilities">Section 3.5</a>). A governance board of seven members, chaired by the chief risk officer, takes nine central decisions (<a href="../chapters/ch09-ai-governance-operating-model.md#sec-setting-up-board">Section 9.6</a>). The second line has two AI risk specialists and one privacy specialist.

**Architecture.** AI is a thin fifth platform on four existing ones, with 15 building blocks of which six are new (<a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec-retailer-reference-architecture">Section 15.6</a>). A gateway gives access to three model providers. An evaluation service holds the test cases of all uses.

<a id="tbl-a-1"></a>



Table A.1: The retailer’s AI practice over three years

| Year | Main steps | Chapters |
|:---|:---|:---|
| First year | Scope and inventory, strategy, intake, funding, board, first wave with the order assistant, gateway | <a href="../chapters/ch01-enterprise-ai-foundations.md#sec-enterprise-ai-foundations">1</a>–<a href="../chapters/ch09-ai-governance-operating-model.md#sec-ai-governance-operating-model">9</a>, <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec-ai-inventory-risk-tiering">12</a>, <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec-shared-ai-platform-strategy">16</a> |
| Second year | Certification, controls by tier, copilot and store assistant, second provider, first store agents, board report, three-state roadmap | <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec-ai-business-architecture">7</a>, <a href="../chapters/ch08-workforce-skills-and-change.md#sec-workforce-skills-change">8</a>, <a href="../chapters/ch10-ai-management-system.md#sec-ai-management-system">10</a>, <a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec-ai-risk-impact-assessment">13</a>–<a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-evolving-ai-architecture">23</a> |
| Third year | First state of the roadmap, renewal calendar, agents under mandate, preparation for the high-risk rules of December 2027 | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-enterprise-agent-architecture">19</a>, <a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-evolving-ai-architecture">23</a> |



<a id="sec_a_2"></a>

## A.2 One Use from Idea to Renewal

The customer order assistant is the use that appears in most chapters. Its history shows how the parts of this book depend on each other.

**From two requests to one use.** Customer service and e-commerce had asked for separate assistants. The scoping work merged them into one use with an owner in customer operations (<a href="../chapters/ch01-enterprise-ai-foundations.md#sec-foundations-worked-example">Section 1.6</a>). The strategy then made order service a focus capability with the ambition *redesign* (<a href="../chapters/ch02-ai-strategy-and-ambition.md#sec-strategy-one-page">Section 2.6</a>).

**The business case.** The first proposal promised a saving of 1.14 million euros and showed one cost line of 50,000. The second counted everything. Recurring cost was 470,400 euros a year, of which model use was 11%. The assistant had to resolve 25% of all order contacts, or 42% of its own conversations, to break even. The build of 450,000 euros was released in three stages (<a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-funding-assistant">Section 4.6</a>).

**The redesign.** The team compared three designs on 400 real cases and redesigned the flow. Contact reasons were sorted, and each received a level of machine authority. The assistant informs about deliveries, refunds up to 20 euros within limits and hands sensitive topics to a person. Four experienced agents supervise it with half of their time (<a href="../chapters/ch07-ai-in-the-business-architecture.md#sec-redesigning-order-service">Section 7.6</a>).

**The governance.** The use is in the elevated tier. The retailer is provider and deployer. Customers learn at the start that they are speaking with AI (Sections <a href="../chapters/ch11-ai-regulatory-landscape.md#sec-regulatory-applicability-matrix">11.6</a> and <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec-classifying-forty-seven">12.6</a>). It follows 17 controls plus the modules for uses that talk to customers and act through tools (<a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec-control-set-by-tier">Section 14.6</a>).

**The results.** Six months after release, it resolved 34% of order contacts at 2.31 euros each. By the fourth quarter of the second year, 46% were reported, and the cost had fallen to 1.64 euros. After the correction described below, the values were 37% and 2.04 euros (Sections <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-funding-assistant">4.6</a>, <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-value-adoption-indicators">22.2</a> and 22.6).

**The corrections.** Five corrections changed the use, and each one also changed a rule for all others.

<a id="tbl-a-2"></a>



Table A.2: Five corrections of the order assistant

| What happened | What changed for this use | What changed for all uses |
|:---|:---|:---|
| Launch seven weeks late; one policy specialist was needed by three teams | Two deputies per policy area | Scarce roles appear on the roadmap (<a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-thirty-one-to-twelve">6.6</a>) |
| Only 40% of the calculated benefit reached the budget | Released time planned: less seasonal hiring, shorter waits | No funding without a benefits owner (<a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-funding-assistant">4.6</a>) |
| Model supplier down for three hours on a peak Saturday | Three levels of fallback | Yearly exercise without AI (<a href="../chapters/ch07-ai-in-the-business-architecture.md#sec-redesigning-order-service">7.6</a>) |
| Two providers failed together in one cloud region | Second provider moved to another region | Alternatives compared layer by layer (<a href="../chapters/ch18-sourcing-models-and-vendors.md#sec-second-model-provider">18.6</a>) |
| A hidden “speak to a person” button improved the number | Button restored; corrected value 37% instead of 46% | Every main measure has a counterpart (<a href="../chapters/ch22-metrics-and-board-reporting.md#sec-quarterly-ai-report">22.6</a>) |



**The lesson.** None of the five failures came from a wrong answer of the model. They came from people, money, dependencies and incentives around it. This is why the enterprise level needs a discipline of its own.

<a id="sec_a_3"></a>

## A.3 One High-Risk Use

**The discovery.** The human resources suite ranked candidates, and nobody had decided that it should. The first register listed products, so the ranking disappeared behind “text assistance for job adverts”. A recruiter mentioned the score by chance (<a href="../chapters/ch01-enterprise-ai-foundations.md#sec-foundations-worked-example">Section 1.6</a>). The function was switched off, and the unit of registration became the use.

**The classification.** Selection of candidates belongs to the areas that Annex III of the <span data-source="eu-regulation-2024-1689">AI Act</span> lists as high-risk. The retailer is the deployer. The duties for such systems apply from 2 December 2027 after the amendment of 2026. Data protection and equal treatment law applied from the first day (Sections <a href="../chapters/ch11-ai-regulatory-landscape.md#sec-eu-ai-act-timeline">11.1</a> and <a href="../chapters/ch11-ai-regulatory-landscape.md#sec-regulatory-applicability-matrix">11.6</a>). Training the function with the retailer’s own data was ruled out, since it could have made the retailer a provider (<a href="../chapters/ch10-ai-management-system.md#sec-quality-management-providers">Section 10.4</a>).

**The assessment.** The team compared four designs, spoke with eleven applicants and tested the function with 2,400 old applications. Gaps in employment lowered the result. After a criterion had been switched off, the ratio between the groups rose from 0.71 to 0.93. The board approved three groups with reasons, without a score, for twelve months (<a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec-assessing-candidate-screening">Section 13.6</a>).

**The operation.** The first answer to applicants took nine days instead of 23. Then a specialist asked how many files in the lowest group were actually opened. The share had fallen from 94% to 22%. The human decision, on which the approval rested, existed only on paper. The group rejection was removed, and the ranking now switches itself off when the share falls below 90% (<a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec-assessing-candidate-screening">Section 13.6</a>).

**The certification.** The first scope of the management system excluded the two high-risk uses because they were difficult. After an applicant had asked what the certificate covered, the board moved them forward (<a href="../chapters/ch10-ai-management-system.md#sec-one-system-two-standards">Section 10.6</a>).

**The lesson.** Each approval rests on a central assumption. It must be named and measured from the first day. In this case, it was the sentence “a person decides”.

<a id="sec_a_4"></a>

## A.4 The Shared Foundations

**The baseline.** A questionnaire gave the retailer a maturity of 2.9. A review of nine uses found evidence for 1.8. Four uses were waiting for the same few abilities: owned policies, test sets, a gateway and a route for incidents (<a href="../chapters/ch03-ai-capability-model-and-maturity.md#sec-maturity-baseline">Section 3.6</a>). Money for a second model platform moved to evaluation and to policy owners.

**The platform.** Five accesses to models with three contracts and 23 keys became one gateway in six months. The change took 164 days of work and saved about 140,000 euros a year (<a href="../chapters/ch16-shared-ai-platform-strategy.md#sec-consolidating-model-accesses">Section 16.6</a>). The time from funding to a version in the test environment fell from eleven weeks to four (Section 15.6).

**The knowledge.** The retailer prepared the 6,200 articles behind 80% of the questions, not all 48,000. Usable product texts for electronics rose from 34% to 72%. Fewer returns for “not as described” saved about 230,000 euros a year. This was more than the net benefit of the order assistant (<a href="../chapters/ch17-data-and-knowledge-foundations.md#sec-product-knowledge-ready">Section 17.6</a>).

**The sourcing.** Provider B became the tested second model for six critical uses. Provider C serves the two uses with the highest demands on sovereignty. The share of calls to the first provider fell from 91% to 58% (<a href="../chapters/ch18-sourcing-models-and-vendors.md#sec-second-model-provider">Section 18.6</a>).

**The fast path.** Minimal uses had waited 19 days for an approval that never changed anything. An automatic path reduced this to three hours. Fifty-two uses took it in half a year (<a href="../chapters/ch20-architecture-governance-for-ai.md#sec-fast-path-low-risk">Section 20.6</a>).

<a id="tbl-a-3"></a>



Table A.3: What the shared foundations changed

| Foundation | Before | After | Section |
|:---|:---|:---|:---|
| Uses with a named business owner | 5 | 47 of 47 | <a href="../chapters/ch01-enterprise-ai-foundations.md#sec-foundations-worked-example">1.6</a> |
| Median answer to a proposal | 9 weeks | 8 working days | <a href="../chapters/ch05-use-case-discovery-and-intake.md#sec-triaging-proposals">5.6</a> |
| Median time to first release | 31 weeks | 19 weeks | <a href="../chapters/ch03-ai-capability-model-and-maturity.md#sec-maturity-baseline">3.6</a> |
| Uses with an owner on the model invoice | Unknown | 12 of 12 | <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec-consolidating-model-accesses">16.6</a> |
| Critical uses with a tested second model | 0 of 6 | 6 of 6 | <a href="../chapters/ch18-sourcing-models-and-vendors.md#sec-second-model-provider">18.6</a> |
| Evidence for one use collected | 5 days | 2 hours | <a href="../chapters/ch21-assurance-audit-and-certification.md#sec-first-certification-audit">21.6</a> |
| Quarterly reporting effort | 31 working days | 4 working days | <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-quarterly-ai-report">22.6</a> |



**The lesson.** Foundations earned their money when a named use needed them. Each of them also created a common point of failure, and that point needs the care of a critical system.

<a id="sec_a_5"></a>

## A.5 A Population of Agents

**The inventory.** In the second year, the retailer searched for agents and found 15 with effects on business systems. Six of them had never been called agents by anybody. A further 140 personal ones ran on employees’ accounts (Sections <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-agents-as-actors">19.1</a> and <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-agent-registry-identity">19.2</a>). At the end of the year, 19 agents were registered, each with an identity, an owner and a mandate of one page.

**The pilot.** Three agents began in 24 stores. One orders fresh goods up to 300 euros per article and day. One reduces prices by up to 40%, and one orders repairs up to 200 euros. Limits are enforced outside the model. Employees can reverse each action with two taps (<a href="../chapters/ch19-enterprise-agent-architecture.md#sec-first-store-agents">Section 19.6</a>). Fresh food thrown away fell by 14% in the first three months.

**The interaction.** Then waste rose by 31% in nine stores. The price agent sold salmon cheaply. The order agent saw high sales and ordered more. Both worked within their limits, and both looked excellent on their own measures. The loss was 52,000 euros.

**The correction.** Sales at reduced prices are marked. The registry asks for indirect effects. New agents are tested together with their neighbours. The waste per store became a measure with an owner of its own.

**The related case.** Five small helpers in finance show the same pattern without any agent. Each had passed the fast path with a true declaration. Together they assessed the creditworthiness of 1,300 business customers, among them 210 sole traders. For individuals, this is a high-risk use (<a href="../chapters/ch20-architecture-governance-for-ai.md#sec-fast-path-low-risk">Section 20.6</a>). The register now groups uses by the decision that they feed.

**The lesson.** Governance of single systems is necessary and not sufficient. From a certain number of uses, the enterprise must examine what the parts achieve together.

<a id="sec_a_6"></a>

## A.6 What the Failures Have in Common

Every worked example of this book contains a failure. Read together, 21 of the 23 failures fall into five groups. The other two concern trust.

<a id="tbl-a-4"></a>



Table A.4: Twenty-one of the 23 failures by group

| Group | Cases | Common remedy |
|:---|:---|:---|
| The use changed and nobody noticed | HR ranking (1), agent mood (11), forecast for staff hours (12), five helpers (20) | Events that reopen a decision; ask who uses the result |
| A number hid the truth | Maturity level (3), benefits (4), group rejection (13), correct image marks (14), solved contacts (22), completed records (21) | Test the effect, add a counterpart, protect honest gaps |
| A person or role was missing | Waiting triggers (2), scarce specialist (6), the same reviewer (9), rejected proposal (5) | Tie duties to roles with deputies; talk to people |
| Shared parts failed together | Peak outage (7), central filter (16), one region (18), renewal wave (23) | Fallbacks, staged releases, a common calendar |
| A connection was not described | Old stock data (15), quotation rights (17), two agents (19) | Describe the arrows as carefully as the boxes |



Two cases belong to a sixth theme that runs through all groups, which is trust. A ranking of stores from device data cost the store assistant more than half of its regular users in one region (Section 8.6). A careless sentence on a career page turned a certificate into a misleading claim (Section 10.6). Both were repaired by an honest correction, and both repairs took longer than any technical one.

In none of the 23 cases did somebody act in bad faith. In most of them, every single person had followed the rules. The design of the whole was the cause, and the design of the whole is the subject of this book.

<a id="sec_a_7"></a>

## A.7 Canonical Facts

Other books of the trilogy and the case sites may rely on these facts. A change to one of them is a change of the reference scenario.

<a id="tbl-a-5"></a>



Table A.5: Canonical facts of the retailer’s AI practice

| Fact | Value | Section |
|:---|:---|:---|
| AI uses found in the first inventory | 47: 19 embedded, 9 unapproved employee tools, 19 built or commissioned | <a href="../chapters/ch01-enterprise-ai-foundations.md#sec-foundations-worked-example">1.6</a> |
| Risk tiers of the 47 uses | 0 prohibited, 2 high-risk, 21 elevated, 24 minimal | <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec-classifying-forty-seven">12.6</a> |
| Proposals and funded uses | 31 proposed, 18 tested, 6 stopped, 12 funded | <a href="../chapters/ch05-use-case-discovery-and-intake.md#sec-triaging-proposals">5.6</a> |
| AI budget | 3.0 million euros a year: 1.8 focus, 0.75 foundations, 0.45 literacy and experiments | <a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-thirty-one-to-twelve">6.6</a> |
| Waves of the 12 funded uses | 5, 6 and 2 entries; the order assistant appears twice | <a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-thirty-one-to-twelve">6.6</a> |
| Order contacts | About 600,000 of 2.6 million contacts a year; 230 agents | <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-funding-assistant">4.6</a>, <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec-redesigning-order-service">7.6</a> |
| Order assistant | 450,000 euros to build; 470,400 a year; 34% resolved after six months | <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-funding-assistant">4.6</a> |
| Refund limit of the assistant | 20 euros without a person | <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec-redesigning-order-service">7.6</a> |
| Store assistant | 180 own stores; 94% correct; 54% regular users | <a href="../chapters/ch08-workforce-skills-and-change.md#sec-rolling-out-store-assistant">8.6</a> |
| AI governance board | 7 members, 9 central decisions, 41 decisions in year one, median 12 days | <a href="../chapters/ch09-ai-governance-operating-model.md#sec-setting-up-board">9.6</a> |
| Management system | 141 controls, 64 for both standards; certificate for online trade and marketplace | <a href="../chapters/ch10-ai-management-system.md#sec-one-system-two-standards">10.6</a> |
| Legal matrix | 38 duties from 11 laws, 21 controls | <a href="../chapters/ch11-ai-regulatory-landscape.md#sec-regulatory-applicability-matrix">11.6</a> |
| Candidate screening | 31,000 applications a year, 14 recruiters, 23 to 9 days | <a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec-assessing-candidate-screening">13.6</a> |
| Controls | 31 in total: 4 minimal, 17 elevated, 31 high-risk; 12 automatic | <a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec-control-set-by-tier">14.6</a> |
| Reference architecture | 15 blocks, 6 of them new; four patterns; 310,000 euros a year | <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec-retailer-reference-architecture">15.6</a> |
| Gateway | Five accesses to one in six months; 99.94% available | <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec-consolidating-model-accesses">16.6</a> |
| Test cases | 3,100 for 14 uses after eight months; 3,900 at the fifth model change | <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec-shared-evaluation-observability">16.3</a>, <a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-model-platform-change">23.3</a> |
| Product knowledge | 6,200 of 48,000 articles prepared in 410 days | <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec-product-knowledge-ready">17.6</a> |
| Model providers | A main, B second for six critical uses, C for two sensitive uses | <a href="../chapters/ch18-sourcing-models-and-vendors.md#sec-second-model-provider">18.6</a> |
| Registered agents | 19 at the end of year two; three in the store pilot | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-agent-registry-identity">19.2</a>, <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-first-store-agents">19.6</a> |
| Architecture standards for AI | 11 | <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-ai-architecture-standards">20.1</a> |
| Certification audit | 2 and 6 days; 38,000 euros; no major and 4 minor nonconformities | <a href="../chapters/ch21-assurance-audit-and-certification.md#sec-first-certification-audit">21.6</a> |
| Board report | One page, 12 measures, 4 working days a quarter | <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-quarterly-ai-report">22.6</a> |
| Roadmap | Reliable (month 9), Connected (month 21), Open (month 36); 22% for renewal | <a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-three-year-ai-roadmap">23.6</a> |



Facts that describe the company outside AI are not repeated here. They come from the *Enterprise Architecture Handbook* and the *Security Architecture Handbook*.

<a id="sec_a_8"></a>

## A.8 Case Index

<a id="tbl-a-6"></a>



Table A.6: Worked examples and their failures

| Chapter | Worked example | Main result | Failure |
|:---|:---|:---|:---|
| <a href="../chapters/ch01-enterprise-ai-foundations.md#sec-enterprise-ai-foundations">1</a> | Scoping AI governance | From 12 to 47 known uses | Candidate ranking hidden in a product entry |
| <a href="../chapters/ch02-ai-strategy-and-ambition.md#sec-ai-strategy-and-ambition">2</a> | An AI strategy on one page | Focus share 20% to 58% | Triggers met and nobody watching |
| <a href="../chapters/ch03-ai-capability-model-and-maturity.md#sec-ai-capability-model-and-maturity">3</a> | A maturity baseline | 2.9 claimed, 1.8 evidenced | Test sets invented by developers |
| <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-ai-value-economics-funding">4</a> | Funding the order assistant | Break-even at 25% | Benefits without an owner |
| <a href="../chapters/ch05-use-case-discovery-and-intake.md#sec-use-case-discovery-intake">5</a> | Triaging 31 proposals | Answer in 8 working days | Good idea in a bad text, solved in secret |
| <a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-portfolio-prioritization-roadmap">6</a> | From 31 proposals to 12 | Three waves | One specialist for three teams |
| <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec-ai-business-architecture">7</a> | Redesigning order service | Refund in one day | Outage on a peak Saturday |
| <a href="../chapters/ch08-workforce-skills-and-change.md#sec-workforce-skills-change">8</a> | An assistant for stores | Wait of 11 minutes to 2 | Ranking of stores from device data |
| <a href="../chapters/ch09-ai-governance-operating-model.md#sec-ai-governance-operating-model">9</a> | Setting up the board | 41 decisions, median 12 days | Author and reviewer were the same person |
| <a href="../chapters/ch10-ai-management-system.md#sec-ai-management-system">10</a> | One system for two standards | 64 shared controls | “Our AI is certified” on the career page |
| <a href="../chapters/ch11-ai-regulatory-landscape.md#sec-ai-regulatory-landscape">11</a> | A regulatory matrix | 38 duties, 21 controls | Emotion score in a supplier update |
| <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec-ai-inventory-risk-tiering">12</a> | Classifying 47 uses | 52 days of work | Forecast used to plan working hours |
| <a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec-ai-risk-impact-assessment">13</a> | Assessing candidate screening | Ratio 0.71 to 0.93 | Group rejection without reading |
| <a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec-responsible-ai-controls">14</a> | Controls by tier | 74 requirements to 31 controls | Marked images that showed the wrong size |
| <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec-enterprise-ai-reference-architecture">15</a> | The reference architecture | Six new blocks | Stock data 14 hours old |
| <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec-shared-ai-platform-strategy">16</a> | One access to models | 140,000 euros a year saved | Central filter that stopped other uses |
| <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec-data-knowledge-foundations">17</a> | Product knowledge | 34% to 72% usable texts | Quotations without the right to quote |
| <a href="../chapters/ch18-sourcing-models-and-vendors.md#sec-sourcing-models-vendors">18</a> | A second provider | Switch in nine minutes | Both providers in one region |
| <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-enterprise-agent-architecture">19</a> | The first store agents | 14% less waste | Two agents in a loop |
| <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-architecture-governance-ai">20</a> | A fast path | 19 days to 3 hours | Five helpers, one credit assessment |
| <a href="../chapters/ch21-assurance-audit-and-certification.md#sec-assurance-audit-certification">21</a> | The first certification audit | No major nonconformity | Records filled in afterwards |
| <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-metrics-board-reporting">22</a> | The quarterly report | One page, 12 measures | A hidden button that improved the number |
| <a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-evolving-ai-architecture">23</a> | A three-year roadmap | Three stable states | Three renewals in the same weeks |

---

← [Conclusions](../back-matter/conclusions.md) · [Contents](../../README.md) · [Appendix B — Enterprise AI Artifact Schemas](appendix-b-artifact-schemas.md) →
