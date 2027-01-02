← [3. AI Capability Model and Maturity](ch03-ai-capability-model-and-maturity.md) · [Contents](../../README.md) · [5. Use-Case Discovery and Intake](ch05-use-case-discovery-and-intake.md) →

<a id="sec-ai-value-economics-funding"></a>

# 4. AI Value, Economics and Funding

AI proposals arrive with impressive numbers. Hours will be saved, contacts avoided and sales increased, and the technology seems to cost a few cents per request. A year later the finance department looks for the money and does not find it. Usually nobody has lied. The hours were saved in small pieces that nobody could use. The cents ignored the people who check the output, and the pilot was measured on its best day. This chapter gives the economic tools to avoid that disappointment. It turns promises into value hypotheses with a baseline, and counts the whole cost of a use, including the human part. It builds a business case that is honest about uncertainty and releases money in stages. It compares funding models and shows how to manage consumption that varies with every conversation. The final example funds the retailer’s customer assistant, with figures that are less spectacular than the first proposal and much more useful.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Business cases for AI promise savings that finance does not believe.
> - Pilots succeed, and nobody can say what they are worth at full scale.
> - The invoice for models grows faster than anybody expected.
> - Shared AI foundations have no stable source of money.
> - Leaders ask what the enterprise has received for its AI spending so far.

> [!TIP]
>
> ### Key Takeaway
>
> Fund evidence before scale. State what should improve, for whom and from which baseline. Count cost per successful outcome with people included, and find the break-even point. Release money in stages that a bad result can stop.

<a id="sec-value-hypotheses"></a>

## 4.1 Value Hypotheses and Benefit Types

Value from AI is a prediction about the behaviour of people and processes after a change. Like any prediction, it should be written so that it can turn out to be wrong. This section shows how to state it, which kinds of benefit exist and why time saved is the most treacherous of them. <a href="#fig-4-1">Figure 4.1</a> shows that a benefit appears only when somebody decides what to do with the time or quality gained; without that decision it disappears into the day.



<a id="fig-4-1"></a>

![From an AI output to a benefit that somebody can bank](../../assets/diagrams/rendered/ch04-value-chain.png)

*Figure 4.1: From an AI output to a benefit that somebody can bank*



<a id="sec_4_1_1"></a>

### 4.1.1 Writing a Value Hypothesis

**Definition.** A value hypothesis is a testable statement about the effect of one AI use. It names the measure, the group, the expected amount and the time.

**Purpose.** It connects the system with a business result and makes later disagreement about success unnecessary.

**What it includes.** Five elements: the change in work, the measure, the baseline, the expected range and the date of the check. For example: “The assistant will answer delivery questions. Six months after release, contacts handled by staff will fall from 50,000 a month to at most 42,000”. The hypothesis also names what must not get worse, such as complaints or repeat contacts.

**Why it is needed.** “The assistant will improve customer service” cannot fail, so it teaches nothing. A statement that can fail focuses the experiment, the monitoring and the decision to continue. It also protects the team, because success is defined before opinions form.

<a id="sec_4_1_2"></a>

### 4.1.2 Kinds of Benefit

**Definition.** A benefit is an improvement that a stakeholder values. AI benefits differ in how directly they lead to money and in how certain they are.

**Purpose.** Classifying benefits prevents the addition of things that cannot be added.

**What it includes.** The table lists the usual kinds, with the evidence that finance can accept. A use may have several. The business case should rest on one or two, and mention the others without counting them.

<a id="tbl-4-1"></a>



Table 4.1: Kinds of benefit and acceptable evidence

| Kind | Example in retail | Acceptable evidence |
|:---|:---|:---|
| Avoided cost | Fewer external translators | Lower invoices or a cancelled contract |
| Released capacity | Agents spend less time per contact | Agreed use of the time, such as fewer seasonal hires |
| Additional margin | Fewer empty shelves for fresh food | Comparison of stores with and without the change |
| Better quality or speed | Product pages online two days earlier | Measured before and after |
| Reduced risk | Fewer wrong allergen statements | Frequency and cost of past cases |
| Learning | First use of a new platform | A named later use that will rely on it |



**Why it is needed.** Proposals often add avoided cost, saved time and “strategic value” into a single amount. The total impresses, and it persuades nobody who controls a budget. Two well-supported lines have more effect than seven hopeful ones.

<a id="sec_4_1_3"></a>

### 4.1.3 Baselines and Comparison

**Definition.** A baseline is the measured performance of the process before the change. A comparison shows what would have happened without the AI use.

**Purpose.** Together they allow the enterprise to attribute an improvement to its cause.

**What it includes.** At least four typical weeks of measurement before release, with seasonal effects noted. The same definitions before and after. A comparison group where possible: some stores, some agents or some product groups that change later. A staggered introduction provides such a group at no cost, because not everybody can start on the same day anyway.

**Why it is needed.** Published research shows what careful comparison can reveal. Erik Brynjolfsson, Danielle Li and Lindsey Raymond studied more than 5,000 customer support agents during a staggered introduction of an AI assistant. Productivity rose by about 15% on average. Less experienced workers gained much more than the average, and the most experienced ones gained little. An average measured without groups would have hidden the finding that matters most for training and staffing.

<a id="sec_4_1_4"></a>

### 4.1.4 From Time Saved to Value

**Definition.** Time saved is a reduction in the effort for a task. It becomes value only when the released time is used for something that the enterprise wants.

**Purpose.** The distinction corrects the most common error in AI business cases.

**What it includes.** A conversion plan with three questions. In which units does the time appear: whole shifts, or two minutes scattered over a day? Who decides how it will be used? When will the budget or the output show it? Four legitimate uses exist: fewer hours purchased, more volume with the same staff, better quality, and less pressure on people. Each one is a decision. None of them happens by itself.

**Why it is needed.** Saving four minutes a day for 3,000 employees gives 200 hours daily in a spreadsheet. In practice the minutes disappear into longer conversations and more careful e-mails. That may even be good. It is not a saving, and it should not be reported as one. If nobody has decided how to use the time, count it as zero.

<a id="sec_4_1_5"></a>

### 4.1.5 Negative Value

**Definition.** Negative value is the harm or loss that a use causes for customers, employees or other units. It includes effects that the use’s own metrics do not show.

**Purpose.** It keeps gains in one place from being paid for in another.

**What it includes.** Work moved to others, such as customers who must explain a problem twice. Errors that surface later in another department. Loss of skill in people who only approve. Lower trust after a visible mistake. Energy and environmental cost. For each focus use, two or three counter-measures are tracked beside the benefit, such as repeat contacts within seven days.

**Why it is needed.** An assistant can raise its own resolution rate by making it hard to reach a person. The chart improves, and customers leave quietly. If the counter-measure appears on the same page as the benefit, the temptation loses its reward.

**Example.** A copilot for the retailer’s service agents reduced handling time by 18%. The first report turned this into 41 full-time positions. The finance partner asked when those positions would leave the budget, and nobody knew. A second plan was agreed with the head of customer service. Part of the time would replace seasonal hiring before the winter peak, and the rest would shorten the queue on Mondays. The reported value fell by more than half. The following year, it appeared in the accounts.

> [!WARNING]
>
> ### Common Pitfall
>
> Multiplying minutes by salaries. A survey asks employees how much time they save, the answer is multiplied by headcount and cost, and the result enters the annual report. Self-reported savings are impressions. Measure the output of the process, and value released time only where a decision exists about its use.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the main evidence for the value of a use.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Before and after | Stable process and quick result needed | Simple; season and other changes can mislead |
> | Comparison group or staggered start | Many similar units, such as stores or agents | Strong evidence; some units wait longer |
> | Expert estimate with a later check | Rare events, such as avoided incidents | Possible where data is missing; must be labelled as an estimate |

<a id="sec-total-cost-ai-use-case"></a>

## 4.2 Total Cost of an AI Use Case

The price of a model call is the most visible cost of an AI use and often one of the smallest. This section describes the complete cost over the life of a use and expresses it per successful outcome. It draws attention to two parts that proposals tend to omit: human work and maintenance.

At system level, the *AI Systems Architecture Handbook* covers the cost of one task and its distribution in [Section 18.2](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch18-cost-architecture.md#sec-unit-economics-task). For engineering teams, the *AI Software Engineering Handbook* covers the complete cost of a software change made with agents in [Section 21.4](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch21-measuring-impact-and-economics.md#sec-cost-per-change). <a href="#fig-4-2">Figure 4.2</a> shows that the visible costs are the smaller part, and that failed attempts belong in the cost per successful outcome.



<a id="fig-4-2"></a>

![The visible and the hidden costs behind one successful outcome](../../assets/diagrams/rendered/ch04-cost-structure.png)

*Figure 4.2: The visible and the hidden costs behind one successful outcome*



<a id="sec_4_2_1"></a>

### 4.2.1 Cost Components

**Definition.** The total cost of an AI use is the sum of all one-time and recurring costs of obtaining its results, wherever they are booked.

**Purpose.** It makes uses comparable with each other and with solutions that need no AI.

**What it includes.** The table groups the components. The share that each one takes differs greatly between uses, so percentages from elsewhere are only a prompt to look. General principles of total cost of ownership are covered in [Section 17.4 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch17-investment-portfolio-and-value-management.md#sec-total-cost-ownership).

<a id="tbl-4-2"></a>



Table 4.2: Cost components of an AI use

| Group | Components | Often forgotten |
|:---|:---|:---|
| Build | Design, integration, first data work, tests | Time of subject experts |
| Consumption | Model calls, search, storage, network | Retries, long conversations, test traffic |
| Platform | Share of gateway, evaluation and monitoring services | Licences per user in embedded features |
| People | Oversight, corrections, knowledge maintenance | Supervisors’ time and training |
| Assurance | Assessments, audits, red-team tests | Repetition after each major change |
| Change and exit | Model replacements, retirement, data return | Parallel operation during a change |



**Why it is needed.** Costs are booked in different places: consumption in IT, corrections in the business unit, assessments in risk. Each budget looks acceptable, and nobody sees the sum. The use record should show one total, prepared once and updated yearly.

<a id="sec_4_2_2"></a>

### 4.2.2 Cost per Successful Outcome

**Definition.** Cost per successful outcome is the total recurring cost of a use divided by the number of results that met the agreed quality.

**Purpose.** It expresses economics in the unit that the business cares about, and it punishes both failure and waste.

**What it includes.** A definition of success that the business owner accepts, such as a contact resolved without a repeat within seven days. All recurring costs in the numerator, including those of failed attempts. The FinOps Foundation recommends the same measure and stresses that failed runs still count as cost. A short example: 100,000 attempts cost 20,000 euros in total, and 60,000 of them succeed. The cost is 0.20 euros per attempt and 0.33 per success.

**Why it is needed.** Cost per call rewards the wrong behaviour. A smaller model halves the cost of a call, resolves fewer cases and sends the rest to people at several euros each. Measured per successful outcome, the “saving” becomes a loss. The *Solutions Architecture Handbook* shows the design levers for one system in [Section 19.7](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch19-ai-and-machine-learning-architecture.md#sec_19_7).

<a id="sec_4_2_3"></a>

### 4.2.3 The Human Share

**Definition.** The human share is the cost of people who supervise, correct, supply and explain an AI system.

**Purpose.** It exposes the cost that decides whether many uses are worthwhile.

**What it includes.** Minutes of review per case, multiplied by volume. Handling of cases that the system passes on, which are usually harder than average. Time of experts who maintain knowledge and evaluation cases. Training and turnover. An estimate of how the share will develop: review usually falls as confidence grows, though never to zero for elevated and high-risk uses.

**Why it is needed.** Suppose that a draft saves five minutes and its review takes four. The use saves one minute, provided that reviewers find the errors. If they do not, the time was saved by giving up the control. An honest case states the review time and the error rate that remains after it.

<a id="sec_4_2_4"></a>

### 4.2.4 Maintenance and Hidden Debt

**Definition.** Maintenance is the work that keeps an AI system as good as it was on the day of release. Hidden debt is maintenance that was made necessary by early shortcuts and that nobody has recorded.

**Purpose.** It corrects the belief that an AI system is finished when it works.

**What it includes.** Model versions that suppliers withdraw. New products, policies and vocabulary. Changes in systems that provide data. Growth of evaluation sets. In 2015, D. Sculley and colleagues at Google described why machine learning systems accumulate such debt: blurred boundaries, entangled dependencies, unknown consumers of a system’s output, and changes in the external world. Their list was written about predictive models, and it applies to assistants and agents with little adjustment.

**Why it is needed.** A plan without a maintenance line creates a system without a team. As a starting assumption, budget a substantial part of the build cost for maintenance each year. After the first year, replace the assumption with measured effort. The enterprise’s own record from earlier systems is a better guide than any general percentage.

<a id="sec_4_2_5"></a>

### 4.2.5 Cost at Full Adoption

**Definition.** Cost at full adoption is the recurring cost when every intended user works with the system at the expected frequency.

**Purpose.** It reveals before the launch whether success would be affordable.

**What it includes.** Three drivers multiplied: users, frequency and consumption per interaction. The behaviour of the third driver over time, since conversations grow longer and agents take more steps than a pilot shows. Price models that change with volume, both downwards through commitments and upwards through tiers. Peak load, which in retail falls in a few weeks. A sensitivity check that doubles the consumption per interaction.

**Why it is needed.** Pilots take place with few users, short conversations and free credits. None of these conditions survives. A use that costs 300 euros a month in a pilot may cost 40,000 in production, and that may be entirely acceptable. The problem arises only if nobody has said so before the money is needed.

**Example.** A supplier offered the retailer automatic summaries of all service calls at two cents each. The use record showed a different sum. Agents needed 25 seconds to check each summary, and one person maintained the categories. The privacy assessment had to be repeated, because recordings would serve a new aim. Total cost was 19 cents per usable summary. The benefit was still higher, because writing by hand took 70 seconds. The use was approved with the higher figure, and nobody was surprised later.

> [!WARNING]
>
> ### Common Pitfall
>
> The price list as cost model. The business case multiplies tokens by the published price and calls the result “running cost”. It omits the people, the platform and the failures. Calculate one complete case by hand, from the first question to the last correction, before building any spreadsheet.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the main unit for reporting the cost of AI uses.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Cost per successful outcome | A clear result exists, such as a resolved contact | Links cost with quality; needs a definition of success |
> | Cost per active user | General tools for employees | Easy to compare with licences; says nothing about results |
> | Total cost per use | Few uses, or uses with rare results | Complete; hides changes in efficiency |

<a id="sec-business-case-under-uncertainty"></a>

## 4.3 The Business Case Under Uncertainty

An ordinary business case presents one number and defends it. For AI, that number is fiction, because quality, adoption and price are all uncertain at the time of the decision. A better case shows a range, says which assumption matters most and plans how to learn cheaply. <a href="#fig-4-3">Figure 4.3</a> shows that each stage must prove its condition before the next release of money, and that a stop returns the rest.



<a id="fig-4-3"></a>

![Money released in stages, each one bought with evidence](../../assets/diagrams/rendered/ch04-stages.png)

*Figure 4.3: Money released in stages, each one bought with evidence*



<a id="sec_4_3_1"></a>

### 4.3.1 Ranges and Main Assumptions

**Definition.** A range is a low, expected and high estimate of a value, with the conditions under which each would occur. Main assumptions are the few inputs that change the decision.

**Purpose.** It shows decision-makers the uncertainty instead of hiding it inside a point estimate.

**What it includes.** Three scenarios with consistent conditions, rather than three arbitrary percentages. A ranking of the assumptions by their effect on the result. In most AI cases, two dominate: the share of cases that the system completes, and the share of people who use it. For each main assumption: today’s best evidence and the cheapest way to improve it.

**Why it is needed.** A point estimate invites a debate about whether the number is right. It never is. A range moves the debate to a better question: what would we need to learn to be confident? The answer is usually a test that costs a few weeks and little money.

<a id="sec_4_3_2"></a>

### 4.3.2 The Break-Even Point

**Definition.** The break-even point is the value of the main assumption at which benefits equal costs.

**Purpose.** It gives everybody one number to watch.

**What it includes.** The calculation, which needs only the recurring cost, the value per successful result and the volume. Suppose that a use costs 100,000 euros a year, that each successful case is worth 2 euros, and that 200,000 cases arrive. It must succeed in 25% of them. This covers the recurring cost only; add the yearly share of the build cost to see when the investment itself is recovered. The next questions follow naturally. Has any test reached this rate? How far is the expected rate from it? What happens if the price per case doubles?

**Why it is needed.** Decision-makers rarely have the background to judge whether a success rate of 34% is good. They can judge at once whether 34% is far enough above 25%. The break-even point translates technical quality into economics. It also gives the team an unambiguous signal to stop.

<a id="sec_4_3_3"></a>

### 4.3.3 Funding in Stages

**Definition.** Staged funding releases money in portions. Each portion buys evidence that decides about the next.

**Purpose.** It limits the loss when a use fails and lets strong uses proceed without delay.

**What it includes.** Typically three stages. The table shows what each one buys. The amounts and criteria are agreed at the beginning. The decision between stages takes days, because the facts to consider are already known.

<a id="tbl-4-3"></a>



Table 4.3: Funding an AI use in stages

| Stage | Question answered | Typical share of the build budget | Stop when |
|:---|:---|:---|:---|
| Experiment | Can it work on our real cases? | 10 to 15% | Quality is far below the break-even point |
| Pilot | Do people use it, and does the process improve? | 30 to 40% | Usage or counter-measures disappoint |
| Scale | Does the effect hold for everyone? | The remainder | Cost per success exceeds the agreed limit |



**Why it is needed.** Full funding at the start creates commitment. After spending most of the money, few sponsors can say that the use should stop. With stages, a stop after the experiment is an inexpensive result and carries no shame. It also returns the unspent portion to the portfolio, which other owners will notice with interest.

<a id="sec_4_3_4"></a>

### 4.3.4 Alternatives Without AI

**Definition.** An alternative without AI is a simpler way to the same result, such as a rule, a better form or a cleaned-up process.

**Purpose.** It ensures that the case for AI is a comparison and not a celebration.

**What it includes.** At least one serious alternative, estimated by someone who does not prefer the AI option. The option to do nothing, with its real cost. Combinations, since a simpler process also makes the AI cheaper. The comparison covers maintenance and risk as well as build cost.

**Why it is needed.** Some of the best AI proposals dissolve on inspection. If customers ask where their parcel is, a proactive message may remove the question altogether. That costs less than answering it well. An enterprise that finds such solutions through its AI process has used the process correctly, even if no model is deployed.

<a id="sec_4_3_5"></a>

### 4.3.5 Presenting the Case

**Definition.** The presented case is the short document on which the funding decision rests.

**Purpose.** It lets a mixed committee decide in one session.

**What it includes.** One page with the hypothesis, the range, the break-even point, the total cost and the alternatives. It also shows the risk tier with its main controls, the stages and the owners. A sentence that begins with “We would stop if”. An appendix for the calculation. The benefits owner signs, because that person will have to deliver the result.

**Why it is needed.** Long cases are read selectively, and each reader finds a different fact. The sentence about stopping has a special effect. Committees trust a sponsor who can say when the project should end, and the sponsor who cannot has usually not thought about it.

**Example.** Merchandising proposed generated descriptions for the entire catalogue, with an expected saving of 380,000 euros a year. The review asked for a range and the main assumption, which was the share of texts usable without rewriting. A two-week experiment with 200 products found 81% for clothing and 34% for electronics. The break-even share was 55%. The enterprise funded clothing and home products, and declined electronics until its product data had improved. The saving in the approved case was 210,000 euros, and the first year delivered 195,000.

> [!WARNING]
>
> ### Common Pitfall
>
> Precision as persuasion. The case promises a return of 317% over 36 months, with a chart. All of it rests on one adoption rate that somebody estimated in a meeting. Show the assumption first, state its evidence and calculate the point at which the result becomes negative.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how much to know before funding a use.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Full case before any spending | Large irreversible commitment | Thorough; slow, and still based on guesses about quality |
> | Small experiment, then the case | Quality is the main uncertainty | Facts enter early; needs a fund and a stop rule |
> | Direct funding from a small budget | Low risk, low cost, reversible | Fast; results must still be recorded |

<a id="sec-funding-models-ai"></a>

## 4.4 Funding Models for AI

AI spending has an awkward shape. Experiments are small and often fail, products need continuous money, and shared foundations serve everybody and belong to nobody. One funding model cannot fit all three. This section assigns a suitable model to each and explains who should pay for what. <a href="#fig-4-4">Figure 4.4</a> shows that each kind of spending has its own source of money, so experiments do not compete with shared foundations.



<a id="fig-4-4"></a>

![Four kinds of AI spending with four sources of money](../../assets/diagrams/rendered/ch04-funding-models.png)

*Figure 4.4: Four kinds of AI spending with four sources of money*



<a id="sec_4_4_1"></a>

### 4.4.1 Matching Money to Purpose

**Definition.** A funding model defines where money comes from, how long it lasts, who may stop it and what it must show in return.

**Purpose.** It aligns the behaviour that money encourages with the behaviour that the work needs.

**What it includes.** The table assigns models to the kinds of AI spending. The *Enterprise Architecture Handbook* compares project, product and lean portfolio funding in general in [Section 17.5](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch17-investment-portfolio-and-value-management.md#sec-funding-models).

<a id="tbl-4-4"></a>



Table 4.4: Matching funding models to the purpose of the spending

| Spending | Suitable model | Horizon | Evidence expected |
|:---|:---|:---|:---|
| Experiments | Small central fund | Weeks | Learning, including reasons to stop |
| Focus uses | Product funding in the business domain | Yearly, adjusted quarterly | Business result against the hypothesis |
| Shared platform and evaluation | Central product budget | Two to three years | Use by domains, service level, unit cost |
| Purchased AI features | Budget of the owning function | Contract period | Active use and effect on the process |



**Why it is needed.** Project funding, applied to an assistant, ends on the day when learning begins. Product funding, applied to an experiment, keeps weak ideas alive. Most complaints about “slow” or “wasteful” AI funding turn out to be complaints about a model used for the wrong purpose.

<a id="sec_4_4_2"></a>

### 4.4.2 Funding Shared Foundations

**Definition.** Shared foundations are platforms, evaluation services, knowledge sources and skills that serve several uses.

**Purpose.** A stable source of money prevents them from being financed by the first use or by nobody.

**What it includes.** A central budget for the base service, set through the strategy. Extra funding from domains for features that only one of them needs. A target for unit cost and adoption, reviewed yearly. Visibility of what each domain consumes from the beginning, even when it does not pay. A rule that prevents domains from building parallel foundations with their own money.

**Why it is needed.** If the first use must pay for the platform, its business case fails and the platform is never built. If the platform is free without limits, demand grows without reason. A base service paid centrally, with consumption shown to each domain, avoids both and can be explained in one sentence.

<a id="sec_4_4_3"></a>

### 4.4.3 Showing or Charging Consumption

**Definition.** Showback reports to each unit what it consumes. Chargeback also transfers the cost to its budget.

**Purpose.** Both create awareness; the second also creates consequences.

**What it includes.** Showback from the first month, because it needs no accounting change. Chargeback for variable consumption when amounts become material and the unit can influence them. Fixed platform costs stay central, or are divided by a simple key that nobody disputes. Prices published in advance and stable within the year. A route for uses that serve the entire enterprise.

**Why it is needed.** Early chargeback discourages the experiments that the enterprise wants. Late chargeback surprises units that have designed wasteful processes in good faith. The transition works when a unit has seen its figures for at least two quarters and has had the chance to change them.

<a id="sec_4_4_4"></a>

### 4.4.4 The Experiment Fund

**Definition.** The experiment fund is a small, protected budget for testing AI uses before a business case exists.

**Purpose.** It pays for learning in places where nobody could yet justify an investment.

**What it includes.** A fixed amount per year and a maximum per experiment. Decisions within a week by two or three people. Conditions: a hypothesis, a stop criterion, approved data and a person from the business who takes part. A one-page result, published internally whether or not the idea worked. An expectation that a good share will stop. If every experiment succeeds, the fund is being used for safe projects.

**Why it is needed.** Without such a fund, experiments hide in other budgets and tools, where nobody learns from their failure. In the retailer’s portfolio, six uses were stopped after their tests, most of them because they missed their criteria. Their published results prevented at least two later repetitions of the same idea by other departments.

<a id="sec_4_4_5"></a>

### 4.4.5 Realizing the Benefits

**Definition.** Benefits realization is the work of turning a system’s effect into the promised business result and proving it.

**Purpose.** It closes the distance between a working system and a visible value.

**What it includes.** A benefits owner in the business, named before funding. The changes that must happen beside the system, such as staffing plans, targets or contracts. Checks after three, six and twelve months against the hypothesis. A decision after each check: extend, correct or retire. Honest reporting of value that did not appear. The general method is described in [Section 17.3 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch17-investment-portfolio-and-value-management.md#sec-value-realization).

**Why it is needed.** The delivery team celebrates the launch and moves on. If nobody changes the staffing plan, the released hours fill with other work, and the business case evaporates without any failure to point at. The most effective control is a calendar entry for the benefits owner, made on the day of the funding decision.

**Example.** The retailer financed its AI platform centrally for two years and showed each domain its consumption every month. The first report surprised the marketing team, which discovered that 70% of its cost came from a nightly job that regenerated texts nobody had changed. The team corrected it within a week, although it paid nothing for it. In the third year, variable consumption moved to the domains. By then the figures were familiar, and the change needed one short meeting.

> [!WARNING]
>
> ### Common Pitfall
>
> The innovation budget as a parking place. Uses that nobody wants to own stay in the innovation budget for years. They are too successful to stop and too unproven to adopt. Give every experiment an end date, and require that a domain takes over its cost at that date or that it ends.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who pays for shared AI services.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central budget | The platform is new and adoption is the goal | Removes barriers; consumption can grow without control |
> | Central base with charged variable cost | Several domains with material volumes | Fair and understandable; needs reliable measurement |
> | Full charge to domains | Mature market of services inside the enterprise | Strong discipline; discourages common standards and small users |

<a id="sec-finops-for-ai"></a>

## 4.5 FinOps for AI at Enterprise Level

FinOps brings finance, technology and business together to manage variable technology cost. AI extends the task. Consumption depends on the behaviour of users and agents, prices change often, and the cheapest option may damage quality. This section applies the discipline at enterprise level.

At system level, the *AI Systems Architecture Handbook* covers cost attribution, forecasts, limits and alerts in [Section 18.4](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch18-cost-architecture.md#sec-budgets-limits-alerts). <a href="#fig-4-5">Figure 4.5</a> shows that cost is seen, limited, optimized and planned per use, with quality as a condition at every step.



<a id="fig-4-5"></a>

![The FinOps cycle for AI, with quality as a condition](../../assets/diagrams/rendered/ch04-finops-cycle.png)

*Figure 4.5: The FinOps cycle for AI, with quality as a condition*



<a id="sec_4_5_1"></a>

### 4.5.1 What Is Different About AI Cost

**Definition.** AI cost management is the application of FinOps to models, tokens, specialized hardware and AI features in products.

**Purpose.** It adapts a proven discipline instead of inventing a separate one.

**What it includes.** What remains the same: cost is price multiplied by quantity, and owners, tags and forecasts still matter. What differs, according to the FinOps Foundation’s overview: new billing units such as tokens, frequent price changes, thin allocation data and scarce capacity. A far larger group of people outside IT also causes cost. Model choice also becomes a decision about cost and quality at the same time. The general FinOps practice is covered in *Cloud FinOps* by J.R. Storment and Mike Fuller.

**Why it is needed.** Cloud cost teams know how to find idle servers. They cannot know whether a cheaper model still answers well. The new element is therefore a partnership: the person who sees the cost and the person who measures quality must look at the same report.

<a id="sec_4_5_2"></a>

### 4.5.2 Visibility and Allocation

**Definition.** Visibility means knowing what is consumed, by which use and at what price. Allocation assigns that cost to an owner.

**Purpose.** It creates the basis for every later decision.

**What it includes.** One identity per use at the model gateway, so that every call can be assigned. The identifier of the AI register as the common key. Coverage of the three places where AI cost appears: provider invoices, cloud invoices, and licences with AI features. A monthly report by use, with cost per successful outcome beside total cost. A target for unassigned cost, for example below 5%.

**Why it is needed.** Tags added afterwards are never complete. If the gateway refuses calls without a use identifier, allocation is complete from the first day and costs nothing. The same identifier later serves audit, security and inventory. This is one of the cheapest design decisions in the entire field.

<a id="sec_4_5_3"></a>

### 4.5.3 Budgets, Limits and Anomalies

**Definition.** A budget is the planned consumption of a use. A limit stops or slows consumption at a set value. An anomaly is an unexpected change that somebody must look at.

**Purpose.** They keep errors and abuse from becoming large invoices.

**What it includes.** Limits per use, user and day, enforced by the platform. Different reactions: a warning for employees’ tools, a slower or simpler service for customers, a hard stop for test environments. Alerts on cost per outcome as well as on totals. Special attention to agents, which can repeat steps without a person noticing. Agreement in advance on who may raise a limit at night.

**Why it is needed.** An error in ordinary software wastes computing capacity that is often already paid for. An error in an agent buys something with every repetition. Limits also protect against attacks that aim at the bill. The *Security Architecture Handbook* treats such threats in [Section 20.1](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-threat-landscape).

<a id="sec_4_5_4"></a>

### 4.5.4 Reducing Cost Without Losing Quality

**Definition.** Optimization reduces the cost per successful outcome while the agreed quality is maintained.

**Purpose.** It frees money for further uses.

**What it includes.** The table orders the usual levers by effort. Every change passes the same evaluation as a new release, because each one can alter the answers.

<a id="tbl-4-5"></a>



Table 4.5: Levers that reduce cost without losing quality

| Lever | How it saves | What to verify |
|:---|:---|:---|
| Remove unnecessary work | No call for unchanged content or known answers | Freshness of the result |
| Shorter context | Fewer input tokens per call | Completeness and correct sources |
| Reuse of results and prompts | Cached answers or prefixes | Access rights and expiry |
| Suitable model per task | Small model for simple cases | Quality per kind of case |
| Processing in batches | Lower price without immediate answer | Deadlines |
| Commitments | Discount for guaranteed volume | Freedom to change models |



**Why it is needed.** Attention goes first to negotiation and model prices. The largest saving is often in the first row, where work is simply not needed. After that, optimization should stop when the effort costs more than it returns. A use that costs 200 euros a month deserves no project.

<a id="sec_4_5_5"></a>

### 4.5.5 Forecasts and Commitments

**Definition.** A forecast estimates future consumption and cost. A commitment promises volume to a supplier in exchange for price or capacity.

**Purpose.** It lets the enterprise plan its money without giving up its freedom to change.

**What it includes.** Forecasts built from business drivers, such as contacts, orders or active users, and not by extending last month’s line. A range that includes price changes in both directions. Quarterly comparison with reality. Commitments only for stable consumption, for periods shorter than the likely life of the model, and preferably valid across models of the supplier. Reserved capacity where a peak season makes it necessary.

**Why it is needed.** A large discount for a three-year commitment to one model looks excellent in the year of signature. By the second year a better or cheaper model may exist, and the enterprise is paying for the old one. The discount should be compared with the price of lost choice, as <a href="ch02-ai-strategy-and-ambition.md#sec-ai-strategy-and-ambition">Chapter 2</a> explained for dependence in general.

**Example.** On a Friday evening, a developer at the retailer started an automated test that called an agent, which called itself again after every timeout. The test environment had no limit. On Monday the invoice showed 11,000 euros, more than the entire test budget for the quarter. No customer was affected. The platform team introduced a daily limit for every identity and an alert when consumption triples within an hour. Two months later, the alert stopped a similar loop after 40 euros.

> [!WARNING]
>
> ### Common Pitfall
>
> Saving on tokens and paying in people. The platform team moves an assistant to a cheaper model and reports a saving of 60%. Hand-overs to staff rise by three points, and that costs four times the saving. Report cost per successful outcome, and let no cost change pass without the evaluation of a release.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to buy model capacity.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Pay per use | Volumes are new or irregular | No commitment; highest unit price and possible limits at peak |
> | Committed spend across models | Stable total volume with changing uses | Discount and flexibility; minimum payment |
> | Reserved or own capacity | Large, constant load or strict control needs | Predictable performance; risk of idle and ageing capacity |

<a id="sec-funding-assistant"></a>

## 4.6 Worked Example — Funding the Customer Service Assistant

**Context and constraints.** The order assistant was the first focus use of the retailer’s strategy. Customer service handled about 600,000 contacts a year on orders, deliveries and returns. A simple contact, the kind that an assistant could resolve, cost 3.80 euros in full. Of this, 3.10 could actually be avoided, because buildings and management would remain. The first proposal, prepared with a supplier, promised to automate 50% of contacts and to save 1.14 million euros a year. It showed one cost line, 50,000 euros for model use. The finance partner declined to bring it to the committee.

**Alternatives considered.** The team compared four options with the same method.

<a id="tbl-4-6"></a>



Table 4.6: Options considered for customer order service

| Option | Expected effect | Assessment |
|:---|:---|:---|
| Do nothing | Contacts grow with online sales | Contradicts the strategy |
| Proactive delivery messages, better order page | Removes an estimated 8% of contacts | Cheap and useful; done first in any case |
| Assistant embedded in the service suite | Answers general questions | No access to orders and stock, which most contacts need |
| Assistant on the shared platform | Resolves order questions with live data | Chosen, with staged funding |



**Outcome.** The new case counted every recurring cost. It assumed that 60% of contacts would start with the assistant.

<a id="tbl-4-7"></a>



Table 4.7: Recurring yearly cost of the customer service assistant

| Recurring cost per year                                     |       Euros |
|:------------------------------------------------------------|------------:|
| Model and search consumption, 360,000 conversations at 0.14 |      50,400 |
| Share of the AI platform                                    |      90,000 |
| Knowledge owners and evaluation cases                       |     120,000 |
| Quality samples and monitoring                              |      70,000 |
| Product team for changes and maintenance                    |     140,000 |
| **Total**                                                   | **470,400** |



Model consumption, the only cost in the first proposal, was 11% of the total. Break-even followed directly. Resolving one contact was worth 3.10 euros, so the assistant had to resolve 25% of the 600,000 contacts to cover its yearly cost. The volume was kept at 600,000, because growth in online sales was expected to replace what the messages would remove. Without that growth, break-even would be at about 27.5%. Only 360,000 contacts start with the assistant, so it must resolve 42% of its own conversations. The pilot is judged on this second rate, because a test sees only conversations. The committee saw three scenarios.

<a id="tbl-4-8"></a>



Table 4.8: Scenarios for the customer service assistant

| Scenario | Share resolved | Yearly benefit | Yearly net |
|:---------|---------------:|---------------:|-----------:|
| Low      |            20% |        372,000 |    −98,400 |
| Expected |            30% |        558,000 |     87,600 |
| High     |            45% |        837,000 |    366,600 |



The build was estimated at 450,000 euros, released in three stages. An experiment for 60,000 euros had to resolve at least 20% of a set of real, anonymized questions correctly. It used policies that nobody had prepared, so it asked only whether the approach works. A pilot on delivery questions for 190,000 asked whether it pays: 42% of real conversations, with stable complaints. The last 200,000 paid for returns, further channels, security tests and integration with the contact centre. <a href="#fig-4-6">Figure 4.6</a> shows the money spent at each stage and the evidence that released it, up to the owner’s staffing plan.



<a id="fig-4-6"></a>

![The assistant’s break-even point and what each stage had to prove](../../assets/diagrams/rendered/ch04-retailer-funding.png)

*Figure 4.6: The assistant’s break-even point and what each stage had to prove*



The committee approved the case, although its expected return was modest. Two further reasons were stated and not converted into money: customers would receive an answer at night and at weekends, and the knowledge base would also serve the agents’ copilot.

**Costs and measures.** The build took about five months and stayed within 450,000 euros. Six months after the full release the assistant resolved 34% of order contacts, or 204,000 a year at that rate. That was 57% of the conversations that it started. The yearly benefit was therefore about 632,000 euros, the net about 162,000, and the cost per resolved contact 2.31 euros. If every released hour were used, the build would be paid back in a little under three years. Repeat contacts within seven days in the assistant’s own channels served as the counter-measure and remained at the earlier level.

**Failure scenario.** Nine months after release, the finance partner compared the case with the accounts. Contacts had fallen as planned, and only about 40% of the calculated benefit had reached the budget. That was 253,000 euros against a running cost of 470,400, so in the accounts the use cost more than it returned. The head of customer service had used the free hours to answer difficult cases more carefully. That was a sensible choice, and nobody had been asked to make it openly. The case had named a system owner and a sponsor, but no benefits owner. The committee then settled the matter. Sixty percent of the released time would reduce seasonal hiring, and forty percent would shorten waiting times. Both effects were written into the staffing plan. The first brings about 379,000 euros a year. The remaining gap of about 91,000 is what the committee now pays, knowingly, for shorter waiting times. In the accounts, the 450,000 euros of build cost are not recovered either. The committee recorded this and kept the use, because shorter waiting times served the strategy. It set a condition for the next yearly review: the money returned must cover the running cost, or the scope is reduced. Since then, no use at the retailer passes the funding decision without a benefits owner and a sentence on what will happen with released time.

> [!NOTE]
>
> ### Review Checklist — AI Value, Economics and Funding
>
> - □ The value hypothesis names the measure, baseline, range, date and what must not get worse.
> - □ Released time is counted only where a decision on its use exists.
> - □ A comparison group or staggered start is used wherever possible.
> - □ Total cost includes people, platform, assurance, maintenance and exit.
> - □ Cost is reported per successful outcome, with failed attempts in the numerator.
> - □ The case shows a range, the main assumption and the break-even point.
> - □ At least one alternative without AI was compared seriously.
> - □ Funding is released in stages with stop criteria agreed at the start.
> - □ A benefits owner signed the case and has dates for the checks.
> - □ Every model call carries the identifier of its use, and every identity has a limit.

*Developed as a case:* [From 31 proposals to 12 funded uses](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/portfolio-funding/index.html).

<a id="sec_4_7"></a>

## 4.7 Chapter Review

<a id="sec_4_7_1"></a>

### 4.7.1 Key Takeaways

- A value hypothesis can fail; it names a measure, a baseline, a range, a date and a counter-measure.
- Saved time is not a benefit until somebody decides how it will be used.
- The price of model calls is often a small part of total cost; people, platform and maintenance form the rest.
- Cost per successful outcome joins cost and quality in one measure.
- The break-even point turns technical quality into a number that a committee can judge.
- Staged funding buys evidence, makes stopping cheap and limits commitment to weak ideas.
- Experiments, focus uses, shared foundations and purchased features each need their own funding model.

<a id="sec_4_7_2"></a>

### 4.7.2 Review Questions

1.  Under which conditions does a reduction in handling time become a financial benefit (Section 4.1)?
2.  Why can a cheaper model raise the cost of a use, and which measure reveals it (<a href="#sec-total-cost-ai-use-case">Section 4.2</a>)?
3.  How does the break-even point help a committee without technical knowledge to judge an AI proposal (<a href="#sec-business-case-under-uncertainty">Section 4.3</a>)?
4.  Why should shared foundations and experiments be funded differently from focus uses (Section 4.4)?
5.  In the retailer’s case, why did only part of the calculated benefit reach the accounts, and what changed afterwards (<a href="#sec-funding-assistant">Section 4.6</a>)?

<a id="sec_4_8"></a>

## 4.8 Further Reading

<!-- library:further-reading ch04 -->

- FinOps Foundation. *AI FinOps Overview: Managing AI Cost and Usage*. Updated December 2026.
- FinOps Foundation. *Managing AI Token Costs from Direct Model Provider APIs*. Updated October
  2026. 
- Storment, J.R. and Fuller, M. *Cloud FinOps*. O’Reilly Media, 2nd edition, 2023.
- Brynjolfsson, E., Li, D. and Raymond, L. R. “Generative AI at Work”. *The Quarterly Journal of Economics*, 140(2), 2025.
- Sculley, D. et al. “Hidden Technical Debt in Machine Learning Systems”. *Advances in Neural Information Processing Systems* 28, 2015.
- Agrawal, A., Gans, J. and Goldfarb, A. *Power and Prediction: The Disruptive Economics of Artificial Intelligence*. Harvard Business Review Press, 2022.
- Kaplan, R. S. and Norton, D. P. *The Balanced Scorecard: Translating Strategy into Action*. Harvard Business School Press, 1996.
- Dahlquist, J. and Knight, R. *Principles of Finance*, 2nd edition. OpenStax, 2026.

<!-- /library -->

---

← [3. AI Capability Model and Maturity](ch03-ai-capability-model-and-maturity.md) · [Contents](../../README.md) · [5. Use-Case Discovery and Intake](ch05-use-case-discovery-and-intake.md) →
