← [22. Metrics and Board Reporting](ch22-metrics-and-board-reporting.md) · [Contents](../../README.md) · [Conclusions](../back-matter/conclusions.md) →

<a id="sec-evolving-ai-architecture"></a>

# 23. Evolving the Enterprise AI Architecture

Everything described in this book has a shelf life. Models are replaced within a year, laws are amended before they apply, and products that seemed indispensable disappear. An architecture for AI is therefore not finished when it is good. It is good when it can change without starting again. This last chapter deals with that ability. It shows how an enterprise observes its environment without chasing every announcement, and how it revises strategy and roadmap in a calm rhythm. It treats the renewal of models and platforms as ordinary work, with a place in the plan and a budget. It describes how experience becomes knowledge, and it takes a careful look at developments that could matter in the coming years. The final example is the retailer’s roadmap for three years. It had been discussed for months and contained everything that was new. What it did not contain was the renewal of what already existed. In September, eleven uses learned that at the same time.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Every week, somebody asks why the enterprise is not using the latest model.
> - The AI strategy is older than a year, and nobody knows whether it still applies.
> - Changes of model come as a surprise and displace planned work.
> - Lessons from incidents and tests are written down and never read again.
> - A roadmap for several years is needed, although nobody can predict the technology.

> [!TIP]
>
> ### Key Takeaway
>
> Plan renewal as firmly as innovation. Separate what will probably remain, such as knowledge, test cases, roles and limits, from what will change, such as models and products. Invest in the first, keep the second replaceable, and decide in advance which signals will change the plan.

<a id="sec-ai-horizon-scanning"></a>

## 23.1 Horizon Scanning for Technology and Regulation

There is no lack of news about AI. What is lacking is a procedure for deciding what matters. This section describes a small, regular process that connects observation with decisions. <a href="#fig-23-1">Figure 23.1</a> shows that every signal is sorted by the assumption it changes, and that at most five per quarter reach the AI board as decisions.



<a id="fig-23-1"></a>

![From many signals to a few decisions](../../assets/diagrams/rendered/ch23-horizon.png)

*Figure 23.1: From many signals to a few decisions*



<a id="sec_23_1_1"></a>

### 23.1.1 What to Observe

**Definition.** Horizon scanning is the regular observation of developments that could change the enterprise’s AI strategy, architecture or duties.

**Purpose.** It gives time to react before a development becomes a constraint.

**What it includes.** Five fields: technology, regulation, suppliers, competitors and customers, society. For each field, one responsible person and two or three good sources. Sources for technology: own tests, documentation of providers, the yearly *AI Index* of Stanford University. For risks: the *International AI Safety Report*, whose second edition appeared in February 2026. For regulation: official journals, authorities and professional associations. Observations from one’s own operations are the sixth source and often the best.

**Why it is needed.** If everybody observes everything, a stream of links arises without an evaluation. Without it, the enterprise learns about important changes from its customers. A total of one or two days of work per month, well distributed, is sufficient for most enterprises.

<a id="sec_23_1_2"></a>

### 23.1.2 Separating Signals From Noise

**Definition.** Signal assessment determines whether a development is relevant for the enterprise, and how urgently.

**Purpose.** It protects attention and prevents hasty reactions.

**What it includes.** Four questions. Does it affect a focus of our strategy, a duty or an assumption in our decisions? Is it available, or announced? What would we do differently? By when would we have to begin? The answer leads to one of four states: ignore, observe, test, act. Most are ignored, and this is a result. Each entry has a date on which it is reconsidered. Two sentences of reasoning are enough.

**Why it is needed.** The announcement of a new model triggers the same excitement every time. The question “which of our assumptions does it change?” usually brings calm within a minute. When it does not, the matter deserves an afternoon. The retailer recorded 160 signals in one year. Of these, 121 were ignored, 28 observed, nine tested, and two led to a change of plan.

<a id="sec_23_1_3"></a>

### 23.1.3 Observing Regulation

**Definition.** Regulatory scanning follows laws, standards and decisions from proposal to application, and assesses their consequences.

**Purpose.** It makes duties plannable.

**What it includes.** Stages: proposal, adopted, in force, applicable, interpreted by courts and authorities. Work begins at “adopted” and not at the first proposal. For each subject: affected uses, gap, lead time. Examples from the years around 2026 show the movement. The European Union postponed duties for high-risk systems and changed others at the same time. South Korea’s AI Basic Act came into force in January 2026. Colorado replaced its law with a different one before it had applied. <a href="ch11-ai-regulatory-landscape.md#sec-ai-regulatory-landscape">Chapter 11</a> contains the state at the time of publication.

**Why it is needed.** Those who prepare for a proposal in detail prepare for a text that will never apply. Those who wait for the date of application are too late. The middle way consists of measures that will be necessary in any case: register, tiers, evaluation, supervision, documentation. None of the changes of recent years has made any of these superfluous.

<a id="sec_23_1_4"></a>

### 23.1.4 Own Tests Instead of Opinions

**Definition.** Technology probes are short tests in which the enterprise examines a new development with its own cases.

**Purpose.** They replace opinions with observations at low cost.

**What it includes.** A question that can be answered in two to ten days. Own test cases from the evaluation service. A comparison with what is in use today. Result on one page: better, worse, different, and at what cost. A fixed budget for a year, for example 40 days. Participation of a team that would use the result. No obligation to continue. Failed probes are published like successful ones.

**Why it is needed.** In meetings on new technology, whoever speaks with the greatest conviction prevails. A test with one’s own cases takes less time than two such meetings. The retailer tested an acclaimed model that was meant to plan entire supply chains by itself. After six days, it was clear: excellent explanations, wrong quantities.

<a id="sec_23_1_5"></a>

### 23.1.5 Bringing Results Into Decisions

**Definition.** Scan integration connects the results of observation with the committees and plans that can act on them.

**Purpose.** It ensures that knowledge has consequences.

**What it includes.** A quarterly summary with one page for the AI board: at most five developments with a proposal. Immediate notification only for signals that affect a running use. A connection with triggers from the strategy (<a href="ch02-ai-strategy-and-ambition.md#sec-ai-strategy-and-ambition">Chapter 2</a>), each of which belongs to a role. Update of assumptions in architecture decisions (<a href="ch20-architecture-governance-for-ai.md#sec-architecture-governance-ai">Chapter 20</a>). A view back once a year: what did we miss, and what did we overestimate? The list is open to all employees.

**Why it is needed.** Observation without a connection becomes a newsletter. The retailer’s wait for a shopping assistant had shown it: the triggers had been met for months, and somebody had even read about it. The knowledge came without an obligation to act. Since then, each entry in the state “act” has a name.

**Example.** In spring, three members of the retailer’s board independently sent the same article about agents that shop on behalf of customers. The observer for customers and competitors answered with one page. Share of purchases by agents in the retailer’s own shop: 0.4%, tripled within a year. Affected assumption: “Customers see our pages”. Proposal: test for ten days whether agents can read prices, availability and delivery dates correctly. The test showed that they read 30% of delivery dates incorrectly. The correction cost 25 days, and it helped search engines and blind customers as well.

> [!WARNING]
>
> ### Common Pitfall
>
> A trend radar as a work of art. A large circle with 80 terms hangs in the corridor and is renewed once a year. Nobody can say what follows from it. Limit the list to developments with a responsible person and a next step, and delete the others without regret.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how early the enterprise adopts new AI technology.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Early | Technology affects the core of competition | Advantage and influence; effort and dead ends |
> | After first proof by others | Most uses | Lower risk; early advantage is lost |
> | Late, when it is a standard function | Common tasks without differentiation | Cheap; habits may already have formed elsewhere |

<a id="sec-revising-ai-strategy"></a>

## 23.2 Revising Strategy and Roadmap

Strategy and roadmap need stability, so that people can work, and revision, so that they work on the right things. This section describes how both are possible. The formats of roadmaps are described in [Section 16.5 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmap-formats).

<a href="#fig-23-2">Figure 23.2</a> shows the rhythm of each part of the plan, from principles every two to three years down to work in weeks, with the roadmap renewed every six months.



<a id="fig-23-2"></a>

![Each part of the plan has its own rhythm](../../assets/diagrams/rendered/ch23-rhythm.png)

*Figure 23.2: Each part of the plan has its own rhythm*



<a id="sec_23_2_1"></a>

### 23.2.1 Different Rhythms

**Definition.** Planning rhythms are the different intervals at which vision, strategy, roadmap and work are reviewed.

**Purpose.** They prevent everything from being questioned at once, or nothing at all.

**What it includes.** The table shows typical intervals. The upper levels change rarely, and the lower ones often. A change at a lower level does not require a debate on the levels above it. A change at an upper level is announced and explained. Reviews take place even if nothing seems to have happened. Their most frequent result is the confirmation of the plan, and this has value.

<a id="tbl-23-1"></a>



Table 23.1: Review rhythms by level

| Level | Interval | Question |
|:---|:---|:---|
| Principles and red lines | Two to three years | Do they still express who we are? |
| Strategy on one page | Yearly | Are focus and ambition still right? |
| Roadmap for three years | Every six months | Do steps and order still fit? |
| Portfolio | Quarterly | What do we begin, extend, stop? |
| Work of the teams | Weeks | What do we learn next? |



**Why it is needed.** After every new model, someone asks for a new strategy. If it concerned the strategy, the old one was a list of products. Conversely, a team that must wait a year for permission to change a prompt is governed at the wrong level. Different rhythms take pressure off both.

<a id="sec_23_2_2"></a>

### 23.2.2 Assumptions and Triggers

**Definition.** Planning assumptions are statements on the future on which a plan rests, and triggers are observable events that call them into question.

**Purpose.** They make a plan verifiable and its revision unemotional.

**What it includes.** Five to eight assumptions, for example: “The price per request falls by at least a quarter each year”. “Customers accept answers from an assistant if a person can be reached”. “We can hire two evaluation specialists a year.” For each: evidence, observer, trigger, consequence. Assumptions are written down before the plan is approved. When a trigger occurs, a conversation takes place within four weeks. The conversation can also confirm the plan.

**Why it is needed.** Plans fail less because of poor execution than because of unspoken assumptions. If they are written down, a change is not an admission of error. An assumption has not been confirmed, and this was foreseen. The sentence “we were wrong” becomes “trigger three has occurred”.

<a id="sec_23_2_3"></a>

### 23.2.3 Transition Architectures

**Definition.** A transition architecture is a stable intermediate state on the way to the target architecture that already brings benefit.

**Purpose.** It divides a long change into steps that can be survived.

**What it includes.** Two to four states for three years. Each is described by what is possible in it, which building blocks exist and which old ones have been removed. Each can remain in place for longer if money or priorities change. Removal is part of the step. Dependencies on other programmes, such as the data platform or a new merchandise system. The concept is described in [Section 16.4 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-transition-architectures). For AI, the states should not name models but capabilities.

**Why it is needed.** A target picture for the third year is a sketch at best. A next stable state in nine months can be planned. If the enterprise stops there because the economic situation deteriorates, it must have something that works. Half a platform without users is not an intermediate state. It is a loss.

<a id="sec_23_2_4"></a>

### 23.2.4 Options Instead of Predictions

**Definition.** A strategic option is a small investment that keeps a later possibility open without deciding on it today.

**Purpose.** It permits action under uncertainty.

**What it includes.** Examples: test cases for a language that will perhaps be needed. A contract with a second provider and a low minimum volume. One employee who learns to operate models in-house. Interfaces that agents of customers could use. For each option: price, date of expiry, condition for exercising it. An upper limit for the total, for instance 5% of the AI budget. Options that are not exercised are not failures.

**Why it is needed.** Decisions of the type “everything or nothing” lead to paralysis. An option costs little and buys time and knowledge. When the retailer needed a European provider for its most sensitive uses, the contract, test cases and a comparison already existed. They had cost 14,000 euros and had appeared superfluous for a year.

<a id="sec_23_2_5"></a>

### 23.2.5 Communicating Changes

**Definition.** Change communication explains to those concerned what is altered in the plan, why, and what it means for them.

**Purpose.** It preserves trust in a plan that is regularly revised.

**What it includes.** After every review: what stays, what changes, for which reason. First a personal conversation with those whose work ends or is postponed. Appreciation of what was learned. No secret changes in a new version of the document. The previous versions remain accessible. Explanation of the rhythm: the next review is in six months. Until then the plan applies, and requests are collected.

**Why it is needed.** Teams can live with changes and not with surprises. If three priorities are altered silently, everyone waits with the fourth, since it will probably change as well. The announcement “nothing changes” also deserves an e-mail. It gives people six months of peace in which to work.

**Example.** In the yearly review, the board discussed whether the retailer should extend its strategy to AI for purchasing negotiations. Two suppliers had presented impressive demonstrations. The page with the assumptions helped. One stated: “Our advantage arises where we know the customer better than others do.” Negotiations did not belong there. The board bought an option instead, a test with one product group for 30,000 euros. The strategy remained unchanged for a second year. In the corridor afterwards, one member said: “It is surprisingly pleasant not to have to change everything.”

> [!WARNING]
>
> ### Common Pitfall
>
> A roadmap as a promise. The plan for the third year is presented with months and amounts. In the first year, reality deviates, and from then on energy goes into explanations. Make precision decrease with distance: weeks for the next quarter, quarters for the year, direction and conditions beyond that.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to react when an important assumption no longer holds.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Confirm the plan with a new reason | The effect is small, or another path leads to the goal | Stability; danger of self-deception |
> | Adapt the roadmap, keep the strategy | Order or means are affected | Usual case; teams need an explanation |
> | Revise the strategy outside the rhythm | Focus or ambition is affected | Necessary and expensive; rarely more than once in years |

<a id="sec-model-platform-change"></a>

## 23.3 Managing Model and Platform Change

In the course of a year, almost every model that an enterprise uses is replaced or altered. This is not a disturbance but the normal state. This section turns it into planned work.

At system level, the *AI Systems Architecture Handbook* covers knowing the end date of a model in [Section 23.1.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch23-evolving-ai-systems.md#sec_23_1_1). For engineering teams, the *AI Software Engineering Handbook* covers pinning versions and changing tools in engineering in [Section 23.4](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch23-adopting-and-evolving-the-practice.md#sec-tool-model-change). <a href="#fig-23-3">Figure 23.3</a> shows that every use is tested with its own cases before a renewal, and that the result decides between changing, adapting or replacing it.



<a id="fig-23-3"></a>

![Renewal as a repeatable procedure](../../assets/diagrams/rendered/ch23-renewal.png)

*Figure 23.3: Renewal as a repeatable procedure*



<a id="sec_23_3_1"></a>

### 23.3.1 A Calendar of Change

**Definition.** The renewal calendar lists foreseeable changes to models, platforms, contracts and standards, with date and affected uses.

**Purpose.** It makes visible how much renewal lies ahead and when.

**What it includes.** End of support of each model version. Contract periods and notice dates. Announced changes of the platform. Duties under new laws. Own standards with their review dates. For each entry, the affected uses from the register and an estimate of the effort. A view over 18 months. Collision with peak seasons, in which nothing may be changed. The platform team maintains it, and the portfolio review uses it.

**Why it is needed.** Each individual date is known to someone. The purchaser knows the contract, the platform team the version and the store manager the season. Only in a common calendar does it become visible that all three meet in October. The calendar requires one day to create and one hour a month to maintain.

<a id="sec_23_3_2"></a>

### 23.3.2 The Renewal Procedure

**Definition.** The renewal procedure is a standardized sequence for replacing a model or another component in all affected uses.

**Purpose.** It makes change predictable, quick and safe.

**What it includes.** Automatic test of all uses with the new version (<a href="ch16-shared-ai-platform-strategy.md#sec-shared-ai-platform-strategy">Chapter 16</a>). Division into three groups: equal or better, adaptation necessary, not suitable. For the first group: change in stages with observation. For the second: adaptation by the team, with help. For the third: alternative or exception. Comparison of behaviour, not only of averages: length, tone, refusals, language. Way back for at least four weeks. Completion only when the old version is no longer used anywhere.

**Why it is needed.** The first change of model at the retailer took a quarter and occupied seven teams. The fifth took five weeks and occupied three. The technology had not become simpler. The enterprise had learned to do the same thing repeatedly. This ability is worth more than any individual model.

<a id="sec_23_3_3"></a>

### 23.3.3 Capacity for Renewal

**Definition.** Renewal capacity is the share of time and money reserved for keeping existing uses up to date.

**Purpose.** It prevents renewal from displacing planned work, or planned work from displacing renewal.

**What it includes.** An amount in the plan: 20% to 25% of the capacity of use teams has proved realistic for the retailer. Part of the running costs in every business case (<a href="ch04-ai-value-economics-and-funding.md#sec-ai-value-economics-funding">Chapter 4</a>). Assignment to a team, for uses without active development too. Higher in years with major changes. If it is not needed, it goes to debt reduction (<a href="ch20-architecture-governance-for-ai.md#sec-architecture-governance-ai">Chapter 20</a>). The share grows with the number of uses, unless common components reduce the effort.

**Why it is needed.** Each new use adds a small permanent task. With five, nobody notices. With 25, half of the teams are occupied with maintenance, and the board wonders why nothing new is happening. If the share has been visible from the beginning, the board can make a decision: fewer uses, better platform or more people.

<a id="sec_23_3_4"></a>

### 23.3.4 Changing the Platform Itself

**Definition.** Platform evolution replaces or extends shared components while uses continue to operate.

**Purpose.** It keeps the foundation modern without endangering what stands on it.

**What it includes.** Stable interfaces above, exchange below. New components first with one use. Parallel operation with a fixed end. Automated change for uses as far as possible. Decision for each component: maintain, replace with a purchased service or retire. Observation of the market, because functions that had to be built three years ago can now be bought. A yearly question: what would we no longer build ourselves today?

**Why it is needed.** Platform teams are proud of their components, and rightly so. This makes it difficult to give them up. The retailer had built its own evaluation tool, since none existed. Two years later, a purchased one was better. The change took four months, and the test cases could be taken along. They had never been in the tool’s own format.

<a id="sec_23_3_5"></a>

### 23.3.5 Retiring Uses

**Definition.** Retirement of a use is its planned end, including data, access, contracts and knowledge.

**Purpose.** It frees capacity and removes risk.

**What it includes.** Reasons: little benefit, better alternative, changed law, end of a contract. Decision in the portfolio review. Information to users with an alternative. Shutdown of access, identity and agents. Deletion or storage of data according to rules. Test cases and lessons are preserved. Entry in the register as “ended”, with a reason. Target: one use ends for every three that begin. A small acknowledgement for the team that brings its use to a good end.

**Why it is needed.** Beginning is celebrated and ending is avoided. After three years, there are uses with four users, a full set of duties and an owner who would like to do something else. The retirement of six such uses saved the retailer as much capacity as two new employees would have brought.

**Example.** For the fifth change of model, the retailer measured the effort for the first time. The nightly test of 3,900 cases showed that 16 of 21 uses were equal or better. They were changed within two weeks, in three stages. Four needed adapted instructions, and most of this work was the removal of old patches. One, the invoice reader, became worse with handwriting and kept the previous version until its end of support. The total was 47 days, compared with 190 days for the first change, which had concerned only seven uses.

> [!WARNING]
>
> ### Common Pitfall
>
> Always changing immediately. A new version is better on average, so all uses are switched in the same week. The complaints come from the ten percent for which it is worse. Change in groups, begin with uses that have good test cases, and leave out weeks in which the business cannot tolerate disturbances.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the rhythm for changing models.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | At every new version | Strong automation, few uses | Always current; permanent disturbance |
> | Twice a year, on fixed dates | Many uses, seasonal business | Plannable; some months behind |
> | Only at end of support | Stable tasks, regulated uses | Little work; large jumps, date set by others |

<a id="sec-learning-incidents-experiments"></a>

## 23.4 Learning From Incidents and Experiments

Two enterprises can have the same experiences, and only one becomes better through them. The difference lies in how experience is recorded, shared and used. This section describes simple means for this. <a href="#fig-23-4">Figure 23.4</a> shows that a lesson is useful only when it changes a default, so that a new team without the history does not repeat the error.



<a id="fig-23-4"></a>

![Experience becomes useful when it changes a default](../../assets/diagrams/rendered/ch23-learning.png)

*Figure 23.4: Experience becomes useful when it changes a default*



<a id="sec_23_4_1"></a>

### 23.4.1 Collecting Experience

**Definition.** An experience collection holds short, searchable descriptions of what was tried, what happened and what follows.

**Purpose.** It makes the knowledge of individuals available to all.

**What it includes.** One form for incidents, tests, reviews and completed projects: situation, action, result, cause, recommendation. Half a page. Assignment to patterns and capabilities. Written by those involved, edited by one person. Accessible through the standards assistant (<a href="ch20-architecture-governance-for-ai.md#sec-architecture-governance-ai">Chapter 20</a>), so that experiences appear when somebody is planning something similar. Contradictory experiences are welcome. A yearly review removes what is outdated.

**Why it is needed.** Projects end with a file of 60 slides that is never opened again. The next team asks a colleague, if it knows whom. Half a page, found at the right moment, is worth more. The third most frequent question to the retailer’s assistant is: “Has anyone tried this before?”

<a id="sec_23_4_2"></a>

### 23.4.2 From Lesson to Default

**Definition.** Institutional learning turns an experience into a changed default, such as a template, check, contract clause or training exercise.

**Purpose.** It makes learning independent of memory.

**What it includes.** Question after each incident: what must be different so that a new team that knows nothing of this cannot make the same error? Order of effectiveness: impossible through technology, prevented by a check, suggested by a template, described in a text. The lesson is complete only when a default has changed. Responsibility and date. The list of changed defaults is part of the quarterly report. It is the most honest measure of learning.

**Why it is needed.** “We raised awareness among all those involved” is the most common conclusion after incidents. Six months later, a third of those involved have changed departments. A mandatory field, a clause or a blocked configuration does not change departments. Every failure scenario in this book ends with one, for this reason.

<a id="sec_23_4_3"></a>

### 23.4.3 Experiments That Teach

**Definition.** A learning experiment is a limited test with a question whose answer changes a decision, whatever the result.

**Purpose.** It produces knowledge and not only prototypes.

**What it includes.** Question and possible answers before the start, each with its consequence. The smallest test that can distinguish between them. Limit on time and money. Measurement, not impression. Conclusion on the day of the end: continue, stop, ask differently. A share of the budget for experiments whose result is uncertain (<a href="ch02-ai-strategy-and-ambition.md#sec-ai-strategy-and-ambition">Chapter 2</a>). A success rate of 30% to 50%. Above that, the enterprise is testing what it already knows.

**Why it is needed.** Pilots are often demonstrations with an open end. They are “successful” because failure was not defined, and they are not continued because success was not defined either. An experiment with a clear question ends after six weeks with an answer. “No” is one, and it is often the more valuable.

<a id="sec_23_4_4"></a>

### 23.4.4 Learning With Others

**Definition.** External learning exchanges experience with other enterprises, suppliers, universities and authorities.

**Purpose.** It extends one’s own experience at low cost.

**What it includes.** A circle of four to eight enterprises without direct competition, twice a year, with confidentiality and concrete cases. Public databases of AI incidents as a source for one’s own exercises. Participation in standardization or associations, where a subject is important. Feedback to suppliers with evidence. Talks by employees on failures too. Clear rules on what may be shared. Preparation: one question that the enterprise really wants to have answered.

**Why it is needed.** An enterprise experiences three or four serious incidents of its own, and there are hundreds in public descriptions. Exercises with foreign cases cost nothing and have a surprising effect. In the retailer’s exercise “What would have happened with us?”, four of six cases would have happened in the same way.

<a id="sec_23_4_5"></a>

### 23.4.5 A Culture That Permits Learning

**Definition.** A learning culture is an environment in which errors, doubts and results that contradict expectations are expressed openly.

**Purpose.** It ensures that information reaches those who can act.

**What it includes.** Managers who speak about their own errors first. Thanks for bad news. Separation of learning and evaluation of performance. Time for reviews, in calm periods too. Honest communication on stopped projects. Attention to quiet voices: the store manager with the pencil (<a href="ch19-enterprise-agent-architecture.md#sec-enterprise-agent-architecture">Chapter 19</a>) and the head of store operations without a place on the distribution list (<a href="ch22-metrics-and-board-reporting.md#sec-metrics-board-reporting">Chapter 22</a>). Contradiction as a role: in every important decision, one person looks for reasons against it.

**Why it is needed.** In all examples of this book, somebody knew of the problem before it became large. A clerk, a manager or a customer had seen it. The question was never whether the knowledge existed. It was whether there was a path from this person to a decision, and whether it was safe to use it.

**Example.** At the end of the third year, the retailer evaluated its 22 AI incidents of classes 2 and 3 together. Not one had been caused by a “bad model” alone. Fourteen had arisen at a transition: between two teams, two systems or two agents. In nine cases, a rule had been followed and had not fitted. In 17, an employee had noticed something earlier. The enterprise changed its training for owners. It had taught mainly the properties of models. Now, half of it deals with transitions, and with the question “Who will notice it first, and whom will they call?”

> [!WARNING]
>
> ### Common Pitfall
>
> Learning as an event. Once a year, there is a workshop on “lessons learned” with coloured cards. The photos are stored. Learning takes place in small steps, soon after the experience, with a changed default as the result. If the workshop takes place, let it examine only one question: which defaults did we change?

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how openly the enterprise speaks about AI failures.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Only among those involved | Legal proceedings, protection of people | Discretion; others repeat the error |
> | Within the whole enterprise, without names | Normal case | Broad learning; needs careful description |
> | Publicly, in talks or databases | Resolved case, confident culture | Trust and exchange; coordination with legal needed |

<a id="sec-ai-emerging-directions"></a>

## 23.5 Emerging Directions

Predictions about AI age badly, and this section contains none. It describes developments that were visible at the end of 2026 and asks in each case what an enterprise can sensibly do. The table at the end of the section can be adapted and extended.

At system level, the *AI Systems Architecture Handbook* covers longer tasks, small models and agents meeting agents in [Section 23.5](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch23-evolving-ai-systems.md#sec-emerging-directions-systems). For engineering teams, the *AI Software Engineering Handbook* covers emerging directions in software engineering with agents in [Section 23.5](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch23-adopting-and-evolving-the-practice.md#sec-emerging-directions). <a href="#fig-23-5">Figure 23.5</a> shows that models, prompts and products change quickly behind a thin layer, while test cases, maintained knowledge and judgement keep their value.



<a id="fig-23-5"></a>

![What changes quickly, and what remains valuable](../../assets/diagrams/rendered/ch23-durable.png)

*Figure 23.5: What changes quickly, and what remains valuable*



<a id="sec_23_5_1"></a>

### 23.5.1 More Autonomy

**Definition.** Increasing autonomy means that AI systems perform longer and more complex tasks with fewer intermediate steps by people.

**Purpose.** Considering it early helps to develop control together with capability.

**What it includes.** Observable signs: agents work for hours instead of minutes, use many tools and hand tasks to each other. Open questions: reliability over many steps, responsibility, cost, security. The *International AI Safety Report 2026* describes both the progress and the gaps in evidence. Sensible preparation: mandates, control points and a registry (<a href="ch19-enterprise-agent-architecture.md#sec-enterprise-agent-architecture">Chapter 19</a>), interfaces with business meaning, reversible actions. These help regardless of how quickly autonomy increases.

**Why it is needed.** The step from ten minutes to ten hours is not only a matter of quantity. No person can watch for ten hours. Supervision must move from observing each step to setting limits, checking results and sampling. Whoever has learned this with small agents is prepared for larger ones.

<a id="sec_23_5_2"></a>

### 23.5.2 Smaller, Specialized and Local Models

**Definition.** Local and specialized models are smaller models for specific tasks that run in the enterprise’s own environment or on devices.

**Purpose.** Observing them keeps options open on cost, data protection and independence.

**What it includes.** Advantages: low cost per request, speed, function without a connection, data stays local. Limits: less general capability, distribution to many devices, maintenance of many versions. Possible places at the retailer: handheld devices in stores, cameras for shelves, cash desks. Preparation: test cases per task, a gateway that also knows local models, and a process for distributing updates to 220 stores. The decision follows the use and not the trend.

**Why it is needed.** Architecture that knows only large models in distant data centres excludes part of the solutions. Conversely, a model on 1,000 store devices is a version that must be updated 1,000 times. The ability to distribute, observe and withdraw is the actual prerequisite. Most enterprises have it for cash desks and not yet for models.

<a id="sec_23_5_3"></a>

### 23.5.3 AI Between Enterprises

**Definition.** Inter-enterprise AI describes agents and models of different organizations that exchange information and conclude transactions.

**Purpose.** It directs attention to interfaces, contracts and trust beyond the enterprise.

**What it includes.** Agents of customers that compare and buy. Agents of suppliers that negotiate dates. Protocols are being created (<a href="ch19-enterprise-agent-architecture.md#sec-enterprise-agent-architecture">Chapter 19</a>), and legal questions on declarations by agents are being discussed. Preparation: correct, machine-readable information on products, limits for automatic agreements, identity of partners, proof of who promised what. A pilot with one trusted partner. Observation of one’s own dependence: will a few intermediaries stand between the enterprise and its customers?

**Why it is needed.** The retailer has spent 20 years making its web shop attractive to people. An agent does not see the pictures. It compares price, date of delivery and reliability. If this kind of customer grows, other qualities will count. Those which can be proved by data have an advantage, and this work can begin today.

<a id="sec_23_5_4"></a>

### 23.5.4 Development of Rules and Standards

**Definition.** Maturing regulation is the transition from new general laws to concrete standards, court decisions and supervisory practice.

**Purpose.** Expecting it allows investment in durable evidence.

**What it includes.** More harmonised standards for the <span data-source="eu-regulation-2024-1689">AI Act</span>. First decisions by authorities and courts. Revisions of frameworks: NIST published a first public draft of version 2.0 of its risk management framework in December 2026. Its title is *Super Intelligence Risk Management Framework* (SI RMF 2.0). US agencies now use this term for artificial intelligence. More requirements by customers and insurers. Different directions in different regions. Preparation: evidence from operation, modular controls with a mapping (<a href="ch14-responsible-ai-policies-and-controls.md#sec-responsible-ai-controls">Chapter 14</a>), and a register that can answer new questions. A yearly budget for adaptation.

**Why it is needed.** The first wave asked for documents, and the next one will ask for effects. An authority will not only want to see that supervision is provided for. It will ask how many errors it discovered. Enterprises that already know this number for their own reasons will answer in one sentence.

<a id="sec_23_5_5"></a>

### 23.5.5 What Remains

**Definition.** Durable assets are the parts of an enterprise’s AI work that keep their value when technology changes.

**Purpose.** They show where investment is safest.

**What it includes.** The table contrasts them with short-lived ones. Durable: knowledge with owners, test cases, clear decisions and limits, clean interfaces, people who can judge results, trust of customers and employees. Short-lived: prompts, frameworks, product selection, tricks for the weaknesses of today’s models. Short-lived things are necessary, and they should be cheap. A simple check for each investment: what of this will still help us if the model is replaced by one twice as good?

<a id="tbl-23-2"></a>



Table 23.2: What is short-lived and what is durable

| Short-lived | Durable | Consequence |
|:---|:---|:---|
| Model and version | Test cases | Own the tests, rent the model |
| Prompt | Knowledge with owners | Improve sources before wording |
| Framework or product | Interfaces with business meaning | Encapsulate the product |
| Rule in a law’s first version | Register, tiers, evidence | Build controls that serve many rules |
| Skill with one tool | Judgement about results | Train evaluation and not operation |



**Why it is needed.** In a field that moves so quickly, the temptation is great to invest nothing until it calms down. It will not calm down. The table shows that waiting is not necessary either. Much of the most important work can be done today, and it will not become obsolete.

**Example.** In a workshop, the retailer examined its AI expenses of the past two years with the question of what would remain. About 45% had gone into short-lived things, such as licences and adaptations to products. Another 20% was training for tools that no longer existed in this form. The remaining 35% had created durable assets: 3,900 test cases, knowledge areas with owners, interfaces, the control catalogue. The board set no target for the ratio. It asked that the figure be shown in every budget. In the following year, it was 52%, without any instruction.

> [!WARNING]
>
> ### Common Pitfall
>
> Waiting for maturity. “In two years, this will be a standard function.” This is often true for technology. Knowledge without owners, processes without measurement and employees without practice will not be standard functions. Use the time in which the technology matures for the part that no supplier can deliver.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to deal with an emerging direction whose importance is unclear.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Observe, with a trigger and an observer | Effect unclear, no early advantage | Almost free; discipline is needed |
> | Buy an option with a small test | Possible effect on the focus | Knowledge and time; limited cost |
> | Invest in the durable prerequisite | Several directions need the same thing | Benefit in any case; less visible than a pilot |

<a id="sec-three-year-ai-roadmap"></a>

## 23.6 Worked Example — A Three-Year AI Roadmap

**Context and constraints.** At the end of the second year, the retailer planned the next three. The strategy had been confirmed, with order service, forecasting and product content as focus. The budget remained at 3.0 million euros a year. The marketing department expected the shopping assistant in the spring of the third year. The new rules for high-risk systems were to apply from December 2027. Twenty-one uses were in operation or in introduction. The board wanted a plan on two pages that would survive a change of technology.

**Alternatives considered.** The enterprise AI architect proposed three forms.

<a id="tbl-23-3"></a>



Table 23.3: Options considered for the three-year roadmap

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Detailed plan for three years | Clear commitments | Rejected: precise only for the first nine months |
| Vision and quarterly planning only | Maximum flexibility | Rejected: data and platform work need longer preparation |
| Three stable states with conditions | Direction and room for learning | Chosen |



**Outcome.** Each state describes capabilities, a business result and the condition for the next one.

<a id="tbl-23-4"></a>



Table 23.4: The three states of the AI roadmap

| State | Capabilities | Business result | Condition for the next state |
|:---|:---|:---|:---|
| 1 Reliable, month 9 | Second model exercised by region, evidence by default, shopping assistant for two categories | 50% of order contacts solved | Repeated contact below 10% |
| 2 Connected, month 21 | Agents in stores and logistics with mandates, one source of product knowledge for all categories | Food waste a fifth lower | Interactions tested, supervision above 85% |
| 3 Open, month 36 | Agents of partners and customers, local models where useful | To be determined in month 18 | Not applicable |



For the third state, only direction, two options and four assumptions were written down. The board had wanted more detail at first. It agreed when the architect showed the plans from three years earlier, none of which had contained a language model. <a href="#fig-23-6">Figure 23.6</a> shows the three states with their conditions for moving on, and the renewal line below them that reserves 22% of capacity throughout.



<a id="fig-23-6"></a>

![Three states, with the renewal line that was added later](../../assets/diagrams/rendered/ch23-retailer-roadmap.png)

*Figure 23.6: Three states, with the renewal line that was added later*



**Costs and measures.** The development of the roadmap took 44 days, distributed over eight weeks and 31 participants. State 1 was reached after ten months instead of nine. The value of 50% was missed, with 47% and repeated contact of 8%. The board considered this a success, because it now trusted the number.

**Failure scenario.** By July of the third year, three messages had arrived. In April, the main provider had announced the end of a model version for 31 October, and the version list contained the date. In July, the gateway’s supplier announced a new major version, with support for the old one until the end of the year. The contract for the evaluation tool ended in November. Each message had been expected in some form, and each had an owner.

Only in the portfolio review in September did someone place them side by side. Eleven uses were affected by the first, all 21 by the second, and the third affected the instrument needed to test the other two. From 1 November, a change freeze for the Christmas season applied. Around 160 days of work had to be done within six weeks. The same people were to extend the shopping assistant to all categories. The roadmap of two pages contained 26 items. Not one was a renewal.

The enterprise made a choice instead of trying to do everything. The extension of the shopping assistant was postponed until February. The contract for the evaluation tool was extended by six months, at an additional cost of 22,000 euros. The model was changed in time for ten uses. For the eleventh, the search in contract terms, the team had only 40 old test cases. It was switched off during the Christmas season, and purchasers read the contracts themselves again. The marketing director, who had to wait for the shopping assistant, was not pleased and said so.

In January, the roadmap received a third line across all states, with the name “Renewal”. It shows the calendar from <a href="#sec-model-platform-change">Section 23.3</a> and reserves 22% of capacity. New subjects may only use what remains above it. At first, it looked as if the enterprise were achieving less. In the following autumn, two model versions and one product were replaced without anyone outside the teams noticing. The enterprise AI architect mentioned it in the quarterly report, under “Most important change”, with one sentence: “Nothing happened, and it was planned.”

> [!NOTE]
>
> ### Review Checklist — Evolving the Enterprise AI Architecture
>
> - □ Each field of observation has a responsible person and leads to decisions.
> - □ New technology is judged with the enterprise’s own test cases.
> - □ Principles, strategy, roadmap and portfolio have different rhythms.
> - □ Assumptions are written down, with triggers that belong to roles.
> - □ Each state of the roadmap is stable and brings benefit by itself.
> - □ A common calendar shows renewals, contracts, laws and peak seasons.
> - □ Capacity for renewal is reserved before new work is planned.
> - □ Uses are retired as deliberately as they are begun.
> - □ Every lesson has changed a default.
> - □ The share of investment in durable assets is known.

<a id="sec_23_7"></a>

## 23.7 Chapter Review

<a id="sec_23_7_1"></a>

### 23.7.1 Key Takeaways

- Most signals can be ignored if it is clear which assumptions matter.
- Strategy, roadmap and work need different rhythms of revision.
- Changing models is routine work with a calendar, a procedure and a budget.
- Each additional use creates a permanent need for renewal.
- A lesson has been learned when a default has changed.
- Test cases, knowledge, limits and judgement outlast every model.
- An enterprise is mature when a change of technology is an unspectacular event.

<a id="sec_23_7_2"></a>

### 23.7.2 Review Questions

1.  Which question helps to separate a relevant development from noise (<a href="#sec-ai-horizon-scanning">Section 23.1</a>)?
2.  Why should assumptions be written down before a plan is approved (<a href="#sec-revising-ai-strategy">Section 23.2</a>)?
3.  What distinguishes the fifth change of model from the first (<a href="#sec-model-platform-change">Section 23.3</a>)?
4.  When is a lesson from an incident really complete (<a href="#sec-learning-incidents-experiments">Section 23.4</a>)?
5.  Which line was missing in the roadmap, and why had nobody noticed it (<a href="#sec-three-year-ai-roadmap">Section 23.6</a>)?

<a id="sec_23_8"></a>

## 23.8 Further Reading

<!-- library:further-reading ch23 -->

- Stanford Institute for Human-Centered AI. *Artificial Intelligence Index Report 2026*. April 2026.
- Bengio, Y. et al. *International AI Safety Report 2026*. February 2026.
- National Institute of Standards and Technology. *SI RMF 2.0*. NIST SP 2400-101, initial public draft, December 2026.
- Republic of Korea. *Framework Act on the Development of Artificial Intelligence and the Creation of a Foundation for Trust* (AI Basic Act), in force since January 2026. English translation by the Korea Legislation Research Institute.
- State of Colorado. *Senate Bill 26-189*, 2026, replacing *Senate Bill 24-205*.
- Sculley, D. et al. “Hidden Technical Debt in Machine Learning Systems”. *Advances in Neural Information Processing Systems* 28, 2015.
- Cunningham, W. “The WyCash Portfolio Management System”. *OOPSLA ’92 Experience Report*, 1992.

<!-- /library -->

---

← [22. Metrics and Board Reporting](ch22-metrics-and-board-reporting.md) · [Contents](../../README.md) · [Conclusions](../back-matter/conclusions.md) →
