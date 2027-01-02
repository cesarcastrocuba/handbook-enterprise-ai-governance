← [1. Enterprise AI Foundations](ch01-enterprise-ai-foundations.md) · [Contents](../../README.md) · [3. AI Capability Model and Maturity](ch03-ai-capability-model-and-maturity.md) →

<a id="sec-ai-strategy-and-ambition"></a>

# 2. AI Strategy and Ambition

An AI strategy is a small set of choices about how the enterprise will use AI to win, and what it will leave alone. Many documents with that name contain something else: a survey of technology trends, a list of pilots or a promise to become “AI-first”. Such documents offend nobody, because they exclude nothing. This chapter shows how to write a strategy that decides. It starts from the business strategy and works towards the few capabilities where AI can matter most. It then makes ambition explicit, with horizons, a pace and a risk appetite that people can apply. It examines where AI produces an advantage that competitors cannot buy, and how to choose between building, buying, partnering and waiting. Finally, it turns values into guardrails that change designs. The last example puts the retailer’s whole AI strategy on one page.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The executive committee has asked for an AI strategy, or doubts the one it has.
> - Dozens of AI ideas compete, and nobody can say which ones matter most.
> - Leaders speak about AI with very different levels of ambition and fear.
> - Each team decides for itself whether to build, buy or wait for a supplier.
> - Published AI principles exist, but no design has ever changed because of them.

> [!TIP]
>
> ### Key Takeaway
>
> Choose a few business capabilities where AI should make a visible difference. State how far and how fast to go, what to source and what not to do. If the strategy does not stop any proposal, it is not finished.

<a id="sec-business-strategy-to-ai-strategy"></a>

## 2.1 From Business Strategy to AI Strategy

AI strategy has no independent goals. Its goals come from the business strategy, and its contribution is a set of choices about means. This section shows what a usable AI strategy contains, how to derive it and how to notice a broken chain. <a href="#fig-2-1">Figure 2.1</a> shows that a use is funded only after the limit and the best remedy are named, and that its measured result flows back to confirm or correct the strategy.



<a id="fig-2-1"></a>

![From a business goal to a funded use, and back through measures](../../assets/diagrams/rendered/ch02-strategy-chain.png)

*Figure 2.1: From a business goal to a funded use, and back through measures*



<a id="sec_2_1_1"></a>

### 2.1.1 What an AI Strategy Decides

**Definition.** An enterprise AI strategy is a coherent set of choices about where AI will serve the business strategy. It covers ambition, sourcing, foundations and limits.

**Purpose.** It directs money, people and attention to a few places, and it lets everybody else know that their idea must wait or fit.

**What it includes.** <span data-source="rumelt-2011-good-strategy-bad">Richard Rumelt’s</span> description of good strategy applies directly: a diagnosis, a guiding policy and coherent actions. The table translates the three parts into AI terms.

<a id="tbl-2-1"></a>



Table 2.1: The three parts of a strategy in AI terms

| Part | Question for AI | Weak answer | Usable answer |
|:---|:---|:---|:---|
| Diagnosis | What in our situation makes AI matter? | AI is transforming every industry | Order questions absorb service staff and most answers already exist in our systems |
| Guiding policy | Which approach follows from that? | We will be AI-first | Improve three capabilities deeply; accept supplier features elsewhere |
| Coherent actions | What will we do, in what order? | Launch an AI programme | Consolidate policies, build one assistant, then extend it to agents |



**Why it is needed.** The *Enterprise Architecture Handbook* explains what good strategy contains in [Section 7.1](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch07-strategy-and-business-motivation.md#sec-strategy-to-architecture), and the same test applies here. An AI strategy without a diagnosis cannot explain its own choices, so it is replaced as soon as a new executive arrives.

<a id="sec_2_1_2"></a>

### 2.1.2 Deriving AI Choices from Business Goals

**Definition.** Deriving AI choices means working from a business goal to the capabilities that hold it back. From there it goes to the decisions and tasks that AI could improve.

**Purpose.** It produces AI proposals that a business leader recognizes as an answer to a problem of their own.

**What it includes.** Four steps. Take each strategic goal and name the capabilities it depends on. Find what limits each capability today, such as slow decisions, poor predictions or repetitive writing. Ask whether a better prediction, a draft or an automated step would remove the limit. Compare AI with simpler remedies, such as a rule, a cleaner process or a better screen. Record the chain so that it can be checked later.

**Why it is needed.** The opposite direction is common and expensive. A team obtains a technology and looks for a place to apply it. It will find one, because almost any task can use some AI. Only the chain from the goal shows whether anybody should care about that task.

<a id="sec_2_1_3"></a>

### 2.1.3 Who Owns the AI Strategy

**Definition.** The owner of the AI strategy is the executive who answers for its choices and results. The authors are the people who prepare it.

**Purpose.** Ownership at the right level gives the strategy authority over budgets and over the leaders who would prefer something else.

**What it includes.** One accountable executive, chosen for influence over the affected capabilities rather than for technical knowledge. Business leaders who own the focus capabilities and co-author their part. The enterprise AI architect, who prepares options and keeps the chain consistent. Finance and risk, who confirm that the ambition is affordable and acceptable. The board, which approves the ambition and the risk appetite.

**Why it is needed.** When the technology function owns the strategy alone, the document describes platforms, and business leaders regard it as somebody else’s plan. When nobody owns it, each function writes its own. A reliable sign of real ownership is that a business leader presents the strategy and answers the hard questions.

<a id="sec_2_1_4"></a>

### 2.1.4 Horizon and Review Cadence

**Definition.** The horizon is the period that the strategy covers. The cadence is the rhythm at which its parts are reviewed.

**Purpose.** The two together keep the strategy stable enough to act on and current enough to believe.

**What it includes.** A horizon of about three years for direction. Annual review of the focus capabilities and of the sourcing posture. Quarterly review of progress and of the assumptions behind the plan. Event-driven review when an assumption fails, for example after a large price change, a new legal obligation or a failed foundation project. Each important assumption is written down with a sign that would show it to be wrong.

**Why it is needed.** Technology news arrives weekly, and each item can seem to demand a new strategy. A list of written assumptions gives a calm answer: does the news change any of them? Usually it does not. When it does, the review is short, because everyone knows which choice depends on the assumption.

<a id="sec_2_1_5"></a>

### 2.1.5 Strategy as Communication

**Definition.** Strategy as communication is the work of making the choices known, understood and usable by people who were not in the room.

**Purpose.** It allows hundreds of small decisions to follow the strategy without a review.

**What it includes.** One page that a store manager or a developer can read in five minutes. Three to five sentences that people can repeat. Examples of proposals that were refused and why. A clear statement for employees about what AI will mean for their work. A version for suppliers, who shape their offers around what they believe the enterprise wants.

**Why it is needed.** A strategy that exists only as a presentation to the board influences only the board. Managers fill the silence with their own version, and employees fill it with fears. Refused proposals teach the strategy better than approved ones, because they show where its edges are.

**Example.** The retailer’s business strategy was to compete on delivery reliability and stock availability. The first draft of its AI strategy listed 22 opportunities, sorted by technology. The chief architect asked each author to trace the proposal to one of the three strategic goals. Nine proposals could not be traced at all. Six more led to capabilities that the retailer had already decided to buy as standard services. The remaining seven clustered around order service, forecasting and product content. The focus of the strategy had emerged from the exercise rather than from a workshop vote.

> [!WARNING]
>
> ### Common Pitfall
>
> The strategy that is a list of pilots. Every function contributes its favourite, the document adds them up and nobody is disappointed until the money is divided. Start from the goals, accept that most functions will not appear on the page, and explain to them what they will receive instead.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose what form the AI strategy should take.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Separate AI strategy | AI choices are contested and need visibility | Clear debate; can drift away from the business strategy |
> | Chapter inside the business strategy | The business strategy is current and widely used | Strong link to goals; less space for sourcing and foundations |
> | Theme in the technology strategy | AI is limited to IT efficiency | Simple; business leaders will not feel bound by it |

<a id="sec-ambition-horizons-risk-appetite"></a>

## 2.2 Ambition, Horizons and Risk Appetite

Two enterprises with the same goals can choose very different levels of AI ambition, and both can be right. Ambition is a choice about how much of the business should change and how soon. It must agree with a second choice that is often left unspoken: how much risk leaders will accept on the way. <a href="#fig-2-2">Figure 2.2</a> shows that moving from one horizon to the next needs evidence, and that risk appetite sets the pace of the whole path.



<a id="fig-2-2"></a>

![Three horizons, with the evidence needed to move between them](../../assets/diagrams/rendered/ch02-horizons.png)

*Figure 2.2: Three horizons, with the evidence needed to move between them*



<a id="sec_2_2_1"></a>

### 2.2.1 Three Horizons of AI Ambition

**Definition.** The horizons of AI ambition are three degrees of change: assisting people in existing work, redesigning processes around AI, and offering products or models of business that depend on it.

**Purpose.** The horizons give leaders a common scale, so that the word “ambitious” means the same to all of them.

**What it includes.** The table describes the horizons. They are not a ladder that every enterprise must climb. A company may stay in the first one for most capabilities and choose the third for a single one.

<a id="tbl-2-2"></a>



Table 2.2: Three horizons of AI ambition

| Horizon | What changes | Typical evidence of value | Main risk |
|:---|:---|:---|:---|
| Assist | A person does the same task with help | Time and quality per task | Small benefits that never add up |
| Redesign | The process, its roles and its decisions | Cost, speed or quality of the whole process | Dependence on data and on change management |
| Reinvent | The offer to customers or the business model | Revenue, retention, new markets | Large investment before evidence exists |



**Why it is needed.** Many disagreements about AI are disagreements between horizons. One executive describes drafting e-mails, another describes a business without call centres, and both say “our AI plan”. Assigning a horizon to each focus capability makes the difference visible and allows a decision.

<a id="sec_2_2_2"></a>

### 2.2.2 Pace and Readiness

**Definition.** Pace is the speed at which the enterprise moves through its AI plans. Readiness is the state of the data, platforms, skills and controls that the next step requires.

**Purpose.** Connecting the two prevents both reckless jumps and endless preparation.

**What it includes.** Entry conditions for each horizon, written before the pressure to move begins. For redesign, for example: authoritative data for the process, a working evaluation method, an owner for the redesigned process and a tested fallback. A limited number of large changes at the same time. Room in the plan for learning from the first use before the second one starts. <a href="ch03-ai-capability-model-and-maturity.md#sec-ai-capability-model-and-maturity">Chapter 3</a> gives the method for assessing readiness.

**Why it is needed.** Foundations are easy to postpone, because each single use can find a way around them. The third workaround costs more than the foundation would have. The opposite error also exists: a two-year data programme that delivers nothing usable until its end. Tie each foundation to the use that first needs it.

<a id="sec_2_2_3"></a>

### 2.2.3 Risk Appetite for AI

**Definition.** Risk appetite for AI is the amount and type of risk that the governing body will accept in pursuit of its AI goals.

**Purpose.** It lets people take decisions without guessing what the board would tolerate.

**What it includes.** Statements for each kind of consequence, concrete enough to settle a case. The table shows the form.

<a id="tbl-2-3"></a>



Table 2.3: Risk appetite statements that help nobody and statements that settle cases

| Consequence | Statement that helps nobody | Statement that settles cases |
|:---|:---|:---|
| Harm to people | We take ethics seriously | No AI system decides alone on hiring, dismissal or access to credit |
| Wrong information to customers | We aim for high accuracy | Wrong policy answers stay below 0.5% of the daily sample per topic, or the topic goes to a person |
| Loss of confidential data | Data protection is a priority | No personal data to a model without an approved contract |
| Financial loss | We manage costs carefully | An agent may commit at most 20 euros per case and 5,000 euros a day |
| Missed opportunity | We must not fall behind | Up to 15% of the AI budget may go to experiments that can fail |



**Why it is needed.** Without an appetite, every reviewer applies a private one. The cautious reviewer refuses what the bold one accepts, and teams learn to choose their reviewer. The last row of the table matters as much as the others: a board that states only what must not go wrong has asked for inaction.

<a id="sec_2_2_4"></a>

### 2.2.4 Leading, Following and Waiting

**Definition.** Timing posture is the deliberate choice to lead, follow or wait for each capability, relative to competitors and to the maturity of the technology.

**Purpose.** It frees the enterprise from the idea that speed is always a virtue.

**What it includes.** Lead where the capability differentiates, where the enterprise has data that others lack, and where learning early produces a lasting lead. Follow where value is proven elsewhere and the capability matters. Wait where suppliers will soon include the function, where the law is about to change or where errors would be costly. Each *wait* has a trigger that ends it, such as a price, a level of quality or a legal date.

**Why it is needed.** Waiting is a legitimate strategy only when somebody is watching. Without a trigger, it cannot be told apart from neglect, and it returns to every agenda. With a trigger, the question is closed until the facts change.

<a id="sec_2_2_5"></a>

### 2.2.5 Ambition and People

**Definition.** The people dimension of ambition is the enterprise’s stated position on what AI will mean for jobs, skills and working conditions.

**Purpose.** It gives employees an honest basis for cooperation, on which most redesigns depend.

**What it includes.** A statement of intent on jobs that leaders will still defend in two years. A decision on how gains will be used: lower cost, more volume, better service or shorter queues. Commitments on training and on involvement of employee representatives, and respect for applicable consultation duties. Limits on monitoring employees through AI. <a href="ch08-workforce-skills-and-change.md#sec-workforce-skills-change">Chapter 8</a> develops the subject.

**Why it is needed.** People who expect to train their own replacement have good reasons to withhold what they know. The knowledge of experienced staff is exactly what good evaluation sets and sound process redesign need. A vague promise that “nobody will be affected” is worse than silence, because the first reorganization disproves it.

**Example.** The retailer’s board discussed ambition per capability instead of in general. Customer order service was set at *redesign*, demand forecasting at *redesign*, and product content at *assist* in the first year. No capability was set at *reinvent*. The board asked for one yearly option paper on that horizon, so that the choice stayed deliberate. It also agreed five appetite statements. The second one, on wrong answers to customers, was used eleven times in the first year to settle release discussions.

> [!WARNING]
>
> ### Common Pitfall
>
> Ambition set by comparison. A competitor announces that hundreds of agents are at work, and the ambition is raised in the next meeting. Announcements describe intentions, and sometimes only budgets. Ask which customer or cost result the competitor has shown, and adjust the ambition only if the diagnosis has changed.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to set the level of ambition.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One level for the whole enterprise | A crisis or a small, uniform business | Easy to communicate; too much for some areas, too little for others |
> | Level per capability | Capabilities differ in value and readiness | Focused; needs a capability map and more explanation |
> | Level per use case | Early exploration without a clear focus | Flexible; the sum may not form a strategy |

<a id="sec-where-ai-creates-advantage"></a>

## 2.3 Where AI Creates Advantage

General-purpose models are available to everyone, including competitors. Using one well is worthwhile, but it is rarely an advantage for long. This section looks at what remains scarce when the model is not: proprietary data, redesigned decisions, distribution, trust and the ability to learn faster than others. <a href="#fig-2-3">Figure 2.3</a> shows that the advantage lies in what competitors cannot buy, because the model itself is available to everyone.



<a id="fig-2-3"></a>

![Sources of advantage around a model that everyone can buy](../../assets/diagrams/rendered/ch02-advantage.png)

*Figure 2.3: Sources of advantage around a model that everyone can buy*



<a id="sec_2_3_1"></a>

### 2.3.1 Parity, Efficiency and Differentiation

**Definition.** Parity uses keep the enterprise level with its market. Efficiency uses lower cost or time. Differentiating uses make customers choose the enterprise, or let it do something that others cannot copy quickly.

**Purpose.** The three classes deserve different investment, sourcing and patience.

**What it includes.** The classification of capabilities that enterprise architecture already maintains, explained in [Chapter 8](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch08-business-capability-modelling.md#sec-business-capability-modelling). For AI, one more question: if a competitor bought the same tool tomorrow, what would still be ours? If the answer is nothing, the use is parity or efficiency. Both are legitimate. They call for standard products, quick payback and little customization.

**Why it is needed.** Teams tend to describe their use as strategic, because strategic uses receive money. The competitor question is a simple filter. It also protects valuable but modest uses from oversized ambitions: an invoice reader that saves two hours a day needs no vision statement.

<a id="sec_2_3_2"></a>

### 2.3.2 Cheaper Prediction and the Value of Judgement

**Definition.** <span data-source="agrawal-2018-prediction-machines-simple">Ajay Agrawal, Joshua Gans and Avi Goldfarb</span> describe AI as a fall in the cost of prediction. When prediction becomes cheap, the value of its complements rises, above all data, judgement and the ability to act.

**Purpose.** The economic view helps to find uses: look for decisions that are waiting for a better prediction.

**What it includes.** For each important decision: what is predicted, by whom, with what error, and at what cost. What the enterprise would do differently with a better prediction. Who holds the judgement about the consequences of error. Whether the decision can be acted upon in time. Generated text can be read in the same way, as a prediction of what a suitable answer would be.

**Why it is needed.** A better prediction has no value if the action does not change. A store that receives one delivery a week gains little from an hourly forecast. Before funding a model, ask the decision owner what they would do on Monday with a perfect prediction. The answer often points to a constraint that no model can remove.

<a id="sec_2_3_3"></a>

### 2.3.3 Point, Application and System Solutions

**Definition.** In <span data-source="agrawal-2022-power-prediction-disruptive">*Power and Prediction*</span>, the same authors distinguish three kinds of solution. A point solution improves an existing decision. An application solution makes a new decision possible. Both can be adopted without changing the system around them. A system solution creates value only when related decisions change too.

**Purpose.** The distinction explains why many successful pilots produce no visible business result.

**What it includes.** The table applies it to retail. Moving down the table raises both value and difficulty.

<a id="tbl-2-4"></a>



Table 2.4: Point, application and system solutions

| Kind | Example | What else must change |
|:---|:---|:---|
| Point: improve one decision | Better forecast shown to the same planner | Almost nothing |
| Application: a new decision | Daily order proposals for small stores, which had none | Little: a new tool and simple exception rules |
| System: changed decisions together | Supplier contracts, store layout and delivery rhythm follow the forecast | Contracts, logistics, store work, incentives |



**Why it is needed.** An organization can celebrate twenty point solutions and see no movement in its results, because the surrounding system absorbs each gain. Strategy should name the one or two places where the system itself will be redesigned. It should let the point solutions pass with little ceremony.

<a id="sec_2_3_4"></a>

### 2.3.4 Data, Feedback and Learning Loops

**Definition.** A learning loop exists when the use of a system produces information that makes the system, or the enterprise, better at the task.

**Purpose.** Loops are among the few AI advantages that grow with time instead of fading.

**What it includes.** Data that arises only in the enterprise’s own operations, such as substitutions, returns and delivery failures. Feedback captured in the flow of work, such as an agent’s correction of a draft. Rights to use both for improvement. Someone who turns the feedback into better data, prompts, tests or processes. In <span data-source="iansiti-2020-competing-age-ai">*Competing in the Age of AI*</span>, Marco Iansiti and Karim Lakhani describe firms built around such loops. They argue that these firms can scale, widen their scope and learn beyond the limits of traditional operating models.

**Why it is needed.** Owning much data is not a loop. The test is whether last month’s use has made this month’s result better. In many assistants nobody reads the corrections, so the thousandth conversation is no better than the first. Closing one loop is a better investment than opening a third use.

<a id="sec_2_3_5"></a>

### 2.3.5 Trust and Distribution

**Definition.** Trust is the willingness of customers, employees and partners to let an AI system act for them. Distribution is the enterprise’s access to moments in which the system can be useful.

**Purpose.** Established enterprises often possess both, and undervalue them in their AI plans.

**What it includes.** Existing relationships, stores, accounts and contracts. A record of honest behaviour when things go wrong. The ability to complete an action, such as an order or a refund, rather than only to talk about it. New competitors may have better models, and general assistants may stand between the enterprise and its customers. The strategy should therefore say which interactions the enterprise wants to own, and under what conditions it will serve external agents.

**Why it is needed.** Customers forgive a slow answer more easily than a confident false one. Trust lost in one careless launch reduces the use of every later system. <a href="ch19-enterprise-agent-architecture.md#sec-enterprise-agent-architecture">Chapter 19</a> discusses agents that act on behalf of customers and partners.

**Example.** The retailer tested its three focus capabilities with the competitor question. Product descriptions failed it: any competitor could generate them. The use stayed in the strategy as an efficiency use, with a standard tool and a small budget. Forecasting passed, because it combined eight years of sales, substitutions and local events with control over 220 stores. The order assistant passed only in part. The conversation could be copied; the live stock view and the ability to change an order could not. The team therefore moved effort from the tone of the assistant to the actions it could complete.

> [!WARNING]
>
> ### Common Pitfall
>
> Believing that data is an advantage because there is much of it. Years of records with changing meanings, missing outcomes and unclear rights help nobody. Name the decision that the data improves, show the improvement on a sample and confirm the right to use it. Only then call it an asset.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where to concentrate the AI investment.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Differentiating capabilities | Proprietary data and power to redesign exist | Largest and most lasting value; slow and demanding |
> | High-volume efficiency | Cost pressure and repetitive work dominate | Predictable payback; competitors reach the same level |
> | Broad employee productivity | Literacy is low and work is varied | Quick start and learning; benefits are hard to prove |

<a id="sec-build-buy-partner-wait"></a>

## 2.4 Build, Buy, Partner and Wait

Sourcing used to be decided once per system. In AI, one system combines layers from different sources: a bought model, a shared platform, the enterprise’s own data and a process that it designed. This section sets the sourcing posture at strategic level. <a href="ch18-sourcing-models-and-vendors.md#sec-sourcing-models-vendors">Chapter 18</a> covers contracts, models and suppliers in detail.

At system level, the *AI Systems Architecture Handbook* covers the choice between hosted, self-hosted and edge models in [Section 4.4](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch04-model-selection-and-sourcing.md#sec-hosted-self-hosted-edge). <a href="#fig-2-4">Figure 2.4</a> shows that the lower layers are usually bought and the upper ones usually owned, with applications decided use by use.



<a id="fig-2-4"></a>

![One sourcing decision per layer](../../assets/diagrams/rendered/ch02-sourcing.png)

*Figure 2.4: One sourcing decision per layer*



<a id="sec_2_4_1"></a>

### 2.4.1 Sourcing by Layer

**Definition.** Sourcing by layer means deciding separately how to obtain infrastructure, models, platform services, applications, data and knowledge, and process design.

**Purpose.** It avoids the false choice between building everything and buying everything.

**What it includes.** A default for each layer, with reasons. The table gives a frequent starting point for an enterprise whose business is not AI.

<a id="tbl-2-5"></a>



Table 2.5: Default sourcing by layer and reasons to deviate

| Layer | Usual default | Reason to deviate |
|:---|:---|:---|
| Infrastructure | Buy | Strict residency, or very large and steady volume |
| Models | Buy or use open weights | Proprietary data gives a measurable gain |
| Platform services | Buy and integrate | Controls or portability that products do not offer |
| Applications | Buy for parity, build for focus capabilities | The bought product cannot reach the needed data or actions |
| Data and knowledge | Own | None: suppliers may process it, but ownership stays |
| Process and evaluation | Own | None: nobody else can say what a good result is |



**Why it is needed.** The last two rows are the ones that enterprises most often give away by accident. A supplier configures the process around its product and also supplies the quality report. The enterprise then depends on that supplier for the definition of success, which is a deeper dependency than any contract clause.

<a id="sec_2_4_2"></a>

### 2.4.2 When to Build

**Definition.** Building means that the enterprise designs and operates the AI application itself, usually on bought models and platforms.

**Purpose.** It keeps control and learning where they create lasting value.

**What it includes.** Conditions that should all hold: the capability differentiates, the needed data or actions are out of reach for products, and a team will exist for the life of the system. An honest estimate of operation, evaluation and change, which cost more than the first version. A yearly check whether a product has caught up. Training or fine-tuning a model is a further step, justified only by a measured gain over simpler methods.

**Why it is needed.** A first version has become easy to build, which makes building look cheap. The cost lies in what follows: model changes, new data, incidents, questions from auditors. A useful question for every build proposal is who will maintain it in the third year, by name of team.

<a id="sec_2_4_3"></a>

### 2.4.3 When to Buy

**Definition.** Buying means using an AI product, or an AI feature inside a product, that a supplier designs and operates.

**Purpose.** It gives quick access to common functions and shares their cost with other customers.

**What it includes.** Parity and efficiency uses with standard processes. A check of what the enterprise must still do itself: classification, configuration, data quality, human oversight, evaluation on its own cases. A review of the price model at full use, because prices per call or per resolved case grow with success. Exit conditions and the return of data. The Microsoft <span data-source="microsoft-2026-cloud-adoption-framework">*Cloud Adoption Framework*</span> states a similar preference in its own ecosystem: choose the option that meets the requirement with the least operational responsibility.

**Why it is needed.** Buying transfers work, not accountability. If a purchased screening tool treats applicants unfairly, the applicants, the press and the regulator will address the employer. The enterprise that buys must therefore be able to test, limit and switch off what it bought.

<a id="sec_2_4_4"></a>

### 2.4.4 When to Partner or Wait

**Definition.** Partnering means developing a capability together with a supplier, a university or another enterprise. Waiting means deciding not to act until a stated trigger occurs.

**Purpose.** Both options are useful when neither building nor buying fits today.

**What it includes.** For partnering: a capability that matters to both sides, agreed ownership of data, models and results, and a plan for the end of the partnership. For waiting: the trigger, the person who watches it, the date of the next look and the cost of delay. An interim measure for employees who need something now, since they will otherwise find it themselves.

**Why it is needed.** Partnerships without agreed ownership end in disputes about the most valuable outcome, which is usually the improved data. Waiting without an interim measure drives work into unapproved tools. Both mistakes come from treating the option as an absence of decision.

<a id="sec_2_4_5"></a>

### 2.4.5 Dependence and Freedom to Move

**Definition.** Dependence is the degree to which a supplier’s decisions determine what the enterprise can do. Freedom to move is the time and cost needed to change supplier or model.

**Purpose.** It allows the enterprise to accept dependence knowingly and in the right places.

**What it includes.** An estimate, for each focus capability, of the time needed to replace the model, the platform and the application. Limits agreed in advance, such as replacing a model within four weeks for customer-facing systems. The means to keep that promise: an interface that separates applications from models, evaluation sets owned by the enterprise, and exportable prompts, logs and indexes. One real replacement exercise each year.

**Why it is needed.** Full independence is unaffordable and seldom needed. An unmeasured dependence, on the other hand, is discovered in the week when a supplier changes its price, its terms or its model. The evaluation set is the cheapest protection: with it, a replacement takes weeks; without it, nobody knows whether the replacement works.

**Example.** The retailer decided per layer. It bought access to three models through its shared platform. It built the order assistant, because no product could use its Orders API and stock data. For forecasting it kept its own model and bought the infrastructure. Finance and workforce scheduling took the AI features of their suites. It chose to *wait* on an open shopping assistant that recommends products, with two triggers: a stock view that covers 80% of online orders, and an evaluation method for recommendations. The marketing director was to watch the triggers and report twice a year.

> [!WARNING]
>
> ### Common Pitfall
>
> Choosing the model first. Months go into comparing models, and the result is announced as the AI strategy. The model is the layer that changes fastest and is easiest to replace. Decide first which data, actions and evaluation the enterprise must own, and keep the model exchangeable.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the sourcing route for an AI application.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Buy a product or feature | Parity capability with a standard process | Fast; limited control and shared roadmap |
> | Build on shared platform | Focus capability; own data and actions matter | Control and learning; permanent team needed |
> | Partner | Shared interest and missing skills | Access to expertise; ownership must be settled early |
> | Wait with a trigger | Value unproven or product expected soon | Saves effort; needs a watcher and an interim measure |

<a id="sec-ai-principles-guardrails"></a>

## 2.5 AI Principles and Strategic Guardrails

Most enterprises have published AI principles, and most sets look alike: fairness, transparency, accountability, privacy, safety, human control. The words are right. They start to matter only when they rule something out. This section turns principles into guardrails that are strategic in the full sense: they shape which uses the enterprise will pursue.

For engineering teams, the *AI Software Engineering Handbook* covers principles that guide AI use in engineering in [Section 4.1](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-principles-ai-engineering). <a href="#fig-2-5">Figure 2.5</a> shows how a value becomes something that can be checked, and that the checks feed back into the principle.



<a id="fig-2-5"></a>

![From a value to a principle, a guardrail and a check](../../assets/diagrams/rendered/ch02-guardrails.png)

*Figure 2.5: From a value to a principle, a guardrail and a check*



<a id="sec_2_5_1"></a>

### 2.5.1 Principles that Decide

**Definition.** An AI principle states what the enterprise will hold to when it uses AI. It has a reason, and implications for design and for the choice of uses.

**Purpose.** It gives a consistent answer to many cases that nobody foresaw.

**What it includes.** Five to eight principles in the format used for architecture principles in [Chapter 6 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards): name, statement, rationale, implications. The <span data-source="oecd-2024-recommendation-council-artificial">OECD AI Principles</span>, revised in 2024, are a sound reference for content: inclusive growth, sustainable development and well-being; human rights and democratic values, including fairness and privacy; transparency and explainability; robustness, security and safety; and accountability. The enterprise adds what is specific to its business and drops what it cannot act on.

**Why it is needed.** A principle can be tested with one question: could a sensible competitor choose the opposite? “We obey the law” fails, because nobody would choose otherwise. “We tell customers when AI contributed to a decision about them, even when the law does not require it” passes. It has a cost, and it will change designs.

<a id="sec_2_5_2"></a>

### 2.5.2 Guardrails and Red Lines

**Definition.** A guardrail is a limit within which teams may decide freely. A red line is a use that the enterprise will not pursue, whatever its value.

**Purpose.** Guardrails create speed, because work inside them needs no debate. Red lines save the effort of evaluating what will never be accepted.

**What it includes.** Red lines from law, such as the prohibited practices of the <span data-source="eu-regulation-2024-1689">EU AI Act</span>, and red lines by choice. Guardrails on data, autonomy, spending, transparency and suppliers. For each one: the reason, the owner, the way to check it and the route to an exception. Red lines by choice are approved by the board, because they renounce value on purpose.

**Why it is needed.** Unspoken red lines surface at the end of a project, when a director says “we would never do that”. The team has then lost months, and the reason sounds like a whim. A short list, published early, costs one uncomfortable meeting.

<a id="sec_2_5_3"></a>

### 2.5.3 From Principle to Control

**Definition.** The path from principle to control is a traceable sequence: value, principle, guardrail, control in a system, and a check that it works.

**Purpose.** It shows that principles have effect, and it shows auditors why a control exists.

**What it includes.** The table follows three principles down the path. <a href="ch14-responsible-ai-policies-and-controls.md#sec-responsible-ai-controls">Chapter 14</a> builds the full control catalogue.

<a id="tbl-2-6"></a>



Table 2.6: From principle to guardrail, control and check

| Principle | Guardrail | Control in the system | Check |
|:---|:---|:---|:---|
| People decide about people | No automated decision on employment | A recruiter opens each file; the tool hides the score until then | Quarterly sample of files |
| Customers know | AI contact is announced and a person is reachable | Notice at the start; hand-over in every channel | Test calls each month |
| Data stays within its purpose | Only approved data classes per model | Gateway policy by data class | Automated test and log review |



**Why it is needed.** Principles without controls are declarations, and controls without principles look arbitrary and are removed at the next simplification. The traceable path protects both. It also reveals principles that have no control at all, which is the first thing an external reviewer will look for.

<a id="sec_2_5_4"></a>

### 2.5.4 Handling Conflicts Between Principles

**Definition.** A conflict between principles arises when following one of them fully would weaken another, for example privacy against the measurement of fairness.

**Purpose.** An agreed way to settle conflicts prevents the loudest function from winning every time.

**What it includes.** Recognition of the usual conflicts. Measuring bias may require sensitive data that privacy principles would exclude. Explaining a decision may expose methods that fraudsters exploit. Human review improves oversight and slows the service. For each conflict: who decides, which facts are needed, and a record of the reasoning. An ethics panel gives advice in cases that touch values rather than compliance.

**Why it is needed.** A list of principles suggests that all of them can be satisfied together. Teams discover otherwise and settle the conflict silently in code. Recorded cases are more useful than a ranking, because the right balance depends on the use. After ten cases, a pattern appears and can become a guardrail.

<a id="sec_2_5_5"></a>

### 2.5.5 Keeping Principles Alive

**Definition.** Keeping principles alive means using, testing and revising them as part of ordinary governance.

**Purpose.** It prevents the common decline from solemn launch to forgotten web page.

**What it includes.** A question about principles in the use-case record and in design reviews. A yearly count of how often each principle changed a decision. Removal or rewriting of principles that never did. Publication of the principles to customers and employees, with a way to complain when they are broken. Consequences when a leader ignores them.

**Why it is needed.** Staff judge principles by the first case in which they cost money. If the enterprise keeps a profitable but forbidden use running, the rest of the list loses its meaning on that day. If it stops one, the principles need no further campaign.

**Example.** The retailer adopted seven AI principles and four red lines. Two red lines came from the law. The other two were its own: no personalized prices, a rule that its data policy already contained, and no analysis of emotions in calls or stores. For employees at work, Article 5 of the AI Act already prohibits the second, apart from medical and safety reasons. The second one was tested within five months. A supplier of call-centre software offered a mood score for each customer at no extra cost. The operations director turned it off in one afternoon, and referred to the page instead of asking for a meeting.

> [!WARNING]
>
> ### Common Pitfall
>
> Principles as public relations. The list is written by communications, published with a photograph and never used in a review. When an incident happens, journalists compare the page with the practice. Publish a principle only when somebody can show the control behind it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to express the limits of AI use.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Principles only | Small organization with close contact between leaders and teams | Flexible; results depend on personal judgement |
> | Principles with guardrails and red lines | Many teams decide in parallel | Fast and consistent; needs maintenance and an exception route |
> | Detailed rules for each use | Strongly regulated activity | Clear for auditors; slow, and always behind new uses |

<a id="sec-strategy-one-page"></a>

## 2.6 Worked Example — An AI Strategy on One Page

**Context and constraints.** After the scoping work of <a href="ch01-enterprise-ai-foundations.md#sec-enterprise-ai-foundations">Chapter 1</a>, the retailer’s executive committee knew what AI it had. It did not know what it wanted. The business strategy covered three years. It had three goals: double online sales, serve 80% of online orders from one stock view, and cut IT cost per order by 20%. An acquisition was absorbing management attention. The chief operating officer agreed to own the AI strategy, on two conditions. It had to fit on one page, and it could not ask for more than the existing change budget in the first year.

**Alternatives considered.** The chief architect presented three directions, each with a one-page draft.

<a id="tbl-2-7"></a>



Table 2.7: Options considered for the direction of the AI strategy

| Direction | Core idea | Why it was or was not chosen |
|:---|:---|:---|
| Tools for everyone | Licences and training for all office staff | Popular and quick; no link to the three goals |
| Automate the back office | Finance, HR and purchasing first | Solid savings; those capabilities were parity and mostly in purchased suites |
| Three capabilities in depth | Order service, forecasting, product content | Direct link to the goals; required saying no to most functions |



**Outcome.** The committee chose the third direction and kept a small part of the first one, as basic literacy and one approved writing tool. The page below is the strategy as approved.

<a id="tbl-2-8"></a>



Table 2.8: The retailer’s AI strategy on one page

| Element | Content of the page |
|:---|:---|
| Diagnosis | Customers leave when orders are uncertain; staff answer the same questions; stock is in the wrong place |
| Focus | Customer order service; demand forecasting and replenishment; product content |
| Ambition | Redesign for the first two, assist for the third; no reinvention before a yearly option paper |
| Sourcing | Own data, process and evaluation; buy models; build only for the first two; supplier features elsewhere |
| Foundations | One model gateway, one policy knowledge base, one evaluation service |
| Limits | Seven principles, four red lines, five risk-appetite statements |
| Not now | Shopping assistant, store robots, AI in finance beyond the suite’s own features |
| Money | 60% focus capabilities, 25% foundations, 15% literacy and experiments |
| Measures | Order contacts solved without staff; forecast error in fresh food; hours per product launch |



The limits filled the back of the page. The five statements on risk were those of <a href="#sec_2_2_3">Section 2.2.3</a>. The four red lines were short.

<a id="tbl-2-9"></a>



Table 2.9: The four red lines and their sources

| Red line: we do not | Source |
|:---|:---|
| Manipulate people or exploit their vulnerability | Article 5 of the AI Act |
| Build face databases, or sort people by sensitive traits from biometric data | Article 5 of the AI Act |
| Set prices by person | Own choice |
| Analyse emotions in calls or stores | Own choice, and the law for employees at work |



<a href="#fig-2-6">Figure 2.6</a> shows that the one-page strategy is defined as much by what it ruled out as by the three uses it funded.



<a id="fig-2-6"></a>

![The retailer’s strategic choices and what each one ruled out](../../assets/diagrams/rendered/ch02-retailer-strategy.png)

*Figure 2.6: The retailer’s strategic choices and what each one ruled out*



The row called *Not now* caused the longest discussion and proved to be the most useful. In the following six months, 14 proposals were answered by pointing to it.

**Costs and measures.** The strategy took seven weeks: two half-day sessions of the committee, about 25 days of the chief architect and the finance partner, and 12 interviews. No consultants wrote it. Four signs of effect were followed. The share of the AI budget spent on the three focus capabilities rose from an estimated 20% to 58% within a year. The number of active pilots fell from 26 to 11. In a survey, 70% of managers could name the three capabilities. All proposals received an answer within ten working days.

**Failure scenario.** The *wait* on the shopping assistant was decided with two triggers, and then nobody looked at them. The marketing director who was to watch them had left the company. In the second year a competitor launched such an assistant, and a hurried project was proposed for the peak season. Only during its review did somebody notice that both triggers had been met four months earlier. The enterprise had lost the quiet period in which it could have built the assistant well. The launch moved to the following spring. Since then, every *wait* belongs to a role instead of a person, and the quarterly review opens with the state of all triggers.

> [!NOTE]
>
> ### Review Checklist — AI Strategy and Ambition
>
> - □ Every focus capability traces to a business goal that existed before the AI strategy.
> - □ The strategy contains a diagnosis, a guiding policy and coherent actions.
> - □ An accountable business executive owns and presents it.
> - □ Ambition is set per capability, with entry conditions for the next horizon.
> - □ Risk appetite is stated in sentences that can settle a case.
> - □ Focus uses pass the competitor question, or are funded openly as parity or efficiency.
> - □ Sourcing is decided per layer, and data, process and evaluation remain with the enterprise.
> - □ Each decision to wait has a trigger, a role that watches it and an interim measure.
> - □ Red lines and guardrails are published, with owners, checks and an exception route.
> - □ The strategy lists what will not be done, and assumptions that would change it.

*Developed as a case:* [From 12 known uses to 47, and a strategy on one page](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/inventory-and-strategy/index.html).

<a id="sec_2_7"></a>

## 2.7 Chapter Review

<a id="sec_2_7_1"></a>

### 2.7.1 Key Takeaways

- An AI strategy is derived from the business strategy; it consists of a diagnosis, a guiding policy and coherent actions.
- Ambition is set per capability on three horizons: assist, redesign and reinvent.
- Risk appetite works only when it is written in statements that can settle a case, including one about missed opportunity.
- Access to models is not an advantage; own data, redesigned decisions, learning loops, trust and the ability to act can be.
- Sourcing is decided layer by layer, and the enterprise keeps data, process design and evaluation.
- Waiting is a strategy only with a trigger, a watcher and an interim measure.
- Principles matter when they rule something out and lead to a control that somebody checks.

<a id="sec_2_7_2"></a>

### 2.7.2 Review Questions

1.  What does a chain from business goal to AI use make visible that a search for places to apply a technology hides (<a href="#sec-business-strategy-to-ai-strategy">Section 2.1</a>)?
2.  Why should a board state its appetite for missed opportunity as well as its appetite for harm (<a href="#sec-ambition-horizons-risk-appetite">Section 2.2</a>)?
3.  What separates a point solution from a system solution, and why can many successful point solutions leave business results unchanged (<a href="#sec-where-ai-creates-advantage">Section 2.3</a>)?
4.  Which layers should the enterprise keep under its own control when it buys most of its AI, and why (<a href="#sec-build-buy-partner-wait">Section 2.4</a>)?
5.  In the retailer’s strategy, what went wrong with the decision to wait on the shopping assistant, and how was the practice changed (<a href="#sec-strategy-one-page">Section 2.6</a>)?

<a id="sec_2_8"></a>

## 2.8 Further Reading

<!-- library:further-reading ch02 -->

- Rumelt, R. *Good Strategy/Bad Strategy: The Difference and Why It Matters*. Crown Business, 2011.
- Agrawal, A., Gans, J. and Goldfarb, A. *Prediction Machines: The Simple Economics of Artificial Intelligence*. Harvard Business Review Press, 2018.
- Agrawal, A., Gans, J. and Goldfarb, A. *Power and Prediction: The Disruptive Economics of Artificial Intelligence*. Harvard Business Review Press, 2022.
- Iansiti, M. and Lakhani, K. R. *Competing in the Age of AI*. Harvard Business Review Press, 2020.
- Davenport, T. H. and Mittal, N. *All-in on AI: How Smart Companies Win Big with Artificial Intelligence*. Harvard Business Review Press, 2023.
- Ross, J. W., Weill, P. and Robertson, D. C. *Enterprise Architecture as Strategy*. Harvard Business School Press, 2006.
- OECD. *Recommendation of the Council on Artificial Intelligence* (OECD AI Principles). 2019, updated 2024.
- Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act), as amended by Regulation (EU) 2026/1744 (Digital Omnibus on AI). Article 5, on prohibited practices.
- Microsoft. *Cloud Adoption Framework*: AI strategy guidance. Microsoft Learn, consulted December
  2026. 
- Object Management Group. *Business Motivation Model (BMM)*.
- Osterwalder, A. and Pigneur, Y. *Business Model Generation*. Wiley, 2010.

<!-- /library -->

---

← [1. Enterprise AI Foundations](ch01-enterprise-ai-foundations.md) · [Contents](../../README.md) · [3. AI Capability Model and Maturity](ch03-ai-capability-model-and-maturity.md) →
