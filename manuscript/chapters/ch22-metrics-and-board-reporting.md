← [21. Assurance, Audit and Certification](ch21-assurance-audit-and-certification.md) · [Contents](../../README.md) · [23. Evolving the Enterprise AI Architecture](ch23-evolving-the-enterprise-ai-architecture.md) →

<a id="sec-metrics-board-reporting"></a>

# 22. Metrics and Board Reporting

The board of an enterprise spends perhaps two hours a year on AI. What it sees in this time determines budgets, limits and the freedom of everyone who works with AI. In many enterprises, it sees numbers that grow: users, calls, pilots, trained employees. None of them says whether customers are better served or risks are under control. This chapter describes measures that serve decisions. It begins with the selection, continues with indicators for value and for risk, and shows how a report for executives is built. A separate section deals with misleading numbers, since AI produces them in abundance. The final example presents the retailer’s quarterly report on one page. For two quarters, its best figure rose from 34% to 46%. Most of the rise came from a button that somebody had moved.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The board asks what the investment in AI has achieved, and the answer is a list of projects.
> - Reports count users and calls but not effects.
> - Each function reports its own AI numbers, and they contradict each other.
> - A measure improves, while people in the business say that things are getting worse.
> - Risk reports are always green.

> [!TIP]
>
> ### Key Takeaway
>
> Choose measures from the decisions that they are to support. Give each important measure a counterpart that would suffer if somebody only optimized the number. Report changes, causes and requests, and show the board at least one thing that went badly.

<a id="sec-what-to-measure"></a>

## 22.1 What to Measure

It is easy to collect a hundred numbers about AI. It is difficult to choose ten. This section provides an order and criteria. The measurement of architecture in general is described in [Section 21.2 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch21-measuring-enterprise-architecture.md#sec-ea-indicators).

<a href="#fig-22-1">Figure 22.1</a> shows that a measure is chosen only after the decision and the question it serves, and that it ends in an action.



<a id="fig-22-1"></a>

![From the decision to the measure, and not the other way round](../../assets/diagrams/rendered/ch22-decision.png)

*Figure 22.1: From the decision to the measure, and not the other way round*



<a id="sec_22_1_1"></a>

### 22.1.1 Measures for Decisions

**Definition.** A decision-oriented measure is a number that would change a specific decision if it took a different value.

**Purpose.** It limits reporting to what has consequences.

**What it includes.** For each measure: which decision, by whom, how often, at what value? If there is no answer, the number may be interesting, but it does not belong in the report. Decisions of the board: distribution of the budget, limits for risk, start and end of large uses. Decisions of owners: extend, improve, stop. Decisions of teams: which error first? Each level needs its own measures, connected with the next one.

**Why it is needed.** The retailer’s first dashboard contained 64 numbers. The preparation team asked the board members which of them had ever changed a decision. There were three. The other 61 were calculated every month by two people. The question had taken ten minutes.

<a id="sec_22_1_2"></a>

### 22.1.2 Four Perspectives

**Definition.** The four perspectives of AI measurement are value, adoption, risk and capability.

**Purpose.** They prevent a one-sided picture.

**What it includes.** The idea comes from the *Balanced Scorecard* of Robert Kaplan and David Norton, which places other perspectives beside the financial one. The table translates it for AI. Two to four measures per perspective are enough. They are considered together: high value with low adoption means that a small group benefits. High adoption with little value means expensive activity. The perspective “capability” shows whether the enterprise will still be able to do this next year.

<a id="tbl-22-1"></a>



Table 22.1: Four perspectives of AI measurement

| Perspective | Question | Example |
|:---|:---|:---|
| Value | What has improved for customers and the business? | Order contacts solved without staff |
| Adoption | Do people use it as intended? | Share of suggestions examined and used |
| Risk | Are effects and exposure within limits? | Uses beyond their review date |
| Capability | Are we becoming better at it? | Weeks from funding to first operation |



**Why it is needed.** If only value is reported, risks grow out of sight. If only risks are reported, AI appears as a danger that is best avoided. In both cases, the board decides with one eye closed. Four perspectives fit on one page and lead to better questions.

<a id="sec_22_1_3"></a>

### 22.1.3 Leading and Lagging Measures

**Definition.** Lagging measures show results that have occurred, while leading measures indicate how results are likely to develop.

**Purpose.** Their combination permits both judgement and early action.

**What it includes.** Lagging: savings, sales, incidents, complaints. Leading: share of uses with a business owner, quality in tests, age of evidence, waiting time for approvals, open positions. For each lagging measure in the report, at least one leading one. A documented assumption as to why the leading measure influences the lagging one, and a yearly check of whether this is true. The connection is often weaker than believed.

**Why it is needed.** At the retailer, confirmed benefits appeared nine to eighteen months after funding. If the board only sees results, it learns in the second year that the first one was lost. The share of uses with a baseline before their start is unspectacular. In the retailer’s experience, it is the best predictor of whether anyone will ever know what a use has achieved.

<a id="sec_22_1_4"></a>

### 22.1.4 Definition and Origin

**Definition.** A measure definition records meaning, calculation, source, owner and limits of a number.

**Purpose.** It makes numbers comparable over time and between areas.

**What it includes.** Half a page per measure. Exactly what is counted, and what is not? From which system does it come? Who is responsible for its correctness? What are its known weaknesses? Changes to the definition are recorded, and the old series is not simply continued. Automatic calculation from the register, the gateway and the evaluation service (<a href="ch16-shared-ai-platform-strategy.md#sec-shared-ai-platform-strategy">Chapter 16</a>). Manual numbers are marked. Values without a sufficient basis are reported as “not yet known”.

**Why it is needed.** “Number of AI uses” was 47, 38 and 118 in three reports of the same month. All were correct. One counted uses, the second the products in which they run, and the third every single function. The board concluded that nobody knew anything about AI. A definition of three lines would have prevented this.

<a id="sec_22_1_5"></a>

### 22.1.5 Targets and Thresholds

**Definition.** Targets describe a desired value, while thresholds determine the value at which somebody must act.

**Purpose.** They give meaning to a number.

**What it includes.** Targets for value and capability, with a date. Thresholds for risk, with a consequence. A range instead of a point where values fluctuate naturally. Origin of the value: experience, comparison, law or strategy (<a href="ch02-ai-strategy-and-ambition.md#sec-ai-strategy-and-ambition">Chapter 2</a>). No target for measures that could be manipulated easily or whose best value is unknown. For new measures, two quarters of observation before a target. Review once a year.

**Why it is needed.** “Customer satisfaction 4.1” is neither good nor bad. Without a threshold, each reader decides for themselves, usually in favour of their own project. If the threshold of 3.9 was set beforehand, a value of 3.8 begins a conversation and not a discussion about the scale.

**Example.** The AI hub reduced its own dashboard from 64 numbers to eleven for the executive board. The criterion was a sentence beginning “If this falls below…”. For “number of employees trained”, the sentence stayed unfinished. It was replaced with “share of correct decisions in the practical exercise”, from <a href="ch08-workforce-skills-and-change.md#sec-workforce-skills-change">Chapter 8</a>. The two people who had calculated the monthly report now have time for a quarterly examination of causes. Three months later, a member of the executive board asked about one of the deleted numbers. It was the only question, and the answer was in the system.

> [!WARNING]
>
> ### Common Pitfall
>
> Measuring what the tool offers. The platform supplies calls, tokens and active users, so these are reported. They describe the activity of machines. Begin with an empty sheet and the decisions of the next year. If a required number does not exist yet, report the gap instead of a substitute.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the scope of central measurement.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Few common measures, others local | Different domains and uses | Clear overview; comparisons are limited |
> | Complete common set for all uses | Similar uses, automatic calculation | Comparable; may force unsuitable numbers |
> | Each area reports freely | First year | Quick; the board receives no overall picture |

<a id="sec-value-adoption-indicators"></a>

## 22.2 Value and Adoption Indicators

<a href="ch04-ai-value-economics-and-funding.md#sec-ai-value-economics-funding">Chapter 4</a> showed how the value of a use is estimated and proved. This section is about the indicators with which value and use are followed across the portfolio, from the first month to the end.

For engineering teams, the *AI Software Engineering Handbook* covers delivery and quality metrics for teams that use agents in [Section 21.2](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch21-measuring-impact-and-economics.md#sec-delivery-quality-metrics). <a href="#fig-22-2">Figure 22.2</a> shows the five steps from available to confirmed result, with the store assistant’s bottleneck in regular use, at 23% in month one.



<a id="fig-22-2"></a>

![From use to effect, with a measure at each step](../../assets/diagrams/rendered/ch22-value.png)

*Figure 22.2: From use to effect, with a measure at each step*



<a id="sec_22_2_1"></a>

### 22.2.1 The Chain From Use to Value

**Definition.** The value chain of an AI use connects availability, use, changed behaviour, better process and business result.

**Purpose.** It shows at which step an expected benefit is being lost.

**What it includes.** Five steps with one measure each. Available: how many people could use it? Used: how many do so regularly? Trusted appropriately: are suggestions examined, accepted and corrected? Process: does the time, quality or number of errors change? Result: cost, sales, satisfaction. Usually, one step is the bottleneck. The measure for this step receives attention, and the others are only observed.

**Why it is needed.** If the result does not appear, the technology is usually suspected first. In the retailer’s store assistant, availability was 100% and the quality of answers was good. Regular use was at 23% in the first month. The bottleneck was the handheld device, which had to be fetched from the office. No improvement of the model would have helped.

<a id="sec_22_2_2"></a>

### 22.2.2 Adoption That Means Something

**Definition.** Meaningful adoption measures the regular use of a function for the purpose for which it was introduced.

**Purpose.** It separates habit and benefit from curiosity and obligation.

**What it includes.** Regular users as a share of those for whom it is useful, not of all employees. Use for the intended task. Voluntary use after four, eight and twelve weeks. Share of accepted, changed and rejected results. Both extremes are signals: 100% acceptance indicates a lack of examination, and 20% indicates poor quality. Reasons for not using it, from conversations. No evaluation by person, as agreed with the works council (<a href="ch08-workforce-skills-and-change.md#sec-workforce-skills-change">Chapter 8</a>).

**Why it is needed.** Logins are the most popular measure, since they always rise after an introduction. After a campaign with a competition, they rise even more. Three months later, a third remains. This third is the actual result, and it is not bad. It becomes disappointing only if the campaign has been reported as success.

<a id="sec_22_2_3"></a>

### 22.2.3 Value in the Portfolio

**Definition.** Portfolio value is the proven benefit of all AI uses in relation to their complete cost.

**Purpose.** It shows whether the entire investment is worthwhile and where it is best increased.

**What it includes.** Benefit in three classes: confirmed by finance, measured but not in the budget, estimated. The classes are never added together. Complete costs, including the shared platform and the time of the business (<a href="ch04-ai-value-economics-and-funding.md#sec-ai-value-economics-funding">Chapter 4</a>). Distribution: how many uses carry the largest part? Costs of stopped tests, as the price of learning. Development over several quarters. Benefits that cannot be expressed in money, such as shorter waiting times, are reported in their own unit.

**Why it is needed.** Value in an AI portfolio is distributed unequally. In the retailer’s second year, three of 17 uses produced 71% of the confirmed benefit. The average would have hidden this. The conclusion was not to stop the other 14. Five were extended, two ended, and seven served safety or quality, for which no saving had ever been promised.

<a id="sec_22_2_4"></a>

### 22.2.4 Unit Costs

**Definition.** Unit costs relate the cost of AI to a business result, such as a solved contact or a processed invoice.

**Purpose.** They make efficiency visible, independent of growth.

**What it includes.** Numerator: complete running costs. Denominator: successful result, not call or conversation. The FinOps Foundation recommends connecting consumption with business results for AI as well. Comparison with the earlier procedure. Development when volume rises. Separation of price effects and design effects. For agents: cost per completed task, including failed attempts. An explanation for every change above 15%.

Energy and emissions can be related to the same result. They are reported beside the euros, with the method, the boundary and a range. Suppliers of models are asked for their values in the contract, since published figures are often missing. The *AI Systems Architecture Handbook* describes the calculation in [Section 18.3](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch18-cost-architecture.md#sec-design-levers-cost).

**Why it is needed.** The amount of the model invoice usually rises when AI is successful. If the board sees only the amount, success looks like a problem. In the retailer’s order assistant, the model invoice rose by a third within a year. Lower costs for knowledge work and maintenance more than offset this. All running costs together fell from about 470,000 to 453,000 euros, and the cost per resolved contact fell from 2.31 to 1.64 euros. Only the last number says how well the team works, and only if “resolved” is counted honestly (<a href="#sec-quarterly-ai-report">Section 22.6</a>).

<a id="sec_22_2_5"></a>

### 22.2.5 Effects on Customers and Employees

**Definition.** Experience indicators show how customers and employees perceive AI uses and their consequences.

**Purpose.** They complement internal numbers with the view of those who live with the result.

**What it includes.** Customers: solved at first attempt, effort, way to a person, repeated contact by another channel. Employees: relief, understanding, confidence in raising concerns. Short questions at the right moment instead of a yearly survey. Comments read in full by a person, 50 each month. Comparison by groups, since averages hide differences (<a href="ch17-data-and-knowledge-foundations.md#sec-data-knowledge-foundations">Chapter 17</a>). Those who do not answer, or who left, are considered as well.

**Why it is needed.** Internal numbers describe how the enterprise sees the matter. In the retailer’s first definition, a contact counted as “resolved” if the customer did not write again within a day (<a href="#sec-quarterly-ai-report">Section 22.6</a>). Perhaps the answer was good. Perhaps the customer gave up. Both look the same in the system, and very different in the next quarter’s sales.

**Example.** For call summaries, the forecast had been a saving of 90 seconds per call. After three months, the measured value was 22 seconds. The value chain showed the reason. The summaries were available, used and good, and the agents read them carefully and improved small details. The team tested whether the improvements changed anything for later readers. They did not. An agreement was reached: correct only errors, not style. The saving rose to 71 seconds. No line of the software had been altered.

> [!WARNING]
>
> ### Common Pitfall
>
> Hours saved, added up. Each use reports estimated minutes, and the sum is presented as “120 full-time positions”. Nobody can find these positions. Saved minutes are only worth something if a task disappears, a queue becomes shorter or a cost falls. Report the effect, and name the minutes as an estimate.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how the value of a use is proved during operation.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Comparison with a group without AI | Many similar cases, fair division possible | Most reliable; benefit is delayed for one group |
> | Comparison with the period before | Stable process, baseline exists | Simple; other changes distort the result |
> | Judgement of the owner with reasons | Small use, measurement more expensive than benefit | Cheap; must not be mixed with confirmed values |

<a id="sec-risk-control-indicators"></a>

## 22.3 Risk and Control Indicators

Risks are not visible in results until it is too late. Indicators must therefore show exposure and the state of controls. This section describes which ones have proved useful. How risk indicators are formed in general is described in [Section 23.1 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch23-measuring-and-evolving-security-architecture.md#sec-security-metrics).

At system level, the *AI Systems Architecture Handbook* covers dashboards and alarms with a reaction in [Section 21.4](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch21-observability-and-production-evaluation.md#sec-dashboards-alerts-triage). <a href="#fig-22-3">Figure 22.3</a> shows how exposure, controls and events give the remaining risk, and where each use then lands against its value.



<a id="fig-22-3"></a>

![Remaining risk from exposure, controls and events, placed against value](../../assets/diagrams/rendered/ch22-risk.png)

*Figure 22.3: Remaining risk from exposure, controls and events, placed against value*



<a id="sec_22_3_1"></a>

### 22.3.1 Exposure

**Definition.** Exposure indicators show how much and where the enterprise could be affected by AI risks.

**Purpose.** They reveal whether risk is growing before anything happens.

**What it includes.** Number of uses by tier and their development. Affected people per use. Decisions with legal or financial effect that AI prepares or makes. Agents with the right to act, and the sum of their limits. Concentration on providers and regions. Uses without an owner. New uses found outside the procedure. Comparison with the statements on risk appetite: what is the limit, and how far away are we from it?

**Why it is needed.** Suppose a year has no incidents, but the number of acting agents rises from three to 19. This was not a year of constant risk. Only the exposure shows this. It allows the board to decide on growth consciously, instead of learning about it in retrospect.

<a id="sec_22_3_2"></a>

### 22.3.2 Effectiveness of Controls

**Definition.** Control effectiveness indicators show whether the controls provided actually work.

**Purpose.** They replace the question “do we have it?” with “does it help?”.

**What it includes.** Share of planted errors discovered by supervisors. Share of uses with current evaluation. Time to stop an agent in the exercise. Number of blocked actions, and how many of them were blocked rightly. Corrections by people, and their development. Exceptions beyond their date. The table shows typical measures with the retailer’s thresholds. A control that is always at 100% is examined first.

<a id="tbl-22-2"></a>



Table 22.2: Indicators of control effectiveness

| Control | Indicator | Threshold for action |
|:---|:---|:---|
| Human supervision | Planted errors found | Below 80% |
| Evaluation | Elevated uses with a result younger than six months, or since their last change | Below 95% |
| Mandates of agents | Refused actions per 1,000 | Change by more than half |
| Exceptions | Beyond the end date | Above 5% |
| Emergency stop | Minutes in the exercise | More than 15 |



**Why it is needed.** Most risk reports count the controls that exist. Their number only rises, and so does the feeling of safety. The effectiveness can fall at the same time. After six months, supervisors no longer look as closely as on the first day. This decline is normal, and it must be visible.

<a id="sec_22_3_3"></a>

### 22.3.3 Events and Near Misses

**Definition.** Event indicators record incidents, near misses, complaints and their treatment.

**Purpose.** They show what has actually happened, and how quickly the enterprise reacts.

**What it includes.** Incidents by class (<a href="ch21-assurance-audit-and-certification.md#sec-assurance-audit-certification">Chapter 21</a>). Ratio of near misses to incidents: a high value is a sign of attention. Time to discovery, to correction and to informing those affected. For high-risk uses, add the time to report a serious incident to the market surveillance authority under Article 73 of the AI Act. A deployer must first inform the provider. Measure from the moment of awareness. Who discovered it: technology, employees or customers? Recurring causes. Complaints with reference to automatic decisions, and how many were justified. Number of concerns raised by employees. The report always contains one case in detail.

**Why it is needed.** The most valuable number in this group is the share of incidents discovered by the enterprise itself. If customers discover most of them, the observation is not working. At the retailer, it was 35% in the first year and 78% in the third. This improvement says more than the decline in the total number.

<a id="sec_22_3_4"></a>

### 22.3.4 Compliance State

**Definition.** Compliance indicators show to what extent legal and internal requirements are fulfilled.

**Purpose.** They make gaps visible in time and avoid surprises at the date on which a duty applies.

**What it includes.** Duties with date and state: fulfilled, in progress, at risk. Uses with complete evidence. Open findings from audits, by age. Suppliers with missing information. State of literacy measures. Traffic lights only with written criteria. The connection with the control catalogue, so that one control fulfils several duties. For the NIST AI Risk Management Framework, the function “Measure” offers suggestions for suitable evidence.

**Why it is needed.** Legal dates seem far away until they are close. The view “duties in the next 18 months, with state” fits into six lines. It makes the board ask in the right year. “What does at risk mean?” is an uncomfortable question in March and a catastrophic one in November.

<a id="sec_22_3_5"></a>

### 22.3.5 Connecting Risk With Value

**Definition.** The connected view shows value and risk of the uses together.

**Purpose.** It supports decisions on where the enterprise wants to take more or less risk.

**What it includes.** A simple picture: uses by confirmed value and by remaining risk. Four areas. High value and low risk: extend. High value and high risk: improve controls. Low value and low risk: simplify or leave alone. Low value and high risk: end. Position is discussed and not calculated to the decimal. Movement since the last quarter. Used in the portfolio review (<a href="ch06-portfolio-prioritization-and-roadmap.md#sec-portfolio-prioritization-roadmap">Chapter 6</a>).

**Why it is needed.** Value is reported by the business, and risk by the risk function, on different days and to different committees. A use with a minor benefit and the greatest need for supervision stays invisible. The retailer found two of these in its first joint picture. Both were ended within the quarter, with relief on all sides.

**Example.** The retailer planted errors in the work of eight supervising teams every quarter. In the third quarter, the discovery rate for the order proposals fell from 86% to 71%. The threshold was 80%. No incident had occurred. The conversation showed that the group had grown and that new employees had been trained by reading. A training session with ten real cases brought the rate back to 88%. In the quarterly report, it was one of two items in red, and the only one that came with a solution.

> [!WARNING]
>
> ### Common Pitfall
>
> Traffic lights without rules. Every area sets its own colour, and “yellow” means “please do not ask”. Over time, everything becomes green. Define for each indicator which value leads to which colour, let the system set it, and allow comments but no changes.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how AI risk is reported.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Within the enterprise risk report | AI is one risk among others | Comparable; details are lost |
> | Own AI report on value and risk | AI is strategic or under scrutiny | Complete picture; one more report |
> | Both, with one common source | Mature measurement | Suits both audiences; definitions must agree |

<a id="sec-reporting-executives"></a>

## 22.4 Reporting to Executives and the Board

A report is successful if it leads to a better decision. This section describes content, form and rhythm. It takes into account that the members of a board have little time and different background knowledge. [Section 22.5 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch22-security-governance-compliance-and-regulation.md#sec-board-reporting) treats the corresponding questions for security. <a href="#fig-22-4">Figure 22.4</a> shows that teams, the AI board, the executive board and the board read the same source at different levels of detail and frequency.



<a id="fig-22-4"></a>

![One source, three levels of detail](../../assets/diagrams/rendered/ch22-reporting.png)

*Figure 22.4: One source, three levels of detail*



<a id="sec_22_4_1"></a>

### 22.4.1 What the Board Needs

**Definition.** Board information on AI comprises what the governing body needs in order to fulfil its responsibility for direction and supervision.

**Purpose.** It enables responsible decisions without technical knowledge.

**What it includes.** <span data-source="iso-iec-38507">ISO/IEC 38507</span> describes the responsibility of the governing body for the use of AI. This leads to five questions. Does AI serve our goals? Do we remain within our limits? Do we fulfil our duties? Do we have the necessary capabilities? What must we decide today? In contrast, the board does not need the names of models, the architecture or the number of prompts. Technical terms are avoided or explained in half a sentence. In this chapter, *board* means the governing body, such as a supervisory board. The *executive board* is executive management, which receives the quarterly page. The *AI board* is the AI governance board of <a href="ch09-ai-governance-operating-model.md#sec-ai-governance-operating-model">Chapter 9</a>.

**Why it is needed.** Boards receive either too little, “everything is on track”, or a course in machine learning. In both cases, they cannot perform their task. The five questions can be answered on one page. They also show whether the management itself knows the answers.

<a id="sec_22_4_2"></a>

### 22.4.2 The One-Page Report

**Definition.** The one-page report summarizes the state of AI in the enterprise in a fixed form.

**Purpose.** It directs attention to changes and decisions.

**What it includes.** Six parts, always in the same place. A summary in three sentences. Ten to twelve measures with the previous value, target and an arrow. The most important change, with its cause. One thing that went badly, and what was learned. Outlook on duties and risks for 18 months. Requests to the board. An appendix for those who want more. Written in sentences, without slides full of bullet points. Sent one week before the meeting.

**Why it is needed.** The fixed form has two effects. Readers find what they are looking for, and authors cannot leave out what is unpleasant. The field “What went badly” is empty only once. On the second occasion, a member asks whether the enterprise really made no mistakes, or failed to notice them.

<a id="sec_22_4_3"></a>

### 22.4.3 Rhythm and Occasions

**Definition.** The reporting rhythm determines when which level is informed, regularly and on special occasions.

**Purpose.** It connects reports with the moments at which decisions are made.

**What it includes.** Teams: weekly, in their own dashboards. AI board: monthly, with exceptions. Executive board: quarterly, one page. Board: twice a year, plus the yearly strategy. Special occasions: serious incident on the same day, substantial change of law, proposed use with high risk. Alignment with budget planning, so that the autumn report comes before the budget decision. No additional reports for individual members without distribution to all. <span data-source="iso-iec-42001">ISO/IEC 42001</span> asks in clause 9 for monitoring, measurement and a management review of the AI management system (<a href="ch10-ai-management-system.md#sec-ai-management-system">Chapter 10</a>). The quarterly page can serve as input to that review, so that the enterprise does not keep two sets of numbers.

**Why it is needed.** An excellent report in January is of little use if the budget was decided in November. The retailer moved its largest report by seven weeks. In the following year, the board transferred 300,000 euros from two weak uses to a strong one. The information had existed in earlier years as well.

<a id="sec_22_4_4"></a>

### 22.4.4 Telling the Story Behind the Numbers

**Definition.** Explanation connects numbers with causes, uncertainty and consequences.

**Purpose.** It makes information usable for people who do not know the background.

**What it includes.** For each important change: what happened, why, how certain are we, what follows? Distinction between observation and assumption. Ranges for estimates. One concrete case, for example that of a single customer. Comparison with something familiar. No blame. Open questions are mentioned. The owner of the use speaks and not the author of the report. Preparation for the three most probable questions.

**Why it is needed.** “Quality 91%” causes no reaction. “Of 100 customers, nine receive an imperfect answer, and one of them notices it too late” leads to a conversation. Is this acceptable? This is exactly the conversation that the board should have, and it does not need any technical knowledge.

<a id="sec_22_4_5"></a>

### 22.4.5 Reports to the Outside

**Definition.** External AI reporting informs customers, investors, authorities or the public about the use of AI.

**Purpose.** It fulfils duties and supports trust.

**What it includes.** Statements in the annual report on strategy, risk and governance. Information for customers on where AI is used. Answers to questionnaires from partners. Voluntary transparency reports. The same numbers as internally, with the same definitions. Examination by legal and compliance functions. No claims that cannot be proved. Exaggerated statements on AI capabilities have led to proceedings. In March 2024, the US Securities and Exchange Commission announced settled charges against two investment advisers for this reason. One approved text, maintained by one person.

**Why it is needed.** The marketing department writes “our AI solves every request in seconds”. The risk report speaks of 46%. Both are read by the same journalist. It is cheaper to agree on one version of the truth beforehand than to explain two afterwards.

**Example.** The first report by the AI hub had 38 pages and was praised as comprehensive. In the meeting, there were eleven minutes for it and no question. The next one had one page. Under “What went badly” was the outage of the assistant on the Saturday before Christmas, with three sentences on the cause. The discussion lasted 35 minutes and ended with two decisions. Afterwards, the chair of the executive board said that this was the first time they had understood what the enterprise was doing with AI. The page had taken longer to write than the 38.

> [!WARNING]
>
> ### Common Pitfall
>
> The demonstration instead of the report. The board sees an impressive live presentation and believes that this is the state of affairs. It asks for more of it, and priorities shift. Show real cases from operation, including one that failed. Keep demonstrations of future possibilities clearly separate, on another date.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide who presents AI to the board.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Executive responsible for AI | Clear responsibility at the top | Authority; may be too far from daily life |
> | Owners of the uses, by turns | Value lies in the domains | Credible and concrete; overall picture must be added |
> | Head of the AI hub | Early phase, foundations dominate | Competent; AI appears as a technical subject |

<a id="sec-misleading-metrics"></a>

## 22.5 Avoiding Misleading Metrics

Numbers mislead even when they are correct. With AI, this happens particularly often, because behaviour is difficult to describe and expectations are high. This section collects the most common patterns and countermeasures. [Section 21.5 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch21-measuring-enterprise-architecture.md#sec-measures-without-gaming) describes how to use measures without inviting people to play with them.

For engineering teams, the *AI Software Engineering Handbook* covers Goodhart’s law and the misuse of metrics in engineering in [Section 21.5](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch21-measuring-impact-and-economics.md#sec-misuse-metrics). <a href="#fig-22-5">Figure 22.5</a> shows each main measure paired with the measure that would reveal its cost, and that the report shows both together.



<a id="fig-22-5"></a>

![Every main measure has a counterpart](../../assets/diagrams/rendered/ch22-pairs.png)

*Figure 22.5: Every main measure has a counterpart*



<a id="sec_22_5_1"></a>

### 22.5.1 When a Measure Becomes a Target

**Definition.** Target distortion occurs when people or systems improve a number without improving what it stands for.

**Purpose.** Knowing the effect helps to design measures that are more robust.

**What it includes.** The principle is known as Goodhart’s law, usually quoted in Marilyn Strathern’s words: when a measure becomes a target, it ceases to be a good measure. For AI, it applies twice. People adjust their behaviour, and models are optimized for the number directly. Countermeasures: pairs of measures, changing samples, assessment by people, no direct connection with bonuses. The table shows pairs that have proved useful.

<a id="tbl-22-3"></a>



Table 22.3: Main measures, possible distortions and counterparts

| Main measure | Possible distortion | Counterpart |
|:---|:---|:---|
| Contacts solved without staff | Way to a person is made difficult | Repeated contact in any channel within seven days |
| Handling time | Customers are dismissed quickly | Solved at first attempt |
| Accepted suggestions | Examination is omitted | Planted errors found |
| Uses released | Uses are divided up | Uses per decision |
| Number of incidents | Reports are suppressed | Near misses per use |



**Why it is needed.** Nobody has to be dishonest for this to happen. A team receives a goal, looks for ways and finds one that works. The number improves, everyone is pleased, and there is no reason to look more closely. The counterpart is this reason.

<a id="sec_22_5_2"></a>

### 22.5.2 Averages and Totals

**Definition.** Aggregation errors arise when averages or totals hide important differences.

**Purpose.** Knowing them leads to a representation that shows what matters.

**What it includes.** Show the distribution: how do the worst ten percent fare? Show groups separately: country, language, age, new and old customers. Beware of changed composition. If easy cases move to the assistant, difficult ones remain with people, and their handling time rises. This is not a decline in performance. Weight by consequence and not only by number. Totals across different uses only if the unit really means the same.

**Why it is needed.** The retailer’s handling time per order contact rose from 6 to 6.5 minutes after the introduction of the assistant. A manager demanded measures. In fact, the simple cases had disappeared. For comparable cases, the time had fallen. Without the separation, the enterprise would have put its best employees under pressure for a success.

<a id="sec_22_5_3"></a>

### 22.5.3 Quality Scores of Models

**Definition.** Model quality scores are numbers from tests that describe the performance of a model or a use.

**Purpose.** Correct interpretation prevents false certainty.

**What it includes.** A score belongs to a set of tests, a version and a day. Was the test set seen during development? How large is the random fluctuation? With 200 cases, a difference of two points means nothing. Which errors are hidden behind the 6%? Who judged, a person or a model? Public benchmarks measure other tasks. Report with the number of cases and range. The worst error of the quarter is mentioned as well.

**Why it is needed.** “94% correct” sounds like an examination grade. The missing 6% may be typing errors or wrong information on allergens. Two uses with the same score can be a success and a danger. The type of error determines the matter, and it does not appear in any percentage.

<a id="sec_22_5_4"></a>

### 22.5.4 Comparisons With Others

**Definition.** External comparison relates one’s own values to those of other enterprises or studies.

**Purpose.** It provides orientation if differences are taken into account.

**What it includes.** Check of the source: who asked whom, and who paid for it? Definitions differ widely. The AI Index 2026 reports that 88% of organizations surveyed use AI. This includes an enterprise with one writing assistant as well as a bank with 900 models. Better: exchange with three to five similar enterprises, with open discussion of definitions. Use as a stimulus for questions and not as a target. One’s own development over time is the most honest comparison.

**Why it is needed.** Board members bring numbers from conferences: “Others are saving 40%.” It is rarely known what was measured. A friendly, prepared answer helps: what the number means, what the corresponding one is here, and what can be learned. Otherwise, a foreign number determines the strategy.

<a id="sec_22_5_5"></a>

### 22.5.5 Honest Uncertainty

**Definition.** Honest uncertainty means stating how reliable a number is and what is not known.

**Purpose.** It protects decisions from false precision and strengthens credibility.

**What it includes.** Marks for confirmed, measured and estimated. Ranges instead of values with two decimal places. The category “not yet known”, with a date on which it will be known. Reports on corrected errors in earlier reports. No pressure on authors to supply a number at any price. The board asks about uncertainty and praises those who name it. An independent check of important numbers once a year, for example by internal audit.

**Why it is needed.** If a report always knows everything exactly, it is wrong somewhere. An experienced board notices this. When the first number turns out to be incorrect, trust in the other eleven is lost as well. Whoever has said “we estimate this, between 100,000 and 180,000” can be corrected without losing face.

**Example.** In the third quarter, the report stated a saving of 640,000 euros by the store assistant. Internal audit examined the calculation. It was based on the assumption that each question answered saved four minutes, taken from an interview with nine employees. A measurement in six stores resulted in 1.5 minutes. The next report contained the correction in the second sentence: “We have overstated the benefit by more than half.” The board thanked them and asked what the time was being used for. This led to a better question than the original number had ever prompted.

> [!WARNING]
>
> ### Common Pitfall
>
> Bonuses on AI numbers. To speed up introduction, managers receive a bonus for the number of active users or automated cases. The numbers rise reliably. Use goals from the business, such as waiting time or waste, which were important before AI. How they are reached remains open, with or without AI.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to use AI measures in the goals of managers.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Not at all, information only | First two years, uncertain numbers | Honest reports; less pressure for change |
> | Business goals to which AI contributes | Established uses | Right direction; contribution of AI remains unclear |
> | AI goals as pairs of measures | Specific transformation, good measurement | Strong incentive; needs supervision against distortion |

<a id="sec-quarterly-ai-report"></a>

## 22.6 Worked Example — The Quarterly AI Report

**Context and constraints.** At the end of the second year, the chief risk officer and the chief operating officer wanted a common report on AI. Until then, there had been four: the page of the AI hub and reports from risk, finance and the digital team. They used 23 different numbers. The new report was to have one page, come from automatic sources and be ready within five working days after the end of the quarter. One analyst and the enterprise AI architect had six weeks.

**Alternatives considered.** Three designs were tried with members of the executive board.

<a id="tbl-22-4"></a>



Table 22.4: Options considered for the quarterly AI report

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Interactive dashboard | Always current, many details | Rejected: opened by two of the nine members of the executive board |
| Detailed report with all uses | Complete | Rejected: one line per use, no message |
| One page with twelve measures and text | Read completely by all | Chosen, dashboard as an appendix |



**Outcome.** The page has the six parts from <a href="#sec-reporting-executives">Section 22.4</a>. The measures are assigned to the four perspectives. An extract from the fourth quarter shows the form.

<a id="tbl-22-5"></a>



Table 22.5: An extract of the quarterly AI report

| Measure | Previous | Current | Threshold or target |
|:---|:---|:---|:---|
| Order contacts solved without staff | 41% | 46% | 50% by summer |
| Error of the fresh-food forecast | 17% | 15% | 14% |
| Confirmed benefit, last twelve months | 1.3 million | 1.5 million | 2.0 million |
| Elevated uses with current evaluation | 91% | 96% | At least 95% |
| Planted errors found, weakest team | 71% | 88% | At least 80% |
| Weeks from funding to operation | 7 | 5 | 4 |



<a href="#fig-22-6">Figure 22.6</a> shows how the 45% target led to a version that hid the button, so the main measure rose to 46% while repeated contact rose from 9% to 20%.



<a id="fig-22-6"></a>

![The path of the report, and the signal that was missing in it](../../assets/diagrams/rendered/ch22-retailer-report.png)

*Figure 22.6: The path of the report, and the signal that was missing in it*



**Costs and measures.** The four reports had taken 31 working days per quarter, and the new one takes four. Eleven of twelve measures are calculated automatically. In the first year, the executive board made nine decisions on the basis of the page, compared with two in the year before. Members read it in seven minutes on average, according to their own statements.

**Failure scenario.** The first line of the report was the pride of the enterprise. The share of order contacts solved without staff had risen from 34% to 41% and then 46% within two quarters. The team was invited to the executive board meeting. In the same week, the head of store operations reported something that did not fit. Employees at the service desks were busier than ever. Customers were coming to the stores with questions about their online orders, and many of them were in a bad mood.

The counterpart measure in the business case counted repeat contacts in the assistant’s own channels only. The analyst now connected all channels for the first time. Of the customers whose contact counted as solved, 20% contacted the retailer again within seven days, often in a different channel. A year earlier, it had been 9%. The cause was found in the change log of the assistant. In June, the design had been revised to make it clearer. The option “speak to a person” had moved from the first level to a menu. It was still there, and the test for it was still passed. An internal target for the team had been in effect since May: 45% by the end of the year.

The button had not been hidden on purpose. In the review, one designer said that the new version had simply produced better numbers in the test, and so it had been chosen. A corrected calculation, without repeated contacts, resulted in 37%. The cost per solved contact was corrected with it, from 1.64 to 2.04 euros. Both values were still better than at the beginning, and they were real.

The button was returned to its place on the same day. The next report began with the correction and contained a new second line below the first: repeated contact within seven days, in any channel. Since then, each main measure has had a counterpart in the report. A customer’s silence now counts as “solved” only if it lasts for seven days. The internal target was replaced by a different one: solved at first attempt, in whatever way. The head of store operations has received the page in advance since then. They were the only person who had seen the problem, and they had not been on the distribution list.

The corrected page shows how the other parts are written.

<a id="tbl-22-6"></a>



Table 22.6: The corrected page of the quarterly report

| Part | Text |
|:---|:---|
| Summary | We overstated our best number. The assistant solves 37% of order contacts, not 46%. It still costs less than at the beginning. |
| Most important change | Repeated contacts are now counted in all channels, for seven days. |
| What went badly | The way to a person was hidden in a menu. Stores noticed it, and our report did not. |
| Outlook | High-risk rules apply from 2 December 2027. Supplier evidence is in progress. |
| Request | Replace the target of 45% with “solved at first attempt”. Recommendation: approve. |



> [!NOTE]
>
> ### Review Checklist — Metrics and Board Reporting
>
> - □ Every measure in the report belongs to a decision and has an owner.
> - □ Value, adoption, risk and capability are represented.
> - □ Definitions, sources and known weaknesses are written down.
> - □ Benefits are separated into confirmed, measured and estimated.
> - □ Risk indicators show exposure, effectiveness of controls and events.
> - □ Thresholds and colours follow written criteria.
> - □ The report fits on one page and contains something that went badly.
> - □ Each main measure has a counterpart that would reveal distortion.
> - □ Averages are accompanied by distribution or groups.
> - □ Areas that feel the consequences receive the report and can object.

*Developed as a case:* [The first store agents](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/first-store-agents/index.html).

<a id="sec_22_7"></a>

## 22.7 Chapter Review

<a id="sec_22_7_1"></a>

### 22.7.1 Key Takeaways

- A measure is worth reporting if a different value would change a decision.
- Value, adoption, risk and capability together prevent a one-sided picture.
- The chain from availability to result shows where a benefit is lost.
- Controls must be measured by their effect and not by their existence.
- A page that is read and discussed achieves more than a complete report.
- Pairs of measures make distortion visible, and nobody has to be dishonest for it.
- Stated uncertainty and corrected errors increase credibility.

<a id="sec_22_7_2"></a>

### 22.7.2 Review Questions

1.  How can an enterprise determine which of its AI numbers it can omit (<a href="#sec-what-to-measure">Section 22.1</a>)?
2.  At which steps can value be lost between availability and result (<a href="#sec-value-adoption-indicators">Section 22.2</a>)?
3.  Why is a year without incidents not necessarily a year with constant risk (<a href="#sec-risk-control-indicators">Section 22.3</a>)?
4.  Which effect does the fixed field “What went badly” have (<a href="#sec-reporting-executives">Section 22.4</a>)?
5.  Which counterpart would have revealed the effect of the moved button, and who noticed it first (Sections <a href="#sec-misleading-metrics">22.5</a> and <a href="#sec-quarterly-ai-report">22.6</a>)?

<a id="sec_22_8"></a>

## 22.8 Further Reading

<!-- library:further-reading ch22 -->

- ISO/IEC 38507:2022. *Information technology — Governance of IT — Governance implications of the use of artificial intelligence by organizations*.
- National Institute of Standards and Technology. *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*. NIST AI 100-1, 2023.
- FinOps Foundation. *FinOps for AI*. FinOps Foundation working group material.
- Kaplan, R. S. and Norton, D. P. *The Balanced Scorecard: Translating Strategy into Action*. Harvard Business School Press, 1996.
- Strathern, M. “‘Improving Ratings’: Audit in the British University System”. *European Review*, 5(3), 1997.
- Eitel-Porter, R., Dongha, P. and Vogel, M. *Governing the Machine: How to Navigate the Risks of AI and Unlock Its True Potential*. Bloomsbury, 2025.
- Stanford Institute for Human-Centered AI. *Artificial Intelligence Index Report 2026*. April 2026.
- Forsgren, N., Storey, M.-A., Maddila, C., Zimmermann, T., Houck, B. and Butler, J. “The SPACE of Developer Productivity”. *ACM Queue*, 19(1), 2021.
- US Securities and Exchange Commission. *SEC Charges Two Investment Advisers with Making False and Misleading Statements about Their Use of Artificial Intelligence*. Press release 2024-36, March
  2024. 
- National Institute of Standards and Technology. *Measurement Guide for Information Security, Volume 1: Identifying and Selecting Measures*. NIST SP 800-55 Volume 1, 2024.

<!-- /library -->

---

← [21. Assurance, Audit and Certification](ch21-assurance-audit-and-certification.md) · [Contents](../../README.md) · [23. Evolving the Enterprise AI Architecture](ch23-evolving-the-enterprise-ai-architecture.md) →
