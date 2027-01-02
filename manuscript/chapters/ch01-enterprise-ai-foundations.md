← [The Enterprise AI Architect Role](../front-matter/enterprise-ai-architect-role.md) · [Contents](../../README.md) · [2. AI Strategy and Ambition](ch02-ai-strategy-and-ambition.md) →

<a id="sec-enterprise-ai-foundations"></a>

# 1. Enterprise AI Foundations

Every large organization already has an enterprise AI landscape, whether or not anyone designed it. It includes the forecasting models built years ago and the assistants launched last quarter. It also includes the features that suppliers switched on in purchased products and the tools that employees found for themselves. In most organizations nobody can list them, and nobody can say which ones matter, which ones carry risk or which ones earn their cost. Enterprise AI governance replaces that accident with direction. It decides what the enterprise wants from AI, which uses it will fund, who may decide and under which rules. It also decides what every AI system shares, and how the enterprise proves that all of this works. This chapter defines the discipline and separates it from its neighbours. It fixes the vocabulary of systems, models, agents and uses, and explains why AI behaves as a general-purpose technology. It then places decisions at enterprise, system and software level, and describes the lifecycle that the rest of the book follows.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Several parts of the organization run AI, and nobody can give the board one picture of it.
> - Executives, lawyers, architects and data scientists use the words model, system and agent with different meanings.
> - AI rules exist on paper, but nobody knows which systems they apply to.
> - A new AI governance board, office or architect role is being set up and needs a scope.
> - Suppliers are adding AI features to products the enterprise already owns.

> [!TIP]
>
> ### Key Takeaway
>
> Govern uses of AI, not models. Set direction once for the enterprise, decide proportionately for each use, share what every system needs, and keep evidence that the decisions were followed. Each of these four things serves direction, enablement or assurance, and the rest of the book shows how.

<a id="sec-what-enterprise-ai-governance-covers"></a>

## 1.1 What Enterprise AI Governance Covers

The word governance is often heard as control: committees, policies and approvals. That is a small part of the subject. This section defines enterprise AI governance as the way an organization directs AI. It shows what the discipline covers, what it leaves to others and what it produces. <a href="#fig-1-1">Figure 1.1</a> shows that every use sits inside the same three duties, and that the neighbouring functions meet it through agreed interfaces rather than a second set of rules.



<a id="fig-1-1"></a>

![Direction, enablement and assurance around every use of AI](../../assets/diagrams/rendered/ch01-governance-scope.png)

*Figure 1.1: Direction, enablement and assurance around every use of AI*



<a id="sec_1_1_1"></a>

### 1.1.1 A Definition of Enterprise AI Governance

**Definition.** Enterprise AI governance is the system by which an organization directs, enables and assures its use of artificial intelligence. It comprises the strategy and principles that set direction, and the decision rights and rules for each use. It also comprises the shared platforms and the evidence that all of them work.

**Purpose.** It lets the organization gain value from AI at scale while keeping harm, cost and legal exposure within limits that its leaders have chosen.

**What it includes.** An explicit ambition for AI and a risk appetite. A portfolio of uses with owners, funding and expected results. Decision rights and an operating model. Policies, risk tiers and controls. Shared platforms, data foundations and sourcing rules. Assurance, audit and measures. <span data-source="iso-iec-38507">ISO/IEC 38507:2022</span> addresses the same subject from the board’s side: it advises governing bodies on the implications of AI use in their organization.

**Why it is needed.** Each AI project makes sensible choices for itself. Nobody inside a project can see that four teams are paying for the same capability, or that two assistants give customers different answers. Nor can a project team decide how much risk the enterprise accepts. Those questions exist only at enterprise level, and if nobody owns them there, they stay unanswered.

<a id="sec_1_1_2"></a>

### 1.1.2 Direct, Enable and Assure

**Definition.** Directing, enabling and assuring are the three functions of enterprise AI governance. Directing sets goals, limits and priorities. Enabling provides platforms, foundations, skills and patterns. Assuring checks that direction is followed and that the results are acceptable.

**Purpose.** The three functions keep governance balanced, because each one fails when it works alone.

**What it includes.** Direction appears as strategy, principles, portfolio decisions and policy (Chapters <a href="ch02-ai-strategy-and-ambition.md#sec-ai-strategy-and-ambition">2</a> to 14). Enablement appears as the reference architecture, the shared platform, data and knowledge foundations and the agent architecture (Chapters <a href="ch15-enterprise-ai-reference-architecture.md#sec-enterprise-ai-reference-architecture">15</a> to 19). Assurance appears as architecture governance, audit, metrics and evolution (Chapters <a href="ch20-architecture-governance-for-ai.md#sec-architecture-governance-ai">20</a> to 23). The table shows what happens when a function is missing.

<a id="tbl-1-1"></a>



Table 1.1: What the organization sees when a governance function is missing

| Missing function | What the organization sees | Typical first repair |
|:---|:---|:---|
| Direct | Many pilots, no priorities, conflicting assistants | Name the ambition and stop uses that do not serve it |
| Enable | Rules that teams cannot follow at reasonable cost | Provide one approved way to reach models and data |
| Assure | Policies that everyone signs and nobody checks | Test a sample of systems against the policy |



**Why it is needed.** Direction without enablement produces rules that teams work around. Enablement without direction produces an expensive platform looking for uses. Both without assurance produce confidence that nobody has tested. A useful health check is to ask which of the three receives the least money and attention.

<a id="sec_1_1_3"></a>

### 1.1.3 What Enterprise AI Governance Is Not

**Definition.** Enterprise AI governance is distinct from data governance, information security, model risk management, IT governance and ethics review. It uses the results of all of them and replaces none.

**Purpose.** Clear boundaries prevent two failures: a new AI office that rebuilds existing functions, and existing functions that each assume another one covers AI.

**What it includes.** An interface with each neighbour, agreed in writing. The table gives a starting point; <a href="ch09-ai-governance-operating-model.md#sec-ai-governance-operating-model">Chapter 9</a> turns it into an operating model.

<a id="tbl-1-2"></a>



Table 1.2: Neighbouring disciplines and what AI governance asks of them

| Neighbour | It decides | AI governance asks it for |
|:---|:---|:---|
| Data governance | Ownership, quality and permitted use of data | Data that is fit and lawful for a given AI use |
| Information security | Threats, controls and incident response | Controls for models, tools and agents |
| Model risk management | Validation of quantitative models, often in finance | Validation methods and independence |
| IT and architecture governance | Technology standards and solution reviews | One review path that includes AI questions |
| Privacy and legal | Lawful processing and regulatory interpretation | Classification and obligations per use |
| Ethics panel | Positions on contested uses | Advice on cases that the policy does not settle |



**Why it is needed.** AI cuts across every one of these functions, so each can plausibly claim it. Without agreed interfaces, a team that proposes an AI use fills in five forms with the same facts. Alternatively, it finds that the question everybody considered important was reviewed by nobody.

<a id="sec_1_1_4"></a>

### 1.1.4 Outputs and Their Readers

**Definition.** The outputs of enterprise AI governance are the decisions and artefacts through which it changes what the organization does.

**Purpose.** Naming outputs and readers keeps the practice useful and makes its cost defensible.

**What it includes.** The following set is enough for most enterprises. <a href="../appendices/appendix-b-artifact-schemas.md#sec_app_b">Appendix B</a> gives a schema for the recurring ones.

<a id="tbl-1-3"></a>



Table 1.3: Outputs of AI governance and their readers

| Output | Main reader | Question it answers |
|:---|:---|:---|
| AI strategy on one page | Board and executives | What do we want from AI, and what will we not do? |
| Use-case portfolio | Business and portfolio leaders | Which uses are funded, stopped or waiting? |
| AI inventory with risk tiers | Risk, audit, architecture | What do we run, and how much care does it need? |
| Policy and control catalogue | Delivery teams | What must I do for a system of this tier? |
| Reference architecture and platform catalogue | Solution architects | What is already available and approved? |
| Assurance report | Board, regulators, customers | How do we know it works? |



**Why it is needed.** Governance that produces meetings and advice cannot be reused, measured or audited. An output without a reader is also waste. A practice that writes forty pages of principles for nobody in particular should replace them with one page that a product owner will use.

<a id="sec_1_1_5"></a>

### 1.1.5 Central and Local Decisions

**Definition.** A central decision is made once for the whole enterprise; a local decision is made by the unit that owns the use, within published limits.

**Purpose.** The split keeps the number of central decisions small, so that governance does not become the slowest step in every project.

**What it includes.** Central by default: the ambition and risk appetite, prohibited uses, risk tiers and their controls, approved models and suppliers, shared platforms, and sign-off for the highest tier. Local by default: the choice of use case within the portfolio, workflow design, quality thresholds above the minimum, and daily operation. An escalation rule covers cases that do not fit. A yearly review moves decisions outward when local units show that they decide well.

**Why it is needed.** Central bodies tend to accumulate decisions, because each incident suggests one more approval. The effect is a queue, and a queue teaches teams to avoid the process. A decision belongs at the centre in two cases only. Either a wrong local choice would harm the rest of the enterprise, or making it many times costs more than making it once.

**Example.** The reference retailer first described AI governance as a committee that would approve projects. When the chief architect asked which decisions the committee would take, the list had 34 entries. Sorting them by the test above left nine that had to be central, such as prohibited uses and the list of approved models. Seventeen went to the business domains, and eight already belonged to security, privacy or data governance. The committee’s draft agenda shrank from a weekly half day to two hours every month.

> [!WARNING]
>
> ### Common Pitfall
>
> Governance as a gate only. The enterprise creates an approval board before it offers an approved platform, a tier model or a policy that teams can read. Every request becomes a debate from first principles, and teams learn to describe their systems as something other than AI. Publish the rules and offer the approved path before requiring the approval.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where to start building enterprise AI governance.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Direction first | Many pilots compete and leaders disagree on priorities | Clear choices early; teams wait for practical help |
> | Enablement first | Teams agree on uses but each builds its own stack | Fast adoption of a shared path; risk of a platform without demand |
> | Assurance first | A regulator, an incident or an audit forces the pace | Quick visibility of exposure; can fix governance as policing |

<a id="sec-ai-systems-models-agents"></a>

## 1.2 AI Systems, Models and Agents Defined

Most disputes about AI rules are disputes about words. A policy that governs “models” misses the workflow around them, and a policy that governs “generative AI” misses the scoring model that ranks job candidates. This section fixes the terms used in the book and aligns them with the definitions that standards and regulation use. <a href="#fig-1-2">Figure 1.2</a> shows why governance attaches to the use: the same model can sit in many systems, and only the use names an owner and the people affected.



<a id="fig-1-2"></a>

![A model becomes a system, and a system serves an intended use](../../assets/diagrams/rendered/ch01-vocabulary.png)

*Figure 1.2: A model becomes a system, and a system serves an intended use*



<a id="sec_1_2_1"></a>

### 1.2.1 AI Systems

**Definition.** An AI system is a machine-based system that infers, from the input it receives, how to generate predictions, content, recommendations or decisions. This book follows the definition that the <span data-source="oecd-2024-recommendation-council-artificial">OECD</span> revised in November 2023. The <span data-source="eu-regulation-2024-1689">EU AI Act</span> uses a closely related one in Article 3.

**Purpose.** A shared definition decides what enters the inventory, and therefore what every later rule applies to.

**What it includes.** The key word is *infers*. A rule that people wrote by hand, such as free delivery above a fixed amount, is not inference. A model that estimates demand from past sales is. The OECD text adds that systems vary in autonomy and in how far they adapt after deployment. <span data-source="iso-iec-22989">ISO/IEC 22989:2022</span> supplies the wider vocabulary. An amendment on generative AI was in final approval at the end of 2026. An AI system contains more than its model: data pipelines, prompts, tools, user interface, human steps and monitoring all belong to it.

In February 2025, the European Commission published <span data-source="european-commission-2025-guidelines-definition-artificial">guidelines on the definition</span> in the AI Act. They place four groups outside it: systems for mathematical optimization, basic data processing, classical heuristics and simple prediction systems. The guidelines settle the legal question only. An enterprise may still register such a system when it affects people.

**Why it is needed.** Too narrow a definition lets systems escape by relabelling. Too wide a one fills the inventory with spreadsheets and exhausts the people who maintain it. When a case is unclear, record it with the reasoning. Ten documented borderline cases teach an organization more than another page of definition.

<a id="sec_1_2_2"></a>

### 1.2.2 Models and General-Purpose Models

**Definition.** A model is the learned component that turns inputs into outputs. A general-purpose model can perform a wide range of distinct tasks competently and can be built into many different systems.

**Purpose.** The distinction separates duties. Whoever provides the model answers for the model; whoever builds it into a system answers for the system.

**What it includes.** Specific models, trained for one task on the organization’s own data, such as a forecast for replenishment. General-purpose models, usually obtained from a supplier or published with open weights, and adapted through prompts, retrieval or fine-tuning. The EU AI Act defines general-purpose AI models separately from AI systems and places specific obligations on their providers (<a href="ch11-ai-regulatory-landscape.md#sec-ai-regulatory-landscape">Chapter 11</a>).

**Why it is needed.** One general-purpose model may sit behind a harmless drafting aid and behind a tool that screens applicants. The model is the same and the risk is not. Approving a model answers whether it may be used at all, under which terms and with which data. It never answers whether a particular use is acceptable.

<a id="sec_1_2_3"></a>

### 1.2.3 Predictive, Generative and Agentic Systems

**Definition.** Predictive systems estimate a value or a class. Generative systems produce new content. Agentic systems plan and carry out several steps, using tools, to reach a goal.

**Purpose.** The three families fail in different ways, so they need different evidence and different controls.

**What it includes.** The table compares them. Many real systems combine families: an agent may call a forecasting model and then draft a message.

<a id="tbl-1-4"></a>



Table 1.4: Predictive, generative and agentic systems: uses, failures and evidence

| Family | Typical retail use | Characteristic failure | Evidence to ask for |
|:---|:---|:---|:---|
| Predictive | Demand forecast, fraud score | Silent decline as the world changes; bias between groups | Error by segment over time |
| Generative | Customer answers, product descriptions | Fluent content that is wrong or unsupported | Graded samples against sources |
| Agentic | Handling a return from request to refund | A wrong action, or correct steps toward a wrong goal | Completed tasks, actions attempted and blocked |



**Why it is needed.** Public attention moves to the newest family, and governance tends to follow it. Yet in many enterprises the older predictive systems make the decisions that affect people most, such as shifts, credit or prices. A governance practice built around generative AI alone starts by overlooking them.

<a id="sec_1_2_4"></a>

### 1.2.4 Agents

**Definition.** An agent is an AI system, or part of one, that chooses the steps toward a goal and takes them through tools. Singapore’s <span data-source="imda-2026-model-ai-governance">*Model AI Governance Framework for Agentic AI*</span> describes agents by some degree of independent planning and action over multiple steps.

**Purpose.** A precise term stops two confusions: calling every chat assistant an agent, and treating real agents as if they only produced text.

**What it includes.** The model that plans, the instructions that define its role, its memory and its tools. Protocols that connect it to tools and other agents. The controls and logs around it. Two attributes matter most for governance: what the agent may change in the world, and how far it may go before a person decides. An agent that reads order status differs in kind from one that issues refunds, even if both use the same model.

**Why it is needed.** An assistant that writes a wrong sentence can be corrected by its reader. An agent that performs a wrong action has already changed something. Authority, identity and reversibility therefore become governance questions, not only design questions. <a href="ch19-enterprise-agent-architecture.md#sec-enterprise-agent-architecture">Chapter 19</a> sets the enterprise architecture for them, and the *Security Architecture Handbook* covers agent identity in [Section 9.5](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch09-workload-and-machine-identity.md#sec-ai-agent-identity).

<a id="sec_1_2_5"></a>

### 1.2.5 Uses and Intended Purpose

**Definition.** A use, or use case, is an AI system applied to a purpose, by certain people, in a context, with effects on certain parties. The intended purpose is the use for which the provider designed the system.

**Purpose.** The use is the unit of governance. Value, risk and obligations belong to it rather than to the technology.

**What it includes.** For each use: the purpose in one sentence, the accountable owner, the users, the people affected and the decision influenced. It also needs the degree of autonomy and the systems and models involved. The register also states when a change makes a new use, such as another audience, another decision or a larger degree of autonomy. <span data-source="nist-2023-artificial-intelligence-risk">NIST’s AI Risk Management Framework</span> starts from the same idea: its *map* function establishes context before any measurement.

**Why it is needed.** Risk hides in changes of use. A text classifier bought to route customer mail becomes a different matter when somebody applies it to complaints from employees. The software is identical, no project is started and no review is triggered. Only a register of uses can reveal the change.

**Example.** The retailer’s human resources suite appeared in the software catalogue as one application. It contained two AI features: a writing aid for job adverts and a score that ranked candidates. Registered as uses, they received two owners and very different treatment. The writing aid was minimal risk. The candidate score was high-risk under Annex III of the AI Act, with the retailer as deployer. A register of applications would have shown one line and one tier.

> [!WARNING]
>
> ### Common Pitfall
>
> Defining AI by fashion. The policy covers “generative AI tools” because they prompted it. The churn score, the shift planner and the fraud rules engine with a learned component stay outside, although they affect customers and staff every day. Define scope by inference and effect, and let the definition survive the next wave.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the unit that the enterprise registers and governs.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Model | A model-validation function exists and most models are built in-house | Strong technical evidence; misses context and embedded features |
> | Application | A complete application catalogue exists and speed matters | Quick start; hides several uses behind one name |
> | Use of a system | AI affects people or is spread across purchased products | Risk and value visible; more records and more owners to find |

<a id="sec-ai-general-purpose-technology"></a>

## 1.3 AI as a General-Purpose Technology

AI is not one more application category. Economists describe a small group of technologies, such as electricity and computing, as general-purpose: they spread everywhere, keep improving and pay off only when other things change around them. Seeing AI this way explains several facts that otherwise look like management failures, and it changes what governance should plan for. <a href="#fig-1-3">Figure 1.3</a> shows that access to models is the cheap, shared part, and that lasting value depends on the four complements the enterprise has to build itself.



<a id="fig-1-3"></a>

![From cheap access to value: the complements that decide the result](../../assets/diagrams/rendered/ch01-complements.png)

*Figure 1.3: From cheap access to value: the complements that decide the result*



<a id="sec_1_3_1"></a>

### 1.3.1 What Makes a Technology General-Purpose

**Definition.** A general-purpose technology is one that is pervasive, improves over a long period and stimulates further innovation in the sectors that apply it. <span data-source="bresnahan-1995-general-purpose-technologies">Timothy Bresnahan and Manuel Trajtenberg</span> set out these characteristics in 1995.

**Purpose.** The concept tells leaders which management model to use: a lasting capability with many uses, rather than a project with an end date.

**What it includes.** Pervasiveness: the same family of models serves customer service, planning, software development and finance. Improvement: capability and price change within a budget year. Complementary innovation: each use needs its own redesign of work, data and controls. In <span data-source="eloundou-2023-gpts-are-gpts">“GPTs are GPTs”</span>, Tyna Eloundou and co-authors conclude that large language models show the traits of such a technology.

**Why it is needed.** An enterprise that treats AI as a product buys licences and waits for results. One that treats it as a general-purpose technology asks which of its capabilities should change, and in what order. The first approach spreads tools evenly; the second concentrates effort where redesign is worthwhile.

<a id="sec_1_3_2"></a>

### 1.3.2 Complements and the Productivity J-Curve

**Definition.** Complements are the investments that make a technology productive: redesigned processes, data, skills, new products and changed organization. The productivity J-curve is the pattern in which measured productivity looks weak while complements are built, and rises later. <span data-source="brynjolfsson-2021-productivity-j-curve">Erik Brynjolfsson, Daniel Rock and Chad Syverson</span> described it.

**Purpose.** It sets realistic expectations about when benefits appear and what they depend on.

**What it includes.** A budget line for complements in every business case (<a href="ch04-ai-value-economics-and-funding.md#sec-ai-value-economics-funding">Chapter 4</a>). Workforce and process redesign as part of the use, not as an afterthought (Chapters <a href="ch07-ai-in-the-business-architecture.md#sec-ai-business-architecture">7</a> and <a href="ch08-workforce-skills-and-change.md#sec-workforce-skills-change">8</a>). Data and knowledge foundations funded ahead of the uses that need them (<a href="ch17-data-and-knowledge-foundations.md#sec-data-knowledge-foundations">Chapter 17</a>). Early indicators, such as adoption and error rates, that show progress before financial results do.

**Why it is needed.** The J-curve can be read as an excuse, since any disappointing project may claim that its benefits lie ahead. Governance should accept the pattern and still demand evidence. If the complements are being built and the early indicators move, patience is reasonable. If only licences are being bought, no curve is coming.

<a id="sec_1_3_3"></a>

### 1.3.3 Diffusion Through Products and People

**Definition.** Diffusion is the way AI enters the enterprise. Three routes matter: systems that the enterprise builds or commissions, features embedded in purchased products, and tools that employees adopt themselves.

**Purpose.** Knowing the routes shows where discovery must look and which control can reach each one.

**What it includes.** Stanford’s <span data-source="sihca-2026-artificial-intelligence-index">*AI Index Report 2026*</span> reports that organizational use of AI rose from 55% in 2023 to 88% in 2025. Such surveys measure whether any use exists, not its depth. The table links each route to the control that can influence it. A fourth route, results received from partners, is easy to forget. <a href="ch12-ai-inventory-and-risk-tiering.md#sec-ai-inventory-risk-tiering">Chapter 12</a> adds it to discovery.

<a id="tbl-1-5"></a>



Table 1.5: Routes by which AI enters the enterprise

| Route | How it enters | Where to discover it | Control that reaches it |
|:---|:---|:---|:---|
| Built or commissioned | Project or product funding | Portfolio, code and cloud accounts | Intake, platform and design review |
| Embedded in products | A supplier release or a new contract | Contracts, release notes, supplier questionnaires | Procurement terms and feature settings |
| Adopted by employees | A browser and an e-mail address | Network and expense records, surveys | Approved alternatives, training and data rules |



**Why it is needed.** Most governance processes are attached to project funding and see only the first route. In the retailer’s inventory of 47 uses, 19 were embedded in purchased products and 9 were employee tools in use without approval. A process attached to funding would have missed 28 of the 47.

<a id="sec_1_3_4"></a>

### 1.3.4 Pace of Change and the Life of a Decision

**Definition.** The life of a decision is the period during which the facts behind it stay true. In AI, some facts last for years and others for months.

**Purpose.** Matching each decision to its likely life avoids rules that are obsolete on publication, and debates that reopen every quarter.

**What it includes.** Lasting decisions: principles, accountability, risk appetite, the unit of governance. Medium decisions, reviewed yearly: risk tiers and their controls, platform scope, sourcing posture. Short decisions, reviewed quarterly or on events: approved models, prices, quality thresholds and tool lists. Each is stored where its pace belongs. Principles go in the policy, and model names go in a catalogue that can change without a board meeting.

**Why it is needed.** A policy that names a model version needs an amendment within months. A strategy that changes with each product announcement stops being one. Separating the layers lets the enterprise move quickly in one of them because the others hold still.

<a id="sec_1_3_5"></a>

### 1.3.5 Reading the Evidence

**Definition.** Reading the evidence means judging claims about AI by what was measured, on whom, on which task and by whom.

**Purpose.** It protects decisions from two errors: adopting on the strength of a demonstration, and rejecting on the strength of one failure.

**What it includes.** Four questions for any claim. Was the outcome a business result or an activity count? Were the people and tasks similar to ours? Was there a comparison group? Does the author sell the product? Internal pilots deserve the same questions. Volunteers, selected tasks and a motivated team all flatter a result.

**Why it is needed.** Published results on AI and productivity vary widely by task and by worker, and this book reports them with their limits. A figure from another industry can suggest a hypothesis; it cannot replace a baseline of one’s own. The cheapest assurance activity in enterprise AI is to record how a process performs before AI arrives.

**Example.** The retailer had bought 400 licences for a writing assistant and reported “adoption of 71%” to the executive committee. When finance asked what had changed, nobody had a baseline. For the next purchase, the merchandising team first measured the time and correction rate for 200 product descriptions. After the introduction of generated drafts, writing time fell, but correction time rose for technical products. The team kept the tool for clothing and redesigned the source data for electronics. The baseline had cost three days.

> [!WARNING]
>
> ### Common Pitfall
>
> Counting licences as progress. Usage is easy to measure, so it becomes the goal, and managers encourage staff to open the tool. Activity rises while the process stays as it was. Measure the process that should improve, and treat usage only as an early sign.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how broadly to introduce AI in the first two years.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Broad access to general tools | Low-risk work, wide interest, limited redesign capacity | Fast learning and literacy; small, scattered benefits |
> | Few capabilities, redesigned deeply | Clear differentiating capabilities and committed owners | Larger benefits, later; most staff see little change |
> | Both, with separate goals | Funding and governance exist for two tracks | Balanced; needs discipline to measure each track differently |

<a id="sec-enterprise-system-software-levels"></a>

## 1.4 Enterprise, System and Software Levels

Questions about AI arise at three levels, and each level has its own decisions, artefacts and people. The architecture trilogy uses the same three levels for architecture in general. This section applies them to AI and shows why the hand-offs between levels deserve as much attention as the levels themselves. <a href="#fig-1-4">Figure 1.4</a> shows that decisions flow down as tiers, controls, thresholds and limits, while test results and evidence flow back up.



<a id="fig-1-4"></a>

![Decisions at enterprise, system and software level, with the evidence that returns](../../assets/diagrams/rendered/ch01-three-levels.png)

*Figure 1.4: Decisions at enterprise, system and software level, with the evidence that returns*



<a id="sec_1_4_1"></a>

### 1.4.1 The Enterprise Level

**Definition.** The enterprise level is where decisions are made that apply to many AI systems or to the organization as a whole.

**Purpose.** It makes common choices once and gives every system a stable frame.

**What it includes.** Strategy, portfolio, operating model, risk tiers, policies, reference architecture, shared platform, sourcing, workforce and assurance. The horizon is one to five years. The main partners are executives, risk, legal, finance, human resources and procurement. The *Enterprise Architecture Handbook* introduces the subject in [Chapter 22](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-enterprise-ai), and this book develops it.

**Why it is needed.** The enterprise level is judged by what it makes possible below it. A system team should find the applicable tier, the approved model and the required evidence within an hour. If it cannot, enterprise governance has not finished its work, however good its strategy reads.

<a id="sec_1_4_2"></a>

### 1.4.2 The System Level

**Definition.** The system level is where one AI system is designed, evaluated and operated to serve one or more registered uses.

**Purpose.** It turns enterprise rules into a design that works for real users.

**What it includes.** Requirements for a probabilistic system, the pattern and the model, retrieval and context, tools and agents, evaluation, safety, cost, latency and operation. The horizon runs from months to the life of the system. The *AI Systems Architecture Handbook*, the second book of this trilogy, covers this level from [Section 1.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch01-ai-systems-architecture-foundations.md#sec-what-ai-system-is-made-of) onwards. The *Solutions Architecture Handbook* gives a compact treatment in [Chapter 19](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch19-ai-and-machine-learning-architecture.md#sec_ch_19).

**Why it is needed.** Enterprise rules are general by nature. “Provide meaningful human oversight” becomes real only when a system architect decides which cases reach a person, with what information and how much time. The quality of governance is finally decided in such details.

<a id="sec_1_4_3"></a>

### 1.4.3 The Software Level

**Definition.** The software level is where components that contain models are written and tested, and where AI tools take part in writing the software itself.

**Purpose.** It makes the system’s behaviour reproducible, testable and maintainable.

**What it includes.** Prompts and context as versioned artefacts, contracts for model output, tests for probabilistic components, instructions for coding agents, review of generated code. The horizon is a sprint or a release. The *AI Software Engineering Handbook*, the third book, covers this level from [Section 1.1](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch01-ai-software-engineering-foundations.md#sec-with-models-by-agents) onwards, and the *Software Architecture Handbook* introduces it in [Chapter 25](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch25-ai-in-software-architecture.md#sec-ai-software-architecture).

**Why it is needed.** Much of the evidence that assurance needs is created here, or never. If prompts change without a version, nobody can later say which instructions produced a disputed answer. The enterprise should state which evidence it needs early, because adding it afterwards costs far more.

<a id="sec_1_4_4"></a>

### 1.4.4 Seams Between Levels

**Definition.** A seam is a hand-off where a decision from one level must be applied at another, or a fact must be reported back.

**Purpose.** Naming seams gives each one an owner, so that rules arrive below and facts arrive above.

**What it includes.** Four seams account for most problems. The table lists them with an owner and a simple test.

<a id="tbl-1-6"></a>



Table 1.6: Seams between the levels and how to test them

| Seam | What passes across it | Owner | Test |
|:---|:---|:---|:---|
| Tier to design | Required controls for the use | Architect of the system | Can the architect show the tier and its controls in the design? |
| Design to code | Thresholds, oversight points, tool limits | Technical lead | Does an automated test fail when a limit is exceeded? |
| Operation to inventory | Changes of use, model or autonomy | Business owner | When did the register entry last change, and why? |
| Incident to policy | What failed and which rule was missing | Enterprise AI architect | Which policy changed after the last incident? |



**Why it is needed.** Failures of governance often have the same form: every level did its part, and each believed that another one held the control. Walking one system through all four seams takes an afternoon. It reveals more than a survey of all systems does.

<a id="sec_1_4_5"></a>

### 1.4.5 Roles Across the Levels

**Definition.** Roles across levels are the people who hold decisions at each level, together with the few who connect them.

**Purpose.** They ensure that each decision has one accountable person, and that nobody needs to attend every meeting.

**What it includes.** At enterprise level: an accountable executive, the governance board and the enterprise AI architect. For each use: a business owner who answers for value and harm. At system level: a system architect or technical lead. At software level: the engineering team. Independent review sits outside the delivery line. <a href="ch09-ai-governance-operating-model.md#sec-ai-governance-operating-model">Chapter 9</a> assigns decision rights to these roles.

**Why it is needed.** The role most often missing is the business owner of the use. Technical teams then decide what an acceptable error is, because somebody must. A useful rule is that a use without a named business owner does not proceed. The rule costs nothing, and it stops more weak proposals than any technical review.

**Example.** The retailer walked its customer assistant through the four seams. The tier, *elevated*, had reached the design. The design required a hand-over to a person when the customer asked twice. No automated test covered it, and a prompt change had weakened the behaviour. The inventory still named an earlier model. Two corrections followed: a test for the hand-over, and a rule that a release cannot complete until the register entry matches the deployed configuration.

> [!WARNING]
>
> ### Common Pitfall
>
> Enterprise governance that designs systems. The central team reviews prompts and picks vector databases because those subjects are concrete. Meanwhile nobody settles the risk appetite or the sourcing posture, which only the enterprise can decide. Leave system choices to system architects and check their results.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how the enterprise level connects with system teams.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central AI team builds the systems | Scarce skills and fewer than about ten systems | Consistent; becomes a queue and separates AI from the business |
> | Hub and spoke | Domains can own systems but need shared methods | Scales well; requires clear seams and a funded hub |
> | Fully federated | Mature domains with strong architecture and risk skills | Close to the business; consistency depends on assurance |

<a id="sec-enterprise-ai-lifecycle"></a>

## 1.5 The Enterprise AI Lifecycle

Traditional projects end at go-live. An AI system keeps changing after that, because its data, its model, its users and its rules change. This section describes a lifecycle that begins before a system exists and ends after it is switched off. It gives governance a small number of well-placed decision points.

At system level, the *AI Systems Architecture Handbook* covers the stages from exploration to change in [Section 1.4](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch01-ai-systems-architecture-foundations.md#sec-ai-system-lifecycle). For engineering teams, the *AI Software Engineering Handbook* covers the lifecycle of AI software from intent to observation in [Section 1.4](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch01-ai-software-engineering-foundations.md#sec-ai-software-lifecycle). <a href="#fig-1-5">Figure 1.5</a> shows that funding, release, re-evaluation and retirement are separate decisions, and that a refused or retired use still returns lessons.



<a id="fig-1-5"></a>

![The enterprise AI lifecycle with its four decision points](../../assets/diagrams/rendered/ch01-lifecycle.png)

*Figure 1.5: The enterprise AI lifecycle with its four decision points*



<a id="sec_1_5_1"></a>

### 1.5.1 Two Lifecycles in One

**Definition.** The enterprise AI lifecycle combines the life of a use, from idea to retirement, with that of the systems and models behind it.

**Purpose.** It keeps the reasons for a system connected to the system for as long as it runs.

**What it includes.** The use has stages of its own: proposed, assessed, tested, scaled, reviewed, retired. The system has engineering stages, for which <span data-source="iso-iec-5338">ISO/IEC 5338:2023</span> defines life cycle processes. That standard builds on ISO/IEC/IEEE 15288 and 12207 and adds processes specific to AI. The two lives run at different speeds. A use may survive three models, and one model may serve twenty uses.

**Why it is needed.** Technical lifecycles say how to build and run a system well. They do not ask whether the use still deserves to exist. Without the outer lifecycle, systems continue because they work, long after the reason for them has gone.

<a id="sec_1_5_2"></a>

### 1.5.2 From Idea to Funded Use

**Definition.** The first stage takes an idea to a decision to fund, combine, defer or reject it.

**Purpose.** It spends little money to avoid spending much on the wrong uses.

**What it includes.** A one-page record with the purpose, the owner and the people affected. A first tier. A check for an existing system that already serves the need. A value hypothesis with a baseline. A short experiment when uncertainty is high, with a stop criterion agreed before it begins. Chapters <a href="ch05-use-case-discovery-and-intake.md#sec-use-case-discovery-intake">5</a> and <a href="ch06-portfolio-prioritization-and-roadmap.md#sec-portfolio-prioritization-roadmap">6</a> describe intake and prioritization.

**Why it is needed.** Stopping early is a result. Of the 31 uses proposed at the retailer, 18 received a short test. Six were stopped after it, most of them because they missed criteria agreed in advance, and 12 were funded. Those six cost a few weeks each. Stopped after launch, they would have cost contracts, integrations and reputations.

<a id="sec_1_5_3"></a>

### 1.5.3 From Design to Release

**Definition.** The second stage turns a funded use into a released system with evidence that it meets the requirements of its tier.

**Purpose.** It ensures that the decision to release rests on evidence rather than on a date.

**What it includes.** Confirmation of the tier when the design is known. An impact assessment where the tier requires one (<a href="ch13-ai-risk-and-impact-assessment.md#sec-ai-risk-impact-assessment">Chapter 13</a>). Design on the shared platform or a recorded exception. Evaluation against thresholds that the business owner accepted. Tested human oversight. A release record that binds the versions of model, prompts, data and tools.

**Why it is needed.** Tiers set on an idea are often wrong. An idea does not yet show who is affected or what the system may do. A second look at design time corrects most of them while change is still cheap.

<a id="sec_1_5_4"></a>

### 1.5.4 Operation and Re-Evaluation

**Definition.** The third stage runs the system, watches its results and re-evaluates it at intervals and after events.

**Purpose.** It keeps the evidence as current as the system.

**What it includes.** Monitoring of quality, cost, incidents and complaints. Scheduled re-evaluation by tier, for example yearly for minimal and quarterly for high-risk uses. Event triggers: a new model version, a new data source, a new audience, more autonomy, a changed law, an incident. A route from any trigger back to the register, so that the tier and the owner are confirmed. The EU AI Act attaches consequences to a *substantial modification* of a high-risk system, so its triggers belong on the list.

**Why it is needed.** A release approval describes a system on one day. Suppliers update models, employees discover new purposes and customers change how they ask. An approval with no expiry date becomes the least reliable document in the file.

<a id="sec_1_5_5"></a>

### 1.5.5 Retirement and Learning

**Definition.** Retirement is the planned end of a use: people move to an alternative, access is removed, data and records are kept or deleted as required, and lessons are recorded.

**Purpose.** It frees money and attention and closes risks that unattended systems create.

**What it includes.** Retirement triggers set at funding time, such as cost per result above a limit. A named fallback process. Removal of credentials, indexes, agents and scheduled jobs. Retention of decision records for the period that law requires. One page of learning that feeds the portfolio and the policy.

**Why it is needed.** Inventories grow and seldom shrink. A forgotten agent with working credentials is a security exposure, and a forgotten index of documents is a privacy one. A yearly question to each owner, *would you fund this again today?*, finds most candidates for retirement.

The four decision points of the lifecycle need different people and different evidence.

<a id="tbl-1-7"></a>



Table 1.7: Decision points of the AI lifecycle

| Decision point | Question | Decides | Evidence |
|:---|:---|:---|:---|
| Fund | Is the use worth testing or building? | Portfolio owner | Use record, baseline, first tier |
| Release | Is it good enough and safe enough for this tier? | Business owner, plus the board for the top tier | Evaluation, assessment, oversight test |
| Re-evaluate | Is the evidence still true? | Business owner | Monitoring, incidents, changes |
| Retire | Would we fund it again? | Portfolio owner | Value achieved, cost, alternatives |



**Example.** A price-tag reader used in 60 of the retailer’s stores had passed its release review with good accuracy. Eleven months later a new label design reached the stores, and errors tripled within a week. No trigger existed for a change of input, so the stores found the problem themselves. The retailer added “change of physical or data input” to its list of triggers. It also gave the store operations team, which plans such changes, access to the AI register.

> [!WARNING]
>
> ### Common Pitfall
>
> Approve and forget. All governance effort goes into the release gate, and none is left for the years that follow. The enterprise can prove that each system was acceptable once. Reserve effort for re-evaluation from the start, and let low tiers pass release quickly to pay for it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how strictly the lifecycle controls release.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Same gates for every use | Very few systems; a regulator expects uniformity | Simple to explain; slow for harmless uses |
> | Gates by risk tier | A mixed portfolio with a working tier model | Effort follows risk; depends on honest classification |
> | Continuous controls with sampling | Automated evaluation and strong engineering practice | Fast; needs mature platforms and active assurance |

<a id="sec-foundations-worked-example"></a>

## 1.6 Worked Example — Scoping AI Governance for the Retailer

**Context and constraints.** Within one quarter, three things reached the retailer’s executive committee. Customer service and e-commerce had each asked for money for an assistant that answers order questions. A supplier announced AI features in the human resources suite, already active. An internal audit asked for a list of AI systems, and IT produced one with 12 entries that nobody trusted. The committee asked the chief risk officer and the chief architect to propose a scope for AI governance within six weeks. The retailer had about 150 applications, 220 stores and customers in the European Union. It ran an information security management system on <span data-source="iso-iec-27001">ISO/IEC 27001</span>. It had no AI policy, no AI budget line and nobody whose job was AI governance.

**Alternatives considered.** Four scopes were compared.

<a id="tbl-1-8"></a>



Table 1.8: Options considered for the scope of AI governance

| Option | What it would govern | Main drawback |
|:---|:---|:---|
| Generative AI only | Assistants and content tools | Leaves the scoring of candidates and staff outside |
| Systems the retailer builds | Projects in the IT portfolio | Misses embedded features and employee tools |
| High-risk systems only | Uses listed in Annex III of the AI Act | Nothing is learned about value, cost or duplication |
| Every use, with depth by tier | All routes, light registration, deep control where needed | Needs discovery work and many owners |



The first two were quick to start, but each would have missed at least one of the three events that had raised the question. The third satisfied the lawyers and offered nothing to the business. The committee accepted the fourth, on condition that registering a minimal-risk use took less than 15 minutes.

**Outcome.** The scope was written on one page. It covers every use of a system that infers, whichever route it came by. The unit is the use, not the product. Discovery combined the application catalogue, contracts, cloud accounts, network records and a short survey without sanctions. It found 47 AI uses, 19 of them embedded in purchased products and 9 of them employee tools used without approval. The other 19 were built or commissioned by the retailer. No use was prohibited, 2 were high-risk with the retailer as deployer, 21 were elevated and 24 minimal. The two requests for an order assistant became one use with one owner in customer operations. <a href="#fig-1-6">Figure 1.6</a> shows how searching by route, not asking IT, took the list from 12 systems to 47 uses, most of them in the two lower tiers.



<a id="fig-1-6"></a>

![How the retailer’s scope turned a list of 12 into a governed inventory of 47](../../assets/diagrams/rendered/ch01-retailer-scope.png)

*Figure 1.6: How the retailer’s scope turned a list of 12 into a governed inventory of 47*



The table records how the scope answered the questions that had started the work.

<a id="tbl-1-9"></a>



Table 1.9: The starting questions before and after the scoping work

| Question | Before | After the scoping work |
|:---|:---|:---|
| Known AI uses | 12, from IT | 47, from five discovery sources |
| Uses with a named business owner | 5 | 47 |
| Central decisions about AI | Not defined | 9, held by the governance board |
| Time to register a minimal-risk use | No process | Under 15 minutes |
| Order assistants requested | 2, separately | 1, shared |



**Costs and measures.** The work took six weeks. It used the chief architect for two days a week, one analyst full time and about 60 days of business owners’ time in total. No tool was bought; the register started as a new record type in the architecture repository. The retailer then created one permanent role, an enterprise AI architect. Three measures were reported each quarter: the share of registered uses with a confirmed owner, the share re-evaluated on time, and the number of uses found outside the process. The last one was expected to rise at first, and the committee was told so in advance.

**Failure scenario.** The first register was compiled per product, because contracts were the easiest source. It held 46 entries, and the human resources suite was one of them, described as “text assistance for job adverts” and tiered minimal. Four weeks later a recruiter mentioned that candidates now arrived with a score. The supplier had activated the ranking feature by default in a regular release. It had already ordered the applications for two vacancies. The feature was switched off, and recruiters reviewed both vacancies again without the score. The feature was then registered as a separate use with a high-risk tier. Three changes followed. The unit of registration became the use. Supplier release notes for the 20 largest products were reviewed each quarter. New contracts required notice before AI features are activated.

> [!NOTE]
>
> ### Review Checklist — Enterprise AI Foundations
>
> - □ Enterprise AI governance has a written scope of one page, accepted by the executive committee.
> - □ The definition of an AI system is based on inference and covers predictive, generative and agentic systems.
> - □ The unit of registration is the use, with a rule that says when a change makes a new use.
> - □ Discovery covers built systems, embedded features and tools adopted by employees.
> - □ Every use has one named business owner.
> - □ Central decisions are few, listed and justified; the rest are delegated.
> - □ Interfaces with data, security, privacy, legal and architecture governance are agreed.
> - □ Each of the four seams between levels has an owner and a test.
> - □ Re-evaluation has a schedule by tier and a list of trigger events.
> - □ A baseline exists before a use that claims a benefit is introduced.

*Developed as a case:* [From 12 known uses to 47, and a strategy on one page](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/inventory-and-strategy/index.html).

<a id="sec_1_7"></a>

## 1.7 Chapter Review

<a id="sec_1_7_1"></a>

### 1.7.1 Key Takeaways

- Enterprise AI governance directs, enables and assures the use of AI; it fails when any one of the three works alone.
- The use is the unit of governance, because value, risk and obligations depend on purpose and context rather than on the model.
- Predictive, generative and agentic systems fail differently and need different evidence.
- AI behaves as a general-purpose technology: results depend on complements such as process redesign, data and skills.
- AI enters through projects, through purchased products and through employees, and a process attached to project funding sees only the first route.
- Decisions belong at enterprise, system or software level, and most failures occur at the seams between them.
- The lifecycle continues after release, with re-evaluation triggered by time and by events, and it ends with a planned retirement.

<a id="sec_1_7_2"></a>

### 1.7.2 Review Questions

1.  How do directing, enabling and assuring differ, and what does an organization observe when one of them is missing (<a href="#sec-what-enterprise-ai-governance-covers">Section 1.1</a>)?
2.  Why can the approval of a general-purpose model never settle whether a given use is acceptable (<a href="#sec-ai-systems-models-agents">Section 1.2</a>)?
3.  What does the productivity J-curve predict, and which evidence shows that a use is really building its complements (<a href="#sec-ai-general-purpose-technology">Section 1.3</a>)?
4.  Which four seams connect the enterprise, system and software levels, and how can each one be tested (<a href="#sec-enterprise-system-software-levels">Section 1.4</a>)?
5.  In the retailer’s scoping work, why did a register compiled per product hide the candidate score, and which three changes prevented a repetition (<a href="#sec-foundations-worked-example">Section 1.6</a>)?

<a id="sec_1_8"></a>

## 1.8 Further Reading

<!-- library:further-reading ch01 -->

- ISO/IEC 22989:2022. *Information technology — Artificial intelligence — Artificial intelligence concepts and terminology*.
- ISO/IEC 38507:2022. *Information technology — Governance of IT — Governance implications of the use of artificial intelligence by organizations*.
- ISO/IEC 5338:2023. *Information technology — Artificial intelligence — AI system life cycle processes*.
- ISO/IEC TR 24028:2020. *Information technology — Artificial intelligence — Overview of trustworthiness in artificial intelligence*.
- Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act), as amended by Regulation (EU) 2026/1744 (Digital Omnibus on AI). Article 3.
- European Commission. *Guidelines on the Definition of an Artificial Intelligence System Established by Regulation (EU) 2024/1689 (AI Act)*. February 2025.
- OECD. *Recommendation of the Council on Artificial Intelligence* (OECD AI Principles). 2019, updated 2024.
- National Institute of Standards and Technology. *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*. NIST AI 100-1, 2023.
- Infocomm Media Development Authority, Singapore. *Model AI Governance Framework for Agentic AI*. January 2026, version 1.5 of May 2026.
- Stanford Institute for Human-Centered AI. *Artificial Intelligence Index Report 2026*. April 2026.
- Bresnahan, T. F. and Trajtenberg, M. “General purpose technologies: ‘Engines of growth’?” *Journal of Econometrics*, 65(1), 1995.
- Brynjolfsson, E., Rock, D. and Syverson, C. “The Productivity J-Curve: How Intangibles Complement General Purpose Technologies”. *American Economic Journal: Macroeconomics*, 13(1), 2021.
- Eloundou, T., Manning, S., Mishkin, P. and Rock, D. “GPTs are GPTs: An Early Look at the Labor Market Impact Potential of Large Language Models”. arXiv:2303.10130, 2023.
- Iansiti, M. and Lakhani, K. R. *Competing in the Age of AI*. Harvard Business Review Press, 2020.
- Huyen, C. *AI Engineering: Building Applications with Foundation Models*. O’Reilly Media, 2025.

<!-- /library -->

---

← [The Enterprise AI Architect Role](../front-matter/enterprise-ai-architect-role.md) · [Contents](../../README.md) · [2. AI Strategy and Ambition](ch02-ai-strategy-and-ambition.md) →
