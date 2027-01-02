← [5. Use-Case Discovery and Intake](ch05-use-case-discovery-and-intake.md) · [Contents](../../README.md) · [7. AI in the Business Architecture](ch07-ai-in-the-business-architecture.md) →

<a id="sec-portfolio-prioritization-roadmap"></a>

# 6. Portfolio Prioritization and Roadmap

An enterprise with twelve good AI uses has a new problem. All of them passed their tests, all of them have sponsors, and most of them need the same six people. Started together, they compete for data owners, for the evaluation service and for the attention of the business. After a year, all twelve are at 70%. This chapter treats AI uses as a portfolio, in which the order and the combination matter as much as the individual quality. It scores uses in a way that supports a discussion instead of replacing it. It balances quick returns with bolder steps, and defines gates at which a decision is really taken. It makes dependencies on shared foundations and scarce people visible. It also gives equal space to a skill that few organizations practise, which is stopping. The final example turns the retailer’s thirty-one proposals into twelve funded uses and three waves.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - More AI uses are approved than teams can deliver.
> - Priorities change with the last person who spoke to the chief executive.
> - Pilots accumulate, and few reach all of their intended users.
> - Several uses wait for the same platform, data source or expert.
> - Nobody can remember when an AI project was last stopped.

> [!TIP]
>
> ### Key Takeaway
>
> Decide on the combination, not only on each use. Score to expose assumptions, limit how many uses run at the same time, and sequence them by their shared dependencies. At each gate take a real decision, and move money from stopped uses to strong ones within the quarter.

<a id="sec-scoring-value-feasibility-risk"></a>

## 6.1 Scoring Value, Feasibility and Risk

A score is a compact form of a conversation. Used well, it shows where people disagree and why. Used badly, it hides guesses behind a decimal point. This section uses few criteria, treats risk differently from the other two and keeps the final decision with people. <a href="#fig-6-1">Figure 6.1</a> shows that value and feasibility decide the order, while risk is a condition that must be met rather than a score to trade.



<a id="fig-6-1"></a>

![Value and feasibility rank a use, and risk sets its conditions](../../assets/diagrams/rendered/ch06-scoring.png)

*Figure 6.1: Value and feasibility rank a use, and risk sets its conditions*



<a id="sec_6_1_1"></a>

### 6.1.1 What a Score Is For

**Definition.** A portfolio score is a structured estimate of how attractive a use is, compared with the other uses in the same list.

**Purpose.** It makes the reasons for an order visible, so that they can be questioned and improved.

**What it includes.** Two main dimensions, value and feasibility, each with three questions and a scale from 1 to 5. A described anchor for every level, since “4” must mean the same to finance and to marketing. A confidence mark that states whether a value rests on measurement, on a comparison or on opinion. Scoring by two people from different functions, who then discuss any difference of two points or more.

**Why it is needed.** The difference between the two scorers carries most of the information. If the business gives a use a 5 for value and finance gives a 2, one of them knows something that the other does not. An average of 3.5 would bury this discovery. General methods of prioritization are compared in [Section 17.2 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch17-investment-portfolio-and-value-management.md#sec-prioritization).

<a id="sec_6_1_2"></a>

### 6.1.2 Value and the Cost of Delay

**Definition.** Value is the expected yearly net benefit of a use, together with its contribution to the strategy. The cost of delay is the benefit lost for each month in which the use is not available.

**Purpose.** Value says which uses matter, and the cost of delay says which ones matter now.

**What it includes.** The net benefit from the business case, as a range (<a href="ch04-ai-value-economics-and-funding.md#sec-ai-value-economics-funding">Chapter 4</a>). The link to a focus capability. What others can build on the result. For the cost of delay: benefits that end on a date, seasonal windows, and contracts that expire. Donald Reinertsen advises that if an organization quantifies only one thing, it should quantify this cost. When two uses have a similar cost of delay, the shorter one goes first. Its benefit starts while the longer one is still being built. The table gives anchors for the three questions on value.

<a id="tbl-6-1"></a>



Table 6.1: Scoring anchors for value

| Question | Score 1 | Score 3 | Score 5 |
|:---|:---|:---|:---|
| How large is the yearly net benefit? | Covers its cost at best | Clear in the expected case | Clear even in the low case |
| Does it serve the strategy? | No link | Supports a focus capability | Changes a focus capability |
| What does a delay cost? | Nothing noticeable | A steady monthly loss | A date or season is lost |



**Why it is needed.** Rankings by total value favour large and slow projects. A use worth 160,000 euros a year that needs two months may deserve to precede one worth 400,000 that needs a year. In retail, a date often dominates everything else. An assistant that is ready in January has missed the busiest weeks of the year.

<a id="sec_6_1_3"></a>

### 6.1.3 Feasibility with Evidence

**Definition.** Feasibility is the likelihood that the use can be delivered and adopted with the means that the enterprise has or can obtain in time.

**Purpose.** It separates uses that are difficult from uses that are merely new to the scorer.

**What it includes.** Three questions with typical evidence, shown in the table. The first question can be answered only by an experiment. The readiness test of <a href="ch03-ai-capability-model-and-maturity.md#sec-ai-capability-model-and-maturity">Chapter 3</a> supplies the second, and the third comes from the people who will use the system.

<a id="tbl-6-2"></a>



Table 6.2: Scoring anchors for feasibility

| Question | Score 1 | Score 3 | Score 5 |
|:---|:---|:---|:---|
| Is quality sufficient on real cases? | Not tested | Near the criterion | Clearly above it |
| Are data, platform and skills ready? | Two or more missing | One missing, with a plan | All available |
| Will the process and the people change? | Nobody asked | Owner agrees in principle | Changes planned with the staff |



**Why it is needed.** Feasibility is usually estimated by technical staff, who judge the technology. The process change remains unmentioned, and it stops more AI uses than technology does. A use with a score of 5 for quality and 1 for change is an excellent demonstration without a future.

<a id="sec_6_1_4"></a>

### 6.1.4 Risk as a Condition

**Definition.** Risk enters the portfolio as a set of conditions and costs that follow from the tier, and not as a number subtracted from value.

**Purpose.** It prevents a high value from compensating for an unacceptable risk.

**What it includes.** A first question about limits: is the use within the red lines and the risk appetite? If so, its tier determines controls, reviews, elapsed time and yearly assurance effort. These appear in the cost and in the feasibility. Residual risk is described in words for the decision-makers. The tier also adds a consideration for the whole portfolio, namely how many demanding uses the control functions can support at once.

**Why it is needed.** Formulas such as “value times feasibility minus risk” allow a project worth ten million to outweigh harm to applicants. No responsible board would say this aloud, and a spreadsheet says it silently. A condition is more honest. The use meets it, or it does not proceed.

<a id="sec_6_1_5"></a>

### 6.1.5 From Scores to a Decision

**Definition.** The portfolio decision selects and orders uses on the basis of scores, conditions and judgement, and records the reasons.

**Purpose.** It keeps responsibility with people while making their reasoning traceable.

**What it includes.** A sorted list as the starting point. A test of sensitivity: does the order change if the weakest assumption is wrong? Departures from the list are allowed, and each has one written sentence. Checks for the combination, which <a href="#sec-balancing-portfolio">Section 6.2</a> describes. A clear boundary between funded, next and not now. The decision fits on one page and is published together with the scores.

**Why it is needed.** Without the right to depart from the list, people manipulate scores until the list says what they want. With the right and the duty to explain, they can leave the scores honest. After a year, the departures can be examined. Some will prove wise, and a pattern among them shows which criterion is missing.

**Example.** Two uses had the same score at the retailer. The first extracted terms from supplier contracts. The second matched delivery notes from three carriers with orders. The second had half the yearly value. It took seven weeks instead of five months, and the spring garden season was four months away. The committee put it first and noted the reason in one sentence. It was running in time for the season and saved 60 hours of typing a week in April.

> [!WARNING]
>
> ### Common Pitfall
>
> Seventeen weighted criteria. The model reflects every function’s wish, results lie between 3.1 and 3.4, and the order depends on a weight that somebody changed on Thursday. Use six questions, show the disagreements and let the committee decide between uses that are close.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to rank the uses.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Simple score with discussion | Up to about thirty uses | Transparent and quick; depends on a good moderator |
> | Economic ranking by cost of delay and duration | Benefits can be expressed in money | Clear priorities; fragile where values are guesses |
> | Strategic allocation first, ranking inside each group | Uses are too different to compare | Protects long-term work; needs agreed shares |

<a id="sec-balancing-portfolio"></a>

## 6.2 Balancing the AI Portfolio

Twelve individually sensible uses can form a foolish portfolio. All may depend on one supplier, serve one department or pay back in the fifth year. This section examines the combination: its kinds of use, its concentrations, its size and the rhythm in which it is reviewed. <a href="#fig-6-2">Figure 6.2</a> shows that the portfolio is checked as a whole, for mix, concentration, parallel work and dependencies, before the quarterly decision.



<a id="fig-6-2"></a>

![Four checks on the combination of uses](../../assets/diagrams/rendered/ch06-balance.png)

*Figure 6.2: Four checks on the combination of uses*



<a id="sec_6_2_1"></a>

### 6.2.1 A Deliberate Mix

**Definition.** The mix is the distribution of money and people across kinds of AI use.

**Purpose.** It secures results for this year and options for the years that follow.

**What it includes.** Target shares set by the strategy (<a href="ch02-ai-strategy-and-ambition.md#sec-ai-strategy-and-ambition">Chapter 2</a>). Bansi Nagji and Geoff Tuff published a common pattern for innovation: about 70% for the core business, 20% for adjacent areas and 10% for transformation. The right mix varies between industries, so the pattern serves as a starting point. For AI, a mix by kind is easier to apply.

<a id="tbl-6-3"></a>



Table 6.3: The portfolio mix by kind of use

| Kind | Typical result | Share at the retailer | Warning sign |
|:---|:---|:---|:---|
| Focus uses | Change in a chosen capability | 60% | More than three capabilities |
| Shared foundations | Later uses become faster | 25% | No named first customer |
| Literacy and experiments | Learning, options | 15% | Nothing was stopped |
| Efficiency uses in functions | Lower cost in standard work | Paid by the functions | Functions build their own platforms |



**Why it is needed.** Without agreed shares, urgent work consumes the money for foundations, because foundations never have an angry customer. After two years, each new use is as slow as the first. The share protects a decision that everybody supported in calm weather.

<a id="sec_6_2_2"></a>

### 6.2.2 Concentration

**Definition.** Concentration is the dependence of several uses on the same supplier, model, data source, team or person.

**Purpose.** Making it visible shows which single failure would hurt many uses at once.

**What it includes.** A table of uses against suppliers, models, critical data sources and key people. A mark wherever more than a third of the portfolio’s value depends on one entry. A response for each mark: accept, reduce or prepare an alternative. Concentration is often reasonable, since a shared platform is concentration by design. The aim is to know it. Supplier concentration is examined further in <a href="ch18-sourcing-models-and-vendors.md#sec-sourcing-models-vendors">Chapter 18</a> and in [Section 19.3 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch19-third-party-and-ecosystem-security.md#sec-concentration-fourth-party).

**Why it is needed.** Each business case is written alone. Each says “depends on model supplier X: low risk”, and each is right for itself. Nobody has written the sentence “nine of our twelve uses stop on the same afternoon”. Only a view of the portfolio can produce it.

<a id="sec_6_2_3"></a>

### 6.2.3 Limiting Parallel Work

**Definition.** A limit on parallel work is a maximum number of uses that may be in the same stage at the same time.

**Purpose.** It shortens the time from funding to benefit by making uses wait before they start and not after.

**What it includes.** A limit for each stage, derived from the scarcest resource, such as three pilots for an evaluation team of three. A visible queue of funded uses that have not started. A rule that a new use starts when another has finished or stopped. An exception for uses that need none of the scarce resources. The number is adjusted every quarter with data on waiting times.

**Why it is needed.** Starting feels like progress and costs nothing on the day. Yet ten projects that share six people spend most of their life waiting for each other. If five are finished first, their benefits arrive months earlier, and the other five are hardly later. The unpleasant part is telling a sponsor that their approved use will start in May.

<a id="sec_6_2_4"></a>

### 6.2.4 One View for Decision-Makers

**Definition.** The portfolio view is a single page that shows all uses with their stage, value, tier, cost and state.

**Purpose.** It gives everybody the same picture and removes the need for twelve separate presentations.

**What it includes.** One line per use, with a link to its record in the inventory. The expected and the proven value beside each other. Months in the present stage. Dependencies that are late. A small number of totals: money by kind, uses by stage, median age of pilots. The data comes from the use records, because a page prepared by hand will be wrong within weeks.

**Why it is needed.** The column “months in the present stage” changes the discussion more than any other. A pilot that has been “going very well” for fourteen months is not a pilot. The figure stands there without accusing anyone, and the next question arises by itself.

<a id="sec_6_2_5"></a>

### 6.2.5 The Quarterly Review

**Definition.** The quarterly review is the meeting in which the portfolio is changed: uses are started, continued, corrected, stopped or retired.

**Purpose.** It turns strategy into a movement of money and people four times a year.

**What it includes.** A fixed order. First come the triggers of waiting topics, then stop candidates, then uses at a gate, and only then new starts. Ninety minutes, with documents distributed a week before. Decisions with an owner and a date. Release of the money from stopped uses in the same meeting. One question at the end: if we had none of this and the same budget, what would we start?

**Why it is needed.** Yearly budgets are too slow for a field that changes within months. Weekly changes exhaust the teams. A quarter is long enough to deliver something and short enough to correct an error. Beginning with stops also has a practical effect, because it creates the capacity that the last item on the agenda needs.

**Example.** The first portfolio view of the retailer contained an unpleasant fact. Eight of the twelve funded uses needed the same model supplier, and they reached it through five separate accesses under three contracts. Volume discounts were lost, and a change of terms would have required three negotiations. The committee kept the supplier. It ended the separate contracts, moved all traffic to the shared gateway and asked for a tested second model for the customer assistant. The concentration remained and became a decision.

> [!WARNING]
>
> ### Common Pitfall
>
> The portfolio as a collection. The page lists all AI activities under a common title, and its total impresses the board. Nothing is ever compared, moved or ended because of it. If the last three reviews changed no allocation, the enterprise has a catalogue and not a portfolio.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how closely AI uses are managed as their own portfolio.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Separate AI portfolio | First two years, shared foundations being built | Overview and learning; competes with other governance |
> | Marked group inside the enterprise portfolio | Portfolio management works well already | One decision process; AI questions need a specialist present |
> | Domain portfolios with an enterprise view | Mature domains with their own budgets | Close to results; concentration must be watched centrally |

<a id="sec-stage-gates"></a>

## 6.3 Stage Gates from Experiment to Scale

<a href="ch04-ai-value-economics-and-funding.md#sec-ai-value-economics-funding">Chapter 4</a> showed how money is released in stages. This section describes the moments between them. Gates have a poor reputation, because in many organizations they are ceremonies that everybody passes. A gate is useful only if one of its answers is no and if the answer arrives quickly.

At system level, the *AI Systems Architecture Handbook* covers graded quality gates in [Section 14.5](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch14-evaluation-architecture.md#sec-quality-gates-regression). <a href="#fig-6-3">Figure 6.3</a> shows that each gate can stop or repair a use as well as pass it, and that the second gate asks for measured effect and full cost.



<a id="fig-6-3"></a>

![Two gates with their evidence and their three possible answers](../../assets/diagrams/rendered/ch06-gates.png)

*Figure 6.3: Two gates with their evidence and their three possible answers*



<a id="sec_6_3_1"></a>

### 6.3.1 A Gate Is a Decision

**Definition.** A gate is a scheduled decision, based on criteria agreed in advance, on whether a use receives the resources for its next stage.

**Purpose.** It replaces gradual continuation with a conscious commitment.

**What it includes.** The questions, the evidence and the person who decides, all known when the previous stage begins. Three possible answers: proceed, repair within a fixed period, or stop. Resources that are actually committed at that moment. Robert Cooper developed the stage-gate method for new products, in which every gate ends in an explicit choice to continue or to end. The same discipline suits AI uses, with shorter stages.

**Why it is needed.** If no use has ever failed a gate, the gate measures patience. Teams learn quickly whether criteria matter. The first honest stop at a gate does more for the quality of evidence than any template, because the next teams arrive prepared.

<a id="sec_6_3_2"></a>

### 6.3.2 From Experiment to Pilot

**Definition.** The first gate decides whether a use that worked on collected cases may be used by a limited group of real people.

**Purpose.** It prevents weak quality and unclear responsibility from reaching anyone.

**What it includes.** The result of the experiment against its criterion. A confirmed business owner and benefits owner. The tier, checked again with the present design. Baselines measured. A plan for supervision during the pilot, with the names of the people who check. An agreed way back to the old process. The size, the duration and the questions of the pilot itself.

**Why it is needed.** This gate changes the nature of the risk. Until now, errors existed in a spreadsheet. Afterwards they meet a customer, an applicant or a driver. The step is small in cost, so it is often taken without a decision. Someone simply sends the link to colleagues.

<a id="sec_6_3_3"></a>

### 6.3.3 From Pilot to Scale

**Definition.** The second gate decides whether a use becomes a product for everybody for whom it was intended.

**Purpose.** It ensures that the enterprise expands results, not only software.

**What it includes.** The table compares what each gate examines. The second one deals mostly with topics that a pilot can hide: cost at full volume, support, training, and the effect on the process. Production readiness is a separate matter and belongs to the release decision of the system.

<a id="tbl-6-4"></a>



Table 6.4: The two gates from experiment to scale

| Aspect | Gate 1: experiment to pilot | Gate 2: pilot to scale |
|:---|:---|:---|
| Quality | Criterion reached on real cases | Stable for weeks with real users |
| Value | Hypothesis and baseline | Measured change against a comparison group |
| Cost | Rough cost per success | Cost at full adoption, with a limit |
| People | Named testers and supervisors | Training, support and staffing plan |
| Risk | Provisional tier checked | Controls tested, assessment complete |



**Why it is needed.** Many pilots owe their success to their conditions: volunteers, a project team that corrects data at night, and the attention of a director. At scale, all three disappear. The gate asks for evidence that the result survives without them. If it was obtained in two enthusiastic stores, test it next in two that did not volunteer.

<a id="sec_6_3_4"></a>

### 6.3.4 Evidence in Proportion to the Tier

**Definition.** Proportionate evidence means that the depth of proof at a gate grows with the risk tier and the cost of the next stage.

**Purpose.** It keeps harmless uses fast and gives demanding uses the time that they need.

**What it includes.** For minimal uses, one combined gate with a short record and a decision by the domain. For elevated uses, both gates with evaluation results and a tested hand-over to people. For high-risk uses, both gates plus the completed impact assessment, independent testing and the decision of the governance board. A rule for uses that change tier between gates. Evidence produced once and used for all purposes, including audit.

**Why it is needed.** Uniform gates produce uniform delay. A tool that suggests meeting titles then waits behind a tool that ranks applicants, and teams search for ways around the process. The time saved on 24 minimal uses pays for a serious look at the two that deserve it.

<a id="sec_6_3_5"></a>

### 6.3.5 Speed and Authority

**Definition.** Gate speed is the time between complete evidence and a decision. Gate authority is the right to commit or withdraw resources without another committee.

**Purpose.** Together they keep the gate from becoming the slowest stage of the process.

**What it includes.** One accountable person for each gate, advised by others. A maximum of five working days for the decision. Decisions between meetings when evidence is complete, because a model does not wait for the calendar. Authority up to a defined amount. A recorded reason for each answer. Tracking of the time spent waiting at gates, reported beside the time spent working.

**Why it is needed.** A gate that needs three committees has no decision-maker, only witnesses. While they coordinate, the pilot continues, its users multiply, and stopping becomes harder every week. Slow gates therefore increase the risk that they were meant to control.

**Example.** The agents’ copilot reached the second gate with excellent figures from two teams. The benefits owner asked for a third team that had not volunteered. There, handling time fell by 7% instead of 18%, because its agents dealt with difficult partner orders for which the knowledge base had no content. The gate’s answer was “repair”. Partner policies were added in six weeks, and the improvement rose to 13%. The staffing plan used the lower figure for that team, so nobody was disappointed.

> [!WARNING]
>
> ### Common Pitfall
>
> The eternal pilot. It has no failure to report and no evidence for expansion, so it continues. Users get used to it, and one day it cannot be switched off. Give every pilot an end date on which access stops unless the gate has said “proceed”. The conversation then takes place in time.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how a use moves from pilot to full scale.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | All users at once | Minimal risk, simple tool, easy to reverse | Immediate benefit; no comparison group |
> | In steps by unit or region | Many similar units, such as stores | Evidence grows with each step; two processes run in parallel |
> | By share of cases or level of autonomy | Quality differs between types of case | Follows proven quality; needs routing and clear limits |

<a id="sec-dependencies-shared-foundations"></a>

## 6.4 Dependencies on Shared Foundations

The delivery date of an AI use is often decided outside its team. It depends on a gateway, on a cleaned data source or on the only person who knows the returns policy. This section makes those dependencies visible, and uses them to order the work. A foundation and its first uses should then arrive together. <a href="#fig-6-4">Figure 6.4</a> shows that several uses depend on the same few foundations and the same scarce people, which is where the plan is really limited.



<a id="fig-6-4"></a>

![Uses, the foundations they need and the people behind them](../../assets/diagrams/rendered/ch06-dependencies.png)

*Figure 6.4: Uses, the foundations they need and the people behind them*



<a id="sec_6_4_1"></a>

### 6.4.1 Mapping Dependencies

**Definition.** A dependency map connects each use with the shared services, data, knowledge and controls without which it cannot be released.

**Purpose.** It reveals which foundation unlocks the most value and which use is blocked by something small.

**What it includes.** Uses in rows and foundations in columns, with a mark for “needed at release” and another for “needed later”. The readiness of each foundation and the date when it will be available. The number of uses and the value behind each column. The question whether a reduced scope would avoid a dependency. The first version takes an afternoon with the owners of the uses.

**Why it is needed.** Foundation teams cannot see from inside whether their next feature matters. A column with nine marks answers the question. The map also reveals the opposite case, a planned component with no mark at all. It should not be built, however elegant its design may be.

<a id="sec_6_4_2"></a>

### 6.4.2 Pairing Foundations with First Uses

**Definition.** Pairing means that each increment of a foundation is delivered together with a named use that needs it.

**Purpose.** It proves that the foundation works and prevents platforms without users.

**What it includes.** For each increment, one first use with a date and an owner. A second use, already known, to ensure that the solution is not specific to the first. Joint planning between the two teams. Only the functions that these two uses need. The table shows the pairs that the retailer chose for the first year.

<a id="tbl-6-5"></a>



Table 6.5: Foundation increments paired with their first uses

| Foundation increment | First use | Second use | What was left out |
|:---|:---|:---|:---|
| Model gateway with limits per use | Product descriptions | Order assistant | Automatic model choice |
| Policy knowledge base, delivery part | Order assistant | Agents’ copilot | Store operating manuals |
| Evaluation service with real cases | Order assistant | Product descriptions | Automatic comparison of suppliers |
| Forecast data with substitutions | Fresh-food forecast | Store order proposals | Non-food history |



**Why it is needed.** “First the platform, then the uses” delays all value and produces a platform for imagined needs. “Only the uses” produces five gateways. A pair avoids both, because the first use sets the content and the second one keeps it general.

<a id="sec_6_4_3"></a>

### 6.4.3 Reuse as a Criterion

**Definition.** Reuse is the contribution of one use to later ones, through data, components, evaluation cases, skills or approved patterns.

**Purpose.** It explains why a use of moderate value can deserve an early place.

**What it includes.** A statement in the use record: what will exist afterwards that others can use? A named second user for each claimed contribution. A small amount of extra effort for documentation and general design, funded by the foundation budget. A check after six months on whether the reuse took place. Uses that claim reuse and never deliver it lose this argument the next time.

**Why it is needed.** Reuse is easily promised, since everything could be useful to someone. The named second user turns a hope into a commitment. At the retailer, the knowledge base for the assistant also served the copilot. This halved the preparation time of the second use, and it was the reason for their order.

<a id="sec_6_4_4"></a>

### 6.4.4 Scarce People

**Definition.** Scarce people are those whose knowledge or authority several uses need at the same time.

**Purpose.** Planning their time prevents the most frequent delay that no architecture diagram shows.

**What it includes.** A list of critical roles: owners of policies and data, evaluators, privacy specialists, process experts and supervisors in the business. For each one, the days needed per use and per month. A deputy for every role that appears in more than two uses. Compensation for the unit that lends the person, because its daily work continues. A place in the roadmap, like any other resource.

**Why it is needed.** The person who knows the return policy also answers the telephone, trains new colleagues and is on holiday in August. Three AI teams have planned “input from the business” in the same week. No tool can compress this step. The knowledge must come from the person who has it.

<a id="sec_6_4_5"></a>

### 6.4.5 From Portfolio to Roadmap

**Definition.** The AI roadmap shows the sequence of uses and foundations in waves, with the outcome that each wave should reach.

**Purpose.** It communicates order and dependency without pretending to know dates years ahead.

**What it includes.** Two or three waves, of which only the first has firm dates. For each wave, the uses, the foundation increments and one result that a customer or employee will notice. The conditions for starting the next one. Expected changes in the market: Simon Wardley’s maps show how components evolve from novelty to commodity ([Section 7.4 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch07-strategy-and-business-motivation.md#sec-strategic-analysis)). A component that will soon be a standard service should be rented for a short time and not built. Formats for roadmaps are described in [Section 16.5 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmap-formats).

**Why it is needed.** A chart with exact dates for eighteen months is outdated after the next model release. It then survives as a decoration. Waves with conditions stay valid when dates move, because they describe why one thing comes before another.

**Example.** The dependency map contained a surprise. Four uses were waiting for “the platform”, and the platform team was working at full speed on automatic model selection. None of the four needed it. All four needed a limit on spending per use, which was planned for a later release. The team exchanged the two features. Within five weeks, three of the four uses could start, and automatic model selection was never requested again.

> [!WARNING]
>
> ### Common Pitfall
>
> A platform roadmap and a use roadmap that never meet. Two teams publish two charts with different time axes, and the dependencies live in e-mails. Draw both on one page, connect them with lines and discuss only the lines.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the order between foundations and uses.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Uses first, foundations extracted later | Fewer than three uses, little experience | Fast learning; later consolidation costs effort |
> | Pairs of increments and first uses | Several uses share needs | Value and foundation grow together; requires joint planning |
> | Foundation first | Legal or security conditions apply to every use | Safe start; long time without results, so keep it minimal |

<a id="sec-stopping-retiring"></a>

## 6.5 Stopping and Retiring Use Cases

Organizations have ceremonies for beginnings and none for endings. AI portfolios need endings more than most. Uncertainty is high, so many uses should stop, and systems age quickly, so many should be retired. This section describes how to notice the moment, decide on it and end a use properly.

At system level, the *AI Systems Architecture Handbook* covers the orderly retirement of a system in [Section 23.4](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch23-evolving-ai-systems.md#sec-retiring-ai-system).

<a href="#fig-6-5">Figure 6.5</a> shows that a stop signal leads to a question, not to an automatic end, and that an orderly end frees money and people for the next use.



<a id="fig-6-5"></a>

![From a stop signal to an orderly end and released capacity](../../assets/diagrams/rendered/ch06-stopping.png)

*Figure 6.5: From a stop signal to an orderly end and released capacity*



<a id="sec_6_5_1"></a>

### 6.5.1 Stop Signals

**Definition.** A stop signal is an observable condition, set in advance, that requires a decision about ending a use.

**Purpose.** It starts the discussion by rule, so that no single person has to begin it.

**What it includes.** Signals for uses in progress and in production, as in the table. A signal does not end a use automatically. It places the use on the agenda of the next review, and the owner must argue for continuation. This reverses the usual burden of proof.

<a id="tbl-6-6"></a>



Table 6.6: Stop signals in progress and in production

| Signal | In progress | In production |
|:---|:---|:---|
| Quality | Criterion missed after one repair | Below the threshold for two months |
| Value | Baseline shows a smaller problem | Benefit under half of the plan after a year |
| Cost | Cost per success above break-even | Above the agreed limit for a quarter |
| Use | Pilot group stops using it | Active users falling for three months |
| Context | Owner leaves without a successor | Supplier ends the model; law changes; better option exists |



**Why it is needed.** Everybody involved in a declining use sees the decline, and everybody has a reason to wait. The sponsor hopes, the team is loyal, and the controller is new. A signal written a year earlier has no friends and no fears.

<a id="sec_6_5_2"></a>

### 6.5.2 The Pull of Past Investment

**Definition.** Escalation of commitment is the tendency to invest more in a failing course of action because so much has already been invested.

**Purpose.** Knowing the mechanism allows an enterprise to design decisions that resist it.

**What it includes.** Barry Staw described the effect in a classic experiment in 1976. Participants who were personally responsible for an earlier decision with bad results committed more money to it afterwards than others did. Practical protection follows from this. The person who proposed the use does not decide alone on its continuation. The question concerns only future cost and future benefit. Stopping early is mentioned in the appraisal of leaders as a success. A new sponsor receives an explicit invitation to look again.

**Why it is needed.** “We have already spent 300,000 euros” is a sentence about the past. It appears in almost every discussion about a weak project, and it always argues for spending more. The useful question is a different one: knowing what we know now, would we start this today with the money that remains?

<a id="sec_6_5_3"></a>

### 6.5.3 An Orderly End for Projects

**Definition.** An orderly end closes a use in progress within weeks, protects the people involved and preserves what was learned.

**Purpose.** It lowers the human cost of stopping, so that the next stop comes earlier.

**What it includes.** A decision with a reason that refers to the agreed criterion. A conversation with the team before the announcement. An explanation to users who took part in the pilot, including what they will use instead. New tasks for team members within two weeks. The published result and the reusable parts. Removal of access, data and spending limits. Public thanks from the sponsor for a clear answer.

**Why it is needed.** Teams watch what happens to the people of the first stopped project. If they are congratulated and move to an interesting task, the next team will report bad news in time. If they are forgotten or blamed, every later report will be optimistic.

<a id="sec_6_5_4"></a>

### 6.5.4 Retiring Systems in Production

**Definition.** Retirement ends a use that has served its purpose, has been replaced or no longer meets its conditions.

**Purpose.** It removes cost, risk and maintenance that no longer buy anything.

**What it includes.** A replacement or a return to the earlier process, tested before the end. A date announced to users and to dependent systems. Records kept as long as the law or an audit requires, including evaluations and logs. Credentials, connections, indexes and scheduled jobs removed. Contracts ended in time for their notice period. The register entry changed to “retired” and not deleted. <a href="ch23-evolving-the-enterprise-ai-architecture.md#sec-evolving-ai-architecture">Chapter 23</a> returns to retirement across the entire architecture.

**Why it is needed.** An unattended AI system is worse than an unattended report. It continues to answer, with a model that has changed and knowledge that has aged. It keeps its permissions as well. The day on which nobody remembers why it exists is the day on which an attacker or an auditor finds it.

<a id="sec_6_5_5"></a>

### 6.5.5 Moving the Released Capacity

**Definition.** Reallocation moves the money and people of an ended use to another one within the same quarter.

**Purpose.** It makes stopping visibly useful for the enterprise.

**What it includes.** A named next use at the top of the queue, ready to start. A transfer of budget decided in the same meeting. An agreement with the business unit that loses its use, for instance priority for its next proposal. A yearly figure: how much capacity was released by stopping, and what did it make possible? Return of part of the money to the domain when it stops a use on its own initiative.

**Why it is needed.** If released money disappears into a general budget, stopping is a pure loss for the domain. Managers then hide weak uses to protect the funds. If a share comes back, the domain has a reason to end things early. The incentive works better than any appeal to discipline.

**Example.** The retailer’s marketing team had tested generated images for campaigns. Quality met its criterion. The limit for the time per image was missed, because each image needed legal clearance that took longer than a photograph. The project had used 40,000 euros and asked for 30,000 more. The director of marketing had proposed it and argued for the extension. By rule, the finance partner led the discussion, and asked what the next 30,000 would change about the legal review. The answer was nothing. The project ended, and half of the unspent money went to a marketing idea that customers noticed two months later.

> [!WARNING]
>
> ### Common Pitfall
>
> Stopping by starvation. Nobody decides, so the budget is reduced and the best people are moved. The use continues with two part-time employees and unchanged risk. This is the most expensive way to end something. Decide in one meeting and finish within weeks.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose what to do with a use that disappoints.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One repair with a date | The cause is known and can be corrected | Second chance with a limit; needs a real deadline |
> | Reduce to the part that works | Some cases succeed clearly | Keeps value; avoids serving cases that fail |
> | Stop or retire | The cause lies in the problem or the economics | Frees capacity; requires a good end for people and data |

<a id="sec-thirty-one-to-twelve"></a>

## 6.6 Worked Example — From Thirty-One Proposals to Twelve Funded

**Context and constraints.** <a href="ch05-use-case-discovery-and-intake.md#sec-use-case-discovery-intake">Chapter 5</a> followed the retailer’s thirty-one proposals to eighteen tests. Six uses were stopped, most of them because they missed their criteria. Twelve remained, and their sponsors all expected to begin at once. The AI budget for the year was 3.0 million euros. The strategy gave 1.8 million to focus capabilities, 750,000 to foundations and 450,000 to literacy and experiments. The seven uses in the focus capabilities had asked for 2.6 million. The evaluation service could support three uses at the same time. The winter peak allowed no changes in production from mid-November until January.

**Alternatives considered.** The committee discussed three ways to divide the money.

<a id="tbl-6-7"></a>



Table 6.7: Options considered for dividing the AI budget

| Option | Effect | Reason for the decision |
|:---|:---|:---|
| Reduce each request by 30% | Everybody starts | Rejected: every use late, none complete |
| Fund the four with the highest scores | Clear focus | Rejected: ignores dependencies and cheap uses |
| Sequence by dependency and cost of delay | Firm first wave, conditional second and third | Chosen |



**Outcome.** The six stopped uses were closed first, each with a one-page result. Their reasons were instructive, since technology alone explains only half of them.

<a id="tbl-6-8"></a>



Table 6.8: Stopped uses and the main reason for each

| Stopped use | Main reason |
|:---|:---|
| Damaged fruit in delivery photographs | Too many false alarms in poor light |
| Generated campaign images | Legal review took longer than photography |
| Forecast of sick leave by store | No better than last year’s average |
| Voice search in stores | Noise; customers preferred to ask a person |
| Automatic replies to product reviews | Quality sufficient, but no measurable effect |
| Theft patterns in till data | Alarms could not be followed up by staff |



The twelve funded uses were scored by two people each, connected with their foundations and placed in three waves. Each dimension had three questions, and the score is their average. Five uses show how scores became an order.

<a id="tbl-6-9"></a>



Table 6.9: Scores and places of the funded uses

| Use | Value | Feasibility | Wave | Reason for the place |
|:---|---:|---:|:---|:---|
| Order assistant | 4.7 | 3.3 | 1 and 2 | Highest value; delivery is ready, returns are not |
| Fresh-food forecast | 4.7 | 3.7 | 1 | Opens the way for store order proposals |
| Delivery-note matching | 2.7 | 4.7 | 1 | Seven weeks of work before the garden season |
| Contract terms | 3.7 | 3.7 | 3 | Same total, but five months of work |
| Substitution suggestions | 4.0 | 1.7 | 3 | Live stock view missing |



The highest value did not decide alone. Substitution suggestions had a high one and had to wait for their data. The table shows all three waves.

<a id="tbl-6-10"></a>



Table 6.10: The three waves of the AI roadmap

| Wave | Uses | Condition for the start |
|:---|:---|:---|
| 1, released right after the peak | Order assistant for deliveries; fresh-food forecast; product descriptions; delivery-note matching; general assistant for office staff | Gateway and evaluation service available |
| 2, from March | Agents’ copilot; order assistant for returns; store order proposals; policy search for stores; call summaries; invoice reader | Knowledge base complete; forecast error below target |
| 3, second year | Substitution suggestions; contract terms | Live stock view covers 60% of orders |



The order assistant appears in two waves and counts once. The limit of three uses in the evaluation service was respected. In the first wave, only the order assistant, the product descriptions and the general assistant needed it. The forecast and the matching of delivery notes were tested against recorded results. In the second wave, a use entered evaluation only when another had left it. Within the focus capabilities, the first year cost 1.75 million euros. The assistant received 650,000, the forecast 520,000, store order proposals 230,000, the copilot 190,000 and product descriptions 160,000. The service supplier’s call summaries were paid by customer service, and the substitution suggestions waited for the second year. Other uses outside the focus capabilities were paid by the functions that wanted them. <a href="#fig-6-6">Figure 6.6</a> shows that each wave waits for a named foundation, so the order of the waves follows the foundations rather than the wish list.



<a id="fig-6-6"></a>

![The retailer’s three waves and the foundations between them](../../assets/diagrams/rendered/ch06-retailer-waves.png)

*Figure 6.6: The retailer’s three waves and the foundations between them*



**Costs and measures.** Scoring and sequencing took three weeks and about 25 working days. The portfolio had four measures. Two concerned flow: the median time to first release and the number of uses in progress. Two concerned value: the share of money in focus capabilities, and proven against planned value. After a year, the focus share had reached 58%. Active pilots across the company had fallen from 26 to 11, because older pilots outside the list were also reviewed. The first wave was built during the peak and released in January, with one exception.

**Failure scenario.** The exception was the order assistant, which reached customers seven weeks late, although still before the date of the first plan (<a href="ch03-ai-capability-model-and-maturity.md#sec-readiness">Section 3.3</a>). The gateway was ready, the evaluation service was ready, and the dependency map had been green. The delay came from a person. Three teams had asked for the specialist who owned the delivery policies, each for “a few days”: the assistant, the copilot and the new delivery messages to customers. Together they needed 45 days in two months. The specialist had 15, and nobody had asked for a deputy. The map had shown systems and data, but no people. The retailer added a section for scarce roles to the roadmap and trained two deputies for each policy area. It also changed the order of the second wave, so that no role was needed by more than two uses at a time. The next waves had different problems, and never this one again.

> [!NOTE]
>
> ### Review Checklist — Portfolio Prioritization and Roadmap
>
> - □ Uses are scored with a few anchored questions, and disagreements are discussed.
> - □ Risk acts as a condition and as a cost, never as a number that value can outweigh.
> - □ Cost of delay and duration influence the order.
> - □ The mix of kinds follows shares set by the strategy.
> - □ Concentrations on suppliers, models, data and people are known and decided.
> - □ Each stage has a limit on parallel uses.
> - □ Gates have criteria, one decision-maker and three possible answers.
> - □ Every foundation increment has a first and a second use.
> - □ The roadmap includes the time of scarce people.
> - □ Stop signals are set in advance, and released money moves within the quarter.

*Developed as a case:* [From 31 proposals to 12 funded uses](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/portfolio-funding/index.html).

<a id="sec_6_7"></a>

## 6.7 Chapter Review

<a id="sec_6_7_1"></a>

### 6.7.1 Key Takeaways

- A score exposes assumptions and disagreements; the decision and its reasons remain with people.
- Risk belongs in the portfolio as a condition with a cost, so that value cannot compensate for harm.
- The cost of delay often changes an order that was based on total value.
- Fewer uses in parallel bring results earlier than many uses that share the same people.
- A gate without the possibility of a no is a ceremony, and a slow gate increases risk.
- Foundations grow best in small increments, each paired with a first and a second use.
- Stopping needs signals, a fair process and a visible benefit for those who stop.

<a id="sec_6_7_2"></a>

### 6.7.2 Review Questions

1.  Why should risk not be subtracted from value in a portfolio score (<a href="#sec-scoring-value-feasibility-risk">Section 6.1</a>)?
2.  How can a limit on parallel uses bring benefits earlier, although some uses start later (Section 6.2)?
3.  Which conditions of a pilot can disappear at scale, and how does the second gate test for them (<a href="#sec-stage-gates">Section 6.3</a>)?
4.  What does pairing a foundation increment with two uses prevent (<a href="#sec-dependencies-shared-foundations">Section 6.4</a>)?
5.  In the retailer’s case, which dependency was missing from the map, and how did the roadmap change (<a href="#sec-thirty-one-to-twelve">Section 6.6</a>)?

<a id="sec_6_8"></a>

## 6.8 Further Reading

<!-- library:further-reading ch06 -->

- Reinertsen, D. G. *The Principles of Product Development Flow: Second Generation Lean Product Development*. Celeritas Publishing, 2009.
- Cooper, R. G. *Winning at New Products: Creating Value Through Innovation*. Basic Books, 5th edition, 2017.
- Nagji, B. and Tuff, G. “Managing Your Innovation Portfolio”. *Harvard Business Review*, May 2012.
- Staw, B. M. “Knee-Deep in the Big Muddy: A Study of Escalating Commitment to a Chosen Course of Action”. *Organizational Behavior and Human Performance*, 16(1), 1976.
- Davenport, T. H. and Mittal, N. *All-in on AI: How Smart Companies Win Big with Artificial Intelligence*. Harvard Business Review Press, 2023.
- Wardley, S. *Wardley Maps*. Published online under a Creative Commons licence.
- Narayanan, A. and Kapoor, S. *AI Snake Oil: What Artificial Intelligence Can Do, What It Can’t, and How to Tell the Difference*. Princeton University Press, 2024.
- Ahlemann, F., Stettiner, E., Messerschmidt, M. and Legner, C. (eds.). *Strategic Enterprise Architecture Management*. Springer, 2012.
- Kersten, M. *Project to Product*. IT Revolution, 2018.

<!-- /library -->

---

← [5. Use-Case Discovery and Intake](ch05-use-case-discovery-and-intake.md) · [Contents](../../README.md) · [7. AI in the Business Architecture](ch07-ai-in-the-business-architecture.md) →
