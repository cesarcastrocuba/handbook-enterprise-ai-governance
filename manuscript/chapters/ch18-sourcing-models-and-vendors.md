← [17. Data and Knowledge Foundations](ch17-data-and-knowledge-foundations.md) · [Contents](../../README.md) · [19. Enterprise Agent Architecture](ch19-enterprise-agent-architecture.md) →

<a id="sec-sourcing-models-vendors"></a>

# 18. Sourcing Models and Vendors

Almost every enterprise buys its models, and most buy a large part of the applications too. The quality of its AI therefore depends on the quality of its purchasing. This is unfamiliar ground for both sides. Purchasers know software contracts, but not products whose behaviour changes without a new version number. AI teams know models, but not notice periods, liability and exit. This chapter brings both together. It compares the ways of obtaining a model and describes an examination that goes beyond questionnaires. It names the contract clauses that matter in operation, and it places dependence in a wider context, up to digital sovereignty. A separate section deals with AI that arrives inside other products, because this is how most AI enters an enterprise. The final example selects a second model provider, and shows why two contracts with two companies can still be one dependency.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A model or an AI application is to be bought, and the usual questionnaire does not fit.
> - The enterprise depends on one model provider and wants to change this.
> - A provider has retired a version or changed its terms at short notice.
> - Suppliers activate AI functions in products that were bought for other purposes.
> - The board asks how sovereign the enterprise is in AI.

> [!TIP]
>
> ### Key Takeaway
>
> Buy a behaviour over time and not a product on one day. Test with your own cases, agree on notice of changes, and know the exit before you sign. Then look behind the supplier: true independence begins where the infrastructure and the model behind two contracts are different.

<a id="sec-sourcing-options"></a>

## 18.1 Sourcing Options for Models

Between using a finished application and training a model of one’s own lie several options. They differ in control, cost and necessary skills. This section arranges them and shows how the choice depends on the use.

At system level, the *AI Systems Architecture Handbook* covers the criteria for selecting a model for one task in [Section 4.2](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch04-model-selection-and-sourcing.md#sec-selection-criteria). <a href="#fig-18-1">Figure 18.1</a> shows the five sourcing options along one line, with more control and more effort the further one moves from a purchased application.



<a id="fig-18-1"></a>

![Sourcing options between finished application and own model](../../assets/diagrams/rendered/ch18-options.png)

*Figure 18.1: Sourcing options between finished application and own model*



<a id="sec_18_1_1"></a>

### 18.1.1 The Range of Options

**Definition.** Sourcing options are the ways in which an enterprise can obtain the AI ability that a use needs.

**Purpose.** An overview prevents the discussion from beginning with the wrong alternative.

**What it includes.** The table shows five options with increasing control. The effort in operation grows faster than the control. Training a large language model of one’s own is not a realistic option for almost all enterprises. Training small models for prediction is an everyday activity. The options can be combined within one portfolio, and they usually are.

<a id="tbl-18-1"></a>



Table 18.1: The range of sourcing options

| Option | Control | Own effort | Typical use |
|:---|:---|:---|:---|
| AI in a purchased application | Low | Configuration, supervision | Personnel, office, accounting |
| Model as a service | Medium | Prompts, tests, integration | Assistants, text, documents |
| Adapted model at the provider | Medium to high | Data, tests, renewal | Special language, high volume |
| Self-hosted open-weight model | High | Infrastructure, security, staff | Sensitive data, stable version |
| Own model from own data | Full | Complete life cycle | Forecasts, recommendations |



**Why it is needed.** The debate is often “buy or build”, as if there were two options. Teams then compare a finished product with an imagined development. The more useful question is: at which level does our knowledge begin? Below it, buying is sensible. Above it, the enterprise’s own work creates the difference.

<a id="sec_18_1_2"></a>

### 18.1.2 Deciding by Importance and Maturity

**Definition.** The sourcing decision assigns a use to an option, depending on its importance for competition and the maturity of the market.

**Purpose.** It directs scarce skills to the places where they matter.

**What it includes.** Two questions. Does the ability distinguish us from competitors? Is there a mature offer? Simon Wardley’s maps show how components move from novelty to commodity, and that the way of obtaining them should follow. For AI, this movement is fast. What was a research project three years ago is now a function in standard software. The decision therefore has a review date, usually one year. Skills, data protection and time can overrule the simple logic.

**Why it is needed.** Enterprises like to build what is interesting and buy what is boring. The retailer had built its own recognition of invoices, a commodity, with great pride. For its forecast of fresh food, the core of its margin, it had used a standard product. A map with both on it ended the discussion within one hour.

<a id="sec_18_1_3"></a>

### 18.1.3 Open and Closed Models

**Definition.** Closed models are available only as a service of the provider, while open-weight models can be downloaded and operated independently.

**Purpose.** Understanding the difference avoids decisions based on convictions.

**What it includes.** Advantages of closed models: often the highest quality, no operation, quick start. Advantages of open weights: an unchangeable version, choice of location, inspection and adaptation. “Open” has several meanings. Weights can be available while training data and method are unknown. Licences may restrict fields of use or size of company. Support comes from a third party or from nobody. Many enterprises use both, with the gateway as the common access.

**Why it is needed.** Open models are considered free, and closed ones convenient. Both are half-truths. A free model needs computers, security updates and someone at night. A convenient one can be switched off with a notice of a few months. The decision should be made for each use, with figures from its own tests.

<a id="sec_18_1_4"></a>

### 18.1.4 Direct Purchase, Cloud Platform or Integrator

**Definition.** The purchasing channel is the party from which the enterprise obtains access to a model and with which it has a contract.

**Purpose.** It influences terms, data flows, choice and dependence.

**What it includes.** Direct from the developer: earliest access to new versions, a separate contract. Through a cloud platform: existing contract, common identity, several models, sometimes later versions. Through an integrator or application: least effort, least insight. Same model, different conditions: storage, location and notice periods can differ by channel. The approval of a model in the catalogue therefore applies to a model in one channel.

<a id="tbl-18-2"></a>



Table 18.2: Market examples of channels for buying model access (December 2026)

| Channel | Examples | What to check in the terms |
|:---|:---|:---|
| The developer’s own service | <span data-product="anthropic-api">Anthropic API</span>, <span data-product="cohere">Cohere</span>, <span data-product="google-gemini-api">Google Gemini API</span>, <span data-product="mistral-ai">Mistral AI</span>, <span data-product="openai-api">OpenAI API</span> | Retention of prompts, use for training, processing region, notice before a version is retired |
| Catalogue of a cloud platform | <span data-product="amazon-bedrock">Amazon Bedrock</span>, <span data-product="gemini-enterprise-agent-platform">Gemini Enterprise Agent Platform</span> (formerly Vertex AI), <span data-product="ibm-watsonx-ai">IBM watsonx.ai</span>, <span data-product="microsoft-foundry-models">Microsoft Foundry Models</span>, <span data-product="oci-generative-ai">Oracle Cloud Infrastructure Generative AI</span> | Which models run in which regions, who processes the data, indemnity for generated output |
| Open-weight models run by the enterprise | Model families such as <span data-product="gemma">Gemma</span>, <span data-product="gpt-oss">gpt-oss</span>, <span data-product="llama">Llama</span>, <span data-product="mistral-open-weights">Mistral</span> and <span data-product="qwen">Qwen</span>, obtained from hubs such as <span data-product="hugging-face-hub">Hugging Face</span> | Licence and acceptable-use terms, who applies fixes, the enterprise’s own role as operator |
| Model inside an application | Assistants and agents built into office, customer service and business suites | <a href="#sec-embedded-ai">Section 18.5</a>: activation, settings and the supplier’s terms |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

The same model family can appear in several rows, under different terms. A cloud catalogue usually adds the enterprise’s existing contract, identity and region choice, and sometimes receives new versions later. The developer’s own service usually offers the newest versions first. Open weights give the most control and the most work: the enterprise hosts, secures and updates the model itself, and the licence may restrict some uses. The catalogue entry should therefore name model, version and channel together, as this unit recommends, and the comparison should start from the terms in the right column, not from the model’s benchmark scores.

**Why it is needed.** “We use the same model as the other department” is often true and does not help. One department uses it through a cloud platform with processing in the region. The other pays by credit card, under terms that permit storage for 30 days. For data protection, these are two different suppliers.

<a id="sec_18_1_5"></a>

### 18.1.5 Adaptation and Its Consequences

**Definition.** Adaptation changes a model through additional training with the enterprise’s own examples.

**Purpose.** It improves behaviour where instructions and context are not sufficient.

**What it includes.** Order of attempts: better instructions, better sources, another model and only then adaptation. Good reasons: fixed style, special terms, smaller and faster model for a frequent task. Consequences: own test and renewal with each new base version, binding to the provider, data in the model. Two legal questions must be kept apart. Article 25 of the <span data-source="eu-regulation-2024-1689">AI Act</span> names cases in which a deployer becomes the provider of a high-risk system. For general-purpose models, the Commission’s guidelines of July 2025 use an indicative threshold. An adaptation makes the enterprise a model provider only if it uses more than a third of the original training compute. Ordinary adaptation stays far below this. <a href="ch11-ai-regulatory-landscape.md#sec-ai-regulatory-landscape">Chapter 11</a> describes the roles.

**Why it is needed.** Adaptation sounds like quality and ownership. In fact, it creates a product that must be maintained. When the provider retires the base model, the work begins again. A use whose problem was an outdated document will be wrong after adaptation too, only in a better style.

**Example.** The product text team wanted to adapt a model in order to achieve the retailer’s style. The platform team proposed a comparison with 300 texts. Variant one was a better instruction with eight good examples. Variant two was an adapted model. Editors preferred the adapted one in 52% of cases, which is close to chance. The instruction had taken two days, and the adaptation five weeks. A year later, the base model was replaced. The instruction was tested and taken over in one afternoon.

> [!WARNING]
>
> ### Common Pitfall
>
> Choosing a model by ranking. A public benchmark puts a model in first place, and the enterprise signs a contract. The benchmark tested mathematics and programming, and the use answers questions on returns in nine languages. Rankings are suitable for a shortlist. The decision needs the enterprise’s own cases, and 200 are often enough.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the basic approach for a new use.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Buy a finished application | Common task, mature market | Quick; little influence on behaviour and changes |
> | Build on a model as a service | Own processes and sources matter | Good balance; dependence on model versions |
> | Operate or train a model | Sensitive data, core ability, stable volume | High control; permanent team required |

<a id="sec-vendor-model-due-diligence"></a>

## 18.2 Vendor and Model Due Diligence

A supplier can be excellent and its model unsuitable, or the other way round. The examination therefore has two objects. This section describes both, together with the question of how much effort is appropriate. The general assessment of third parties is described in [Section 19.1 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-risk-architecture).

At system level, the *AI Systems Architecture Handbook* covers comparing models on your own data in [Section 4.3](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch04-model-selection-and-sourcing.md#sec-comparing-models).

<a href="#fig-18-2">Figure 18.2</a> shows that the supplier and the model are examined separately, at a depth set by the tier, and that the decision comes with conditions.



<a id="fig-18-2"></a>

![Two examinations lead to one decision with conditions](../../assets/diagrams/rendered/ch18-diligence.png)

*Figure 18.2: Two examinations lead to one decision with conditions*



<a id="sec_18_2_1"></a>

### 18.2.1 Examining the Supplier

**Definition.** Supplier due diligence examines whether a company is able and willing to deliver its AI service reliably over the period of use.

**Purpose.** It recognizes risks that no test of the model can show.

**What it includes.** Economic stability, since many AI companies are young and financed by investors. Security and certificates with their scope. Subcontractors, including the model and the cloud behind the product. History of changes: how often were terms and prices altered? Handling of incidents. Openness: are limits and errors documented? Conversations with two reference customers who use the same function. Independence of the examination from the project that wants to buy.

**Why it is needed.** The best model of the year may come from a company that will be sold next year. This does not speak against the purchase. It speaks for a short contract and a prepared alternative. Those who examine only the product learn about the state of the company from the newspaper.

<a id="sec_18_2_2"></a>

### 18.2.2 Examining the Model

**Definition.** Model due diligence examines behaviour, documentation and limits of a model with regard to the intended uses.

**Purpose.** It separates promises from observations.

**What it includes.** Own tests with real tasks, languages and difficult cases. Model documentation: purpose, known limits, evaluation, training data in summary. For general-purpose models in the EU, providers must supply documentation to those who integrate them. The General-Purpose AI Code of Practice of July 2025 contains a form for this, and it covers transparency, copyright and, for the largest models, safety. The Commission has been able to enforce these duties since 2 August 2026. Test of attack resistance. Speed under load. Behaviour of successive versions. The result is an entry in the catalogue with conditions.

**Why it is needed.** Presentations show what a model can do. For approval, it matters what it cannot do. The retailer’s most useful question to providers was: “In which tasks do your customers have problems with this model?” One provider gave a list. Another assured that there were none. The first one was selected.

<a id="sec_18_2_3"></a>

### 18.2.3 Evidence Instead of Assurances

**Definition.** Evidence is verifiable information that supports the statements of a supplier.

**Purpose.** It makes an assessment reliable and shortens discussions.

**What it includes.** The table arranges evidence according to strength. Standards help to ask the right questions. <span data-source="etsi-en-304-223">ETSI EN 304 223</span>, for example, defines baseline security requirements for AI models and systems over their life cycle. It grew out of the United Kingdom’s *Code of Practice for the Cyber Security of AI*. An <span data-source="iso-iec-42001">ISO/IEC 42001</span> certificate shows a management system and not the quality of a model (<a href="ch10-ai-management-system.md#sec-ai-management-system">Chapter 10</a>).

<a id="tbl-18-3"></a>



Table 18.3: Evidence about a model and its strength

| Evidence | Strength | Typical weakness |
|:---|:---|:---|
| Own test with own cases | High | Valid for one version |
| Independent examination report | High to medium | Scope may exclude the function |
| Certificate | Medium | Says little about the individual product |
| Documentation by the supplier | Medium | Not independent |
| Completed questionnaire | Low | Written by the sales department |



<a id="tbl-18-4"></a>



Table 18.4: Market examples of frontier safety policies (December 2026)

| Developer       | Published policy                           |
|:----------------|:-------------------------------------------|
| Amazon          | Frontier Model Safety Framework            |
| Anthropic       | Responsible Scaling Policy                 |
| Google DeepMind | Frontier Safety Framework                  |
| Meta            | Superintelligence Scaling Framework        |
| Microsoft       | Frontier Governance Framework              |
| OpenAI          | Preparedness Framework                     |
| xAI             | Frontier Artificial Intelligence Framework |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

These policies grew out of the Frontier AI Safety Commitments of the Seoul summit in May 2024. METR counted twelve developers with a published policy by December 2025. Most share the same elements: thresholds for dangerous capabilities such as cyberattacks or help with biological weapons, evaluations against them, protection of the model weights, measures before release, conditions for stopping, and updates over time. Some are now also legal duties. The safety and security chapter of the General-Purpose AI Code of Practice of July 2025 asks signatories with the largest models for such a framework. California’s SB 53, in force since 1 January 2026, requires large frontier developers to publish one and review it every year.

For a buyer, the policies are evidence of a different kind than a certificate. They show how a developer judges catastrophic risks and when it would stop. They say little about everyday risks such as errors, bias or data handling, which the checks of <a href="#sec_18_2_2">Section 18.2.2</a> cover. A missing policy is worth noting for suppliers of the largest models. For smaller and specialized models, it is normal.

**Why it is needed.** Questionnaires with 200 questions are popular, because they look thorough. The answers are “yes” 190 times. One demonstration and one own test say more than the entire form. The time saved is better spent on reading the terms.

<a id="sec_18_2_4"></a>

### 18.2.4 Proportionate Effort

**Definition.** Proportionate due diligence adapts depth and duration of the examination to the tier of the use and the sensitivity of the data.

**Purpose.** It concentrates effort where an error would be expensive.

**What it includes.** Three levels. Light: a tool with a minimal tier and no confidential data, one page, three days. Standard: elevated tier or customer data, with own tests and an assessment of terms, three weeks. Deep: high-risk or critical, with technical examination, exit plan and approval by the board, six to ten weeks. Reuse of results for further uses of the same supplier. A fixed end date, so that an examination does not become a quiet refusal.

**Why it is needed.** If a drawing tool is examined as long as a system for selecting applicants, two things happen. Employees use the drawing tool without asking. And the examination of the selection system receives the same routine as everything else. Different depth is not carelessness. It is a condition for care.

<a id="sec_18_2_5"></a>

### 18.2.5 Continuous Observation

**Definition.** Continuous observation follows changes of the supplier, model and terms after the contract has been signed.

**Purpose.** It keeps the assessment valid while the subject changes.

**What it includes.** Sources: announcements of new versions, changes of terms, lists of subcontractors, incident reports, news. Own signals: evaluation in operation, availability, cost. A responsible person per important supplier. A short yearly review, or an immediate one on certain events, such as a sale of the company. Entries in the register of uses affected. A decision after each review: continue, set conditions, reduce or leave.

**Why it is needed.** The examination before the purchase describes one day. AI suppliers change their products monthly. One of the retailer’s suppliers altered its list of subcontractors three times in a year. The third change moved processing to another country. An automatic message to an unread mailbox had announced it correctly.

**Example.** Two providers applied to supply the software for call summaries. The first had a complete questionnaire, two certificates and a well-known name. The second was small and left 14 questions open. The team tested both with 250 of its own calls. The first omitted the agreed solution in 9% of summaries, the second in 2%. With dialects, the difference was even larger. The retailer chose the small company. It also agreed on a right to the software’s configuration and data, should the company cease operation, and limited the contract to two years.

> [!WARNING]
>
> ### Common Pitfall
>
> Examination after the decision. The department has negotiated for four months and promised a start date, when security and data protection are asked for “a quick check”. Every concern now appears as an obstruction. Make the light level so fast that it can be done before the first negotiation.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to deal with a supplier who does not disclose important information.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Refuse | High-risk use, information is legally necessary | Clear; possibly the best product is lost |
> | Permit with limits | Own tests are good, data can be limited | Benefit with controlled risk; needs supervision |
> | Accept the gap, documented | Minimal tier, large market leader | Practical; the decision needs a name and a date |

<a id="sec-contracts-service-terms"></a>

## 18.3 Contracts and Service Terms

Many AI services are used under standard terms that were accepted unread. For important uses, this is not enough. This section explains the clauses that make a difference in practice. The wording is the task of lawyers. <a href="#fig-18-3">Figure 18.3</a> shows the contract subjects in the order they matter over the life of the service, with one owner keeping its settings and dates.



<a id="fig-18-3"></a>

![Contract subjects along the life of an AI service](../../assets/diagrams/rendered/ch18-contract.png)

*Figure 18.3: Contract subjects along the life of an AI service*



<a id="sec_18_3_1"></a>

### 18.3.1 Clauses on Data

**Definition.** Data clauses regulate what the supplier may do with inputs, outputs, records and derived data.

**Purpose.** They protect confidentiality and prevent unwanted further use.

**What it includes.** No training with the enterprise’s data without separate agreement, including “improvement of the service”. Period of storage, and who may read records, for instance to detect abuse. Places of processing and storage. Subcontractors with prior notice and right to object. Deletion at the end with confirmation. For personal data, an agreement on processing. Ownership of prompts, configurations and test cases. Clarity on which terms apply when several documents contradict each other.

**Why it is needed.** The sentence “we do not train with your data” stands on every website. The contract sometimes speaks of “aggregated data for product development”. The difference is found on page 14, or in a dispute. It must be found by someone who knows what is being sent.

<a id="sec_18_3_2"></a>

### 18.3.2 Clauses on Change

**Definition.** Change clauses regulate notice, choice and support when models, functions or terms are altered.

**Purpose.** They give the enterprise time to test and adapt.

**What it includes.** Fixed versions with a guaranteed minimum period, for example twelve months. Notice before shutdown, at least six months for important uses. Parallel availability of the old and new versions. New AI functions are delivered inactive (<a href="ch11-ai-regulatory-landscape.md#sec-ai-regulatory-landscape">Chapter 11</a>). Information about changes in behaviour, not only in technology. A right to terminate if changes are disadvantageous. A named contact. For standard terms without negotiation, the actual practice of the provider is documented, and the platform plans with it.

**Why it is needed.** In classic software, the customer decides when to install an update. With a service, the provider decides. For a model, an update means different answers. This is as if an employee were replaced overnight by a colleague who is well trained, but has never seen the enterprise.

<a id="sec_18_3_3"></a>

### 18.3.3 Clauses on Quality and Service

**Definition.** Service clauses define availability, speed, capacity, support and the consequences of deviations.

**Purpose.** They align the service with the needs of the business.

**What it includes.** Availability measured at the interface and by month. Limits on requests, and what happens at the peak. Reserved capacity for critical uses. Response time to incidents, with notification within a fixed number of hours. For applications, agreed quality in measurable form, for instance 95% correctly recognized fields on a common test set. Credits are common and rarely compensate the damage. The right to terminate after repeated failures is worth more.

**Why it is needed.** An availability of 99.5% sounds solid and permits 3.6 hours of failure per month. For the store assistant this is acceptable. For the order assistant on the Saturday before Christmas it is not. The contract does not prevent the failure, but it shows how much the enterprise must provide for itself.

<a id="sec_18_3_4"></a>

### 18.3.4 Clauses on Compliance and Liability

**Definition.** Compliance and liability clauses distribute legal duties, cooperation and financial consequences between the parties.

**Purpose.** They ensure that each party can fulfil its duties and bears its own errors.

**What it includes.** The role of each party under the <span data-source="eu-regulation-2024-1689">AI Act</span> and the information it supplies. Article 25 requires a written agreement between the provider of a high-risk system and suppliers of its components. Cooperation in assessments, audits and incidents. Indemnity for copyright claims, with its conditions. Limits of liability in a reasonable proportion to the damage possible. Model clauses can help. A community of public buyers supported by the European Commission has published such clauses for purchasing AI, last updated in 2025. The new product liability directive, (EU) 2024/2853, covers software and applies to products placed on the market after 9 December 2026.

**Why it is needed.** An indemnity against copyright claims calms the board. In the small print, it applies only when certain filters are active and the output has not been altered. Whoever switches the filter off for better results also switches off the protection. The team making the technical decision must know this sentence.

<a id="sec_18_3_5"></a>

### 18.3.5 From Contract to Operation

**Definition.** Contract implementation translates agreements into settings, controls and duties of named people.

**Purpose.** It ensures that negotiated rights are used.

**What it includes.** A summary of one page for the operating team: periods, limits, duties, contacts. Settings that the contract presumes, such as region and storage. Dates in a calendar: notice periods, end of version, price adjustment. Monitoring of agreed values with own measurements. A central list of model versions with their end dates. A meeting twice a year with important suppliers, attended by purchasing and technology together.

**Why it is needed.** Contracts are negotiated with energy and then filed. The right to object to a new subcontractor lasts 30 days. If the message arrives in the mailbox of a purchaser who has changed departments, the right expires. A good contract without an owner has the value of a bad one.

**Example.** The retailer had negotiated notice of six months for changes of model version. In March, the provider announced the shutdown of a version for September. The message was entered in the version list and assigned to four affected uses. The evaluation of the successor began in the same week. Three uses changed in May. For the fourth one, the invoice reader, the new version was worse with handwritten notes. The team had until September to add a separate step for this. A supplier of another application had passed on the same change to its customers with a notice of nine days.

> [!WARNING]
>
> ### Common Pitfall
>
> Negotiating everything. The legal department sends a global provider 40 requests for changes to its terms. After five months, two have been granted, and neither concerns the use. Decide beforehand on three to five points that would prevent signature. For the rest, protect yourself through architecture: limited data, a second model, own records.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the contract period for AI services.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Pay per use, no commitment | Trials, fluctuating volume | Free to leave; higher price, few rights |
> | One to two years with minimum volume | Established uses | Better price and support; moderate commitment |
> | Three years or more | Strategic provider, strong rights | Largest discount; risky in a fast market |

<a id="sec-concentration-sovereignty-exit"></a>

## 18.4 Concentration, Sovereignty and Exit

The dependence on a few providers is a feature of the AI market. An enterprise can shape it, but it cannot abolish it. This section shows how to make dependence visible and to choose a level that can be justified. <a href="#fig-18-4">Figure 18.4</a> shows that two contracts with two model suppliers do not give two routes when both models run in the same cloud region.



<a id="fig-18-4"></a>

![Two contracts can hide one shared dependency](../../assets/diagrams/rendered/ch18-concentration.png)

*Figure 18.4: Two contracts can hide one shared dependency*



<a id="sec_18_4_1"></a>

### 18.4.1 Seeing the Layers of Dependence

**Definition.** Dependency layers are the levels of an AI service at which an enterprise relies on others: application, model, platform, computing capacity and energy.

**Purpose.** Considering them separately shows where concentration really lies.

**What it includes.** For each important use: who supplies which layer? Combination across all uses shows common points. Applications of different suppliers often use the same model. Different models often run in the same cloud region. The layers below, such as chips, are beyond the influence of most enterprises, and they are noted, not managed. The register of uses provides the data if it contains supplier and model. Concentration risk with suppliers in general is described in [Section 19.3 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch19-third-party-and-ecosystem-security.md#sec-concentration-fourth-party).

**Why it is needed.** After the invoices had been cleaned, the retailer’s list of suppliers showed 31 names for AI and looked diverse. The view by model showed that 22 of them rested on two providers. By cloud region, 26 of 31 were in the same one. No report had shown this before, since each contract had been considered separately.

<a id="sec_18_4_2"></a>

### 18.4.2 Judging Concentration

**Definition.** Concentration assessment determines which dependencies are acceptable and which must be reduced.

**Purpose.** It prevents both carelessness and expensive overreaction.

**What it includes.** For each common point: which business services would stop, for how long, and what could people do in the meantime? Probability of outage, change of terms, political restriction. Time for a change. Cost of reduction. Decision: accept with a fallback mode, reduce, or avoid. Limits set by the board, for example: no more than half of the critical uses without a tested alternative. A yearly report with the development.

**Why it is needed.** Concentration is not wrong in itself. It brings better prices, deeper knowledge and simpler operation. It becomes a problem when it was never decided. The board should be able to say: “We know that these six uses stop when this provider fails, and we have a plan for four of them.”

<a id="sec_18_4_3"></a>

### 18.4.3 Digital Sovereignty

**Definition.** Digital sovereignty is the ability of an enterprise to decide on its data, systems and suppliers independently, even under legal or political pressure.

**Purpose.** It adds the questions of jurisdiction and control to the technical examination.

**What it includes.** Several aspects: location of data, legal system of the provider, control of operation by staff, control of keys, access to technology in a crisis. A location in Europe answers only the first. In the European Union, the discussion is intense. In June 2026, the Commission proposed a Cloud and AI Development Act, COM(2026) 502, with criteria for the sovereignty of cloud services. It was still a proposal at the end of that year. Approach: assign uses to classes, with a required level for each. [Section 14.3 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-multicloud-sovereignty-exit) describes sovereignty for the cloud as a whole.

**Why it is needed.** Sovereignty is demanded in general and paid for in particular. A European alternative may be 8% worse in quality or cost twice as much. For the generation of advertising texts, that would be a strange decision. For the data of applicants or payments, it can be right. Without classes, the discussion remains one of convictions.

<a id="sec_18_4_4"></a>

### 18.4.4 Exit Plans

**Definition.** An exit plan describes how a use can leave its provider in an orderly manner or in an emergency.

**Purpose.** It turns a contractual right of termination into a real possibility.

**What it includes.** Triggers, target solution, steps, duration, cost, responsible person. What must be taken along: data, prompts, test cases, records, configuration. What cannot be taken along: adapted models, functions of the platform. Two versions: planned exit in months, emergency in days with reduced function. The EU Data Act, applicable since 12 September 2025, supports change between data processing services. It limits the notice period to two months and the transition usually to 30 days. From 12 January 2027, providers may no longer charge for switching. A small rehearsal every year for critical uses.

**Why it is needed.** Exit plans are written for the auditor and usually contain the sentence “change to an equivalent provider”. Which one? With which data? The rehearsal shows the gaps. In the retailer’s case, the prompts could not be exported from a supplier’s interface, since the function did not exist.

<a id="sec_18_4_5"></a>

### 18.4.5 The Relationship With Strategic Providers

**Definition.** Strategic supplier management shapes the relationship with the few providers on which important AI uses depend.

**Purpose.** It increases influence and early information.

**What it includes.** Two or three strategic providers, not ten. Regular meetings with an agenda beyond sales: plans, incidents, versions. A common view of all contracts with this provider in the enterprise. Feedback on errors with own evidence. Participation in customer groups. Avoidance of dependence through free offers and personal relationships. A review of the strategic status every two years, in competition with an alternative.

**Why it is needed.** A single enterprise has little influence on a global provider. It has more if it speaks with one voice and knows its own figures. “Our 3,100 test cases show a decline in Italian since the last version” receives an answer. “It has become worse” receives an automatic reply.

**Example.** The board of the retailer asked for “digital sovereignty in AI”. The architecture team made three classes from it. Class A, two uses with data on applicants and employees: processing in the EU by a provider under EU law, own keys. Class B, nine uses with customer data: processing in the EU, tested alternative for critical ones. Class C, all others: approved providers without further conditions. For class A, one use had to change its provider, which cost 70,000 euros. The original wish, everything in class A, had been estimated at 1.9 million.

> [!WARNING]
>
> ### Common Pitfall
>
> Independence by number of contracts. The enterprise signs with three model providers and reports that the concentration risk has been solved. All traffic still goes to the first one. The others have never been tested, and two of them run in the same cloud region. Count tested alternatives and shared layers, not signatures.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the answer to a recognized concentration.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Accept, with a manual fallback mode | Interruption of days is tolerable | Low cost; the manual mode must be practised |
> | Tested alternative on separate infrastructure | Critical use, change must take hours | Good protection; permanent additional cost |
> | Self-hosting a smaller model | Long independence is needed | Highest control; lower quality, own staff |

<a id="sec-embedded-ai"></a>

## 18.5 Embedded AI in Purchased Products

Nineteen of the retailer’s 47 AI uses had not been bought as AI. They were functions in software for personnel, office work, customer service and accounting. This section describes how an enterprise keeps control over AI that it did not request. <a href="#fig-18-5">Figure 18.5</a> shows that a new function stays off until five questions are answered, and that it may then be turned on for all, for a group, or not at all.



<a id="fig-18-5"></a>

![From the announcement of a function to a controlled activation](../../assets/diagrams/rendered/ch18-embedded.png)

*Figure 18.5: From the announcement of a function to a controlled activation*



<a id="sec_18_5_1"></a>

### 18.5.1 Recognizing Embedded AI

**Definition.** Embedded AI is an AI function inside a product that was bought mainly for something else.

**Purpose.** Recognizing it makes the same rules applicable as for other uses.

**What it includes.** Sources: release notes, supplier’s plans, questions in the yearly supplier meeting, administrator interfaces, observations by users. A question in every purchase of software: which functions use AI, now or in the next twelve months? Functions with other names, such as “smart suggestions” or “insights”. Entry in the register as a use of its own, not as a property of the product (<a href="ch12-ai-inventory-and-risk-tiering.md#sec-ai-inventory-risk-tiering">Chapter 12</a>). Responsible person: the product owner in the business.

**Why it is needed.** Embedded AI passes no approval, because it is never formally introduced. It appears on a Tuesday with an update. In the personnel system, a function for ranking applicants was active before anyone knew of its existence. The law does not distinguish whether a high-risk function was ordered or received as a gift.

<a id="sec_18_5_2"></a>

### 18.5.2 Deciding on Activation

**Definition.** The activation decision determines whether, for whom and with which settings an embedded AI function is used.

**Purpose.** It gives the enterprise the same decision that it would have had in a purchase.

**What it includes.** Basic setting: new AI functions are off until a decision has been made. The five questions of the fast path (<a href="ch14-responsible-ai-policies-and-controls.md#sec-responsible-ai-controls">Chapter 14</a>) are enough for most. Special attention to functions that evaluate people, process customer data or act by themselves. Possible decisions: activate for all, for a group, with changed settings, or not at all. A date for review. Collection of small decisions once a month. Communication to users, who otherwise ask why the function is missing.

**Why it is needed.** If every function is examined in depth, the product owners give up. If none is examined, the supplier determines the AI strategy. A decision in five days, with a default of “off”, has proved to be a workable middle way for the retailer.

<a id="sec_18_5_3"></a>

### 18.5.3 Limited Influence, Remaining Responsibility

**Definition.** Deployer responsibility is the part of the duties that remains with the enterprise when it uses AI that others have developed.

**Purpose.** It clarifies what can be expected from the supplier and what must be done internally.

**What it includes.** Supplier: development, documentation, tests, correction of errors. Enterprise: suitable purpose, settings, supervision by competent people, informing those affected, observation of results. For the gaps, compensating measures: samples, limitation of data, additional approval. In the case of high-risk systems, use according to the instructions, monitoring and storage of records. If the enterprise changes the purpose, it can become a provider with all duties.

**Why it is needed.** “The supplier is responsible” is true for the software and false for its use. An applicant who was wrongly rejected applied to the retailer and not to a software company. The supplier will point to its instructions, in which human examination is required on page 60.

<a id="sec_18_5_4"></a>

### 18.5.4 Testing What Cannot Be Seen

**Definition.** Outside testing examines embedded AI through inputs and results, without access to its interior.

**Purpose.** It provides own evidence where the supplier discloses little.

**What it includes.** A set of invented or historical cases with known results. Pairs of cases that differ in one feature only, for example age or first name. Comparison before and after updates. Counting in operation: how often do people correct the suggestion? Twenty to fifty cases are often enough to find serious problems. The right to such tests belongs in the contract. Results go to the supplier with a request for a statement.

**Why it is needed.** Many product owners believe that a closed product cannot be tested. It can be tested like a person in an interview: by asking questions and observing the answers. With 40 pairs of invented applications, the retailer found in an afternoon that gaps in a career reduced the ranking. The supplier had not known this.

<a id="sec_18_5_5"></a>

### 18.5.5 Costs and Overlaps

**Definition.** The embedded AI portfolio compares functions, prices and overlaps of AI in all purchased products.

**Purpose.** It avoids multiple payment and a confusing workplace.

**What it includes.** An overview by ability: who offers summaries, search, writing, analysis? Prices for additional licences per user, which quickly exceed the cost of own solutions. A preferred solution per ability, and exceptions with reasons. Negotiation when contracts are renewed, since AI is often used to justify a higher price. Actual use, measured after three months. Return of licences without use.

**Why it is needed.** In the retailer’s service centre, four programs offered to summarize the same call. Three of them charged for it. Employees did not know which summary was valid, and customers’ data flowed through four suppliers. One decision saved 180,000 euros a year and answered the more important question of which text counts.

**Example.** In its second year, the retailer counted 96 new AI functions in its 20 largest products. Of these, 58 were activated for all, 21 for certain groups or with changed settings, and 17 remained off. The median duration of the decision was four days. In two cases, the examination found functions that evaluated employees. One of the products had been bought to plan routes. Its supplier was asked to deliver it without this function. It did so for all its customers in Europe, since the retailer was the fourth to ask.

> [!WARNING]
>
> ### Common Pitfall
>
> A list of prohibited products. The enterprise blocks everything with AI and considers the subject closed. Six months later, almost every product contains AI, and exceptions are the rule. Block functions and not products, and offer a good, approved alternative for the needs behind them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose between embedded and own AI for an ability that several products offer.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Function embedded in the main product | Work takes place almost entirely in it | Convenient; its own rules and prices for each product |
> | Own solution on the platform | Several products, own sources | Consistent and controlled; integration effort |
> | One strategic supplier for the workplace | Office tasks, many users | One contract; greater concentration |

<a id="sec-second-model-provider"></a>

## 18.6 Worked Example — Choosing a Second Model Provider

**Context and constraints.** Eight of the retailer’s twelve funded uses depended on one model provider. The AI board had asked for a tested second model for the customer assistant, and later for all six critical uses. The conditions were a switch within an hour, processing in the EU and support for nine languages. The answers were to be no more than three percentage points worse than those of the first model. The additional budget was limited to 90,000 euros a year, and the selection had to be completed in four months.

**Alternatives considered.** Eleven offers were reduced to four by means of the knock-out criteria. These were tested with 2,400 cases, at least 40 for each use and language. The first provider is called A in this book.

<a id="tbl-18-5"></a>



Table 18.5: Candidates for the second model provider

| Candidate | Quality compared with the first | Notice for versions | Annual cost |
|:---|:---|:---|:---|
| B, large provider, through a cloud platform | -2 points | 12 months | 71,000 euros |
| C, European provider | -4 points | 12 months | 66,000 euros |
| D, large provider, direct | -1 point | 6 months | 84,000 euros |
| E, self-hosted open-weight model | -7 points | Unlimited | 210,000 euros |



**Outcome.** Provider B was chosen. It fulfilled all conditions, had a notice period twice as long as D and could be added to an existing contract. The difference of one point between B and D lay within the random range and played no part. Provider C was preferred by the board for reasons of sovereignty. It failed the threshold because of three languages, in which it was more than eight points worse. The team agreed to repeat the test after a year. It also chose C for the two uses of class A, which needed only four languages. The result was a main model, a second one for critical uses and a third for sensitive ones. <a href="#fig-18-6">Figure 18.6</a> shows the gateway in two regions with a second and a third provider, so each critical use has a tested alternative that switches in nine minutes.



<a id="fig-18-6"></a>

![The chosen structure, after the correction of the region](../../assets/diagrams/rendered/ch18-retailer-providers.png)

*Figure 18.6: The chosen structure, after the correction of the region*



**Costs and measures.** The selection took 95 days of work. About half was needed for test cases, which have been reused since. The three contracts cost 78,000 euros more per year than one contract would. Critical uses with a tested alternative rose from 0 to 6 of 6. A switch takes nine minutes. The board receives a figure on concentration for the first time: 58% of calls go to the first provider, compared with 91% before.

**Failure scenario.** Seven months later, on a Thursday at 10:20, the first model stopped answering. The gateway switched to provider B as planned. B did not answer either. The order assistant, the copilot and the store assistant were unavailable for two hours and 40 minutes. The service centre worked with the manual mode that had been practised in October. The waiting time rose to 22 minutes.

The cause was a network failure in one cloud region. The first provider operated its European service there. Provider B was obtained through a platform in the same region. In the selection, there had been a question about the location, and both had answered correctly: “in the EU”. The question about the region was missing, and so was a comparison of the two answers. The evaluation matrix had 34 criteria for each provider and none for the combination of providers.

The retailer had B’s access moved to a different region, which took one week and cost nothing. The second model in the first region remained as an additional option. Selection of an alternative now begins with a drawing: both candidates with all layers side by side, and shared boxes marked. The yearly exercise no longer switches off a model. It switches off a region. In the first exercise of this kind, the gateway itself turned out to be running there. That was corrected before the next failure and not after it.

> [!NOTE]
>
> ### Review Checklist — Sourcing Models and Vendors
>
> - □ The option was chosen according to importance and maturity, with a review date.
> - □ Candidates were tested with the enterprise’s own cases and languages.
> - □ Supplier, model and channel were examined with an effort that matches the tier.
> - □ The contract regulates data, versions, notice, incidents and exit.
> - □ A named person receives the supplier’s messages and knows the periods.
> - □ Dependence is visible by application, model, platform and region.
> - □ Alternatives share no critical layer with the first choice, or this is accepted.
> - □ Sovereignty requirements are assigned to classes of uses.
> - □ AI functions in purchased products are inactive until a decision has been made.
> - □ The exit of critical uses is rehearsed every year.

*Developed as a case:* [One access to models, and a second provider behind it](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/one-access-second-provider/index.html).

<a id="sec_18_7"></a>

## 18.7 Chapter Review

<a id="sec_18_7_1"></a>

### 18.7.1 Key Takeaways

- Between buying and building there are five options, and a portfolio uses several.
- Tests with own cases say more than questionnaires, certificates and rankings.
- Notice of changes and fixed versions are the most valuable contract rights in operation.
- Dependence has layers, and different contracts can share the same one.
- Sovereignty becomes affordable when it is required by class and not for everything.
- Embedded AI needs an activation decision, with “off” as the starting point.
- Responsibility for the use remains with the enterprise, whoever built the model.

<a id="sec_18_7_2"></a>

### 18.7.2 Review Questions

1.  Which two questions guide the choice between buying and building, and why does the answer expire (<a href="#sec-sourcing-options">Section 18.1</a>)?
2.  Why does the examination of a supplier not replace the examination of a model (<a href="#sec-vendor-model-due-diligence">Section 18.2</a>)?
3.  Which contract clauses help when a model version is retired (<a href="#sec-contracts-service-terms">Section 18.3</a>)?
4.  How can an enterprise with 31 suppliers still have a concentration risk (<a href="#sec-concentration-sovereignty-exit">Section 18.4</a>)?
5.  Which question was missing in the selection of the second provider (<a href="#sec-second-model-provider">Section 18.6</a>)?

<a id="sec_18_8"></a>

## 18.8 Further Reading

<!-- library:further-reading ch18 -->

- ETSI EN 304 223 V2.1.1. *Securing Artificial Intelligence (SAI); Baseline Cyber Security Requirements for AI Models and Systems*. 2025.
- UK Department for Science, Innovation and Technology. *Code of Practice for the Cyber Security of AI*. 2025.
- European Commission. *The General-Purpose AI Code of Practice*. July 2025.
- European Commission. *Guidelines on the Scope of the Obligations for General-Purpose AI Models*. July 2025.
- Regulation (EU) 2023/2854. *Data Act*. 2023.
- Directive (EU) 2024/2853 on liability for defective products. 2024.
- European Commission. *Proposal for a Cloud and AI Development Act*, COM(2026) 502. 3 June 2026.
- Public Buyers Community. *EU Model Contractual Clauses for the Procurement of AI*, updated version. 2025.
- Wardley, S. *Wardley Maps*. Published online under a Creative Commons licence.
- Boyens, J. et al. *Cybersecurity Supply Chain Risk Management Practices for Systems and Organizations*. NIST SP 800-161 Revision 1, 2022.
- Cloud Security Alliance. *Cloud Controls Matrix (CCM)* and *Consensus Assessments Initiative Questionnaire (CAIQ)*.
- ISO/IEC 27036 series. *Cybersecurity — Supplier Relationships*.
- METR. “Common Elements of Frontier AI Safety Policies (December 2025 Update)”. 9 December 2025.
- State of California. *Transparency in Frontier Artificial Intelligence Act* (SB 53). Signed 29 September 2025, in force 1 January 2026.
- Department for Science, Innovation and Technology. *Frontier AI Safety Commitments, AI Seoul Summit 2024*. May 2024.

<!-- /library -->

- Section 18.4 in the data trilogy: *Data Governance Handbook*, [Section 13.1, Residency and Sovereignty](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch13-sovereignty-transfers-and-sharing.md#sec-residency-and-sovereignty).

---

← [17. Data and Knowledge Foundations](ch17-data-and-knowledge-foundations.md) · [Contents](../../README.md) · [19. Enterprise Agent Architecture](ch19-enterprise-agent-architecture.md) →
