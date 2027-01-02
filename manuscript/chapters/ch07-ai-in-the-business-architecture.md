← [6. Portfolio Prioritization and Roadmap](ch06-portfolio-prioritization-and-roadmap.md) · [Contents](../../README.md) · [8. Workforce, Skills and Change](ch08-workforce-skills-and-change.md) →

<a id="sec-ai-business-architecture"></a>

# 7. AI in the Business Architecture

A model that answers in two seconds changes little if the answer then waits two days for a signature. Most disappointing AI results have this form. The technology improved one step, and the process around it stayed as it was. This chapter looks at AI from the side of the business. It places uses in value streams and processes, and shows where a gain disappears. It decides which decisions belong to people, which to machines and which to both together. It redesigns work for agents that act instead of only answering. Customers and partners appear with their own interests, including the customers who send an agent of their own. The chapter also asks an unfashionable question: what happens to the business on the day when the AI does not work? The final example redesigns the retailer’s order service from the first contact to the last exception.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - AI has made individual tasks faster, and the overall result has not changed.
> - Nobody can say who decides when a system recommends one thing and an employee prefers another.
> - Agents will soon change orders, prices or records.
> - Customers or partners will be affected by AI, and nobody has asked them.
> - A process now depends on an AI service, and its failure has never been practised.

> [!TIP]
>
> ### Key Takeaway
>
> Redesign the flow, not the step. Decide explicitly who decides, for each type of decision and each level of risk. Give people real authority and time where their judgement matters. Keep the business able to work when the AI is wrong or absent.

<a id="sec-ai-value-streams-processes"></a>

## 7.1 AI in Value Streams and Processes

The business architecture describes what an enterprise does and how value reaches the customer. AI uses need a place in that description. Otherwise they form a second, invisible organization of tools. This section places them and then follows the flow around them. <a href="#fig-7-1">Figure 7.1</a> shows the upper flow, where the faster step only moves the queue, against the lower flow, where the redesigned process gives the result in one pass.



<a id="fig-7-1"></a>

![A faster step moves the queue unless the flow is redesigned](../../assets/diagrams/rendered/ch07-flow.png)

*Figure 7.1: A faster step moves the queue unless the flow is redesigned*



<a id="sec_7_1_1"></a>

### 7.1.1 Placing Uses on the Map

**Definition.** Placing a use means linking it with the capability it supports, its stage in the value stream and the process steps it changes.

**Purpose.** It lets business leaders see AI in the terms in which they already steer the enterprise.

**What it includes.** Three links in the use record: capability, stage and process owner. A view of the value streams with the uses marked at their stages. Marks for uses planned, in pilot and in operation. Spotting clusters and gaps. The capability and value stream methods come from [Section 8.2 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch08-business-capability-modelling.md#sec-building-a-capability-map) and [Section 9.1](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch09-value-streams-processes-and-organization.md#sec-value-streams); AI adds a layer and needs no new map.

**Why it is needed.** The view answers questions that lists cannot. Three tools may support the same stage without knowing of each other. The most important stage may have none. A process owner may learn from the map that a system already influences the process for which they are accountable.

<a id="sec_7_1_2"></a>

### 7.1.2 Step, Flow or Stream

**Definition.** The scope of change is the part of the business that is redesigned together with the AI use: a single step, a flow of several steps or an entire value stream.

**Purpose.** It aligns the expected benefit with the amount of change that people are ready to carry out.

**What it includes.** The table compares the three scopes. Most uses begin with a step, which is reasonable for learning. The mistake is to calculate the benefit of a redesigned flow and to plan only the change of a step.

<a id="tbl-7-1"></a>



Table 7.1: Step, flow or value stream: the scope of change

| Scope | Example | Changes beside the system | Typical effect |
|:---|:---|:---|:---|
| Step | Draft reply for an agent | Short training | Minutes per case |
| Flow | Return approved, label sent and refund started in one contact | Limits, roles, policies, interfaces | Days per case |
| Stream | Orders that inform, correct and compensate without a request | Suppliers, targets, organization, customer promise | Fewer cases |



**Why it is needed.** The last column has different units for a reason. A step saves effort in a case. A redesigned flow removes waiting, which is usually far longer than the work. A redesigned stream prevents the case. A business case that measures only effort will always recommend the smallest change.

<a id="sec_7_1_3"></a>

### 7.1.3 Where the Queue Moves

**Definition.** The bottleneck is the step that limits the output of the whole flow. When AI speeds up another step, the output does not change.

**Purpose.** Finding it first directs effort to the place where it will be noticed.

**What it includes.** Measurement of work time and waiting time for each step. The question of what happens immediately after the step that AI will accelerate. Capacity for the new volume at the next step, often a review. A check for new work that the system creates, such as corrections or alerts. A second look after three months, because the bottleneck will have moved.

**Why it is needed.** Generated product descriptions illustrate the pattern. Writing falls from two hours to ten minutes, and texts now queue before legal approval. The website does not receive them any earlier. The approver receives four times as many and reads them less carefully. Speed has been converted into a quality problem.

<a id="sec_7_1_4"></a>

### 7.1.4 Exceptions First

**Definition.** Exceptions are the cases that do not follow the normal path of a process, because of missing information, unusual wishes or conflicting rules.

**Purpose.** Designing them first reveals whether the process still works after the easy cases have been automated.

**What it includes.** A list of exception types with their frequency and handling time. The route for each one: a different rule, a specialist or a refusal with a reason. The information that travels with the case, so that nobody starts again. New staffing calculations, since the remaining cases are harder and take longer than the old average. A way to turn a frequent exception into a normal case.

**Why it is needed.** Automation removes the simple cases, and with them the pauses in an employee’s day. What remains is difficult, emotional or unclear. If targets still assume the old average of six minutes, good employees will seem slow. The best ones will leave first.

<a id="sec_7_1_5"></a>

### 7.1.5 Measuring the Flow

**Definition.** Flow measures describe the performance of the process from the customer’s request to the result, regardless of who or what did the work.

**Purpose.** They show whether AI has improved the business and not only a task.

**What it includes.** Time from start to finish. The share of cases completed without rework or a second contact. Total cost per completed case. The satisfaction of customers and of the employees in the process. The same measures for cases with and without AI. Measures of the AI component, such as accuracy, stay with the system team and explain the results of the flow.

**Why it is needed.** Local measures improve easily. An assistant can answer 95% of questions “correctly” while customers call again because the answer did not solve the problem. The process owner should therefore own the flow measures, and the use should be judged by them.

**Example.** The retailer had automated the reading of supplier invoices, and the finance department reported that reading time had fallen by 80%. Suppliers were still paid after 31 days on average. A walk through the process showed why. Every invoice with a price difference went to a buyer, and buyers looked at this list once a week. A tolerance of 2% and a daily reminder reduced the average to 19 days. Neither change involved AI. Without the faster reading, however, nobody would have looked at the process at all.

> [!WARNING]
>
> ### Common Pitfall
>
> Paving the old path. AI reproduces each step of a process that was designed for paper, including the approval that exists because of an incident in 2009. Before automating a step, ask who would miss it. Remove what nobody would miss, and then decide what AI should do with the rest.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the scope of redesign around an AI use.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Improve one step | First experience, or the step is the bottleneck | Quick and safe; limited effect |
> | Redesign the flow | Waiting and hand-overs dominate the time | Strong effect; needs a process owner with authority |
> | Rethink the stream | Strategic capability with a committed leader | Largest effect; takes more than a year and touches the organization |

<a id="sec-decision-rights"></a>

## 7.2 Decision Rights Between People and Machines

Every AI use takes part in decisions, even if it only drafts a text that somebody will send. If the division of roles is not decided, it emerges from default settings and from the pressure of the day. This section offers a way to assign decision rights consciously, and to make the human part more than a formality.

At system level, the *AI Systems Architecture Handbook* covers autonomy levels per action and limits outside the model in [Section 10.4](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch10-agent-architecture-patterns.md#sec-autonomy-authority). <a href="#fig-7-2">Figure 7.2</a> shows that authority is raised one level at a time with evidence, but lowered at once when something changes.



<a id="fig-7-2"></a>

![Five levels of machine authority, chosen by consequence and reversibility](../../assets/diagrams/rendered/ch07-decision-levels.png)

*Figure 7.2: Five levels of machine authority, chosen by consequence and reversibility*



<a id="sec_7_2_1"></a>

### 7.2.1 Listing the Decisions in a Use

**Definition.** The decision list names each decision in which an AI use takes part, with the person or role that is accountable for it.

**Purpose.** It prevents a use from influencing decisions that nobody has noticed.

**What it includes.** Direct decisions, such as approving a refund. Preparatory ones, such as the order in which cases are shown or the category that they receive. Decisions by omission, for example cases that no person will ever see because the system considered them normal. For each: the accountable role, the people affected and the possibility of reversing it.

**Why it is needed.** Sorting looks harmless. If a system puts applications in an order and a recruiter reads the first thirty of two hundred, the system has rejected 170 people. No rejection appears in any log. The list makes such hidden decisions explicit before they are criticized from outside.

<a id="sec_7_2_2"></a>

### 7.2.2 Levels of Machine Authority

**Definition.** The level of authority states how far a system may go alone in a type of decision.

**Purpose.** It gives business, legal and technical people the same vocabulary for “automated”.

**What it includes.** Raja Parasuraman, Thomas Sheridan and Christopher Wickens divided automation in 2000 into four functions: gathering information, analysing it, deciding and acting. Each of the four can be automated to a different degree. For portfolio purposes, five levels are sufficient.

<a id="tbl-7-2"></a>



Table 7.2: Five levels of machine authority

| Level | The system | The person | Example |
|:---|:---|:---|:---|
| 1 Informs | Finds and shows facts | Decides and acts | Shows the delivery history |
| 2 Recommends | Proposes one or more options | Chooses and acts | Suggests a replacement product |
| 3 Acts after approval | Prepares the complete action | Approves each case | Prepares a refund of 80 euros |
| 4 Acts within limits | Decides and acts below a limit | Handles the rest, checks samples | Refunds up to 20 euros |
| 5 Acts alone | Decides and acts in all cases | Watches results and changes rules | Sorts incoming messages by language |



**Why it is needed.** One use often contains several levels at once. The order assistant informs about deliveries, changes an address within limits and only prepares larger refunds. A single label such as “human in the loop” would describe none of this.

<a id="sec_7_2_3"></a>

### 7.2.3 Criteria for Assigning Authority

**Definition.** Assignment criteria are the properties of a decision that determine the highest acceptable level of machine authority.

**Purpose.** They make assignments consistent between uses and explainable to people affected.

**What it includes.** Four questions. How serious is a wrong decision for the person concerned? Can it be reversed, and would anybody notice the need? How well does the system perform on this type of case, measured and not assumed? Does the decision require judgement, empathy or an explanation by a responsible human being? Law sets additional limits. In the European Union, Article 22 of the General Data Protection Regulation restricts decisions based solely on automated processing. It covers those with legal or similarly significant effects.

**Why it is needed.** Without criteria, authority follows technical ability: what the system can do, it is allowed to do. The criteria turn the order around. Some decisions remain with people although a model would be more accurate on average, because the person affected has a right to be heard.

<a id="sec_7_2_4"></a>

### 7.2.4 Meaningful Human Review

**Definition.** Human review is meaningful when the reviewer has the information, the competence, the time and the authority to reach a different result.

**Purpose.** It separates real oversight from a signature.

**What it includes.** Evidence shown beside the recommendation, including facts that speak against it. Time calculated for the review and included in staffing. Training with cases in which the system is wrong. A simple way to disagree, without having to justify it more than agreement. Measurement of the share of changed recommendations. The Court of Justice of the European Union has added a legal reason. In the SCHUFA case (C-634/21, December 2023) it held that producing a score can itself be an automated decision when others rely on it heavily.

**Why it is needed.** Lisanne Bainbridge described the difficulty in 1983 in “Ironies of Automation”. Automation leaves people with monitoring and with rare, difficult interventions, while removing the practice that they would need for them. A reviewer who approves 300 correct proposals a day will approve the wrong one as well. Fewer reviews, chosen well and taken seriously, protect better than universal approval.

<a id="sec_7_2_5"></a>

### 7.2.5 Raising and Lowering Authority

**Definition.** Authority is adjusted when evidence shows that a system deserves more of it, or less.

**Purpose.** It allows the enterprise to begin carefully without remaining careful for ever.

**What it includes.** A starting level below the intended one. Conditions for a rise: a number of cases, an agreement rate with human decisions and no serious error in the period. Conditions for an immediate fall: an incident, a new model, a new policy or a change in the type of cases. The person who may decide in both directions. A limit in the system itself and not only in instructions. An entry in the register, because a rise in authority may change the risk tier.

**Why it is needed.** Two opposite failures are common. In one, a system stays at “approval of each case” for years, and approval has become a reflex. In the other, somebody raises the limit during a busy week and nobody lowers it. Written conditions deal with both, and they take the personal element out of the discussion.

**Example.** The retailer listed 23 decisions in which its order assistant took part. Seventeen were assigned to level 1 or 2 without discussion. Refunds caused a debate, and the group settled on three levels. During the first months the assistant prepared all refunds, and agents approved them. After 4,000 cases with an agreement of 98.6%, it was allowed to refund up to 20 euros alone. Larger amounts still needed a person. One decision was removed entirely. The assistant had been able to mark customers as “frequent complainers”, and nobody could say what this was for.

> [!WARNING]
>
> ### Common Pitfall
>
> The human as an alibi. A person appears in the process diagram, has eleven seconds per case and is measured by the number of approvals. When something goes wrong, that person is responsible. If a review cannot change the result in practice, remove it and design a control that can.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the form of human involvement in a type of decision.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Person decides, system informs | Serious or irreversible effects, disputed cases | Full accountability; slowest, and quality depends on people |
> | System prepares, person approves | New system, medium effects | Good learning phase; approval turns into habit over time |
> | System acts within limits, samples checked | Proven quality, reversible effects | Fast and scalable; limits and samples need an owner |

<a id="sec-redesigning-work-agents"></a>

## 7.3 Redesigning Work Around Agents

An agent that can plan and use tools behaves less like a program and more like a new colleague with unusual gaps. It works quickly, never complains and does not know what it does not know. Processes were not designed for such a participant. This section describes what to change in the work. The technical architecture of agents belongs to <a href="ch19-enterprise-agent-architecture.md#sec-enterprise-agent-architecture">Chapter 19</a> and to the *AI Systems Architecture Handbook*. <a href="#fig-7-3">Figure 7.3</a> shows that the limits are enforced outside the model, so a request above the limit goes to the specialist whatever the agent decides.



<a id="fig-7-3"></a>

![Work shared between an agent, a specialist and a supervisor](../../assets/diagrams/rendered/ch07-agent-work.png)

*Figure 7.3: Work shared between an agent, a specialist and a supervisor*



<a id="sec_7_3_1"></a>

### 7.3.1 Starting from the Outcome

**Definition.** Outcome-based redesign defines the result that the customer needs and builds the process backwards from it, ignoring the present steps.

**Purpose.** It uses the new capabilities of agents instead of imitating the old division of labour.

**What it includes.** One sentence that states the outcome, such as “the customer has a working product or the money within two days”. The facts, decisions and actions that are unavoidable. An allocation of each to an agent, a person or a rule. Then a comparison with the present process, to find the steps that have lost their reason. In 1990, Michael Hammer gave this advice for information technology under the title “Don’t Automate, Obliterate”. He recommended organizing work around outcomes and not around tasks. The argument has become current again.

**Why it is needed.** The existing steps were cut to fit human specialists: one checks, one approves, one enters data. An agent can do all three in one pass, and still be unsuitable for the single judgement in the middle. Copying the steps preserves the waiting between them and hides that judgement.

<a id="sec_7_3_2"></a>

### 7.3.2 Making Tacit Rules Explicit

**Definition.** Tacit rules are the practices that experienced employees follow without anybody having written them down.

**Purpose.** An agent can follow only what it is told or can find, so these rules must be expressed.

**What it includes.** Interviews with experienced people about real cases, especially unusual ones. The question “when would you not do that?” A distinction between policy, custom and personal preference. Contradictions between teams, settled by the process owner. A text that new employees could also use. Regular revision, because the rules change with every special case.

**Why it is needed.** The manual says that returns are accepted within 30 days. Everybody in the team knows that a customer who was in hospital receives an extension. The agent does not. It will refuse politely, consistently and in every such case. Writing down the hidden rule improves the service even in places where no agent will ever work.

<a id="sec_7_3_3"></a>

### 7.3.3 The Hand-Over to a Person

**Definition.** A hand-over is the moment when an agent passes a case to a person, with everything that is needed to continue.

**Purpose.** It decides how the most difficult and most important cases are experienced.

**What it includes.** Conditions that trigger it: a request by the customer, low confidence, an action above the limit, signs of distress, a third attempt. A summary with facts, steps taken and the open question. The original conversation beside the summary, since a summary can be wrong. A person who is available, or an honest statement about when one will be. Feedback from the person to the agent’s owner about cases that should have arrived earlier.

**Why it is needed.** Customers judge the entire service by this moment. If they must repeat their order number and their story, the twenty good minutes before it count for nothing. Employees judge it as well. A stream of angry customers without any information is the fastest way to make a team hate its agent.

<a id="sec_7_3_4"></a>

### 7.3.4 Supervision as Work

**Definition.** Supervision is the activity of observing agents, checking samples, correcting their rules and stopping them when necessary.

**Purpose.** It gives a name, time and people to a task that is otherwise expected to happen by itself.

**What it includes.** A role with working hours, usually filled by experienced members of the business team. A daily look at unusual cases and a weekly sample. The authority to pause an agent without asking. Access to clear information on what it did and why. A ratio of agents or cases per supervisor, set by the pace at which problems can be recognized. Career recognition, because this work needs the best people and not the ones who are available.

**Why it is needed.** Traditional managers notice problems through conversation, tone and absence. An agent offers none of these signals. It makes the same error five hundred times in a friendly tone. Someone must look for patterns deliberately, and that person needs both knowledge of the process and an interest in data.

<a id="sec_7_3_5"></a>

### 7.3.5 Policies that Machines Can Apply

**Definition.** A machine-applicable policy states a business rule in a form that a system can enforce outside the model. Limits, conditions and exceptions are data.

**Purpose.** It keeps business control over agents in the hands of the business.

**What it includes.** Limits per action, customer and day. Conditions under which an action is allowed. The owner of each value and the date of its last change. Enforcement in the tool or the service that performs the action, as [Section 20.3 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-guardrails-agents) explains. A test for each rule. A version history, so that one can later see which limit applied to a case. Changes by the policy owner without a software project.

**Why it is needed.** “Be generous with regular customers, but not too generous” is a useful instruction for a colleague. An agent will interpret it differently every day, and a clever customer will help it to do so. A limit of 20 euros that the payment service enforces does not depend on anyone’s persuasion.

**Example.** For the returns process, the retailer invited two of its most experienced agents to a session with 60 unusual cases. The written policy had 14 rules. The session produced 31 more, and in nine cases the two colleagues disagreed with each other. The head of returns settled the nine in an afternoon. Even before the assistant went live, the new text had shortened the training of seasonal staff from five days to three.

> [!WARNING]
>
> ### Common Pitfall
>
> One agent for each old position. The process chart gets new names: “invoice agent”, “checking agent”, “approval agent”. They pass work to each other in the same sequence as before, now with additional ways to misunderstand. Define outcomes first. One agent with good tools and one attentive person often suffice.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how agents enter a process.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Beside each employee, as an assistant | Varied work and a high share of judgement | Accepted easily; the process stays as it is |
> | As the first station, with hand-over | Many similar requests and clear limits | Large effect on volume; remaining cases become harder |
> | As the operator of the whole flow, supervised | Mature rules, reversible actions, proven quality | Shortest time; requires supervision, limits and continuity plans |

<a id="sec-customer-partner-impact"></a>

## 7.4 Customer and Partner Impact

An enterprise decides to use AI, and its customers and partners live with the result. They did not take part in the business case. This section describes what they may expect, what the enterprise owes them and how the relationship changes when they use AI as well. <a href="#fig-7-4">Figure 7.4</a> shows the four duties owed to customers and the three owed to partners, all answered by the enterprise rather than by its supplier.



<a id="fig-7-4"></a>

![What the enterprise owes to customers and partners when AI takes part](../../assets/diagrams/rendered/ch07-customer-partner.png)

*Figure 7.4: What the enterprise owes to customers and partners when AI takes part*



<a id="sec_7_4_1"></a>

### 7.4.1 Honest Contact

**Definition.** Honest contact means that people know when they deal with an AI system, what it can do and how to reach a person.

**Purpose.** It allows them to judge what they are told and preserves trust when something goes wrong.

**What it includes.** A clear notice at the beginning, in the language of the conversation. No human name or invented biography that suggests a person. An honest description of capabilities and limits. A visible route to a human being. Notices in documents and images where law or fairness requires them. Article 50 of the <span data-source="eu-regulation-2024-1689">EU AI Act</span> makes the notice a legal duty for systems that interact directly with people. An exception applies where it is obvious (<a href="ch11-ai-regulatory-landscape.md#sec-ai-regulatory-landscape">Chapter 11</a>).

**Why it is needed.** Most customers accept a machine that helps them. They resent having been deceived by one. A disguised assistant gains a few more minutes of conversation and risks the relationship on the day of discovery. That day comes, because customers like to test such systems and to publish the result.

<a id="sec_7_4_2"></a>

### 7.4.2 Answering for What the AI Says

**Definition.** The enterprise is responsible for statements and actions of its AI systems towards customers as for those of its other channels.

**Purpose.** It removes the illusion that responsibility could be handed to a machine or its supplier.

**What it includes.** Sources approved for binding information such as prices, conditions and rights. A record of what was said to whom. A decision on what happens when a wrong statement was made: usually, the enterprise keeps the promise and corrects the source. Rules for compensation that agents can apply without a legal department. The case of Moffatt v. Air Canada, decided by a tribunal in British Columbia in 2024, shows the direction. The airline had to compensate a passenger whom its website chatbot had misinformed about a fare refund.

**Why it is needed.** The airline had argued that the chatbot’s words were not its own responsibility, and the tribunal did not agree. No customer can see which part of a website is guaranteed and which is generated. If the enterprise would not sign the sentence, the system should not be able to say it as a fact.

<a id="sec_7_4_3"></a>

### 7.4.3 Service for Everybody

**Definition.** Service for everybody means that no group of customers is served worse because AI has become the normal channel.

**Purpose.** It keeps efficiency for the majority from becoming exclusion for a minority.

**What it includes.** Tests with different languages, accents, ages and abilities. An alternative channel of equal quality, and not only a hidden telephone number. Accessibility according to the same standards as other digital services ([Section 23.4 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-accessibility-inclusion)). Separate quality figures for groups of customers, where the law allows them to be collected. Attention to people under pressure, for whom a conversation with a machine can make things worse.

**Why it is needed.** Average satisfaction can rise while a group disappears from the statistics. Older customers who give up do not complete the questionnaire. In retail they also stop buying, silently and for good. Figures by group and by channel make this visible early.

<a id="sec_7_4_4"></a>

### 7.4.4 Customers Who Send Their Own Agents

**Definition.** Customer agents are AI systems that search, compare, ask or buy on behalf of a person.

**Purpose.** Preparing for them lets the enterprise choose how it will serve this new kind of visitor.

**What it includes.** A decision on which actions agents may perform: read information, reserve, buy, complain. Product and policy information that a machine can read reliably. Identification of the agent and of the authority that the customer has given it. Limits against abuse. Consideration of what is lost, for instance the display of additional offers. Protocols for this purpose are developing quickly and are discussed in <a href="ch19-enterprise-agent-architecture.md#sec-enterprise-agent-architecture">Chapter 19</a>.

**Why it is needed.** Waiting is also a decision. If the enterprise offers nothing, agents will read its pages like a person, misunderstand some of them and load its systems. A documented route with limits serves the customer better and gives the enterprise some influence over how its offers are represented.

Agents are not the only new visitors. Assistants and AI search services answer customers’ questions about products and shops, often without a visit to the enterprise’s own site. The crawlers that feed them, the protocols for purchases by agents and the effect on sales channels are covered elsewhere: the *Enterprise Architecture Handbook* for the channel ([Section 7.3](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch07-strategy-and-business-motivation.md#sec-business-model-ecosystem)), the *AI Systems Architecture Handbook* for the interfaces ([Section 8.2](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch08-integration-and-tool-architecture.md#sec-mcp)) and the *Security Architecture Handbook* for telling wanted crawlers from unwanted ones ([Section 8.2](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch08-customer-and-partner-identity.md#sec-account-takeover)). For governance, the questions are the same as for agents: what the enterprise allows, who decides, and how it notices that answers about its offers are wrong.

<a id="sec_7_4_5"></a>

### 7.4.5 Partners and Suppliers

**Definition.** Partner impact is the effect of an AI use on the enterprises that supply, sell or deliver together with the enterprise.

**Purpose.** It protects relationships on which the business depends, and it finds benefits that both sides can share.

**What it includes.** The table lists typical effects and fair responses. Contracts should state who may use shared data for AI, and for what. A named contact must exist for partners who believe that a system has judged them wrongly. Early information about changes that affect their work. Integration questions are treated in [Section 12.6 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch12-enterprise-integration-and-api-strategy.md#sec-partner-integration).

<a id="tbl-7-3"></a>



Table 7.3: Effects of AI on partners and suppliers and a fair response

| Effect | Example | Fair response |
|:---|:---|:---|
| Automated assessment | Score for delivery reliability | Criteria explained, data shown, objection possible |
| Changed volume or rhythm | Daily orders instead of weekly ones | Notice period and joint trial |
| Use of partner data | Product texts used to train or instruct a model | Agreement on rights and limits |
| Work passed on | Supplier must provide data in a new format | Support, or a share of the benefit |



**Why it is needed.** Partners notice the consequences of an optimization before its owner does. Forecasts that change orders every day may save the retailer 2% and cost a small supplier a second delivery van. If the system was introduced without a word, the supplier will pass the cost on or leave.

**Example.** The retailer’s first idea was to let the forecast place orders with bakeries directly. A conversation with four of them changed the plan. The bakeries needed the quantity before 10 p.m., because they start at two in the morning. The forecast improved until midnight. The parties agreed on a firm order at 10 p.m. and an optional change of up to 10% at midnight, which the bakery could decline. Waste in stores fell as much as in the original plan, and no bakery ended its contract.

> [!WARNING]
>
> ### Common Pitfall
>
> The hidden exit. The path to a human being still exists, five menus deep, and its rare use is reported as proof of satisfaction. Count how many customers leave without an answer, and test the way to a person every month as a customer would.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how customers encounter an AI service.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | AI as an offer beside existing channels | New service, trust still to be earned | Voluntary and informative; both channels cost money |
> | AI first, person on request at any time | Proven quality for the frequent requests | High effect; the hand-over must be excellent |
> | Person first, AI behind the scenes | Sensitive topics, distressed customers | Human contact preserved; effect limited to preparation |

<a id="sec-business-continuity-without-ai"></a>

## 7.5 Business Continuity Without AI

Dependence on AI grows quietly. A tool that was optional in spring decides about delivery routes in autumn. This section applies the usual thinking about continuity ([Section 15.6 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec-operational-resilience)) to a component with unusual properties. It can fail completely, but it can also continue to work and be wrong.

At system level, the *AI Systems Architecture Handbook* covers provider failure, the second model and work without a model in [Section 19.2](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch19-reliability-and-resilience.md#sec-provider-failure-fallback). <a href="#fig-7-5">Figure 7.5</a> shows that the most dangerous failure is the one that seems to work, and that its fallback is to pause the function rather than wait.



<a id="fig-7-5"></a>

![Four ways to fail and the fallback for each](../../assets/diagrams/rendered/ch07-continuity.png)

*Figure 7.5: Four ways to fail and the fallback for each*



<a id="sec_7_5_1"></a>

### 7.5.1 Criticality of a Use

**Definition.** The criticality of an AI use is the damage that its absence or malfunction would cause to the business over time.

**Purpose.** It decides how much effort continuity deserves, independently of the risk tier.

**What it includes.** The effect after an hour, a day and a week. The effect in the worst period of the year. Processes further along that depend on the output. The maximum time without the system that the process owner accepts. A comparison with the promises of suppliers. The risk tier concerns harm to people and compliance; criticality concerns the operation. A forecast can be minimal in tier and critical for the business.

**Why it is needed.** Criticality changes without any project. Nobody decides that the forecast is now indispensable. The planner who could do the work by hand retires, and it has become indispensable. A yearly question to process owners reveals such changes: could we still work tomorrow without it?

<a id="sec_7_5_2"></a>

### 7.5.2 Four Ways to Fail

**Definition.** Failure modes are the typical forms in which an AI service stops being useful to the business.

**Purpose.** Each form needs a different detection and a different response.

**What it includes.** The table distinguishes four. Only the first one resembles a classic outage. The third is the most dangerous, because everything seems to function.

<a id="tbl-7-4"></a>



Table 7.4: Four ways an AI system fails in the business

| Failure | Example | How it is noticed | First response |
|:---|:---|:---|:---|
| Absent | Model supplier unavailable | Technical alarm | Switch to fallback |
| Slow or limited | Usage limit reached on a peak day | Waiting time | Reduce to essential functions |
| Wrong | New model version misreads delivery codes | Samples, complaints, changed distribution | Pause affected function, use rules |
| Withdrawn | Supplier ends a product; a regulator forbids the use | Notice, sometimes short | Planned replacement or manual process |



**Why it is needed.** Continuity plans usually describe the building without electricity. They rarely describe a system that gives confident and wrong information for two days. For this case, the ability to notice matters more than the ability to switch.

<a id="sec_7_5_3"></a>

### 7.5.3 Levels of Fallback

**Definition.** A fallback is the way in which the process continues with reduced quality when the AI component is unavailable or not trusted.

**Purpose.** It keeps the essential service alive and gives the technical teams time to repair.

**What it includes.** Several levels, ordered from small to large loss. Another model with the same function. The function with a simple rule or the last known good values. Service by people with a shorter list of functions. An honest message with a time for the answer. For each level: the trigger, the person who decides, the capacity and the way back. Capacity needs particular attention, since the people who did this work before may no longer be there.

**Why it is needed.** “In that case, employees take over” stands in many plans. Few of them state which employees. If the assistant handles a third of all contacts, its absence creates half as much work again for the remaining team, without any notice. A calculation on one line shows whether the sentence is a plan or a wish.

<a id="sec_7_5_4"></a>

### 7.5.4 Preserving Human Ability

**Definition.** Human ability is preserved when enough people retain the knowledge and practice to perform or judge the work that AI usually does.

**Purpose.** It keeps the fallback real and the supervision competent.

**What it includes.** A decision about which skills must remain, and in how many people. Regular practice, such as one planning day a month without the forecast. Rotation, so that new employees learn the work before they supervise it. Documentation of the manual method. For some skills, a conscious decision to let them go. <a href="ch08-workforce-skills-and-change.md#sec-workforce-skills-change">Chapter 8</a> connects this topic with training and careers.

**Why it is needed.** This is Bainbridge’s irony at the level of the enterprise. The better a system works, the less anyone practises, and the more its rare failure demands. After three years without practice, the manual process exists only in a document that nobody has tried.

<a id="sec_7_5_5"></a>

### 7.5.5 Practising the Absence

**Definition.** A continuity exercise removes or falsifies the AI service under controlled conditions and observes whether the business can continue.

**Purpose.** It finds the gap between plan and reality at a time of one’s own choosing.

**What it includes.** For critical uses, one exercise a year before the peak season. A switch-off for two hours in one region or team. A variation in which the system remains available and gives wrong answers prepared in advance. Observers from the business, not only from IT. Three figures: time until noticed, time until the fallback works, and the service level during the fallback. A list of improvements with dates.

**Why it is needed.** The first exercise is always embarrassing, and this is its value. Telephone numbers are out of date, access rights are missing, and the “simple rule” was last tested by a colleague who has left. On a quiet Tuesday in September, each discovery costs an hour. On a Saturday before Christmas, it costs the weekend.

**Example.** The retailer switched off its fresh-food forecast for one region on a Tuesday, with the knowledge of the regional manager only. After forty minutes a store called. The planners used last week’s values with a correction for the weather, as the plan prescribed. Nobody had considered the public holiday on Thursday, which last week had not contained. The fallback rule now uses the same day of the previous year for weeks with a holiday. The stores had 6% more waste on that day, and the improvement has been useful twice since.

> [!WARNING]
>
> ### Common Pitfall
>
> Availability as the only promise. The contract guarantees 99.9%, so the topic seems settled. The figure says nothing about wrong results, usage limits or a model withdrawn at short notice. Ask what the business would do in each of the four failure modes, and write the answer beside the contract.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the main fallback for a critical AI use.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Second model or supplier | Function is needed within minutes | Fast switch; second configuration must be evaluated regularly |
> | Simple rule or last good values | Predictions with stable patterns | Cheap and robust; quality falls after a few days |
> | People with a reduced service | Judgement needed, moderate volume | Flexible; requires retained skills and reserve capacity |

<a id="sec-redesigning-order-service"></a>

## 7.6 Worked Example — Redesigning Customer Order Service

**Context and constraints.** The strategy had chosen the ambition *redesign* for order service, and the assistant had been funded (<a href="ch04-ai-value-economics-and-funding.md#sec-ai-value-economics-funding">Chapter 4</a>). The head of customer service led about 230 agents. They answered about 2.6 million contacts a year, of which 600,000 concerned orders. The first project plan added the assistant in front of the existing process. Everything behind it remained: six queues, three approval steps for refunds and a target of six minutes per contact. The chief operating officer asked for a redesign of the flow within ten weeks and without additional staff. Works council representatives took part from the first day.

**Alternatives considered.** Three designs were compared on the same 400 real cases.

<a id="tbl-7-5"></a>



Table 7.5: Options considered for the redesign of order service

| Design | Core idea | Result in the comparison |
|:---|:---|:---|
| Assistant in front | Answers first, then the old process | Resolves questions, not problems; refunds still take four days |
| Copilot only | Agents work faster | Accepted by everyone; customers wait as long as before |
| Redesigned flow | Prevent, answer, act within limits, hand over | Chosen: 60% of cases need no second step |



**Outcome.** The group described one outcome: the customer knows where the order is, or the problem is solved, in a single contact. It then sorted the reasons for contact and assigned each to the simplest solution.

<a id="tbl-7-6"></a>



Table 7.6: Reasons for contact, new treatment and authority of the assistant

| Reason for contact | Share | New treatment | Highest authority of the assistant |
|:---|---:|:---|:---|
| Where is my order? | 45% | Message before the question; assistant answers the rest | 1 Informs |
| Return and refund | 22% | One conversation; refund starts when the parcel is scanned | 4 Acts up to 20 euros |
| Change or cancel | 17% | Assistant acts until the order is packed | 4 Acts within limits |
| Damaged or missing item | 10% | Assistant collects facts and photos and prepares the solution; a person approves it | 3 Acts after approval |
| Other and sensitive topics | 6% | Straight to a person | None |



Three approval steps for refunds became one limit and one weekly sample. Six queues became two, one for complex orders and one for sensitive cases. The six-minute target was abolished. It was replaced by the share of customers who did not need a second contact. Four experienced agents became supervisors of the assistant, with half of their time reserved for this work. The agents’ copilot received the same knowledge base, so that customers heard the same answer in every channel. <a href="#fig-7-6">Figure 7.6</a> shows where the assistant’s authority ends, at refunds of 20 euros, and that the hand-over to an agent carries the facts with it.



<a id="fig-7-6"></a>

![The redesigned order service with its limits and hand-over](../../assets/diagrams/rendered/ch07-retailer-service.png)

*Figure 7.6: The redesigned order service with its limits and hand-over*



**Costs and measures.** The redesign itself took nine weeks and about 140 working days, most of them from customer service. Messages before the question reduced contacts by 8%, or 48,000 a year. The median time from a return request to the refund fell from four days to one. The share of customers who needed a second contact for one matter, over the whole flow, fell from 27% to 16%. For order contacts, the average handling time of agents rose from six minutes to six and a half. The short contacts had gone to the assistant, and the business case had valued them as short. Satisfaction among agents rose slightly in the yearly survey, and the number who wanted to leave the team fell.

**Failure scenario.** On a Saturday in the second peak season, the model supplier was unavailable for three hours. The fallback was one line in the plan: “transfer to agents”. Seasonal hiring had been reduced because of the assistant, as agreed in the business case. About 400 additional customers reached a team that was already at its limit. Waiting time rose from 4 to 38 minutes, and the telephone system began to reject calls. Nobody had done anything wrong, and nobody had done the calculation. The process owner and the platform team then built three levels. The first is a second model for delivery questions, evaluated every month. The second is a page with the order status that works without any AI. The third is an offer to call back at a chosen time. The team also practises the absence every October. In the first exercise, the fallback took 25 minutes to start. In the second it took four.

> [!NOTE]
>
> ### Review Checklist — AI in the Business Architecture
>
> - □ Each use is linked to a capability, a value stream stage and a process owner.
> - □ The bottleneck is known, and the step after the AI has capacity.
> - □ Exceptions were designed before the normal case was automated.
> - □ Every decision in the use has an accountable role and a level of machine authority.
> - □ Reviewers have information, competence, time and authority to disagree.
> - □ Conditions for raising and lowering authority are written down and enforced in the system.
> - □ Hand-overs carry the facts, and supervision has working hours and a name.
> - □ Customers know that they deal with AI and can reach a person easily.
> - □ Effects on partners were discussed with them before the change.
> - □ Critical uses have a calculated fallback that is practised every year.

*Developed as a case:* [The work around two assistants](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/work-around-assistants/index.html).

<a id="sec_7_7"></a>

## 7.7 Chapter Review

<a id="sec_7_7_1"></a>

### 7.7.1 Key Takeaways

- A faster step rarely improves a process unless the flow around it is redesigned.
- The remaining cases become harder after automation, so targets and staffing must change.
- Sorting and filtering are decisions too, and they need an accountable person.
- Machine authority has levels, set by consequence, reversibility and measured quality.
- Review is meaningful only when the reviewer has the time, information and power to disagree.
- The enterprise answers for what its AI says, and it owes customers honesty and a way to a person.
- A fallback without calculated capacity and practice is only a sentence in a plan.

<a id="sec_7_7_2"></a>

### 7.7.2 Review Questions

1.  Why can AI speed up a step considerably without changing the result for the customer (Section 7.1)?
2.  Which criteria determine how much authority a system may have in a type of decision (Section 7.2)?
3.  Why do tacit rules matter more when an agent joins a process, and how can they be collected (<a href="#sec-redesigning-work-agents">Section 7.3</a>)?
4.  What does the case of the airline chatbot imply for the sources that an assistant may use (<a href="#sec-customer-partner-impact">Section 7.4</a>)?
5.  In the retailer’s case, why was “transfer to agents” not a sufficient fallback, and what replaced it (<a href="#sec-redesigning-order-service">Section 7.6</a>)?

<a id="sec_7_8"></a>

## 7.8 Further Reading

<!-- library:further-reading ch07 -->

- Parasuraman, R., Sheridan, T. B. and Wickens, C. D. “A Model for Types and Levels of Human Interaction with Automation”. *IEEE Transactions on Systems, Man, and Cybernetics, Part A*, 30(3),
  2000. 
- Bainbridge, L. “Ironies of Automation”. *Automatica*, 19(6), 1983.
- Hammer, M. “Reengineering Work: Don’t Automate, Obliterate”. *Harvard Business Review*, July–August 1990.
- Agrawal, A., Gans, J. and Goldfarb, A. *Power and Prediction: The Disruptive Economics of Artificial Intelligence*. Harvard Business Review Press, 2022.
- Iansiti, M. and Lakhani, K. R. *Competing in the Age of AI*. Harvard Business Review Press, 2020.
- Mollick, E. *Co-Intelligence: Living and Working with AI*. Portfolio, 2024.
- Dell’Acqua, F. et al. “Navigating the Jagged Technological Frontier: Field Experimental Evidence of the Effects of Artificial Intelligence on Knowledge Worker Productivity and Quality”. *Organization Science*, 37(2), 2026; first published as a Harvard Business School working paper,
  2023. 
- Business Architecture Guild. *A Guide to the Business Architecture Body of Knowledge (BIZBOK Guide)*.
- The Open Group. *TOGAF Series Guide: Value Streams*. The TOGAF Standard, 10th Edition.
- Court of Justice of the European Union. *Case C-634/21, SCHUFA Holding (Scoring)*. Judgment of 7 December 2023.
- Civil Resolution Tribunal of British Columbia. *Moffatt v. Air Canada*, 2024 BCCRT 149.
- ISO 22301:2019. *Security and Resilience — Business Continuity Management Systems — Requirements*, with Amendment 1:2024 (climate action changes).
- Object Management Group. *Business Process Model and Notation (BPMN)*.
- Rosenthal, C. and Jones, N. *Chaos Engineering: System Resiliency in Practice*. O’Reilly Media,
  2020. 

<!-- /library -->

---

← [6. Portfolio Prioritization and Roadmap](ch06-portfolio-prioritization-and-roadmap.md) · [Contents](../../README.md) · [8. Workforce, Skills and Change](ch08-workforce-skills-and-change.md) →
