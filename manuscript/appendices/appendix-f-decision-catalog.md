← [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) · [Contents](../../README.md) · [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) →

<a id="sec_app_f"></a>

# Appendix F — Decision Catalog

This catalogue lists the recurring enterprise AI decisions from the Decision & Trade-off callouts of each chapter, with the options that the chapter compares. It is a starting point for a decision record. Find the decision and read the options and their consequences in the cited section. Then record the choice with its context, its reasons and the event that would reopen it.

**Using the catalogue.** Most of these decisions return in every enterprise: what to register, how to fund a platform, who may release a use, how strictly a gateway is prescribed. The catalogue avoids starting each discussion from nothing. It does not replace the judgement on context. The best option of a large group may be the worst one of a company with 300 employees. Three habits make a record useful later. Name the person who decides. Write down the option that was rejected and why. Set a date or a trigger for review, since many AI decisions have a shelf life of a year or two (<a href="../chapters/ch01-enterprise-ai-foundations.md#sec_1_3_4">Section 1.3.4</a>).

**Which decisions belong where.** Roughly a quarter of these decisions should be taken once for the whole enterprise, by the board or the executive committee. The rest belong to domains, platform owners and use teams, within the limits that the central decisions set (Sections <a href="../chapters/ch01-enterprise-ai-foundations.md#sec_1_1_5">1.1.5</a> and <a href="../chapters/ch09-ai-governance-operating-model.md#sec_9_2_1">9.2.1</a>).

The following 29 decisions are a proposal for this group. Each number is the section of the decision.

<a id="tbl-f-1"></a>



Table F.1: Decisions that belong to the whole enterprise

| Subject | Decisions to take once |
|:---|:---|
| Direction and money | 1.1, 1.2, 1.5, 2.1, 2.5, 4.4 |
| Governance and management system | 9.1, 9.2, 9.3, 9.4, 9.5, 10.1, 10.2, 10.3 |
| Classification and policy | 12.1, 12.3, 12.4, 12.5, 14.1, 14.3, 14.5 |
| Common choices | 15.5, 16.1, 16.2, 16.4, 18.4, 20.1 |
| Proof | 21.4, 22.3 |



<a id="sec_f_1"></a>

## F.1 Chapter 1: Enterprise AI Foundations

<a id="tbl-f-2"></a>



Table F.2: Decisions from Chapter 1

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose where to start building enterprise AI governance. | Direction first; Enablement first; Assurance first | <a href="../chapters/ch01-enterprise-ai-foundations.md#sec-what-enterprise-ai-governance-covers">1.1</a> |
| Choose the unit that the enterprise registers and governs. | Model; Application; Use of a system | <a href="../chapters/ch01-enterprise-ai-foundations.md#sec-ai-systems-models-agents">1.2</a> |
| Choose how broadly to introduce AI in the first two years. | Broad access to general tools; Few capabilities, redesigned deeply; Both, with separate goals | <a href="../chapters/ch01-enterprise-ai-foundations.md#sec-ai-general-purpose-technology">1.3</a> |
| Choose how the enterprise level connects with system teams. | Central AI team builds the systems; Hub and spoke; Fully federated | <a href="../chapters/ch01-enterprise-ai-foundations.md#sec-enterprise-system-software-levels">1.4</a> |
| Choose how strictly the lifecycle controls release. | Same gates for every use; Gates by risk tier; Continuous controls with sampling | <a href="../chapters/ch01-enterprise-ai-foundations.md#sec-enterprise-ai-lifecycle">1.5</a> |



<a id="sec_f_2"></a>

## F.2 Chapter 2: AI Strategy and Ambition

<a id="tbl-f-3"></a>



Table F.3: Decisions from Chapter 2

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose what form the AI strategy should take. | Separate AI strategy; Chapter inside the business strategy; Theme in the technology strategy | <a href="../chapters/ch02-ai-strategy-and-ambition.md#sec-business-strategy-to-ai-strategy">2.1</a> |
| Choose how to set the level of ambition. | One level for the whole enterprise; Level per capability; Level per use case | <a href="../chapters/ch02-ai-strategy-and-ambition.md#sec-ambition-horizons-risk-appetite">2.2</a> |
| Choose where to concentrate the AI investment. | Differentiating capabilities; High-volume efficiency; Broad employee productivity | <a href="../chapters/ch02-ai-strategy-and-ambition.md#sec-where-ai-creates-advantage">2.3</a> |
| Choose the sourcing route for an AI application. | Buy a product or feature; Build on shared platform; Partner; Wait with a trigger | <a href="../chapters/ch02-ai-strategy-and-ambition.md#sec-build-buy-partner-wait">2.4</a> |
| Choose how to express the limits of AI use. | Principles only; Principles with guardrails and red lines; Detailed rules for each use | <a href="../chapters/ch02-ai-strategy-and-ambition.md#sec-ai-principles-guardrails">2.5</a> |



<a id="sec_f_3"></a>

## F.3 Chapter 3: AI Capability Model and Maturity

<a id="tbl-f-4"></a>



Table F.4: Decisions from Chapter 3

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the reference for the AI capability map. | Compact map of your own; Published model as it stands; Own map with a reference to a published one | <a href="../chapters/ch03-ai-capability-model-and-maturity.md#sec-enterprise-ai-capability-map">3.1</a> |
| Choose how to run the assessment. | Self-assessment by questionnaire; Evidence-based review by an internal team; External assessment | <a href="../chapters/ch03-ai-capability-model-and-maturity.md#sec-assessing-ai-maturity">3.2</a> |
| Choose how to fund missing foundations. | Inside the first use that needs them; As a shared foundation with named customers; As a separate enterprise programme | <a href="../chapters/ch03-ai-capability-model-and-maturity.md#sec-readiness">3.3</a> |
| Choose the way to close capability gaps. | Led by uses; Led by foundations; Paired increments | <a href="../chapters/ch03-ai-capability-model-and-maturity.md#sec-target-state-and-gap-analysis">3.4</a> |
| Choose the home for scarce AI specialists. | All in the hub; Hub with long assignments to domains; In the domains, linked by a community | <a href="../chapters/ch03-ai-capability-model-and-maturity.md#sec-organizing-ai-capabilities">3.5</a> |



<a id="sec_f_4"></a>

## F.4 Chapter 4: AI Value, Economics and Funding

<a id="tbl-f-5"></a>



Table F.5: Decisions from Chapter 4

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the main evidence for the value of a use. | Before and after; Comparison group or staggered start; Expert estimate with a later check | <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-value-hypotheses">4.1</a> |
| Choose the main unit for reporting the cost of AI uses. | Cost per successful outcome; Cost per active user; Total cost per use | <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-total-cost-ai-use-case">4.2</a> |
| Choose how much to know before funding a use. | Full case before any spending; Small experiment, then the case; Direct funding from a small budget | <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-business-case-under-uncertainty">4.3</a> |
| Choose who pays for shared AI services. | Central budget; Central base with charged variable cost; Full charge to domains | <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-funding-models-ai">4.4</a> |
| Choose how to buy model capacity. | Pay per use; Committed spend across models; Reserved or own capacity | <a href="../chapters/ch04-ai-value-economics-and-funding.md#sec-finops-for-ai">4.5</a> |



<a id="sec_f_5"></a>

## F.5 Chapter 5: Use-Case Discovery and Intake

<a id="tbl-f-6"></a>



Table F.6: Decisions from Chapter 5

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the main source of AI use cases. | Value stream analysis in focus domains; Open call to all employees; Review of supplier and technology news | <a href="../chapters/ch05-use-case-discovery-and-intake.md#sec-finding-use-cases">5.1</a> |
| Choose how much description to require at intake. | Two-minute note; One page with eight entries; Full assessment before the first review | <a href="../chapters/ch05-use-case-discovery-and-intake.md#sec-describing-use-case">5.2</a> |
| Choose who performs triage. | Central group for all proposals; Domains with shared criteria; Self-service for minimal-risk uses on approved tools | <a href="../chapters/ch05-use-case-discovery-and-intake.md#sec-intake-criteria-triage">5.3</a> |
| Choose the kind of solution for a described problem. | Rule, form or process change; Conventional statistics or optimization; Generative model; Combination | <a href="../chapters/ch05-use-case-discovery-and-intake.md#sec-when-ai-is-not-the-answer">5.4</a> |
| Choose the form of the first test. | Offline test on past cases; Silent operation beside today’s process; Small group with checked results | <a href="../chapters/ch05-use-case-discovery-and-intake.md#sec-experiments-stop-criteria">5.5</a> |



<a id="sec_f_6"></a>

## F.6 Chapter 6: Portfolio Prioritization and Roadmap

<a id="tbl-f-7"></a>



Table F.7: Decisions from Chapter 6

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how to rank the uses. | Simple score with discussion; Economic ranking by cost of delay and duration; Strategic allocation first, ranking inside each group | <a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-scoring-value-feasibility-risk">6.1</a> |
| Choose how closely AI uses are managed as their own portfolio. | Separate AI portfolio; Marked group inside the enterprise portfolio; Domain portfolios with an enterprise view | <a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-balancing-portfolio">6.2</a> |
| Choose how a use moves from pilot to full scale. | All users at once; In steps by unit or region; By share of cases or level of autonomy | <a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-stage-gates">6.3</a> |
| Choose the order between foundations and uses. | Uses first, foundations extracted later; Pairs of increments and first uses; Foundation first | <a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-dependencies-shared-foundations">6.4</a> |
| Choose what to do with a use that disappoints. | One repair with a date; Reduce to the part that works; Stop or retire | <a href="../chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-stopping-retiring">6.5</a> |



<a id="sec_f_7"></a>

## F.7 Chapter 7: AI in the Business Architecture

<a id="tbl-f-8"></a>



Table F.8: Decisions from Chapter 7

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the scope of redesign around an AI use. | Improve one step; Redesign the flow; Rethink the stream | <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec-ai-value-streams-processes">7.1</a> |
| Choose the form of human involvement in a type of decision. | Person decides, system informs; System prepares, person approves; System acts within limits, samples checked | <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec-decision-rights">7.2</a> |
| Choose how agents enter a process. | Beside each employee, as an assistant; As the first station, with hand-over; As the operator of the whole flow, supervised | <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec-redesigning-work-agents">7.3</a> |
| Choose how customers encounter an AI service. | AI as an offer beside existing channels; AI first, person on request at any time; Person first, AI behind the scenes | <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec-customer-partner-impact">7.4</a> |
| Choose the main fallback for a critical AI use. | Second model or supplier; Simple rule or last good values; People with a reduced service | <a href="../chapters/ch07-ai-in-the-business-architecture.md#sec-business-continuity-without-ai">7.5</a> |



<a id="sec_f_8"></a>

## F.8 Chapter 8: Workforce, Skills and Change

<a id="tbl-f-9"></a>



Table F.9: Decisions from Chapter 8

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how to obtain AI competence. | Hire specialists; Develop own staff; Work with a partner | <a href="../chapters/ch08-workforce-skills-and-change.md#sec-roles-competencies-ai">8.1</a> |
| Choose the emphasis of the literacy programme. | Broad basic course for all; Role modules with real cases; Learning in teams with protected time | <a href="../chapters/ch08-workforce-skills-and-change.md#sec-ai-literacy-programmes">8.2</a> |
| Choose what happens to the time that AI releases. | More volume with the same staff; Better quality and new tasks; Fewer hours or positions | <a href="../chapters/ch08-workforce-skills-and-change.md#sec-task-job-redesign">8.3</a> |
| Choose how to involve employee representatives. | Case by case; Framework agreement with notification by tier; Permanent seat on the governance board | <a href="../chapters/ch08-workforce-skills-and-change.md#sec-employee-consultation-trust">8.4</a> |
| Choose how strongly to require the use of an AI system. | Voluntary; Expected, with support; Part of the process | <a href="../chapters/ch08-workforce-skills-and-change.md#sec-adoption-change-management">8.5</a> |



<a id="sec_f_9"></a>

## F.9 Chapter 9: AI Governance Operating Model

<a id="tbl-f-10"></a>



Table F.10: Decisions from Chapter 9

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the executive who answers for AI governance. | Chief risk or compliance officer; Chief information, data or technology officer; Chief operating officer or business executive | <a href="../chapters/ch09-ai-governance-operating-model.md#sec-mandate-accountability">9.1</a> |
| Choose the form of the central body. | New AI governance board; Permanent agenda item in an existing board; Accountable executive with advisers | <a href="../chapters/ch09-ai-governance-operating-model.md#sec-bodies-roles-decision-rights">9.2</a> |
| Choose how to organize independent challenge. | Dedicated AI risk team; Extended existing functions; Peer review between domains | <a href="../chapters/ch09-ai-governance-operating-model.md#sec-three-lines-challenge">9.3</a> |
| Choose the starting point for the distribution of authority. | Central, with planned transfer; Hybrid from the beginning; Federated with minimum rules | <a href="../chapters/ch09-ai-governance-operating-model.md#sec-central-federated-hybrid">9.4</a> |
| Choose how to connect AI with existing governance. | Add questions to existing processes; Separate AI process with links; Integrated management system | <a href="../chapters/ch09-ai-governance-operating-model.md#sec-integrating-ai-governance">9.5</a> |



<a id="sec_f_10"></a>

## F.10 Chapter 10: The AI Management System

<a id="tbl-f-11"></a>



Table F.11: Decisions from Chapter 10

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how far to go with ISO/IEC 42001. | Use as a guide; Conform and declare; Certify | <a href="../chapters/ch10-ai-management-system.md#sec-iso-42001-practice">10.1</a> |
| Choose the scope for the first cycle. | One business process with its uses; All uses in the upper tiers; Entire enterprise | <a href="../chapters/ch10-ai-management-system.md#sec-scope-policy-objectives">10.2</a> |
| Choose the source of the control list. | Annex A as the only list; Own common list, mapped to standards; Industry catalogue with mappings | <a href="../chapters/ch10-ai-management-system.md#sec-operational-controls">10.3</a> |
| Choose the approach if the enterprise is a provider of high-risk systems. | Apply EN 18286; Extend an existing sector quality system; Own system without the standard | <a href="../chapters/ch10-ai-management-system.md#sec-quality-management-providers">10.4</a> |
| Choose the degree of integration. | Separate system for AI; Common core, specific parts; One fully integrated system | <a href="../chapters/ch10-ai-management-system.md#sec-integrating-management-systems">10.5</a> |



<a id="sec_f_11"></a>

## F.11 Chapter 11: The AI Regulatory Landscape

<a id="tbl-f-12"></a>



Table F.12: Decisions from Chapter 11

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how to use the additional time for high-risk duties. | Continue as planned; Continue with slow tasks, wait for details; Stop until six months before the date | <a href="../chapters/ch11-ai-regulatory-landscape.md#sec-eu-ai-act-timeline">11.1</a> |
| Decide what to do when a desired change would make the enterprise a provider. | Do without the change; Ask the supplier to make the change; Become the provider deliberately | <a href="../chapters/ch11-ai-regulatory-landscape.md#sec-roles-value-chain">11.2</a> |
| Choose the data for evaluating an AI use. | Synthetic cases; Real cases, pseudonymized and limited; Mixture, with real cases as patterns | <a href="../chapters/ch11-ai-regulatory-landscape.md#sec-data-protection-ai">11.3</a> |
| Choose how to limit liability for statements to customers. | Answers only from approved content; Free answers with checks for risky topics; No AI for certain topics | <a href="../chapters/ch11-ai-regulatory-landscape.md#sec-liability-consumer-sector">11.4</a> |
| Choose the standard for uses in several countries. | Strictest rule everywhere; Common core with local additions; Separate solution per country | <a href="../chapters/ch11-ai-regulatory-landscape.md#sec-rules-beyond-eu">11.5</a> |



<a id="sec_f_12"></a>

## F.12 Chapter 12: AI Inventory, Classification and Risk Tiering

<a id="tbl-f-13"></a>



Table F.13: Decisions from Chapter 12

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose where the inventory lives. | Extension of the architecture repository; Module of the risk or compliance system; Special AI governance product | <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec-what-inventory-records">12.1</a> |
| Choose the main method of discovery. | Self-reporting with amnesty; Technical detection; Supplier and contract review | <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec-discovering-embedded-shadow-ai">12.2</a> |
| Decide who performs the legal classification. | Legal department for every use; Trained domain leads, legal for doubtful cases; Supplier’s classification adopted | <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec-classifying-ai-act">12.3</a> |
| Choose the method for determining tiers. | Highest answer decides; Weighted points; Expert judgement | <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec-enterprise-risk-tiers">12.4</a> |
| Choose how strictly the register is enforced. | Voluntary, with reminders; Condition for release and funding; Technical block at the gateway | <a href="../chapters/ch12-ai-inventory-and-risk-tiering.md#sec-keeping-inventory-current">12.5</a> |



<a id="sec_f_13"></a>

## F.13 Chapter 13: AI Risk and Impact Assessment

<a id="tbl-f-14"></a>



Table F.14: Decisions from Chapter 13

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how to identify risks for a use. | Workshop with users and specialists; Standard list per pattern; Red team exercise | <a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec-sources-ai-risk">13.1</a> |
| Choose the form of risk estimation. | Descriptive levels with test data; Quantitative models with ranges; Scenarios without probability | <a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec-risk-assessment-method">13.2</a> |
| Choose how to include affected people. | Direct conversations; Representatives; Studies and complaints data | <a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec-ai-impact-assessment">13.3</a> |
| Choose the organization of several assessments. | One file, one coordinator; DPIA extended with AI questions; Separate assessments with cross-references | <a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec-fundamental-rights-data-protection">13.4</a> |
| Decide what to do if a serious risk remains after treatment. | Reduce the purpose or authority; Limited operation with close monitoring; Do not release | <a href="../chapters/ch13-ai-risk-and-impact-assessment.md#sec-treatment-acceptance">13.5</a> |



<a id="sec_f_14"></a>

## F.14 Chapter 14: Responsible AI Policies and Controls

<a id="tbl-f-15"></a>



Table F.15: Decisions from Chapter 14

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how to build the control set. | From own risks, compared with a catalogue; From a catalogue, reduced to what is necessary; From the principles downwards | <a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec-principles-to-controls">14.1</a> |
| Choose the leading definition of fairness for a selection. | Equal selection rates; Equal error rates; Equal meaning of a score | <a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec-fairness-bias-controls">14.2</a> |
| Choose the policy for marking AI content where the law leaves room. | Mark only what the law requires; Mark everything created without human revision; Mark everything with any AI contribution | <a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec-transparency-marking">14.3</a> |
| Decide what to do when oversight finds too few errors. | Improve the conditions; Add a technical barrier; Lower the authority or end the use | <a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec-human-oversight-works">14.4</a> |
| Choose the basic attitude towards public AI services. | Blocked, with approved alternative; Permitted for public data, with reminder; Open with monitoring of data flows | <a href="../chapters/ch14-responsible-ai-policies-and-controls.md#sec-acceptable-use-shadow-ai">14.5</a> |



<a id="sec_f_15"></a>

## F.15 Chapter 15: Enterprise AI Reference Architecture

<a id="tbl-f-16"></a>



Table F.16: Decisions from Chapter 15

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the starting point for the reference architecture. | Derived from the first real uses; Adapted from a provider’s template; Designed from capabilities | <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec-layers-building-blocks">15.1</a> |
| Choose the degree of commonality. | Thin shared layer: access, identity, logs; Medium: plus retrieval, evaluation, prompts; Thick: complete construction kit | <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec-shared-local-responsibilities">15.2</a> |
| Choose how AI obtains data from core systems. | Direct interface to the system; Data product or copy; Service supplied by events | <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec-integration-landscape">15.3</a> |
| Choose with which rights an AI use accesses data. | Rights of the current user; Own rights of the use, narrowly limited; Broad technical account | <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec-security-identity-anchors">15.4</a> |
| Choose how binding the reference architecture is. | Recommendation; Binding for the upper tiers, recommended for others; Binding for all | <a href="../chapters/ch15-enterprise-ai-reference-architecture.md#sec-using-governing-reference">15.5</a> |



<a id="sec_f_16"></a>

## F.16 Chapter 16: Shared AI Platform Strategy

<a id="tbl-f-17"></a>



Table F.17: Decisions from Chapter 16

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the basis of the AI platform. | Services of the main cloud provider; Independent product; Own thin layer on standard components | <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec-platform-as-product">16.1</a> |
| Decide how strictly the gateway is prescribed. | Mandatory for all own uses; Mandatory for upper tiers and customer data; Offer without obligation | <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec-model-access-gateways">16.2</a> |
| Choose the method of assessing answers. | Fixed rules and expected results; Assessment by people; Assessment by a model, calibrated with people | <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec-shared-evaluation-observability">16.3</a> |
| Choose the provider strategy for models. | One main provider; Main provider with a tested second one; Several equal providers by task | <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec-multi-provider-portability">16.4</a> |
| Choose the funding of the platform after the start-up phase. | Central, with visible consumption; Basic costs central, variable costs charged; Full charging | <a href="../chapters/ch16-shared-ai-platform-strategy.md#sec-platform-funding-adoption">16.5</a> |



<a id="sec_f_17"></a>

## F.17 Chapter 17: Data and Knowledge Foundations

<a id="tbl-f-18"></a>



Table F.18: Decisions from Chapter 17

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide where governance of data for AI is located. | Extension of existing data governance; Part of AI governance; Joint team for the first year | <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec-data-governance-ai">17.1</a> |
| Choose how AI uses obtain operational data. | Direct query of the source through a service; Data product on the data platform; Extract for one use | <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec-data-products-contracts">17.2</a> |
| Choose the organization of enterprise knowledge. | One knowledge base for all; Knowledge areas with owners on a common platform; Knowledge graph for selected areas | <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec-enterprise-knowledge-asset">17.3</a> |
| Decide on the use of personal data for adapting models. | None: synthetic or anonymized data; Personal data within the original purpose; New purpose with a separate legal basis | <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec-rights-consent-copyright">17.4</a> |
| Decide how to deal with a group that the data represents poorly. | Collect additional data; Limit the use and offer another way; Release with separate monitoring | <a href="../chapters/ch17-data-and-knowledge-foundations.md#sec-data-quality-representativeness">17.5</a> |



<a id="sec_f_18"></a>

## F.18 Chapter 18: Sourcing Models and Vendors

<a id="tbl-f-19"></a>



Table F.19: Decisions from Chapter 18

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the basic approach for a new use. | Buy a finished application; Build on a model as a service; Operate or train a model | <a href="../chapters/ch18-sourcing-models-and-vendors.md#sec-sourcing-options">18.1</a> |
| Decide how to deal with a supplier who does not disclose important information. | Refuse; Permit with limits; Accept the gap, documented | <a href="../chapters/ch18-sourcing-models-and-vendors.md#sec-vendor-model-due-diligence">18.2</a> |
| Choose the contract period for AI services. | Pay per use, no commitment; One to two years with minimum volume; Three years or more | <a href="../chapters/ch18-sourcing-models-and-vendors.md#sec-contracts-service-terms">18.3</a> |
| Choose the answer to a recognized concentration. | Accept, with a manual fallback mode; Tested alternative on separate infrastructure; Own operation of a smaller model | <a href="../chapters/ch18-sourcing-models-and-vendors.md#sec-concentration-sovereignty-exit">18.4</a> |
| Choose between embedded and own AI for an ability that several products offer. | Function embedded in the main product; Own solution on the platform; One strategic supplier for the workplace | <a href="../chapters/ch18-sourcing-models-and-vendors.md#sec-embedded-ai">18.5</a> |



<a id="sec_f_19"></a>

## F.19 Chapter 19: Enterprise Agent Architecture

<a id="tbl-f-20"></a>



Table F.20: Decisions from Chapter 19

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the form of automation for a task. | Fixed workflow, a model at individual steps; Agent that proposes, person decides; Agent that acts within limits | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-agents-as-actors">19.1</a> |
| Decide how to deal with agents that employees build themselves. | Not permitted; Permitted within a fixed frame: own data, no sending outside; Permitted after registration, with support | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-agent-registry-identity">19.2</a> |
| Choose the form of control for the actions of an agent. | Approval before each action; Limits with samples afterwards; Delay with a right to object | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-agent-mandates">19.3</a> |
| Choose the way of connecting agents with internal systems. | Existing interfaces, called directly; Open tool protocol with a catalogue of approved servers; Integration of a single supplier’s agent platform | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-agent-interoperability">19.4</a> |
| Choose the organization for operating agents. | Each team operates its own; Teams operate, one group watches the whole; Central operation of all agents | <a href="../chapters/ch19-enterprise-agent-architecture.md#sec-agent-population">19.5</a> |



<a id="sec_f_20"></a>

## F.20 Chapter 20: Architecture Governance for AI

<a id="tbl-f-21"></a>



Table F.21: Decisions from Chapter 20

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the degree of standardization in the AI field. | Few binding standards at the interfaces; Complete reference stack; Recommendations only | <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-ai-architecture-standards">20.1</a> |
| Choose the form of architecture review for AI solutions. | Central board; Architects in the domains, common questions; Mutual review by teams | <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-ai-architecture-reviews">20.2</a> |
| Decide how strongly guardrails intervene. | Report only; Block at release; Block in operation | <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-golden-paths-guardrails">20.3</a> |
| Decide how to react when a use violates a standard and is already in operation. | Stop until corrected; Exception with compensating measure and date; Change the standard | <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-ai-exceptions-debt">20.4</a> |
| Choose the role of AI in architecture reviews. | Preparation for reviewers only; Preliminary check for teams, before the conversation; Release without a person for the minimal tier | <a href="../chapters/ch20-architecture-governance-for-ai.md#sec-ai-architecture-practice">20.5</a> |



<a id="sec_f_21"></a>

## F.21 Chapter 21: Assurance, Audit and Certification

<a id="tbl-f-22"></a>



Table F.22: Decisions from Chapter 21

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the form in which acceptability is shown. | Checklist with evidence; Assurance case with claims and doubts; Case with independent examination | <a href="../chapters/ch21-assurance-audit-and-certification.md#sec-assurance-case">21.1</a> |
| Choose how a provider prepares the assessment of a high-risk system. | Internal control by the project team; Internal control with independent second line; Voluntary examination by an external body | <a href="../chapters/ch21-assurance-audit-and-certification.md#sec-conformity-assessment">21.2</a> |
| Choose how internal audit builds its competence in AI. | Train the existing team; Specialist in the audit team; External support per audit | <a href="../chapters/ch21-assurance-audit-and-certification.md#sec-internal-audit-ai">21.3</a> |
| Decide on external confirmation of AI governance. | Certification according to ISO/IEC 42001; Independent assessment without certificate; Internal audit only | <a href="../chapters/ch21-assurance-audit-and-certification.md#sec-certification-management-system">21.4</a> |
| Decide where AI incidents are handled. | In the existing incident process, with an AI class; Own process of the AI team; Security incident process | <a href="../chapters/ch21-assurance-audit-and-certification.md#sec-post-market-monitoring">21.5</a> |



<a id="sec_f_22"></a>

## F.22 Chapter 22: Metrics and Board Reporting

<a id="tbl-f-23"></a>



Table F.23: Decisions from Chapter 22

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the scope of central measurement. | Few common measures, others local; Complete common set for all uses; Each area reports freely | <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-what-to-measure">22.1</a> |
| Choose how the value of a use is proved during operation. | Comparison with a group without AI; Comparison with the period before; Judgement of the owner with reasons | <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-value-adoption-indicators">22.2</a> |
| Decide how AI risk is reported. | Within the enterprise risk report; Own AI report on value and risk; Both, with one common source | <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-risk-control-indicators">22.3</a> |
| Decide who presents AI to the board. | Executive responsible for AI; Owners of the uses, by turns; Head of the AI hub | <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-reporting-executives">22.4</a> |
| Decide how to use AI measures in the goals of managers. | Not at all, information only; Business goals to which AI contributes; AI goals as pairs of measures | <a href="../chapters/ch22-metrics-and-board-reporting.md#sec-misleading-metrics">22.5</a> |



<a id="sec_f_23"></a>

## F.23 Chapter 23: Evolving the Enterprise AI Architecture

<a id="tbl-f-24"></a>



Table F.24: Decisions from Chapter 23

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how early the enterprise adopts new AI technology. | Early; After first proof by others; Late, when it is a standard function | <a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-ai-horizon-scanning">23.1</a> |
| Decide how to react when an important assumption no longer holds. | Confirm the plan with a new reason; Adapt the roadmap, keep the strategy; Revise the strategy outside the rhythm | <a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-revising-ai-strategy">23.2</a> |
| Choose the rhythm for changing models. | At every new version; Twice a year, on fixed dates; Only at end of support | <a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-model-platform-change">23.3</a> |
| Decide how openly the enterprise speaks about AI failures. | Only among those involved; Within the whole enterprise, without names; Publicly, in talks or databases | <a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-learning-incidents-experiments">23.4</a> |
| Decide how to deal with an emerging direction whose importance is unclear. | Observe, with a trigger and an observer; Buy an option with a small test; Invest in the durable prerequisite | <a href="../chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-ai-emerging-directions">23.5</a> |

---

← [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) · [Contents](../../README.md) · [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) →
