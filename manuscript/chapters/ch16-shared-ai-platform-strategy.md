← [15. Enterprise AI Reference Architecture](ch15-enterprise-ai-reference-architecture.md) · [Contents](../../README.md) · [17. Data and Knowledge Foundations](ch17-data-and-knowledge-foundations.md) →

<a id="sec-shared-ai-platform-strategy"></a>

# 16. Shared AI Platform Strategy

A reference architecture says which building blocks are common. Somebody must then build them, operate them, pay for them and persuade teams to use them. That somebody needs a strategy, because an AI platform can fail in two opposite ways. It can be so ambitious that it never finishes, or so strict that everyone avoids it. This chapter treats the platform as a product with internal customers. It looks closely at its two most important functions, access to models and evidence of quality. It then discusses how much independence from providers is worth its price, and how funding influences behaviour. The final example combines five separate model accesses into one. It also tells how a well-meant central filter drove two teams back to their old solutions.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Several teams have contracts, keys and invoices for the same models.
> - An AI platform is planned, and its scope grows with every meeting.
> - The platform exists, and important teams do not use it.
> - A model provider raises prices or retires a version, and nobody knows the consequences.
> - The question of who pays for the platform delays every decision.

> [!TIP]
>
> ### Key Takeaway
>
> Run the platform as a product: few functions, known customers, measured satisfaction. Begin with model access and evaluation. Prepare to change models by owning the tests and not by hiding all differences. Treat a central change as a release that affects every use, because it does.

<a id="sec-platform-as-product"></a>

## 16.1 The AI Platform as a Product

Internal platforms have customers who cannot choose, at least officially. That makes it easy to neglect them. This section applies product thinking: a purpose, users, a small beginning and an honest measure of success. <a href="#fig-16-1">Figure 16.1</a> shows the platform run as a product, with a promise to use teams as its customers and the time a new team needs as its first measure.



<a id="fig-16-1"></a>

![The platform as a product with internal customers](../../assets/diagrams/rendered/ch16-product.png)

*Figure 16.1: The platform as a product with internal customers*



<a id="sec_16_1_1"></a>

### 16.1.1 The Promise

**Definition.** The platform promise states in one or two sentences what teams gain by using the platform.

**Purpose.** It provides a standard by which every function can be judged.

**What it includes.** A benefit for the team and a benefit for the enterprise. For example: “A team runs a tested AI function within a month, and the enterprise knows what it does.” A list of the needs behind it. A statement of what is not promised. The promise is derived from conversations with teams, and not from the functions of a product that has already been bought.

**Why it is needed.** Without a promise, control becomes the purpose: “all calls must go through us”. Teams experience this as a toll station. A platform that saves time receives control as a gift, since everyone goes that way anyway.

<a id="sec_16_1_2"></a>

### 16.1.2 The Thinnest Useful Platform

**Definition.** The thinnest useful platform is the smallest set of functions that makes a real difference to teams.

**Purpose.** It delivers benefit early and prevents building for imagined needs.

**What it includes.** The idea comes from *Team Topologies* by Matthew Skelton and Manuel Pais, who speak of the thinnest viable platform. For AI, this can be a gateway with two models, a template and a guide of three pages. Further functions follow when at least two uses need them. The table shows a possible order. The team structures behind it are described in [Section 20.3 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch20-operating-model-and-organization-design.md#sec-team-structures).

<a id="tbl-16-1"></a>



Table 16.1: Stages of the thinnest useful platform

| Stage | Functions | Signal for the next stage |
|:---|:---|:---|
| 1 Start | Model access, limits, logs, template | Two uses in operation |
| 2 Quality | Evaluation, prompt versions, dashboards | Teams compare results by hand |
| 3 Knowledge | Shared retrieval, approved texts | Third use with documents |
| 4 Action | Tool registration, agent identity | First agents with consequences |



**Why it is needed.** Providers show complete suites, and the wish arises to have everything from the first day. Two years later, a platform with 40 functions has six users. A thin platform with twelve satisfied teams is in a better position, because it knows what the thirteenth will ask for.

<a id="sec_16_1_3"></a>

### 16.1.3 The Platform Team

**Definition.** The platform team builds and operates the shared AI functions and supports other teams in using them.

**Purpose.** It gives the platform a responsible owner with sufficient skills and time.

**What it includes.** A product manager who speaks with teams. Engineers for software, operations and evaluation. Access to security and data specialists. Four to eight people are enough for most enterprises at the beginning. Three kinds of work in balance: operation, further development and help. A limit on individual projects for single teams. Rotation: members spend some weeks with a use team and see their own product from outside.

**Why it is needed.** Many platforms are created by two enthusiasts alongside their normal work. This is a good beginning and a dangerous permanent state. When ten uses depend on the gateway, somebody must answer at night. The transition from a favour to a service needs a decision and a budget.

<a id="sec_16_1_4"></a>

### 16.1.4 Relationship With Existing Platforms

**Definition.** Platform relationships define how the AI platform uses and extends the platforms for development, data and integration.

**Purpose.** They avoid a second world of tools for AI.

**What it includes.** Identity, deployment and monitoring from the developer platform. Data products from the data platform. Interfaces and events from the integration platform. The AI platform adds only what is specific to AI. A joint catalogue for teams. A regular meeting of the product managers. The portfolio of platforms is described in [Section 14.4 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-platform-portfolio).

**Why it is needed.** Every new topic tends to create its own portal. A team that builds an assistant then opens accounts in four places and learns four ways of requesting access. For the team, there is only one enterprise. Its platforms should look as if they knew each other.

<a id="sec_16_1_5"></a>

### 16.1.5 Measuring Platform Success

**Definition.** Platform measures show whether the platform helps teams and fulfils the needs of the enterprise.

**Purpose.** They direct development to benefit and not to functions.

**What it includes.** Time from request to first call and from funding to operation. Share of uses that work through the platform, in particular voluntarily. Satisfaction, with three questions per quarter. Reliability. Cost per use. Avoided work, estimated conservatively. Reasons for non-use, collected in conversations. One number is reported first: the time that a new team needs.

**Why it is needed.** “Two million calls a month” sounds impressive and may come from one badly designed use. The time of a new team cannot be embellished. If it rises, the platform has become complicated, no matter how many functions it offers.

**Example.** The retailer’s platform team observed a new team during its first day. After four hours, it had made no call to a model. It had gone through seven steps, among them a request for access, a wait for confirmation and a copy of an outdated example. None of them was difficult. The platform team replaced them with one command. The next team made its first call after 25 minutes. No new function in that year received as much praise.

> [!WARNING]
>
> ### Common Pitfall
>
> Platform by decree. The use of the platform becomes mandatory before it works well. Teams comply on paper and keep their own access “for the transition”. The platform team does not learn about its defects, because the teams do not dare to say that they left. Earn the first ten users before making anything mandatory.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the basis of the AI platform.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Services of the main cloud provider | Strategic provider, small team | Quick; dependence and gaps for other models |
> | Independent product | Several providers, strict control needed | Neutral; additional contract and integration |
> | Own thin layer on standard components | Strong engineers, special requirements | Fits exactly; permanent maintenance |

<a id="sec-model-access-gateways"></a>

## 16.2 Model Access and Gateways

The gateway is the point through which all calls to models pass. This makes it the most effective place for common control and the most dangerous place for common errors. This section describes its functions and its limits.

At system level, the *AI Systems Architecture Handbook* covers the tool gateway and the tool register in [Section 8.3](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch08-integration-and-tool-architecture.md#sec-gateways-registries). For engineering teams, the *AI Software Engineering Handbook* covers ports and adapters behind the shared model access in [Section 5.2](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch05-model-backed-components-and-boundaries.md#sec-ports-adapters-models). <a href="#fig-16-2">Figure 16.2</a> shows that every call passes four checks in the gateway, which can route it to a second model or an own model when the main one fails.



<a id="fig-16-2"></a>

![Functions of the gateway on the path between use and model](../../assets/diagrams/rendered/ch16-gateway.png)

*Figure 16.2: Functions of the gateway on the path between use and model*



<a id="sec_16_2_1"></a>

### 16.2.1 What a Gateway Does

**Definition.** A model gateway is a shared service through which uses call models under common rules for access, protection, cost and records.

**Purpose.** It gives the enterprise one place at which rules take effect, and teams one interface.

**What it includes.** The functions in the table. Not every function is needed on the first day. The gateway knows the use that is calling and therefore its tier, its data class and its budget. It does not know whether an answer is correct for the business.

<a id="tbl-16-2"></a>



Table 16.2: Functions of a model gateway

| Function | Benefit for the team | Benefit for the enterprise |
|:---|:---|:---|
| One interface, one login | No contract, no keys | Access can be withdrawn |
| Model catalogue | Tested choice | Only approved models |
| Limits and budgets | No surprise on the invoice | Cost assigned to uses |
| Records | Troubleshooting | Evidence |
| Protection of data | Fewer own checks | Uniform minimum |
| Fallback | Higher availability | Less dependence |



<a id="tbl-16-3"></a>



Table 16.3: Market examples of model gateways (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Gateways run by the enterprise | <span data-product="kong-ai-gateway">Kong AI Gateway</span>, <span data-product="litellm">LiteLLM</span>, <span data-product="portkey-gateway">Portkey Gateway</span> | Run in the enterprise’s own network or cloud; keys, records and prompts stay there; the enterprise operates and updates them |
| Gateways as a service | <span data-product="cloudflare-ai-gateway">Cloudflare AI Gateway</span>, <span data-product="openrouter">OpenRouter</span>, <span data-product="vercel-ai-gateway">Vercel AI Gateway</span> | Run by the provider; nothing to operate; prompts and answers pass through a further company, which becomes a processor of the data |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

The line between the two kinds is not sharp. Kong also sells a hosted version, and Portkey offers its gateway both as open source to run in house and as a cloud service. LiteLLM is open source and runs only where the enterprise installs it. Among the services, OpenRouter and Vercel AI Gateway can also supply the model access itself, so that the enterprise pays one bill instead of contracts with each model provider; Cloudflare AI Gateway sits in front of the enterprise’s own provider accounts. All of them offer the functions of the table above in some form: one interface, keys per team, budgets, records, fallback between providers. The difference lies in who holds the data and the keys. For a use of the high tier or with personal data, a service gateway is a further supplier and is assessed as such (<a href="ch18-sourcing-models-and-vendors.md#sec-vendor-model-due-diligence">Section 18.2</a>). Several clouds also offer a gateway of their own in front of their model catalogue; it fits when the models come from that cloud.

**Why it is needed.** Without a gateway, keys are stored in code and invoices arrive on credit cards. Nobody can say which systems use which model. An enterprise can live with three uses like this. With thirty, the first change of a supplier’s terms becomes a research project.

<a id="sec_16_2_2"></a>

### 16.2.2 The Model Catalogue

**Definition.** The model catalogue lists the approved models with their properties, conditions and recommended purposes.

**Purpose.** It makes choice simple and approval transparent.

**What it includes.** Provider, version, location of processing, permitted data classes, price, end of support. Results of the enterprise’s own tests for typical tasks. Status: under test, approved, restricted, being phased out. A recommendation in plain language: “for short classifications, begin here”. Three to eight models are sufficient for most enterprises. The approval is a central decision (<a href="ch09-ai-governance-operating-model.md#sec-ai-governance-operating-model">Chapter 9</a>), and the choice among approved models belongs to the team.

**Why it is needed.** Markets offer hundreds of models, and every week one is declared the best. A team cannot follow this. A catalogue with a few tested models relieves it. It also ends the discussion of whether the newest one is needed: whoever has a task that fails with all approved models may propose another.

<a id="sec_16_2_3"></a>

### 16.2.3 Routing and Choice of Model Size

**Definition.** Routing sends each request to the model that fulfils its requirements at an appropriate cost.

**Purpose.** It balances quality, speed, cost and data protection.

**What it includes.** Simple rules first: by use, by task, by data class. Small models for simple, frequent tasks, and larger ones for difficult cases. A second model as a check for important results. Automatic selection only if its effect on quality is measured. The decision is visible in the record. For users, behaviour must remain consistent, so routing within a conversation is avoided.

**Why it is needed.** Teams choose the largest model at the beginning, because it hides weaknesses in the prompt. It then remains in operation, at ten times the cost, for tasks that a small one can perform. A test with the enterprise’s own cases shows this within a day. The savings are often larger than any discount.

<a id="sec_16_2_4"></a>

### 16.2.4 The Gateway as a Critical Point

**Definition.** The criticality of the gateway results from the fact that its failure or misconfiguration affects all uses at once.

**Purpose.** Awareness of it leads to an operation that matches its importance.

**What it includes.** Redundancy and regular tests. A simple, fast core, with complicated checks outside the main path. Staged introduction of every change, also for rules and filters. A way back within minutes. An emergency route for critical uses, defined and tested. Low additional delay, measured. Service hours according to the most critical use. An owner who may refuse functions.

**Why it is needed.** Common control has a common price. If the provider fails, the gateway can switch to another one. If the gateway fails, it cannot switch to anything. A platform that began as an experiment is often the most critical component of AI operation before anyone has classified it.

<a id="sec_16_2_5"></a>

### 16.2.5 What Does Not Belong in the Gateway

**Definition.** The limits of the gateway separate common technical rules from business knowledge.

**Purpose.** They keep the gateway small and the responsibility with the uses.

**What it includes.** Not in the gateway: rules on refunds, prompts of individual uses, evaluation of the correctness of content, workflows and memory of conversations. In the gateway: identity, limits, data class, basic protection, records, fallback. A test question for borderline cases: does this rule apply to every use? If not, it belongs elsewhere, or it must be configurable per use. AI in purchased products usually does not pass through the gateway and needs other controls (Chapter 18).

**Why it is needed.** The integration platforms of the past teach a lesson. They began as simple connections and ended as places full of business logic that had lost its authors. A gateway attracts logic in the same way, since it is so convenient. Whoever keeps it small can still change it in three years.

**Example.** The retailer examined the costs of its first five uses. The product text generator caused 46% of them. It used the largest model for everything, including shortening texts to 160 characters. The team tested three models with 400 of its own cases. For shortening, the small model was equally good at one fifteenth of the price. For descriptions of electronics, only the large one passed. With two rules, the cost fell by 58%. The whole test had taken a day and a half.

> [!WARNING]
>
> ### Common Pitfall
>
> Hiding every difference between models. The gateway offers one uniform interface for all, limited to what every model can do. Teams lose exactly the abilities for which they chose a model. Unify access, identity and records. Let special abilities through, and mark them as such.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how strictly the gateway is prescribed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Mandatory for all own uses | Gateway is reliable and fast | Complete view; must serve special cases too |
> | Mandatory for upper tiers and customer data | Mixed landscape | Control where it matters; gaps are known |
> | Offer without obligation | First months | Honest feedback; no complete picture |

<a id="sec-shared-evaluation-observability"></a>

## 16.3 Shared Evaluation and Observability

The second core function of the platform is evidence. It should be so easy to show that a use works that nobody has a reason to skip it. This section describes the shared instruments. The methods for evaluating a system are the subject of the *AI Systems Architecture Handbook*, from [Section 14.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch14-evaluation-architecture.md#sec-what-to-evaluate) onwards.

At system level, the *AI Systems Architecture Handbook* covers traces that explain what an AI system did in [Section 21.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch21-observability-and-production-evaluation.md#sec-ai-traces). For engineering teams, the *AI Software Engineering Handbook* covers evaluations in continuous integration in [Section 10.4](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch10-testing-and-evaluation-in-code.md#sec-evaluations-ci). <a href="#fig-16-3">Figure 16.3</a> shows that the same test cases owned by the business are used before release and in operation, and that confirmed errors return as new cases.



<a id="fig-16-3"></a>

![One loop connects evaluation before release with observation in operation](../../assets/diagrams/rendered/ch16-evidence.png)

*Figure 16.3: One loop connects evaluation before release with observation in operation*



<a id="sec_16_3_1"></a>

### 16.3.1 An Evaluation Service

**Definition.** An evaluation service provides tools, methods and storage with which teams can test the quality of AI uses repeatedly.

**Purpose.** It makes quality measurable and comparable over time.

**What it includes.** Management of test cases with versions and owners. Automatic runs with each change of prompt, model or source. A selection of methods: comparison with expected answers, rules, assessment by people, assessment by another model. Reports in the common format for governance. Storage of results as evidence. Protection of test data. Help with the first test set, since this is where most teams get stuck.

**Why it is needed.** Every team can write a test script, and most write one. Six months later, its questions and its results cannot be found. The service turns a single effort into a habit. Its value lies less in the tool than in the fact that the next test costs nothing.

<a id="sec_16_3_2"></a>

### 16.3.2 Test Cases as an Asset

**Definition.** Test cases are examples of inputs with expected properties of the output, which describe what a use must be able to do.

**Purpose.** They hold the business knowledge about quality, independent of model and technology.

**What it includes.** Real cases, difficult cases, forbidden cases. An owner in the business who confirms the expectation. Growth through errors: each incident becomes a test case. A share that is kept secret from the developers. Regular cleaning of outdated cases. The same protection as for other valuable data. Reuse: cases for language, politeness or data protection serve several uses.

**Why it is needed.** Models are replaced, prompts are rewritten and suppliers change. The test cases remain. They allow the enterprise to answer in a day whether a new model is suitable. An enterprise that owns 5,000 good cases is more independent than one with three contracts and no cases.

<a id="sec_16_3_3"></a>

### 16.3.3 Observation in Operation

**Definition.** Observation in operation collects signals on behaviour, use, cost and technical state of AI uses.

**Purpose.** It reveals whether a use still does what it did on the day of its release.

**What it includes.** Technical signals: response time, errors, volume, cost. Signals of behaviour: refusals, length, sources used, hand-overs to people, corrections. Regular samples with assessment. Traces across all steps of a request. A dashboard per use and one for the enterprise. Alarms with an address. Limits on the storage of content for reasons of data protection. The format follows open conventions where possible (<a href="ch15-enterprise-ai-reference-architecture.md#sec-enterprise-ai-reference-architecture">Chapter 15</a>).

**Why it is needed.** Classic monitoring shows green when the system answers. Whether it answers nonsense, it cannot see. If the share of hand-overs rises from 20% to 35% overnight, something has happened. No technical alarm has been triggered, and customers have noticed it already.

<a id="sec_16_3_4"></a>

### 16.3.4 The Loop

**Definition.** The quality loop returns observations from operation to test cases and improvements.

**Purpose.** It makes a use better through operation and not only older.

**What it includes.** Unusual cases are collected automatically. A person from the business assesses a selection every week. Confirmed errors become test cases. The change is tested with all cases, old and new. The release documents which errors it corrects. Two measures: time from the first occurrence of an error to its correction, and the share of errors that return.

**Why it is needed.** Many teams improve by reacting to the loudest complaint. They change the prompt, the complaint disappears and two other answers become worse. With the loop, the improvement is examined against everything that has been learned so far. This is the difference between experience and repetition.

<a id="sec_16_3_5"></a>

### 16.3.5 Evidence for Governance

**Definition.** Governance evidence is information from evaluation and observation in a form that boards, risk functions and auditors can use.

**Purpose.** It connects daily work with accountability without separate reports.

**What it includes.** For each use: current evaluation with date, thresholds and result, open deviations, last incident, status of supervision. An overview for the board with exceptions only. Links to details. Automatic reminders when evidence becomes outdated. Machine-readable format. The same numbers for the team and for the board, with no additional interpretation in between.

**Why it is needed.** If a report for the board is written by hand, it describes the hope of its author. If it comes from the same source as the team’s dashboard, it describes the state. Teams also save work: in the retailer’s case, the quarterly report used to take two days per use, and now it takes none.

**Example.** After eight months, the retailer had 3,100 test cases for 14 uses. When a provider announced a new model version, the platform team ran all of them in one night. Eleven uses achieved the same or better results. Three were worse, among them the store assistant, which had become more polite and longer. Its users needed answers of one sentence. The eleven were changed within a week. The three received adapted prompts and followed a month later. Before the evaluation service existed, a change of this kind had taken a quarter.

> [!WARNING]
>
> ### Common Pitfall
>
> A model that judges everything. The evaluation is performed entirely by another model, because this is fast and cheap. Nobody has examined whether this judge agrees with experienced employees. Compare both for 100 cases before trusting the judge, and repeat the comparison when the judge itself is updated.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the method of assessing answers.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Fixed rules and expected results | Clear facts, formats, classifications | Reliable and cheap; not suitable for free text |
> | Assessment by people | Tone, difficult judgement, high risk | Best reference; slow and expensive |
> | Assessment by a model, calibrated with people | Large numbers of free answers | Scales; needs regular comparison |

<a id="sec-multi-provider-portability"></a>

## 16.4 Multi-Provider and Portability Strategy

Independence from providers is popular and expensive. This section separates sensible preparation from an illusion of complete freedom. The selection of providers and contracts follows in Chapter 18.

At system level, the *AI Systems Architecture Handbook* covers replacing the model of a running system in [Section 23.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch23-evolving-ai-systems.md#sec-replacing-model). For engineering teams, the *AI Software Engineering Handbook* covers localizing what depends on the model and preparing for model change in [Section 9.4](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch09-quality-attributes-of-model-backed-components.md#sec-modifiability-model-change). <a href="#fig-16-4">Figure 16.4</a> shows that test cases, rules and sources move easily, while fine-tuning and proprietary agents turn a change of model into new development.



<a id="fig-16-4"></a>

![What makes a change of model easy or hard](../../assets/diagrams/rendered/ch16-portability.png)

*Figure 16.4: What makes a change of model easy or hard*



<a id="sec_16_4_1"></a>

### 16.4.1 Reasons to Change

**Definition.** Reasons to change are events that make the use of another model or provider necessary or attractive.

**Purpose.** They determine for what the enterprise should prepare.

**What it includes.** The table shows five reasons with a typical notice period. Shutdown of a version is the most frequent one, and it happens to everybody. The complete failure of a provider is rare. Each reason requires a different preparation, so “avoid lock-in” is too vague as a goal.

<a id="tbl-16-4"></a>



Table 16.4: Reasons to change a model provider and the preparation each needs

| Reason | Typical notice | Preparation |
|:---|:---|:---|
| Short outage | None | Fallback, second model, reduced mode |
| Version is retired | Months | Test cases, plan for changes |
| Better or cheaper model | As desired | Test cases, budget |
| New terms, price, data rules | Weeks to months | Contract, alternative tested |
| Provider no longer available | Uncertain | Exit plan for critical uses |



**Why it is needed.** Enterprises prepare for the great divorce and stumble over the yearly change of version. Whoever masters the frequent case is also better prepared for the rare one. The opposite is not true: an exit plan in the drawer does not help when a version disappears in 60 days.

<a id="sec_16_4_2"></a>

### 16.4.2 What Is Portable and What Is Not

**Definition.** Portability is the ability to move a use to another model with reasonable effort and known quality.

**Purpose.** It directs investment to the parts that make a change easier.

**What it includes.** Easily portable: test cases, business rules, sources, own data. Portable with work: prompts, output formats, tool descriptions. Hardly portable: fine-tuned models, special functions of the provider, stored conversations in the provider’s format, agents built on a proprietary platform. The interface itself is the smallest problem. For each critical use, the list is part of the architecture record.

**Why it is needed.** “We can change at any time, the gateway is neutral” is a frequent sentence. Technically, the change takes one line. Then the answers are longer, a format breaks and three customers complain. The real cost lies in behaviour, and behaviour can be compared only with test cases.

<a id="sec_16_4_3"></a>

### 16.4.3 A Second Model in Practice

**Definition.** A tested second model is an alternative that has passed the evaluation of a use and can be activated within a defined time.

**Purpose.** It turns a theoretical alternative into a real one.

**What it includes.** Selection per critical use and not for all. Own prompts for the second model, maintained with each change. A small, permanent share of real traffic, for example 2%, or a monthly test. A decision on who switches, and on which signal. Knowledge of the differences, such as a lower quality for a certain language. Capacity agreed with the provider. Cost: roughly 10% to 20% additional effort per use in the retailer’s experience.

**Why it is needed.** A fallback that has never been used is a hope. In an outage, thousands of requests move to a provider that has never seen this volume and rejects them. A small, constant share of traffic keeps the way open, and it reveals differences on quiet days.

<a id="sec_16_4_4"></a>

### 16.4.4 Self-Hosting Models

**Definition.** Self-hosting means running models with available weights in the enterprise’s own environment or in a rented one.

**Purpose.** It offers control over data, version and location when external services do not fit.

**What it includes.** Good reasons: very sensitive data, stores with unreliable connections, constant high volume, need for an unchanged version. Costs that are often forgotten: hardware or reserved capacity, staff, security updates, tests, changes of model. Licences of open models, which differ considerably. A comparison over three years at realistic utilization. A hybrid solution: small models self-hosted, large ones as a service.

**Why it is needed.** The calculation per call often shows self-hosting as cheaper, at 80% utilization. The real figure is 15%, as offices sleep at night. On the other hand, a model that the enterprise cannot switch off or change has a value that does not appear in the calculation. Both sides belong in the decision.

<a id="sec_16_4_5"></a>

### 16.4.5 Avoiding Hidden Debt

**Definition.** Hidden platform debt is the growing effort for connections, special solutions and dependencies around AI models.

**Purpose.** Recognizing it keeps the platform able to change.

**What it includes.** Typical forms: connecting code without an owner, experiments still in operation and uses that depend secretly on the results of others. Configuration in many places and prompts with patches for an old model also belong here. The article “Hidden Technical Debt in Machine Learning Systems” by Sculley and co-authors described the pattern in 2015. The model is a small part, and the surroundings are the large one. Reduction with a fixed share of capacity. Removal of old versions with a date.

**Why it is needed.** Every quick solution was sensible on its day. After two years, a change of model requires the examination of 60 small adaptations, whose reasons are lost. Prompts are especially affected. They contain sentences such as “do not begin with ‘Certainly’”, written for a model that was replaced long ago.

**Example.** The retailer tested its fallback for the first time on a Tuesday morning. The order assistant was switched to the second model for 30 minutes. Quality was slightly lower and acceptable. But after eleven minutes, the second provider limited the requests, because the agreed volume had been intended for tests. The team signed an agreement on reserved capacity for six critical uses. Since then, 3% of the traffic runs permanently on the second model. It costs 1,900 euros a month and has been needed in earnest twice.

> [!WARNING]
>
> ### Common Pitfall
>
> Portability for everything. All 40 uses must run on three providers, and only common functions are permitted. Development becomes slower, quality falls and the case never occurs. Decide for each use: critical ones receive a tested second model, and others receive good test cases and accept some days of interruption.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the provider strategy for models.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One main provider | Few uses, strong contract | Simple, good conditions; concentration risk |
> | Main provider with a tested second one | Critical uses exist | Reasonable independence; continuous test effort |
> | Several equal providers by task | Different needs, strong platform team | Best model per task; more contracts and knowledge |

<a id="sec-platform-funding-adoption"></a>

## 16.5 Platform Funding and Adoption

The way in which a platform is paid for determines how it is used. This section connects funding, incentives and introduction. The general models of funding were compared in <a href="ch04-ai-value-economics-and-funding.md#sec-ai-value-economics-funding">Chapter 4</a>. <a href="#fig-16-5">Figure 16.5</a> shows how the funding moves from a central budget to charging variable costs, while evaluation, register and protection always stay free.



<a id="fig-16-5"></a>

![Funding changes with the maturity of the platform](../../assets/diagrams/rendered/ch16-funding.png)

*Figure 16.5: Funding changes with the maturity of the platform*



<a id="sec_16_5_1"></a>

### 16.5.1 Funding Over Time

**Definition.** Phased funding adapts the source of money to the development stage of the platform.

**Purpose.** It makes the beginning possible and sets the right incentives later.

**What it includes.** Beginning: central budget for 18 to 24 months, since no single domain will pay for something that does not exist. Middle: showback, so that each domain sees its consumption without paying. Later: variable costs charged to the domains, with basic costs remaining central. A forecast of volume, updated quarterly. An agreement in advance on when the phases change.

**Why it is needed.** If the first user has to pay for the entire platform, every team waits to be the second. If the platform is free forever, every use runs on the largest model. The order of phases solves both problems, provided it was announced in time.

<a id="sec_16_5_2"></a>

### 16.5.2 Prices That Teach

**Definition.** Internal prices are the rates at which uses are charged for consumption of the platform.

**Purpose.** They make cost visible at the place where it is caused.

**What it includes.** Few, understandable units: per 1,000 requests of a type, per gigabyte of index. No price for functions that the enterprise wants everybody to use, such as evaluation, register and protection. A daily overview for teams, not a monthly invoice. Budgets with warnings and hard limits. An explanation of the largest three cost drivers for each use. Prices change at most twice a year.

**Why it is needed.** If evaluation costs money, teams evaluate less. If the large model costs ten times as much, and the team sees this every day, it will test the small one. Prices are messages. They should say what the enterprise believes, and evaluation is worth more to it than a saved cent.

<a id="sec_16_5_3"></a>

### 16.5.3 Introduction in Steps

**Definition.** Stepwise introduction leads teams to the platform in an order that creates references and capacity.

**Purpose.** It avoids overload and creates colleagues who recommend the platform.

**What it includes.** First: two or three teams with an interest and a real need, with close support. Then: new uses begin on the platform. Finally: existing uses change when they are being altered anyway or when a contract ends. Help with the change as an offer, not only instructions. A date by which old accesses will be closed, with reasons. The hardest case is not the first and also not the last.

**Why it is needed.** Moving a working system brings its team nothing except risk. This must be recognized. An enterprise that wants the move for reasons of control should provide the work for it. Teams remember who helped them, and they also remember who sent a deadline.

<a id="sec_16_5_4"></a>

### 16.5.4 Support and Community

**Definition.** Support and community comprise the help from the platform team and the exchange among the teams that use it.

**Purpose.** They spread knowledge faster than the platform team could do alone.

**What it includes.** An open channel in which questions and answers are visible to everybody. Office hours twice a week. Examples from teams, maintained by their authors. A monthly meeting with short demonstrations, including things that failed. A contact person in each domain. Measurement: which questions are repeated? The third repetition of a question is a task for the documentation or the product.

**Why it is needed.** The tenth team has the same problem as the fourth. If the answer lies in a private message, it is written again. In an open channel, colleagues answer after some months, often better and sooner than the platform team. This is the point at which a platform begins to carry itself.

<a id="sec_16_5_5"></a>

### 16.5.5 Listening and Saying No

**Definition.** Demand management decides which wishes of teams the platform fulfils, defers or refuses.

**Purpose.** It keeps the platform useful and small.

**What it includes.** A public list of wishes with their state. Criteria: number of uses, contribution to the promise, cost of operation. A decision every two weeks. A friendly no with a reason and an alternative. Room for improvements that users never request, such as reliability. A yearly removal of functions with few users. Conversations with teams that do not use the platform.

**Why it is needed.** A platform that says yes to everything has 80 functions after two years, and none of them is good. A platform that never listens has no users. The public list solves half of the conflict. Teams accept that their wish is in seventh place if they can see the six before it.

**Example.** In the second year, the retailer showed each domain its consumption. Marketing discovered that a single automation was creating 40 versions of each advertising text, of which two were read. The number was reduced to five. In the third year, variable costs were charged. Total consumption fell by 21%, while the number of uses rose from 14 to 19. Evaluation remained free of charge, and its use tripled in the same period.

> [!WARNING]
>
> ### Common Pitfall
>
> Charging too early. The finance department requires cost recovery from the first quarter. The price for the three first users is therefore very high, and two of them look for another solution. The price rises again. Agree on two years of central funding, with clear goals for the number of uses and for satisfaction.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the funding of the platform after the start-up phase.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central, with visible consumption | Adoption is the main goal | No barrier; weak incentive to save |
> | Basic costs central, variable costs charged | Several established uses | Good incentives; needs reliable attribution |
> | Full charging | Independent companies, service character | Transparent; may prevent small uses |

<a id="sec-consolidating-model-accesses"></a>

## 16.6 Worked Example — Consolidating Five Model Accesses into One

**Context and constraints.** When the retailer began to build its gateway, five ways to models already existed. They had been created by the digital team, marketing, the data team, a subsidiary and a supplier who invoiced the calls. There were three contracts, 23 keys and four places with logs. One key had been published for two days in a code repository. The board wanted a single access within six months. No use in operation was to be interrupted, and the team consisted of four people.

**Alternatives considered.** The platform team compared the ways to consolidation.

<a id="tbl-16-5"></a>



Table 16.5: Options considered for consolidating model access

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| One date for all | Short parallel operation | Rejected: five teams and one risk on the same day |
| Only new uses on the gateway | No effort for old ones | Rejected: the keys remained for years |
| Gradual change with help from the platform team | Low risk | Chosen, with a closing date |



**Outcome.** The gateway started with two models from the main provider, and the second provider followed in the fourth month. The order was determined by benefit and risk.

<a id="tbl-16-6"></a>



Table 16.6: Order of the move of five model accesses to the gateway

| Access       | Uses | Month of change | Particular difficulty                     |
|:-------------|:-----|:----------------|:------------------------------------------|
| Data team    | 2    | 1               | None, served as the test                  |
| Digital team | 3    | 2               | High load of the order assistant          |
| Marketing    | 4    | 3               | Largest model, no test cases              |
| Subsidiary   | 1    | 4               | Own contract until the end of the year    |
| Supplier     | 2    | 6               | Calls had to be separated in the contract |



A member of the platform team worked with each team for one or two weeks. The teams received logs, budgets and a test set in return. When the last key had been deleted, the closing date was three weeks away. <a href="#fig-16-6">Figure 16.6</a> shows five separate accesses opened over six months and closed into one gateway with two providers and the test cases of all uses.



<a id="fig-16-6"></a>

![Five accesses become one in six months](../../assets/diagrams/rendered/ch16-retailer-consolidation.png)

*Figure 16.6: Five accesses become one in six months*



**Costs and measures.** The change took 164 days of work. The combined contract reduced the price per call by 18%, and better choice of models by a further 31%. This was about 140,000 euros a year. The six new blocks cost 310,000 a year (<a href="ch15-enterprise-ai-reference-architecture.md#sec-retailer-reference-architecture">Section 15.6</a>), so the savings cover less than half. The board accepted the difference for two reasons. A new use reaches the test environment in four weeks instead of eleven, and evidence arises without extra work. It asked for a new calculation every year and set a limit: the uncovered cost per use must fall. For the first time, all 12 uses had an owner on the invoice. The gateway added 38 milliseconds to a request. Availability in the first year was 99.94%.

**Failure scenario.** In the eighth month, a customer persuaded the order assistant to describe how to use a kitchen knife as a weapon. The answer appeared in a social network. On the same evening, the platform team activated a stricter filter in the gateway: words connected with weapons, drugs and injuries were blocked. The change was made centrally, as this was the fastest way. It took effect immediately, for every use.

On the next morning, the store assistant refused to answer questions about knives, axes, medicine cabinets and painkillers. The product text generator stopped at 1,400 articles. The service copilot could no longer summarize complaints about injuries, which are the most urgent ones. The platform’s dashboard was green, since the gateway was functioning perfectly. Reports came from three sides, and it took two days to understand the common cause. On the third day, two teams had taken old keys of a supplier’s test account and were working around the gateway again.

The filter was withdrawn after three days. The retailer drew three conclusions. A change to a common rule is a release for all uses, so it must pass through the test cases of all uses. This takes one night. Rules for protection now have a scope: all, a pattern or one use. For urgent situations, there is a quick measure that affects only the use concerned. The two teams were asked why they had left, and not reprimanded. Their answer was entered in the platform’s list of principles: “We can live with a no. We cannot live with a surprise.”

> [!NOTE]
>
> ### Review Checklist — Shared AI Platform Strategy
>
> - □ The platform has a promise, a product manager and known customers.
> - □ It contains only functions that at least two uses need.
> - □ A new team reaches its first model call within an hour.
> - □ The gateway enforces common rules and contains no business logic.
> - □ Test cases belong to the enterprise and grow with each error.
> - □ Critical uses have a second model that carries real traffic.
> - □ Changes to common rules are tested against all uses and introduced in stages.
> - □ Funding phases are agreed, and evaluation is free for teams.
> - □ Old accesses have a closing date, and teams receive help with the change.
> - □ Reasons for not using the platform are collected and answered.

*Developed as a case:* [One access to models, and a second provider behind it](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/one-access-second-provider/index.html).

<a id="sec_16_7"></a>

## 16.7 Chapter Review

<a id="sec_16_7_1"></a>

### 16.7.1 Key Takeaways

- A platform is a product, and time to first success is its most honest measure.
- Begin with the thinnest useful platform and add functions when two uses need them.
- The gateway is an effective place for control and a common point of failure.
- Test cases are the most portable asset of an AI use and the basis of independence.
- Prepare for the frequent change of version before the rare loss of a provider.
- Funding should move from central to shared costs, while evaluation remains free.
- Every central rule change is a release for all uses.

<a id="sec_16_7_2"></a>

### 16.7.2 Review Questions

1.  What distinguishes the thinnest useful platform from an incomplete one (<a href="#sec-platform-as-product">Section 16.1</a>)?
2.  Which functions belong in a gateway, and which test question helps with borderline cases (Section 16.2)?
3.  Why are test cases more valuable for portability than a neutral interface (Sections <a href="#sec-shared-evaluation-observability">16.3</a> and 16.4)?
4.  Why should evaluation be free of charge for teams (<a href="#sec-platform-funding-adoption">Section 16.5</a>)?
5.  What made the stricter filter more harmful than the incident to which it responded (Section 16.6)?

<a id="sec_16_8"></a>

## 16.8 Further Reading

<!-- library:further-reading ch16 -->

- Skelton, M. and Pais, M. *Team Topologies: Organizing Business and Technology Teams for Fast Flow*, 2nd ed. IT Revolution, 2025.
- Sculley, D. et al. “Hidden Technical Debt in Machine Learning Systems”. *Advances in Neural Information Processing Systems* 28, 2015.
- Tranquillin, M., Lakshmanan, V. and Tekiner, F. *Architecting Data and Machine Learning Platforms*. O’Reilly Media, 2023.
- Amazon Web Services. *AWS Well-Architected Framework: Generative AI Lens*. 2025.
- Google Cloud. *Well-Architected Framework: AI and ML Perspective*. Google Cloud documentation.
- Microsoft. *Cloud Adoption Framework*: AI strategy guidance. Microsoft Learn, consulted December
  2026. 
- FinOps Foundation. *FinOps for AI*. FinOps Foundation working group material.
- CNCF TAG App Delivery. *CNCF Platforms White Paper*. Cloud Native Computing Foundation, 2023.
- CNCF TAG App Delivery. *Platform Engineering Maturity Model*. Cloud Native Computing Foundation,
  2023. 
- Fournier, C. and Nowland, I. *Platform Engineering: A Guide for Technical, Product, and People Leaders*. O’Reilly Media, 2024.
- Hohpe, G. *Platform Strategy: Innovation Through Harmonization*. Leanpub, 2024.

<!-- /library -->

---

← [15. Enterprise AI Reference Architecture](ch15-enterprise-ai-reference-architecture.md) · [Contents](../../README.md) · [17. Data and Knowledge Foundations](ch17-data-and-knowledge-foundations.md) →
