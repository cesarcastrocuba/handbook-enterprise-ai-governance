← [Appendix D — Enterprise AI Review Checklist](appendix-d-review-checklist.md) · [Contents](../../README.md) · [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) →

<a id="sec_app_e"></a>

# Appendix E — Pattern and Anti-Pattern Catalog

This catalogue collects the patterns and anti-patterns that the chapters describe. A pattern is a solution to a recurring problem that has worked in a known context, with known consequences. An anti-pattern looks reasonable at the beginning and leads to the same trouble again and again. The entries are short on purpose. The cited section gives the reasons, the conditions and an example.

**Using the catalogue.** Start from the problem and not from the name. Read the section before you adopt a pattern, since every one of them has a price. Use the anti-patterns in reviews as questions: “Are we doing this?” They work better as a mirror than as an accusation, because almost every enterprise finds itself in several of them.

<a id="sec_e_1"></a>

## E.1 Patterns for Direction and Portfolio

<a id="tbl-e-1"></a>



Table E.1: Patterns for direction and portfolio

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



Table E.2: Patterns for work and governance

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



Table E.3: Patterns for foundations and assurance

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
| Evidence from work | Records are created for the audit | The system writes them at the moment of the action | <a href="../chapters/ch21-assurance-audit-and-certification.md#sec_21_4_3">21.4.3</a> |
| Counterpart measure | A number improves while the service gets worse | Each main measure has a partner that would suffer | <a href="../chapters/ch22-metrics-and-board-reporting.md#sec_22_5_1">22.5.1</a> |
| Renewal calendar | Changes collide in the busiest season | Versions, contracts, laws and peaks in one view, with reserved capacity | <a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-model-platform-change">23.3</a> |



<a id="sec_e_4"></a>

## E.4 Anti-Patterns in Part I — Strategy and Direction

<a id="tbl-e-4"></a>



Table E.4: Anti-patterns in Part I

| Anti-pattern | What goes wrong | Better | Section |
|:---|:---|:---|:---|
| Governance as a gate only | The enterprise creates an approval board before it offers an approved platform, a tier model or a policy that teams can read. | Publish the rules and offer the approved path before requiring the approval. | <a href="../chapters/ch01-enterprise-ai-foundations.md#sec-what-enterprise-ai-governance-covers">1.1</a> |
| Defining AI by fashion | The policy covers “generative AI tools” because they prompted it. | Define scope by inference and effect, and let the definition survive the next wave. | <a href="../chapters/ch01-enterprise-ai-foundations.md#sec-ai-systems-models-agents">1.2</a> |
| Counting licences as progress | Usage is easy to measure, so it becomes the goal, and managers encourage staff to open the tool. Activity rises while the process stays as it was. | Measure the process that should improve, and treat usage only as an early sign. | <a href="../chapters/ch01-enterprise-ai-foundations.md#sec-ai-general-purpose-technology">1.3</a> |
| Enterprise governance that designs systems | The central team reviews prompts and picks vector databases because those subjects are concrete. Meanwhile nobody settles the risk appetite or the sourcing posture, which only the enterprise can decide. | Leave system choices to system architects and check their results. | <a href="../chapters/ch01-enterprise-ai-foundations.md#sec-enterprise-system-software-levels">1.4</a> |
| Approve and forget | All governance effort goes into the release gate, and none is left for the years that follow. The enterprise can prove that each system was acceptable once. | Reserve effort for re-evaluation from the start, and let low tiers pass release quickly to pay for it. | <a href="../chapters/ch01-enterprise-ai-foundations.md#sec-enterprise-ai-lifecycle">1.5</a> |
| The strategy that is a list of pilots | Every function contributes its favourite, the document adds them up and nobody is disappointed until the money is divided. | Start from the goals, accept that most functions will not appear on the page, and explain to them what they will receive instead. | <a href="../chapters/ch02-ai-strategy-and-ambition.md#sec-business-strategy-to-ai-strategy">2.1</a> |
| Ambition set by comparison | A competitor announces that hundreds of agents are at work, and the ambition is raised in the next meeting. Announcements describe intentions, and sometimes only budgets. | Ask which customer or cost result the competitor has shown, and adjust the ambition only if the diagnosis has changed. | <a href="../chapters/ch02-ai-strategy-and-ambition.md#sec-ambition-horizons-risk-appetite">2.2</a> |
| Believing that data is an advantage because there is much of it | Years of records with changing meanings, missing outcomes and unclear rights help nobody. | Name the decision that the data improves, show the improvement on a sample, and only then call it an asset. | <a href="../chapters/ch02-ai-strategy-and-ambition.md#sec-where-ai-creates-advantage">2.3</a> |
| Choosing the model first | Months go into comparing models, and the result is announced as the AI strategy. The model is the layer that changes fastest and is easiest to replace. | Decide first which data, actions and evaluation the enterprise must own, and keep the model exchangeable. | <a href="../chapters/ch02-ai-strategy-and-ambition.md#sec-build-buy-partner-wait">2.4</a> |
| Principles as public relations | The list is written by communications, published with a photograph and never used in a review. When an incident happens, journalists compare the page with the practice. | Publish a principle only when somebody can show the control behind it. | <a href="../chapters/ch02-ai-strategy-and-ambition.md#sec-ai-principles-guardrails">2.5</a> |
| A map of tools | The “AI capability map” shows a vector database, a notebook service and a model registry. It answers what was installed. | Replace each product name with the outcome it should produce. | <a href="../chapters/ch03-ai-capability-model-and-maturity.md#sec-enterprise-ai-capability-map">3.1</a> |
| Maturity as a competition | The enterprise announces that it will reach level 4 by the end of the year. Teams write the documents that level 4 requires, and the date is met. | Set targets only for capabilities that a funded use needs, and confirm the level through cases. | <a href="../chapters/ch03-ai-capability-model-and-maturity.md#sec-assessing-ai-maturity">3.2</a> |
| Readiness for everything | The enterprise decides that all its data must be clean before AI can start, and begins a programme for the whole estate. | Clean the data that the next use needs, with that use as the measure of enough. | <a href="../chapters/ch03-ai-capability-model-and-maturity.md#sec-readiness">3.3</a> |
| The target without a customer | A capability is raised because the model shows a higher level, and no use has asked for it. The increment is delivered, demonstrated and forgotten. | Refuse any increment that cannot name the use, the person and the month in which it will first be needed. | <a href="../chapters/ch03-ai-capability-model-and-maturity.md#sec-target-state-and-gap-analysis">3.4</a> |
| The centre of excellence as an island | A gifted central team builds impressive prototypes, presents them and wonders why no domain adopts them. Nobody in the domains asked for them or has time to run them. | Give the hub a service mandate, measure it by the success of others, and let domains own the uses. | <a href="../chapters/ch03-ai-capability-model-and-maturity.md#sec-organizing-ai-capabilities">3.5</a> |
| Multiplying minutes by salaries | A survey asks employees how much time they save, the answer is multiplied by headcount and cost, and the result enters the annual report. Self-reported savings are impressions. | Measure the output of the process, and value released time only where a decision exists about its use. | <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-value-hypotheses">4.1</a> |
| The price list as cost model | The business case multiplies tokens by the published price and calls the result “running cost”. It omits the people, the platform and the failures. | Calculate one complete case by hand, from the first question to the last correction, before building any spreadsheet. | <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-total-cost-ai-use-case">4.2</a> |
| Precision as persuasion | The case promises a return of 317% over 36 months, with a chart. All of it rests on one adoption rate that somebody estimated in a meeting. | Show the assumption first, state its evidence and calculate the point at which the result becomes negative. | <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-business-case-under-uncertainty">4.3</a> |
| The innovation budget as a parking place | Uses that nobody wants to own stay in the innovation budget for years. They are too successful to stop and too unproven to adopt. | Give every experiment an end date, and require that a domain takes over its cost at that date or that it ends. | <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-funding-models-ai">4.4</a> |
| Saving on tokens and paying in people | The platform team moves an assistant to a cheaper model and reports a saving of 60%. Hand-overs to staff rise by three points, and that costs four times the saving. | Report cost per successful outcome, and let no cost change pass without the evaluation of a release. | <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-finops-for-ai">4.5</a> |



<a id="sec_e_5"></a>

## E.5 Anti-Patterns in Part II — Portfolio and Business Architecture

<a id="tbl-e-5"></a>



Table E.5: Anti-patterns in Part II

| Anti-pattern | What goes wrong | Better | Section |
|:---|:---|:---|:---|
| The idea contest | A campaign with a prize produces 200 ideas in two weeks, and most of them are variations of a chatbot. The organizers are overwhelmed and choose the ones that present best. | Ask a few domains for problems, answer all of them, and widen the invitation when answers keep pace. | <a href="../chapters/ch05-use-case-discovery-and-intake.md#sec-finding-use-cases">5.1</a> |
| The solution written as a problem | “We lack a chatbot in the store app” is a sentence about a missing product, and the real difficulty stays unknown. | Ask what customers try to do today and where they fail. If nobody can answer, spend a day in a store. | <a href="../chapters/ch05-use-case-discovery-and-intake.md#sec-describing-use-case">5.2</a> |
| Intake as an approval marathon | To be safe, the form gains one question for each function that was once surprised. After a year it has 64 questions, and all of them are mandatory. | Keep the entrance small, and let the provisional tier decide who asks further questions later. | <a href="../chapters/ch05-use-case-discovery-and-intake.md#sec-intake-criteria-triage">5.3</a> |
| The AI label as a source of money | A department learns that AI proposals receive funding and process improvements do not. It therefore adds a model to a problem that needs a form. | Give solutions without AI a small budget of their own, and count them as results of the intake. | <a href="../chapters/ch05-use-case-discovery-and-intake.md#sec-when-ai-is-not-the-answer">5.4</a> |
| The pilot that cannot fail | Its success criterion is “positive feedback from users”, and its participants volunteered. The result is always yes, and it predicts nothing. | Ask the sponsor to complete the sentence “we would stop if” before the start. | <a href="../chapters/ch05-use-case-discovery-and-intake.md#sec-experiments-stop-criteria">5.5</a> |
| Seventeen weighted criteria | The model reflects every function’s wish, results lie between 3.1 and 3.4, and the order depends on a weight that somebody changed on Thursday. | Use six questions, show the disagreements and let the committee decide between uses that are close. | <a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-scoring-value-feasibility-risk">6.1</a> |
| The portfolio as a collection | The page lists all AI activities under a common title, and its total impresses the board. Nothing is ever compared, moved or ended because of it. | If the last three reviews changed no allocation, the enterprise has a catalogue and not a portfolio. | <a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-balancing-portfolio">6.2</a> |
| The eternal pilot | It has no failure to report and no evidence for expansion, so it continues. Users get used to it, and one day it cannot be switched off. | Give every pilot an end date on which access stops unless the gate has said yes. | <a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-stage-gates">6.3</a> |
| A platform roadmap and a use roadmap that never meet | Two teams publish two charts with different time axes, and the dependencies live in e-mails. | Draw both on one page, connect them with lines and discuss only the lines. | <a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-dependencies-shared-foundations">6.4</a> |
| Stopping by starvation | Nobody decides, so the budget is reduced and the best people are moved. The use continues with two part-time employees and unchanged risk. | Decide in one meeting and finish within weeks. | <a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-stopping-retiring">6.5</a> |
| Paving the old path | AI reproduces each step of a process that was designed for paper, including the approval that exists because of an incident in 2009. | Remove what nobody would miss, and then decide what AI should do with the rest. | <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec-ai-value-streams-processes">7.1</a> |
| The human as an alibi | A person appears in the process diagram, has eleven seconds per case and is measured by the number of approvals. When something goes wrong, that person is responsible. | If a review cannot change the result in practice, remove it and design a control that can. | <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec-decision-rights">7.2</a> |
| One agent for each old position | The process chart gets new names: “invoice agent”, “checking agent”, “approval agent”. They pass work to each other in the same sequence as before, now with additional ways to misunderstand. | One agent with good tools and one attentive person often suffice. | <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec-redesigning-work-agents">7.3</a> |
| The hidden exit | The path to a human being still exists, five menus deep, and its rare use is reported as proof of satisfaction. | Count how many customers leave without an answer, and test the way to a person every month as a customer would. | <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec-customer-partner-impact">7.4</a> |
| Availability as the only promise | The contract guarantees 99.9%, so the topic seems settled. The figure says nothing about wrong results, usage limits or a model withdrawn at short notice. | Ask what the business would do in each of the four failure modes, and write the answer beside the contract. | <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec-business-continuity-without-ai">7.5</a> |
| Titles instead of duties | The organization chart shows an “AI champion” in each department, chosen because the person was enthusiastic. There are no hours, no tasks and no authority. | Give the role half a day a week and a clear task, or do not create it. | <a href="../chapters/ch08-workforce-skills-and-change.md#sec-roles-competencies-ai">8.1</a> |
| Training on the tool alone | Employees learn where to click and how to phrase a request, and nobody mentions the situations in which they should not use it at all. | Give the limits as much time as the functions. | <a href="../chapters/ch08-workforce-skills-and-change.md#sec-ai-literacy-programmes">8.2</a> |
| Removing positions on the basis of the demonstration | The savings are booked in the budget before the system has shown its quality in daily work. When exceptions appear, the people who understood them have left. | Adjust staffing after the evidence, and use natural turnover wherever the time allows it. | <a href="../chapters/ch08-workforce-skills-and-change.md#sec-task-job-redesign">8.3</a> |
| Promising that nothing will change | The sentence calms people for a few weeks and costs credibility for years. | Say what will change, what is certain and what is open. People can deal with a difficult truth better than with a friendly untruth. | <a href="../chapters/ch08-workforce-skills-and-change.md#sec-employee-consultation-trust">8.4</a> |
| Explaining low use with resistance | The report says that employees “are not ready for AI”. In most cases they tried it, it did not help, and they returned to their work. | Ask five of them what happened the last time, and correct that. | <a href="../chapters/ch08-workforce-skills-and-change.md#sec-adoption-change-management">8.5</a> |



<a id="sec_e_6"></a>

## E.6 Anti-Patterns in Part III — Governance, Risk and Regulation

<a id="tbl-e-6"></a>



Table E.6: Anti-patterns in Part III

| Anti-pattern | What goes wrong | Better | Section |
|:---|:---|:---|:---|
| Governance from the middle | An enthusiastic team writes principles, creates a review process and invites others to take part. Nobody has authorized it. It works until the first important project says no. | Obtain the mandate first, even if this takes two months, and use the time to collect the decisions that are missing. | <a href="../chapters/ch09-ai-governance-operating-model.md#sec-mandate-accountability">9.1</a> |
| A matrix with several people who decide | To avoid conflict, the table shows three functions as responsible for the same approval. Each waits for the others, and the project waits for all. | Allow only one decider per row. If two are really necessary, there are two decisions. | <a href="../chapters/ch09-ai-governance-operating-model.md#sec-bodies-roles-decision-rights">9.2</a> |
| The second line as the author | To accelerate a project, the risk team writes the assessment, defines the controls and then approves them. Everybody praises the cooperation. The enterprise has lost its second opinion without noticing it. | Let specialists explain and give examples, and let the owner write. | <a href="../chapters/ch09-ai-governance-operating-model.md#sec-three-lines-challenge">9.3</a> |
| Hybrid as a word for undecided | The presentation shows a circle in the centre and circles around it, and everyone nods. Nobody has said which decisions belong where. | Replace the picture with the decision list, and settle each row that two units claim. | <a href="../chapters/ch09-ai-governance-operating-model.md#sec-central-federated-hybrid">9.4</a> |
| AI governance as an island | A new office with its own forms, its own tool and its own vocabulary examines everything called AI. Projects describe themselves as “analytics” to avoid it. | Integrate first and add second. | <a href="../chapters/ch09-ai-governance-operating-model.md#sec-integrating-ai-governance">9.5</a> |
| The purchased system | A consultant supplies 60 templates with the enterprise’s logo. The audit is passed, and employees never see the documents. | Write only what is done, and do what is written. | <a href="../chapters/ch10-ai-management-system.md#sec-iso-42001-practice">10.1</a> |
| Objectives that measure the system’s own activity | The report shows 12 meetings, 34 documents and 5 training sessions. Everything is green. Nobody can say whether customers are better protected. | For each objective, ask what would be different outside the governance team if it were achieved. | <a href="../chapters/ch10-ai-management-system.md#sec-scope-policy-objectives">10.2</a> |
| Annex A as a work plan | The project starts with control A.2.2 and ends with the last one. Every control receives a document. Risks are assessed at the end, so that they fit. | Start with uses and risks, select controls and use the annex as a final check for gaps. | <a href="../chapters/ch10-ai-management-system.md#sec-operational-controls">10.3</a> |
| The certificate as proof of legality | The project file contains the supplier’s ISO/IEC 42001 certificate under the heading “AI Act”. Nobody has checked the role, the tier or the instructions for use. | Keep three questions apart: is the organization well managed, does the product comply and do we use it as intended? | <a href="../chapters/ch10-ai-management-system.md#sec-quality-management-providers">10.4</a> |
| Integration by document | The manuals of three systems are joined in one file with 200 pages. The processes, people and dates remain separate. | Begin with one calendar, one list of measures and one register. The documents will follow. | <a href="../chapters/ch10-ai-management-system.md#sec-integrating-management-systems">10.5</a> |
| Stopping because a date has moved | The team is dissolved, and knowledge is lost. One year later, it must begin again with less time. | Use postponed dates for the slow tasks: contracts, records and training of supervisors. | <a href="../chapters/ch11-ai-regulatory-landscape.md#sec-eu-ai-act-timeline">11.1</a> |
| One role for the whole enterprise | The policy states “we are a deployer”. This is correct for 40 systems and wrong for the assistant that the enterprise has developed and offers to partners. | Record the role per use, and repeat the question with every significant change. | <a href="../chapters/ch11-ai-regulatory-landscape.md#sec-roles-value-chain">11.2</a> |
| Consent as a universal solution | Employees and applicants are asked to agree to the use of AI. In a relationship of dependency, consent is rarely free, and it can be withdrawn. | Look for another legal basis first. If none exists, question the use itself. | <a href="../chapters/ch11-ai-regulatory-landscape.md#sec-data-protection-ai">11.3</a> |
| Looking only at laws with “AI” in the title | The file contains a perfect analysis of the AI Act, while the claim against the company is based on ordinary contract law. | Begin with the harm: who could suffer what damage? Then ask which laws deal with it. | <a href="../chapters/ch11-ai-regulatory-landscape.md#sec-liability-consumer-sector">11.4</a> |
| The world map of regulation | A consultant’s poster shows 60 countries in five colours. It hangs in the corridor, and no use has been connected with it. | Begin with your own uses and the countries of the people affected. | <a href="../chapters/ch11-ai-regulatory-landscape.md#sec-rules-beyond-eu">11.5</a> |
| Buying a tool before knowing the questions | The governance platform offers 200 fields and a beautiful dashboard. After a year, it contains the 20 systems of the pilot project. | Begin with a simple list and real decisions. Buy a tool when the list becomes too small. | <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec-what-inventory-records">12.1</a> |
| Discovery as an investigation | The security team presents a list of names with private AI use to department heads. The next survey is empty, and use moves to private phones. | Report totals, offer an alternative and thank the people who tell you. | <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec-discovering-embedded-shadow-ai">12.2</a> |
| Classifying the technology | “It is only a language model” or “it is a neural network, so it is high-risk” are both wrong reasoning. The class follows from the intended purpose and the context. | Write the purpose first, in the words of the business, and hide the technology until the end. | <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec-classifying-ai-act">12.3</a> |
| Tiering by the project’s hopes | The team chooses the tier in the application form, and the lowest one means the least work. Nobody lies, and everybody is optimistic. | Let the team answer the facts, let the rule determine the tier, and let a person without a stake confirm it. | <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec-enterprise-risk-tiers">12.4</a> |
| The yearly campaign | In November, 47 owners receive a spreadsheet. In December, 30 have answered, of whom 25 confirmed everything without reading it. In January, the register is declared complete. | Connect updates with events, and use the campaign only to find out which events are missing. | <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec-keeping-inventory-current">12.5</a> |
| Importing a catalogue | The register contains 180 risks from a published list, all rated “medium”. The assessment looks thorough, and it does not mention the three risks that matter for this use. | Begin with the use, its people and its worst day. Use catalogues at the end to check for gaps. | <a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec-sources-ai-risk">13.1</a> |
| The coloured matrix as a result | Twelve points are distributed over a red, yellow and green field. Everyone discusses whether point seven should move one field to the left. Nobody asks what will be done. | Spend one hour on the estimate and three on the treatment. | <a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec-risk-assessment-method">13.2</a> |
| The assessment as an advertisement | The benefits fill four pages, and harms are described as “possible in theory”. The document was written by those whose bonus depends on the release. | Let the owner write it, and let somebody without a stake read it with one question: what is missing? | <a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec-ai-impact-assessment">13.3</a> |
| A DPIA with a new title | The team replaces “personal data” with “AI” and submits the document as an impact assessment. Fairness, autonomy and the loss of opportunities do not occur in it. | Reuse the facts, and answer the new questions afresh. | <a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec-fundamental-rights-data-protection">13.4</a> |
| Acceptance by exhaustion | The project is late, three risks remain and the meeting ends in ten minutes. “We accept them for now.” No name, no condition, no date. | Treat acceptance as a separate decision with its own form of one sentence, and refuse it if the sentence cannot be written. | <a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec-treatment-acceptance">13.5</a> |
| Principles on the website and silence inside | The marketing department publishes seven values, and teams read about them in the press. When a journalist asks how the third is implemented, a search begins. | Publish a principle when its first control works, and not before. | <a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec-principles-to-controls">14.1</a> |
| Fairness as a certificate | A consultant examines the model once and confirms that it is “free of bias”. No system that decides about people is free of bias, and tomorrow’s data are different. | Ask which groups, which definition and which date the test covered, and when it will be repeated. | <a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec-fairness-bias-controls">14.2</a> |
| Transparency as a disclaimer | The notice “AI can make mistakes, please check important information” stands below every answer. It transfers the work to the person with the least means of doing it. | Say what the system can do well, what it cannot do and where the reliable answer is to be found. | <a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec-transparency-marking">14.3</a> |
| The human in the loop as a fuse | When an error becomes known, the statement is ready: “an employee had confirmed it”. The employee had 400 confirmations that day. Whoever designs such a process carries the responsibility for it. | Use the five conditions, and otherwise do not call it oversight. | <a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec-human-oversight-works">14.4</a> |
| Prohibition with exceptions for executives | The policy forbids private tools, and at the next meeting a director presents figures from their own assistant. From this moment on, the rule is dead. | Begin the introduction of rules with the management, including the practical exercise. | <a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec-acceptable-use-shadow-ai">14.5</a> |



<a id="sec_e_7"></a>

## E.7 Anti-Patterns in Part IV — Enterprise Platforms and Foundations

<a id="tbl-e-7"></a>



Table E.7: Anti-patterns in Part IV

| Anti-pattern | What goes wrong | Better | Section |
|:---|:---|:---|:---|
| The cathedral | A team of architects works for nine months on a complete AI architecture with 80 blocks. When it is published, five uses are in operation without it. | Start with the page that the next two projects need, and extend it with every project. | <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec-layers-building-blocks">15.1</a> |
| Shared, therefore free | Teams move work to the platform because it costs them nothing, and the platform team becomes the development department for everybody. | Write down both sides of the division, and keep the use team responsible for its result. | <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec-shared-local-responsibilities">15.2</a> |
| Business rules in the prompt | “Never refund more than 20 euros” is written in the instruction to the model, and the refund interface accepts any amount. The rule holds until somebody formulates a request cleverly. | Place rules in the service that owns the transaction. The prompt may explain them, and it must not enforce them. | <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec-integration-landscape">15.3</a> |
| Security as a filter in front of the model | The team buys a protection product, connects it and considers the subject closed. The assistant still has a technical account and unlimited tools. | Begin with identity and limits of authority, and then add filters as a further layer. | <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec-security-identity-anchors">15.4</a> |
| Measuring success by downloads | The reference architecture has 1,400 page views and a prize from an industry magazine. No project has started with its template. | Count uses in operation that are based on it, and ask the last team that did not use it for the reason. | <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec-using-governing-reference">15.5</a> |
| Platform by decree | The use of the platform becomes mandatory before it works well. Teams comply on paper and keep their own access “for the transition”. | Earn the first ten users before making anything mandatory. | <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec-platform-as-product">16.1</a> |
| Hiding every difference between models | The gateway offers one uniform interface for all, limited to what every model can do. Teams lose exactly the abilities for which they chose a model. | Unify access, identity and records. Let special abilities through, and mark them as such. | <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec-model-access-gateways">16.2</a> |
| A model that judges everything | The evaluation is performed entirely by another model, because this is fast and cheap. Nobody has examined whether this judge agrees with experienced employees. | Compare both for 100 cases before trusting the judge, and repeat the comparison when the judge itself is updated. | <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec-shared-evaluation-observability">16.3</a> |
| Portability for everything | All 40 uses must run on three providers, and only common functions are permitted. Development becomes slower, quality falls and the case never occurs. | Decide for each use: critical ones receive a tested second model, and others receive good test cases and accept some days of interruption. | <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec-multi-provider-portability">16.4</a> |
| Charging too early | The finance department requires cost recovery from the first quarter. The price for the three first users is therefore very high, and two of them look for another solution. | Agree on two years of central funding, with clear goals for the number of uses and for satisfaction. | <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec-platform-funding-adoption">16.5</a> |
| First clean up everything | The enterprise decides that AI must wait until all data has been cleaned. | Clean the sources of the funded uses, in the order of the roadmap. | <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec-data-governance-ai">17.1</a> |
| Contracts for everything | A programme writes contracts for 200 data sets, most of which have one consumer. The effort is immense, and nobody checks compliance. | Begin where a use of an upper tier depends on data from another team, with five promises and automatic checks. | <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec-data-products-contracts">17.2</a> |
| Connecting everything | The search is connected to the complete file storage, and the enterprise is proud of eleven million documents. Answers contain drafts, private notes and three versions of every rule. | Begin with a few hundred owned documents, and extend the collection when questions remain unanswered. | <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec-enterprise-knowledge-asset">17.3</a> |
| “It is on the internet” | A team collects texts and images from public websites for a source or a test set. Public accessibility says nothing about permitted use. | Record for each external source where it came from, when, and on what basis it is used. | <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec-rights-consent-copyright">17.4</a> |
| Data quality as a percentage | A dashboard shows 98.7% quality for all data. It measures filled fields and valid formats. The missing 1.3% includes all allergen information of one supplier. | Measure quality for each use, with the weight of consequences, and name the gaps instead of averaging them. | <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec-data-quality-representativeness">17.5</a> |
| Choosing a model by ranking | A public benchmark puts a model in first place, and the enterprise signs a contract. The benchmark tested mathematics and programming, and the use answers questions on returns in nine languages. | Use rankings to choose candidates. Decide with the enterprise’s own cases; 200 are often enough. | <a href="../chapters/ch18-sourcing-models-and-vendors.md#sec-sourcing-options">18.1</a> |
| Examination after the decision | The department has negotiated for four months and promised a start date, when security and data protection are asked for “a quick check”. Every concern now appears as an obstruction. | Make the light level so fast that it can be done before the first negotiation. | <a href="../chapters/ch18-sourcing-models-and-vendors.md#sec-vendor-model-due-diligence">18.2</a> |
| Negotiating everything | The legal department sends a global provider 40 requests for changes to its terms. After five months, two have been granted, and neither concerns the use. | Decide beforehand on three to five points that matter. Protect yourself in the rest through architecture. | <a href="../chapters/ch18-sourcing-models-and-vendors.md#sec-contracts-service-terms">18.3</a> |
| Independence by number of contracts | The enterprise signs with three model providers and reports that the concentration risk has been solved. All traffic still goes to the first one. | Count tested alternatives and shared layers, not signatures. | <a href="../chapters/ch18-sourcing-models-and-vendors.md#sec-concentration-sovereignty-exit">18.4</a> |
| A list of prohibited products | The enterprise blocks everything with AI and considers the subject closed. Six months later, almost every product contains AI, and exceptions are the rule. | Block functions and not products, and offer a good, approved alternative for the needs behind them. | <a href="../chapters/ch18-sourcing-models-and-vendors.md#sec-embedded-ai">18.5</a> |
| Agents as digital colleagues | They receive names, pictures and a place on the organization chart. Employees begin to assume judgement and responsibility where there is none. When something goes wrong, the “colleague” is to blame. | Speak of agents as tools with a mandate, and name the person who is accountable. | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-agents-as-actors">19.1</a> |
| Registry as a form | Teams must fill in 45 fields for each agent, including personal ones that sort e-mails. After three months there are 20 entries and an estimated 300 agents. | Register automatically what the platform already knows, ask for five facts, and handle small personal agents by a common rule. | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-agent-registry-identity">19.2</a> |
| Human in the loop as decoration | The documentation states that a person approves every action. In operation, there is a button “approve all”, since the work could not be done otherwise. | Decide honestly: either the approval is needed, and there must be time for it, or a limit and a sample replace it. | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-agent-mandates">19.3</a> |
| The protocol as a security concept | A project explains that everything is safe because it uses a standard with authorization. The standard regulates how a permission is presented and not who should receive it. | Ask for the mandate, the limits and the owner first, and for the protocol last. | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-agent-interoperability">19.4</a> |
| One agent supervises the others | It is an attractive idea, and it is useful as an additional signal. As the only supervision, it shares the weaknesses of those supervised, particularly if it uses the same model. | Combine automatic observation with fixed limits and with people who look at real cases. | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-agent-population">19.5</a> |



<a id="sec_e_8"></a>

## E.8 Anti-Patterns in Part V — Assurance and Evolution

<a id="tbl-e-8"></a>



Table E.8: Anti-patterns in Part V

| Anti-pattern | What goes wrong | Better | Section |
|:---|:---|:---|:---|
| Standardizing a product because it is currently the best | Six months later, a better one appears, and the standard protects the past. | Standardize the interface, the behaviour or the required evidence. Name products only as a dated recommendation. | <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-ai-architecture-standards">20.1</a> |
| The board as an exam | Teams prepare slides for two weeks, present a perfect world and hope that nobody asks. Reviewers look for errors in the slides. Both sides have learned nothing about the solution. | Look at the running system together, with real inputs and with one that the team did not expect. | <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-ai-architecture-reviews">20.2</a> |
| A path that only leads to the start | The template creates a running example within an hour, and then the team is alone with operation, tests and evidence. | Measure the path from the idea to the hundredth day of operation, and invest where teams lose the most time. | <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-golden-paths-guardrails">20.3</a> |
| The exception as a reward for persistence | Whoever asks long enough or high enough in the hierarchy receives permission. The others learn from it. | Let the owner of the standard decide by written criteria, publish decisions, and treat a request from the managing director like any other. | <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-ai-exceptions-debt">20.4</a> |
| More paper with less effort | AI writes complete architecture documents, and governance accepts them because all chapters are filled. The amount of text grows, while the amount of thought remains the same. | Reduce the required documents when writing becomes easy, and ask for decisions, measurements and open questions. | <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-ai-architecture-practice">20.5</a> |
| Writing the case after the decision | The use is in operation, an audit is coming, and somebody writes an argument that fits. It will always fit. | Begin the case with the first test. Its empty fields are the project plan. | <a href="../chapters/ch21-assurance-audit-and-certification.md#sec-assurance-case">21.1</a> |
| Waiting for the last standard | The project is postponed until all harmonised standards have been published. The requirements are in the regulation and are known. | Begin with the parts that take the longest. | <a href="../chapters/ch21-assurance-audit-and-certification.md#sec-conformity-assessment">21.2</a> |
| Auditing the model with a checklist for servers | The team examines passwords, backups and change requests, and everything is in order. Nobody has asked whether the results are correct or who notices when they are not. | Extend the usual checks by three questions: who defined “good”, who measures it and what happens on failure? | <a href="../chapters/ch21-assurance-audit-and-certification.md#sec-internal-audit-ai">21.3</a> |
| Certification as a deadline | The sales department has promised the certificate for the first of June. Scope, risks and measures are now chosen so that the date can be kept. | Communicate a period, decide on the date after the internal audit, and let the board accept a postponement before it is needed. | <a href="../chapters/ch21-assurance-audit-and-certification.md#sec-certification-management-system">21.4</a> |
| Zero incidents as a success | A dashboard shows “0 AI incidents” for four quarters, and the board is satisfied. With 47 AI uses, this number means that nobody is reporting. | Expect near misses, thank those who report them, and become suspicious when a busy use is silent for months. | <a href="../chapters/ch21-assurance-audit-and-certification.md#sec-post-market-monitoring">21.5</a> |
| Measuring what the tool offers | The platform supplies calls, tokens and active users, so these are reported. They describe the activity of machines. | Begin with the decisions of the next year, and report a missing number as a gap. | <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-what-to-measure">22.1</a> |
| Hours saved, added up | Each use reports estimated minutes, and the sum is presented as “120 full-time positions”. Nobody can find these positions. | Report the effect, and name the minutes as an estimate. | <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-value-adoption-indicators">22.2</a> |
| Traffic lights without rules | Every area sets its own colour, and “yellow” means “please do not ask”. Over time, everything becomes green. | Define for each indicator which value leads to which colour, let the system set it, and allow comments but no changes. | <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-risk-control-indicators">22.3</a> |
| The demonstration instead of the report | The board sees an impressive live presentation and believes that this is the state of affairs. It asks for more of it, and priorities shift. | Keep demonstrations of future possibilities clearly separate, on another date. | <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-reporting-executives">22.4</a> |
| Bonuses on AI numbers | To speed up introduction, managers receive a bonus for the number of active users or automated cases. The numbers rise reliably. | Use goals from the business, such as waiting time or waste, and leave open how they are reached. | <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-misleading-metrics">22.5</a> |
| A trend radar as a work of art | A large circle with 80 terms hangs in the corridor and is renewed once a year. Nobody can say what follows from it. | Limit the list to developments with a responsible person and a next step, and delete the others without regret. | <a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-ai-horizon-scanning">23.1</a> |
| A roadmap as a promise | The plan for the third year is presented with months and amounts. In the first year, reality deviates, and from then on energy goes into explanations. | Make precision decrease with distance: weeks for the next quarter, quarters for the year, direction and conditions beyond that. | <a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-revising-ai-strategy">23.2</a> |
| Always changing immediately | A new version is better on average, so all uses are switched in the same week. The complaints come from the ten percent for which it is worse. | Change in groups, begin with uses that have good test cases, and leave out weeks in which the business cannot tolerate disturbances. | <a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-model-platform-change">23.3</a> |
| Learning as an event | Once a year, there is a workshop on “lessons learned” with coloured cards. The photos are stored. | Learn in small steps, soon after the experience, with a changed default as the result. | <a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-learning-incidents-experiments">23.4</a> |
| Waiting for maturity | “In two years, this will be a standard function.” This is often true for technology. Knowledge without owners, processes without measurement and employees without practice will not be standard functions. | Use the time in which the technology matures for the part that nobody can deliver. | <a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-ai-emerging-directions">23.5</a> |



<a id="sec_e_9"></a>

## E.9 Using the Catalogue in Practice

**Choose a few.** The reference retailer started with four architecture patterns and seven standards (Sections <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec-retailer-reference-architecture">15.6</a> and <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-ai-architecture-standards">20.1</a>). A catalogue of fifty patterns that nobody remembers is worth less than ten that every team knows. Select those that answer a problem you have now.

**Pair each prohibition with a path.** An anti-pattern that is forbidden without an alternative returns under another name. The column *Better* names a first step, and the cited section describes the rest. If the better way takes longer than the wrong one, change the path first.

**Collect your own.** Exceptions, incidents and reviews show which patterns are missing (Sections 20.3.4 and 23.4). Three teams that solve the same problem in the same way have found a pattern. Three exceptions from the same standard have found an error in it.

**Look at combinations.** Several failures of the reference scenario followed good patterns, one at a time. The fast path released five harmless helpers that formed a sensitive decision. The mandates of two agents were respected, and the agents still drove each other up. Ask of each pattern what happens when everybody uses it.

**Retire entries.** Patterns age with the technology. Some of the protections described here compensate for weaknesses of current models. Review the catalogue yearly, and remove what is no longer needed.

---

← [Appendix D — Enterprise AI Review Checklist](appendix-d-review-checklist.md) · [Contents](../../README.md) · [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) →
