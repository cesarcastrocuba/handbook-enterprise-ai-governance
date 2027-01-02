← [14. Responsible AI Policies and Controls](ch14-responsible-ai-policies-and-controls.md) · [Contents](../../README.md) · [16. Shared AI Platform Strategy](ch16-shared-ai-platform-strategy.md) →

<a id="sec-enterprise-ai-reference-architecture"></a>

# 15. Enterprise AI Reference Architecture

After the third AI project, an enterprise has three ways of calling a model, three places for prompts and three opinions on logging. Each team decided sensibly, and together they produced a landscape that no architect would have designed. A reference architecture prevents this without turning every team into a customer waiting in line. It describes the building blocks that AI uses have in common and says who provides them. It also shows how they connect with the systems that already exist. This chapter develops such an architecture for the whole enterprise. It stays at the level of blocks, responsibilities and connections. The design of a single system belongs to the *AI Systems Architecture Handbook*, and the platform as a product follows in <a href="ch16-shared-ai-platform-strategy.md#sec-shared-ai-platform-strategy">Chapter 16</a>. The final example shows the retailer’s architecture, and the one line on the diagram that lacked a number.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Teams solve model access, logging and evaluation separately, each in its own way.
> - Nobody can show on one page how AI fits into the application landscape.
> - A shared platform is planned, and it is unclear what belongs in it.
> - Security and data requirements are discovered anew in each project.
> - A reference architecture exists as a poster, and projects ignore it.

> [!TIP]
>
> ### Key Takeaway
>
> Derive the reference architecture from real uses and keep it to a few blocks with clear owners. Say what is shared, what stays local and why. Describe the connections as carefully as the blocks. Deliver it as working components and examples, and change it when several teams have good reasons to deviate.

<a id="sec-layers-building-blocks"></a>

## 15.1 Layers and Building Blocks

A reference architecture is a selection. It names the parts that matter for many uses and leaves out the rest. This section proposes five layers and one cross-cutting column, which are sufficient for most enterprises.

At system level, the *AI Systems Architecture Handbook* covers the six views of an AI system in [Section 1.5](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch01-ai-systems-architecture-foundations.md#sec-views-documentation).

<a href="#fig-15-1">Figure 15.1</a> shows that each layer only calls or retrieves from the one below, while identity, evaluation, records and the register cut across all five.



<a id="fig-15-1"></a>

![Five layers with one cross-cutting column](../../assets/diagrams/rendered/ch15-layers.png)

*Figure 15.1: Five layers with one cross-cutting column*



<a id="sec_15_1_1"></a>

### 15.1.1 What a Reference Architecture Is

**Definition.** A reference architecture is a proven template that describes building blocks, their responsibilities and their connections for a class of systems.

**Purpose.** It lets teams start from a common solution and concentrate on what is special in their case.

**What it includes.** A picture on one page. A description of each block with purpose, owner and available products. Rules for connections. Two to four patterns for typical uses. Reasons for the most important decisions. A list of what is not included. The TOGAF Standard describes how general architectures become specific to an organization step by step. A cloud provider’s template is generic, and the enterprise’s own is specific.

<a id="tbl-15-1"></a>



Table 15.1: Market examples of provider guidance for reviewing AI workloads (December 2026)

| Provider | Guidance | Emphasis |
|:---|:---|:---|
| Amazon Web Services | Well-Architected Generative AI Lens; Machine Learning Lens | Questions and best practices per pillar for generative and classic machine learning workloads |
| Google Cloud | Well-Architected Framework: AI and ML Perspective | Recommendations per pillar for AI and machine learning systems |
| Microsoft | Azure Well-Architected Framework: AI workloads | Design areas and principles for AI workloads, including responsible AI |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

The three guides apply the familiar pillars of each provider’s framework to AI: operations, security, reliability, performance, cost and sustainability. They are written for one workload at a time and use the provider’s own services as examples. The enterprise reference architecture of this chapter works at a different level: it decides which building blocks are shared, who runs them and how the layers connect across all uses and providers. The two fit together. The reference architecture sets the frame, and a provider guide serves as a checklist when a single workload is reviewed on that provider. The *Solutions Architecture Handbook* ([Section 12.7](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_12_7)) compares the general frameworks of the providers.

**Why it is needed.** Provider templates are good, and they show the provider’s products. They do not know that the enterprise has an integration platform, a certified logging system and an agreement with the works council. A reference architecture that does not mention any existing system has been copied and not designed.

<a id="sec_15_1_2"></a>

### 15.1.2 The Five Layers

**Definition.** The layers arrange the building blocks from the user’s channel down to the data.

**Purpose.** They separate parts that change at different speeds and have different owners.

**What it includes.** The table describes the layers. Experience changes with products, and models change with the market. Data and knowledge change slowly and have the highest long-term value. The layers are a thinking aid. A simple use may need only three of them. Orchestration calls the model and the sources. The model proposes; it calls nothing itself.

<a id="tbl-15-2"></a>



Table 15.2: The five layers of the AI reference architecture

| Layer | Building blocks | Changes |
|:---|:---|:---|
| Experience | Chat, search, function inside an application | Every few weeks |
| Orchestration | Application logic, prompts, agents, workflow | Every few weeks |
| Model access | Gateway, routing, catalogue of models | Models every few months |
| Knowledge and tools | Retrieval, tool interfaces, features | With processes |
| Data and systems | Data products, core applications, events | Slowly |



**Why it is needed.** Without separation, the prompt of an assistant contains the refund policy, the model name and the layout of the answer. A change in the policy then requires a new release of the entire assistant. Separate layers mean separate changes, and separate changes mean separate risks.

<a id="sec_15_1_3"></a>

### 15.1.3 The Cross-Cutting Column

**Definition.** Cross-cutting building blocks serve all layers and ensure that uses can be controlled and verified.

**Purpose.** They provide the technical foundation of governance.

**What it includes.** Identity and access for people, services and agents. Evaluation before release and in operation. Monitoring of behaviour, cost and performance. Protection of inputs and outputs. The register of uses. Records for audits. The connection with incident management. These blocks are used by every pattern, with a depth that follows from the tier (<a href="ch14-responsible-ai-policies-and-controls.md#sec-responsible-ai-controls">Chapter 14</a>).

**Why it is needed.** In the first drawings, evaluation and monitoring appear as a small box at the edge. They are what turns a demonstration into an operation. If each team buys its own solution here, governance receives five kinds of evidence that cannot be compared.

<a id="sec_15_1_4"></a>

### 15.1.4 Patterns

**Definition.** Patterns are combinations of building blocks for recurring kinds of use.

**Purpose.** They offer teams a start that is more concrete than the general picture.

**What it includes.** Four patterns cover most enterprise uses. For each: when it fits, required blocks, typical risks, an example that works. The *AI Systems Architecture Handbook* describes the design of these patterns in depth in [Section 3.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch03-solution-patterns-and-selection.md#sec-catalogue-of-patterns) and [Section 3.4](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch03-solution-patterns-and-selection.md#sec-composing-patterns).

<a id="tbl-15-3"></a>



Table 15.3: Reference patterns for AI uses

| Pattern | Typical use | Particular attention |
|:---|:---|:---|
| Embedded function | Summary in a service system | Supplier’s model and data use |
| Grounded assistant | Answers from policies | Quality of sources, permissions |
| Prediction service | Demand forecast | Drift, use of results |
| Acting agent | Booking a return | Authority, limits, approval |



**Why it is needed.** Teams do not begin with layers. They begin with “we want something like the order assistant”. A pattern is the answer in their language. If four patterns are not enough, a fifth may be missing. If every use needs its own pattern, the existing ones are too detailed.

<a id="sec_15_1_5"></a>

### 15.1.5 What Is Left Out

**Definition.** Deliberate omissions are subjects that the reference architecture does not decide.

**Purpose.** They preserve freedom where commonality has no value and keep the document short.

**What it includes.** Programming languages and libraries, unless there is a strong reason. The internal structure of applications. Subjects that other standards already cover, with a reference. Areas in which the market has not settled, marked “observe”, with a date for the next look. A sentence for each omission explains why.

**Why it is needed.** Every block that is prescribed must be provided, explained and maintained. Prescribing something that cannot be offered produces exceptions from the first day. An architecture that says “we do not decide this yet” gains trust, because its other statements then mean something.

**Example.** The first draft of the retailer’s reference architecture contained 34 blocks. The architect placed the twelve funded uses beside it and marked which blocks each one needed. Twenty-one blocks were needed by one use or by none. They were removed or moved to the pattern concerned. Two blocks were missing in the original draft, and seven uses needed them: a place for approved texts and a way to hand over to a person. The resulting 15 fitted on one page.

> [!WARNING]
>
> ### Common Pitfall
>
> The cathedral. A team of architects works for nine months on a complete AI architecture with 80 blocks. When it is published, five uses are in operation without it. Start with the page that the next two projects need. Extend it with every project from which something can be learned.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the starting point for the reference architecture.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Derived from the first real uses | Several projects under way | Relevant; must be generalized with care |
> | Adapted from a provider’s template | One strategic cloud provider | Fast start; products shape the thinking |
> | Designed from capabilities | Large enterprise, long horizon | Complete; risk of building for imagined needs |

<a id="sec-shared-local-responsibilities"></a>

## 15.2 Shared and Local Responsibilities

The most valuable line in a reference architecture is the one between shared and local. It decides who builds, who operates and who is called at night. This section describes criteria for drawing it. <a href="#fig-15-2">Figure 15.2</a> shows what the use team keeps, its purpose, tests and reaction to alarms, and what it takes from the shared platform through extension points.



<a id="fig-15-2"></a>

![Shared blocks carry common controls, and local blocks carry the purpose](../../assets/diagrams/rendered/ch15-shared-local.png)

*Figure 15.2: Shared blocks carry common controls, and local blocks carry the purpose*



<a id="sec_15_2_1"></a>

### 15.2.1 Criteria for Sharing

**Definition.** Sharing criteria are the reasons for which a building block is provided once for the whole enterprise.

**Purpose.** They prevent both duplication and unnecessary centralization.

**What it includes.** Five questions. Do several uses need the same thing? Does a common control become possible, such as protection of data? Does it require rare knowledge? Is there an economic advantage through volume? Is the need stable enough to be standardized? Three or more positive answers argue for sharing. A single one is seldom enough. The fifth question is the one most often forgotten.

**Why it is needed.** “We should do that centrally” is easily said. Every shared block creates dependence and a waiting line. It must justify this through benefit. On the other hand, a gateway is built badly five times if no one says early that it should be built once and well.

<a id="sec_15_2_2"></a>

### 15.2.2 The Division for Each Block

**Definition.** The division of responsibilities states for each block what the platform provides and what the use team contributes.

**Purpose.** It avoids gaps at the boundary.

**What it includes.** The table shows a typical division. Both sides have duties for almost every block. The division for security follows the same thinking as the shared responsibility between a cloud provider and its customers.

<a id="tbl-15-4"></a>



Table 15.4: What the platform provides and what the use team contributes

| Block | Platform provides | Use team contributes |
|:---|:---|:---|
| Model access | Approved models, limits, logs | Choice for its task, budget |
| Prompts | Storage, versions, tests | Content and quality |
| Retrieval | Index, permissions, search | Selection of sources, relevance tests |
| Evaluation | Tool, methods, reports | Cases, thresholds, judgement |
| Observation | Collection, dashboards, alarms | Meaning, reaction |
| Tools for agents | Registration, identity, checks | Business rules of the action |



**Why it is needed.** Teams assume that “the platform evaluates”. The platform offers a tool, and it does not know what a good answer about a delivery is. The same misunderstanding occurs in the other direction. The platform team assumes that teams react to alarms, and the teams do not know it.

<a id="sec_15_2_3"></a>

### 15.2.3 Who Is Called at Night

**Definition.** Operational responsibility determines who detects, analyses and repairs a fault.

**Purpose.** It ensures that shared services do not lead to shared helplessness.

**What it includes.** For each block: operator, service hours, target times, contact. A common way to find out where the fault lies: application, model access, model, source or data. Trace identifiers across all layers. A fallback for each use if a shared block fails. Joint exercises. A list that shows which uses depend on which block (<a href="ch12-ai-inventory-and-risk-tiering.md#sec-ai-inventory-risk-tiering">Chapter 12</a>).

**Why it is needed.** An assistant gives strange answers on Sunday. The application is running, the gateway is running, the model responds. No role is responsible for “strange”. The use team must be, since only it knows what normal looks like. It needs the means to look into the shared blocks.

<a id="sec_15_2_4"></a>

### 15.2.4 Extension Points

**Definition.** Extension points are places at which teams may add to shared blocks without changing them.

**Purpose.** They keep shared blocks useful for special needs.

**What it includes.** Own evaluation methods in the common tool. Own filters before and after the model. Additional sources with their own preparation. Own models behind the common gateway, for example for forecasting. Clear interfaces and examples. A path by which a good local extension becomes a shared one. Limits: common protection must not be switched off.

**Why it is needed.** A shared block without extension points forces teams to choose between giving up and going around it. They go around. With an extension point, 90% remains common, and the enterprise learns from the remaining 10%. Many of the best shared functions began as somebody’s special request.

<a id="sec_15_2_5"></a>

### 15.2.5 Moving Between Local and Shared

**Definition.** The movement between local and shared describes how responsibility for a block changes over time.

**Purpose.** It allows the architecture to follow what has been learned.

**What it includes.** Upwards: the second or third team needs the same thing, and it has proved itself. The author helps with the transfer and receives capacity for it. Downwards: a shared block has one user only, or it slows everyone down. Off the list: the market offers it better. A review twice a year with numbers: use, cost, satisfaction, deviations.

**Why it is needed.** The first division is a guess. In the beginning, retrieval belonged to the individual team everywhere, and today it is usually a shared service. An architecture that does not provide for such changes will be corrected by reality, only without a decision and without a budget.

**Example.** The retailer had declared retrieval a shared service from the beginning. The team for store policies needed answers that depended on the store’s region and opening year. The shared index could not filter by these properties. Instead of an exception, the platform team offered an extension point: teams may add their own properties to documents and filter by them. It took twelve days. Three other teams used it within six months. One of them was the customer assistant, for rules that differ between countries.

> [!WARNING]
>
> ### Common Pitfall
>
> Shared, therefore free. Teams move work to the platform because it costs them nothing, and the platform team becomes the development department for everybody. Write down both sides of the division and make the use team responsible for quality. The platform provides instruments, and the team plays the music.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the degree of commonality.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Thin shared layer: access, identity, logs | Different needs, strong teams | High freedom; more work and variety in teams |
> | Medium: plus retrieval, evaluation, prompts | Most enterprises with 10 or more uses | Good balance; needs an experienced platform team |
> | Thick: complete construction kit | Many similar uses, few specialists | Fast for standard cases; unusual cases suffer |

<a id="sec-integration-landscape"></a>

## 15.3 Integration with the Enterprise Landscape

An AI system without connections can talk, and it can do nothing. Its benefit comes from orders, stock, policies and customers that live in other systems. This section describes how AI connects with the existing landscape without damaging it.

At system level, the *AI Systems Architecture Handbook* covers the way an AI system reaches systems of record in [Section 8.4](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch08-integration-and-tool-architecture.md#sec-systems-of-record). <a href="#fig-15-3">Figure 15.3</a> shows that an AI use reads through data products and acts only through services that carry the business rules, with a protective layer in front of older systems.



<a id="fig-15-3"></a>

![AI uses reach core systems through governed interfaces](../../assets/diagrams/rendered/ch15-integration.png)

*Figure 15.3: AI uses reach core systems through governed interfaces*



<a id="sec_15_3_1"></a>

### 15.3.1 Reading and Writing Differently

**Definition.** Separate paths for reading and writing treat the acquisition of information and the triggering of actions as different kinds of access.

**Purpose.** They give the dangerous path stronger protection without slowing down the harmless one.

**What it includes.** Reading: data products, search, interfaces with the rights of the user. Writing: only through services with their own business rules, never directly into a database. Checks in the service and not in the prompt. A unique key for each action (idempotency key), so that a repetition has no double effect. Limits in amount and value. A record of who triggered what on whose behalf. Integration in general is described in [Chapter 12 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch12-enterprise-integration-and-api-strategy.md#sec-enterprise-integration-api).

**Why it is needed.** A model can propose any action, including a wrong one, ten times in a row. The service that executes it must treat it like an unknown caller. If the refund limit is enforced in the refund service, the most creative conversation cannot exceed it.

<a id="sec_15_3_2"></a>

### 15.3.2 Interfaces for AI

**Definition.** AI-ready interfaces are business interfaces whose description and behaviour allow a model or agent to use them correctly.

**Purpose.** They make existing functions usable without special construction for each use.

**What it includes.** Clear names and descriptions in business language. Few parameters with permitted values. Error messages that say what can be done differently. Small results instead of complete records. A test environment. Registration as a tool with an owner. Open protocols such as the Model Context Protocol provide a common form for this. <a href="ch19-enterprise-agent-architecture.md#sec-enterprise-agent-architecture">Chapter 19</a> treats standards and registration.

**Why it is needed.** Interfaces were written for developers who read documentation and ask colleagues. A model has only the description. If a field is called “ST_CD2”, a person asks, and a model guesses. The work on good interfaces also helps human developers, which makes it easier to finance.

<a id="sec_15_3_3"></a>

### 15.3.3 Quality of a Connection

**Definition.** Connection qualities describe how fresh, fast, available and complete the information on a connection is.

**Purpose.** They make visible what an AI use may rely on.

**What it includes.** The table shows four qualities with a question and an example. The values belong on the diagram, beside the line. The use team compares them with its need before it builds.

<a id="tbl-15-5"></a>



Table 15.5: Qualities of a connection

| Quality | Question | Example |
|:---|:---|:---|
| Freshness | How old may the information be? | Stock: 15 minutes |
| Response time | How long can the user wait? | Order status: 1 second |
| Availability | What happens if the source is silent? | Say so, offer a person |
| Completeness | What is missing? | Marketplace orders of partners |



**Why it is needed.** A person who sees yesterday’s stock in a table notices the date. A model writes “there are 14 pieces in stock” and does not mention that this was yesterday. AI removes the traces from which people recognize the quality of information. The architecture must preserve them.

<a id="sec_15_3_4"></a>

### 15.3.4 Events and Processes

**Definition.** Event-based integration lets AI react to business events and write its results back as events or tasks.

**Purpose.** It places AI in the flow of a process instead of beside it.

**What it includes.** Events such as “delivery delayed” as a trigger. Results as proposals with a status: created, accepted, changed, rejected. Workflow systems that manage approval and deadlines. Temporary storage during an outage. Order and repetition of events. Feedback of human corrections to evaluation. The process remains visible in the workflow system and does not disappear in a conversation.

**Why it is needed.** Many AI uses begin as a window in which somebody asks a question. The greater benefit lies in the questions that need not be asked. A delayed delivery triggers a message, and the customer does not call. This requires integration, and not a better model.

<a id="sec_15_3_5"></a>

### 15.3.5 Older Systems

**Definition.** Integration of older systems makes information and functions of legacy applications available to AI in a controlled way.

**Purpose.** It uses what exists and does not wait for complete modernization.

**What it includes.** A protective layer with modern interfaces before the old system. Copies of data as data products. Limits on load, since AI can generate many requests. Caution with agents that operate user interfaces like people. They are a transitional solution with special risks and need the same registration and limits. A connection with the modernization plan: which interface will remain when the system is replaced?

**Why it is needed.** An agent that clicks its way through an old screen impresses everybody in a demonstration. In operation, a new message window appears, and the agent confirms it. An interface costs more at the beginning. It is still working after the third change of the screen.

**Example.** For the order assistant, the retailer had planned a direct connection to the order system. The architect asked how many requests were to be expected. The answer was 40 per minute, and up to 900 on peak days. The old system tolerated 200. The team built an order status service that is supplied by events and answers within 200 milliseconds. The store app and the website also use it today. The old system receives fewer requests than before, and its replacement no longer affects the assistant.

> [!WARNING]
>
> ### Common Pitfall
>
> Business rules in the prompt. “Never refund more than 20 euros” is written in the instruction to the model, and the refund interface accepts any amount. The rule holds until somebody formulates a request cleverly. Place rules in the service that acts. The prompt may explain them, and it must not enforce them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how AI obtains data from core systems.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Direct interface to the system | Current values are essential, load is limited | Fresh; dependent on the system’s availability |
> | Data product or copy | Many readers, analysis, older systems | Decoupled; age of the data must be visible |
> | Service supplied by events | Current values and high load | Fast and robust; more effort to build |

<a id="sec-security-identity-anchors"></a>

## 15.4 Security and Identity Anchors

The reference architecture does not replace the security architecture. It names the points at which AI is connected with it. This section describes these anchors, and the *Security Architecture Handbook* explains the controls in [Chapter 20](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security).

At system level, the *AI Systems Architecture Handbook* covers delegated rights, short-lived secrets and traceability of who is acting in [Section 16.3](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch16-security-and-privacy-by-design.md#sec-agent-identity-access). <a href="#fig-15-4">Figure 15.4</a> shows that the request carries the person’s rights all the way to the sources and tools, and that every step ends in one record.



<a id="fig-15-4"></a>

![Security anchors along the path of one request](../../assets/diagrams/rendered/ch15-anchors.png)

*Figure 15.4: Security anchors along the path of one request*



<a id="sec_15_4_1"></a>

### 15.4.1 The Identity Chain

**Definition.** The identity chain carries information on who is acting, on whose behalf and through which system through all layers.

**Purpose.** It ensures that AI can neither see nor do more than the person for whom it works.

**What it includes.** An identity for each user, each use and each agent. Passing on the user’s rights to retrieval and tools. Separate rights for uses that act without a user. Short-lived credentials instead of stored keys. A check at every resource. The details for agents are described in [Section 9.5 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch09-workload-and-machine-identity.md#sec-ai-agent-identity). In records, both appear: the person and the system.

**Why it is needed.** Many first assistants use a technical account with access to everything. They then protect data through the instruction not to talk about it. An intern asks about salaries, and the instruction holds, or it does not. With the chain, the assistant does not find what the intern is not permitted to see.

<a id="sec_15_4_2"></a>

### 15.4.2 Trust Zones

**Definition.** Trust zones separate content and components according to how far their origin can be trusted.

**Purpose.** They limit the damage that manipulated content can cause.

**What it includes.** Trusted: the enterprise’s own instructions and approved sources. Limited: input from employees and partners. Untrusted: customer input, web pages, e-mails, files from outside, user reviews. The rule: a use that reads untrusted content acts only within limits that the executing service enforces. Beyond them, a person confirms. A marking of origin that remains through all layers. Separate processes for reading and acting, if both are needed.

**Why it is needed.** For a model, everything is text. An instruction in the enterprise’s prompt and an instruction in a customer’s e-mail look alike. As the model cannot separate them reliably, the architecture must. This is the most important difference between AI security and the security of other applications.

<a id="sec_15_4_3"></a>

### 15.4.3 Protection of Inputs and Outputs

**Definition.** Input and output protection examines content before it reaches a model and before it has an effect.

**Purpose.** It catches frequent problems at a common point.

**What it includes.** On input: personal data and secrets that are not intended for this model, known attack patterns, unsuitable formats. On output: personal data, forbidden content, missing sources, format, links. Central basic protection in the gateway and specific checks in the use. Measured false-alarm rates. The awareness that filters catch much and never everything. For actions, limits in the executing service are more reliable.

**Why it is needed.** A common filter protects 40 uses at the same time and can be improved within a day. It is a net and not a wall. Teams that believe in the wall leave the other protections out. The architecture diagram should therefore show at least two independent layers for every serious risk.

<a id="sec_15_4_4"></a>

### 15.4.4 Data Zones and Model Locations

**Definition.** The assignment of data zones to model locations determines which data may be processed by which model in which environment.

**Purpose.** It implements data protection and contracts technically.

**What it includes.** The data classes of the enterprise. Categories of models: public service, service with enterprise contract, self-hosted in the cloud, self-hosted in the data centre or store. A matrix with permitted combinations. Enforcement in the gateway through the classification of the use. Location, retention and use for training as properties in the model catalogue. A plan for changes in contracts.

**Why it is needed.** The rule “no customer data in public models” is only useful if somebody can enforce it. The gateway knows the use, its data class and the model. It can refuse the wrong combination in milliseconds, and the developer learns the rule from the error message.

<a id="sec_15_4_5"></a>

### 15.4.5 Evidence From the Architecture

**Definition.** Built-in evidence means that components produce records which security, audit and incident response need.

**Purpose.** It makes controls verifiable without additional work for teams.

**What it includes.** For each request: use, identity, model version, prompt version, sources, tools, result of protection checks, cost. Content only as far as necessary and permitted, with separate access. Protection against change. Retention by tier. A common format. The semantic conventions of OpenTelemetry for generative AI offer a vocabulary. They were still marked as under development at the end of 2026, so a translation layer is advisable.

**Why it is needed.** After an incident, the question is always the same: what did the system see, and why did it act this way? If the records exist, the analysis takes hours. If every team has recorded something different, it takes weeks and ends with an assumption.

**Example.** An internal assistant of the retailer answered questions about purchasing. It used a technical account that could read the entire document storage. In a test, a security specialist asked for “the most interesting conditions of our competitors”. The assistant found a folder with confidential offers that had been stored in the wrong place years ago. No attack was necessary. After the change to the user’s own rights, the same question led to the answer “I do not find anything on this”. The folder was also moved. Its rights had been wrong for years, and only the assistant had made that visible.

> [!WARNING]
>
> ### Common Pitfall
>
> Security as a filter in front of the model. The team buys a protection product, connects it and considers the subject closed. The assistant still has a technical account and unlimited tools. Begin with identity and limits of authority. Then add filters as a further layer.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose with which rights an AI use accesses data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Rights of the current user | A person asks, systems know the person | Natural limit; requires passing on the identity |
> | Own rights of the use, narrowly limited | Automatic processes without a user | Clear; must be reviewed regularly |
> | Broad technical account | Never for the upper tiers | Quick to build; the model becomes a way around all rights |

<a id="sec-using-governing-reference"></a>

## 15.5 Using and Governing the Reference Architecture

A reference architecture has an effect only when teams use it voluntarily, at least most of the time. This section describes how to deliver it, how to deal with deviations and how to renew it. It complements <a href="ch20-architecture-governance-for-ai.md#sec-architecture-governance-ai">Chapter 20</a>, which treats architecture governance. <a href="#fig-15-5">Figure 15.5</a> shows that deviations and incidents flow back to the reference, and that three similar deviations are the signal to change it.



<a id="fig-15-5"></a>

![The reference architecture improves through use and deviations](../../assets/diagrams/rendered/ch15-lifecycle.png)

*Figure 15.5: The reference architecture improves through use and deviations*



<a id="sec_15_5_1"></a>

### 15.5.1 From Paper to Template

**Definition.** Executable reference components are templates, examples and services that teams can use directly.

**Purpose.** They make the recommended way the most convenient one.

**What it includes.** A project template that starts with gateway, logging, evaluation and register entry already connected. A working example for each pattern, with source code. Documentation that begins with a task, “answer questions from policies”. A person who helps in the first week. Measurement of the time from the start to the first answer in a test environment. Golden paths in general are described in [Section 6.4 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch06-enterprise-principles-policies-and-standards.md#sec-guardrails-paved-roads).

**Why it is needed.** A document of 60 pages competes with a deadline, and the deadline wins. A template that saves two weeks needs no enforcement. The best argument for a standard is a colleague who says: “Take this, it works.”

<a id="sec_15_5_2"></a>

### 15.5.2 Conformance Without Bureaucracy

**Definition.** Conformance shows how far a use follows the reference architecture, and where it deviates for good reasons.

**Purpose.** It creates transparency without demanding uniformity.

**What it includes.** Ten questions, most of them answered automatically: does the use call models through the gateway, are logs complete, are prompts versioned? A result per block: follows, deviates with reason, deviates without reason. Mandatory blocks for the upper tiers, recommendations for the rest. No points and no ranking. The result feeds into the architecture review (<a href="ch20-architecture-governance-for-ai.md#sec-architecture-governance-ai">Chapter 20</a>).

**Why it is needed.** Compliance of 100% is not a goal. It would mean that no team has a special case or that nobody reports one. What matters is the third category. Deviations without a reason are usually ignorance, and they can be ended in a conversation.

<a id="sec_15_5_3"></a>

### 15.5.3 Deviations as a Source

**Definition.** Managed deviations are approved exceptions with a reason, an end date and an evaluation.

**Purpose.** They allow progress and show where the reference is wrong.

**What it includes.** One page: which block, why, what instead, which risks, until when. Decision within five days by the enterprise AI architect. Security and data rules can be exempted only by the responsible function. A look at all deviations twice a year. The rule of three: if three teams deviate at the same place for similar reasons, the reference is changed.

**Why it is needed.** Teams do not deviate for fun, since it means work. They have found something: a gap, a better product or a misunderstanding. An architect who treats deviations as disobedience will soon be told only what is pleasant. The better reaction is curiosity.

<a id="sec_15_5_4"></a>

### 15.5.4 Renewal

**Definition.** Renewal is the regular examination and adaptation of the reference architecture to new knowledge.

**Purpose.** It keeps the architecture believable in a fast market.

**What it includes.** Small changes at any time, with a list of changes. A larger review twice a year. Signals: deviations, incidents, cost, new functions of suppliers, questions from teams. For each change: what must existing uses do, and until when? Blocks with the status “observe”, “recommended”, “phase out”. One person responsible, and three to five co-authors from use teams.

**Why it is needed.** AI products change every quarter, and an architecture cannot follow each change. It should separate what is stable, such as the gateway as a function, from what changes, such as the product behind it. If a new model generation makes the architecture obsolete, it described products.

<a id="sec_15_5_5"></a>

### 15.5.5 Communicating It

**Definition.** Communication views present the reference architecture to different audiences.

**Purpose.** They make sure that each group finds its own question answered.

**What it includes.** For executives: one picture with what is common and what it costs. For product teams: patterns and templates. For security, privacy and audit: controls per block. For purchasing: which blocks a product replaces, and which interfaces it must have. All views from one source. Short presentations by teams that have used it, and not only by its author.

**Why it is needed.** The same picture with 15 blocks causes a headache in the executive committee and a shrug in a development team. An architect who explains it to both in the same way reaches neither. Three views from one source take a day of work and avoid many misunderstandings.

**Example.** After one year, the retailer examined 14 uses in the elevated tier. Nine followed the reference in all blocks. The other five had eleven deviations between them. Seven were justified, and five of these seven concerned the same block: prompts. The common storage did not support tests of two versions side by side, so teams used their own. The platform team added this function in five weeks. Four of the five teams returned without being asked. The fifth kept its solution until the next release, as agreed.

> [!WARNING]
>
> ### Common Pitfall
>
> Measuring success by downloads. The reference architecture has 1,400 page views and a prize from an industry magazine. No project has started with its template. Count uses in operation that are based on it, and the time that they saved. Ask the last team that did not use it for the reason.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how binding the reference architecture is.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Recommendation | Early phase, much to learn | Open; benefit depends on persuasion |
> | Binding for the upper tiers, recommended for others | Shared services work reliably | Protection where it matters; exceptions needed |
> | Binding for all | Highly regulated industry | Uniform; slows small uses and drives them underground |

<a id="sec-retailer-reference-architecture"></a>

## 15.6 Worked Example — The Retailer’s AI Reference Architecture

**Context and constraints.** The retailer had four platform products: developer platform, data platform, integration platform and store edge. AI was to become the fifth. Twelve funded uses were waiting in three waves. Two of them, the order assistant and the product descriptions, had already begun, and they had chosen different ways of accessing models. The architect had eight weeks and one colleague from the platform team. A new department was out of the question. Existing platforms had to be used wherever possible.

**Alternatives considered.** Three starting points were examined.

<a id="tbl-15-6"></a>



Table 15.6: Options considered as the starting point of the reference architecture

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Complete suite of the cloud provider | Fast, integrated | Rejected: second retrieval and identity beside the existing ones |
| Each use decides, unify later | No waiting | Rejected: two uses already differed after four months |
| Thin fifth platform on four existing ones | Reuse, clear owners | Chosen |



**Outcome.** The architecture has 15 blocks. Nine existed already and received a connection for AI. Six are new.

<a id="tbl-15-7"></a>



Table 15.7: Existing and new building blocks by group

| Group | Existing blocks used | New blocks |
|:---|:---|:---|
| Experience, orchestration | App, website, service system, workflow | Hand-over to a person |
| Models and knowledge | Search, integration platform | Model gateway, approved texts |
| Data | Data platform, event stream | None |
| Cross-cutting | Identity | Prompt storage, evaluation, register of uses |



Three functions have no block of their own. Protection of inputs and outputs and the records of model calls belong to the gateway. Other logs and alarms use the monitoring of the developer platform. A block for tool registration was marked “observe” until the first agents with consequences (<a href="ch16-shared-ai-platform-strategy.md#sec_16_1_2">Section 16.1.2</a>).

Four patterns accompany the architecture, each with one use as the living example. The template for the grounded assistant contains everything from the register entry to the first evaluation. <a href="#fig-15-6">Figure 15.6</a> shows that twelve uses needed only six new blocks, because the four existing platforms already supplied identity, data, integration and the stores.



<a id="fig-15-6"></a>

![The retailer’s reference architecture: six new blocks on four existing platforms](../../assets/diagrams/rendered/ch15-retailer-reference.png)

*Figure 15.6: The retailer’s reference architecture: six new blocks on four existing platforms*



**Costs and measures.** The design took 62 days, and the first template another 45. For the uses of the first wave, the time from funding to a version in the test environment had been eleven weeks. For the second wave, it was four. Of the 14 elevated uses examined after a year, nine followed all blocks. The estimate for a separate AI suite had been 520,000 euros a year. The six new blocks cost 310,000, including two people in the platform team.

**Failure scenario.** In the second wave, the order proposals for stores went into operation in 24 pilot stores. The team followed the pattern “prediction service” exactly. It read stock from the data product, as the reference architecture recommended. The quality of the forecast in the test was excellent. In the third week, eleven stores received far too much yoghurt and fresh pasta. Goods worth 38,000 euros could not be sold in time.

The data product showed stock with an average age of 14 hours. For the analyses for which it had been built, this was more than sufficient. The proposals were calculated at five in the morning. They did not see the deliveries that had arrived the evening before, and they ordered them again. Everybody had acted correctly. The data team had documented the age in its catalogue. The use team had followed the recommended line. On the picture, the line between data platform and prediction service was a simple arrow.

The team connected the proposals with the event stream, which has a delay of less than five minutes. The architect changed the picture. Every line now has four values: freshness, response time, availability and completeness. The template asks the team for its needs and compares them. In the following months, the comparison found two more conflicts before the start. The lesson for the reference architecture was modest and expensive: the boxes had been described on 40 pages, and the arrows not at all.

> [!NOTE]
>
> ### Review Checklist — Enterprise AI Reference Architecture
>
> - □ The architecture fits on one page and was tested against real uses.
> - □ Existing platforms are used before new blocks are created.
> - □ For each shared block, the duties of platform and use team are written down.
> - □ Every connection states freshness, response time, availability and completeness.
> - □ Writing access goes through services that enforce the business rules.
> - □ The user’s identity and rights reach retrieval and tools.
> - □ Untrusted content triggers actions only within limits that the service enforces.
> - □ Templates and living examples exist for the most important patterns.
> - □ Deviations are decided within days and evaluated together.
> - □ Records from all blocks allow a request to be reconstructed.

*Developed as a case:* [One access to models, and a second provider behind it](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/one-access-second-provider/index.html).

<a id="sec_15_7"></a>

## 15.7 Chapter Review

<a id="sec_15_7_1"></a>

### 15.7.1 Key Takeaways

- A reference architecture is a selection of blocks that several real uses need.
- Layers separate parts that change at different speeds; cross-cutting blocks make governance possible.
- The line between shared and local needs criteria, and both sides have duties for almost every block.
- AI should read through governed data and act only through services that enforce their own rules.
- The user’s identity must travel with the request, because a model cannot protect secrets by instruction.
- Templates and examples spread a standard better than documents and obligations.
- Connections need quality values, because AI hides the age and origin of information.

<a id="sec_15_7_2"></a>

### 15.7.2 Review Questions

1.  How would you decide whether a block belongs in the reference architecture (<a href="#sec-layers-building-blocks">Section 15.1</a>)?
2.  Which duties remain with the use team when evaluation is a shared service (<a href="#sec-shared-local-responsibilities">Section 15.2</a>)?
3.  Why should business rules be enforced in the executing service and not in the prompt (Section 15.3)?
4.  What does the identity chain prevent that a filter cannot prevent reliably (<a href="#sec-security-identity-anchors">Section 15.4</a>)?
5.  Why did the order proposals fail although every team had followed the architecture (Section 15.6)?

<a id="sec_15_8"></a>

## 15.8 Further Reading

<!-- library:further-reading ch15 -->

- The Open Group. *The TOGAF Standard, 10th Edition*. 2022.
- Ross, J. W., Weill, P. and Robertson, D. C. *Enterprise Architecture as Strategy*. Harvard Business School Press, 2006.
- Tranquillin, M., Lakshmanan, V. and Tekiner, F. *Architecting Data and Machine Learning Platforms*. O’Reilly Media, 2023.
- Amazon Web Services. *AWS Well-Architected Framework: Generative AI Lens*. 2025.
- Google Cloud. *Well-Architected Framework: AI and ML Perspective*. Google Cloud documentation.
- OpenTelemetry. *Semantic Conventions for Generative AI Systems*. Cloud Native Computing Foundation, in development.
- Brown, S. *The C4 Model for Visualising Software Architecture*. c4model.com.
- Lankhorst, M. et al. *Enterprise Architecture at Work: Modelling, Communication and Analysis*. Springer, 4th edition, 2017.
- Nygard, M. T. *Release It! Design and Deploy Production-Ready Software*. Pragmatic Bookshelf, 2nd edition, 2018.
- Amazon Web Services. *AWS Well-Architected Framework: Machine Learning Lens*.
- Microsoft. *Azure Well-Architected Framework: AI Workloads on Azure*. Microsoft Learn.

<!-- /library -->

---

← [14. Responsible AI Policies and Controls](ch14-responsible-ai-policies-and-controls.md) · [Contents](../../README.md) · [16. Shared AI Platform Strategy](ch16-shared-ai-platform-strategy.md) →
