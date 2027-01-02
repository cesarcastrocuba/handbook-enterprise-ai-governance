← [4. AI Value, Economics and Funding](ch04-ai-value-economics-and-funding.md) · [Contents](../../README.md) · [6. Portfolio Prioritization and Roadmap](ch06-portfolio-prioritization-and-roadmap.md) →

<a id="sec-use-case-discovery-intake"></a>

# 5. Use-Case Discovery and Intake

Every enterprise has more ideas for AI than it can test, and few of them describe a problem. They arrive as product names, as demonstrations seen at a conference or as a wish to “do something with agents”. Meanwhile the best opportunities remain unmentioned, because the people who know them do not think of their daily trouble as a use case. This chapter builds the front door of the portfolio. It shows how to look for uses where value is created. It describes each one on a single page that a stranger can judge. It sets up an intake that answers within days, and it takes seriously the most valuable answer of all: that AI is not needed. It ends with experiments that are designed to be stopped. In the final example, the retailer sorts thirty-one proposals and sends eighteen of them to a test.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Ideas for AI arrive through many channels, and nobody has the complete list.
> - Most proposals name a tool, and few name a problem.
> - Business units wait months for an answer, or start without asking.
> - Pilots continue because no one agreed when they should end.
> - You suspect that some proposals need a rule, a form or a report instead of a model.

> [!TIP]
>
> ### Key Takeaway
>
> Look for uses in value streams and decisions, not in product catalogues. Describe each one on one page, in terms of a task, an error and an owner. Answer quickly, with reasons. Test uncertain ideas on real cases, with the stop criterion written first.

<a id="sec-finding-use-cases"></a>

## 5.1 Finding Use Cases in Capabilities and Value Streams

The origin of a proposal says a lot about its chances. Ideas that start from a process with a known problem already have an owner, a baseline and a reason. Ideas that start from a technology must find all three afterwards. This section describes five sources and how to use each one well. <a href="#fig-5-1">Figure 5.1</a> shows that ideas come from five different places, and that each is first translated into a task and a problem before it joins the single list.



<a id="fig-5-1"></a>

![Five sources of ideas that lead to one list](../../assets/diagrams/rendered/ch05-sources.png)

*Figure 5.1: Five sources of ideas that lead to one list*



<a id="sec_5_1_1"></a>

### 5.1.1 Walking the Value Stream

**Definition.** Walking the value stream means following one stream from trigger to result. Steps are marked where a prediction, a text, a search or a decision limits speed or quality.

**Purpose.** It finds opportunities in proportion to their importance for the customer.

**What it includes.** A value stream map, which many enterprises already have ([Section 9.1 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch09-value-streams-processes-and-organization.md#sec-value-streams)). For each step: waiting time, error rate, volume and the information that people look up. A visit to the place where the work is done, with the people who do it. A mark for each step at which someone reads, compares, estimates or writes. Only then a discussion about technology.

**Why it is needed.** Workshops held in a meeting room produce ideas about the work that managers can see. The expensive steps are often invisible from there. In a warehouse, it may be the twenty minutes spent each morning on deciding which supplier to call first.

<a id="sec_5_1_2"></a>

### 5.1.2 Listing Decisions

**Definition.** A decision inventory lists the recurring decisions of a domain, with their frequency, the information used and the cost of a wrong choice.

**Purpose.** It locates the places where better predictions would change what the enterprise does.

**What it includes.** The table shows an extract for fresh food in the retailer’s stores. The inventory applies the economic view of <a href="ch02-ai-strategy-and-ambition.md#sec_2_3_2">Section 2.3.2</a>: cheap prediction adds value to the decisions that wait for it. A decision that is frequent, depends on a guess and can be checked later is a promising candidate.

<a id="tbl-5-1"></a>



Table 5.1: Listing decisions as a source of candidate uses

| Decision | Frequency | Based today on | Cost of a wrong choice |
|:---|:---|:---|:---|
| How much bread to bake before noon | Daily in each store | Experience of the baker | Waste or an empty shelf |
| When to reduce a price before expiry | Several times a day | Fixed times | Lost margin or waste |
| Which delivery to check in detail | Daily | Random choice | Undetected cooling faults |
| Whether to list a new product | Weekly, centrally | Buyer’s judgement and supplier data | Shelf space without sales |



**Why it is needed.** Processes hide decisions inside steps with neutral names, such as “prepare order”. Listing them directly reveals that a step contains four guesses, of which one matters.

<a id="sec_5_1_3"></a>

### 5.1.3 Asking the People Who Do the Work

**Definition.** Employee ideas are proposals from people who meet the problem in their daily work.

**Purpose.** They add detail and frequency that no central analysis can supply.

**What it includes.** An easy way to submit an idea in two minutes, by text or voice. Questions about the problem only: what takes too long, what goes wrong, how often. Help from a business analyst who turns a promising note into a complete description. A visible answer to everybody who wrote. Recognition for the person whose idea was used, and also for the person whose idea was tested and stopped.

**Why it is needed.** Campaigns for ideas often collect hundreds of entries and answer none. The next campaign collects thirty. The channel works only at the speed at which the enterprise can answer, so open it in one or two domains first.

<a id="sec_5_1_4"></a>

### 5.1.4 Handling Supplier and Technology Ideas

**Definition.** A technology-led idea starts from a capability that has become available, such as a supplier’s new feature or a stronger model.

**Purpose.** Handling these ideas on their own route uses the knowledge of suppliers without letting them set the agenda.

**What it includes.** A translation step before intake: which task in which value stream would change, and who asked for it? A quarterly review of new features in products that the enterprise already uses (<a href="ch01-enterprise-ai-foundations.md#sec-enterprise-ai-foundations">Chapter 1</a>). A short list of technical developments that would make a declined idea possible. A rule that a supplier’s reference customer is a contact to call and not evidence.

**Why it is needed.** New capabilities do create real opportunities that nobody in the business would have requested. Reading photographs of damaged goods was unrealistic ten years ago. The danger lies in the order of thinking. A feature that looks for a problem will always find one, usually a small one.

<a id="sec_5_1_5"></a>

### 5.1.5 Learning from Unapproved Use

**Definition.** Unapproved use is work that employees do with AI tools that the enterprise has not assessed.

**Purpose.** Read as a signal, it shows where demand is strong enough to break a rule.

**What it includes.** An amnesty during the first inventory, with the aim of learning and not of punishing. For each tool found: the task, the data that people entered, and the approved alternative that did not serve them. A decision for every one: approve, replace or block. Tasks that appear in several departments go to intake as one proposal.

**Why it is needed.** The nine unapproved tools in the retailer’s inventory pointed to four tasks: translating, summarizing, writing and cleaning up spreadsheets. Blocking the tools alone would have moved the tasks to private phones. The four tasks became one request for a general assistant with the right data terms.

**Example.** The retailer spent two days walking the stream “from order to delivery” with a planner, a driver and two service agents. The group marked 43 steps and found six candidates. The most useful one was unexpected. Agents were retyping delivery notes from three carriers into the order system, because each carrier used its own words for the same event. No workshop had ever mentioned it. Everybody assumed that somebody else knew.

> [!WARNING]
>
> ### Common Pitfall
>
> The idea contest. A campaign with a prize produces 200 ideas in two weeks, and most of them are variations of a chatbot. The organizers are overwhelmed and choose the ones that present best. Ask a few domains for problems, answer all of them, and widen the invitation when answers keep pace.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the main source of AI use cases.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Value stream analysis in focus domains | Strategy names the focus capabilities | Few, well-founded ideas; needs analysts and access to the work |
> | Open call to all employees | Intake can answer everyone within weeks | Wide view and goodwill; many small or duplicate ideas |
> | Review of supplier and technology news | Large product suites with frequent new features | Early knowledge; ideas need translation into tasks |

<a id="sec-describing-use-case"></a>

## 5.2 Describing a Use Case

Two people can discuss “an AI for returns” for an hour and mean different systems. One page of precise description prevents this and makes proposals comparable. The page is written in the language of the business. If it needs technical words to explain the benefit, the benefit is not yet clear.

At system level, the *AI Systems Architecture Handbook* covers the goal statement and the chain of measures in [Section 2.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch02-framing-the-problem-and-requirements.md#sec-use-case-to-goal). <a href="#fig-5-2">Figure 5.2</a> shows that judgement sits between the model’s output and the action, and that the measured outcome feeds back into the data and instructions.



<a id="fig-5-2"></a>

![The parts of a use: from input to outcome, with judgement between output and action](../../assets/diagrams/rendered/ch05-anatomy.png)

*Figure 5.2: The parts of a use: from input to outcome, with judgement between output and action*



<a id="sec_5_2_1"></a>

### 5.2.1 The One-Page Description

**Definition.** The one-page description is the standard form in which every proposal enters the portfolio.

**Purpose.** It gives reviewers the same facts about every idea in the same order.

**What it includes.** Eight entries, shown in the table. An honest “unknown” is acceptable at this stage and often useful, because it names what the experiment must find out. The page later becomes the first version of the use record in the inventory (<a href="ch12-ai-inventory-and-risk-tiering.md#sec-ai-inventory-risk-tiering">Chapter 12</a>).

<a id="tbl-5-2"></a>



Table 5.2: The one-page description of a proposed use

| Entry | Question | Weak answer | Useful answer |
|:---|:---|:---|:---|
| Problem | What goes wrong, for whom, how often? | “Returns are inefficient” | “One return in nine is sent to the wrong warehouse” |
| Task | What should the system do? | “Use AI for returns” | “Suggest the warehouse from photo and order” |
| Action | Who does what with the result? | “Automated” | “The store employee confirms or changes it” |
| Error | What happens if it is wrong? | “Accuracy will be high” | “The parcel travels twice, about 9 euros” |
| People | Who is affected? | “Users” | “Store staff; customers wait longer for refunds” |
| Data | What does the system need? | “Our data” | “Order line, two photos, returns rules” |
| Measure | What improves, from which baseline? | “Efficiency” | “Wrong routing falls from 11% to below 4%” |
| Owner | Who answers for value and harm? | “IT” | “Head of returns” |



**Why it is needed.** Long templates are completed by the best writers, not by the owners of the best ideas. Eight short answers take less than an hour. Most weak proposals reveal themselves while they are being written, and their authors withdraw them without any committee.

<a id="sec_5_2_2"></a>

### 5.2.2 Naming the Task

**Definition.** The task is the specific thing that the system does, expressed as a verb and an object.

**Purpose.** It determines which kind of technology fits, how quality can be measured and which risks are typical.

**What it includes.** Six basic tasks cover most enterprise uses. A complex use combines several, and each should be named and tested on its own.

<a id="tbl-5-3"></a>



Table 5.3: AI tasks, quality measures and typical risks

| Task | Example in retail | Typical quality measure | Typical risk |
|:---|:---|:---|:---|
| Predict | Demand for strawberries tomorrow | Forecast error against today’s method | Sudden change in behaviour |
| Classify | Topic of a customer message | Share of correct classes, by class | Rare classes ignored |
| Extract | Terms from a supplier contract | Fields correct and complete | Missing value filled with an invented one |
| Generate | Product description | Share usable without rewriting | Convincing false statement |
| Answer | Question about a delivery | Correct answer with its source | Outdated or unauthorized source |
| Act | Change a delivery address | Correct action, and no unwanted one | Action with real consequences |



**Why it is needed.** “Chatbot” describes a surface. Behind the same window, one system may answer from a leaflet and another may refund money. Their value, cost and risk tier have nothing in common. The verb makes the difference visible in the first line.

<a id="sec_5_2_3"></a>

### 5.2.3 Separating Output, Judgement and Action

**Definition.** The output is what the system produces. Judgement is the weighing of possible errors and benefits. Action is what happens next.

**Purpose.** The separation shows who decides, and it prevents an output from turning into a decision unnoticed.

**What it includes.** The “AI Canvas” of Agrawal, Gans and Goldfarb offers a compact structure with seven elements: prediction, judgement, action, outcome, input, training and feedback. For generative uses, replace “prediction” with “output” and “training” with “knowledge and instructions”. The remaining questions stay the same. What information arrives at the moment of decision? How will the enterprise learn whether the result was good?

**Why it is needed.** A fraud score of 0.8 decides nothing. Somebody has to choose whether 0.8 stops an order, and that choice weighs lost sales against losses from fraud. If the description does not mention the judgement, a developer will make it by choosing a default value. <a href="ch07-ai-in-the-business-architecture.md#sec-ai-business-architecture">Chapter 7</a> returns to decision rights in detail.

<a id="sec_5_2_4"></a>

### 5.2.4 People Affected and the Cost of Errors

**Definition.** People affected are all those whose situation can change through the output, whether they use the system or not. The cost of an error is its consequence for them and for the enterprise.

**Purpose.** This entry carries most of the information needed for a first risk tier.

**What it includes.** Groups, including the ones who never see the system, such as applicants or neighbours of a store. The worst credible error and the most frequent one, described separately. How the error would be noticed, by whom and how soon. Whether it can be reversed. The difference between the two types of error, since a wrongly blocked customer and a missed fraud have different victims.

**Why it is needed.** Proposals describe the normal case. Impact lives in the other cases. A sentence such as “a wrong allergen statement could cause serious harm, and nobody would notice before a complaint” changes the entire design. It costs nothing to write at the beginning.

<a id="sec_5_2_5"></a>

### 5.2.5 Data and Knowledge Needed

**Definition.** This entry lists the information that the system requires, its owner and its present condition.

**Purpose.** It detects the most common reason for delay before anybody has built anything.

**What it includes.** Sources by name, with the owner of each. Personal data and the reason for which it was collected. Quality as seen by someone who uses the source every week. For a generative use: the documents that contain the right answers, and whether they contradict each other. For a prediction: how many past cases with a known outcome exist. The name of a person who can open the door to all of this.

**Why it is needed.** “The data exists” is true for almost every proposal and says little. The owner may not have agreed, the format may be unreadable, or the outcome may never have been recorded. An hour with the person who uses it brings more clarity than a week of architecture diagrams.

**Example.** The first description for the returns idea read: “AI-powered smart returns using computer vision”. The analyst asked the head of returns to complete the eight entries. The problem turned out to be narrower. Only products sold by external partners went to the wrong warehouse, because their labels carried no warehouse code. The page then had a measurable error of 11% and a cost of 9 euros per mistake. It also contained the first hint that a code on the label might be enough.

> [!WARNING]
>
> ### Common Pitfall
>
> The solution written as a problem. “We lack a chatbot in the store app” is a sentence about a missing product. Ask what customers try to do today and where they fail. If nobody can answer, the next step is a day in a store and not a business case.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how much description to require at intake.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Two-minute note | Open channel for all employees | Low barrier; an analyst must complete the promising ones |
> | One page with eight entries | Standard for every proposal that asks for time or money | Comparable and quick; some entries remain unknown |
> | Full assessment before the first review | Uses that are clearly high-risk | Complete; discourages everything else if applied generally |

<a id="sec-intake-criteria-triage"></a>

## 5.3 Intake Criteria and Triage

Intake is the point where ideas meet the enterprise’s rules. Done badly, it is the place where they wait. This section describes a small process with one entrance, a few questions that can end the discussion early and a limited set of possible answers. Each answer comes with a reason and a date. <a href="#fig-5-3">Figure 5.3</a> shows that triage never ends in a vague yes: every proposal leaves with one of five answers and a provisional tier.



<a id="fig-5-3"></a>

![Triage: a few closing questions, then one of five answers](../../assets/diagrams/rendered/ch05-triage.png)

*Figure 5.3: Triage: a few closing questions, then one of five answers*



<a id="sec_5_3_1"></a>

### 5.3.1 One Entrance

**Definition.** One entrance means that every proposed AI use is submitted in the same place, whatever its origin, size or technology.

**Purpose.** It replaces the parallel forms of IT, security, privacy and procurement with a single first step.

**What it includes.** One form with the eight entries. Routes that lead to it from procurement, architecture reviews and the help desk. A small triage group with a representative of the business, an architect, a risk or privacy specialist and the owner of the AI platform. The group consults others only when an answer depends on them. Purchased features use the same entrance as systems built in-house.

**Why it is needed.** The *Enterprise Architecture Handbook* introduces intake in [Section 22.2](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-portfolio). Without a single entrance, a team completes the security form, waits, learns about the privacy form and waits again. At each desk the same questions appear in different words. The delay then becomes an argument for avoiding all of them. One entrance is a service to proposers and also the cheapest source for the inventory.

<a id="sec_5_3_2"></a>

### 5.3.2 Closing Questions

**Definition.** Closing questions are a few yes-or-no questions that can end the assessment of a proposal at once.

**Purpose.** They save effort on ideas that will not proceed in their present form.

**What it includes.** Five questions, asked in the order of the table. They need judgement only at the edges. A proposal that fails is returned with the question that it failed, so that the author can change it.

<a id="tbl-5-4"></a>



Table 5.4: Closing questions of intake

| Question | If the answer is no | Typical next step |
|:---|:---|:---|
| Is the use lawful and outside our red lines? | Refuse | Explain which rule applies |
| Does a business owner accept responsibility? | Return | Find an owner or withdraw |
| Is there a problem with a baseline? | Return | Measure for four weeks |
| Does it need AI at all? | Redirect | Fix the rule, form or process |
| Is there no existing use that covers it? | Merge | Join the existing use or proposal |



**Why it is needed.** Detailed scoring of every idea looks fair and consumes the time of the scarcest people. Most of it is spent on proposals that one question would have settled. At the retailer, almost a third of all proposals ended here, usually after less than ten minutes.

<a id="sec_5_3_3"></a>

### 5.3.3 A Limited Set of Answers

**Definition.** Triage ends with one of five answers: test, proceed directly, merge, defer or decline.

**Purpose.** A limited set forces a decision and lets proposers know where they stand.

**What it includes.** *Test* sends the use to an experiment with a budget and a question. *Proceed directly* applies to low-risk uses on approved tools, where a test would cost more than an introduction. *Merge* joins ideas that share a task. *Defer* names the missing condition, the role that watches it and the date of the next look. *Decline* gives the reason and, where possible, a better route to the same aim. The closing questions use the same five answers. A refusal and a redirection are recorded as *decline*, with the better route. A return is recorded as *defer*: its condition is the missing entry, and an analyst watches it.

**Why it is needed.** Unofficial answers do more harm than negative ones. “Interesting, let us stay in contact” means no to the speaker and yes to the listener. “Defer” without a condition is equally vague. <a href="ch02-ai-strategy-and-ambition.md#sec-ai-strategy-and-ambition">Chapter 2</a> showed what happens when a trigger belongs to nobody. A deferred proposal without an owner of its condition has been declined impolitely.

<a id="sec_5_3_4"></a>

### 5.3.4 A Provisional Risk Tier

**Definition.** The provisional tier is the first estimate of a use’s risk tier, made at triage from the one-page description.

**Purpose.** It sets the depth of the next step and warns early about obligations that take time.

**What it includes.** The tiers of the enterprise: prohibited, high-risk, elevated and minimal. The entries on people affected, errors and actions provide the evidence. Doubt leads to the higher tier until the design is known. For a provisional high-risk use, the assessment and its cost enter the plan immediately (<a href="ch13-ai-risk-and-impact-assessment.md#sec-ai-risk-impact-assessment">Chapter 13</a>). The tier is confirmed at design, because an idea does not yet show everything.

**Why it is needed.** A high-risk use may still be a good idea. It is a slower and more expensive one, and the proposer should learn that in the first week. In the opposite direction, a tier recorded as minimal lets a harmless idea start on Monday. Both effects need only a few minutes of attention at the right time.

<a id="sec_5_3_5"></a>

### 5.3.5 Answer Times and Reasons

**Definition.** The answer time is the number of working days between a complete description and a triage decision. The reason is the sentence that explains it.

**Purpose.** Together they decide whether people will use the entrance or walk around it.

**What it includes.** A published target, such as ten working days. A weekly or fortnightly session with a fixed date. A list, visible to all employees, with every proposal, its state and its reason. Access to that list for the people who will submit next. A measure of answer time in the report to the governance board, beside the number of funded uses.

**Why it is needed.** A visible list with reasons teaches better than a guideline. Authors learn from the seventh “returned: no baseline” what a baseline is. It also exposes the intake group to healthy pressure. If the list shows 26 waiting proposals and a median of nine weeks, the group is the problem.

**Example.** Before the change, an AI idea at the retailer met three forms and had a median wait of nine weeks. The new intake used one page and one meeting every two weeks with four people. In the first half-year the median was eight working days. Unexpectedly, the number of proposals did not explode. It fell slightly, because authors could see similar ideas on the list and contacted their colleagues instead.

> [!WARNING]
>
> ### Common Pitfall
>
> Intake as an approval marathon. To be safe, the form gains one question for each function that was once surprised. After a year it has 64 questions, and all of them are mandatory. Keep the entrance small, and let the provisional tier decide who asks further questions later.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who performs triage.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central group for all proposals | First year, or few proposals | Consistent and educational; limited capacity |
> | Domains with shared criteria | Domains have trained AI leads | Closer to the problem; samples must check consistency |
> | Self-service for minimal-risk uses on approved tools | Tiering is reliable and tools are pre-approved | Immediate; depends on honest and informed answers |

<a id="sec-when-ai-is-not-the-answer"></a>

## 5.4 When AI Is Not the Answer

The strongest intake groups are proud of the systems that they prevented. Some problems need a rule, some tolerate no error and some cannot be solved by any prediction. This section gives the arguments, so that a refusal rests on reasons and not on taste.

At system level, the *AI Systems Architecture Handbook* covers the staircase toward the simplest sufficient pattern in [Section 3.5](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch03-solution-patterns-and-selection.md#sec-simplest-sufficient-pattern). <a href="#fig-5-4">Figure 5.4</a> shows that three of the four questions can end the journey before a model is chosen, and only a tested task becomes a candidate for AI.



<a id="fig-5-4"></a>

![Four questions that lead away from a model](../../assets/diagrams/rendered/ch05-not-ai.png)

*Figure 5.4: Four questions that lead away from a model*



<a id="sec_5_4_1"></a>

### 5.4.1 Simpler Solutions First

**Definition.** A simpler solution reaches the aim with a rule, a report, a better form, a search function or the removal of a step.

**Purpose.** It obtains the benefit earlier, at lower cost and with behaviour that anybody can explain.

**What it includes.** Three questions. Could a person write down the complete rule? Would the problem disappear if information were entered correctly in the first place? Does a feature of an existing product already do this? The first of Martin Zinkevich’s published rules for machine learning at Google is similar: do not hesitate to launch without machine learning. A simple heuristic often brings much of the gain, and it supplies the data for a later model.

**Why it is needed.** A rule with twenty lines can be tested completely, runs for years and fails in the same way each time. A model that learns the same rule from examples is right most of the time and needs monitoring for ever. Choosing the model because it is modern means paying more for less certainty.

<a id="sec_5_4_2"></a>

### 5.4.2 Where Errors Cannot Be Tolerated

**Definition.** Some tasks require a result that is correct every time and can be derived from known facts.

**Purpose.** Recognizing them prevents a probabilistic component from replacing an exact one.

**What it includes.** Calculations of tax, prices and wages. Enforcement of access rights. Legal deadlines. Statements with safety relevance, such as allergens, whose source of truth is a database. In such cases a model may assist around the task. It can find the right rule, explain the result or enter the data. The exact component produces the result itself.

**Why it is needed.** An accuracy of 99% sounds excellent. With 40,000 price labels a week, it means 400 wrong prices. If a system of record already holds the correct answer, a language model that repeats it from memory adds only possible errors. Let the model retrieve the value, and show it unchanged.

<a id="sec_5_4_3"></a>

### 5.4.3 Predictions That Do Not Work

**Definition.** Some proposals ask for a prediction that the available information cannot support, whatever the method.

**Purpose.** It protects the enterprise, and the people judged by such systems, from confident nonsense.

**What it includes.** Arvind Narayanan and Sayash Kapoor distinguish generative AI, which has progressed quickly, from predictive AI that forecasts what individual people will do. They are most critical of the second kind in consequential decisions, such as hiring. In a study of known failures, Inioluwa Deborah Raji and colleagues begin their list with tasks that are impossible in concept or in practice. Three warning signs help at intake. The target cannot be observed, as with “loyalty” or “honesty”. Success is defined by a substitute, such as the managers’ earlier choices. The supplier shows no comparison with a simple method.

**Why it is needed.** A system that does not work is not a small ethical problem to be solved with a policy. It is a useless system with victims. The question “does it work at all, for this purpose, on our cases?” comes before every question about fairness or oversight.

<a id="sec_5_4_4"></a>

### 5.4.4 The Uneven Frontier

**Definition.** The uneven frontier describes the fact that AI performs well on some tasks and badly on others that look equally difficult.

**Purpose.** It warns against transferring a success from one task to its neighbour.

**What it includes.** Fabrizio Dell’Acqua and colleagues studied 758 consultants who worked with a language model. On tasks suited to it, participants completed about 12% more tasks and worked about 25% faster, with better quality. On one task chosen to lie beyond its abilities, those who used AI were 19 percentage points less likely to reach the correct solution. The authors call this boundary a “jagged technological frontier”. For intake, the consequence is practical. Each task needs its own test, even within one use.

**Why it is needed.** Human intuition about difficulty fails here. We assume that someone who writes an excellent summary can also count the entries in it. A model may do the first and fail at the second. The boundary also moves with each model version, so a declined idea may deserve a second look after a year.

<a id="sec_5_4_5"></a>

### 5.4.5 Declining Well

**Definition.** Declining well means giving a negative answer that leaves the proposer informed, respected and able to act.

**Purpose.** It keeps the source of ideas alive and the problem in view.

**What it includes.** A conversation before the written answer when somebody has invested work. A reason that refers to one criterion. The alternative route, with the name of a person who can help. The condition that would change the answer. An entry in the public list. The table shows formulations that worked.

<a id="tbl-5-5"></a>



Table 5.5: Weak and better ways to decline a proposal

| Situation | Weak answer | Better answer |
|:---|:---|:---|
| A rule is enough | “Not an AI topic” | “A label code solves this; the integration team starts in May” |
| No owner | “Incomplete” | “Who would lose if this failed? We need that person’s signature” |
| Crosses a red line | “Not compliant” | “We do not set prices by person; try offers by store” |
| Data not ready | “Later” | “Possible when returns have a recorded reason; review in October” |



**Why it is needed.** The problem behind a declined proposal is usually real. If the answer addresses only the AI, the problem remains and returns as an unapproved tool. A redirected problem that gets solved wins more trust for the intake than a funded system.

**Example.** Five of the retailer’s proposals were answered without AI. The wrong routing of partner returns disappeared with a warehouse code on the label. A request for a “predictive meeting assistant” became a shared calendar rule. The third was a report that already existed under another name. A fourth needed one mandatory field in the supplier form, and the last needed an ordinary search in the policy archive. Together the five solutions cost less than one experiment.

> [!WARNING]
>
> ### Common Pitfall
>
> The AI label as a source of money. A department learns that AI proposals receive funding and process improvements do not. It therefore adds a model to a problem that needs a form. Give the redirected solutions a small budget of their own. Count them as results of the intake.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the kind of solution for a described problem.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Rule, form or process change | The logic can be written down, or the cause can be removed | Exact, cheap and explainable; does not cover unforeseen cases |
> | Conventional statistics or optimization | Structured data and a clear numeric target | Well understood and testable; needs history with outcomes |
> | Generative model | Language, images or many varied cases | Flexible; needs evaluation, sources and oversight |
> | Combination | Language around an exact core | Strengths of both; requires a clear boundary between them |

<a id="sec-experiments-stop-criteria"></a>

## 5.5 Experiments with Stop Criteria

An experiment buys an answer. It differs from a small project, which builds the first part of a solution and hopes. The difference lies in what is written down before the start. This section describes the few elements that make a test worth its money, including a respectable way to end it.

At system level, the *AI Systems Architecture Handbook* covers exploration before commitment in [Section 1.4.2](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch01-ai-systems-architecture-foundations.md#sec_1_4_2).

<a href="#fig-5-5">Figure 5.5</a> shows that the end of an experiment is fixed before it starts, and that even a stopped experiment publishes its result and removes its access.



<a id="fig-5-5"></a>

![An experiment that is designed to end](../../assets/diagrams/rendered/ch05-experiment.png)

*Figure 5.5: An experiment that is designed to end*



<a id="sec_5_5_1"></a>

### 5.5.1 One Question

**Definition.** The question of an experiment is the single main uncertainty that prevents a decision about funding.

**Purpose.** It keeps the experiment small, because everything that does not help to answer it can be left out.

**What it includes.** A sentence that ends with a question mark. “Can two photos send at least 95% of partner returns to the right warehouse?” is one example. The assumption from the business case that it tests (<a href="ch04-ai-value-economics-and-funding.md#sec-ai-value-economics-funding">Chapter 4</a>). A list of what the experiment will not show, such as adoption or performance under load. A separate experiment for a second question.

**Why it is needed.** Teams like to show progress, so tests grow a user interface, a login and an integration. After three months there is an impressive prototype, and the original question is still open. If the question concerns quality, a spreadsheet with 200 cases and two columns of answers is a complete experiment.

<a id="sec_5_5_2"></a>

### 5.5.2 Real Cases

**Definition.** Real cases are examples taken from actual work, with the variety and the faults that they have there.

**Purpose.** They make the result valid for the situation in which the system will be used.

**What it includes.** A sample drawn at random from a period, not selected by the team. Difficult and rare cases added on purpose and reported separately. Correct answers determined by people who do the work, with their disagreements recorded. Personal data removed or protected. A comparison with today’s method on the same cases, since people make mistakes too. A part of the sample that the developers do not see until the end.

**Why it is needed.** Demonstrations use clean cases because someone cleaned them. Real customer messages contain three questions, two languages and an old order number. Six weeks after a brilliant demonstration, this difference is what remains. The sample also has a second life, as the first evaluation set of the finished system.

<a id="sec_5_5_3"></a>

### 5.5.3 Criteria Agreed Before the Start

**Definition.** Success and stop criteria are values, agreed before the first result, that lead to the decision to continue or to end.

**Purpose.** They protect the decision from enthusiasm, invested effort and fear of disappointing somebody.

**What it includes.** One main measure with two values: the level at which the use proceeds, and the level below which it stops. A zone between them, in which one extension with a new idea is allowed. At least one error type with its own limit, such as “no wrong allergen statement”. The break-even point as the lower orientation. Signatures of the business owner and the person who controls the budget.

**Why it is needed.** After the result is known, every number looks promising to somebody. “71% is excellent for a first version” and “71% is far too low” are both sincere. A value written down six weeks earlier ends the discussion, and it allows the team to report a failure without losing face.

<a id="sec_5_5_4"></a>

### 5.5.4 Limits of Time, Money and Exposure

**Definition.** Limits define the longest duration, the highest cost and the widest exposure of an experiment.

**Purpose.** They make it safe to allow many experiments and to supervise few of them.

**What it includes.** A duration of four to eight weeks. A fixed budget from the experiment fund (<a href="ch04-ai-value-economics-and-funding.md#sec-ai-value-economics-funding">Chapter 4</a>). A protected environment with approved models and data that may be used for this aim. No effect on customers or employees, or an effect only through a person who checks each result. An end date at which access and data are removed automatically. For uses with a provisional high-risk tier, agreement with legal and privacy specialists before the first real case.

A protected environment of your own is not a *regulatory sandbox*. In the latter, an authority supervises the test. <a href="ch11-ai-regulatory-landscape.md#sec_11_1_6">Section 11.1.6</a> explains when an application is worthwhile.

**Why it is needed.** The most dangerous system in many enterprises is a successful pilot that was never released and never ended. It has 60 users, no owner and a test account. An end date that takes effect without anyone’s action turns this silent transition into a conscious decision.

<a id="sec_5_5_5"></a>

### 5.5.5 Closing and Publishing

**Definition.** Closing ends the experiment formally with a decision, a one-page result and the removal of its temporary parts.

**Purpose.** It turns the money spent into knowledge for the entire enterprise.

**What it includes.** The question, the answer and the main numbers. The decision: propose for funding, extend once, or stop. What surprised the team. Which parts can be reused, above all the cases and their correct answers. A date or condition for another attempt, if one makes sense. Deletion of test data that has no further legitimate use. Publication in the list where the proposal started.

**Why it is needed.** Stopped experiments disappear because they embarrass someone. A year later, another department pays for the same insight. The published page prevents this. It also changes the culture: when a respected director’s idea is listed as “stopped, 62% against a limit of 80%”, others dare to test and to stop.

**Example.** The retailer tested whether a model could detect damaged fruit in photographs of incoming deliveries. The question, the sample of 600 photographs and the criterion were fixed in advance. The system should find at least 85% of damaged crates, and raise a false alarm for no more than one good crate in twenty. After five weeks it found 88%, with a false alarm for one crate in seven. The limit had been missed, and the head of logistics signed the stop. The report noted that the light at the ramps had caused most false alarms. Two years later, new lamps were installed for another reason, and the experiment was repeated in four days.

> [!WARNING]
>
> ### Common Pitfall
>
> The pilot that cannot fail. Its success criterion is “positive feedback from users”, and its participants volunteered. The result is always yes, and it predicts nothing. Before the start, ask the sponsor to complete the sentence “we would stop if”. If the sentence cannot be completed, there is no experiment.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the form of the first test.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Offline test on past cases | The question is whether quality is sufficient | Days to weeks, no exposure; says nothing about use |
> | Silent operation beside today’s process | Live conditions matter, such as light or timing | Realistic and safe; needs integration for reading |
> | Small group with checked results | The question is whether people will use it | Shows behaviour; needs training and closer supervision |

<a id="sec-triaging-proposals"></a>

## 5.6 Worked Example — Triaging Thirty-One Proposals

**Context and constraints.** After the strategy had been published, the retailer collected every AI proposal that was waiting anywhere in the company. The list contained 31 entries from e-mails, project plans, supplier offers and the old forms. The oldest was fourteen months old. The governance board gave the task to the enterprise AI architect. Triage had to end within four weeks, use no more than two half-day sessions of the group, and give each author a written answer. No external consultants were hired.

**Alternatives considered.** The group discussed three ways to deal with the accumulated list.

<a id="tbl-5-6"></a>



Table 5.6: Options considered for the accumulated list of proposals

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Score all 31 in detail | Looks objective | Rejected: most descriptions could not support a score |
| Let each director choose two | Fast and accepted | Rejected: favours departments, not problems |
| Describe, close, then test | Uses little expert time | Chosen; needs analysts for two weeks |



**Outcome.** Two analysts spent ten days with the authors and rewrote every entry on one page. The first count was sobering. Of the original 31 texts, 19 named a product or a technology and no problem. The origin of the ideas also explained much of what followed.

<a id="tbl-5-7"></a>



Table 5.7: Proposals by origin: tested and funded

| Origin                             | Proposals | Sent to a test | Finally funded |
|:-----------------------------------|----------:|---------------:|---------------:|
| Suppliers and technology news      |        13 |              5 |              2 |
| Employees and departments          |        12 |              7 |              5 |
| Value stream and decision analysis |         6 |              6 |              5 |
| **Total**                          |    **31** |         **18** |         **12** |



In the two sessions, the closing questions settled nine proposals. Five were solved without AI, three were merged into others, and one was refused because it set prices for individual customers. Four more were deferred: two waited for data with a known owner, one for the shared platform, and one was returned as incomplete. This last one had no role and no date, against the group’s own rule. The remaining 18 went to a test or, in the case of three simple uses on approved tools, to a short check with real users. <a href="#fig-5-6">Figure 5.6</a> shows how the thirty-one proposals narrowed at each step, and that most of the stopped tests were stopped by their own criterion.



<a id="fig-5-6"></a>

![Thirty-one proposals, their answers and what followed](../../assets/diagrams/rendered/ch05-retailer-triage.png)

*Figure 5.6: Thirty-one proposals, their answers and what followed*



Every test had a question, a sample and a stop criterion. Six were stopped, most of them because they missed their criterion. Twelve were funded, among them the customer assistant, better demand forecasts and product descriptions. How those twelve were ranked and ordered in time is the subject of <a href="ch06-portfolio-prioritization-and-roadmap.md#sec-portfolio-prioritization-roadmap">Chapter 6</a>.

**Costs and measures.** Describing the proposals took 20 analyst days, and the sessions took 4 days in total from the four members. The 18 tests cost 310,000 euros, or about 17,000 each. The six stopped tests account for 96,000 euros of this sum. The group followed three measures afterwards: the median time to an answer, which fell from nine weeks to eight working days; the share of proposals with a baseline on arrival, which rose from 16% to 70% in a year; and the number of proposals solved without AI.

**Failure scenario.** Seven months later, an inspector found that three stores photographed spoiled goods with a private phone application. The pictures, some of which showed customers, were stored by an unknown provider. The enterprise AI architect recognized the idea. A store supervisor had proposed exactly this, and it was the entry returned as incomplete. The text had been short and badly written. The supervisor had received the standard sentence “please complete the data section”, did not understand it and gave up. The stores had solved the problem alone. The use itself was sound, and after an assessment it was offered to all stores in an approved form. The intake changed two rules. Nobody receives a returned proposal without a telephone call, and an analyst completes the page for employees who do not write proposals for a living. A bad description says something about the author’s practice in writing. It says nothing about the value of the idea.

> [!NOTE]
>
> ### Review Checklist — Use-Case Discovery and Intake
>
> - □ Focus domains were searched for uses by walking value streams and listing decisions.
> - □ Every proposal enters through one entrance, whatever its origin.
> - □ One page states problem, task, action, error, people, data, measure and owner.
> - □ Closing questions are asked before any detailed scoring.
> - □ Every answer is one of five, with a reason, and is visible to all employees.
> - □ Deferred proposals name a condition, a role that watches it and a date.
> - □ A solution without AI was considered, and redirected problems have a budget.
> - □ Each use has a provisional risk tier that will be confirmed at design.
> - □ Experiments use real cases and have stop criteria signed before the start.
> - □ Results of stopped experiments are published, and their access and data are removed.

*Developed as a case:* [From 31 proposals to 12 funded uses](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/portfolio-funding/index.html).

<a id="sec_5_7"></a>

## 5.7 Chapter Review

<a id="sec_5_7_1"></a>

### 5.7.1 Key Takeaways

- Ideas that start from value streams and decisions bring an owner and a baseline with them.
- Unapproved tools show where demand exists that approved tools do not meet.
- One page with eight entries makes proposals comparable and lets weak ones reveal themselves.
- A few closing questions settle many proposals before any expert time is spent on scoring.
- A rule, a form or an exact calculation is often better than a model and should be funded too.
- Success on one task does not predict success on a similar one; each task needs its own test.
- An experiment answers one question on real cases, with a stop criterion agreed in advance.

<a id="sec_5_7_2"></a>

### 5.7.2 Review Questions

1.  Why do proposals that begin with a technology have lower chances than those that begin with a value stream (<a href="#sec-finding-use-cases">Section 5.1</a>)?
2.  How does naming the task as a verb change the assessment of a proposed “chatbot” (<a href="#sec-describing-use-case">Section 5.2</a>)?
3.  What makes “defer” a useful answer, and when is it only an impolite refusal (<a href="#sec-intake-criteria-triage">Section 5.3</a>)?
4.  Which warning signs suggest that a requested prediction cannot work, whatever the method (Section 5.4)?
5.  In the retailer’s case, what did the intake lose by returning a badly written proposal, and which rules changed (<a href="#sec-triaging-proposals">Section 5.6</a>)?

<a id="sec_5_8"></a>

## 5.8 Further Reading

<!-- library:further-reading ch05 -->

- Agrawal, A., Gans, J. and Goldfarb, A. *Prediction Machines: The Simple Economics of Artificial Intelligence*. Harvard Business Review Press, 2018.
- Agrawal, A., Gans, J. and Goldfarb, A. “A Simple Tool to Start Making Decisions with the Help of AI”. *Harvard Business Review*, April 2018.
- Narayanan, A. and Kapoor, S. *AI Snake Oil: What Artificial Intelligence Can Do, What It Can’t, and How to Tell the Difference*. Princeton University Press, 2024.
- Raji, I. D., Kumar, I. E., Horowitz, A. and Selbst, A. D. “The Fallacy of AI Functionality”. *ACM Conference on Fairness, Accountability, and Transparency (FAccT)*, 2022.
- Dell’Acqua, F. et al. “Navigating the Jagged Technological Frontier: Field Experimental Evidence of the Effects of Artificial Intelligence on Knowledge Worker Productivity and Quality”. *Organization Science*, 37(2), 2026; first published as a Harvard Business School working paper,
  2023. 
- Zinkevich, M. *Rules of Machine Learning: Best Practices for ML Engineering*. Google for Developers.
- International Institute of Business Analysis. *A Guide to the Business Analysis Body of Knowledge (BABOK Guide)*, version 3. 2015.
- Martin, K. and Osterling, M. *Value Stream Mapping*. McGraw-Hill, 2013.
- Object Management Group. *Decision Model and Notation (DMN)*.

<!-- /library -->

---

← [4. AI Value, Economics and Funding](ch04-ai-value-economics-and-funding.md) · [Contents](../../README.md) · [6. Portfolio Prioritization and Roadmap](ch06-portfolio-prioritization-and-roadmap.md) →
