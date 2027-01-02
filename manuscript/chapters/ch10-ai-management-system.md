← [9. AI Governance Operating Model](ch09-ai-governance-operating-model.md) · [Contents](../../README.md) · [11. The AI Regulatory Landscape](ch11-ai-regulatory-landscape.md) →

<a id="sec-ai-management-system"></a>

# 10. The AI Management System

Governance that depends on a few committed people ends when they change jobs. A management system makes it survive. It is an ordinary idea: decide what you want, assign the work, do it, look at the result and correct it. <span data-source="iso-iec-42001">ISO/IEC 42001</span> applies this idea to AI and offers a certificate at the end. The certificate attracts the attention, while the value lies in the routine behind it. This chapter shows how to build a system that people use, and not a folder for auditors. It separates two things that are often confused: a management system for an organization that uses AI, and the quality management system that European law requires from providers of high-risk systems. The final example extends the retailer’s certified information security system to AI, and describes how a correct certificate almost became a false statement.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Customers or partners ask whether the enterprise is certified for AI.
> - AI rules exist, but nobody checks whether they are followed or still useful.
> - An <span data-source="iso-iec-27001">ISO/IEC 27001</span> system exists, and AI is about to receive a second one beside it.
> - A supplier presents an AI certificate as proof of legal compliance.
> - The enterprise places high-risk AI systems on the market and needs a quality management system.

> [!TIP]
>
> ### Key Takeaway
>
> Build the management system for your own decisions and let certification follow. Extend the system that you already have. Choose controls from risks and explain every exclusion. A certificate covers its scope and nothing else, and it does not replace legal duties.

<a id="sec-iso-42001-practice"></a>

## 10.1 ISO/IEC 42001 in Practice

<span data-source="iso-iec-42001">ISO/IEC 42001:2023</span> was the first international standard for an AI management system that can be certified. Its structure is familiar to everyone who knows <span data-source="iso-iec-27001">ISO/IEC 27001</span> or ISO 9001. This section explains what it requires, what is special about AI and what a certificate says. <a href="#fig-10-1">Figure 10.1</a> shows the six stages of the standard as a loop, with the planning of risks and impacts on people as the stage that is specific to AI.



<a id="fig-10-1"></a>

![The management system as a cycle, with AI risk and impact at its centre](../../assets/diagrams/rendered/ch10-cycle.png)

*Figure 10.1: The management system as a cycle, with AI risk and impact at its centre*



<a id="sec_10_1_1"></a>

### 10.1.1 What a Management System Is

**Definition.** A management system is the set of connected policies, objectives, processes and responsibilities by which an organization directs a topic and improves it.

**Purpose.** It turns good intentions into regular activity that does not depend on individuals.

**What it includes.** Seven groups of requirements that all modern ISO management system standards share. The table translates them into questions for AI. The standard says what must be achieved. The organization decides how, in proportion to its size and its risks.

<a id="tbl-10-1"></a>



Table 10.1: Clauses of ISO/IEC 42001 and the question each asks about AI

| Clause | Subject | Question for AI |
|:---|:---|:---|
| 4 | Context | Which uses, roles and interested parties are concerned? |
| 5 | Leadership | Who has the mandate, and what is the policy? |
| 6 | Planning | Which risks and impacts exist, and which objectives follow? |
| 7 | Support | Do we have the people, knowledge and documents? |
| 8 | Operation | Do we do what we planned, for every use? |
| 9 | Performance evaluation | Does it work, according to measures and audits? |
| 10 | Improvement | What do we correct, and does the correction last? |



**Why it is needed.** Many enterprises are strong in clauses 5 and 6 and weak in 9 and 10. They have a policy and a risk list from the year of the project. A management system asks every year whether both are still true. With AI, the answer is usually no.

<a id="sec_10_1_2"></a>

### 10.1.2 What Is Special About AI

**Definition.** The special features of ISO/IEC 42001 are requirements that other management system standards do not contain in this form.

**Purpose.** They direct the system to the properties that make AI different.

**What it includes.** An assessment of impacts on individuals, groups and society, in addition to risks for the organization itself. A declaration of the organization’s role: provider, developer, user or several at once. Objectives for responsible development and use. Controls for data, for the life cycle and for information to affected people. Annex A lists 38 controls in nine groups, Annex B explains their implementation, and Annex C names possible objectives and sources of risk.

**Why it is needed.** An information security system asks what could happen to our information. An AI management system also asks what our system could do to other people. This change of perspective is the main reason why an existing certificate cannot simply be extended by one line.

<a id="sec_10_1_3"></a>

### 10.1.3 Conformity Without Certification

**Definition.** Conformity without certification means that an organization fulfils the standard and declares this itself, without an external certificate.

**Purpose.** It obtains the benefit of the routine without the cost of an audit programme.

**What it includes.** An honest gap analysis. Selected parts of the standard as a first step, such as policy, risk, impact and incidents. Internal audits by people from other departments. A decision on certification after one complete cycle. A clear description to others: “aligned with” and not “certified”. The NIST AI Risk Management Framework can serve as a similar basis for organizations that prefer a voluntary framework without certification.

**Why it is needed.** Certification is worthwhile if customers, partners or authorities value it. If nobody asks, the money is better spent on evaluation. The routine is worthwhile in both cases. Enterprises that aim at the certificate first often optimize the documents, and they notice after the audit that nothing has changed in practice.

<a id="sec_10_1_4"></a>

### 10.1.4 What a Certificate Says

**Definition.** A certificate confirms that an accredited body has examined the management system within a stated scope and found it to conform to the standard.

**Purpose.** It creates trust between organizations that cannot examine each other.

**What it includes.** The scope, which is the most important line and the one that people read least. The initial audit in two stages, surveillance audits in the following years and recertification after three years. The statement of applicability with the selected controls. <span data-source="iso-iec-42006">ISO/IEC 42006:2025</span> sets requirements for the bodies that audit and certify AI management systems, including their competence. A certificate does not state that a specific system is accurate, fair or lawful.

**Why it is needed.** Buyers collect certificates because they are easy to compare. A supplier may have certified its internal use of a writing assistant and offer a medical product. The certificate is genuine, and it answers a question that nobody asked. Always read the scope.

<a id="sec_10_1_5"></a>

### 10.1.5 Relation to Other Standards

**Definition.** Related standards supply methods and details that the management system refers to without repeating them.

**Purpose.** They help an organization to fill the requirements with proven content.

**What it includes.** The table lists the most useful ones. None of them is necessary for certification. <span data-source="iso-iec-5338">ISO/IEC 5338:2023</span> deserves attention, because it sorts life cycle processes into three kinds. Some remain the same for AI, some must be adapted and some are new.

<a id="tbl-10-2"></a>



Table 10.2: Related standards and the chapters that use them

| Standard | Contribution | Chapter |
|:---|:---|:---|
| ISO/IEC 38507:2022 | Duties of the governing body | <a href="ch09-ai-governance-operating-model.md#sec-ai-governance-operating-model">9</a> |
| ISO/IEC 23894:2023 | Risk management for AI | <a href="ch13-ai-risk-and-impact-assessment.md#sec-ai-risk-impact-assessment">13</a> |
| ISO/IEC 42005:2025 | Impact assessment | <a href="ch13-ai-risk-and-impact-assessment.md#sec-ai-risk-impact-assessment">13</a> |
| ISO/IEC 5338:2023 | Life cycle processes | <a href="ch20-architecture-governance-for-ai.md#sec-architecture-governance-ai">20</a> |
| ISO/IEC 42006:2025 | Requirements for certification bodies | <a href="ch21-assurance-audit-and-certification.md#sec-assurance-audit-certification">21</a> |



**Why it is needed.** The number of AI standards grows faster than anyone can read them. A management system needs one main standard and a few methods. Teams should receive the resulting working instructions. They should not receive a reading list.

**Example.** The retailer checked its first year of AI governance against the standard. Policy, tiers and inventory were in place. Two clauses were nearly empty. No internal audit had been planned, and corrections were not followed up. Of eleven measures agreed after incidents, four had been completed. The others had been forgotten without a decision. The gap analysis took nine days. Its result was not a list of missing documents but a calendar with six recurring dates. Open measures are checked monthly, and register entries are sampled quarterly. The management review takes place half-yearly. Internal audit, calibration of the tiers and review of the policy follow once a year.

> [!WARNING]
>
> ### Common Pitfall
>
> The purchased system. A consultant supplies 60 templates with the enterprise’s logo. The audit is passed, and employees never see the documents. A year later, the surveillance audit finds that no process has been carried out as described. Write only what is done, and do what is written.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how far to go with ISO/IEC 42001.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Use as a guide | Early stage, nobody requires proof | Low cost; discipline must come from inside |
> | Conform and declare | Partners ask questions, no formal requirement | Routine is complete; statement has limited weight |
> | Certify | Customers or tenders require it | External pressure and trust; yearly audit cost |

<a id="sec-scope-policy-objectives"></a>

## 10.2 Scope, Policy and Objectives

Three short documents determine whether the management system will be useful: the scope, the policy and the objectives. This section shows how to write them so that they guide decisions. <a href="#fig-10-2">Figure 10.2</a> shows that the scope is drawn from the register of uses, and that every exclusion from it needs a reason.



<a id="fig-10-2"></a>

![From context to scope, policy and measurable objectives](../../assets/diagrams/rendered/ch10-scope.png)

*Figure 10.2: From context to scope, policy and measurable objectives*



<a id="sec_10_2_1"></a>

### 10.2.1 Choosing the Scope

**Definition.** The scope states which organizational units, activities, uses and roles the management system covers.

**Purpose.** It creates a boundary that is honest towards others and manageable inside.

**What it includes.** Business activities, locations and companies. The role of the organization: does it develop, provide or use AI? Interfaces to parts outside the scope and to suppliers. Reasons for what is excluded. A plan for extension. For a first cycle, a scope with real risks is more valuable than a harmless one. It should contain at least one use from the upper tiers.

**Why it is needed.** The scope tempts people to be clever. A narrow scope makes the audit easy, and the certificate still carries the name of the entire enterprise. Those who are misled first are the enterprise’s own managers. They believe that a topic has been dealt with, although it was explicitly left out.

<a id="sec_10_2_2"></a>

### 10.2.2 Interested Parties

**Definition.** Interested parties are people and organizations that affect the enterprise’s AI, are affected by it or believe that they are.

**Purpose.** It ensures that requirements come from outside as well as inside.

**What it includes.** Customers, applicants, employees and their representatives, suppliers, partners, authorities, owners. For each: what they expect, whether the expectation is a duty and how it is considered. People who are affected without using the system deserve their own line. The list is updated when a new use reaches a new group. It should be short enough to be discussed.

**Why it is needed.** The rejected applicant is not a user of the ranking system and does not appear in any requirement. Only a deliberate question brings this person into view. In practice, the best source is the complaints department, which knows expectations that no workshop has mentioned.

<a id="sec_10_2_3"></a>

### 10.2.3 The AI Policy

**Definition.** The AI policy is the binding statement of the management on how the enterprise will develop, buy and use AI.

**Purpose.** It connects principles with rules and gives employees a reference for daily decisions.

**What it includes.** Purpose and scope. The principles from the strategy, each with a consequence. Red lines. Duties of every employee, on half a page: register, use approved tools, protect data, check results, report problems. Roles and escalation. The relation to security, privacy and conduct policies. An owner and a review date. Details such as lists of tools belong in annexes that change more often. Policies as controls are treated in <a href="ch14-responsible-ai-policies-and-controls.md#sec-responsible-ai-controls">Chapter 14</a>.

**Why it is needed.** An employee wants to know at four in the afternoon whether a customer’s letter may be placed in an assistant. A policy about “human-centred innovation” does not help. Test every draft with ten such questions. If the answer cannot be found in two minutes, the draft is not finished.

<a id="sec_10_2_4"></a>

### 10.2.4 Measurable Objectives

**Definition.** AI objectives are results that the enterprise wants to achieve with its management system within a stated time.

**Purpose.** They give the system a direction and make improvement visible.

**What it includes.** Four to eight objectives, derived from policy and risks. A measure, a target, an owner, a date and a source of data for each. A mixture of trust and performance. The table shows examples from the retailer. Objectives of the management system differ from the value targets of individual uses, which the benefits owner pursues (<a href="ch04-ai-value-economics-and-funding.md#sec-ai-value-economics-funding">Chapter 4</a>).

<a id="tbl-10-3"></a>



Table 10.3: Measurable objectives of the AI management system

| Objective | Measure | Target |
|:---|:---|:---|
| We know all our uses | Uses found outside the register | Fewer than 3 a quarter |
| High-risk uses are assessed | Uses with a valid assessment | 100% |
| Behaviour is monitored | Upper-tier uses with current evaluation | 95% |
| We learn from incidents | Measures completed on time | 90% |
| People can judge results | Pass rate in literacy exercise | 75% |



**Why it is needed.** “Improve responsible AI” cannot fail and therefore cannot succeed. A target of three unregistered uses can fail. When it does, the enterprise learns something about its intake. That is precisely the information that a management system should produce.

<a id="sec_10_2_5"></a>

### 10.2.5 Documents That Are Used

**Definition.** Documented information comprises the instructions and records that the management system needs to work and to prove that it works.

**Purpose.** It supports people at work and produces evidence as a by-product.

**What it includes.** Two kinds: instructions, which say what to do, and records, which show what was done. As few instructions as possible, located where the work takes place. Records created by the tools themselves: decisions in the register, evaluation results, approvals, training. Version, owner and retention period. No separate evidence folder that somebody fills before the audit.

**Why it is needed.** Documentation is the most frequent complaint about management systems, and usually a justified one. The remedy is a question for each document: who would notice if it did not exist? If only the auditor would, look for a record that already exists and can prove the same thing.

**Example.** The first draft of the retailer’s AI policy had 14 pages. Ten employees received ten everyday questions and the draft. They answered 41% of the 100 questions correctly, and it took them seven minutes per question. The team wrote the rules for employees on one page and moved everything else into annexes. In the second test, 88% were correct in less than one minute each. The remaining errors concerned one point, the use of customer photographs, which was then rewritten.

> [!WARNING]
>
> ### Common Pitfall
>
> Objectives that measure the system’s own activity. The report shows 12 meetings, 34 documents and 5 training sessions. Everything is green. Nobody can say whether customers are better protected. For each objective, ask what would be different outside the governance team if it were achieved.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the scope for the first cycle.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One business process with its uses | Little experience, clear customer interest | Quick; certificate must not be overstated |
> | All uses in the upper tiers | A complete register exists | Covers real risk; several departments at once |
> | Entire enterprise | Existing mature management system | Clear statement to others; long preparation |

<a id="sec-operational-controls"></a>

## 10.3 Operational Controls and Annex A

The management system becomes real in its controls. Annex A of <span data-source="iso-iec-42001">ISO/IEC 42001</span> offers a reference list. This section explains how to choose from it, how to connect it with the lifecycle and how to verify that controls work.

At system level, the *AI Systems Architecture Handbook* covers the records kept and their protection against change in [Section 22.3](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch22-system-governance-and-evidence.md#sec-logs-record-keeping). <a href="#fig-10-3">Figure 10.3</a> shows that controls are selected from risks first and only then compared with Annex A, and that records prove each control at the decision points.



<a id="fig-10-3"></a>

![Controls follow from risks, are compared with Annex A and are proven by records](../../assets/diagrams/rendered/ch10-controls.png)

*Figure 10.3: Controls follow from risks, are compared with Annex A and are proven by records*



<a id="sec_10_3_1"></a>

### 10.3.1 The Nine Control Groups

**Definition.** The control groups of Annex A arrange the 38 reference controls of the standard by topic.

**Purpose.** They provide a complete view against which an organization can compare its own controls.

**What it includes.** Nine groups, numbered A.2 to A.10. The table summarizes them in our own words and names the evidence that a normal operation produces. The list is a reference. Organizations may add controls of their own and take others from different sources.

<a id="tbl-10-4"></a>



Table 10.4: The nine control groups of ISO/IEC 42001 Annex A

| Group | Subject | Typical evidence |
|:---|:---|:---|
| A.2 | AI policy | Approved policy, review record |
| A.3 | Internal organization | Decision list, channel for concerns |
| A.4 | Resources | Overview of data, tools, computing and people |
| A.5 | Impact assessment | Assessments with decisions |
| A.6 | System life cycle | Requirements, tests, release, monitoring, logs |
| A.7 | Data | Origin, quality, preparation |
| A.8 | Information for interested parties | Notices, instructions, incident communication |
| A.9 | Use of AI systems | Intended use, rules for use |
| A.10 | Suppliers and customers | Allocation of duties, supplier evaluation |



**Why it is needed.** Every organization has blind spots. Technology companies often forget group A.8, and companies that buy AI forget A.7, because “the supplier has the data”. The comparison takes a day and regularly finds one or two topics that were never considered.

<a id="sec_10_3_2"></a>

### 10.3.2 The Statement of Applicability

**Definition.** The statement of applicability lists the controls that the organization considers necessary, with reasons for including or excluding each reference control.

**Purpose.** It proves that controls were chosen deliberately on the basis of risk.

**What it includes.** Each control of Annex A with a decision and a reason. Additional controls. The state of implementation, the owner and a link to the evidence. A review when risks, uses or roles change. For a company that only buys AI, some controls for development may be limited to what is demanded from suppliers. This is an adaptation and seldom an exclusion. Three lines show the form.

<a id="tbl-10-5"></a>



Table 10.5: Three lines of a statement of applicability

| Control topic | Decision | Reason | Evidence |
|:---|:---|:---|:---|
| Origin of data (<a href="../appendices/appendix-a-worked-ai-governance-cases.md#sec_a_7">A.7</a>) | Included, adapted | Models are bought; own sources and test data remain | Source list, supplier statement |
| Communication of incidents (<a href="../appendices/appendix-a-worked-ai-governance-cases.md#sec_a_8">A.8</a>) | Included | Customers act on wrong answers | Template, incident record |
| Suppliers (A.10) | Included | Most uses are purchased | Supplier record with role |



**Why it is needed.** Without the statement, two mistakes are possible. Everything is implemented, including things that make no sense. Or something is missing, and the intention behind it is forgotten. The reason is more valuable than the tick. “Not applicable” without a reason is the sentence that auditors like to begin with.

<a id="sec_10_3_3"></a>

### 10.3.3 Controls in the Lifecycle

**Definition.** Lifecycle integration assigns each control to the moment at which it takes effect in the life of a use.

**Purpose.** It makes controls part of the work instead of an additional examination.

**What it includes.** The four decision points as anchors: Fund, Release, Re-evaluate and Retire. The table gives examples. Automated controls wherever possible, for example a gateway that rejects models which have not been approved. A tier-dependent selection, so that a minimal use passes with four controls and a high-risk use with all of them.

<a id="tbl-10-6"></a>



Table 10.6: Controls at the points of the lifecycle

| Point | Example of controls | Performed by |
|:---|:---|:---|
| Fund | Purpose, tier, first impact question | Owner, intake |
| Release | Evaluation, notices, supervision, logs | Team, platform, reviewer |
| Re-evaluate | Drift, complaints, supplier changes | Owner, evaluation lead |
| Retire | Data deletion, records, information to users | Owner, platform |



**Why it is needed.** A control that is not connected to an event takes place before the audit. A control in the release pipeline takes place at every release. Employees do not experience it as governance, and this is the best that can be said about a control.

<a id="sec_10_3_4"></a>

### 10.3.4 Raising Concerns

**Definition.** A channel for concerns allows employees and others to report problems with AI without fear of disadvantages.

**Purpose.** It reveals risks that measurements do not show.

**What it includes.** An existing channel, extended to AI: a colleague, a form, the whistleblowing office. Protection and, where possible, anonymity. A response within a stated time. A connection to the incident process. Yearly publication of numbers and consequences. Suppliers and customers need an accessible way too. ISO/IEC 42001 includes the reporting of concerns among its controls, and <span data-source="iso-iec-38507">ISO/IEC 38507</span> addresses it for governing bodies.

**Why it is needed.** The people who prepare the training data know their weaknesses. The clerk who has corrected the same suggestion forty times knows something as well. They speak if someone asks and if the last person who spoke was thanked. The number of reports in the first year says more about the culture than any survey.

<a id="sec_10_3_5"></a>

### 10.3.5 Checking That Controls Work

**Definition.** Verification of controls examines whether a control exists, is performed and achieves its purpose.

**Purpose.** It separates effective protection from documented protection.

**What it includes.** Three questions for each important control. Is it designed suitably? Has it been carried out, in a sample of real cases? Does it have an effect? For the third, use tests: introduce a wrong answer and see whether the supervisor notices it. A schedule according to risk. Findings with a cause, a measure, an owner and a date. A second look after three months, to see whether the measure lasted. <a href="ch21-assurance-audit-and-certification.md#sec-assurance-audit-certification">Chapter 21</a> describes assurance in detail.

**Why it is needed.** Human supervision is the classic example. It is designed, documented and performed, with a click for every case. Only a test shows whether anybody is still reading. The third question is inconvenient, and it is the one that protects people.

**Example.** The retailer’s controls relevant to AI had 52 entries, drawn from its list for security and privacy and from the first AI rules. The comparison with Annex A gave a mixed picture. Thirty-one of the 38 reference controls were covered, four partly and three not at all. All three concerned information for others: external reports of problems, communication of incidents to users and documentation for the franchise stores. The team also found nine own controls without any connection to a risk. Six of them were abolished.

> [!WARNING]
>
> ### Common Pitfall
>
> Annex A as a work plan. The project starts with control A.2.2 and ends with the last one. Every control receives a document. Risks are assessed at the end, so that they fit. Start with uses and risks, select controls and use the annex as a final check for gaps.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the source of the control list.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Annex A as the only list | Small organization, certification intended | Simple audit; security and privacy remain separate |
> | Own common list, mapped to standards | Several standards and laws | One control, many proofs; mapping needs care |
> | Industry catalogue with mappings | Cloud or supplier environment | Fast and detailed; often more than necessary |

<a id="sec-quality-management-providers"></a>

## 10.4 The Quality Management System for Providers

European law adds a second system to the discussion. Providers of high-risk AI systems need a quality management system according to Article 17 of the <span data-source="eu-regulation-2024-1689">AI Act</span>. This section explains who is affected, how it differs from <span data-source="iso-iec-42001">ISO/IEC 42001</span> and what the first harmonised standard contributes. It gives orientation and does not replace legal advice. <a href="#fig-10-4">Figure 10.4</a> shows that the two systems share a base but answer different questions, and that the certificate and the presumption of conformity cover different things.



<a id="fig-10-4"></a>

![Two systems with different questions and a common base](../../assets/diagrams/rendered/ch10-two-systems.png)

*Figure 10.4: Two systems with different questions and a common base*



<a id="sec_10_4_1"></a>

### 10.4.1 Who Is a Provider

**Definition.** A provider develops an AI system or has it developed. It then places the system on the market or puts it into service under its own name.

**Purpose.** The distinction decides which duties apply, and with them which management system is needed.

**What it includes.** Software companies are the obvious case. Enterprises can also become providers unintentionally. This happens when they put their name on a high-risk system, modify it substantially or change its purpose so that it becomes high-risk. A system developed for internal use only also has a provider, namely the enterprise itself. <a href="ch11-ai-regulatory-landscape.md#sec-ai-regulatory-landscape">Chapter 11</a> describes the roles in detail. The register should contain the role for every use in the upper tiers.

**Why it is needed.** Most enterprises see themselves as users. One decision can change that. A human resources department may train a purchased model with its own hiring decisions and use it for selection. The lawyers then have to ask a new question. It is much cheaper before the training than afterwards.

<a id="sec_10_4_2"></a>

### 10.4.2 What Article 17 Requires

**Definition.** The quality management system under Article 17 is a documented system of policies, procedures and instructions. It ensures that high-risk AI systems comply with the AI Act.

**Purpose.** It ensures that the conformity of a system is not an accident and is maintained after sale.

**What it includes.** Thirteen aspects. They include a strategy for regulatory compliance, design and quality control, testing, technical specifications and data management. Risk management, monitoring after placing on the market and reporting of serious incidents follow. Communication with authorities, records, resources and an accountability framework complete the list. Implementation is proportionate to the size of the organization. According to the amended timetable, the requirements for high-risk systems listed in Annex III apply from 2 December 2027. Those for systems in products under Annex I, Section A apply from 2 August 2028.

**Why it is needed.** The thirteen aspects look familiar to manufacturers of medical devices or machines and foreign to software teams. A team that delivers weekly has to explain how it ensures conformity with each delivery. This cannot be added in the last quarter before the deadline.

<a id="sec_10_4_3"></a>

### 10.4.3 EN 18286 and the Presumption of Conformity

**Definition.** <span data-source="en-18286">EN 18286:2026</span> is the European standard for the quality management system of providers under the AI Act. It is the first harmonised standard for this law.

**Purpose.** It offers providers a recognized way to show that their system fulfils Article 17.

**What it includes.** Its reference was published in the Official Journal in October 2026 through Implementing Decision (EU) 2026/2274. Providers who apply the standard benefit from a presumption of conformity for the requirements that it covers. Its use remains voluntary. The presumption concerns the quality management system and does not extend to risk management, data, accuracy or cybersecurity of the product. Further standards for these topics are in preparation. Informative annexes relate the standard to ISO 9001 and ISO/IEC 42001.

**Why it is needed.** The word “harmonised” is easily overestimated. A sales presentation will claim that the product “conforms to the AI Act” because the supplier applies EN 18286. The standard covers one article. Buyers should ask for the others.

<a id="sec_10_4_4"></a>

### 10.4.4 Two Systems Compared

**Definition.** The comparison shows the different purposes of an AI management system and a quality management system for providers.

**Purpose.** It prevents an enterprise from acquiring the wrong system or believing that one replaces the other.

**What it includes.** The table contrasts both. They share leadership, document control, internal audit and improvement. They differ in what they protect and for whom.

<a id="tbl-10-7"></a>



Table 10.7: ISO/IEC 42001 and EN 18286 compared

| Aspect | ISO/IEC 42001 | EN 18286 |
|:---|:---|:---|
| Question | Does the organization manage AI responsibly? | Does each high-risk system comply with the law? |
| Addressees | Every organization with AI | Providers of high-risk systems |
| Basis for goals | Chosen by the organization | Requirements of the AI Act |
| Risk for whom | Organization, people, society | Health, safety and fundamental rights |
| Legal effect in the EU | None directly | Presumption of conformity with Article 17 |



**Why it is needed.** In tenders, both appear as “the AI certificate”. A supplier of a high-risk product with ISO/IEC 42001 alone has shown good organization and has not demonstrated compliance. A deployer without its own products, in turn, does not need EN 18286. It needs suppliers who have done their work, and evidence of that.

<a id="sec_10_4_5"></a>

### 10.4.5 Consequences for Deployers

**Definition.** Consequences for deployers are the requirements that an enterprise derives from provider duties when it buys high-risk systems.

**Purpose.** It uses the law’s distribution of duties to obtain better information.

**What it includes.** Contract clauses on conformity, instructions for use, logs, changes and incidents. A question about the supplier’s quality management system and its scope. A process for reporting problems back to the provider. A rule that prevents the enterprise from becoming a provider by accident: no change of purpose, name or model without a review. The enterprise’s own duties, such as supervision, remain (<a href="ch11-ai-regulatory-landscape.md#sec-ai-regulatory-landscape">Chapter 11</a>).

**Why it is needed.** Provider and deployer see different halves of the same system. The provider knows the tests, and the deployer knows the reality. If no information flows between them, both can fulfil their duties on paper while the system harms people in between.

**Example.** The retailer planned to retrain the ranking function in its HR suite with its own hiring decisions of ten years. The supplier offered this as a configuration option. The legal department examined the question before the project was funded. It concluded that the change could make the retailer a provider of a high-risk system, with a quality management system, technical documentation and conformity assessment. The estimated cost exceeded the expected benefit by a factor of six. The option was refused, and the register now contains the note “do not retrain”. The past decisions would also have carried their old preferences into the future.

> [!WARNING]
>
> ### Common Pitfall
>
> The certificate as proof of legality. The project file contains the supplier’s ISO/IEC 42001 certificate under the heading “AI Act”. Nobody has checked the role, the tier or the instructions for use. Keep three questions apart: is the organization well managed, does the product comply and do we use it as intended?

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the approach if the enterprise is a provider of high-risk systems.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Apply EN 18286 | New system, European market | Presumption for Article 17; other articles need separate proof |
> | Extend an existing sector quality system | Medical devices or other products under Annex I, Section A | Uses certified processes; gaps must be shown and closed |
> | Own system without the standard | Special circumstances | Freedom; full burden of proof |

<a id="sec-integrating-management-systems"></a>

## 10.5 Integrating Management Systems

Most enterprises that consider <span data-source="iso-iec-42001">ISO/IEC 42001</span> already operate one or more management systems. The common structure of ISO standards permits one system for several disciplines. This section shows what can be shared, what must remain separate and how to avoid an integration that only joins documents. <a href="#fig-10-5">Figure 10.5</a> shows that security (ISO/IEC 27001), privacy (ISO/IEC 27701), AI (ISO/IEC 42001) and quality (ISO 9001) share one core, and that only the specific parts differ between the disciplines.



<a id="fig-10-5"></a>

![One common core with specific parts for each discipline](../../assets/diagrams/rendered/ch10-integrated.png)

*Figure 10.5: One common core with specific parts for each discipline*



<a id="sec_10_5_1"></a>

### 10.5.1 What Can Be Shared

**Definition.** Shared elements are requirements that several standards formulate in nearly the same way and that one process can fulfil.

**Purpose.** It avoids repeated work and presents one system to employees.

**What it includes.** Context and interested parties, document control, competence, internal audit, management review, corrective measures and supplier evaluation. Their content is extended by AI questions. The table shows the effort for each. Information security provides a particularly good basis, because both standards use risk treatment and a statement of applicability.

<a id="tbl-10-8"></a>



Table 10.8: What the AI management system shares with existing systems

| Element | Share | What AI adds |
|:---|:---|:---|
| Management review | Fully | Two agenda items |
| Internal audit | Fully | Auditors with AI knowledge |
| Corrective measures | Fully | Nothing |
| Risk assessment | Method and register | Effects on people, uncertainty of behaviour |
| Supplier evaluation | Process | Model changes, data use, role |
| Impact assessment | Partly, with privacy | Groups, society, non-personal effects |



**Why it is needed.** An enterprise with four separate systems holds four management reviews with the same participants. In the fourth, the audience has stopped listening. A joint review of two hours receives more attention, and it reveals connections between the disciplines that separate meetings hide.

<a id="sec_10_5_2"></a>

### 10.5.2 What Must Stay Specific

**Definition.** Specific elements are those in which AI needs its own knowledge, methods or evidence.

**Purpose.** It protects the topic from disappearing in a general system.

**What it includes.** The assessment of impacts on individuals, groups and society. Evaluation of behaviour. Data for training and testing. Supervision by people. Transparency towards affected people. Own expertise in audits. For risk assessment, the scale must be able to represent harm to others. In many information security registers, a person’s loss appears only as damage to the enterprise’s reputation.

**Why it is needed.** Integration can be so elegant that AI becomes one more column in the spreadsheet. The first incident then concerns an issue that no security control covers, such as unfair treatment. Common processes and specific content are the right combination.

<a id="sec_10_5_3"></a>

### 10.5.3 One Control, Several Proofs

**Definition.** A common control framework records each control once and connects it to all standards and laws that it serves.

**Purpose.** It allows one piece of evidence to answer several auditors.

**What it includes.** A control with a clear description, an owner, a frequency and a source of evidence. Links to requirements in <span data-source="iso-iec-27001">ISO/IEC 27001</span>, ISO/IEC 42001, privacy law and the <span data-source="eu-regulation-2024-1689">AI Act</span>. A judgement on how completely each requirement is fulfilled, since similar words do not guarantee similar meaning. A process for changes in the standards. The *Enterprise Architecture Handbook* describes frameworks of this kind in [Section 15.5](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec-control-frameworks).

**Why it is needed.** Access control for a training data set is examined by security, privacy and AI auditors. With separate lists, the owner explains it three times. With one list, the owner explains it once, and differences between the lists cannot arise.

<a id="sec_10_5_4"></a>

### 10.5.4 Audits and Reviews Together

**Definition.** Combined audits and reviews examine several disciplines of the management system on one occasion.

**Purpose.** They reduce interruptions and follow real processes instead of standards.

**What it includes.** An audit programme by business process, such as “from order to refund”, with questions from all disciplines. A team with different expertise. One report with one list of measures. A management review with value, risk, incidents, objectives and resources, ending in decisions. If certification bodies permit it, external audits at the same time. The certification body needs accreditation for each standard.

**Why it is needed.** A customer’s refund passes through security, privacy, quality and AI in four minutes. Four audits in four months see four fragments. An auditor who follows the refund from the beginning to the end sees the gap between them.

<a id="sec_10_5_5"></a>

### 10.5.5 Improvement That Lasts

**Definition.** Improvement is the lasting change of a process after a deviation, an incident or a better idea.

**Purpose.** It lets the management system become better, or at least smaller.

**What it includes.** Cause and not only correction. One list of measures for all disciplines, with owners and dates. A limit on open measures, so that priorities are necessary. A check of effectiveness after some months. Suggestions from teams. A yearly removal of controls and documents without use. Lessons that are passed on to other domains.

**Why it is needed.** The number of open measures is an honest indicator. If it grows every quarter, the system produces findings and no improvement. It is better to complete ten measures than to manage a hundred. A management system that has never abolished anything is not being managed.

**Example.** The retailer had three management reviews a year for security, privacy and quality. With AI, there would have been four. It introduced a joint half-yearly review with one page per discipline. In the first one, two disciplines reported the same cause. Customer photographs were kept too long in the service system, which was a privacy finding. They had also appeared in an evaluation set for the copilot. Separate reviews had recorded two findings with two measures. One change in the retention rule solved both.

> [!WARNING]
>
> ### Common Pitfall
>
> Integration by document. The manuals of three systems are joined in one file with 200 pages. The processes, people and dates remain separate. Begin at the other end: one calendar, one list of measures and one register. The documents will follow, and there will be fewer of them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the degree of integration.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Separate system for AI | No other system, or AI is the product | Clear focus; duplicate processes later |
> | Common core, specific parts | One or more mature systems | Efficient; needs an owner for the core |
> | One fully integrated system | Strong process culture, several certificates | Lowest effort in the long term; long transition |

<a id="sec-one-system-two-standards"></a>

## 10.6 Worked Example — One Management System for Two Standards

**Context and constraints.** The retailer’s information security system had been certified according to <span data-source="iso-iec-27001">ISO/IEC 27001</span> for five years. The certificate covered online trade, marketplace and payment services. In the second year of the AI programme, a large marketplace partner asked for evidence of AI governance. The governance board wanted an answer within twelve months. The team consisted of the compliance lead, the enterprise AI architect and one AI risk specialist, each with part of their time.

**Alternatives considered.** The board compared three ways.

<a id="tbl-10-9"></a>



Table 10.9: Options considered for adding AI to the management system

| Option | Effort | Assessment |
|:---|:---|:---|
| Separate AI management system | 410 days | Rejected: second set of processes for the same people |
| Self-declaration without audit | 120 days | Rejected: partner accepted it for one year only |
| Extension of the existing system, combined audit | 230 days | Chosen |



**Outcome.** The team extended the existing system in three stages. First came the common core: the context, the management review, the audit programme and the list of measures received AI questions. Then came the specific parts: impact assessment, evaluation, data for AI and information for affected people. Finally, both statements of applicability were connected to one list of controls.

<a id="tbl-10-10"></a>



Table 10.10: The management system before and after AI was added

| Element                            | Before        | After                  |
|:-----------------------------------|:--------------|:-----------------------|
| Controls in the common list        | 118           | 141                    |
| Controls that serve both standards | 0             | 64                     |
| Documents for employees            | 23            | 19                     |
| Management reviews a year          | 3             | 2, for all disciplines |
| Internal audits a year             | 6 by standard | 5 by business process  |



The scope for AI contained the customer services of online trade and marketplace, with 14 uses, nine of them in the elevated tier. The two high-risk uses in human resources were not included in the first cycle. The team documented this and planned the extension for the second year. <a href="#fig-10-6">Figure 10.6</a> shows how one certified security system grew in three steps into one control list of 141, of which 64 serve both standards.



<a id="fig-10-6"></a>

![The retailer extends one certified system to a second standard](../../assets/diagrams/rendered/ch10-retailer-system.png)

*Figure 10.6: The retailer extends one certified system to a second standard*



**Costs and measures.** The project took eleven months and 246 days of internal work, 7% more than planned. External costs were 38,000 euros for the certification audit. The auditors found no major nonconformity and four minor ones. The best effect was not visible in the certificate. Measures completed on time rose from 36% to 87%, because there was now one list and a monthly date. In the example at the beginning of this chapter, seven of eleven measures had been forgotten.

**Failure scenario.** Two weeks after the audit, the communications department prepared a press release: “Our artificial intelligence is certified”. The recruiting team placed the same sentence on its career page, beside the notice about automated support in the selection of applicants. An applicant asked in writing whether the certificate covered the ranking of applications. It did not. The scope named online trade and marketplace, and human resources had been excluded deliberately. The sentence had been online for 16 days.

The sentence was true for online trade, and it was misleading at the place where it mattered most. The page was corrected on the same day, and the applicant received an honest answer. The compliance lead then wrote one approved sentence for all publications. It names the standard, the scope and the year, and it says what is not included. The board also reconsidered the order of its extension. It had excluded the two most sensitive uses because they were difficult. They were moved forward by six months, and the board recorded the reason: a system that leaves out the highest risks should not be the one that is shown to the public.

> [!NOTE]
>
> ### Review Checklist — The AI Management System
>
> - □ The management system serves decisions of the enterprise and not only the audit.
> - □ The scope is honest, contains real risks and explains its exclusions.
> - □ The policy answers everyday questions of employees within two minutes.
> - □ Every objective has a measure, a target, an owner and a date.
> - □ Controls follow from risks, and Annex A was used to find gaps.
> - □ The statement of applicability gives a reason for each decision.
> - □ The role of provider or deployer is recorded for uses in the upper tiers.
> - □ Certificates of suppliers are read with their scope and are not treated as legal proof.
> - □ Audits, reviews and measures are shared with other management systems.
> - □ Public statements about certification name the scope.

<a id="sec_10_7"></a>

## 10.7 Chapter Review

<a id="sec_10_7_1"></a>

### 10.7.1 Key Takeaways

- A management system turns AI governance into a routine that survives changes of personnel.
- <span data-source="iso-iec-42001">ISO/IEC 42001</span> adds the perspective of affected people to the familiar structure of ISO standards.
- A certificate describes a scope and a system of management, and never the quality or legality of a product.
- Controls are chosen from risks; Annex A serves as a check for gaps.
- Providers of high-risk systems need a quality management system under Article 17, for which EN 18286 offers a presumption of conformity.
- Existing systems should be extended by a common core and specific parts for AI.
- Completed corrective measures are a better sign of quality than the number of documents.

<a id="sec_10_7_2"></a>

### 10.7.2 Review Questions

1.  What does an AI management system ask that an information security management system does not (<a href="#sec-iso-42001-practice">Section 10.1</a>)?
2.  Why can a narrow scope mislead the enterprise’s own managers (<a href="#sec-scope-policy-objectives">Section 10.2</a>)?
3.  How should an organization use Annex A, and what is wrong with working through it from top to bottom (<a href="#sec-operational-controls">Section 10.3</a>)?
4.  What does the presumption of conformity through <span data-source="en-18286">EN 18286</span> cover, and what does it leave open (<a href="#sec-quality-management-providers">Section 10.4</a>)?
5.  Why was the retailer’s true certificate misleading on the career page, and which decision changed as a result (<a href="#sec-one-system-two-standards">Section 10.6</a>)?

<a id="sec_10_8"></a>

## 10.8 Further Reading

<!-- library:further-reading ch10 -->

- ISO/IEC 42001:2023. *Information Technology — Artificial Intelligence — Management System*.
- ISO/IEC 42006:2025. *Requirements for Bodies Providing Audit and Certification of Artificial Intelligence Management Systems*. 2025.
- ISO/IEC 27001:2022. *Information Security, Cybersecurity and Privacy Protection — Information Security Management Systems — Requirements*.
- ISO/IEC 5338:2023. *Information technology — Artificial intelligence — AI system life cycle processes*.
- EN 18286:2026. *Artificial Intelligence — Quality Management System for EU AI Act Regulatory Purposes*. CEN and CENELEC.
- European Commission. *Implementing Decision (EU) 2026/2274* on the harmonised standard for quality management systems under the AI Act, 2026.
- Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act), as amended by Regulation (EU) 2026/1744 (Digital Omnibus on AI). Articles 17, 25, 26 and 40.
- Eitel-Porter, R., Dongha, P. and Vogel, M. *Governing the Machine: How to Navigate the Risks of AI and Unlock Its True Potential*. Bloomsbury, 2025.
- ISO/IEC 27002:2022. *Information Security, Cybersecurity and Privacy Protection — Information Security Controls*.
- ISO/IEC 27701:2025. *Privacy Information Management Systems — Requirements and Guidance*.

<!-- /library -->

---

← [9. AI Governance Operating Model](ch09-ai-governance-operating-model.md) · [Contents](../../README.md) · [11. The AI Regulatory Landscape](ch11-ai-regulatory-landscape.md) →
