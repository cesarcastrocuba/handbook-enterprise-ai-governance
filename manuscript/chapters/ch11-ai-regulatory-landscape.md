← [10. The AI Management System](ch10-ai-management-system.md) · [Contents](../../README.md) · [12. AI Inventory, Classification and Risk Tiering](ch12-ai-inventory-and-risk-tiering.md) →

<a id="sec-ai-regulatory-landscape"></a>

# 11. The AI Regulatory Landscape

AI was never outside the law. Data protection, consumer law, employment law and product liability applied to algorithms long before anyone wrote an AI act. The new rules add a layer, and the layer moves: in 2026 alone, the European Union changed dates and duties in a law that was two years old. No enterprise can follow this by reading headlines. It needs a method that translates laws into roles, duties, dates and controls for each use. This chapter describes that method with the European Union as the main case. It explains the <span data-source="eu-regulation-2024-1689">AI Act</span> and its amended timetable, and the roles along the value chain. It connects them with data protection and with the rules on liability and consumers. It then looks beyond Europe. The final example builds the retailer’s applicability matrix. The chapter reflects the law as of December 2026. It is an orientation for architects and managers, and it does not replace legal advice.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Nobody can say which AI rules apply to which uses, and from which date.
> - The project plan still contains dates from before the 2026 amendments.
> - A purchased system will be modified, renamed or used for a new purpose.
> - The enterprise works in several countries with different AI rules.
> - Legal advice arrives as long opinions that teams cannot turn into requirements.

> [!TIP]
>
> ### Key Takeaway
>
> Determine for every use the country, the role, the tier and the affected people. The duties follow from these four facts. The data categories and the kind of output complete them. Record them in one matrix with dates and controls, and design for the stable core of all laws. Assign somebody to watch what changes.

<a id="sec-eu-ai-act-timeline"></a>

## 11.1 The EU AI Act and Its Timeline

Regulation (EU) 2024/1689, the <span data-source="eu-regulation-2024-1689">AI Act</span>, regulates AI systems according to their risk. Regulation (EU) 2026/1744, known as the Digital Omnibus on AI, amended it in July 2026. This section explains the structure and the dates that now apply.

At system level, the *AI Systems Architecture Handbook* covers turning the articles for high-risk systems into design in [Section 22.4](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch22-system-governance-and-evidence.md#sec-high-risk-requirements). <a href="#fig-11-1">Figure 11.1</a> shows the six application dates in order, with the high-risk systems of Annex III now due in December 2027.



<a id="fig-11-1"></a>

![Application dates of the AI Act after the 2026 amendments](../../assets/diagrams/rendered/ch11-timeline.png)

*Figure 11.1: Application dates of the AI Act after the 2026 amendments*



<a id="sec_11_1_1"></a>

### 11.1.1 A Law Based on Risk

**Definition.** The risk-based approach attaches duties to the purpose of an AI system and to its possible harm, and not to its technology.

**Purpose.** It concentrates regulation where people could be harmed and leaves the rest largely free.

**What it includes.** Four groups, shown in the table, and separate rules for general-purpose AI models. The same model can appear in every group, since the purpose decides. The groups are not exclusive: a high-risk system that talks to people also has transparency duties.

<a id="tbl-11-1"></a>



Table 11.1: Risk groups of the AI Act

| Group | Examples | Consequence |
|:---|:---|:---|
| Prohibited practices (Article 5) | Harmful manipulation, social scoring, inferring emotions at work | Must not be used |
| High-risk systems (Article 6) | Selection of applicants, credit scoring, safety components | Extensive duties for provider and deployer |
| Transparency duties (Article 50) | Chatbots, synthetic media | Information and marking |
| All others | Spam filters, forecasting | No specific duties apart from literacy |



**Why it is needed.** Many discussions begin with the question of whether “the AI” is allowed. The law asks what it is used for. An enterprise that records purposes in its register can answer within minutes. One that records only products needs a new legal opinion for each question.

<a id="sec_11_1_2"></a>

### 11.1.2 Prohibited Practices

**Definition.** Prohibited practices are uses of AI that the law forbids because they contradict fundamental values.

**Purpose.** They set an outer limit which no benefit and no consent can move.

**What it includes.** Eight original prohibitions, applicable since 2 February 2025. For enterprises, three deserve attention: manipulation that causes significant harm, exploitation of vulnerability and inference of emotions in the workplace or in education, except for medical or safety reasons. The 2026 amendments added prohibitions on systems that generate intimate images without consent and child sexual abuse material, applicable from 2 December 2026. The highest level of fines applies: up to 35 million euros or 7% of worldwide yearly turnover, whichever is higher. For smaller companies, the lower of the two is the limit.

**Why it is needed.** No enterprise plans to buy a prohibited system. It receives one as a function of a product that has other purposes. Software for call centres that rates the mood of agents is a typical case. The prohibition therefore belongs in procurement and in the review of supplier updates.

<a id="sec_11_1_3"></a>

### 11.1.3 High-Risk Systems

**Definition.** High-risk systems are AI systems that are safety components of regulated products, or that serve one of the purposes listed in Annex III.

**Purpose.** The category imposes quality, documentation and supervision where decisions weigh heavily on people.

**What it includes.** Annex III names areas such as employment, education, essential services, critical infrastructure and biometrics. Recruitment, selection, promotion, allocation of tasks based on personal behaviour and evaluation of performance belong to the area of employment. Article 6(3) permits exceptions, for instance for narrow procedural or preparatory tasks. They never apply if the system performs profiling of natural persons. A provider who relies on an exception must document and register this. The Commission published draft guidelines on classification in May 2026. In mid-December, the final version was still outstanding.

**Why it is needed.** Suppliers like to describe a ranking as “decision support”. According to the draft guidelines, a tool that produces suitability scores or rankings falls within the category even if a person decides at the end. An enterprise that depends on the exception should have the supplier’s written reasoning in its files.

<a id="sec_11_1_4"></a>

### 11.1.4 The Amended Timetable

**Definition.** The timetable determines from which date each part of the law applies.

**Purpose.** It allows the enterprise to order its preparation without panic and without delay.

**What it includes.** The table summarizes the dates as of December 2026. The amendments postponed the duties for high-risk systems. They did not postpone the prohibitions, the literacy provision or the general transparency duties. They also moved machinery to Section B of Annex I. AI in machinery now follows machinery law, which a delegated act will extend.

<a id="tbl-11-2"></a>



Table 11.2: The amended timetable of the AI Act

| Date | What applies |
|:---|:---|
| 2 February 2025 | Prohibited practices, AI literacy (reworded in July 2026) |
| 2 August 2025 | Duties for providers of general-purpose AI models |
| 2 August 2026 | Transparency duties in Article 50, general application |
| 2 December 2026 | New prohibitions; marking of output for generative systems that were already on the market |
| 2 December 2027 | High-risk systems listed in Annex III |
| 2 August 2028 | High-risk systems in products under Annex I, Section A |



**Why it is needed.** Outdated dates are widespread in presentations and project plans. A postponement of 16 months is also tempting. Supplier contracts signed today will still run in December 2027. If they contain no duty to provide logs and instructions, the enterprise will be negotiating under pressure.

<a id="sec_11_1_5"></a>

### 11.1.5 General-Purpose Models

**Definition.** General-purpose AI models are models that can perform a wide range of tasks and can be integrated into many systems.

**Purpose.** Separate rules ensure that companies that build on such models receive the necessary information.

**What it includes.** Duties for model providers: technical documentation, information for downstream providers, a copyright policy and a summary of training content. Additional duties apply to models with systemic risk. The General-Purpose AI Code of Practice of July 2025 offers providers a voluntary way to demonstrate compliance. Its chapters cover transparency, copyright, and safety and security. An enterprise that only uses a model is not its provider. A substantial modification, such as very extensive further training, can change this.

**Why it is needed.** The documentation of the model provider is the raw material for the enterprise’s own assessment. Ask whether a supplier has signed the code, and use the information that it must provide. The deployer cannot repeat the supplier’s tests. It can refuse to buy what the supplier cannot explain.

<a id="sec_11_1_6"></a>

### 11.1.6 Regulatory Sandboxes

**Definition.** A regulatory sandbox is an environment in which an authority supervises the development and test of an AI system for a limited time.

**Purpose.** It clarifies open legal questions before the system reaches the market.

**What it includes.** Each member state must have at least one sandbox in operation by 2 August 2027. Implementing Regulation (EU) 2026/2487 of November 2026 sets common rules. A provider applies with a plan and may choose the sandbox of another member state. A complete application is answered within three months. Guidance is free of charge for small and medium-sized enterprises, and others may have to pay.

At the end, the enterprise receives a report. Authorities in all member states take it into account, but it is no declaration of conformity. Whoever follows the plan and the guidance in good faith pays no fine under the AI Act. Liability for damage remains.

An application is worthwhile for a new system with an open question of classification or duty. It is not worthwhile if the question has been answered and only the work is missing.

**Why it is needed.** Two law firms give two answers on whether a system is high-risk. The project waits for a third. In a sandbox, the authority that will later examine the system is part of the discussion.

**Example.** In September 2026, the retailer compared its project plan with the amended law. Three dates were wrong. The plan for the candidate ranking assumed August 2026, and its preparation had been interrupted in July because “everything has been postponed”. The legal department separated two questions. The high-risk duties had moved to December 2027. The duties under data protection and employment law had not moved at all, and neither had the notice for the order assistant. The project continued with a new order: information for applicants first, supplier documentation second.

> [!WARNING]
>
> ### Common Pitfall
>
> Stopping because a date has moved. The team is dissolved, and knowledge is lost. One year later, it must begin again with less time. Use postponed dates for the slow tasks: contracts, records and training of supervisors.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to use the additional time for high-risk duties.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Continue as planned | Preparation is advanced | Early safety; some guidance is still in draft |
> | Continue with slow tasks, wait for details | Guidelines and standards are missing | Balanced; needs an owner who watches them |
> | Stop until six months before the date | No high-risk uses are planned | Saves effort now; high risk of bottlenecks |

<a id="sec-roles-value-chain"></a>

## 11.2 Roles Along the AI Value Chain

The duties of an enterprise depend on its role for each system. The same company can have four roles at once. This section explains the roles, the events that change them and the information that must flow between them. <a href="#fig-11-2">Figure 11.2</a> shows the duties of each role in the value chain, and the three changes that turn a deployer into a provider with a provider’s duties.



<a id="fig-11-2"></a>

![Roles in the value chain, and the three changes that turn a deployer into a provider](../../assets/diagrams/rendered/ch11-roles.png)

*Figure 11.2: Roles in the value chain, and the three changes that turn a deployer into a provider*



<a id="sec_11_2_1"></a>

### 11.2.1 The Roles

**Definition.** Roles are the legal positions that the <span data-source="eu-regulation-2024-1689">AI Act</span> assigns to participants in the value chain.

**Purpose.** They distribute duties to those who are able to fulfil them.

**What it includes.** The table shows the roles that matter to most enterprises. Affected people are not a role in the chain, yet they have rights, such as an explanation of individual decisions made with certain high-risk systems.

<a id="tbl-11-3"></a>



Table 11.3: Roles under the AI Act and their duties for high-risk systems

| Role | Who | Typical duty for high-risk systems |
|:---|:---|:---|
| Provider | Develops a system, or has it developed, under its own name | Conformity, documentation, monitoring |
| Deployer | Uses a system under its authority | Intended use, supervision, logs, information |
| Importer | Brings a system from outside the EU to the market | Checks conformity and documents |
| Distributor | Makes a system available without being provider or importer | Checks marking and instructions |



**Why it is needed.** “We only use it” is correct for most purchased systems and still not the end of the analysis. A deployer has duties of its own and cannot pass them on. Only the deployer knows who is supervising, on which data the system works and whom it affects.

<a id="sec_11_2_2"></a>

### 11.2.2 Duties of Deployers

**Definition.** Deployer duties are the requirements that the user of a high-risk system must fulfil, mainly under Article 26.

**Purpose.** They ensure that a compliant product is also used responsibly.

**What it includes.** Use according to the instructions. Supervision by people with competence, training and authority. Input data that are relevant and representative, as far as the deployer controls them. Monitoring, and suspension of use in case of risk. Reporting of serious incidents. Retention of logs for at least six months, if they are under the deployer’s control. Information for employees and for people who are subject to decisions. For certain deployers, such as public bodies or users of credit scoring, there is also an assessment of the impact on fundamental rights (Article 27). Violations of Article 26 or of the transparency duties can cost up to 15 million euros or 3% of worldwide yearly turnover, whichever is higher. Incorrect information to authorities can cost up to 7.5 million euros or 1%. For smaller companies, the lower value is the limit. National authorities supervise the rules, so record the responsible one for each country.

**Why it is needed.** Each of these duties needs an organizational or technical solution. Logs require an interface, supervision requires time in the shift plan and information requires a text in the process. The legal department can explain the duties, and architecture must make them possible. This is why the matrix ends with controls.

<a id="sec_11_2_3"></a>

### 11.2.3 How a Role Changes

**Definition.** A change of role occurs when an enterprise becomes the provider of a high-risk system through its own actions.

**Purpose.** Knowledge of the triggers prevents an unplanned change with considerable duties.

**What it includes.** Three triggers in Article 25. The enterprise puts its name or trademark on a high-risk system. It makes a substantial modification, and the system remains high-risk. It changes the intended purpose of another system so that it becomes high-risk. The last trigger is the most frequent danger with general assistants: somebody uses them to rank applicants. A rule in the change process and a question at intake detect most cases.

**Why it is needed.** The change happens in the project and not in the legal department. A product manager renames a function, or a team adds its own training data. Each step seems small. The consequence is an unplanned conformity assessment, for a system whose internals the enterprise does not know.

<a id="sec_11_2_4"></a>

### 11.2.4 Information Along the Chain

**Definition.** Value chain information comprises documents and data that one participant needs from another in order to fulfil its duties.

**Purpose.** It connects responsibilities that the law distributes to several companies.

**What it includes.** From provider to deployer: instructions for use, accuracy, known limits, supervision measures, logs and changes. From deployer to provider: incidents, unexpected behaviour and misuse. From component suppliers to the provider: technical access and documentation. Contract clauses for all of these, with deadlines. A place in the register where the documents are kept. Sourcing decisions are the topic of <a href="ch18-sourcing-models-and-vendors.md#sec-sourcing-models-vendors">Chapter 18</a>.

**Why it is needed.** The best moment to request information is before signing. Afterwards, every request is a favour. A deployer that cannot obtain the instructions for use of a high-risk system has learned something important about its supplier, and should act on it.

<a id="sec_11_2_5"></a>

### 11.2.5 Roles Inside a Group

**Definition.** Group roles describe who is provider and who is deployer when companies of one group develop and use AI for each other.

**Purpose.** It clarifies duties between legal entities that regard each other as colleagues.

**What it includes.** The company that develops a system and supplies it to sister companies may be its provider. Each company that uses it is a deployer. Franchisees and joint ventures are separate companies with duties of their own. A written internal agreement distributes tasks, for example the operation of logs. The common platform documents which company uses which system. National rules on employee representation may differ from country to country.

**Why it is needed.** Internally, everything is “ours”. Authorities and courts look at legal entities. If the technology company of a group operates the assistant and four sales companies use it, five companies are involved. A complaint is addressed to one of them, usually to the one that knows least about the system.

**Example.** The retailer supplies its store assistant to 62 franchise stores. The first legal draft classified the franchisees as ordinary users. A closer look showed that they are independent companies that use the system under their own authority. They are therefore deployers, and the retailer is the provider of a system with limited risk. The team created a two-page information sheet with purpose, limits, data and contact. It also answered a question that a franchisee had asked for months: may I use the answers to assess my employees? The sheet says no.

> [!WARNING]
>
> ### Common Pitfall
>
> One role for the whole enterprise. The policy states “we are a deployer”. This is correct for 40 systems and wrong for the assistant that the enterprise has developed and offers to partners. Record the role per use, and repeat the question with every significant change.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what to do when a desired change would make the enterprise a provider.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Do without the change | Benefit is moderate | Role stays; the product must fit as it is |
> | Ask the supplier to make the change | Supplier serves several customers | Duties stay with the supplier; price and time rise |
> | Become the provider deliberately | Strategic use, sufficient competence | Full control; complete duties and a quality system (<a href="ch10-ai-management-system.md#sec-ai-management-system">Chapter 10</a>) |

<a id="sec-data-protection-ai"></a>

## 11.3 Data Protection and AI

For most enterprises, the General Data Protection Regulation (<span data-source="eu-regulation-2016-679">GDPR</span>) affects more AI uses than the AI Act does. It applies as soon as personal data appear in training, prompts, logs or results. This section concentrates on questions that AI raises. Privacy architecture as such is described in [Chapter 16 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture).

At system level, the *AI Systems Architecture Handbook* covers purpose, retention periods and the deletion of derived data in [Section 16.5](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch16-security-and-privacy-by-design.md#sec-privacy-rights-retention). <a href="#fig-11-3">Figure 11.3</a> shows that personal data can enter before, during and after use, so data protection applies at five points, not only to training.



<a id="fig-11-3"></a>

![Personal data can enter an AI use at five points](../../assets/diagrams/rendered/ch11-data-points.png)

*Figure 11.3: Personal data can enter an AI use at five points*



<a id="sec_11_3_1"></a>

### 11.3.1 Where Personal Data Appear

**Definition.** Data points are the places in an AI use at which personal data are processed.

**Purpose.** They make the assessment complete, because attention usually rests on one of them only.

**What it includes.** Training and fine-tuning. Prompts and attached documents. Knowledge sources for retrieval. Outputs, which may contain new statements about people. Logs, evaluation sets and feedback. For each point: which data, for what purpose, on what legal basis, for how long and in which country. The answers can differ within one use. A customer’s request may be processed to answer it. This does not mean that it may be used to train a supplier’s model.

**Why it is needed.** The official data flow diagram shows the prompt. The complete conversation is also stored in the monitoring tool, for ninety days, in a different region. Most findings in AI assessments concern logs and test data, which no one had considered part of the product.

<a id="sec_11_3_2"></a>

### 11.3.2 Legal Basis and Legitimate Interests

**Definition.** The legal basis is the reason recognized by the GDPR that makes a processing operation lawful.

**Purpose.** It requires the enterprise to justify a use before it begins.

**What it includes.** Contract, legal obligation, consent and legitimate interests are the most important ones for enterprises. For legitimate interests, the European Data Protection Board (EDPB) described a three-step test for AI models in its Opinion 28/2024. The interest must be legitimate, the processing necessary, and the rights of the people must not prevail. Reasonable expectations and mitigating measures count in the balance. Special categories of data need an additional justification. Since July 2026, Article 4a of the <span data-source="eu-regulation-2024-1689">AI Act</span> permits processing of such data to detect and correct bias under strict conditions.

**Why it is needed.** “Improvement of our services” is not a legal basis. A customer who asks about a parcel expects an answer and possibly quality control. The same customer does not expect to appear in a training set. The test forces the enterprise to consider this from the perspective of the other side.

<a id="sec_11_3_3"></a>

### 11.3.3 Automated Decisions

**Definition.** Automated decisions under Article 22 GDPR are decisions based solely on automated processing that have legal or similarly significant effects on a person.

**Purpose.** The provision protects people from being judged by a system without recourse to a human being.

**What it includes.** A general prohibition with exceptions for contract, law and explicit consent. In these cases, there are safeguards such as human intervention and the right to contest. The Court of Justice decided the SCHUFA case (C-634/21) in December 2023. A score can itself be such a decision if a third party draws strongly on it. A nominal human confirmation therefore does not help. In February 2025, the Court decided what must be explained (C-203/22, *Dun & Bradstreet Austria*). The person learns which data were used, and how, in an understandable form. The algorithm alone is not enough. A trade secret does not end the matter: an authority or court then weighs the interests. Proposals to amend Article 22 are under discussion in the European legislature and had not been adopted in December 2026.

**Why it is needed.** Many processes place a person at the end so that the decision is not “solely automated”. If this person confirms 99.8% of the proposals in four seconds each, a court will look at the reality. <a href="ch07-ai-in-the-business-architecture.md#sec-ai-business-architecture">Chapter 7</a> describes how to design authority so that human judgement has a real effect.

<a id="sec_11_3_4"></a>

### 11.3.4 Assessments Together

**Definition.** A combined assessment coordinates the data protection impact assessment with the other assessments that an AI use requires.

**Purpose.** It avoids examining the same facts three times with different results.

**What it includes.** The data protection impact assessment under Article 35 GDPR, required if a high risk is likely. For some deployers, the fundamental rights impact assessment under Article 27 of the AI Act, which may refer to the former. The enterprise’s own impact assessment. One description of the use as a common basis, followed by specific questions. Information from the provider as input. A result with measures, and not only with a signature. <a href="ch13-ai-risk-and-impact-assessment.md#sec-ai-risk-impact-assessment">Chapter 13</a> describes the method.

**Why it is needed.** One team assumes that names are removed from the prompts, and another describes their use. Authorities find such contradictions more quickly than the enterprise does. A common file, described in <a href="ch13-ai-risk-and-impact-assessment.md#sec_13_4_4">Section 13.4.4</a>, removes them.

<a id="sec_11_3_5"></a>

### 11.3.5 Models and Suppliers

**Definition.** Supplier questions clarify what an external model provider does with personal data and how its own model was created.

**Purpose.** They protect the enterprise from inheriting problems that it cannot see.

**What it includes.** Processor or independent controller? Is customer data used for training? Where are data stored, and who has access? How are requests for deletion fulfilled? How was the model trained? According to the EDPB, the unlawful development of a model can affect the lawfulness of its later use. An appropriate check by the deployer is therefore advisable. The claim that a model contains no personal data needs evidence, since the EDPB applies a strict test for anonymity.

**Why it is needed.** The enterprise cannot examine the training of a large model. It can ask, compare the answers and document them. If two suppliers offer the same quality, the one that answers these questions precisely is the better one, and not only for legal reasons.

**Example.** The retailer examined the data points of the order assistant. The prompt was exemplary: customer number, order, no address. Then the team found the evaluation set. It contained 600 real conversations with names, addresses and, in eleven cases, remarks about illness that customers had used to explain a late return. The set was stored in a project folder with 85 authorized people. It was replaced within three weeks by conversations with invented people. The test results changed by less than one percentage point.

> [!WARNING]
>
> ### Common Pitfall
>
> Consent as a universal solution. Employees and applicants are asked to agree to the use of AI. In a relationship of dependency, consent is rarely free, and it can be withdrawn. Look for another legal basis first. If none exists, the use itself should be questioned.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the data for evaluating an AI use.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Synthetic cases | Language and rules are well known | Little privacy risk; may miss unusual behaviour |
> | Real cases, pseudonymized and limited | Reality matters, access can be controlled | Best realism; legal basis, retention and access rules |
> | Mixture, with real cases as patterns | Most customer uses | Good balance; effort for creation |

<a id="sec-liability-consumer-sector"></a>

## 11.4 Liability, Consumer and Sector Rules

A system can satisfy the <span data-source="eu-regulation-2024-1689">AI Act</span> and still cause damage for which the enterprise must pay. This section covers rules that are often discovered late, because they do not contain the word “AI”.

For engineering teams, the *AI Software Engineering Handbook* covers licences of generated output, protection of own knowledge and copyright in [Section 4.4](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-data-licences-confidentiality). <a href="#fig-11-4">Figure 11.4</a> shows that one wrong answer raises four legal questions at once, and that the same evidence answers all four.



<a id="fig-11-4"></a>

![One wrong answer, seen by four areas of law](../../assets/diagrams/rendered/ch11-one-answer.png)

*Figure 11.4: One wrong answer, seen by four areas of law*



<a id="sec_11_4_1"></a>

### 11.4.1 Responsibility for Statements

**Definition.** Responsibility for statements means that an enterprise answers for what its AI tells customers, as it does for every other statement in its name.

**Purpose.** It protects customers who rely on what the enterprise tells them.

**What it includes.** General rules of contract, information duties and compensation. A well-known case is *Moffatt v. Air Canada* of February 2024. A tribunal in British Columbia ordered the airline to compensate a passenger to whom its chatbot had given wrong information about a fare. The company had suggested that the chatbot was responsible for its own actions. The tribunal did not accept this. The case has no binding effect in Europe, and its reasoning is easily understood everywhere.

**Why it is needed.** A notice such as “answers may contain errors” does not turn a wrong price into a customer’s problem. The cost of incorrect answers belongs in the business case. It also gives a clear task to the architecture: binding facts must come from the system that holds them, and not from the model’s memory.

<a id="sec_11_4_2"></a>

### 11.4.2 Product Liability

**Definition.** Product liability makes manufacturers and certain other companies responsible for damage caused by defective products, regardless of fault.

**Purpose.** It compensates injured people and creates an incentive for safety.

**What it includes.** <span data-source="eu-directive-2024-2853">Directive (EU) 2024/2853</span> applies to products placed on the market or put into service after 9 December 2026. It names software, including AI, as a product. Defects may arise from missing security updates or from learning after sale. Injured people can obtain evidence, and courts may presume defects in complex cases. Covered damage includes injury, medically recognized psychological harm, property and the loss of private data. A company that puts its brand on a product or modifies it substantially can be treated as a manufacturer. National laws implement the directive, so their status must be checked. A separate proposal for an AI liability directive was withdrawn in 2025.

**Why it is needed.** Retailers with own brands should pay attention. A connected toy with a language model under the retailer’s name makes the retailer more than a seller. For such products, technical documentation is also a defence. Without evidence, the presumption works against the company.

<a id="sec_11_4_3"></a>

### 11.4.3 Consumer Protection

**Definition.** Consumer law protects buyers from misleading, aggressive and opaque practices, regardless of the technology used.

**Purpose.** It ensures that automated persuasion follows the same rules as human persuasion.

**What it includes.** The prohibition of misleading statements, including product texts written by a model. The prohibition of pressure through invented scarcity or false reviews. Information if a price has been personalized by automated decision-making. Transparency about ranking in marketplaces. Accessibility of digital services for people with disabilities. An assistant that recommends products gives commercial advice, and paid placement must be recognizable.

**Why it is needed.** A model optimized for sales will discover pressure on its own, since pressure works. Nobody has programmed the sentence “only two left”. Consumer rules therefore belong in the evaluation: test whether the assistant invents scarcity, reviews or discounts.

<a id="sec_11_4_4"></a>

### 11.4.4 Employment and Equal Treatment

**Definition.** Employment and equal treatment rules protect applicants and employees from discrimination, excessive monitoring and decisions without participation.

**Purpose.** They limit how algorithms may select, assess and direct people.

**What it includes.** Prohibition of direct and indirect discrimination on protected grounds. Information and consultation of employee representatives, depending on national law. Limits on monitoring. In a dispute, the employer may have to show that a procedure was fair. AI literacy and information duties from the AI Act are added. <a href="ch08-workforce-skills-and-change.md#sec-workforce-skills-change">Chapter 8</a> describes participation, and <a href="ch14-responsible-ai-policies-and-controls.md#sec-responsible-ai-controls">Chapter 14</a> the measurement of fairness.

**Why it is needed.** Indirect discrimination needs no intention. A model that prefers continuous careers disadvantages people who have cared for children or parents. The enterprise cannot defend itself by pointing to a neutral algorithm. The question is the result, and the enterprise should know it before others do.

<a id="sec_11_4_5"></a>

### 11.4.5 Sector and Cross-Cutting Rules

**Definition.** Sector and cross-cutting rules are requirements for particular industries or for topics such as security and copyright that also apply to AI.

**Purpose.** Their inclusion makes the picture complete.

**What it includes.** The table shows examples. Which of them apply depends on the business and the country. The list is a starting point for a conversation with the legal department.

<a id="tbl-11-4"></a>



Table 11.4: Sector and cross-cutting rules and the question each raises for AI

| Area | Question for AI |
|:---|:---|
| Financial services | Is credit or fraud decided with a model, and is model risk managed? |
| Payment and cybersecurity | Do AI services belong to critical suppliers under NIS2 or DORA? |
| Food and health | Does the assistant give advice on allergies, diets or medicines? |
| Copyright | May the material be used, and who owns the output? |
| Online platforms | Are recommendations and moderation explained? |



**Why it is needed.** Specialists know their area and seldom look at the neighbouring one. A recipe assistant is harmless for the AI specialist. For the food law specialist, a wrong answer about nuts can be fatal. Bringing them together for one hour per use in the upper tiers is a modest price.

**Example.** The retailer’s product text generator had passed the AI review as a minimal use. In a sample of 400 texts, the consumer law specialist found 14 statements that would have needed proof. Among them were “dermatologically tested” and “the most sustainable choice”. The supplier data did not contain any of them. The model had learned that such sentences belong to product texts. The team added a list of claims that need evidence, and the generator now marks them for a human editor. The use was moved to the elevated tier for cosmetics and food.

> [!WARNING]
>
> ### Common Pitfall
>
> Looking only at laws with “AI” in the title. The file contains a perfect analysis of the AI Act, while the claim against the company is based on ordinary contract law. Begin with the harm: who could suffer what damage? Then ask which laws deal with it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to limit liability for statements to customers.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Answers only from approved content | Prices, rights, safety | High reliability; less flexible conversation |
> | Free answers with checks for risky topics | Wide range of questions | Better service; requires tests and monitoring |
> | No AI for certain topics | Allergies, medicines, legal advice | Clear limit; customers need another way |

<a id="sec-rules-beyond-eu"></a>

## 11.5 Rules Beyond the European Union

Enterprises sell, hire and buy across borders. AI rules differ in form and in strictness, and they influence each other. This section gives an overview as of December 2026 and recommends a common core with local additions. <a href="#fig-11-5">Figure 11.5</a> shows the different focus of each region, from the roles and duties of the European Union to the existing regulators of the United Kingdom.



<a id="fig-11-5"></a>

![A common core for all countries, with local additions](../../assets/diagrams/rendered/ch11-common-core.png)

*Figure 11.5: A common core for all countries, with local additions*



<a id="sec_11_5_1"></a>

### 11.5.1 When Foreign Rules Apply

**Definition.** Extraterritorial application means that a law covers companies outside its territory because of effects inside it.

**Purpose.** The analysis shows which countries matter, beyond those with offices.

**What it includes.** Four questions for each use. Where are the people who are affected? Where is the system offered? Where is its output used? Where are data stored and the supplier located? The AI Act can cover providers and deployers in third countries if the output is used in the Union. South Korea’s law also addresses conduct abroad that affects users in the country. Remote employees and applicants from abroad are easily overlooked.

**Why it is needed.** A European retailer that advertises one remote position worldwide may face the rules of a city that it has never visited. This does not call for fear of all laws of the world. It calls for one question in the register: in which countries are the affected people?

<a id="sec_11_5_2"></a>

### 11.5.2 The United States

**Definition.** The United States has no comprehensive federal AI law, and rules come from the states, from sector authorities and from existing law.

**Purpose.** The overview helps enterprises with American employees, applicants or customers.

**What it includes.** The table shows selected rules. An executive order of December 2025 directs federal authorities to act against state AI laws. According to sources from autumn 2026, it had not suspended any state law by itself. The situation changes quickly, so check the status before relying on it.

<a id="tbl-11-5"></a>



Table 11.5: United States AI rules that concern deployers

| Rule | Status | Core for deployers |
|:---|:---|:---|
| Colorado SB 26-189 | From 1 January 2027; replaces SB 24-205 | Notice, explanation after adverse outcomes, human review |
| Texas HB 149 | From 1 January 2026 | Prohibits certain intentional uses |
| California privacy rules on automated decisions | Compliance from 1 January 2027 | Notice, opt-out or appeal, access, risk assessment |
| Illinois HB 3773 | From 1 January 2026 | No discriminatory effect in employment, notice |
| New York City Local Law 144 | Enforced since July 2023 | Yearly bias audit for hiring tools, notice |



**Why it is needed.** Colorado shows how unstable the field is. The law of 2024 was regarded as the American counterpart to the <span data-source="eu-regulation-2024-1689">AI Act</span>, was postponed and then replaced before it applied. Those who had implemented its text in detail had to start again. Those who had built notice, explanation and human review could keep most of it.

<a id="sec_11_5_3"></a>

### 11.5.3 Asia and the United Kingdom

**Definition.** Asian countries and the United Kingdom follow different approaches, from binding laws to voluntary frameworks.

**Purpose.** The comparison shows that similar goals are pursued with different instruments.

**What it includes.** South Korea’s AI Basic Act has been in force since 22 January 2026, with duties for transparency and for high-impact AI. Japan’s AI Promotion Act of 2025 relies on cooperation and contains no penalties. China regulates by topic, including generative services and, since September 2025, the labelling of generated content. Singapore publishes voluntary frameworks, including one for agentic AI of January 2026. The United Kingdom has no AI act. Its regulators apply existing law, and rules on automated decisions were reformed by the Data (Use and Access) Act 2025.

**Why it is needed.** A voluntary framework can be more useful for practice than a law, because it explains how to do something. Singapore’s documents are read far beyond its borders. An enterprise that takes only binding laws into account misses some of the best instructions.

<a id="sec_11_5_4"></a>

### 11.5.4 International Agreements and Standards

**Definition.** International agreements and standards create common terms and principles across legal systems.

**Purpose.** They provide a stable base while national laws are changing.

**What it includes.** The OECD AI Principles, whose definition of an AI system influenced many laws. The Framework Convention on Artificial Intelligence of the Council of Europe (CETS No. 225), opened for signature in September 2024. It addresses states and not companies. The European Union consented to be bound by it in May 2026. In autumn 2026, the convention still lacked the ratifications necessary for entry into force. International standards such as <span data-source="iso-iec-42001">ISO/IEC 42001</span> and frameworks such as the <span data-source="nist-2023-artificial-intelligence-risk">NIST AI RMF</span>.

**Why it is needed.** The terms of these documents reappear in laws, contracts and audits. Whoever builds internal rules on them has fewer translations to make. Principles alone are not enough for a team, but they are a good test for whether an internal rule will last.

<a id="sec_11_5_5"></a>

### 11.5.5 A Common Core

**Definition.** The common core consists of the requirements that appear in nearly all legal systems and that the enterprise fulfils everywhere.

**Purpose.** It avoids separate solutions for each country and reduces dependence on changes in the law.

**What it includes.** Seven elements: know your uses, assess impact, inform people, enable human review, prevent discrimination, keep records and respond to incidents. Local additions for form, deadlines, language and registration. A decision on whether a strict rule applies in one country only or everywhere. Red lines for all countries.

**Why it is needed.** The details of the laws differ and change. The seven elements have hardly changed in years. An architecture that supports them needs a new text or a new deadline when a law changes, and not a new system. This is the greatest contribution of architecture to compliance.

**Example.** The retailer hires in nine countries, among them Switzerland and, for a small purchasing office, the United States. Its first idea was a separate selection process for each country. The comparison showed that the seven elements covered about four fifths of the requirements. The additions concerned the text of the notice, retention periods and, for candidates in New York City, a bias audit. The retailer decided that ranking would not be used there at all. For eleven applications a year, the audit would have cost more than reading them.

> [!WARNING]
>
> ### Common Pitfall
>
> The world map of regulation. A consultant’s poster shows 60 countries in five colours. It hangs in the corridor, and no use has been connected with it. Begin with your own uses and the countries of the people affected. The list usually becomes short.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the standard for uses in several countries.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Strictest rule everywhere | Uniform system, few countries | Simple and trustworthy; sometimes more than necessary |
> | Common core with local additions | Several countries, platform can vary | Efficient; requires careful maintenance |
> | Separate solution per country | Very different laws or languages | Exact fit; expensive and hard to supervise |

<a id="sec-regulatory-applicability-matrix"></a>

## 11.6 Worked Example — A Regulatory Applicability Matrix

**Context and constraints.** The retailer’s legal department had written 19 opinions on AI in one year. Each was correct, and the average length was 14 pages. Teams still asked the same question: what do we have to do? The governance board requested one overview for all 47 uses that a product manager could understand. It had to be ready before the budget round, in ten weeks. The legal department could contribute 25 days.

**Alternatives considered.** The team compared three forms.

<a id="tbl-11-6"></a>



Table 11.6: Options considered for tracking regulatory applicability

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Legal opinion per use | Precise | Rejected: slow, outdated after each change |
| Purchased compliance tool | Prepared content | Rejected for now: roles and purposes had to be known first |
| Matrix from register facts to controls | Reusable, understandable | Chosen, kept in the register |



**Outcome.** The matrix works in two steps. In the first, four facts are recorded for each use: country of the affected people, role, tier and groups of affected people. Two entries of the register complete them: the data categories, and whether the use talks to people or generates content. In the second, rules connect combinations of facts with duties, dates and controls. The legal department maintains the rules, and the owners maintain the facts. Three rules show the form.

<a id="tbl-11-7"></a>



Table 11.7: Three rules of the applicability matrix

| If | Then | From | Control |
|:---|:---|:---|:---|
| Provider, talks to people | Inform them about AI (Article 50) | 2 August 2026 | Notice at the start |
| Deployer, high-risk | Keep logs for at least six months (Article 26) | 2 December 2027 | Log interface, retention rule |
| Personal data, high risk likely | Data protection impact assessment (Article 35 GDPR) | Now | Common assessment file |



The extract shows the result for four uses.

<a id="tbl-11-8"></a>



Table 11.8: Applicability matrix: result for four uses

| Use | Role | Main duties | Earliest date | Control |
|:---|:---|:---|:---|:---|
| Candidate ranking | Deployer, high-risk | Information, supervision, logs; GDPR; equal treatment | Partly now, high-risk duties 2 December 2027 | Notice, trained recruiter, yearly fairness test |
| Order assistant | Provider and deployer | Notice of AI; consumer law; GDPR | Now | Notice at start, answers from policy, hand-over |
| Product texts | Provider and deployer | Consumer law; copyright; marking of generated text unless an exception applies (Article 50) | Now; marking 2 December 2026 | List of claims, editor, check of marking |
| Demand forecast | Own system, minimal | Literacy | Now | Training of planners |



The rules contained 38 duties from eleven laws. They led to only 21 different controls, because many duties require the same thing. Fourteen controls already existed. <a href="#fig-11-6">Figure 11.6</a> shows that owners keep four facts and legal keeps the rules, so duties, dates and controls follow from the register without a new analysis for each use.



<a id="fig-11-6"></a>

![From four facts in the register to duties, dates and controls](../../assets/diagrams/rendered/ch11-retailer-matrix.png)

*Figure 11.6: From four facts in the register to duties, dates and controls*



**Costs and measures.** The first version took 61 days in total, 27 of them in the legal department. For a new use, the time from question to list of duties fell from 18 working days to two for the elevated tier. The number of new opinions fell from 19 to six a year. These six concerned truly difficult questions. When Regulation (EU) 2026/1744 was published, the legal department changed nine rules in one afternoon. The register then showed that 23 uses were affected by the changes.

**Failure scenario.** The matrix was designed for changes in the law and for changes made by the retailer. It did not cover the third kind. In November, the supplier of the call summaries delivered an update with a new column in the report: “agent mood”, from one to five. It was active by default. The team leaders saw it on Monday, and in the following week one of them used it in a conversation with an employee. The employee asked the works council what this number was.

Inferring the emotions of employees at work from their voice is a prohibited practice under Article 5, apart from narrow medical and safety exceptions. The use had been recorded in the matrix as “deployer, elevated, no high-risk duties”, and that had been correct until Sunday. The accountable executive had the function switched off within three hours of the call. It had been active for nine days. The data were deleted after the legal department had secured the evidence. The retailer informed the 230 agents, and the team leader apologized.

Two rules changed. Supplier contracts now require new AI functions to be inactive on delivery. The four facts are confirmed again at every supplier update that affects outputs, and not only once a year. The matrix received a fifth question, the simplest of all: what new information about people does the system produce?

> [!NOTE]
>
> ### Review Checklist — The AI Regulatory Landscape
>
> - □ Country, role, tier and affected groups are recorded for every use.
> - □ All dates reflect the <span data-source="eu-regulation-2024-1689">AI Act</span> as amended in 2026.
> - □ Prohibited practices are part of procurement and of the review of supplier updates.
> - □ Changes that could turn the enterprise into a provider are examined in advance.
> - □ Logs, supervision and information for affected people have a technical or organizational solution.
> - □ Personal data in logs, evaluation sets and outputs have been examined.
> - □ Human confirmation of decisions has a real effect.
> - □ Consumer, employment, liability and sector rules are part of the analysis.
> - □ A common core serves all countries, and local additions are documented.
> - □ A named person watches changes in the law and updates the rules.

<a id="sec_11_7"></a>

## 11.7 Chapter Review

<a id="sec_11_7_1"></a>

### 11.7.1 Key Takeaways

- The <span data-source="eu-regulation-2024-1689">AI Act</span> regulates purposes, so a register of uses is the basis of every legal analysis.
- The 2026 amendments postponed high-risk duties to December 2027 and August 2028; prohibitions and transparency duties already apply.
- Duties depend on the role, and new branding, substantial modification or a new purpose can change it.
- Data protection law affects more uses than the AI Act, especially through logs and test data.
- Contract, consumer, employment and product liability law apply even if they never mention AI.
- Seven common elements cover most requirements worldwide and outlast changes in single laws.
- Supplier updates can change the legal position of a use overnight.

<a id="sec_11_7_2"></a>

### 11.7.2 Review Questions

1.  Why does the AI Act classify purposes and not technologies, and what does this mean for the register (<a href="#sec-eu-ai-act-timeline">Section 11.1</a>)?
2.  Which three events can turn a deployer into the provider of a high-risk system (<a href="#sec-roles-value-chain">Section 11.2</a>)?
3.  When is a score itself an automated decision, and why does a nominal human check not help (<a href="#sec-data-protection-ai">Section 11.3</a>)?
4.  How can a company be liable for an AI system that complies with the AI Act (<a href="#sec-liability-consumer-sector">Section 11.4</a>)?
5.  Which kind of change did the retailer’s matrix not cover at first, and how was the gap closed (<a href="#sec-regulatory-applicability-matrix">Section 11.6</a>)?

<a id="sec_11_8"></a>

## 11.8 Further Reading

<!-- library:further-reading ch11 -->

- Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act), as amended by Regulation (EU) 2026/1744 (Digital Omnibus on AI).
- European Commission. *Draft Guidelines on the Classification of High-Risk AI Systems*. May 2026.
- European Commission. *The General-Purpose AI Code of Practice*. July 2025.
- Regulation (EU) 2016/679 (General Data Protection Regulation). 2016.
- European Data Protection Board. *Opinion 28/2024 on Certain Data Protection Aspects Related to the Processing of Personal Data in the Context of AI Models*. December 2024.
- Court of Justice of the European Union. *Case C-634/21, SCHUFA Holding (Scoring)*. Judgment of 7 December 2023.
- Court of Justice of the European Union. *Case C-203/22, Dun & Bradstreet Austria*. Judgment of 27 February 2025.
- Directive (EU) 2024/2853 on liability for defective products. 2024.
- Civil Resolution Tribunal of British Columbia. *Moffatt v. Air Canada*, 2024 BCCRT 149.
- Council of Europe. *Framework Convention on Artificial Intelligence and Human Rights, Democracy and the Rule of Law* (CETS No. 225). 2024.
- State of Colorado. *Senate Bill 26-189*, 2026, replacing *Senate Bill 24-205*.
- Republic of Korea. *Framework Act on the Development of Artificial Intelligence and the Creation of a Foundation for Trust* (AI Basic Act), in force since January 2026. English translation by the Korea Legislation Research Institute.
- Directive (EU) 2019/882 on the accessibility requirements for products and services (European Accessibility Act).
- Directive (EU) 2022/2555 on measures for a high common level of cybersecurity across the Union (NIS2).
- European Data Protection Board. *Guidelines 05/2020 on Consent under Regulation 2016/679*. 2020.
- Regulation (EU) 2022/2554 on digital operational resilience for the financial sector (DORA).
- Regulation (EU) 2024/2847 on horizontal cybersecurity requirements for products with digital elements (Cyber Resilience Act).
- Commission Implementing Regulation (EU) 2026/2487 of 10 November 2026 on AI regulatory sandboxes under Regulation (EU) 2024/1689.

<!-- /library -->

- Section 11.3 in the data trilogy: *Data Governance Handbook*, [Section 19.5, AI Regulation and Data Requirements](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch19-governing-data-for-ai.md#sec-ai-regulation-and-data) and [Section 20.1, Data Protection Law](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch20-the-regulatory-landscape-for-data.md#sec-data-protection-law).

---

← [10. The AI Management System](ch10-ai-management-system.md) · [Contents](../../README.md) · [12. AI Inventory, Classification and Risk Tiering](ch12-ai-inventory-and-risk-tiering.md) →
