← [Appendix D — Enterprise AI Review Checklist](appendix-d-review-checklist.md) · [Contents](../../README.md) · [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) →

<a id="sec_app_e"></a>

# Appendix E — Pattern and Anti-Pattern Catalog

This catalogue collects the patterns and anti-patterns that the chapters describe. A pattern is a solution to a recurring problem that has worked in a known context, with known consequences. An anti-pattern looks reasonable at the beginning and leads to the same trouble again and again. The entries are short on purpose. The cited section gives the reasons, the conditions and an example.

**Using the catalogue.** Start from the problem and not from the name. Read the section before you adopt a pattern, since every one of them has a price. Use the anti-patterns in reviews as questions: “Are we doing this?” They work better as a mirror than as an accusation, because almost every enterprise finds itself in several of them.

<a id="sec_e_1"></a>

## E.1 Patterns for Direction and Portfolio

<a id="tbl-e-1"></a>



Table E.1: Patterns for Direction and Portfolio

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Strategy on one page | A long document stops no proposal | Focus, ambition, limits, money and a list called *Not now* | <a href="../chapters/ch02-ai-strategy-and-ambition.md#sec-strategy-one-page">2.6</a> |
| Wait with a trigger | Ideas are postponed and forgotten | A condition, a role that watches it and an interim measure | <a href="../chapters/ch02-ai-strategy-and-ambition.md#sec_2_4_4">2.4.4</a> |
| Red lines published early | Projects are stopped at the end for reasons of values | A short list of uses that will never be accepted, with reasons | <a href="../chapters/ch02-ai-strategy-and-ambition.md#sec_2_5_2">2.5.2</a> |
| Evidence before scores | Maturity is claimed in questionnaires | One real case per claimed level | <a href="../chapters/ch03-ai-capability-model-and-maturity.md#sec_3_2_3">3.2.3</a> |
| Paired increments | Platforms without users, uses without a platform | Each foundation is built with a first and a second use | <a href="../chapters/ch03-ai-capability-model-and-maturity.md#sec_3_4_3">3.4.3</a>, <a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec_6_4_2">6.4.2</a> |
| Money in stages | A weak idea receives the whole budget | Small stages with a stop criterion agreed in advance | <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec_4_3_3">4.3.3</a> |
| Benefits owner | Calculated savings never reach the budget | One person signs what will happen with released time | <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec_4_4_5">4.4.5</a> |
| One entrance, five answers | Proposals wait for months | A page, closing questions and a reasoned answer within days | <a href="../chapters/ch05-use-case-discovery-and-intake.md#sec-intake-criteria-triage">5.3</a> |
| Break-even before accuracy | Teams argue about quality without a target | Calculate the rate at which the use pays, then test it | <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec_4_3_2">4.3.2</a> |
| Capacity limit | Everything is started and nothing finished | A maximum number of uses per stage | <a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec_6_2_3">6.2.3</a> |



<a id="sec_e_2"></a>

## E.2 Patterns for Work and Governance

<a id="tbl-e-2"></a>



Table E.2: Patterns for Work and Governance

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Decision list for a use | “Human in the loop” describes nothing | Each decision gets a role and one of five levels of authority | <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec-decision-rights">7.2</a> |
| Earned authority | Autonomy is granted by enthusiasm | More authority after evidence, less after defined signals | <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec_7_2_5">7.2.5</a>, <a href="../chapters/ch19-enterprise-agent-architecture.md#sec_19_3_4">19.3.4</a> |
| Hand-over with facts | Customers repeat their story to a person | The conversation, the data and the open question are passed on | <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec_7_3_3">7.3.3</a> |
| Practised absence | A fallback exists only on paper | A yearly exercise in which AI is switched off | <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec_7_5_5">7.5.5</a> |
| Introduction in steps | A rollout cannot be corrected | Mixed groups, conditions for the next step, waiting groups as comparison | <a href="../chapters/ch08-workforce-skills-and-change.md#sec_8_5_3">8.5.3</a> |
| Decisions before bodies | Boards without a task | List recurring decisions, assign them, then see what is left for a board | <a href="../chapters/ch09-ai-governance-operating-model.md#sec_9_2_1">9.2.1</a> |
| Author and reviewer apart | Help turns into approval | Two fields in the register that refuse the same name | <a href="../chapters/ch09-ai-governance-operating-model.md#sec_9_3_3">9.3.3</a> |
| One control, several proofs | The same question from four functions | One list of controls, linked to all sources | <a href="../chapters/ch10-ai-management-system.md#sec_10_5_3">10.5.3</a> |
| Four facts to duties | A legal opinion for each project | Country, role, tier and people lead to duties by rule | <a href="../chapters/ch11-ai-regulatory-landscape.md#sec-regulatory-applicability-matrix">11.6</a> |
| The use as the unit | Sensitive functions hide in product entries | Register purposes and not products | <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec_12_1_1">12.1.1</a> |
| Highest answer decides | Averages hide a serious risk | The tier follows from the most critical dimension | <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec_12_4_3">12.4.3</a> |
| Measured assumption | An approval rests on a sentence that is no longer true | Every central assumption has a measurement from day one | <a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec_13_5_5">13.5.5</a> |
| Planted errors | Nobody knows whether supervision works | Known errors are inserted and the share found is measured | <a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec_14_4_5">14.4.5</a> |



<a id="sec_e_3"></a>

## E.3 Patterns for Foundations and Assurance

<a id="tbl-e-3"></a>



Table E.3: Patterns for Foundations and Assurance

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Described connections | Boxes are specified, arrows are not | Freshness, response time, availability and completeness for each line | <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec_15_3_3">15.3.3</a> |
| Separate reading and acting | Untrusted content triggers actions | A use that reads foreign content acts only within limits enforced by the service; beyond them, a person confirms | <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec_15_4_2">15.4.2</a> |
| Thinnest useful platform | A suite of functions without users | Add a function when two uses need it | <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec_16_1_2">16.1.2</a> |
| Model gateway | Keys, contracts and invoices are scattered | One access with identity, limits, records and fallback | <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec-model-access-gateways">16.2</a> |
| Test cases as an asset | Every model change starts from zero | Owned cases that grow with each error | <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec_16_3_2">16.3.2</a> |
| Warm second model | A fallback fails when it is needed | A small share of real traffic on the alternative | <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec_16_4_3">16.4.3</a> |
| Knowledge with an owner | Correct answers from outdated sources | Owner, validity, permitted acts and removal for each source | <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec-enterprise-knowledge-asset">17.3</a>, <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec-product-knowledge-ready">17.6</a> |
| Comparison by layer | Two contracts fail together | Draw application, model, platform and region side by side | <a href="../chapters/ch18-sourcing-models-and-vendors.md#sec_18_4_1">18.4.1</a> |
| Inactive on delivery | Suppliers switch on new functions | A contract clause and a decision before activation | <a href="../chapters/ch18-sourcing-models-and-vendors.md#sec_18_3_2">18.3.2</a>, <a href="../chapters/ch18-sourcing-models-and-vendors.md#sec_18_5_2">18.5.2</a> |
| Written mandate | An agent may do whatever its access permits | One page with limits, enforced outside the model | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-agent-mandates">19.3</a> |
| Neighbour test | Agents disturb each other within their limits | New agents are simulated together with those around them | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec_19_5_2">19.5.2</a> |
| Golden path | Rules are known and not followed | A template in which the rule is already fulfilled | <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-golden-paths-guardrails">20.3</a> |
| Fast path with samples | Minimal uses wait for weeks | Declaration, automatic checks, immediate release, later samples | <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-fast-path-low-risk">20.6</a> |
| Evidence from work | Records are created for the audit | The system writes them at the moment of the action | <a href="../chapters/ch21-assurance-audit-and-certification.md#sec_21_4_3">21.4.3</a>, <a href="../chapters/ch21-assurance-audit-and-certification.md#sec-first-certification-audit">21.6</a> |
| Counterpart measure | A number improves while the service gets worse | Each main measure has a partner that would suffer | <a href="../chapters/ch22-metrics-and-board-reporting.md#sec_22_5_1">22.5.1</a> |
| Renewal calendar | Changes collide in the busiest season | Versions, contracts, laws and peaks in one view, with reserved capacity | <a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-model-platform-change">23.3</a> |



<a id="sec_e_4"></a>

## E.4 Anti-Patterns in Part I — Strategy and Direction

<a id="tbl-e-4"></a>



Table E.4: Anti-patterns from Chapters 1–4

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| Governance as a gate only | The enterprise creates an approval board before it offers an approved platform, a tier model or a policy that teams can read. | <a href="../chapters/ch01-enterprise-ai-foundations.md#sec-what-enterprise-ai-governance-covers">1.1</a> |
| Defining AI by fashion | The policy covers “generative AI tools” because they prompted it. | <a href="../chapters/ch01-enterprise-ai-foundations.md#sec-ai-systems-models-agents">1.2</a> |
| Counting licences as progress | Usage is easy to measure, so it becomes the goal, and managers encourage staff to open the tool. | <a href="../chapters/ch01-enterprise-ai-foundations.md#sec-ai-general-purpose-technology">1.3</a> |
| Enterprise governance that designs systems | The central team reviews prompts and picks vector databases because those subjects are concrete. | <a href="../chapters/ch01-enterprise-ai-foundations.md#sec-enterprise-system-software-levels">1.4</a> |
| Approve and forget | All governance effort goes into the release gate, and none is left for the years that follow. | <a href="../chapters/ch01-enterprise-ai-foundations.md#sec-enterprise-ai-lifecycle">1.5</a> |
| The strategy that is a list of pilots | Every function contributes its favourite, the document adds them up and nobody is disappointed until the money is divided. | <a href="../chapters/ch02-ai-strategy-and-ambition.md#sec-business-strategy-to-ai-strategy">2.1</a> |
| Ambition set by comparison | A competitor announces that hundreds of agents are at work, and the ambition is raised in the next meeting. | <a href="../chapters/ch02-ai-strategy-and-ambition.md#sec-ambition-horizons-risk-appetite">2.2</a> |
| Believing that data is an advantage because there is much of it | Years of records with changing meanings, missing outcomes and unclear rights help nobody. | <a href="../chapters/ch02-ai-strategy-and-ambition.md#sec-where-ai-creates-advantage">2.3</a> |
| Choosing the model first | Months go into comparing models, and the result is announced as the AI strategy. | <a href="../chapters/ch02-ai-strategy-and-ambition.md#sec-build-buy-partner-wait">2.4</a> |
| Principles as public relations | The list is written by communications, published with a photograph and never used in a review. | <a href="../chapters/ch02-ai-strategy-and-ambition.md#sec-ai-principles-guardrails">2.5</a> |
| A map of tools | The “AI capability map” shows a vector database, a notebook service and a model registry. | <a href="../chapters/ch03-ai-capability-model-and-maturity.md#sec-enterprise-ai-capability-map">3.1</a> |
| Maturity as a competition | The enterprise announces that it will reach level 4 by the end of the year. | <a href="../chapters/ch03-ai-capability-model-and-maturity.md#sec-assessing-ai-maturity">3.2</a> |
| Readiness for everything | The enterprise decides that all its data must be clean before AI can start, and begins a programme for the whole estate. | <a href="../chapters/ch03-ai-capability-model-and-maturity.md#sec-readiness">3.3</a> |
| The target without a customer | A capability is raised because the model shows a higher level, and no use has asked for it. | <a href="../chapters/ch03-ai-capability-model-and-maturity.md#sec-target-state-and-gap-analysis">3.4</a> |
| The centre of excellence as an island | A gifted central team builds impressive prototypes, presents them and wonders why no domain adopts them. | <a href="../chapters/ch03-ai-capability-model-and-maturity.md#sec-organizing-ai-capabilities">3.5</a> |
| Multiplying minutes by salaries | A survey asks employees how much time they save, the answer is multiplied by headcount and cost, and the result enters the annual report. | <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-value-hypotheses">4.1</a> |
| The price list as cost model | The business case multiplies tokens by the published price and calls the result “running cost”. | <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-total-cost-ai-use-case">4.2</a> |
| Precision as persuasion | The case promises a return of 317% over 36 months, with a chart. | <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-business-case-under-uncertainty">4.3</a> |
| The innovation budget as a parking place | Uses that nobody wants to own stay in the innovation budget for years. | <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-funding-models-ai">4.4</a> |
| Saving on tokens and paying in people | The platform team moves an assistant to a cheaper model and reports a saving of 60%. | <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-finops-for-ai">4.5</a> |



<a id="sec_e_5"></a>

## E.5 Anti-Patterns in Part II — Portfolio and Business Architecture

<a id="tbl-e-5"></a>



Table E.5: Anti-patterns from Chapters 5–8

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| The idea contest | A campaign with a prize produces 200 ideas in two weeks, and most of them are variations of a chatbot. | <a href="../chapters/ch05-use-case-discovery-and-intake.md#sec-finding-use-cases">5.1</a> |
| The solution written as a problem | “We lack a chatbot in the store app” is a sentence about a missing product. | <a href="../chapters/ch05-use-case-discovery-and-intake.md#sec-describing-use-case">5.2</a> |
| Intake as an approval marathon | To be safe, the form gains one question for each function that was once surprised. | <a href="../chapters/ch05-use-case-discovery-and-intake.md#sec-intake-criteria-triage">5.3</a> |
| The AI label as a source of money | A department learns that AI proposals receive funding and process improvements do not. | <a href="../chapters/ch05-use-case-discovery-and-intake.md#sec-when-ai-is-not-the-answer">5.4</a> |
| The pilot that cannot fail | Its success criterion is “positive feedback from users”, and its participants volunteered. | <a href="../chapters/ch05-use-case-discovery-and-intake.md#sec-experiments-stop-criteria">5.5</a> |
| Seventeen weighted criteria | The model reflects every function’s wish, results lie between 3.1 and 3.4, and the order depends on a weight that somebody changed on Thursday. | <a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-scoring-value-feasibility-risk">6.1</a> |
| The portfolio as a collection | The page lists all AI activities under a common title, and its total impresses the board. | <a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-balancing-portfolio">6.2</a> |
| The eternal pilot | It has no failure to report and no evidence for expansion, so it continues. | <a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-stage-gates">6.3</a> |
| A platform roadmap and a use roadmap that never meet | Two teams publish two charts with different time axes, and the dependencies live in e-mails. | <a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-dependencies-shared-foundations">6.4</a> |
| Stopping by starvation | Nobody decides, so the budget is reduced and the best people are moved. | <a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-stopping-retiring">6.5</a> |
| Paving the old path | AI reproduces each step of a process that was designed for paper, including the approval that exists because of an incident in 2009. | <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec-ai-value-streams-processes">7.1</a> |
| The human as an alibi | A person appears in the process diagram, has eleven seconds per case and is measured by the number of approvals. | <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec-decision-rights">7.2</a> |
| One agent for each old position | The process chart gets new names: “invoice agent”, “checking agent”, “approval agent”. | <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec-redesigning-work-agents">7.3</a> |
| The hidden exit | The path to a human being still exists, five menus deep, and its rare use is reported as proof of satisfaction. | <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec-customer-partner-impact">7.4</a> |
| Availability as the only promise | The contract guarantees 99.9%, so the topic seems settled. | <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec-business-continuity-without-ai">7.5</a> |
| Titles instead of duties | The organization chart shows an “AI champion” in each department, chosen because the person was enthusiastic. | <a href="../chapters/ch08-workforce-skills-and-change.md#sec-roles-competencies-ai">8.1</a> |
| Training on the tool alone | Employees learn where to click and how to phrase a request, and nobody mentions the situations in which they should not use it at all. | <a href="../chapters/ch08-workforce-skills-and-change.md#sec-ai-literacy-programmes">8.2</a> |
| Removing positions on the basis of the demonstration | The savings are booked in the budget before the system has shown its quality in daily work. | <a href="../chapters/ch08-workforce-skills-and-change.md#sec-task-job-redesign">8.3</a> |
| Promising that nothing will change | The sentence calms people for a few weeks and costs credibility for years. | <a href="../chapters/ch08-workforce-skills-and-change.md#sec-employee-consultation-trust">8.4</a> |
| Explaining low use with resistance | The report says that employees “are not ready for AI”. | <a href="../chapters/ch08-workforce-skills-and-change.md#sec-adoption-change-management">8.5</a> |



<a id="sec_e_6"></a>

## E.6 Anti-Patterns in Part III — Governance, Risk and Regulation

<a id="tbl-e-6"></a>



Table E.6: Anti-patterns from Chapters 9–14

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| Governance from the middle | An enthusiastic team writes principles, creates a review process and invites others to take part. | <a href="../chapters/ch09-ai-governance-operating-model.md#sec-mandate-accountability">9.1</a> |
| A matrix with several people who decide | To avoid conflict, the table shows three functions as responsible for the same approval. | <a href="../chapters/ch09-ai-governance-operating-model.md#sec-bodies-roles-decision-rights">9.2</a> |
| The second line as the author | To accelerate a project, the risk team writes the assessment, defines the controls and then approves them. | <a href="../chapters/ch09-ai-governance-operating-model.md#sec-three-lines-challenge">9.3</a> |
| Hybrid as a word for undecided | The presentation shows a circle in the centre and circles around it, and everyone nods. | <a href="../chapters/ch09-ai-governance-operating-model.md#sec-central-federated-hybrid">9.4</a> |
| AI governance as an island | A new office with its own forms, its own tool and its own vocabulary examines everything called AI. | <a href="../chapters/ch09-ai-governance-operating-model.md#sec-integrating-ai-governance">9.5</a> |
| The purchased system | A consultant supplies 60 templates with the enterprise’s logo. | <a href="../chapters/ch10-ai-management-system.md#sec-iso-42001-practice">10.1</a> |
| Objectives that measure the system’s own activity | The report shows 12 meetings, 34 documents and 5 training sessions. | <a href="../chapters/ch10-ai-management-system.md#sec-scope-policy-objectives">10.2</a> |
| Annex A as a work plan | The project starts with control A.2.2 and ends with the last one. | <a href="../chapters/ch10-ai-management-system.md#sec-operational-controls">10.3</a> |
| The certificate as proof of legality | The project file contains the supplier’s ISO/IEC 42001 certificate under the heading “AI Act”. | <a href="../chapters/ch10-ai-management-system.md#sec-quality-management-providers">10.4</a> |
| Integration by document | The manuals of three systems are joined in one file with 200 pages. | <a href="../chapters/ch10-ai-management-system.md#sec-integrating-management-systems">10.5</a> |
| Stopping because a date has moved | The team is dissolved, and knowledge is lost. | <a href="../chapters/ch11-ai-regulatory-landscape.md#sec-eu-ai-act-timeline">11.1</a> |
| One role for the whole enterprise | The policy states “we are a deployer”. | <a href="../chapters/ch11-ai-regulatory-landscape.md#sec-roles-value-chain">11.2</a> |
| Consent as a universal solution | Employees and applicants are asked to agree to the use of AI. | <a href="../chapters/ch11-ai-regulatory-landscape.md#sec-data-protection-ai">11.3</a> |
| Looking only at laws with “AI” in the title | The file contains a perfect analysis of the AI Act, while the claim against the company is based on ordinary contract law. | <a href="../chapters/ch11-ai-regulatory-landscape.md#sec-liability-consumer-sector">11.4</a> |
| The world map of regulation | A consultant’s poster shows 60 countries in five colours. | <a href="../chapters/ch11-ai-regulatory-landscape.md#sec-rules-beyond-eu">11.5</a> |
| Buying a tool before knowing the questions | The governance platform offers 200 fields and a beautiful dashboard. | <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec-what-inventory-records">12.1</a> |
| Discovery as an investigation | The security team presents a list of names with private AI use to department heads. | <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec-discovering-embedded-shadow-ai">12.2</a> |
| Classifying the technology | “It is only a language model” or “it is a neural network, so it is high-risk” are both wrong reasoning. | <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec-classifying-ai-act">12.3</a> |
| Tiering by the project’s hopes | The team chooses the tier in the application form, and the lowest one means the least work. | <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec-enterprise-risk-tiers">12.4</a> |
| The yearly campaign | In November, 47 owners receive a spreadsheet. | <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec-keeping-inventory-current">12.5</a> |
| Importing a catalogue | The register contains 180 risks from a published list, all rated “medium”. | <a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec-sources-ai-risk">13.1</a> |
| The coloured matrix as a result | Twelve points are distributed over a red, yellow and green field. | <a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec-risk-assessment-method">13.2</a> |
| The assessment as an advertisement | The benefits fill four pages, and harms are described as “possible in theory”. | <a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec-ai-impact-assessment">13.3</a> |
| A DPIA with a new title | The team replaces “personal data” with “AI” and submits the document as an impact assessment. | <a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec-fundamental-rights-data-protection">13.4</a> |
| Acceptance by exhaustion | The project is late, three risks remain and the meeting ends in ten minutes. | <a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec-treatment-acceptance">13.5</a> |
| Principles on the website and silence inside | The marketing department publishes seven values, and teams read about them in the press. | <a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec-principles-to-controls">14.1</a> |
| Fairness as a certificate | A consultant examines the model once and confirms that it is “free of bias”. | <a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec-fairness-bias-controls">14.2</a> |
| Transparency as a disclaimer | The notice “AI can make mistakes, please check important information” stands below every answer. | <a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec-transparency-marking">14.3</a> |
| The human in the loop as a fuse | When an error becomes known, the statement is ready: “an employee had confirmed it”. | <a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec-human-oversight-works">14.4</a> |
| Prohibition with exceptions for executives | The policy forbids private tools, and at the next meeting a director presents figures from their own assistant. | <a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec-acceptable-use-shadow-ai">14.5</a> |



<a id="sec_e_7"></a>

## E.7 Anti-Patterns in Part IV — Enterprise Platforms and Foundations

<a id="tbl-e-7"></a>



Table E.7: Anti-patterns from Chapters 15–19

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| The cathedral | A team of architects works for nine months on a complete AI architecture with 80 blocks. | <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec-layers-building-blocks">15.1</a> |
| Shared, therefore free | Teams move work to the platform because it costs them nothing, and the platform team becomes the development department for everybody. | <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec-shared-local-responsibilities">15.2</a> |
| Business rules in the prompt | “Never refund more than 20 euros” is written in the instruction to the model, and the refund interface accepts any amount. | <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec-integration-landscape">15.3</a> |
| Security as a filter in front of the model | The team buys a protection product, connects it and considers the subject closed. | <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec-security-identity-anchors">15.4</a> |
| Measuring success by downloads | The reference architecture has 1,400 page views and a prize from an industry magazine. | <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec-using-governing-reference">15.5</a> |
| Platform by decree | The use of the platform becomes mandatory before it works well. | <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec-platform-as-product">16.1</a> |
| Hiding every difference between models | The gateway offers one uniform interface for all, limited to what every model can do. | <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec-model-access-gateways">16.2</a> |
| A model that judges everything | The evaluation is performed entirely by another model, because this is fast and cheap. | <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec-shared-evaluation-observability">16.3</a> |
| Portability for everything | All 40 uses must run on three providers, and only common functions are permitted. | <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec-multi-provider-portability">16.4</a> |
| Charging too early | The finance department requires cost recovery from the first quarter. | <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec-platform-funding-adoption">16.5</a> |
| First clean up everything | The enterprise decides that AI must wait until all data has been cleaned. | <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec-data-governance-ai">17.1</a> |
| Contracts for everything | A programme writes contracts for 200 data sets, most of which have one consumer. | <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec-data-products-contracts">17.2</a> |
| Connecting everything | The search is connected to the complete file storage, and the enterprise is proud of eleven million documents. | <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec-enterprise-knowledge-asset">17.3</a> |
| It is on the internet, so it is free to use | A team collects texts and images from public websites for a source or a test set. | <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec-rights-consent-copyright">17.4</a> |
| Data quality as a percentage | A dashboard shows 98.7% quality for all data. | <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec-data-quality-representativeness">17.5</a> |
| Choosing a model by ranking | A public benchmark puts a model in first place, and the enterprise signs a contract. | <a href="../chapters/ch18-sourcing-models-and-vendors.md#sec-sourcing-options">18.1</a> |
| Examination after the decision | The department has negotiated for four months and promised a start date, when security and data protection are asked for “a quick check”. | <a href="../chapters/ch18-sourcing-models-and-vendors.md#sec-vendor-model-due-diligence">18.2</a> |
| Negotiating everything | The legal department sends a global provider 40 requests for changes to its terms. | <a href="../chapters/ch18-sourcing-models-and-vendors.md#sec-contracts-service-terms">18.3</a> |
| Independence by number of contracts | The enterprise signs with three model providers and reports that the concentration risk has been solved. | <a href="../chapters/ch18-sourcing-models-and-vendors.md#sec-concentration-sovereignty-exit">18.4</a> |
| A list of prohibited products | The enterprise blocks everything with AI and considers the subject closed. | <a href="../chapters/ch18-sourcing-models-and-vendors.md#sec-embedded-ai">18.5</a> |
| Agents as digital colleagues | They receive names, pictures and a place on the organization chart. | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-agents-as-actors">19.1</a> |
| Registry as a form | Teams must fill in 45 fields for each agent, including personal ones that sort e-mails. | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-agent-registry-identity">19.2</a> |
| Human in the loop as decoration | The documentation states that a person approves every action. | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-agent-mandates">19.3</a> |
| The protocol as a security concept | A project explains that everything is safe because it uses a standard with authorization. | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-agent-interoperability">19.4</a> |
| One agent supervises the others | It is an attractive idea, and it is useful as an additional signal. | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-agent-population">19.5</a> |



<a id="sec_e_8"></a>

## E.8 Anti-Patterns in Part V — Assurance and Evolution

<a id="tbl-e-8"></a>



Table E.8: Anti-patterns from Chapters 20–23

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| Standardizing a product because it is currently the best | Six months later, a better one appears, and the standard protects the past. | <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-ai-architecture-standards">20.1</a> |
| The board as an exam | Teams prepare slides for two weeks, present a perfect world and hope for no questions. | <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-ai-architecture-reviews">20.2</a> |
| A path that only leads to the start | The template creates a running example within an hour, and then the team is alone with operation, tests and evidence. | <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-golden-paths-guardrails">20.3</a> |
| The exception as a reward for persistence | Whoever asks long enough or high enough in the hierarchy receives permission. | <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-ai-exceptions-debt">20.4</a> |
| More paper with less effort | AI writes complete architecture documents, and governance accepts them because all chapters are filled. | <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-ai-architecture-practice">20.5</a> |
| Writing the case after the decision | The use is in operation, an audit is coming, and somebody writes an argument that fits. | <a href="../chapters/ch21-assurance-audit-and-certification.md#sec-assurance-case">21.1</a> |
| Waiting for the last standard | The project is postponed until all harmonised standards have been published. | <a href="../chapters/ch21-assurance-audit-and-certification.md#sec-conformity-assessment">21.2</a> |
| Auditing the model with a checklist for servers | The team examines passwords, backups and change requests, and everything is in order. | <a href="../chapters/ch21-assurance-audit-and-certification.md#sec-internal-audit-ai">21.3</a> |
| Certification as a deadline | The sales department has promised the certificate for the first of June. | <a href="../chapters/ch21-assurance-audit-and-certification.md#sec-certification-management-system">21.4</a> |
| Zero incidents as a success | A dashboard shows “0 AI incidents” for four quarters, and the board is satisfied. | <a href="../chapters/ch21-assurance-audit-and-certification.md#sec-post-market-monitoring">21.5</a> |
| Measuring what the tool offers | The platform supplies calls, tokens and active users, so these are reported. | <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-what-to-measure">22.1</a> |
| Hours saved, added up | Each use reports estimated minutes, and the sum is presented as “120 full-time positions”. | <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-value-adoption-indicators">22.2</a> |
| Traffic lights without rules | Every area sets its own colour, and “yellow” means “please do not ask”. | <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-risk-control-indicators">22.3</a> |
| The demonstration instead of the report | The board sees an impressive live presentation and believes that this is the state of affairs. | <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-reporting-executives">22.4</a> |
| Bonuses on AI numbers | To speed up introduction, managers receive a bonus for the number of active users or automated cases. | <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-misleading-metrics">22.5</a> |
| A trend radar as a work of art | A large circle with 80 terms hangs in the corridor and is renewed once a year. | <a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-ai-horizon-scanning">23.1</a> |
| A roadmap as a promise | The plan for the third year is presented with months and amounts. | <a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-revising-ai-strategy">23.2</a> |
| Always changing immediately | A new version is better on average, so all uses are switched in the same week. | <a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-model-platform-change">23.3</a> |
| Learning as an event | Once a year, there is a workshop on “lessons learned” with coloured cards. | <a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-learning-incidents-experiments">23.4</a> |
| Waiting for maturity | “In two years, this will be a standard function.” | <a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-ai-emerging-directions">23.5</a> |



<a id="sec_e_9"></a>

## E.9 Using the Catalogue in Practice

**Choose a few.** The reference retailer started with four architecture patterns and seven standards (Sections <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec-retailer-reference-architecture">15.6</a> and <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-ai-architecture-standards">20.1</a>). A catalogue of fifty patterns that nobody remembers is worth less than ten that every team knows. Select those that answer a problem you have now.

**Pair each prohibition with a path.** An anti-pattern that is forbidden without an alternative returns under another name. The cited section describes the better way and the first step towards it. If the better way takes longer than the wrong one, change the path first.

**Collect your own.** Exceptions, incidents and reviews show which patterns are missing (Sections 20.3.4 and 23.4). Three teams that solve the same problem in the same way have found a pattern. Three exceptions from the same standard have found an error in it.

**Look at combinations.** Several failures of the reference scenario followed good patterns, one at a time. The fast path released five harmless helpers that formed a sensitive decision. The mandates of two agents were respected, and the agents still drove each other up. Ask of each pattern what happens when everybody uses it.

**Retire entries.** Patterns age with the technology. Some of the protections described here compensate for weaknesses of current models. Review the catalogue yearly, and remove what is no longer needed.

---

← [Appendix D — Enterprise AI Review Checklist](appendix-d-review-checklist.md) · [Contents](../../README.md) · [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) →
