← [2. AI Strategy and Ambition](ch02-ai-strategy-and-ambition.md) · [Contents](../../README.md) · [4. AI Value, Economics and Funding](ch04-ai-value-economics-and-funding.md) →

<a id="sec-ai-capability-model-and-maturity"></a>

# 3. AI Capability Model and Maturity

A strategy says where the enterprise wants to go with AI. A capability model says what the enterprise must be able to do to get there, whichever systems it builds first. The difference matters, because AI programmes often fail on abilities that no project owned: nobody could evaluate an assistant, nobody had authority to retire a dataset, nobody could say what a use cost. This chapter gives a map of those abilities. It shows how to assess them with evidence instead of opinion. It also shows how to judge whether data, platform and skills are ready for a specific use. It then explains how to choose a good-enough target, close the gaps in order and give each ability a home. In the last example, the retailer discovers that its maturity on paper was a full level above its maturity in practice.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - An approved AI strategy exists, and nobody knows what must be built to carry it out.
> - AI projects repeatedly stop at the same missing ability, such as evaluation or usable data.
> - A consultant or a supplier has presented a maturity score, and leaders ask what to do with it.
> - Several teams hire AI specialists without an agreement on who does what.
> - The budget for foundations must be defended against requests for visible projects.

> [!TIP]
>
> ### Key Takeaway
>
> Assess a dozen enterprise AI capabilities with evidence, and set a target for each one that the strategy justifies. Close first the gap that blocks the most valuable use. A profile that guides three decisions is worth more than an average that impresses a board.

<a id="sec-enterprise-ai-capability-map"></a>

## 3.1 The Enterprise AI Capability Map

Enterprise architecture describes what a business can do with a capability map, independently of who does it and with which systems. The same technique works for AI itself. This section defines a compact map of AI capabilities, relates it to the business capability map and shows what it is used for. <a href="#fig-3-1">Figure 3.1</a> shows the twelve capabilities grouped by the duty they serve: direct, enable and assure.



<a id="fig-3-1"></a>

![Twelve enterprise AI capabilities in three groups](../../assets/diagrams/rendered/ch03-capability-map.png)

*Figure 3.1: Twelve enterprise AI capabilities in three groups*



<a id="sec_3_1_1"></a>

### 3.1.1 What an AI Capability Is

**Definition.** An enterprise AI capability is an ability to direct, enable or assure the use of AI, and it serves many uses. It combines people, processes, information and technology.

**Purpose.** It gives a stable subject for assessment and investment while tools, teams and projects change.

**What it includes.** An ability stated as an outcome, such as *evaluate AI systems against agreed quality*. The roles, processes, information and tools that produce it. An owner who answers for its level. The definition follows the general concept of business capability in the *Enterprise Architecture Handbook*, explained in [Section 8.1](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch08-business-capability-modelling.md#sec-capabilities-processes-functions), and in the TOGAF Series Guides.

**Why it is needed.** Projects describe what will be delivered, and tools describe what was bought. Neither says whether the enterprise can now do something it could not do before. An evaluation tool that nobody uses is a purchase. Release decisions that rest on measured quality are a capability.

<a id="sec_3_1_2"></a>

### 3.1.2 Twelve Capabilities in Three Groups

**Definition.** The map used in this book contains twelve capabilities in three groups, which match the functions of <a href="ch01-enterprise-ai-foundations.md#sec-enterprise-ai-foundations">Chapter 1</a>: direct, enable and assure.

**Purpose.** It is short enough to discuss in one meeting and complete enough to reveal what is missing.

**What it includes.** The table lists the capabilities with the outcome that shows each one works. An enterprise may rename, split or merge them. It should keep the number near twelve, because each capability needs an owner and a yearly assessment.

<a id="tbl-3-1"></a>



Table 3.1: Twelve AI capabilities in three groups

| Group | Capability | Outcome that shows it works |
|:---|:---|:---|
| Direct | Strategy and portfolio | Funded uses follow the strategy, and others stop |
| Direct | Policy and risk tiers | Teams know what applies to their use without asking |
| Direct | Value management | Benefits are measured against a baseline |
| Direct | Sourcing | Contracts give the needed rights, data terms and exits |
| Enable | Data and knowledge | Uses find authoritative, lawful and current content |
| Enable | Platform | Teams reach models and tools through a shared, controlled path |
| Enable | Evaluation | Quality is measured before release and afterwards |
| Enable | Engineering and delivery | Changes reach users quickly and can be reversed |
| Enable | Skills and change | People can use, challenge and improve AI in their work |
| Assure | Inventory and classification | Every use is known, owned and tiered |
| Assure | Monitoring and incidents | Failures are noticed and handled before they spread |
| Assure | Audit and reporting | Claims about AI can be proved to an outsider |



**Why it is needed.** Attention concentrates on the platform and on engineering, because they are visible and familiar. The map puts ten other abilities beside them at the same size. In many enterprises the row with the weakest evidence is evaluation, and it stays unnoticed until the first dispute about quality.

<a id="sec_3_1_3"></a>

### 3.1.3 Two Maps, One Conversation

**Definition.** The business capability map shows what the enterprise does. The AI capability map shows what it must be able to do with AI. The two are used together and are not merged.

**Purpose.** The first map says where AI should act; the second says what is needed to act well.

**What it includes.** On the business map, an overlay of AI potential, of uses in operation and of readiness. On the AI map, an overlay of level, target and investment. A link between them: each focus capability of the business names the three or four AI capabilities on which it depends most. A forecasting use leans on data and monitoring. A customer assistant leans on knowledge, evaluation and incident handling.

**Why it is needed.** Without the business map, AI capabilities are improved for their own sake. Without the AI map, each business area builds its own copy of the same ability. The link prevents both. It also gives the platform team a list of customers with names.

<a id="sec_3_1_4"></a>

### 3.1.4 Dependencies Between Capabilities

**Definition.** A dependency exists when one capability cannot rise above a certain level until another has reached a minimum.

**Purpose.** Dependencies turn a map into a sequence.

**What it includes.** Four dependencies appear in almost every enterprise. Risk tiers depend on an inventory, since nobody can classify what nobody knows. Value management depends on baselines, which in turn depend on data about the process. Monitoring depends on evaluation, because an alarm needs a definition of good. Reuse of the platform depends on policy, since teams must know which data may use it. Draw these links once and check each investment against them.

**Why it is needed.** Many programmes buy monitoring first, because it can be bought. The dashboards then show volume, latency and cost, and nothing about whether the answers are right. The money was not wasted entirely, but the order was wrong. The dependency would have been visible in five minutes on a whiteboard.

<a id="sec_3_1_5"></a>

### 3.1.5 What Research Says About Enabling Capabilities

**Definition.** Enabling capabilities are organizational conditions that change how much benefit an organization gets from the same AI tools.

**Purpose.** External findings help to defend investments whose value is indirect.

**What it includes.** DORA’s <span data-source="dora-2025-dora-ai-capabilities">*AI Capabilities Model*</span> of 2025 names seven conditions in software organizations. Three concern direction and data: a clear and communicated position on AI, healthy data ecosystems, and internal data accessible to AI. Four concern ways of working: strong version control, small batches, a focus on users, and quality internal platforms. The research reports that these conditions amplify the benefits of AI. One finding deserves attention: without a focus on users, AI adoption can have a negative effect on team performance. The study covers software teams, so its use elsewhere is an analogy.

**Why it is needed.** The finding supports a more general point: AI tends to amplify what an organization already is. A well-run process gains speed, and a confused one produces confusion faster. Leaders who hope that AI will compensate for weak foundations should see this evidence before they approve the budget.

**Example.** The retailer placed its twelve funded uses on the AI capability map and counted the dependencies. Ten of the twelve needed evaluation, nine needed owned knowledge or data, and only four needed new engineering skills. The first draft of the budget had divided the money in the opposite proportion. The map changed the budget in one meeting. It did so without a discussion about whether evaluation was important in general.

> [!WARNING]
>
> ### Common Pitfall
>
> A map of tools. The “AI capability map” shows a vector database, a notebook service and a model registry. It answers what was installed. Replace each product name with the outcome it should produce, and check whether that outcome occurs. Some boxes will lose their justification, and a few abilities without any product will appear.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the reference for the AI capability map.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Compact map of your own | Leaders must own and use it | Fits the language of the enterprise; no external comparison |
> | Published model as it stands | Comparison with peers or a public mandate matters | Credible and complete; may be long and generic |
> | Own map with a reference to a published one | Both audiences exist | One extra mapping to maintain |

<a id="sec-assessing-ai-maturity"></a>

## 3.2 Assessing AI Maturity

Maturity models promise a simple answer to the question “how good are we?” They deliver something more modest and more useful: a structured conversation about evidence. This section presents levels that can be tested, compares published models and explains how to keep the result honest. <a href="#fig-3-2">Figure 3.2</a> shows that the claimed level is only a starting point; the sample of real uses sets the level that decides budget and order.



<a id="fig-3-2"></a>

![From claims to an evidenced level and a decision](../../assets/diagrams/rendered/ch03-assessment.png)

*Figure 3.2: From claims to an evidenced level and a decision*



<a id="sec_3_2_1"></a>

### 3.2.1 Levels that Can Be Tested

**Definition.** A maturity level is a described state of a capability that an assessor can confirm or reject by looking at evidence.

**Purpose.** Testable levels let two assessors reach the same result.

**What it includes.** Five levels are enough. The table describes them in general terms and applies them to one capability, evaluation.

<a id="tbl-3-2"></a>



Table 3.2: Maturity levels that can be tested, shown for evaluation

| Level | General description | Evaluation at this level |
|:---|:---|:---|
| 1 Ad hoc | Depends on individuals | Somebody tries a few questions before launch |
| 2 Repeatable | Done in several uses, each in its own way | Some teams keep test sets |
| 3 Defined | One agreed way, used by all relevant uses | Every elevated use has an owned test set and thresholds |
| 4 Managed | Measured and steered by results | Release depends on results; trends are reviewed |
| 5 Adaptive | Improves from experience and outside change | New failures enter the test sets within days |



**Why it is needed.** Words such as “advanced” or “leading” cannot be tested, so they drift upwards. A level that requires *every elevated use* to have something can be checked by taking three elevated uses at random. If one of them lacks it, the level has not been reached.

<a id="sec_3_2_2"></a>

### 3.2.2 Published Maturity Models

**Definition.** A published AI maturity model is a public framework of dimensions and levels that organizations use to assess themselves or to compare with others.

**Purpose.** It offers a tested structure and, in some cases, data about other organizations.

**What it includes.** Two public examples differ in intention, as the table shows. Suppliers and consultancies publish many others. Read those with the question of what the author sells.

<a id="tbl-3-3"></a>



Table 3.3: Published AI maturity models

| Model | Structure | Useful for |
|:---|:---|:---|
| <span data-source="the-mitre-corporation-2023-mitre-ai-maturity">MITRE AI Maturity Model</span> | Six pillars, twenty dimensions, five assessment levels from initial to optimized | A thorough organizational assessment, including responsible use |
| MIT CISR Enterprise AI Maturity Model | Four stages, from experiment and prepare to AI future ready | A conversation with executives about the next stage |



**Why it is needed.** The <span data-source="weill-2024-building-enterprise-ai">MIT CISR briefing of 2024</span> rests on a survey of 721 companies carried out in October 2022. It reports that 62% were in the first two stages, and that these performed below their industry average, while later stages performed above it. An <span data-source="woerner-2025-grow-enterprise-ai">update in 2025</span>, with a smaller sample of 152 enterprises, found 36% in the first two stages. It saw the largest financial effect in the move from pilots to scaled ways of working. Both results are correlations. They support the idea that scaling matters, and they do not prove that a higher stage causes better results.

<a id="sec_3_2_3"></a>

### 3.2.3 Evidence Before Scores

**Definition.** Evidence is an observable fact that supports a level: a document in use, a record, a measurement, or behaviour seen in a real case.

**Purpose.** It replaces the average of opinions with something that can be shown.

**What it includes.** A short list of accepted evidence per capability. A sampling rule, for example three uses per tier. Interviews with the people who do the work as well as with their managers. A distinction between *exists*, *is used* and *has an effect*. A recorded reason whenever the assessor lowers a claimed level. The table gives one test for level 3, the most frequent target, for eleven capabilities. The twelfth, evaluation, appears in <a href="#sec_3_2_1">Section 3.2.1</a>.

<a id="tbl-3-4"></a>



Table 3.4: Evidence that confirms level 3 for each capability

| Capability | Level 3 is confirmed when |
|:---|:---|
| Strategy and portfolio | Three funded uses trace to a goal |
| Policy and risk tiers | Two teams name the same controls for one use |
| Value management | Three uses have a baseline from before their release |
| Sourcing | Three recent contracts contain the AI clauses |
| Data and knowledge | Three sources have an owner who has answered a report |
| Platform | No sampled use calls a model directly |
| Engineering and delivery | A release was reversed in a test |
| Skills and change | Supervisors find planted errors |
| Inventory and classification | Five uses found by other means are registered |
| Monitoring and incidents | The last incident followed the agreed route |
| Audit and reporting | One claim is proved without interviews |



**Why it is needed.** Self-assessments drift upwards, and rarely from dishonesty. A manager remembers the policy that was approved, not the project that ignored it. When each claim must point to a case, the conversation changes tone within minutes. People begin to describe what happens instead of what was intended.

<a id="sec_3_2_4"></a>

### 3.2.4 Reading a Profile

**Definition.** A maturity profile shows the level of each capability separately. An average hides the differences between them.

**Purpose.** The profile directs action, because action depends on the lowest relevant level.

**What it includes.** Three things to look for. *Valleys*: low capabilities on which many uses depend. *Peaks*: high capabilities that nothing uses yet, such as an excellent platform with two customers. *Mismatches*: a high tier of risk served by a low level of assurance. The profile is read next to the portfolio, never alone.

**Why it is needed.** Two enterprises with an average of 2.5 may need opposite actions. One is even and can start more uses. The other has a platform at 4 and an inventory at 1, and it should stop launching until it knows what it runs. The average would give both the same advice.

<a id="sec_3_2_5"></a>

### 3.2.5 Limits and Misuse of Maturity

**Definition.** Misuse of maturity occurs when the score becomes the goal, a weapon or a substitute for results.

**Purpose.** Naming the misuses in advance protects the honesty on which the method depends.

**What it includes.** Four rules. Do not link individual bonuses to a maturity level. Do not publish rankings of departments. Do not assume that level 5 is better than level 3, since each level has a cost. Always show the profile beside at least one outcome, such as value delivered or incidents. The general limits of such models are discussed in [Section 21.1 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch21-measuring-enterprise-architecture.md#sec-ea-maturity).

**Why it is needed.** If a low score brings punishment, the next assessment will be high and useless. The most valuable sentence in an assessment is “we thought we did this, and we do not”. People say it only when nothing bad follows for them, and when something good follows for the problem.

**Example.** The retailer’s first questionnaire went to eleven managers and returned an average of 2.9. The enterprise AI architect then visited nine uses and asked for evidence. For evaluation, managers had claimed level 3. Of three elevated uses taken at random, none had a test set. One had a spreadsheet with ten questions, one had notes from a demonstration, and one had nothing. The level was recorded as 1. The manager responsible thanked the architect. She had asked for an evaluation role in two successive budgets, and now had a reason that others could see.

> [!WARNING]
>
> ### Common Pitfall
>
> Maturity as a competition. The enterprise announces that it will reach level 4 by the end of the year. Teams write the documents that level 4 requires, and the date is met. No use works better than before. Set targets only for capabilities that a funded use needs, and confirm the level through cases.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to run the assessment.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Self-assessment by questionnaire | A first orientation is needed within days | Cheap and quick; results are optimistic |
> | Evidence-based review by an internal team | Decisions on budget will follow | Credible and instructive; needs four to six weeks |
> | External assessment | Board, regulator or partner needs independence | Objective; costly, and context must be explained |

<a id="sec-readiness"></a>

## 3.3 Data, Platform and Skill Readiness

Maturity describes the enterprise in general. Readiness asks a narrower question: can *this* use start *now*? An enterprise of modest maturity may be ready for one use, and a mature one may be unready for the next. This section gives a short test for data, platform and skills, and for the control that often gets forgotten.

At system level, the *AI Systems Architecture Handbook* covers the feasibility test for data, constraints and assumptions in [Section 2.5](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch02-framing-the-problem-and-requirements.md#sec-constraints-feasibility). <a href="#fig-3-3">Figure 3.3</a> shows that the readiness test ends in one of four decisions, and that starting with a reduced scope is often the cheapest.



<a id="fig-3-3"></a>

![The readiness test for one use, with the cheapest next step](../../assets/diagrams/rendered/ch03-readiness.png)

*Figure 3.3: The readiness test for one use, with the cheapest next step*



<a id="sec_3_3_1"></a>

### 3.3.1 Data and Knowledge Readiness

**Definition.** Data readiness is the degree to which the data or knowledge for a use is available, good enough, current and lawful.

**Purpose.** It finds the most common reason for failure before money is spent on the rest.

**What it includes.** Five questions with a yes or no answer, each tested on a real sample. Does the content exist, and is there one authoritative version? Is its quality known for this purpose? Who owns it and keeps it current? May it be used for this purpose and by this supplier? Can access rights follow it into the AI system? The <span data-source="iso-iec-5259-series">ISO/IEC 5259 series</span> on data quality for analytics and machine learning gives a vocabulary for measures. <a href="ch17-data-and-knowledge-foundations.md#sec-data-knowledge-foundations">Chapter 17</a> covers the foundations.

**Why it is needed.** Teams tend to answer such questions from memory. A sample of fifty records or thirty documents usually changes at least one answer. For generative uses the surprise is often the second question: nobody knew that four versions of the returns policy were in circulation, because each reader had found only one.

<a id="sec_3_3_2"></a>

### 3.3.2 Platform Readiness

**Definition.** Platform readiness is the degree to which the shared environment can run the use at the required quality, scale and control.

**Purpose.** It reveals whether the team can concentrate on the use or must first build infrastructure.

**What it includes.** Access to a suitable approved model for the class of data involved. Identity and access that work for users and for agents. A place to run evaluation and keep its results. Logging that meets the tier’s requirements. Limits on cost. Integration with the systems in which the use must act. An honest estimate of the platform team’s capacity to support one more customer.

**Why it is needed.** The first use on a new platform pays for all the paths that later uses will follow. If its team has not been told, the project appears late and expensive, and the platform is blamed. Plan the first two uses as platform work as well, with money and time for it.

<a id="sec_3_3_3"></a>

### 3.3.3 Skill and Process Readiness

**Definition.** Skill readiness is the availability of the people who will design, run, supervise and use the system. Process readiness is the state of the process into which it will be placed.

**Purpose.** It checks the conditions that technical plans leave out.

**What it includes.** A named team for operation as well as for construction. Subject experts with released time, since they write and judge evaluation cases. Supervisors who understand what the system can get wrong. Users who have been involved before the training session. A process that is documented as it is performed, with its exceptions. Capacity for change in the unit concerned, which may already be absorbing two other projects.

**Why it is needed.** Experts are the scarcest resource in AI work, because their knowledge defines what is right. They are also the busiest people in their department. “We will involve the experts” is therefore not a plan. Four hours a week for ten weeks, agreed with their manager, is one.

<a id="sec_3_3_4"></a>

### 3.3.4 Control Readiness

**Definition.** Control readiness is the ability to apply the controls that the use’s risk tier requires, from the first day of operation.

**Purpose.** It avoids systems that are ready to launch and may not.

**What it includes.** The tier, confirmed on the design. The controls that exist already on the platform, and those that must be built. A person who will do the human oversight, with time and authority. An incident route that works on a Saturday. The assessments required by law or policy, scheduled early enough to change the design.

**Why it is needed.** Controls discovered at the end cause the well-known conflict between a delivery date and a reviewer. The reviewer then appears as the obstacle, although the requirement was known months before. Asking about controls in the readiness test turns the same facts into tasks.

<a id="sec_3_3_5"></a>

### 3.3.5 The Readiness Decision

**Definition.** The readiness decision is the choice to start, to start with a reduced scope, to prepare first or to stop, taken after the test.

**Purpose.** It gives every result of the test a useful consequence.

**What it includes.** The table connects typical results with the cheapest sensible step. The second row is chosen too rarely.

<a id="tbl-3-5"></a>



Table 3.5: Results of the readiness test and the decision they lead to

| Result of the test | Decision | Cheapest next step |
|:---|:---|:---|
| All four areas ready | Start | Fix the baseline and begin |
| One area weak, value clear | Start with reduced scope | Limit topics, stores or users to the part that is ready |
| Data weak, use otherwise strong | Prepare first | Fund the data work with the use’s owner as its customer |
| Several areas weak, value uncertain | Stop or wait | Record the reason and a trigger |



**Why it is needed.** A readiness test that can only approve or delay invites people to answer “ready”. Reducing the scope is usually the better exit. One product group, one language or one region is enough to learn, and it asks far less of the foundations.

**Example.** The retailer tested its order assistant for readiness. The order and stock data were ready. Knowledge was not: 140 documents described returns, delivery and refunds, and several contradicted each other. The team did not wait for all of them to be repaired. It began with order status and delivery questions, which depended mostly on data, and which made up most contacts. Customer operations consolidated the returns policies in the meantime. The first topic was now planned ten weeks earlier than before.

> [!WARNING]
>
> ### Common Pitfall
>
> Readiness for everything. The enterprise decides that all its data must be clean before AI can start, and begins a programme for the whole estate. Two years later the data is somewhat better, and no use has shown value. Clean the data that the next use needs, with that use as the measure of enough.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to fund missing foundations.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Inside the first use that needs them | One use dominates | Clear purpose; the first business case looks heavy |
> | As a shared foundation with named customers | Two or more funded uses need the same thing | Efficient; needs an owner who resists generalizing too early |
> | As a separate enterprise programme | Regulation or an acquisition demands it anyway | Complete; long, and easily detached from use |

<a id="sec-target-state-and-gap-analysis"></a>

## 3.4 Target State and Gap Analysis

An assessment is useful only if something changes afterwards. This section turns the profile into a target and the target into gaps. It then turns the gaps into a short sequence of increments that people will finish. <a href="#fig-3-4">Figure 3.4</a> shows that each capability increment is tied to a use that is waiting for it, so no wave is built for its own sake.



<a id="fig-3-4"></a>

![Capability increments tied to the uses that need them](../../assets/diagrams/rendered/ch03-increments.png)

*Figure 3.4: Capability increments tied to the uses that need them*



<a id="sec_3_4_1"></a>

### 3.4.1 Good Enough as a Target

**Definition.** A target level is the lowest level of a capability that the strategy and the risk profile require within the planning period.

**Purpose.** It directs money to the few capabilities that need to be strong, and it permits the others to stay simple.

**What it includes.** A target per capability, with the use or the obligation that justifies it. A date. Permission to stay where one is, stated openly. Consider an enterprise with a handful of focus uses. A reasonable target is three capabilities at level 4, most at level 3 and some at level 2.

**Why it is needed.** Each additional level costs more than the previous one and brings less. An enterprise with 47 AI uses does not need the audit apparatus of an international bank. Saying so protects the budget. It also makes the high targets believable, since they are visibly chosen.

<a id="sec_3_4_2"></a>

### 3.4.2 Describing Gaps

**Definition.** A gap is the difference between the evidenced level and the target level, described as something that does not happen today and should.

**Purpose.** A gap written as missing behaviour can be closed and checked. A gap written as a number cannot.

**What it includes.** The missing behaviour in one sentence. The uses that suffer from it. The likely cause: people, process, information or technology. The consequence of leaving it open. The table gives examples of better wording.

<a id="tbl-3-6"></a>



Table 3.6: Weak and useful descriptions of capability gaps

| Capability | Weak description | Useful description |
|:---|:---|:---|
| Evaluation | From level 1 to level 3 | No elevated use is measured against cases that its business owner has approved |
| Inventory | Tool missing | Supplier features become active without anybody registering them |
| Skills and change | More training | Team leaders cannot judge when to overrule a proposal |



**Why it is needed.** “Tool missing” always leads to the purchase of a tool. In the second row of the table the real cause was a contract without a notification duty, and a tool would have changed nothing. Time spent on the cause is the cheapest part of the work.

<a id="sec_3_4_3"></a>

### 3.4.3 Capability Increments

**Definition.** A capability increment is a step that raises one or more capabilities to a usable new state within a few months.

**Purpose.** It produces value and learning on the way, instead of only at the end.

**What it includes.** A result that a named use will employ on a named date. Changes in people, process, information and technology together, since one alone seldom raises a level. A test that shows the increment is in use. A limit of about four months. The concept comes from capability-based planning, described in [Section 8.4 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch08-business-capability-modelling.md#sec-capability-based-planning) and in the TOGAF guide to *Business Capability Planning*.

**Why it is needed.** Foundations have no natural end. “Improve the platform” can absorb any budget for any length of time. “The order assistant is released through the evaluation service in May” cannot. The increment gives foundation work the same discipline as a product release.

<a id="sec_3_4_4"></a>

### 3.4.4 Choosing the Order

**Definition.** Sequencing is the choice of which gap to close first, on the basis of value, dependency, risk and effort.

**Purpose.** It keeps the number of simultaneous changes within what the organization can absorb.

**What it includes.** Four questions in this order. Is there a legal or safety exposure that cannot wait? Which gap blocks the most valuable funded use? Which gap is a precondition for others? Which one can be closed quickly and shows people that something is happening? No more than three increments run at the same time. The rest are visible in a queue.

**Why it is needed.** Twelve gaps addressed together produce twelve half-finished improvements. Each one will be reported as “in progress” for a year. Closing three completely changes the experience of the teams, and it frees the same people for the next three.

<a id="sec_3_4_5"></a>

### 3.4.5 Reassessment and Drift

**Definition.** Reassessment repeats the evidence check at intervals. Drift is the silent fall of a capability after attention has moved elsewhere.

**Purpose.** It confirms progress and discovers decline.

**What it includes.** A light check each quarter on capabilities with an active increment. A full profile every year, by the same method, so that results can be compared. Events that force an early check: loss of a key person, a change of platform, a merger, an incident. A comparison of the profile with outcomes, to see whether higher levels brought better results.

**Why it is needed.** Capabilities live in people and habits, and both move on. A test set decays as products change, and an inventory decays with every supplier release. An enterprise that assesses only once keeps a photograph of its best moment and mistakes it for a mirror.

**Example.** The retailer identified ten gaps and closed them in three waves. The first wave contained the model gateway, evaluation for customer-facing uses, ownership of customer policies and notice clauses for supplier features. The notice clauses began when the first of the other three was finished, so that no more than three ran together. The first three served the order assistant, and the notice clauses reduced the legal exposure in human resources. A proposal to begin with a feature store was moved to the third wave. Only forecasting would have used it, and forecasting was working well enough. The second wave brought the AI incident route and the training for supervisors of AI output, which the agents’ copilot was waiting for. The third wave held the feature store and the yearly sample by internal audit. The data science lead disagreed in writing, and the note was kept with the decision.

> [!WARNING]
>
> ### Common Pitfall
>
> The target without a customer. A capability is raised because the model shows a higher level, and no use has asked for it. The increment is delivered, demonstrated and forgotten. Refuse any increment that cannot name the use, the person and the month in which it will first be needed.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the way to close capability gaps.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Led by uses | A few strong uses with committed owners | Always relevant; shared needs may be missed |
> | Led by foundations | Many small uses with the same need | Efficient over time; value arrives late |
> | Paired increments | Each foundation step is tied to one use | Balanced; planning takes more care |

<a id="sec-organizing-ai-capabilities"></a>

## 3.5 Organizing AI Capabilities

Every capability needs a home. AI abilities can live in a central team, in business domains, in existing functions such as data or risk, or with a supplier. The right answer differs per capability, which is why a single decision on “the AI organization” so often disappoints.

For engineering teams, the *AI Software Engineering Handbook* covers team structures, cognitive load and enabling roles in [Section 22.1](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch22-teams-skills-and-careers.md#sec-team-structures). <a href="#fig-3-5">Figure 3.5</a> shows that the hub keeps only shared services, while domains own their uses and existing functions keep their own rules.



<a id="fig-3-5"></a>

![A home for each capability: hub, domains and existing functions](../../assets/diagrams/rendered/ch03-organization.png)

*Figure 3.5: A home for each capability: hub, domains and existing functions*



<a id="sec_3_5_1"></a>

### 3.5.1 A Home for Each Capability

**Definition.** The home of a capability is the unit that owns its level, its methods and its improvement, even when many others perform the work.

**Purpose.** It removes the two usual conditions of AI capabilities: owned by nobody, or claimed by three.

**What it includes.** Three criteria. *Scarcity*: rare skills are kept together until they are common. *Context*: work that depends on business knowledge sits close to the business. *Independence*: checking is separated from building. The table shows a typical result for a mid-size enterprise.

<a id="tbl-3-7"></a>



Table 3.7: Where each capability lives

| Home | Capabilities | Reason |
|:---|:---|:---|
| AI hub | Platform, evaluation methods, inventory, patterns | Scarce and shared |
| Business domains | Uses, value, evaluation content, daily oversight | Depend on context |
| Existing functions | Data, sourcing, policy, skills, incidents | Already have process and authority |
| Independent line | Audit and review of the highest tier | Must not check its own work |



**Why it is needed.** Placing everything in the hub is tempting while the subject is new. The hub then owns results that it cannot influence, such as the savings of a department. Placing everything in the domains produces seven evaluation methods. Deciding per capability takes an hour longer and lasts for years.

<a id="sec_3_5_2"></a>

### 3.5.2 The AI Hub

**Definition.** The AI hub is a small permanent team that provides shared AI capabilities to the rest of the enterprise.

**Purpose.** It concentrates rare skills and turns repeated solutions into common ones.

**What it includes.** Platform ownership, evaluation methods and tools, patterns, the inventory and practical advice to teams. A service catalogue with response times. A product manager who treats domains as customers. A limit on building uses itself: perhaps the first two, to learn, and after that only by exception. A plan to hand over what has become ordinary.

**Why it is needed.** A hub that builds all uses becomes a queue within a year, and one that only advises loses contact with reality. The balance changes with maturity, so the mandate should be reviewed yearly. The question is simple: what does the hub still do that domains could now do themselves?

<a id="sec_3_5_3"></a>

### 3.5.3 AI in the Domains

**Definition.** Domain AI work is the part of AI activity that business domains and their product teams own: choosing uses, designing the workflow, judging quality and running the system.

**Purpose.** It keeps AI close to the decisions and the people it affects.

**What it includes.** A business owner for each use. Engineers and data scientists in the product teams of the focus capabilities. A person in each domain who connects it with the hub, with part of their time reserved. Evaluation cases written and maintained by the domain’s experts. A share of the domain’s budget for operation.

**Why it is needed.** Quality in AI is a business judgement. Whether a substitute product is acceptable, or an answer is polite enough, cannot be decided in a central team. If the domain does not own that judgement, the hub will make it silently. The domain will then complain about the system as if it were the weather.

<a id="sec_3_5_4"></a>

### 3.5.4 Skills to Build, Hire and Borrow

**Definition.** The skill plan states which AI skills the enterprise develops in its own staff, which it recruits and which it takes from outside.

**Purpose.** It aligns staffing with the capabilities that must remain in the enterprise.

**What it includes.** *Build* broadly: AI literacy, prompt and evaluation skills, supervision of AI output, product ownership. *Hire* a few: AI engineering, evaluation, AI architecture. *Borrow* with a transfer plan: specialized modelling, first platform set-up, independent testing. For every borrowed skill, the date by which an employee can do the work, or the decision that it stays outside. AI literacy has a legal side in the European Union, which <a href="ch11-ai-regulatory-landscape.md#sec-ai-regulatory-landscape">Chapter 11</a> covers.

**Why it is needed.** Job titles in AI change faster than recruitment processes. An enterprise that waits for the perfect profile loses a year in which its own analysts could have learned most of the work. Experienced employees with new AI skills are often stronger than AI specialists who do not know the business.

<a id="sec_3_5_5"></a>

### 3.5.5 Funding and Accountability of Capabilities

**Definition.** Accountability for a capability means answering for its level and its results, with a budget that matches the task.

**Purpose.** It ensures that shared abilities do not compete with projects for leftover money.

**What it includes.** A yearly budget for each shared capability, separate from project funding. One accountable person per capability. Two or three measures for each: level, use by others and an outcome. A yearly conversation in which the capability’s customers say what they would miss if it disappeared. <a href="ch04-ai-value-economics-and-funding.md#sec-ai-value-economics-funding">Chapter 4</a> covers funding models in detail.

**Why it is needed.** Shared capabilities financed by projects vanish when the project ends. The evaluation service that three assistants depend on is then maintained by one volunteer. Permanent abilities need permanent money, even when the amounts are small.

**Example.** The retailer placed four capabilities in a hub of seven people: platform, evaluation methods, inventory and patterns. Data and knowledge stayed with the data office, and sourcing stayed with procurement, which received one AI specialist. Policy went to risk. Each of the three focus domains appointed an AI lead for half of their time. After a year, commerce no longer asked the hub to review low-tier uses, and the hub used the time to support supply chain. Internal audit kept its independence and borrowed an external tester for the two high-risk systems.

> [!WARNING]
>
> ### Common Pitfall
>
> The centre of excellence as an island. A gifted central team builds impressive prototypes, presents them and wonders why no domain adopts them. Nobody in the domains asked for them or has time to run them. Give the hub a service mandate, measure it by the success of others, and let domains own the uses.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the home for scarce AI specialists.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | All in the hub | Fewer than about ten specialists | Mutual learning and consistency; distance from the business |
> | Hub with long assignments to domains | A few focus capabilities need depth | Context and craft; assignments must be protected |
> | In the domains, linked by a community | Many specialists and strong shared platform | Close to value; methods drift without a strong community |

<a id="sec-maturity-baseline"></a>

## 3.6 Worked Example — A Maturity Baseline and Its Gaps

**Context and constraints.** Five months after approving its AI strategy, the retailer planned its foundation budget for the coming 18 months. The questionnaire described in <a href="#sec-assessing-ai-maturity">Section 3.2</a> had returned a comfortable 2.9. The chief operating officer doubted it, since four of the twelve funded uses were already waiting for something. The committee gave the enterprise AI architect five weeks, with no external budget, to deliver a profile that could carry an investment decision.

**Alternatives considered.** Three ways to obtain the baseline were available.

<a id="tbl-3-8"></a>



Table 3.8: Options considered for obtaining the maturity baseline

| Option | Benefit | Reason for the decision |
|:---|:---|:---|
| Keep the questionnaire | No further effort | Rejected: the answers did not explain the waiting uses |
| Commission an external assessment | Independence and comparison with peers | Postponed: too late for the budget and too general |
| Review evidence in nine uses | Direct link to real obstacles | Chosen: affordable, and it taught the teams the method |



**Outcome.** The architect took nine uses: both high-risk ones, four elevated and three minimal. For each claimed level the architect asked for one case. The table shows the profile. The average fell from 2.9 to 1.8.

<a id="tbl-3-9"></a>



Table 3.9: Claimed and evidenced maturity, targets and first increments

| Capability | Claimed | Evidenced | Target in 18 months | First increment |
|:---|:---|:---|:---|:---|
| Strategy and portfolio | 3 | 3 | 4 | Stop rule at every quarterly review |
| Policy and risk tiers | 2 | 1 | 3 | One page of controls per tier |
| Value management | 2 | 1 | 3 | Baseline before funding |
| Sourcing | 4 | 2 | 3 | Notice clause for new AI features |
| Data and knowledge | 4 | 2 | 3 | Owners for customer policies |
| Platform | 3 | 2 | 4 | Gateway for all customer-facing uses |
| Evaluation | 3 | 1 | 4 | Owned test sets for elevated uses |
| Engineering and delivery | 3 | 3 | 3 | None |
| Skills and change | 3 | 2 | 3 | Training for supervisors of AI output |
| Inventory and classification | 3 | 3 | 3 | None |
| Monitoring and incidents | 3 | 1 | 3 | AI incident route and definitions |
| Audit and reporting | 2 | 1 | 2 | Yearly sample by internal audit |



Two rows had no increment, because their level was sufficient. Four rows had fallen by two levels: sourcing, data, evaluation and monitoring. All four explained at least one of the waiting uses. The order assistant waited for owners of customer policies and an owned test set, the product texts for a test set, the agents’ copilot for an incident route, and the call summaries from a supplier for a notice clause. <a href="#fig-3-6">Figure 3.6</a> shows that four capabilities evidenced below their claim were enough to hold back four waiting uses.



<a id="fig-3-6"></a>

![The gaps that blocked the retailer’s waiting uses](../../assets/diagrams/rendered/ch03-retailer-gaps.png)

*Figure 3.6: The gaps that blocked the retailer’s waiting uses*



**Costs and measures.** The review took the architect four weeks and each visited team about one day. The foundation budget was then set at 25% of the AI budget, as the strategy had foreseen, but its contents changed. Money for a second model platform was moved to evaluation and to policy owners. Progress was followed through the number of waiting uses, the evidenced level per capability, and the time from funding to first release. The waiting uses fell from four to one in six months. The median time to first release fell from 31 to 19 weeks.

**Failure scenario.** Eight months later the evaluation capability was reported at level 3, because every elevated use had a test set. Complaints about one internal assistant suggested something else. The architect read its test set and found 120 questions that a developer had invented in two afternoons. Real questions were longer, mixed two topics and often concerned exceptions. Several other sets had the same origin. The criterion had measured the existence of a file. The level was corrected to 2, and the description of level 3 was rewritten. It now requires at least half of the cases to come from real use, and the signature of the business owner. The correction was reported to the committee in the same meeting as the progress, which made the next reports more credible.

> [!NOTE]
>
> ### Review Checklist — AI Capability Model and Maturity
>
> - □ The AI capability map has about twelve capabilities, each stated as an outcome.
> - □ Each focus capability of the business names the AI capabilities on which it depends.
> - □ Every level can be confirmed or rejected through evidence from real cases.
> - □ Results are shown as a profile, together with at least one outcome.
> - □ No bonus or ranking depends on a maturity level.
> - □ Each use passes a readiness test for data, platform, skills and controls.
> - □ Reduced scope is considered before a use is delayed.
> - □ Each target has a justification, and some capabilities are allowed to stay simple.
> - □ At most three increments run together, each with a named first customer.
> - □ Every capability has one home, one accountable person and its own budget.

*Developed as a case:* [From 12 known uses to 47, and a strategy on one page](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/inventory-and-strategy/index.html).

<a id="sec_3_7"></a>

## 3.7 Chapter Review

<a id="sec_3_7_1"></a>

### 3.7.1 Key Takeaways

- An AI capability is an ability with an outcome and an owner, independent of products, teams and projects.
- Twelve capabilities in three groups, direct, enable and assure, are enough to see what is missing.
- Levels are useful when evidence can refute them; claimed levels are usually higher than evidenced ones.
- A profile leads to action, while an average hides the valley that blocks the next use.
- Readiness is judged per use, and a reduced scope is often the best answer to a weak area.
- Gaps are described as missing behaviour and closed in short increments with a named customer.
- Each capability has its own best home: scarce skills in a hub, judgement in the domains, checking in an independent line.

<a id="sec_3_7_2"></a>

### 3.7.2 Review Questions

1.  How does an AI capability map differ from a map of AI tools, and what does each one help to decide (<a href="#sec-enterprise-ai-capability-map">Section 3.1</a>)?
2.  Why did the evidenced level of evaluation at the retailer differ from the claimed one, and what kind of evidence revealed it (<a href="#sec-assessing-ai-maturity">Section 3.2</a>)?
3.  When is reducing the scope of a use better than preparing the foundations first (<a href="#sec-readiness">Section 3.3</a>)?
4.  How can a target level be too high, and what makes an increment better than a general improvement (<a href="#sec-target-state-and-gap-analysis">Section 3.4</a>)?
5.  In the retailer’s baseline, how did a test-set criterion come to report a level that was not real, and how was it repaired (<a href="#sec-maturity-baseline">Section 3.6</a>)?

<a id="sec_3_8"></a>

## 3.8 Further Reading

<!-- library:further-reading ch03 -->

- The Open Group. *TOGAF Series Guide: Business Capabilities*. The TOGAF Standard, 10th Edition.
- The Open Group. *TOGAF Series Guide to Business Capability Planning*. The TOGAF Standard, 10th Edition.
- The MITRE Corporation. *The MITRE AI Maturity Model and Organizational Assessment Tool Guide*.
  2023. 
- Weill, P., Woerner, S. L. and Sebastian, I. M. “Building Enterprise AI Maturity”. MIT CISR Research Briefing, Vol. XXIV, No. 12, December 2024.
- Woerner, S. L., Sebastian, I. M., Weill, P. and Káganer, E. “Grow Enterprise AI Maturity for Bottom-Line Impact”. MIT CISR Research Briefing, 2025.
- DORA. *DORA AI Capabilities Model*. Google Cloud, 2025.
- DORA. *State of AI-assisted Software Development*. Google Cloud, 2025.
- ISO/IEC 5259 series. *Artificial intelligence — Data quality for analytics and machine learning (ML)*, Parts 1 to 5. 2024 and 2025. Part 1: Overview, terminology, and examples.
- Davenport, T. H. and Mittal, N. *All-in on AI: How Smart Companies Win Big with Artificial Intelligence*. Harvard Business Review Press, 2023.
- Ross, J. W., Weill, P. and Robertson, D. C. *Enterprise Architecture as Strategy*. Harvard Business School Press, 2006.
- Forsgren, N., Humble, J. and Kim, G. *Accelerate: The Science of Lean Software and DevOps*. IT Revolution, 2018.
- Kotusev, S. *The Practice of Enterprise Architecture: A Modern Approach to Business and IT Alignment*. SK Publishing, 2nd edition, 2021.

<!-- /library -->

- Section 3.3 in the data trilogy: *Data Governance Handbook*, [Section 1.5, Maturity and Starting Points](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch01-data-governance-foundations.md#sec-maturity-and-starting).

---

← [2. AI Strategy and Ambition](ch02-ai-strategy-and-ambition.md) · [Contents](../../README.md) · [4. AI Value, Economics and Funding](ch04-ai-value-economics-and-funding.md) →
