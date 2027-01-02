← [18. Sourcing Models and Vendors](ch18-sourcing-models-and-vendors.md) · [Contents](../../README.md) · [20. Architecture Governance for AI](ch20-architecture-governance-for-ai.md) →

<a id="sec-enterprise-agent-architecture"></a>

# 19. Enterprise Agent Architecture

An assistant that gives a wrong answer has made a mistake. An agent that takes a wrong action has caused an event. This step from saying to doing changes the questions an enterprise must answer. Who sent the agent? In whose name does it act? What may it spend, change or promise? Who notices when two agents work against each other? The design of a single agent belongs to the *AI Systems Architecture Handbook*. This chapter deals with the level above it: many agents, from different teams and suppliers, acting in one enterprise. It treats them as actors with an identity, a mandate and an owner. It explains the state of the standards for cooperation, and it shows how to operate a population of agents. The final example registers the first three agents in the stores. Each of them behaved exactly as intended, and together they filled the refrigerators with fish that nobody wanted.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Teams or suppliers want to introduce agents that act in enterprise systems.
> - Nobody can say how many agents exist, or which rights they have.
> - An approval step has become a formality, because hundreds of requests arrive per day.
> - A decision on protocols for tools and cooperation between agents is due.
> - Several agents influence the same process, stock, price or customer.

> [!TIP]
>
> ### Key Takeaway
>
> Give every agent an identity, an owner, a written mandate and an off switch before it receives access to a tool. Enforce limits outside the model. Then look at the population: the risk of agents lies increasingly in what they do to each other.

<a id="sec-agents-as-actors"></a>

## 19.1 Agents as Enterprise Actors

The word “agent” is used for very different things. For governance, neither the technology nor the marketing name matters. What matters is what a system can bring about. This section describes agents from the perspective of the enterprise. <a href="#fig-19-1">Figure 19.1</a> shows that an agent becomes an actor because it chooses its own steps and has effects on others, under a principal’s order and an owner’s mandate.



<a id="fig-19-1"></a>

![What makes a system an actor in the enterprise](../../assets/diagrams/rendered/ch19-actors.png)

*Figure 19.1: What makes a system an actor in the enterprise*



<a id="sec_19_1_1"></a>

### 19.1.1 What Counts as an Agent

**Definition.** An agent, in this book, is software that uses a model to choose its own steps and can cause effects in other systems.

**Purpose.** The definition determines which systems need the additional rules of this chapter.

**What it includes.** Two features: choice of the steps, and effect. A fixed workflow that calls a model at one point is not an agent, even if the supplier calls it one. An assistant that can only read has the first feature and hardly the second. The table shows the boundaries. In cases of doubt, the effect decides. Systems that can send, buy, change or delete are registered as agents.

<a id="tbl-19-1"></a>



Table 19.1: Which systems count as agents

| System | Chooses its steps | Causes effects | Treated as an agent |
|:---|:---|:---|:---|
| Workflow with a model for classification | No | Yes | No; the rules for AI uses (<a href="ch12-ai-inventory-and-risk-tiering.md#sec-ai-inventory-risk-tiering">Chapter 12</a>) are enough |
| Assistant that searches documents | Partly | No | No, an assistant |
| Assistant that can create a refund | Partly | Yes | Yes |
| System that plans and orders goods | Yes | Yes | Yes |



**Why it is needed.** Suppliers rename existing functions “agents”, and teams avoid the word in order to escape the rules. Both make lists useless. With the two features, a product owner can classify a system in a minute, and the result is the same in every department.

<a id="sec_19_1_2"></a>

### 19.1.2 Kinds of Agents by Origin

**Definition.** The origin of an agent describes who developed it, where it runs and under whose control it is.

**Purpose.** It determines which possibilities of influence the enterprise has.

**What it includes.** Four origins. Own agents on the enterprise’s platform, with full insight. Agents of suppliers within purchased products, with limited settings (<a href="ch18-sourcing-models-and-vendors.md#sec-sourcing-models-vendors">Chapter 18</a>). Personal agents that employees build with office tools, often in large numbers. External agents of customers and partners, which appear at the enterprise’s interfaces. For each origin there is an entry point and a minimum: registration for the first three, and recognition with limits for the fourth.

**Why it is needed.** Governance usually looks at the first group, since it is visible. Growth takes place in the other three. The retailer found 140 personal agents after the introduction of an office tool. Most sorted e-mails. One sent quotations to business customers, with prices from a table of the previous year.

<a id="sec_19_1_3"></a>

### 19.1.3 Principal, Agent and Owner

**Definition.** The principal is the person or function in whose name an agent acts, while the owner is responsible for the agent itself.

**Purpose.** The distinction clarifies authority and accountability.

**What it includes.** Two basic cases. The agent acts for a person who gave the order, with no more rights than this person has. Or it acts for a function, such as store replenishment, with its own narrowly defined rights. The owner is always a named person in the business. The developer or supplier is responsible for the technology. The agent itself is responsible for nothing. How identity and delegation are implemented technically is described in [Section 9.5 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch09-workload-and-machine-identity.md#sec-ai-agent-identity).

**Why it is needed.** “The agent ordered it” is not an answer for a supplier who demands payment. In law and in the organization, someone has always ordered. If the role of the principal is unclear, it is discovered in the first dispute. Employees also need clarity: may they contradict an agent, and whom do they ask?

<a id="sec_19_1_4"></a>

### 19.1.4 Where Agents Are Worthwhile

**Definition.** Agent suitability is the assessment of whether a task justifies free choice of steps by a model.

**Purpose.** It avoids agents where a simpler solution is better.

**What it includes.** Suitable tasks: many variants, several systems, clear goal, verifiable result, errors that can be corrected. Unsuitable tasks: fixed sequence, few variants, irreversible consequences, results that cannot be checked. Order of solutions: rule, workflow, workflow with a model, agent. Comparison of cost, since an agent often needs many model calls for one task. Beginning with an agent that proposes, followed by greater authority after evidence.

**Why it is needed.** Agents are fascinating to watch. They find a way to the goal that no one has programmed, and on Tuesdays they find a different one. For the approval of holidays, this is a disadvantage. The retailer replaced four of its first seven agent ideas with ordinary workflows, which were cheaper, faster and always the same.

<a id="sec_19_1_5"></a>

### 19.1.5 Consequences for the Architecture

**Definition.** Agent readiness is the extent to which systems and interfaces are prepared for use by agents.

**Purpose.** It makes safe actions possible without rebuilding each agent.

**What it includes.** Interfaces with business meaning, such as “propose order”, instead of direct access to tables. Rules enforced in the system and not only in the instructions of the agent. A preview mode that shows the effect of an action. Reversal as a normal function. Protection against repeated execution. Limits of volume, because an agent asks faster than a person clicks. Clear error messages that a model can interpret. Marking of actions as performed by an agent.

**Why it is needed.** Many systems trust their users, since they see a screen with warnings. An agent sees no screen. It finds that an order for 10,000 instead of 10 is technically possible. The protection that used to lie in human attention must move into the interface, and there it is useful for everyone.

**Example.** The first count at the retailer produced 23 systems called “agent” by suppliers or teams. According to the two features, nine were agents. Eleven were workflows, and three were assistants without effects. At the same time, the count found six agents under other names. One of them, inside a tool for social networks, answered customers’ comments publicly. The board received two lists: nine plus six agents, each with an owner, and 14 systems that needed no mandate and stayed ordinary entries in the register.

> [!WARNING]
>
> ### Common Pitfall
>
> Agents as digital colleagues. They receive names, pictures and a place on the organization chart. Employees begin to assume judgement and responsibility where there is none. When something goes wrong, the “colleague” is to blame. Speak of agents as tools with a mandate, and name the person who is accountable.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the form of automation for a task.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Fixed workflow, a model at individual steps | Steps are known | Predictable, cheap; new variants need changes |
> | Agent that proposes, person decides | Many variants, consequences matter | Flexible with control; people’s time is needed |
> | Agent that acts within limits | High volume, reversible, evidence available | Greatest relief; needs mandate and monitoring |

*Developed as a case:* [Flows that nobody had ordered](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/flows-built-by-employees/index.html).

<a id="sec-agent-registry-identity"></a>

## 19.2 Agent Registry and Identity

An enterprise knows its employees and, with some effort, its servers. Agents lie between the two. They act like employees and multiply like software. This section describes how they become known.

At system level, the *AI Systems Architecture Handbook* covers the identity under which an agent acts in [Section 16.3](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch16-security-and-privacy-by-design.md#sec-agent-identity-access). <a href="#fig-19-2">Figure 19.2</a> shows that an agent gets an identity only after its entry in the registry, and that a missed confirmation pauses it.



<a id="fig-19-2"></a>

![No access without an entry in the registry](../../assets/diagrams/rendered/ch19-registry.png)

*Figure 19.2: No access without an entry in the registry*



<a id="sec_19_2_1"></a>

### 19.2.1 The Agent Registry

**Definition.** The agent registry is the list of all agents with purpose, owner, identity, tools, mandate and state.

**Purpose.** It is the basis for access, supervision and withdrawal.

**What it includes.** It extends the register of AI uses (<a href="ch12-ai-inventory-and-risk-tiering.md#sec-ai-inventory-risk-tiering">Chapter 12</a>) and does not replace it. One use can have several agents. The table shows the additional facts. Two of them are often forgotten: what the agent changes, and which other agents read that. Entries are created by the platform when an agent is set up. For agents of suppliers, the product owner makes the entry. Technical requirements for such a registry are listed in [Section 9.5 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch09-workload-and-machine-identity.md#sec-ai-agent-identity).

<a id="tbl-19-2"></a>



Table 19.2: Facts in the agent registry

| Fact | Example | Used for |
|:---|:---|:---|
| Owner and principal | Head of store replenishment | Accountability |
| Tools and rights | Read stock, propose order | Access |
| Mandate and limits | Up to 300 euros per article and day | Enforcement |
| Effects | Order quantities, sales signal | Search for interactions |
| Off switch | Who, how, fallback mode | Incidents |



**Why it is needed.** In an incident, the first question is: which agents can do this? If the answer requires a survey, it comes on Thursday. A registry that is only a table is outdated after a month. A registry on which access depends stays current, because without an entry nothing works.

<a id="sec_19_2_2"></a>

### 19.2.2 One Identity per Agent

**Definition.** An agent identity is a unique, verifiable identity assigned to exactly one agent.

**Purpose.** It makes actions attributable and rights revocable.

**What it includes.** No shared accounts, no use of an employee’s login. <a href="#sec_19_2_6">Section 19.2.6</a> describes delegated rights for personal agents. A short-lived proof issued by the platform instead of a stored password. Information on the principal in each request. Separate identities for test and operation. Rights from the mandate and nothing else. Blocking within minutes. The field is moving. In February 2026, NIST’s National Cybersecurity Center of Excellence published a concept paper on the identity and authorization of software and AI agents. It proposes to apply existing identity standards to agents.

**Why it is needed.** In the first pilots, agents often work with the account of the developer. They can then do everything that the developer can do, and the records show a person who was asleep at the time. After an error, blocking the agent also locks out the colleague.

<a id="sec_19_2_3"></a>

### 19.2.3 Discovery of Unknown Agents

**Definition.** Agent discovery finds agents that work without an entry in the registry.

**Purpose.** It closes the gap between the list and reality.

**What it includes.** Clues: calls at the gateway with unknown identity, login permissions for third-party applications, unusually regular activity, new functions of suppliers, invoices. Search for personal agents in office tools through administration reports. A friendly procedure: registration within four weeks without consequences, afterwards blocking. For small personal agents, a simple collective rule instead of individual entries. A monthly number: unknown agents found.

**Why it is needed.** Agents can be created without programming, in an afternoon. This is good, since those who know the work build the help. It also means that no list is ever complete. The aim is not a complete registry. The aim is that an agent without an entry cannot reach anything important.

<a id="sec_19_2_4"></a>

### 19.2.4 From Creation to Retirement

**Definition.** The agent life cycle comprises creation, test, release, change, pause and retirement, with a check at each transition.

**Purpose.** It ensures that rights exist only as long as the task does.

**What it includes.** Creation with a mandate and minimal rights. Test in a protected environment with invented consequences. Release with a low limit. Change: a new model, new tool or new instruction leads to repeated tests. Pause: rights are suspended, and the state is retained. Retirement: identity deleted, open tasks handed over, records kept. Automatic pause if the owner leaves the enterprise or does not confirm the need every six months.

**Why it is needed.** People leave the enterprise with a procedure, and even that is not always successful. Agents do not leave. They continue working after the project ends, with rights that no one remembers granting. The question every six months takes the owner one click. For one in seven agents at the retailer, the click never came.

<a id="sec_19_2_5"></a>

### 19.2.5 Agents From Outside

**Definition.** External agents are agents of customers, partners or unknown parties that use the enterprise’s offers and interfaces.

**Purpose.** Recognizing them permits useful automation and prevents abuse.

**What it includes.** Agents of customers who search, compare and buy. Agents of partners, with a contract and their own identity. Unknown ones, treated like other automatic access. Decisions: which functions are open to them, with which limits, and how does the customer confirm a purchase? Honest information in machine-readable form, such as prices and availability. A responsible function in the business, for example the head of online trade. Protection against manipulation of the enterprise’s own agents by foreign ones.

**Why it is needed.** Purchases by agents of customers were still rare in 2026, and they were growing. An enterprise that blocks everything automatic also blocks customers. One that permits everything receives orders that no one wanted. The first question is a business one: what do we want an agent to be able to do here?

<a id="sec_19_2_6"></a>

### 19.2.6 Flows and Agents Built Without Code

**Definition.** This frame determines who in the enterprise may build flows and agents on visual platforms, with which connections and for whom.

**Purpose.** It lets the business automate its own work without creating a second, invisible application landscape.

**What it includes.** Three zones are a useful starting point, since they connect freedom with reach. The provider of one large platform recommends a similar division, with reading only in the first zone.

<a id="tbl-19-3"></a>



Table 19.3: Zones for flows and agents built without code

| Zone | Who builds | Connections | For whom | Entry condition |
|:---|:---|:---|:---|:---|
| Personal | Everybody after a short training | Own data; drafts and changes only in the builder’s own mailbox and files; no sending | The builder | Collective rule, automatic entry |
| Team | Trained builders in the business | Approved connectors, limited writing | One team or department | Owner, second person, test cases; standard mandate for agents |
| Enterprise | Professional developers with the business | As the architecture review or the mandate allows | Several units, customers | Architecture review, operation; own mandate for agents |



A flow with fixed steps follows the rules for AI uses (<a href="ch12-ai-inventory-and-risk-tiering.md#sec-ai-inventory-risk-tiering">Chapter 12</a>) and needs no mandate. In the team and enterprise zones, an agent that causes effects needs an entry, an identity of its own and a mandate. In the team zone, a standard mandate is enough. The personal zone is the only exception. There, the platform makes the entry, and the collective rule takes the place of the mandate. Flows and agents act with delegated rights of the builder, never with the login itself. Their actions are marked, and they end with the builder’s account. In the decision table of this section, the personal zone is the fixed frame, and the team zone is the registration with support. The frame is enforced by the platform and not by a guideline. Connectors are divided into approved, approved for one zone, and blocked. Combinations count too: a flow that reads customer data and may write to the outside belongs to the highest zone. The environment of each zone has its own data and its own rights. One supported platform is better than five tolerated ones, and it is chosen like any other platform (<a href="ch16-shared-ai-platform-strategy.md#sec-shared-ai-platform-strategy">Chapter 16</a>). The *Enterprise Architecture Handbook* treats applications built by the business in [Section 11.5.3](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch11-application-portfolio-management.md#sec_11_5_3). The *AI Systems Architecture Handbook* describes the design of a single flow in [Section 10.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch10-agent-architecture-patterns.md#sec-workflows-agents).

Training covers the typical errors. OWASP has extended its list for low-code to all development by employees who are not developers, agents included. It begins with blind trust in what a platform, a template or a model delivers. Impersonation of accounts and misuse of authorization follow. The second arises when a flow runs with the login of its builder. The third arises when connections have too many rights, are shared or never expire.

**Why it is needed.** The department that waits nine months for an integration builds it itself, on a Thursday, with a free account. The flow works. It copies the customer list to a provider whom nobody knows, every hour.

<a id="sec_19_2_7"></a>

### 19.2.7 From Personal Help to Managed System

**Definition.** This transition turns a flow or agent that has become important into a system with an owner, operation and proof.

**Purpose.** It prevents the enterprise from depending on something that only one person can repair.

**What it includes.** Five signs can be measured on the platform. People other than the builder depend on it. It writes to a system of record. It handles personal data beyond the builder’s own mailbox and files. A closing or a delivery waits for it. It runs so often that nobody could replace it by hand for a week. A sign that breaks a condition of the present zone stops this step at once, until the flow is in the right zone. Any other sign leads to a conversation, and two lead to the next zone. The transition has a small path. An owner in the business is named. The rights move from the person to an identity of its own. Rules and test cases are written down. The team decides between keeping the flow, rebuilding it as software and ending it. The builder stays involved, since nobody knows the process better.

The way back exists as well. In addition to the confirmation every six months (<a href="#sec_19_2_4">Section 19.2.4</a>), a flow without a run in 100 days is paused. The exception is a longer rhythm that its owner has entered, such as an annual closing. After another 90 days and a notice to the owner, it is deleted, and its records are kept. If the builder leaves, personal flows end. If the owner of a team flow leaves, a deputy takes over on the same day, or the flow is paused. Without a new owner within four weeks, it is retired. One large software provider reports that it deletes the agents of individual employees when they leave.

**Why it is needed.** Every enterprise has the spreadsheet on which the monthly closing depends. The next generation of this spreadsheet sends e-mails, calls a model and makes decisions. It deserves attention before its author goes on holiday.

**Example.** The retailer linked the registry with the identity service. An agent without an entry receives no proof of identity and hence no access to interfaces of the platforms. In the first month, eleven requests were refused. Eight came from forgotten tests. Two came from teams that had not known the rule and registered on the same day. The eleventh was an agent of a supplier that attempted every night to read a customer table. It had been doing so for five months, with a permission from the time of its installation.

> [!WARNING]
>
> ### Common Pitfall
>
> Registry as a form. Teams must fill in 45 fields for each agent, including personal ones that sort e-mails. After three months there are 20 entries and an estimated 300 agents. Register automatically what the platform already knows, ask for five facts, and handle small personal agents by a common rule.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to deal with agents that employees build themselves.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Not permitted | Highly regulated environment | Clear; people use private tools instead |
> | Permitted within a fixed frame: own data, no sending outside | Broad use of office tools | Many ideas, low risk; the frame must be technically enforced |
> | Permitted after registration, with support | Employees with experience, good platform | Useful agents spread; effort for care |

*Developed as a case:* [Flows that nobody had ordered](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/flows-built-by-employees/index.html).

<a id="sec-agent-mandates"></a>

## 19.3 Mandates, Limits and Approvals

Employees who sign contracts for the enterprise have a written authorization with a limit. Agents need the same. This section transfers the idea of the mandate and explains how approval by people remains meaningful. The five levels of authority were introduced in <a href="ch07-ai-in-the-business-architecture.md#sec-ai-business-architecture">Chapter 7</a>.

At system level, the *AI Systems Architecture Handbook* covers action guardrails that count limits outside the model in [Section 15.3](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch15-safety-and-guardrail-architecture.md#sec-action-guardrails). For engineering teams, the *AI Software Engineering Handbook* covers budgets, termination and the emergency stop in the runtime in [Section 8.5](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch08-agent-runtime-design.md#sec-budgets-termination). <a href="#fig-19-3">Figure 19.3</a> shows the control point between the agent and the system, which lets an action through, sends it to a person, or refuses it, and records each case.



<a id="fig-19-3"></a>

![Limits are enforced between the agent and the system](../../assets/diagrams/rendered/ch19-mandate.png)

*Figure 19.3: Limits are enforced between the agent and the system*



<a id="sec_19_3_1"></a>

### 19.3.1 The Written Mandate

**Definition.** A mandate describes what an agent may do, for whom, within which limits and until when.

**Purpose.** It makes authority a decision of the business and not a by-product of technology.

**What it includes.** Task in one sentence. Permitted actions, and explicitly forbidden ones. Limits: value, quantity, number per hour, group of customers, time of day. Level of authority. Cases that must be handed over. Duration, at most one year. Signature of the owner. For elevated tiers, the board examines the mandate as part of the assessment. One page is enough. The technical rights are derived from it, and an automatic comparison shows deviations.

**Why it is needed.** Without a mandate, an agent may do what its access permits. This has usually been chosen for reasons of convenience. In the mandate, somebody from the business must write down: “may change prices by up to 20%”. In that moment, the right discussion begins, and it is held by the right people.

<a id="sec_19_3_2"></a>

### 19.3.2 Enforcement Outside the Model

**Definition.** External enforcement checks each action of an agent against its mandate at a point that the model cannot influence.

**Purpose.** It keeps limits effective even when the agent is mistaken or manipulated.

**What it includes.** A control point between agent and system, or in the system itself. Check of identity, action, value and accumulated total. The total is important: a hundred actions of 20 euros are 2,000 euros. Refusal with an understandable reason. Recording of every attempt, including refused ones. No possibility for the agent to change its own limits. The architecture of the control point is part of the *AI Systems Architecture Handbook*, in [Section 15.3](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch15-safety-and-guardrail-architecture.md#sec-action-guardrails) and [Section 10.4.2](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch10-agent-architecture-patterns.md#sec_10_4_2).

**Why it is needed.** An instruction such as “never grant more than 20 euros” is a request. It works almost always. An attacker, an unusual case or a new version of the model finds the exception. The OWASP list of risks for agentic applications contains several entries that end in the same place: the agent has used a right that it should not have had.

<a id="sec_19_3_3"></a>

### 19.3.3 Approvals That Mean Something

**Definition.** A meaningful approval is a human decision made with sufficient time, information and freedom to say no.

**Purpose.** It preserves human control where it is really necessary.

**What it includes.** Few approvals, for consequences that are large, unusual or irreversible. Information for the decision: what, why, on what basis, what happens if it is refused. Groups of similar small actions instead of individual questions. Measurement: share of refusals, time per decision. A refusal rate of zero with three seconds per case is a sign that nobody is examining. Occasional planted errors, as in <a href="ch14-responsible-ai-policies-and-controls.md#sec-responsible-ai-controls">Chapter 14</a>. A deputy, and a rule for the case that no answer comes.

**Why it is needed.** The number of approvals is often used as proof of safety. In truth, attention falls with every further request. A supervisor who confirms 400 actions a day is not controlling the agent. The person is supplying a signature, and will be named later as the one responsible.

<a id="sec_19_3_4"></a>

### 19.3.4 Growing and Shrinking Authority

**Definition.** Adaptive authority changes the limits of an agent according to evidence from operation.

**Purpose.** It connects trust with proof and makes withdrawal normal.

**What it includes.** Conditions for the next level: number of cases, share of agreement, no serious incident, stable over a period. Decision by the owner, and by the board from a certain level. Automatic reduction: if quality falls below a limit, the agent returns to proposals. Different levels for different cases, such as low values and regular customers. Changes of model or tools reset the evidence in part. Every change is recorded with a reason.

**Why it is needed.** Authority is usually only ever increased. After a year without problems, the conditions are no longer questioned. If reduction happens automatically and often in small steps, it loses its drama. For the owner, it is a setting and not a defeat.

<a id="sec_19_3_5"></a>

### 19.3.5 The Off Switch

**Definition.** The off switch is a tested possibility of stopping an agent or a group of agents immediately and in an orderly manner.

**Purpose.** It limits damage when something unexpected happens.

**What it includes.** Levels: one action, one agent, all agents with a certain tool, all agents. People authorized to do it, including the shift supervisor on site. Effect within minutes. Treatment of tasks in progress: complete, reverse or hand over. Fallback mode for the business, with people who know how to do the work. Exercise twice a year. After switching off: who decides on switching on again?

**Why it is needed.** During an incident, two questions cost the most time: “May I do this?” and “What happens then?” Stopping an agent took the retailer 47 minutes in the first exercise, of which three were technical. In the remaining 44 minutes, people looked for someone who was allowed to decide.

**Example.** The order assistant was permitted to refund up to 20 euros by itself. A fraudster discovered this and requested 19 euros for each of 60 orders from different accounts. Every single refund was within the limit. The control point stopped the series at the 26th, since the total per hour was limited to 500 euros. The mandate had originally contained only the limit per case. The total had been added after a question by the internal auditor: “And how often may it do that?” The damage was 494 euros.

> [!WARNING]
>
> ### Common Pitfall
>
> Human in the loop as decoration. The documentation states that a person approves every action. In operation, there is a button “approve all”, since the work could not be done otherwise. Decide honestly: either the approval is needed, and there must be time for it, or a limit and a sample replace it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the form of control for the actions of an agent.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Approval before each action | Irreversible, high value, few cases | Strong control; slow, risk of routine |
> | Limits with samples afterwards | Many small, reversible actions | Scales; damage up to the limit is accepted |
> | Delay with a right to object | Medium consequences, regular process | People act only when necessary; objection must be easy |

*Developed as a case:* [Flows that nobody had ordered](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/flows-built-by-employees/index.html).

<a id="sec-agent-interoperability"></a>

## 19.4 Interoperability Standards for Agents

Agents need connections to tools and to other agents. Until 2024, every connection was built individually. Since then, open protocols have emerged, and they are developing quickly. This section explains their purpose and the attitude an enterprise should take towards them.

At system level, the *AI Systems Architecture Handbook* covers messages between agents and the Agent2Agent protocol in [Section 11.3](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch11-multi-agent-systems-and-protocols.md#sec-agent-communication). For engineering teams, the *AI Software Engineering Handbook* covers building MCP servers in [Section 7.4](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch07-structured-output-tools-and-contracts.md#sec-building-mcp-servers). <a href="#fig-19-4">Figure 19.4</a> shows the two kinds of connection, to tools and to a partner’s agent, both under the enterprise’s own mandate, limits and owner.



<a id="fig-19-4"></a>

![Two kinds of connection, and the enterprise’s own rules above them](../../assets/diagrams/rendered/ch19-protocols.png)

*Figure 19.4: Two kinds of connection, and the enterprise’s own rules above them*



<a id="sec_19_4_1"></a>

### 19.4.1 What Standards Regulate

**Definition.** Interoperability standards for agents define how agents discover and call tools, and how they exchange tasks with other agents.

**Purpose.** They reduce the number of individual connections and the dependence on a single supplier.

**What it includes.** Two directions. From agent to tool: the Model Context Protocol (MCP) describes offers, calls and results. From agent to agent: the Agent2Agent protocol (A2A) describes abilities, tasks and their state. In addition, there are existing standards for identity, events and interfaces, which remain valid. Not regulated: whether an action is permitted, sensible or paid for. These rules belong to the enterprise.

**Why it is needed.** A common plug does not make a device safe. It only makes it easy to connect. This is precisely why rules become more important with the success of the standards. Earlier, a connection took three weeks, and in that time somebody thought about it. Now it takes three minutes.

<a id="sec_19_4_2"></a>

### 19.4.2 Agent to Tool

**Definition.** A tool protocol lets an agent use functions and data of other systems through a uniform description.

**Purpose.** It makes one tool usable by many agents and one agent independent of individual tools.

**What it includes.** The Model Context Protocol is maintained under the Agentic AI Foundation, part of the Linux Foundation. Its specification of 28 July 2026 made requests independent of sessions, which simplifies operation behind ordinary load distribution. It also aligned authorization more closely with established standards and introduced a policy for deprecated functions. For the enterprise: a catalogue of approved servers, each with an owner. No connection to unknown servers. Descriptions of tools are treated as input that could manipulate a model.

**Why it is needed.** Thousands of servers are available publicly, of very different quality. An employee connects one with a click, and an agent receives new abilities and a foreign text in its instructions. A catalogue with 30 examined servers fulfils nearly all needs and makes the remaining cases a conscious decision.

<a id="sec_19_4_3"></a>

### 19.4.3 Agent to Agent

**Definition.** A cooperation protocol lets agents of different origin describe their abilities and hand over tasks.

**Purpose.** It permits a division of labour without a common platform.

**What it includes.** The A2A protocol uses a card with which an agent describes its abilities, its address and its requirements. Tasks have a state, so that long-lasting work can be followed. Version 1.0 was published in 2026, and in August the project joined the Agentic AI Foundation. Within the enterprise, a simple service call is often sufficient. The protocol becomes useful at boundaries: between suppliers, or between enterprise and partner. Each handover needs its own mandate, because authority must not grow along a chain.

**Why it is needed.** If agent A may not see customer data but can ask agent B, the limit has been bypassed. No protocol prevents this by itself. The rule for people applies here too: an order may only be passed on with the rights that the person giving it has.

<a id="sec_19_4_4"></a>

### 19.4.4 Choosing in a Moving Field

**Definition.** Standard adoption policy determines when and how the enterprise relies on young standards.

**Purpose.** It uses the benefits without having to rebuild every six months.

**What it includes.** Three states in the catalogue of standards: observe, use with a protective layer, use generally. Fixed versions, with updates at chosen times. Encapsulation: agents do not depend on details of the protocol but on a thin layer of the platform. Criteria: open administration, several independent implementations, handling of security reports, deprecation policy. Requirements for suppliers: support of the open standard, with export. A review every six months.

**Why it is needed.** Waiting for the finished standard means building individual connections for years. Following every version means constant work. The middle way costs a thin layer. When the protocol abolished its sessions in 2026, the retailer changed this layer in eight days, and none of its agents noticed.

<a id="sec_19_4_5"></a>

### 19.4.5 Standards and Guidance on Governance

**Definition.** Agent governance guidance comprises frameworks and catalogues that describe responsible development and use of agents.

**Purpose.** It helps to find gaps and to use a common language with partners and authorities.

**What it includes.** Singapore’s Infocomm Media Development Authority published a *Model AI Governance Framework for Agentic AI* in January 2026 and updated it in May. It has four dimensions: assess and bound the risks, make humans meaningfully accountable, implement technical controls, and enable end-user responsibility. The OWASP list for 2026 names ten security risks. NIST started an initiative on standards for agents in February 2026. <span data-source="iso-iec-42001">ISO/IEC 42001</span> and the <span data-source="eu-regulation-2024-1689">AI Act</span> apply to agents as well, without naming them specially.

**Why it is needed.** There is no lack of recommendations, and none was written for a certain enterprise. The retailer compared its own rules with the four dimensions of the Singaporean framework in one day. Three were well covered. For the fourth, the abilities of end users, it had nothing. The employees who work with agents every day had been forgotten.

<a id="sec_19_4_6"></a>

### 19.4.6 Purchases by Agents

**Definition.** Agent commerce standards describe how an agent finds an offer, proves its authority and completes a purchase for a person.

**Purpose.** They let the enterprise accept such orders without guessing who has ordered what.

**What it includes.** Four questions are regulated in different places. *Which offer?* Protocols for commerce describe products, baskets and the way to the checkout. *Who is calling?* Drafts for signed requests let an agent identify itself to a website. *What did the person permit?* A *purchase mandate* is a signed record of the limits set by the person, such as product, amount and period. It is not the mandate of <a href="#sec_19_3_1">Section 19.3.1</a>, which the enterprise gives its own agents. *Who pays?* Payment protocols connect the purchase mandate with the payment.

The field is young and moves quickly. In April 2026, the FIDO Alliance announced standards work in two groups, one for authentication by agents and one for payments. Two proposals for mandates were contributed. Competing protocols for commerce existed at the end of 2026, and one had been reduced in scope after a few months. “Observe” is therefore the right state for most of them (Section 19.4.4). Whoever already accepts such orders uses a protective layer.

Which actions are open to customers’ agents is decided first (Sections <a href="ch07-ai-in-the-business-architecture.md#sec_7_4_4">7.4.4</a> and <a href="#sec_19_2_5">19.2.5</a>). Some decisions belong to the enterprise and to no protocol. It remains the seller, with its prices, its conditions and its checks against fraud. It decides which goods an agent may buy. Goods with an age limit and expensive single items go to the person for confirmation. Consumer rights apply to the person, whoever pressed the button, and the legal department examines how the mandatory information reaches that person. The record contains order, agent, mandate and confirmation, because a dispute begins with the sentence “I never ordered that”.

**Why it is needed.** An agent is told to buy “the grey sofa”. It buys two, because the first confirmation came late. Two things prevent this. The agent sends the same order number again when it repeats an attempt, and the shop accepts each number once. The mandate covers one sofa and is used up after the first purchase. The second order is then refused before the van is loaded.

<a id="sec_19_4_7"></a>

### 19.4.7 A Catalogue of Extensions

**Definition.** The catalogue of extensions lists the skills, plugins, connectors and tool servers that employees and agents may install.

**Purpose.** It treats small installations as what they are: software and suppliers with access.

**What it includes.** Extensions arrive on many paths: in assistants, in coding tools, on visual platforms. The catalogue of tool servers from <a href="#sec_19_4_2">Section 19.4.2</a> is a part of it. For the enterprise, the same five questions apply to all extensions. Who made it, and who maintains it? What does it read, and where does it send data? Does it contain programs? Which version was examined? Who inside the enterprise is responsible?

<a id="tbl-19-4"></a>



Table 19.4: Classes of extensions and their examination

| Class | Example | Examination |
|:---|:---|:---|
| Text only, own source | House style for letters | Owner and second person |
| With programs or access to data | Connection to the calendar | Security check, fixed version |
| From outside | Package from a public marketplace | As above, plus supplier check; copy in the own catalogue |



The tools are set centrally so that only the catalogue can be used. A request for a new entry receives an answer within five working days, otherwise people find other ways. Entries that nobody has used for six months are removed. If a weakness becomes known, one query shows who has the extension, and one action withdraws it. The *AI Software Engineering Handbook* describes the extensions of coding agents in [Section 13.4](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch13-context-engineering-for-codebases.md#sec-skills-reusable-context).

**Why it is needed.** In 2026, Liu and colleagues had 31,132 public skills examined by an automatic scanner. It found at least one weakness in 26% of them, and in about 5% the pattern suggested intent. An extension is installed in ten seconds and reads along for years.

**Example.** A supplier of kitchen appliances proposed that its agent should speak directly with the retailer’s service copilot, to clarify guarantee cases. Technically, the connection took two days. The mandate took three weeks. Which cases may the agent accept? Who is bound by its promise? What does it learn about the customer? The result was one page: order number and defect yes, name and address no, commitments up to 150 euros. The average duration of a guarantee case fell from nine days to two.

> [!WARNING]
>
> ### Common Pitfall
>
> The protocol as a security concept. A project explains that everything is safe because it uses a standard with authorization. The standard regulates how a permission is presented and not who should receive it. Ask for the mandate, the limits and the owner first, and for the protocol last.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the way of connecting agents with internal systems.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Existing interfaces, called directly | Few agents, mature interfaces | No new technology; descriptions for each agent |
> | Open tool protocol with a catalogue of approved servers | Several agents and tools | Reuse; new component to secure and operate |
> | Integration of a single supplier’s agent platform | Strong commitment to this supplier | Quick start; dependence grows with every agent |

*Developed as a case:* [Flows that nobody had ordered](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/flows-built-by-employees/index.html).

<a id="sec-agent-population"></a>

## 19.5 Operating a Population of Agents

One agent can be watched. For fifty, a different form of operation is needed. New effects arise that cannot be seen in any single agent. This section describes supervision of the whole.

At system level, the *AI Systems Architecture Handbook* covers the failure modes of multi-agent systems in [Section 11.5](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch11-multi-agent-systems-and-protocols.md#sec-multi-agent-failures). <a href="#fig-19-5">Figure 19.5</a> shows that each agent can stay within its limits while their combined effect through shared data is watched only by the owner of the process.



<a id="fig-19-5"></a>

![Supervision of single agents and of their combined effect](../../assets/diagrams/rendered/ch19-population.png)

*Figure 19.5: Supervision of single agents and of their combined effect*



<a id="sec_19_5_1"></a>

### 19.5.1 Supervision and Responsibility

**Definition.** Agent supervision comprises the continuous observation of agents by responsible people with the means to intervene.

**Purpose.** It recognizes deviations before they become damage.

**What it includes.** For each agent: actions per day, refused actions, cost, corrections by people, result for the business. Limits for alarms. For all agents: a common view by tool, by process and by owner. Responsibility: the owner for the result, operations for the technical state, and security for suspicious behaviour. The security side of monitoring is described in [Section 21.2 of the *Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch21-detection-response-ai.md#sec-monitoring-ai). Working time for supervision is planned, roughly one hour a week per agent in the retailer’s experience.

**Why it is needed.** Agents work at night and at weekends, without fatigue and without doubt. An employee who notices something odd asks a colleague. An agent continues. Its environment must do the noticing, and it must know who is to be woken.

<a id="sec_19_5_2"></a>

### 19.5.2 Interactions Between Agents

**Definition.** Agent interactions are effects that arise when the actions of one agent change the inputs or conditions of another.

**Purpose.** Considering them reveals risks that individual tests cannot show.

**What it includes.** Typical patterns. Reinforcement: two agents drive each other upwards. Contradiction: one changes what the other changes back. Competition: several use the same scarce resource. Chain: an error passes through several stations and looks more credible each time. Countermeasures: the field “effects” in the registry, a check with every new agent, joint tests, marking of data created by agents, and delays between related actions.

**Why it is needed.** Each agent is tested alone and passes. The space between them has no owner. On financial markets, automatic systems have shown for years how quickly they can reinforce each other. In a warehouse it is slower, and therefore it is noticed later.

<a id="sec_19_5_3"></a>

### 19.5.3 Evaluation of Behaviour Over Time

**Definition.** Behaviour evaluation examines complete sequences of an agent’s actions, not only its final result.

**Purpose.** It recognizes good results that came about in the wrong way.

**What it includes.** Samples of entire sequences, assessed by people from the business. Questions: was the goal reached, were the steps permitted, was there a detour, were costs reasonable? Test cases with a simulated environment. Comparison before and after changes. Attempts at manipulation as part of the regular tests. Results in the common evaluation service (<a href="ch16-shared-ai-platform-strategy.md#sec-shared-ai-platform-strategy">Chapter 16</a>). For elevated tiers, a sample every month.

**Why it is needed.** An agent was supposed to reduce the number of open complaints, and it succeeded. It closed cases in which the customer had not answered for 24 hours. The result was excellent and the way was wrong. Whoever looks only at the number will increase the agent’s authority.

<a id="sec_19_5_4"></a>

### 19.5.4 Cost of a Population

**Definition.** The cost of a population comprises consumption, supervision, maintenance and the effects of errors for all agents.

**Purpose.** It shows whether agents are worthwhile together and where simplification helps.

**What it includes.** Cost per completed task, including attempts that failed. Upper limit per task and day, since agents can run in circles. Comparison with the workflow that would do the same. Maintenance with each change of a model or an interface. An annual review: which agents have few tasks, and which can be merged? Retirement as a success and not as a failure. The calculation methods are described in <a href="ch04-ai-value-economics-and-funding.md#sec-ai-value-economics-funding">Chapter 4</a>.

**Why it is needed.** A single agent costs a few cents per task, which seems not worth a calculation. With 50 agents, there is an amount that somebody must explain. The retailer found that three agents caused 70% of the cost. One of them checked every two minutes whether there was something to do. Usually, there was not.

<a id="sec_19_5_5"></a>

### 19.5.5 People Among Agents

**Definition.** Human work among agents describes how tasks, knowledge and responsibility of employees change when agents act alongside them.

**Purpose.** It keeps the enterprise capable of acting and the work worth doing.

**What it includes.** Clear rules: who instructs, who may contradict, who corrects. Visibility: employees recognize what an agent has done. Preservation of skills: regular practice without agents. New tasks, such as supervising and improving. Attention to monotony, when only exceptions remain. Participation of employee representatives. The updated Singaporean framework explicitly warns of the loss of practical knowledge when agents take over simple tasks. <a href="ch08-workforce-skills-and-change.md#sec-workforce-skills-change">Chapter 8</a> deals with the change of roles in general.

**Why it is needed.** Beginners learn a job through simple cases. If agents handle all of these, the enterprise will have no experts in five years who can handle the difficult ones. This effect does not appear in any business case, and it can hardly be corrected later.

<a id="sec_19_5_6"></a>

### 19.5.6 One View over Several Providers

**Definition.** A control layer for agents is a common registry with common rules and one view, covering agents on products of different providers.

**Purpose.** It prevents each provider from becoming the only one who knows its own agents.

**What it includes.** Office suites, cloud platforms, service systems and coding tools all bring agents and a console of their own. Large providers now offer registries that also accept agents from elsewhere. Such a product is useful. It is still a product of one provider, and its knowledge of foreign agents depends on what is reported to it. Listing is easy, observing needs a connection, and stopping needs a right in the foreign system. The three are examined separately.

<a id="tbl-19-5"></a>



Table 19.5: Minimum abilities over agents of several providers

| Ability | Minimum for every agent | Proof |
|:---|:---|:---|
| Know | Entry with owner, purpose, provider and mandate | Comparison with invoices and access rights |
| Limit | Access to the enterprise’s own data only through its identity system and its gateways | Refused access in a test |
| Observe | Actions with a common identifier, exported to the enterprise’s own store | One task followed across two providers |
| Stop | Withdrawal of the identity and its valid tokens, without the provider’s console; stop at the provider as a second step | Exercise with a stopwatch, including open sessions |
| Leave | Export of instructions, mandates and records | Test export once a year |



Withdrawing the identity protects the enterprise’s own systems. It does not end the agent at the provider, which may still hold data and reach other services. The contract therefore names a stop at the provider, with a time limit. The registry of <a href="#sec_19_2_1">Section 19.2.1</a> stays the leading one, whatever products supply it. Limiting and stopping happen where the enterprise has control: at its identities and at the entrances to its systems. Requirements for export, identifiers and withdrawal belong in the contract (<a href="ch18-sourcing-models-and-vendors.md#sec-sourcing-models-vendors">Chapter 18</a>).

The number of platforms is a decision as well. One or two for general use, and further ones only with a reason and an end date. The *AI Systems Architecture Handbook* compares orchestration within one product and above several in [Section 11.2](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch11-multi-agent-systems-and-protocols.md#sec-orchestration-topologies). For coding agents, the *AI Software Engineering Handbook* does so in [Section 20.2](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch20-multi-agent-development-workflows.md#sec-specialized-roles).

**Why it is needed.** At the quarterly meeting, four providers show four consoles, all of them green. The agent that reordered the garden furniture twice was active between two of them.

**Example.** By the end of the second year, the retailer operated 19 registered agents. The monthly view fits on one page. It shows actions, refusals, corrections and cost, and a small map of which agents influence the same data. In one month, corrections of the agent for delivery slots doubled. The cause was a different agent that had begun to combine orders. Both owners met for half an hour, agreed on an order of the two steps and entered the connection in the registry.

> [!WARNING]
>
> ### Common Pitfall
>
> One agent supervises the others. It is an attractive idea, and it is useful as an additional signal. As the only supervision, it shares the weaknesses of those supervised, particularly if it uses the same model. Combine automatic observation with fixed limits and with people who look at real cases.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the organization for operating agents.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Each team operates its own | Few agents, no common data | Close to the business; interactions remain unseen |
> | Teams operate, one group watches the whole | From about ten agents | Responsibility stays; an overview is created |
> | Central operation of all agents | Few domains, critical processes | Uniform; the group lacks business knowledge |

*Developed as a case:* [Flows that nobody had ordered](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/flows-built-by-employees/index.html).

<a id="sec-first-store-agents"></a>

## 19.6 Worked Example — Registering the First Store Agents

**Context and constraints.** In the second year, the retailer wanted to use agents in its 220 stores. Three were proposed. The first would order fresh goods, following the experience with order proposals (<a href="ch15-enterprise-ai-reference-architecture.md#sec-enterprise-ai-reference-architecture">Chapter 15</a>). The second would reduce prices of goods close to their expiry date. The third would create repair orders for refrigerators. All three had been tested separately, with good results. Employees should keep control, and the works council had agreed to a pilot of six months. Every agent needed an entry and a mandate before the start.

**Alternatives considered.** The store operations function and the platform team discussed the level of authority.

<a id="tbl-19-6"></a>



Table 19.6: Options considered for the authority of the store agents

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Proposals only, employees confirm | Greatest control | Rejected: 240 confirmations per store and day |
| Full authority with a monthly report | Greatest relief | Rejected: no evidence for real stores yet |
| Limits per agent, confirmation above them | Balance of both | Chosen, with lower limits in the first month |



**Outcome.** Each agent received one page. The control point enforced the limits, independently of the model. The general ceiling of 20 euros per case and 5,000 euros a day (<a href="ch02-ai-strategy-and-ambition.md#sec-ambition-horizons-risk-appetite">Section 2.2</a>) was made for refunds and was too low for ordering goods. The board of directors therefore set a separate, higher ceiling for the store agents of the pilot.

<a id="tbl-19-7"></a>



Table 19.7: Limits of the store agents in the pilot

| Agent | May act alone | Must ask | Off switch |
|:---|:---|:---|:---|
| Orders | Up to 300 euros per article and day | Above, or new article | Store manager |
| Price reductions | Up to 40%, from two days before expiry; 1,500 euros per store and day | More than 40%, or above the daily total | Store manager |
| Repairs | Orders up to 200 euros | Above, or second order in a week | Store manager, head of technology |



The pilot began in 24 stores. Employees saw all actions on their handheld devices, marked with a small symbol. They could reverse each one with two taps. <a href="#fig-19-6">Figure 19.6</a> shows the loop that no one had drawn: reduced prices raised sales, the order agent ordered more, and the extra stock close to expiry was reduced again.



<a id="fig-19-6"></a>

![Three store agents, their mandates and the loop that no one had drawn](../../assets/diagrams/rendered/ch19-retailer-agents.png)

*Figure 19.6: Three store agents, their mandates and the loop that no one had drawn*



**Costs and measures.** The introduction cost 210,000 euros, half of it for the control point, which is reused by all agents. After three months, employees spent 5.5 hours less per week and store on orders and labels. Fresh food thrown away fell by 14%. Refrigerator failures were reported 9 hours earlier on average. Employees reversed 3% of the actions.

**Failure scenario.** In the fourth month, waste began to rise in 9 of the 24 stores. It was fresh fish first, then salads. After three weeks, it was 31% above the starting value. Each agent was working within its limits. No alarm had been triggered, and the agents’ own measures were good. The order agent had fewer empty shelves than ever before. The price agent sold more reduced goods than ever before.

A store manager in a small town found the explanation with a pencil. The price agent reduced salmon by 40% on a Thursday, and it sold out. The order agent saw high sales and ordered more. On the following Thursday, there was too much salmon again, so the price fell again and sales rose again. The order agent had learned that customers in this town love salmon. They love salmon at 40% less.

The two agents had been examined by two different people, in the same week. In the registry, the field “effects” of the price agent contained “sales prices”. The entry stopped there. Prices change sales, and sales are the most important input of the order agent. The ordering function was switched back to proposals for nine days. The loss amounted to 52,000 euros.

The correction was simple. Sales at reduced prices are marked, and the order agent counts them with a lower weight. The organizational change was more important. In the registry, “effects” now also asks for indirect ones, with the question: “Who reads what this agent changes?” A new agent is tested together with its neighbours, in a simulation with six months of data. And there is a measure that belongs to no single agent, the waste per store. Its owner is the head of store operations. The manager with the pencil now takes part in the approval of new agents, for two hours a month.

> [!NOTE]
>
> ### Review Checklist — Enterprise Agent Architecture
>
> - □ Systems are classified as agents by choice of steps and effects.
> - □ Every agent has an owner, a principal, an identity and an entry in the registry.
> - □ Without an entry, an agent has no access to important systems.
> - □ A written mandate names actions, limits, totals, handovers and duration.
> - □ Limits are enforced outside the model and recorded.
> - □ Approvals are few, informed and measured.
> - □ The off switch has been practised, and the responsible people know that they may use it.
> - □ Tools and servers come from an approved catalogue.
> - □ Direct and indirect effects on other agents were examined.
> - □ A business measure for the whole process has an owner.
> - □ Zones with connectors and rights are defined for flows and agents built without code.
> - □ Measurable signs lead from a personal flow to a managed system.
> - □ It is decided what agents of customers may buy, with which mandate and which confirmation.
> - □ Skills, plugins, connectors and tool servers come from one examined catalogue.
> - □ Agents of every provider can be listed, observed and stopped without the provider’s console.

*Developed as a case:* [The first store agents](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/first-store-agents/index.html).

<a id="sec_19_7"></a>

## 19.7 Chapter Review

<a id="sec_19_7_1"></a>

### 19.7.1 Key Takeaways

- A system is an agent if it chooses its steps and causes effects, whatever its name.
- Access should depend on an entry in the registry, since only then does it stay current.
- A mandate is a decision of the business, and its limits must hold outside the model.
- Limits per case are not enough, and totals per time are needed as well.
- Many approvals weaken control, while few informed ones strengthen it.
- Open protocols make connections easy, which makes mandates more important.
- The behaviour of a population must be tested, measured and owned separately.
- Freedom to build without code depends on reach, and the platform must enforce the limits.

<a id="sec_19_7_2"></a>

### 19.7.2 Review Questions

1.  How do principal, agent and owner differ, and why does the difference matter (<a href="#sec-agents-as-actors">Section 19.1</a>)?
2.  Why does a registry stay current when access depends on it (<a href="#sec-agent-registry-identity">Section 19.2</a>)?
3.  What shows that an approval has become a formality (<a href="#sec-agent-mandates">Section 19.3</a>)?
4.  Which questions do the protocols for tools and agents leave open (<a href="#sec-agent-interoperability">Section 19.4</a>)?
5.  Why did individual tests and limits not prevent the loop in the stores (Sections <a href="#sec-agent-population">19.5</a> and <a href="#sec-first-store-agents">19.6</a>)?

<a id="sec_19_8"></a>

## 19.8 Further Reading

<!-- library:further-reading ch19 -->

- Infocomm Media Development Authority, Singapore. *Model AI Governance Framework for Agentic AI*. January 2026, version 1.5 of May 2026.
- OWASP GenAI Security Project. *OWASP Top 10 for Agentic Applications for 2026*. 2025.
- Agentic AI Foundation. *Model Context Protocol Specification*, version 2026-07-28.
- Agentic AI Foundation. *Agent2Agent (A2A) Protocol*, version 1.0. 2026.
- National Institute of Standards and Technology, NCCoE. *Accelerating the Adoption of Software and AI Agent Identity and Authorization*. Concept paper, February 2026.
- ISO/IEC 42001:2023. *Information Technology — Artificial Intelligence — Management System*.
- Jones, M., Nadalin, A., Campbell, B., Bradley, J. and Mortimore, C. *OAuth 2.0 Token Exchange*. IETF RFC 8693, 2020.
- OWASP Foundation. *Agentic AI: Threats and Mitigations*. OWASP GenAI Security Project, 2025.
- OWASP GenAI Security Project. *OWASP Top 10 for LLM Applications 2026*. 2026.
- OWASP Foundation. *Citizen Development Top 10*. Consulted December 2026.
- Microsoft. “Implement a zoned governance strategy”. Microsoft Learn, January 2026.
- Fleck, A. “Governing AI agents at scale: Lessons from our journey at Microsoft”. Microsoft Inside Track, 2026.
- FIDO Alliance. “FIDO Alliance to Develop Standards for Trusted AI Agent Interactions”. 28 April
  2026. 
- Jones, A. “How Does Agentic Commerce Work?”. Agentic AI Foundation, 2026.
- Liu, Y. et al. “Agent Skills in the Wild: An Empirical Study of Security Vulnerabilities at Scale”. arXiv 2601.10338, 2026.
- Amazon Web Services. “AWS Agent Registry: Discover and manage agents, tools, and resources”. Developer guide, consulted December 2026.
- Microsoft. “Overview of Microsoft Agent 365”. Microsoft Learn, consulted December 2026.

<!-- /library -->

---

← [18. Sourcing Models and Vendors](ch18-sourcing-models-and-vendors.md) · [Contents](../../README.md) · [20. Architecture Governance for AI](ch20-architecture-governance-for-ai.md) →
