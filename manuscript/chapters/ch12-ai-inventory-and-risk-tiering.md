← [11. The AI Regulatory Landscape](ch11-ai-regulatory-landscape.md) · [Contents](../../README.md) · [13. AI Risk and Impact Assessment](ch13-ai-risk-and-impact-assessment.md) →

<a id="sec-ai-inventory-risk-tiering"></a>

# 12. AI Inventory, Classification and Risk Tiering

An enterprise cannot protect people from systems that it does not know, and it cannot give every system the same attention. The inventory solves the first problem and the tiers solve the second. Both look like administration, and both fail for the same reason: they are completed once, praised and forgotten. This chapter treats them as instruments that are used every day. It defines what an inventory must record and how to find unreported AI. It separates two classifications, one that the law prescribes and one that the enterprise chooses for itself. It then shows how to keep both current when suppliers, models and purposes change. The final example follows the classification of the retailer’s 47 AI uses, including the cases on which experienced people disagreed.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Several lists of AI systems exist, and they contradict each other.
> - AI features appear in purchased products without anybody having decided on them.
> - Every AI project receives the same questionnaire, regardless of its risk.
> - Two reviewers assign different tiers to the same system.
> - The inventory was complete a year ago, and nobody trusts it today.

> [!TIP]
>
> ### Key Takeaway
>
> Register uses, not products, and record only what somebody needs for a decision. Search actively, because embedded and private AI does not report itself. Let a few clear questions determine the tier, and connect the tier with controls. Update the inventory through events in daily work and not through a yearly campaign.

<a id="sec-what-inventory-records"></a>

## 12.1 What the Inventory Records

An inventory with 80 fields is empty in 60 of them. This section describes the few facts that support decisions, their structure and their connection with other registers.

At system level, the *AI Systems Architecture Handbook* covers the model card, the system card and the list of parts in [Section 22.2](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch22-system-governance-and-evidence.md#sec-model-system-cards). <a href="#fig-12-1">Figure 12.1</a> shows that the registered use is the centre that links purpose, people, products, models and data, and connects to the other registers of the enterprise.



<a id="fig-12-1"></a>

![One use connects a purpose with people, systems, models and data](../../assets/diagrams/rendered/ch12-use-record.png)

*Figure 12.1: One use connects a purpose with people, systems, models and data*



<a id="sec_12_1_1"></a>

### 12.1.1 The Use as the Entry

**Definition.** A registered use is one AI function that serves one purpose for one group of users, with one owner.

**Purpose.** It gives risk, value and responsibility a common unit.

**What it includes.** A name that a colleague understands. The purpose in one sentence. The product in which it runs, which may contain several uses. The boundary: a second purpose, another group of affected people or a higher level of authority creates a new use. <a href="ch01-enterprise-ai-foundations.md#sec-enterprise-ai-foundations">Chapter 1</a> explained the reasons for this choice. Models, agents and data sets are separate records that are linked with the use.

**Why it is needed.** Products are easy to count, and they mix harmless functions with sensitive ones. A human resources suite can contain a spelling aid and a ranking of applicants. If the product is the entry, its tier is determined by the function that somebody happened to think of.

<a id="sec_12_1_2"></a>

### 12.1.2 The Minimum Record

**Definition.** The minimum record contains the facts that every use needs, whatever its tier.

**Purpose.** It keeps registration so short that people do it.

**What it includes.** The table shows nine facts and the decision that each supports. A field without a decision is removed. Minimal uses need no more than these. The upper tiers add assessments, evaluation results and approvals, which are linked and not copied.

<a id="tbl-12-1"></a>



Table 12.1: The minimum record of an AI use

| Field                      | Supports the question                        |
|:---------------------------|:---------------------------------------------|
| Name, purpose              | What is it for?                              |
| Owner, deputy              | Who answers?                                 |
| Product, supplier          | Where does it come from?                     |
| Role of the enterprise     | Which legal duties apply?                    |
| Affected people, countries | Whom could it harm, and which law applies?   |
| Data categories            | Is personal or confidential data involved?   |
| Level of authority         | What may it do alone?                        |
| Tier, date                 | Which controls are required, and since when? |
| Status                     | Is it in test, in operation or retired?      |



**Why it is needed.** Every additional field costs time in every entry and in every update. Unused fields are filled with guesses, and guesses reduce trust in the other fields. An inventory with nine reliable facts is better than one with 80 uncertain ones.

<a id="sec_12_1_3"></a>

### 12.1.3 Models, Agents and Dependencies

**Definition.** Dependency records describe the technical components on which uses rely.

**Purpose.** They answer the question of which uses are affected when a component changes or fails.

**What it includes.** Models with version, provider, location and end of support. Prompts and knowledge sources with their owners. Agents with their identity, tools, limits and the person who approves consequential actions. Links between uses and components, supplied automatically by the platform if possible. Uses that depend on the results of other uses. Physical systems, such as robots and vision-guided machines in warehouses and shops, with the safety function that stops them and the machinery rules that apply (*AI Systems Architecture Handbook*, [Section 3.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch03-solution-patterns-and-selection.md#sec-catalogue-of-patterns)).

**Why it is needed.** A model supplier announces that a version will be switched off in 90 days. With dependency records, the list of affected uses takes a minute. Without them, an e-mail goes to all departments, and those who do not answer are discovered on the last day.

<a id="sec_12_1_4"></a>

### 12.1.4 Connection with Other Registers

**Definition.** Register connections link the AI inventory with the registers for applications, data processing, suppliers, risks and services.

**Purpose.** They avoid duplicate maintenance and contradictions.

**What it includes.** The application portfolio as the source for products and owners. The record of processing activities under data protection law. The supplier register. The risk register for risks above the threshold. The configuration database for technical components. A rule for each fact: which register is the source, and which ones only display it. The application portfolio is described in [Section 11.1 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch11-application-portfolio-management.md#sec-application-inventory). Under <span data-source="iso-iec-42001">ISO/IEC 42001</span>, the same entries show the scope of the management system (clause 4.3) and document the resources of each AI system (Annex A.4), so the certification audit reads the register and needs no separate list (<a href="ch10-ai-management-system.md#sec-ai-management-system">Chapter 10</a>).

**Why it is needed.** Five registers with five names for the same system produce five truths. The owner updates one of them. In an incident, somebody then calls a person who left the company in spring. It is better to have a small inventory with good links than a large one that repeats everything.

<a id="sec_12_1_5"></a>

### 12.1.5 Who May See What

**Definition.** Visibility rules define which parts of the inventory are open to employees, representatives, auditors and the public.

**Purpose.** They use the inventory to create trust while protecting sensitive details.

**What it includes.** An internal view for all employees: name, purpose, owner, tier. A complete view for governance functions. A view for employee representatives. If appropriate, a public list of uses that affect customers or citizens. Restricted details, such as security weaknesses. Some public bodies already publish registers of algorithms, and enterprises can learn from their simple language.

**Why it is needed.** An open list prevents duplicates, since people look before they buy. It also corrects itself. Thousands of employees can read that a tool was “retired in March”. One of them will report that it is still running in their department.

**Example.** The first version of the retailer’s register had 41 fields. After six months, the architect examined how they were used. Nine fields had supported at least one decision. Eighteen had never been opened by anyone except the person who filled them. The register was reduced to the nine facts in the table and to links. The time for an update fell from 25 minutes to six. The share of entries that had been confirmed on time rose from 58% to 91% within two quarters.

> [!WARNING]
>
> ### Common Pitfall
>
> Buying a tool before knowing the questions. The governance platform offers 200 fields and a beautiful dashboard. After a year, it contains the 20 systems of the pilot project. Begin with a simple list and real decisions. Buy a tool when the list becomes too small for its users.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where the inventory lives.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Extension of the architecture repository | Repository is maintained and accepted | Links exist; interface must suit business owners |
> | Module of the risk or compliance system | Audits dominate | Strong evidence; weak technical links |
> | Special AI governance product | Many uses, several countries | Prepared functions; another system to integrate |

<a id="sec-discovering-embedded-shadow-ai"></a>

## 12.2 Discovering Embedded and Shadow AI

What is reported voluntarily is the part that causes least concern. The rest must be found. This section describes sources of discovery and the attitude that makes people cooperate. <a href="#fig-12-2">Figure 12.2</a> shows that no single source finds everything, and that the register keeps an estimate of what is still missing.



<a id="fig-12-2"></a>

![Five sources of discovery lead to one register](../../assets/diagrams/rendered/ch12-discovery.png)

*Figure 12.2: Five sources of discovery lead to one register*



<a id="sec_12_2_1"></a>

### 12.2.1 Four Ways Into the Enterprise

**Definition.** Entry routes are the ways in which AI reaches an enterprise.

**Purpose.** Knowledge of the routes shows where to search.

**What it includes.** The table describes four routes. The first receives the most attention, although it is seldom the largest. The second grows fastest, since nearly every software product is receiving AI functions.

<a id="tbl-12-2"></a>



Table 12.2: Four ways AI enters the enterprise and who notices it first

| Route | Example | Who notices it first |
|:---|:---|:---|
| Built or commissioned | Order assistant | Project portfolio |
| Embedded in a product | Ranking in the HR suite | Supplier notes, users |
| Chosen by employees | Private assistant, browser extension | Network, colleagues |
| Received from partners | Texts, scores or images from others | Often nobody |



**Why it is needed.** Discovery that asks the IT department finds the first route. The fourth is almost always forgotten. A credit agency’s score, an agency’s image and a supplier’s forecast may all have been created by AI. Their quality and origin affect the enterprise’s own decisions.

<a id="sec_12_2_2"></a>

### 12.2.2 Technical Discovery

**Definition.** Technical discovery finds AI use through data that systems already collect.

**Purpose.** It supplements memory and willingness with observation.

**What it includes.** Connections to known AI services in network and identity data. Expenses for AI services on company cards. API keys in code and configuration. Browser extensions on managed devices. Cloud accounts with AI services. Results show services, and purposes have to be clarified in a conversation. Data protection and employee representation limit what may be evaluated. Totals per department are usually sufficient.

**Why it is needed.** Employees sometimes do not know that a product uses AI. Network data know neither intentions nor purposes, and yet they show that 300 people use an unapproved service. This is not a disciplinary matter. It is an unfulfilled need with 300 witnesses.

<a id="sec_12_2_3"></a>

### 12.2.3 Procurement and Supplier Notes

**Definition.** Supplier discovery finds AI functions in products before purchase and after each update.

**Purpose.** It covers the route by which most systems now arrive.

**What it includes.** A question in every procurement: does the product contain AI, or is it planned? A contract clause that requires notice and inactive delivery of new AI functions. A quarterly review of release notes for the most important products. Access to administration settings, where functions can be switched off. A decision for each new function: accept, test, switch off. The service owner makes it.

**Why it is needed.** The supplier’s product manager wants a high rate of use and activates the function by default. In the notes, it is described as an “improved experience”. Without a review, a decision has been taken by someone who does not know the enterprise, its employees or its works agreement.

<a id="sec_12_2_4"></a>

### 12.2.4 Conversations and Amnesty

**Definition.** An amnesty is a limited period in which employees can report unapproved AI use without consequences.

**Purpose.** It obtains information that no technical source can deliver.

**What it includes.** A clear promise from the management, agreed with human resources and employee representatives. Three questions: what do you use, for what purpose, with which data? A quick answer to each report: continue, change to an approved tool or stop, with a reason. An approved alternative on the first day. Publication of the results in totals. Open interviews in departments with much text or data work.

**Why it is needed.** Those who fear a warning will keep silent and continue. The survey then reports no private tools at all, and everybody is satisfied. A reported private use, by contrast, contains three valuable pieces of information: a real task, a motivated employee and a risk that can be ended.

<a id="sec_12_2_5"></a>

### 12.2.5 Estimating What Is Missing

**Definition.** An estimate of completeness describes how many uses are probably still unknown.

**Purpose.** It prevents the register from being regarded as complete because it is long.

**What it includes.** Comparison of independent sources. If two sources overlap strongly, little is missing. If they hardly overlap, much is missing. Samples: one department is examined thoroughly and compared with the register. The number of uses found outside the process per quarter. A statement with the report, such as “we expect three to six unknown uses”. An explanation of the areas that have not been examined.

**Why it is needed.** “We have 47 AI uses” sounds like a fact, and it is the result of a search. The governing body should know how thorough the search was. An honest estimate also protects the team when the forty-eighth system appears on a Monday morning.

**Example.** The retailer compared its sources after the first search. The method it used is called capture–recapture, and it needs two sources that can both find any use of the kind being counted, so each route was estimated separately. The supplier review sees every contract and had found all 19 embedded uses, so there was nothing to estimate there. For private tools the survey and the network records were compared: each named six, and four appeared in both. Six times six divided by four gives about nine, and nine private tools were known, so few were probably missing. A closer examination of two departments still found one more use: an image tool of a marketing agency, paid for through its invoices. It belonged to a fourth route, results received from partners, that none of the sources covered, and it was entered after the first count had been closed at 47. The board now receives a number, a range and the list of routes that have not been examined.

> [!WARNING]
>
> ### Common Pitfall
>
> Discovery as an investigation. The security team presents a list of names with private AI use to department heads. The next survey is empty, and use moves to private phones. Report totals, offer an alternative and thank the people who tell you.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the main method of discovery.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Self-reporting with amnesty | High trust, office work | Purposes are known; depends on honesty |
> | Technical detection | Managed devices and networks | Broad and repeatable; shows services, not purposes |
> | Supplier and contract review | Many standard products | Finds embedded AI; needs repetition with each update |

<a id="sec-classifying-ai-act"></a>

## 12.3 Classifying Systems Under the AI Act

Legal classification answers a question that the enterprise cannot decide for itself. It needs a repeatable procedure and a written reason. This section describes one in four steps, based on the law as explained in <a href="ch11-ai-regulatory-landscape.md#sec-ai-regulatory-landscape">Chapter 11</a>. <a href="#fig-12-3">Figure 12.3</a> shows that the first two questions can end the classification, while the fourth question, on the duty to inform, is asked for every use.



<a id="fig-12-3"></a>

![Four questions lead to the legal class of a use](../../assets/diagrams/rendered/ch12-legal-class.png)

*Figure 12.3: Four questions lead to the legal class of a use*



<a id="sec_12_3_1"></a>

### 12.3.1 Is It an AI System?

**Definition.** The first question examines whether the system falls under the definition in Article 3 of the <span data-source="eu-regulation-2024-1689">AI Act</span>.

**Purpose.** It separates AI from ordinary software without long debates.

**What it includes.** The decisive characteristic is inference. The system derives from inputs how to generate outputs such as predictions, content, recommendations or decisions. Rules written entirely by people normally fall outside. Machine learning and generative models normally fall inside. In doubtful cases, treat the system as AI if it affects people, and record the doubt. The reason should be one or two sentences long.

**Why it is needed.** Teams have an interest in describing a system as “only statistics”. For a harmless forecast, the difference is unimportant. For a system that ranks people, the debate about definitions should not take longer than examining its effects. Those affected do not ask which method was used.

<a id="sec_12_3_2"></a>

### 12.3.2 Is the Practice Prohibited?

**Definition.** The second question compares purpose and effect with the prohibitions in Article 5.

**Purpose.** It stops uses that no control can make acceptable.

**What it includes.** A short list of indicators in plain language: emotions of employees or pupils, exploitation of weakness, manipulation, social scoring, certain biometric uses. The question applies to functions within products too. If an indicator is present, the use stops and the legal department examines it. The enterprise’s own red lines are checked in the same step (<a href="ch02-ai-strategy-and-ambition.md#sec-ai-strategy-and-ambition">Chapter 2</a>).

**Why it is needed.** The question takes one minute, and the answer is almost always no. The rare yes concerns the most severe class of violations. It should be asked at the beginning, before money has been spent and before a team has become attached to its idea.

<a id="sec_12_3_3"></a>

### 12.3.3 Is the Use High-Risk?

**Definition.** The third question examines whether the use is a safety component of a regulated product or serves a purpose in Annex III.

**Purpose.** It identifies uses with extensive duties for providers and deployers.

**What it includes.** A comparison of the purpose with the areas of Annex III, using examples from the enterprise. If there is a match, an examination of the exceptions in Article 6(3). Profiling of natural persons excludes them. The assessment of the provider, requested in writing. The role of the enterprise. A decision by the legal department, and not by the project team. Reference to the version of the guidelines that was used, since the Commission’s guidelines were still in draft at the time of writing (December 2026). The table shows typical pairs from retail.

<a id="tbl-12-3"></a>



Table 12.3: Retail uses checked against Annex III

| Use | In Annex III? | Reason |
|:---|:---|:---|
| Ranking of applicants | Yes, point 4 | Selection of people; profiling excludes the exception |
| Shifts by individual punctuality | Yes, point 4 | Tasks allocated by personal behaviour |
| Hours per store from a forecast | No, with a review date | No data on individuals |
| Credit check for purchase on invoice | Yes, point 5 | Creditworthiness of a person |
| Detection of payment fraud | No | Point 5 excludes financial fraud detection |



**Why it is needed.** This step contains real difficulty, because words like “intended to be used for” leave room. Two mistakes are possible. An overcautious classification wastes effort, and a careless one denies people their protection. A written reason makes it possible to correct either when guidance changes.

<a id="sec_12_3_4"></a>

### 12.3.4 Which Transparency Duties Apply?

**Definition.** The fourth question determines whether people must be informed about AI or whether content must be marked.

**Purpose.** It covers duties that apply independently of the risk class.

**What it includes.** Does the system interact directly with people? Does it generate or manipulate text, images, sound or video? Does it recognize emotions or categorize people biometrically, where this is permitted at all? For each yes: who has the duty, the provider or the deployer, and how is it fulfilled? <a href="ch14-responsible-ai-policies-and-controls.md#sec-responsible-ai-controls">Chapter 14</a> describes the design of notices and marking.

**Why it is needed.** A product image generated for a campaign is not high-risk. It may still need marking. Teams that stop after the third question overlook this. The transparency duties have applied since August 2026, earlier than the high-risk duties, so mistakes here are already visible to the public.

<a id="sec_12_3_5"></a>

### 12.3.5 The Classification Record

**Definition.** The classification record contains the answers, the reasons, the sources and the person responsible for the legal classification.

**Purpose.** It makes the decision verifiable and repeatable.

**What it includes.** The answers to the four questions. The facts on which they are based, such as purpose and users. The legal text and guidelines, with date. Statements from the provider. The name of the decision-maker. Conditions under which the classification must be repeated. For exceptions from high risk, a complete argument. One page is enough for most uses, and a line is enough for minimal ones.

**Why it is needed.** Three years later, an authority asks why a system was not regarded as high-risk. “Our lawyer thought so” is a weak answer, particularly if the lawyer has moved on. A page with facts and reasons shows care, even if the authority reaches a different conclusion.

**Example.** The supplier of the retailer’s workforce suite declared its shift allocation “not high-risk”, because it only prepared a plan. The retailer requested the reasons in writing and received half a page. The feature used punctuality and sales figures of individual employees. This is an evaluation of personal behaviour, and it is profiling. The legal department did not accept the exception and classified the use as high-risk. The supplier followed five months later for all its customers.

> [!WARNING]
>
> ### Common Pitfall
>
> Classifying the technology. “It is only a language model” or “it is a neural network, so it is high-risk” are both wrong reasoning. The class follows from the intended purpose and the context. Write the purpose first, in the words of the business, and hide the technology until the end.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide who performs the legal classification.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Legal department for every use | Few uses, sensitive industry | Uniform; becomes a bottleneck |
> | Trained domain leads, legal for doubtful cases | Many uses | Fast; requires calibration and samples |
> | Supplier’s classification adopted | Never as the only basis | Convenient; the interest of the supplier is obvious |

<a id="sec-enterprise-risk-tiers"></a>

## 12.4 Enterprise Risk Tiers

The legal class is necessary and not sufficient. A system that can bankrupt the enterprise may be legally harmless. This section describes tiers that reflect the enterprise’s own view of risk and determine how much governance a use receives. <a href="#fig-12-4">Figure 12.4</a> shows that the legal class is only the floor, that the highest of six answers sets the tier, and that any lower tier needs the second line’s approval.



<a id="fig-12-4"></a>

![The highest answer decides the tier, and the tier decides the controls](../../assets/diagrams/rendered/ch12-tiering.png)

*Figure 12.4: The highest answer decides the tier, and the tier decides the controls*



<a id="sec_12_4_1"></a>

### 12.4.1 Why Tiers in Addition to the Law

**Definition.** Enterprise tiers are the enterprise’s own classes of AI risk, which include legal risk and go beyond it.

**Purpose.** They direct attention and resources to the uses that matter.

**What it includes.** Four tiers: prohibited, high-risk, elevated and minimal. The legal class sets a floor. A use that is high-risk by law can never be lower in the enterprise. The enterprise can place other uses higher, for example because of money, safety, reputation or dependence. Names should differ clearly from legal terms if they mean something else, or the relation must be explained.

**Why it is needed.** A purchasing agent that orders goods worth 200,000 euros a day affects no fundamental right. An error can still be expensive. An assistant that answers allergy questions is not listed in Annex III. An enterprise that uses only the legal classes gives both the same attention as a spelling aid.

<a id="sec_12_4_2"></a>

### 12.4.2 Dimensions of the Decision

**Definition.** Risk dimensions are the characteristics of a use that determine its tier.

**Purpose.** They replace impressions with comparable questions.

**What it includes.** Six dimensions, each with thresholds for the two upper tiers. A use below all of them is minimal. The OECD Framework for the Classification of AI Systems of 2022 offers a wider set. It is ordered by people and planet, economic context, data and input, model, and task and output. It is a good source for the enterprise’s own selection.

<a id="tbl-12-4"></a>



Table 12.4: Dimensions of the tiering decision

| Dimension | Question | Elevated if | High-risk if |
|:---|:---|:---|:---|
| People | Who is affected, and how strongly? | An error costs customers or employees effort or money | Access to work, income, health or essential services depends on it |
| Authority | What may the system do alone? | It acts or recommends to outsiders | Serious effects occur before a person can intervene |
| Data | Which data does it process? | Customer or personnel records, trade secrets | Special categories, or profiles used to judge people |
| Reversibility | Can an error be undone? | Only with effort or after days | Not for the affected person |
| Scale | How many cases per day? | More than people can check | Never alone; it strengthens other answers |
| Dependence | What happens if it fails? | A service is interrupted | Safety is endangered |



**Why it is needed.** Without dimensions, the tier depends on who is sitting at the table. A sceptic sees danger, and an enthusiast sees a tool. Six questions do not remove judgement. They ensure that everybody is judging the same thing.

<a id="sec_12_4_3"></a>

### 12.4.3 Rules Instead of Points

**Definition.** A tiering rule derives the tier from the answers, preferably through the highest individual answer and not through a sum.

**Purpose.** It avoids serious risks disappearing behind harmless answers.

**What it includes.** The rule “the highest answer decides”. A few combinations that raise the tier, for example high authority together with low reversibility. The right to raise a tier with a reason. A lower tier than the rule only with approval from the second line. No points and no weights. A test of the rule with ten known cases before it is introduced.

**Why it is needed.** Point systems look objective and invite optimization. A use with five harmless answers and one catastrophic answer receives an average that is acceptable. Teams also learn quickly which answer saves three points. With the highest answer as the rule, there is nothing to calculate and little to discuss.

<a id="sec_12_4_4"></a>

### 12.4.4 Tiers Determine Controls

**Definition.** The control profile is the set of requirements that applies automatically to a tier.

**Purpose.** It gives the tier a practical meaning.

**What it includes.** The table shows a summary, and <a href="ch14-responsible-ai-policies-and-controls.md#sec-responsible-ai-controls">Chapter 14</a> the complete set. Additional controls follow from the individual risk assessment. For the minimal tier, the effort must be so low that nobody has a reason to avoid it. Nine short facts and one confirmation are enough.

<a id="tbl-12-5"></a>



Table 12.5: Controls required by each risk tier

| Subject | Minimal | Elevated | High-risk |
|:---|:---|:---|:---|
| Assessment | Tier questions | Short risk assessment | Full risk and impact assessment |
| Evaluation | Owner checks samples | Test set, thresholds | Independent test, groups compared |
| Supervision | General | Defined and measured | Trained people with authority |
| Release | Owner | Owner with specialists | Board |
| Re-evaluation | Yearly | Half-yearly and on change | Quarterly and on change |



**Why it is needed.** A tier without consequences is a label. A tier with too many consequences is avoided. The table makes the relation visible to teams from the beginning. They sometimes change the design in order to need fewer controls, for example by reducing authority. That is a good result.

<a id="sec_12_4_5"></a>

### 12.4.5 Agreement Between Reviewers

**Definition.** Reviewer agreement measures how often different people assign the same tier to the same use.

**Purpose.** It shows whether the rule is clear enough to be applied by many people.

**What it includes.** A calibration round with 15 to 20 real cases that several people classify independently. Comparison and discussion of differences. Improvement of the question and not only of the answer. Repetition every year and when new reviewers join. An acceptable level, for example 85% exact agreement and no difference of two tiers. A collection of examples for typical borderline cases.

**Why it is needed.** If agreement is low, tiers depend on the reviewer. Teams notice this and look for the friendly one. The measurement is cheap, and it often shows that a single word causes most differences. “Affected” is a frequent candidate.

**Example.** In the first calibration, five reviewers of the retailer classified 20 uses. Complete agreement existed in 11 cases. The differences came mainly from two questions. Some reviewers regarded only customers as “people”, and others included employees. Reversibility was interpreted as “technically possible” or as “possible for the affected person”. Both questions were rewritten with examples. In the second round, three months later, agreement reached 18 of 20.

> [!WARNING]
>
> ### Common Pitfall
>
> Tiering by the project’s hopes. The team chooses the tier in the application form, and the lowest one means the least work. Nobody lies, and everybody is optimistic. Let the team answer the facts and the rule determine the tier. A person who does not benefit from the project confirms the result.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the method for determining tiers.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Highest answer decides | Most enterprises | Simple, robust; sometimes too strict |
> | Weighted points | Many similar uses with statistics | Fine ranking; can be optimized and hides extremes |
> | Expert judgement | Few, unusual uses | Considers context; depends on people |

<a id="sec-keeping-inventory-current"></a>

## 12.5 Keeping the Inventory Current

An inventory loses value every day on which something changes and nothing is recorded. This section replaces the yearly campaign with events, automation and small checks. <a href="#fig-12-5">Figure 12.5</a> shows that the register is kept current by events in daily work and automation, and that samples find the differences that correct the process.



<a id="fig-12-5"></a>

![Events in daily work update the register, and samples verify it](../../assets/diagrams/rendered/ch12-current.png)

*Figure 12.5: Events in daily work update the register, and samples verify it*



<a id="sec_12_5_1"></a>

### 12.5.1 Events That Require an Update

**Definition.** Update events are changes after which an entry must be confirmed or a tier must be determined again.

**Purpose.** They link maintenance with the moment at which the knowledge is available.

**What it includes.** The table lists events and the process in which each becomes visible. The list should be short, and each event needs a responsible person.

<a id="tbl-12-6"></a>



Table 12.6: Events that require an update of the register

| Event | Visible in | Response |
|:---|:---|:---|
| New purpose or group of people | Product backlog, business request | New use or new tier |
| New model or version | Platform release | Evaluation, dependency update |
| New supplier function | Release notes | Decision: accept, test, switch off |
| More authority for the system | Change request | Tier questions again |
| Owner leaves | Human resources process | New owner within 10 days |
| Incident or complaint | Incident process | Review of tier and controls |



**Why it is needed.** Three months after a change, nobody remembers the details. On the day of the change, the update takes two minutes. If the release process requires the entry to be current, the inventory is maintained by people who have never heard of it.

<a id="sec_12_5_2"></a>

### 12.5.2 Automation

**Definition.** Automated maintenance obtains facts from the systems in which they arise.

**Purpose.** It relieves people of facts that machines know better.

**What it includes.** Models, versions, volume and cost from the gateway. Owners from the personnel directory. Evaluation results from the test environment. Status from deployment. Differences between register and reality as a daily list. A block for the use of approved models by unregistered uses, after a period of transition. People remain responsible for purpose, affected people and tier.

**Why it is needed.** Nobody enjoys copying version numbers. Mistakes in such fields damage the credibility of the whole register. When the gateway asks for a registered use with each request, the register is no longer a description of the operation. It becomes a condition for it.

<a id="sec_12_5_3"></a>

### 12.5.3 Confirmation by Owners

**Definition.** Owner confirmation is a regular statement by the owner that the entry is correct and the use is still needed.

**Purpose.** It reveals slow changes that no event has announced.

**What it includes.** Rhythm by tier: quarterly, half-yearly, yearly. Three questions: is the purpose the same, are the affected people the same, and is the use worth its cost? Current figures beside the questions. A reminder, then escalation, then suspension for the upper tiers. A simple way to report retirement.

**Why it is needed.** Uses rarely change through a decision. A forecast for goods is also used for staff planning, because it was available. No release and no contract indicated the change. Only the question “who uses the result now?” finds it, provided the owner takes a minute to think.

<a id="sec_12_5_4"></a>

### 12.5.4 Samples

**Definition.** Inventory samples compare a small number of entries with reality.

**Purpose.** They measure the reliability of the register.

**What it includes.** Ten entries per quarter, chosen at random, with emphasis on the upper tiers. A conversation with a user and not only with the owner. Comparison of purpose, data, authority and tier. In addition, the opposite direction: one department is examined for missing entries. Results as an error rate, and causes for corrections in the process.

**Why it is needed.** Owners confirm what they believe. Users know what happens. In one conversation, a user explains in passing that the results are also sent to the franchise partners. The sample costs two days per quarter and answers the first question of every auditor.

<a id="sec_12_5_5"></a>

### 12.5.5 Retired Uses

**Definition.** Retired uses are entries whose operation has ended and whose records are still kept.

**Purpose.** They preserve evidence and prevent forgotten remains.

**What it includes.** Date and reason of the end. Confirmation that access, interfaces, keys and data have been removed. Retention periods for logs and assessments. Information to users and affected people. Lessons for the portfolio. The entry stays visible with its status. Reactivation is treated as a new release.

**Why it is needed.** A system that has been switched off can still hold data, consume money and keep an access key. A complaint may also arrive two years after a decision. The enterprise must then be able to explain what the system did. Deleting the entry deletes the memory.

**Example.** The retailer connected its gateway with the register in the second year. On the first day, the list of differences contained 17 lines. Eleven were old test accounts. Four were uses with a new model version. Two were unknown: a developer had connected a private project, and a pilot that had been “ended” ten months earlier was still translating product texts for a partner. The pilot had cost 9,300 euros since then, and the invoices had been paid without a question.

> [!WARNING]
>
> ### Common Pitfall
>
> The yearly campaign. In November, 47 owners receive a spreadsheet. In December, 30 have answered, of whom 25 confirmed everything without reading it. In January, the register is declared complete. Connect updates with events, and use the campaign only to find out which events are missing.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how strictly the register is enforced.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Voluntary, with reminders | Early phase, few uses | Friendly; incomplete |
> | Condition for release and funding | Defined processes | Effective for new uses; old and embedded ones need search |
> | Technical block at the gateway | Common platform is established | Highest accuracy; needs a fast registration and an emergency route |

<a id="sec-classifying-forty-seven"></a>

## 12.6 Worked Example — Classifying Forty-Seven AI Uses

**Context and constraints.** <a href="ch01-enterprise-ai-foundations.md#sec-enterprise-ai-foundations">Chapter 1</a> reported how the retailer found 47 AI uses. Finding them was the smaller task. The governance board wanted every one to have a tier within eight weeks. Two AI risk specialists and three domain leads were available for one day a week. The descriptions came from five sources and varied between one line and 40 pages. Several departments expected that their systems would be “certainly minimal”.

**Alternatives considered.** The team discussed three procedures.

<a id="tbl-12-7"></a>



Table 12.7: Options considered for classifying the AI uses

| Option | Expected effort | Assessment |
|:---|:---|:---|
| Full assessment of all systems | 280 days | Rejected: far beyond the available time |
| Self-classification by owners | 15 days | Rejected: strong incentive for low tiers |
| Tier questions for all, second opinion where needed | 55 days | Chosen |



**Outcome.** The owners answered the facts: purpose, people, data, authority, reversibility, scale and dependence. The rule produced a proposal. Two reviewers confirmed it independently of each other. If they differed, a third person joined them. High-risk proposals went to the legal department.

<a id="tbl-12-8"></a>



Table 12.8: Steps of the classification and the effort each took

| Step                                     | Number of uses | Effort          |
|:-----------------------------------------|:---------------|:----------------|
| Clear result, both people agree, minimal | 21             | 20 minutes each |
| Clear result, elevated                   | 15             | 2 hours each    |
| Different opinions                       | 9              | Half a day each |
| Legal examination for high risk          | 2              | 4 days each     |



Of the nine disputed cases, three became minimal and six elevated. The final distribution was no prohibited system, two high-risk, 21 elevated and 24 minimal. The most instructive dispute concerned the fraud rules. The payment team regarded them as internal. A customer whose order is stopped sees this differently, so the use became elevated. The second dispute concerned the forecast for fresh food. The rule proposed elevated because a failure would interrupt fresh deliveries. The second line approved minimal, since it had no direct contact with people, planners confirmed every order and they could order by hand. <a href="#fig-12-6">Figure 12.6</a> shows that two reviewers classified 36 uses at once, while 11 needed a third opinion or a legal examination before the final tiers of 24, 21 and 2.



<a id="fig-12-6"></a>

![How 47 uses passed through the classification](../../assets/diagrams/rendered/ch12-retailer-funnel.png)

*Figure 12.6: How 47 uses passed through the classification*



**Costs and measures.** The classification took seven weeks and 52 days of work. The steps in the table account for about 17 of them. The rest went into descriptions, coordination and the time of the owners. The control profiles then showed the actual consequence. Only 23 uses needed more than the minimum, and 14 of them already fulfilled more than half of the requirements. The board received a plan with nine months for the gaps, beginning with the two high-risk uses. Six months later, a one-off sample of 12 entries, beyond the quarterly samples, found eleven tiers still correct.

**Failure scenario.** The twelfth was the forecast for fresh food. It predicted quantities per store and day, it was accurate and nobody had complained. In spring, the store operations team had discovered that the same numbers could be used to plan staff. If the forecast showed fewer deliveries, the store received fewer hours. The spreadsheet for this had been created by one regional office and copied by four others. Within four months, the forecast determined working hours in 96 stores.

The use was still registered as “ordering of fresh goods, no effect on people”. For employees with flexible contracts, it had become a system that influenced their income. The model itself had not changed by a single line. In weeks with bad weather, the forecast was systematically too low. In those weeks, employees lost hours that were in fact needed, and those who worked had to do more.

The planning of hours with the forecast was suspended, and it was examined as a separate use. The legal department compared it with the employment area of Annex III. The forecast used no data about individual employees and only proposed a total per store. The use was therefore recorded as elevated, with this reason and a review date after the final guidelines. It returned after three months with a lower limit for hours and with corrections by the store manager. The works council took part. The retailer added one question to the owner confirmation: who uses the result for something else? It also learned that a register of systems describes what was built. Risk arises from what people do with it.

> [!NOTE]
>
> ### Review Checklist — AI Inventory, Classification and Risk Tiering
>
> - □ Each entry describes one use with one purpose and one owner.
> - □ Every field of the register supports a decision that somebody takes.
> - □ Discovery combines technical, contractual and personal sources.
> - □ The report states how many uses are probably still unknown.
> - □ The legal class has a written reason and names the guidance that was used.
> - □ Enterprise tiers include risks that the law does not cover.
> - □ The highest answer decides the tier, and lower tiers need approval.
> - □ Reviewers have been calibrated with real cases.
> - □ Events in daily processes trigger updates, and samples verify them.
> - □ Owners are asked who else uses the result.

<a id="sec_12_7"></a>

## 12.7 Chapter Review

<a id="sec_12_7_1"></a>

### 12.7.1 Key Takeaways

- The inventory registers uses, with few fields that support decisions, and links to other registers.
- Embedded, private and received AI must be searched for actively and without threats.
- Legal classification follows four questions and requires a written reason.
- Enterprise tiers begin with the legal class and add money, safety, dependence and reputation.
- The highest answer is a better rule than a sum of points.
- Calibration shows whether a tier depends on the use or on the reviewer.
- Risk can change without any change in the system, because people find new purposes for its results.

<a id="sec_12_7_2"></a>

### 12.7.2 Review Questions

1.  Which fields belong in the minimum record, and how do you decide whether to add another (Section 12.1)?
2.  How can two sources of discovery help to estimate what is still missing (<a href="#sec-discovering-embedded-shadow-ai">Section 12.2</a>)?
3.  Why should the purpose be written before the technology is considered (<a href="#sec-classifying-ai-act">Section 12.3</a>)?
4.  What are the weaknesses of point systems for risk tiers (<a href="#sec-enterprise-risk-tiers">Section 12.4</a>)?
5.  How did the forecast for fresh food change its risk without a technical change, and which control would have noticed it (<a href="#sec-classifying-forty-seven">Section 12.6</a>)?

<a id="sec_12_8"></a>

## 12.8 Further Reading

<!-- library:further-reading ch12 -->

- Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act), as amended by Regulation (EU) 2026/1744 (Digital Omnibus on AI). Articles 3, 5, 6 and 50, and Annex III.
- European Commission. *Draft Guidelines on the Classification of High-Risk AI Systems*. May 2026.
- OECD. *OECD Framework for the Classification of AI Systems*. OECD Digital Economy Papers, No. 323,
  2022. 
- Federal Reserve, OCC and FDIC. *Revised Guidance on Model Risk Management* (SR 26-2). April 2026.
- Slattery, P. et al. *The AI Risk Repository: A Comprehensive Meta-Review, Database, and Taxonomy of Risks from Artificial Intelligence*. MIT, 2024.
- National Institute of Standards and Technology. *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*. NIST AI 100-1, 2023. The MAP function.
- CycloneDX. *Machine Learning Bill of Materials (ML-BOM)*. CycloneDX specification, version 1.5 and later.

<!-- /library -->

---

← [11. The AI Regulatory Landscape](ch11-ai-regulatory-landscape.md) · [Contents](../../README.md) · [13. AI Risk and Impact Assessment](ch13-ai-risk-and-impact-assessment.md) →
