← [20. Architecture Governance for AI](ch20-architecture-governance-for-ai.md) · [Contents](../../README.md) · [22. Metrics and Board Reporting](ch22-metrics-and-board-reporting.md) →

<a id="sec-assurance-audit-certification"></a>

# 21. Assurance, Audit and Certification

An enterprise can do everything right and be unable to show it. It can also show a great deal and have done little. Assurance is the work of closing this gap, so that a justified claim can be examined by someone who was not present. For AI this is demanding, because behaviour varies, evidence ages quickly, and a green dashboard proves only that somebody has defined green. This chapter begins with the assurance case, a structured argument for why a system is acceptable. It then follows the argument outwards: to conformity assessment under the <span data-source="eu-regulation-2024-1689">AI Act</span>, to internal audit, to certification by an external body and to observation in operation. In the final example, the retailer prepares for its first certification audit. Three weeks before the date, it finds that somebody has been very helpful and has completed 31 records about things that had never happened.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The board, a customer or an authority asks for proof that an AI system is under control.
> - A high-risk system needs a conformity assessment, as a provider or as a buyer of one.
> - Internal audit wants to include AI in its programme and does not know where to begin.
> - A certification audit according to <span data-source="iso-iec-42001">ISO/IEC 42001</span> is planned.
> - Evidence is collected shortly before each audit, with great effort.

> [!TIP]
>
> ### Key Takeaway
>
> Let evidence arise from the work itself, at the moment at which the work is done. Connect every claim with a reason and a proof that can fail. A gap that you find and disclose yourself strengthens trust, and a completed form that is not true destroys it.

<a id="sec-assurance-case"></a>

## 21.1 The Assurance Case for an AI System

Collections of documents are not an argument. An assurance case says what is claimed, why it should be believed and what would speak against it. The idea comes from safety engineering, and it suits systems whose correctness cannot be proved.

At system level, the *AI Systems Architecture Handbook* covers the evidence file and its readers in [Section 22.5](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch22-system-governance-and-evidence.md#sec-handing-over-evidence).

<a href="#fig-21-1">Figure 21.1</a> shows that a claim is only as strong as the argument that links it to dated evidence, and that its doubts are recorded next to it.



<a id="fig-21-1"></a>

![Claim, argument, evidence and doubt belong together](../../assets/diagrams/rendered/ch21-case.png)

*Figure 21.1: Claim, argument, evidence and doubt belong together*



<a id="sec_21_1_1"></a>

### 21.1.1 Claim, Argument and Evidence

**Definition.** An assurance case is a structured argument, supported by evidence, that a system is acceptable for a defined purpose in a defined environment.

**Purpose.** It makes the reasoning visible, so that others can examine and question it.

**What it includes.** A main claim, for example: “The assistant is acceptable for questions on deliveries in nine countries”. Sub-claims on quality, fairness, security, supervision and operation. For each one, an argument for why it follows from the evidence. The evidence itself, with date and version. The limits: for what is the claim not made? Three to five pages are sufficient for a use of the elevated tier. The case is stored with the use and not with the audit function.

**Why it is needed.** Fifty documents in a folder leave the conclusion to the reader. Every reader draws a different one. The assurance case forces the owner to say what the documents are supposed to show. It is often discovered during writing that an important sub-claim has no evidence at all.

<a id="sec_21_1_2"></a>

### 21.1.2 Evidence That Can Fail

**Definition.** Strong evidence is information that would have turned out differently if the claim were false.

**Purpose.** It distinguishes proof from decoration.

**What it includes.** Results of tests with a threshold set in advance. Observations from operation. Examinations by people who had no interest in the result. Weak evidence: a policy exists, training was attended, a meeting took place. It shows intention and not effect. The table compares both for typical claims. A useful question for each piece of evidence: which result would have surprised us?

<a id="tbl-21-1"></a>



Table 21.1: Weak and strong evidence for typical claims

| Claim | Weak evidence | Strong evidence |
|:---|:---|:---|
| Answers are correct | The model has a good reputation | 600 cases, threshold 92%, result 94% |
| People supervise effectively | A person confirms each case | 84% of planted errors were found |
| Groups are treated fairly | No complaints | Ratio by group in 5,000 decisions |
| It can be switched off | The procedure is described | Exercise in October: 6 minutes |



**Why it is needed.** Most files consist of weak evidence, because it is easy to produce. An auditor sees a signed policy and knows only that somebody can sign. With one planted error per hundred cases, the enterprise learns more about its supervision than from a year of signatures.

<a id="sec_21_1_3"></a>

### 21.1.3 Doubts and Limits

**Definition.** Recorded doubts are known objections, gaps and assumptions that weaken an assurance case.

**Purpose.** They make the argument honest and show where work is worthwhile.

**What it includes.** Assumptions that may cease to hold, for example the language of customers or the version of the model. Areas that were not tested. Contradictory observations. For each doubt: importance, planned measure or conscious acceptance with a name. A section “What would change our mind”, with two or three observable events. Doubts are reviewed at every re-evaluation, and new ones are welcome.

**Why it is needed.** A case without doubts is advertising. Experienced examiners go directly to the section on doubts and measure the credibility of the whole by it. The retailer’s use owners first feared this section. After the first review, they noticed that questions which are already answered in the text are not asked.

<a id="sec_21_1_4"></a>

### 21.1.4 Keeping the Case Alive

**Definition.** A living assurance case is connected with operation, so that changes in evidence change its state.

**Purpose.** It prevents the argument from describing a system that no longer exists.

**What it includes.** Evidence as a link to the evaluation service and not as a copy. Validity period for each proof. Triggers: new version of the model, new source, incident, new group of users. State of each sub-claim: supported, weakened, open. Automatic message to the owner. Release continues to be valid only if no important sub-claim is open for longer than an agreed period. Archive of earlier states for later questions.

**Why it is needed.** A traditional file is correct on the day of release and becomes less so every day. After one year, model, prompts and half of the sources are different. If the case depends on links with a date, its age is visible. A yellow field in May saves the inspection in November.

<a id="sec_21_1_5"></a>

### 21.1.5 Reuse and Proportion

**Definition.** Proportionate assurance adapts the scope of the argument to the tier and reuses common parts.

**Purpose.** It keeps effort bearable and concentrates it on what is special.

**What it includes.** Minimal tier: the entry in the register is enough. Elevated: a short case with the common structure. High-risk: a complete case with independent examination. Common parts are written once, for example on the gateway, identity and protection of data. The use refers to them and explains only what is different. Patterns from <a href="ch15-enterprise-ai-reference-architecture.md#sec-enterprise-ai-reference-architecture">Chapter 15</a> bring their own prepared argument. Typical effort at the retailer: two days for an elevated use on a golden path, and eight without one.

**Why it is needed.** If each team explains the security of the gateway anew, eleven different descriptions arise, two of them wrong. With shared parts, the platform team is responsible for its own claim. The use team writes the part that only it can know: why this answer matters to this customer.

**Example.** For the order assistant, the retailer replaced a file of 140 pages with a case of five. The main claim had six sub-claims. In five, the evidence was already available. For the sixth, “customers with little knowledge of the language receive equally good answers”, there was only an opinion. The team tested 200 questions from such customers. The result was 11 points below the average. It was corrected in three weeks with shorter sentences and a question for confirmation. The file of 140 pages had mentioned this group on page 87, with the remark “is taken into account”. An extract shows the form.

<a id="tbl-21-2"></a>



Table 21.2: An extract of an assurance case

| Sub-claim | Evidence that could fail | Doubt | State |
|:---|:---|:---|:---|
| Little knowledge of the language is no disadvantage | 200 questions, 11 points below average | Only two languages tested | Weakened, then corrected |
| Refunds stay within the mandate | Series stopped after 26 refunds, 494 euros | Slow series over several days | Supported |
| Service continues if the model fails | Switch in nine minutes | Both models in one region | Open |
| Answers use valid sources | Deletion effective after four hours | New product groups | Supported |



> [!WARNING]
>
> ### Common Pitfall
>
> Writing the case after the decision. The use is in operation, an audit is coming, and somebody writes an argument that fits. It will always fit. Begin the case with the first test, with empty fields for missing evidence. The empty fields are the project plan.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the form in which acceptability is shown.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Checklist with evidence | Known pattern, low to medium risk | Quick and comparable; new risks remain unseen |
> | Assurance case with claims and doubts | Elevated or new uses | Shows reasoning; needs practice in writing |
> | Case with independent examination | High-risk, external interest | Most credible; cost and several weeks |

<a id="sec-conformity-assessment"></a>

## 21.2 Conformity Assessment

For high-risk AI systems, the European Union requires an examination before they are placed on the market or put into service. The duty falls mainly on providers. An enterprise that develops such a system for its own use is a provider and has the same duty. Enterprises that only use such systems must understand it too, since they rely on its result. The duties by role are explained in Chapter 11. <a href="#fig-21-2">Figure 21.2</a> shows the provider’s path to the market and the deployer’s duties after it, and that a substantial modification sends the system back to the start.



<a id="fig-21-2"></a>

![The way of a high-risk system to the market and beyond](../../assets/diagrams/rendered/ch21-conformity.png)

*Figure 21.2: The way of a high-risk system to the market and beyond*



<a id="sec_21_2_1"></a>

### 21.2.1 What Is Assessed

**Definition.** Conformity assessment under the <span data-source="eu-regulation-2024-1689">AI Act</span> is the procedure for showing that a high-risk system fulfils the requirements of the regulation.

**Purpose.** It moves the examination to a time before the system can cause harm.

**What it includes.** The requirements for high-risk systems: risk management, data governance, technical documentation, records, information for deployers, human oversight, accuracy, robustness and security. In addition, a quality management system of the provider. After the amendment by Regulation (EU) 2026/1744, these rules apply from 2 December 2027 to the uses listed in Annex III. For AI in products under Annex I, they apply from 2 August 2028. The time until then is needed. The retailer’s supplier planned twelve months for one system.

**Why it is needed.** The dates sound far away. A provider that begins in the summer of 2027 will not be ready. Data governance cannot be added afterwards to a model that was trained two years earlier. Those who buy high-risk systems should therefore ask their suppliers for a plan today.

<a id="sec_21_2_2"></a>

### 21.2.2 Internal Control and Notified Bodies

**Definition.** The assessment is performed either by the provider itself, as internal control, or with the participation of an independent notified body.

**Purpose.** The distinction determines effort, cost and duration.

**What it includes.** For most uses in Annex III, internal control is provided, including those in employment and access to services. For certain biometric systems, a notified body is involved unless harmonised standards have been applied in full. For AI in regulated products, the procedure of the product law applies. <span data-source="en-18286">EN 18286:2026</span> on the quality management system is the first harmonised standard for the AI Act. It supports the presumption of conformity for that part. Others were still in development at the end of 2026.

**Why it is needed.** “Internal control” sounds like less strictness. In fact, the provider takes full responsibility alone. An authority can demand the documents at any time. Some enterprises therefore commission an independent examination voluntarily, for one system, in order to learn how strangers read their documents.

<a id="sec_21_2_3"></a>

### 21.2.3 From Assessment to Market

**Definition.** Market steps are the formal acts that follow a successful assessment: declaration, marking and registration.

**Purpose.** They make the responsibility visible to deployers and authorities.

**What it includes.** The EU declaration of conformity, signed by the provider. The CE marking. Registration in the EU database for uses under Annex III, with certain exceptions. Storage of documents for ten years. A provider that considers a listed system not to be high-risk documents this and registers it as well, in a shortened form. A new assessment follows after a substantial modification. Changes that were planned in advance and documented do not count as one.

**Why it is needed.** The last point is decisive for AI. If every new training is a new product, the enterprise can no longer improve. Whoever describes in advance which changes are expected, and within which limits they will be tested, remains able to act. This description is architecture work, and it cannot be delivered later.

<a id="sec_21_2_4"></a>

### 21.2.4 The View of the Deployer

**Definition.** Deployer verification examines whether a purchased high-risk system has been assessed correctly and suits the intended use.

**Purpose.** It protects the enterprise from relying on a sign without content.

**What it includes.** Before the purchase: the declaration, the entry in the database, the instructions for use, the described purpose. Comparison with one’s own use: same purpose, similar people, similar data? Own tests with own cases. Preparation of the deployer’s duties: competent supervision, monitoring, storage of records, and informing employees and affected people. For certain deployers, an assessment of the impact on fundamental rights (<a href="ch13-ai-risk-and-impact-assessment.md#sec-ai-risk-impact-assessment">Chapter 13</a>).

**Why it is needed.** The marking says that the provider declares conformity for a purpose. If the purpose is “ranking applicants for office work” and the retailer uses the system for drivers, the declaration does not cover it. The enterprise discovers this by reading two pages. Most have not opened the instructions.

<a id="sec_21_2_5"></a>

### 21.2.5 Several Regulations, One Assessment

**Definition.** Combined assessment uses common evidence for the requirements of several laws and standards.

**Purpose.** It avoids repeated examinations of the same facts.

**What it includes.** Overlaps: data protection impact assessment, security of products with digital elements, sector rules, <span data-source="iso-iec-42001">ISO/IEC 42001</span>. A matrix in which each piece of evidence is assigned to several requirements. The control catalogue from <a href="ch14-responsible-ai-policies-and-controls.md#sec-responsible-ai-controls">Chapter 14</a> is its basis. Separate conclusions, because the laws ask different questions. One responsible person per system who knows all examinations. [Section 22.3 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch22-security-governance-compliance-and-regulation.md#sec-compliance-as-code) describes how evidence for several frameworks is collected automatically.

**Why it is needed.** One of the retailer’s AI suppliers was examined four times in one year: by security, data protection, purchasing and the AI team. Three of them asked for the same penetration test. The supplier sent it three times, in three versions. The difference between the versions went unnoticed.

**Example.** The retailer reviewed the documents of its supplier for candidate screening, 20 months before the duties applied. There was a good quality management system and a detailed description of the model. The section on data stated: “representative for the European labour market”. The retailer asked how this had been examined for part-time work in retail. The supplier had no answer and began an examination. The result led to a change of the model, which improved the results for all customers. The contract now contains quarterly progress reports until the declaration of conformity.

> [!WARNING]
>
> ### Common Pitfall
>
> Waiting for the last standard. The project is postponed until all harmonised standards have been published. The requirements are in the regulation and are known. Standards help to fulfil them, and they replace neither the collection of data nor the design of supervision. Begin with the parts that take the longest.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how a provider prepares the assessment of a high-risk system.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Internal control by the project team | Experienced team, one system | Low cost; risk of blind spots |
> | Internal control with independent second line | Several systems, own risk function | Good balance; needs specialists |
> | Voluntary examination by an external body | First system, sensitive use, sceptical customers | High credibility; time and fees |

<a id="sec-internal-audit-ai"></a>

## 21.3 Internal Audit of AI

Internal audit is the third line. It examines independently whether governance and controls are effective, and it reports to the highest level. For many audit teams, AI is new. This section shows how they can begin without becoming data scientists. <a href="#fig-21-3">Figure 21.3</a> shows the three layers an auditor examines, governance, model and application, and that the effect of the measures is checked again after three to six months.



<a id="fig-21-3"></a>

![Three layers at which AI can be audited](../../assets/diagrams/rendered/ch21-audit-layers.png)

*Figure 21.3: Three layers at which AI can be audited*



<a id="sec_21_3_1"></a>

### 21.3.1 What Internal Audit Contributes

**Definition.** Internal audit of AI is an independent, objective examination of governance, risk management and controls for the use of AI.

**Purpose.** It gives the board an assessment that is not influenced by those responsible.

**What it includes.** Four questions. Are the most important risks known? Are controls suitable? Do they work in daily life? Are decisions made by those authorized to do so? In December 2026 the Institute of Internal Auditors replaced its AI Auditing Framework with the <span data-source="tiia-2026-artificial-intelligence-assurance">Artificial Intelligence Assurance Framework</span>. ISACA offers a toolkit for AI audits. Internal audit advises before the start, but does not decide. It does not test models in place of the teams. It examines whether they are tested properly.

**Why it is needed.** The second line writes the rules and would like them to work. The first line would like to be finished. Only a third party can say without interest: no employee follows this rule. In the retailer’s case, internal audit made the most important remark of the first year in one sentence: “Your register has 47 entries, and your invoices show 53 suppliers.”

<a id="sec_21_3_2"></a>

### 21.3.2 Three Layers of Audit

**Definition.** The layered approach divides audits of AI into governance, model and application.

**Purpose.** It clarifies what an audit can state and who performs it.

**What it includes.** Jakob Mökander and co-authors proposed three layers for large language models: governance of the provider, the model before its release, and the applications built on it. For an enterprise that uses models, the emphasis shifts, as the table shows. An audit report always names its layer. Results of one layer do not answer the questions of another.

<a id="tbl-21-3"></a>



Table 21.3: Three layers of AI audit

| Layer | Question in the enterprise | Typical examiner |
|:---|:---|:---|
| Governance | Do roles, decisions and register work? | Internal audit |
| Model | Was the purchased model examined suitably? | Second line, external reports |
| Application | Does this use do what was approved? | Internal audit with a specialist |



**Why it is needed.** “The model was audited” reassures many people. The question of whether employees check its suggestions is not touched by that. Conversely, a well-governed enterprise can use an unsuitable model. If the layers are named, nobody can cover the gap in one with the report on another.

<a id="sec_21_3_3"></a>

### 21.3.3 Planning the Audits

**Definition.** The AI audit plan determines which subjects are examined in which year, on the basis of risk.

**Purpose.** It directs limited audit capacity to the most important places.

**What it includes.** Basis: the register with tiers, incidents, exceptions, changes. First year: governance and completeness of the register, plus one high-risk use. Second year: supervision, suppliers, one agent. Subjects across several uses often bring more than the examination of a single one, for example how people correct AI. AI is also a part of other audits, such as purchasing or personnel. Skills: training, one specialist, external support for difficult parts. Coordination with external auditors.

**Why it is needed.** The first impulse is to audit the most spectacular system. It has usually been examined five times already. The unspectacular ones, the embedded functions and the forgotten pilots, have never been seen by anyone. A plan based on risk leads there, provided the register is complete. This is why the register comes first.

<a id="sec_21_3_4"></a>

### 21.3.4 Methods for Examining AI

**Definition.** AI audit methods are procedures with which auditors obtain evidence on systems with variable behaviour.

**Purpose.** They allow statements that go beyond the existence of documents.

**What it includes.** Tracing: follow ten real cases from input to consequence. Repetition: have the team run its test again, and compare results. Planted cases: how does the supervision react? Comparison of sources: register against invoices, access logs and gateway. Conversations with employees who use the system every day. Inioluwa Deborah Raji and co-authors described a complete internal procedure in “Closing the AI Accountability Gap”, with documents for each stage of development.

**Why it is needed.** Auditors are used to samples in which each case is right or wrong. With AI, 94% may be the expected result. The question becomes: who decided on 94%, why, and what happens to the remaining six? Tracing ten cases answers this better than examining a thousand numbers.

<a id="sec_21_3_5"></a>

### 21.3.5 Findings That Change Something

**Definition.** An effective audit finding describes condition, criterion, cause, consequence and an agreed measure.

**Purpose.** It leads to improvement at the cause and not to additional forms.

**What it includes.** A description that the people concerned recognize as correct. The cause, asked for several times: why was the control not performed? Rating according to consequence. The measure is proposed by those responsible, with a date. Follow-up with an examination of the effect after three to six months. Positive findings, because good practice is also worth spreading. Discussion of the draft before publication. A yearly summary for the board with recurring causes.

**Why it is needed.** “Employees do not document corrections” is a condition. The measure “remind employees” is predictable and useless. The cause was that the program required seven clicks for it. The effective measure was a button. Without the question of the cause, the finding would have returned every year.

**Example.** Internal audit examined the supervision of the invoice reader. According to the documents, a person confirmed every invoice above 5,000 euros. The auditor followed ten invoices and asked the clerks to explain what they were doing. They looked at the amount. The bank account, the more frequent target of fraud, was displayed on a second page. It stayed closed. The finding led to a change of the screen. The new account number of a supplier is now displayed in red at the top. In the following quarter, two attempted frauds were discovered. The documents had been correct before and after.

> [!WARNING]
>
> ### Common Pitfall
>
> Auditing the model with a checklist for servers. The team examines passwords, backups and change requests, and everything is in order. Nobody has asked whether the results are correct or who notices when they are not. Extend the usual checks by three questions: who defined “good”, who measures it and what happens on failure?

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how internal audit builds its competence in AI.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Train the existing team | Governance and process audits prevail | Lasting knowledge; technical depth is limited |
> | Specialist in the audit team | Many own systems | Depth and independence; hard to find and keep |
> | External support per audit | Few difficult systems, first year | Immediately available; knowledge leaves with the report |

<a id="sec-certification-management-system"></a>

## 21.4 Certification of the Management System

<a href="ch10-ai-management-system.md#sec-ai-management-system">Chapter 10</a> described how an AI management system is built, and what a certificate says. This section deals with the procedure of certification: how an audit runs, how to prepare for it, and what to do with the result. <a href="#fig-21-4">Figure 21.4</a> shows the three-year cycle, in which stage 2 tests effectiveness through conversations, and surveillance audits follow in years 1 and 2.



<a id="fig-21-4"></a>

![The three-year cycle of certification](../../assets/diagrams/rendered/ch21-certification.png)

*Figure 21.4: The three-year cycle of certification*



<a id="sec_21_4_1"></a>

### 21.4.1 The Procedure

**Definition.** Certification according to <span data-source="iso-iec-42001">ISO/IEC 42001</span> is the confirmation by a certification body that a management system fulfils the standard in a stated scope.

**Purpose.** Knowing the procedure makes preparation realistic.

**What it includes.** Stage one: examination of documents, scope and readiness, usually one to three days. Stage two, some weeks later: examination of the effectiveness on site, with conversations and samples. The result is the certificate, or measures to be taken first. Surveillance audits follow every year, and recertification follows after three years. Findings are major nonconformities, minor ones and opportunities for improvement. A major one prevents the certificate until it has been resolved.

**Why it is needed.** Many teams prepare for stage one, the documents. The surprises come in stage two, when a clerk in a store is asked: “What do you do if you believe that the suggestion is wrong?” No document answers for that person. Either the system lives in daily work, or it does not.

<a id="sec_21_4_2"></a>

### 21.4.2 Choosing the Certification Body

**Definition.** The selection of a certification body determines who examines the enterprise, and how much the result will be trusted.

**Purpose.** It ensures competence and recognition.

**What it includes.** Accreditation for ISO/IEC 42001 by a recognized national body. ISO/IEC 42006:2025 contains requirements for bodies that audit AI management systems, for example on the competence of auditors and the calculation of audit time. Experience in the industry. A conversation with the lead auditor before the contract. A combined audit with <span data-source="iso-iec-27001">ISO/IEC 27001</span> if both exist. Separation: whoever has advised may not certify. Several offers, since prices and planned days differ considerably.

**Why it is needed.** The cheapest offer contained half the audit days of the others. The certificate would have been valid, and the learning would have been small. The marketplace partner who had asked for the certificate also asked for the name of the body. Trust in a certificate is trust in those who issue it.

<a id="sec_21_4_3"></a>

### 21.4.3 Preparing Without Theatre

**Definition.** Honest preparation makes the actual state examinable, instead of creating a better one for the day of the audit.

**Purpose.** It makes the audit useful and protects credibility.

**What it includes.** Internal audit of all parts at least three months earlier. Management review with real decisions. A rehearsal with an examiner from a different department. Orientation for employees: explain the procedure, encourage honest answers, no texts to memorize. A list of known gaps with measures, which is shown to the auditors. A clear rule: records are never backdated, and later additions are marked as such. If something is missing, the absence itself is documented.

**Why it is needed.** Audits put people under pressure, and helpful people want to help. Gaps in records are normal, and every auditor knows this. A record that hides its later origin is a deception, even if its content is correct. It raises the question of which other records came into being in this way.

<a id="sec_21_4_4"></a>

### 21.4.4 During the Audit

**Definition.** Audit conduct comprises organization, communication and behaviour in the days of the examination.

**Purpose.** It lets auditors see what they need and lets the enterprise learn.

**What it includes.** One person who coordinates. Conversations at the workplace and not in the meeting room. Direct answers: “I do not know, I will find out” is a good one. Showing systems live instead of screenshots. Daily short exchange on open points. No arguments about findings that are correct. Factual contradiction where something has been misunderstood. Notes on questions that surprised the enterprise, because these are the most valuable result.

**Why it is needed.** Some managers answer for their employees, for fear of a wrong word. Auditors notice this immediately and ask more questions. An employee who explains calmly how they reversed a suggestion last week is worth more than any presentation by the head of the department.

<a id="sec_21_4_5"></a>

### 21.4.5 After the Certificate

**Definition.** Certification follow-up uses findings, surveillance audits and communication to maintain and develop the system.

**Purpose.** It prevents the certificate from becoming the end of the effort.

**What it includes.** Treatment of causes for each finding within the agreed period. Planning of extensions of the scope. Honest communication with standard, scope and year (<a href="ch10-ai-management-system.md#sec-ai-management-system">Chapter 10</a>). Use in tenders with an explanation of the limits. Yearly question to the board: which decisions were better because of the system? The possibility of giving back a certificate that no longer has any benefit. Preparation of the first surveillance audit through normal operation.

**Why it is needed.** Six months after the celebration, attention falls to its lowest point. The surveillance audit then finds unfinished measures and outdated reviews. The second year decides whether a management system was introduced or a project was completed.

**Example.** In stage two of the retailer’s audit, the auditor visited the service centre. They asked for the last case in which somebody had contradicted the copilot. The agent opened a conversation from the previous day and showed the correction, with the reason. Then they added: “On Fridays I often do not enter the reason, we have too much to do then.” The compliance lead turned pale. The auditor wrote a minor nonconformity and praised the openness in the closing meeting. The solution was a selection list with four reasons, which takes two seconds. Since then, 97% of corrections have a reason, including those on Fridays.

> [!WARNING]
>
> ### Common Pitfall
>
> Certification as a deadline. The sales department has promised the certificate for the first of June. Scope, risks and measures are now chosen so that the date can be kept. Communicate a period, decide on the date after the internal audit, and let the board accept a postponement before it is needed.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide on external confirmation of AI governance.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Certification according to ISO/IEC 42001 | Customers ask, existing certified system | Recognized; yearly effort and defined scope |
> | Independent assessment without certificate | Learning is the goal, or a special scope | Flexible and deep; little value in tenders |
> | Internal audit only | No external demand | Low cost; no independent outside view |

<a id="sec-post-market-monitoring"></a>

## 21.5 Post-Market Monitoring and Incidents

An assurance case ends on the day of release only on paper. Actual proof begins there. This section covers observation after the start, the handling of incidents and the duties to report. Technical detection and response are described in [Section 21.3 of the *Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch21-detection-response-ai.md#sec-ai-incidents).

At system level, the *AI Systems Architecture Handbook* covers limiting an incident, finding those affected and passing on the lesson in [Section 21.5](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch21-observability-and-production-evaluation.md#sec-incidents-learning). <a href="#fig-21-5">Figure 21.5</a> shows that a serious incident stops the use and preserves evidence first, and that the correction reaches past decisions and the people affected.



<a id="fig-21-5"></a>

![From observation to report, correction and learning](../../assets/diagrams/rendered/ch21-incidents.png)

*Figure 21.5: From observation to report, correction and learning*



<a id="sec_21_5_1"></a>

### 21.5.1 Monitoring as a Duty and a Benefit

**Definition.** Post-market monitoring is the systematic collection and evaluation of experience with an AI system after its release.

**Purpose.** It verifies whether the assumptions of the assessment hold in reality.

**What it includes.** For providers of high-risk systems, Article 72 of the <span data-source="eu-regulation-2024-1689">AI Act</span> requires a system and a plan for it. The amended regulation provides for guidance with a template from the Commission by September 2027. For deployers, monitoring according to the instructions is required, with information to the provider. For all other uses, it is sensible anyway: results, corrections, complaints, incidents, changes in the field of use. A plan with one page: what do we observe, how often, who evaluates it, and what triggers action?

**Why it is needed.** Before the start, there are 600 test cases, and afterwards there are 6,000 real ones a day. Reality is the larger test. It would be negligent not to look at its result. Most enterprises collect the data and do not evaluate it, because the evaluation was never assigned.

<a id="sec_21_5_2"></a>

### 21.5.2 What Counts as an AI Incident

**Definition.** An AI incident is an event in which the use of AI has caused harm, or could have caused it.

**Purpose.** The definition ensures that events are reported which would not count as an IT fault.

**What it includes.** Harm to people, rights, money or reputation. Wrong results in larger numbers. Discrimination. Exceeding of a mandate by an agent. Disclosure of data. Use for a forbidden purpose. Near misses count as well. The table shows classes. Reports are possible for everyone, in one minute, without blame. The AI Index 2026 of Stanford University counted 362 publicly documented incidents for 2025, after 233 in the previous year. The number that remain unknown is certainly larger.

<a id="tbl-21-4"></a>



Table 21.4: Classes of AI incident

| Class | Example | Reaction |
|:---|:---|:---|
| 1 Near miss | Wrong instruction, noticed in time | Weekly evaluation |
| 2 Limited | 40 customers receive wrong information | Correction in two days, information to customers |
| 3 Serious | Systematic disadvantage, large loss | Switch off, crisis team, board on the same day |
| 4 Reportable | Serious incident within the meaning of the law | As 3, plus report to the authority |



**Why it is needed.** The system runs, all servers are green, and the assistant has been giving wrong information about guarantees for a week. No technical definition of an outage fits. Without a separate class, the event lands with the service centre as “customer complaint, miscellaneous”. It was there that the retailer found eleven incidents of the previous year.

<a id="sec_21_5_3"></a>

### 21.5.3 Reporting to Authorities

**Definition.** Reportable incidents are events that must be notified to authorities within legal periods.

**Purpose.** Preparing for them prevents periods from expiring during clarification.

**What it includes.** Article 73 of the AI Act obliges providers of high-risk systems to report serious incidents. The general period is 15 days after becoming aware. It is ten days in the case of a death, and two for a widespread infringement or a serious disruption of critical infrastructure. Deployers of high-risk systems have a duty of their own under Article 26. They immediately inform the provider first, and then the importer or distributor and the market surveillance authority. For uses under Annex III, both duties apply from 2 December 2027. The Commission’s guidelines on this were still a draft in 2026. Other duties may apply at the same time, such as data protection with 72 hours or NIS2 with its first warning after 24 hours. One table shows all periods, recipients and responsible people.

**Why it is needed.** The period begins when the enterprise becomes aware, and not when it is certain. In the exercise at the retailer, it took four days until the legal department heard of the case. The clarification of who writes the report took another two. A form that is prepared and a person who is named save precisely these days.

<a id="sec_21_5_4"></a>

### 21.5.4 Correcting and Informing

**Definition.** Incident correction comprises stopping the effect, repairing consequences and informing those affected.

**Purpose.** It limits harm and restores trust.

**What it includes.** Order: stop, preserve evidence, determine extent, correct results, remove the cause. For AI, determining the extent is special. Which decisions were made with the faulty version? This requires records with version and result. Correction of decisions already made, not only of the system. Informing affected people in clear language, with a way to a person. Resumption only after a test with the triggering cases. A named person makes the decision.

**Why it is needed.** After a software error, a new version is installed, and the subject is closed. After an AI error, there may be 1,300 decisions in the world that were wrong. If the enterprise corrects only the system, the people with wrong decisions remain alone with them. They do not know that they were affected.

<a id="sec_21_5_5"></a>

### 21.5.5 Learning From Incidents

**Definition.** Incident learning examines causes without blame and transfers the results to other uses.

**Purpose.** It ensures that an error is paid for only once.

**What it includes.** A conversation within ten days with all participants. Questions about conditions and not about guilt: what made the error likely, and what delayed its discovery? Results: new test cases, changed controls, changed patterns. Search in the register for similar uses. A summary of one page, readable for all employees. A quarterly evaluation across all incidents. Exchange with other enterprises and public databases. Follow-up on whether the measures were effective.

**Why it is needed.** Every failure scenario in this book shows the same pattern. The technical cause was simple, and an organizational one had prepared it. Whoever repairs only the technical cause will experience the organizational one again, in another system and with a different appearance.

**Example.** After an update, the copilot recommended a guarantee period of 24 months for refurbished devices instead of twelve. An agent reported it after two days as a near miss. The search in the records showed 61 conversations with this statement. The retailer honoured the promise for these customers, at a cost of 4,300 euros. The conversation on the causes revealed that the test cases contained no refurbished devices, since this product group was new. The process for new product groups now contains the line “test cases for assistants”. It is maintained by category management and not by the AI team.

> [!WARNING]
>
> ### Common Pitfall
>
> Zero incidents as a success. A dashboard shows “0 AI incidents” for four quarters, and the board is satisfied. With 47 AI uses, this number means that nobody is reporting. Expect near misses, thank those who report them, and become suspicious when a busy use is silent for months.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where AI incidents are handled.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In the existing incident process, with an AI class | Established process, 24-hour service | One way for all; business knowledge must be added |
> | Own process of the AI team | Beginning, few cases | Competent; not reachable at night |
> | Security incident process | Attack or data disclosure suspected | Strong methods; quality errors do not fit well |

*Developed as a case:* [The first store agents](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/first-store-agents/index.html).

<a id="sec-first-certification-audit"></a>

## 21.6 Worked Example — Preparing the First Certification Audit

**Context and constraints.** The retailer had extended its management system to AI and planned a combined audit (<a href="ch10-ai-management-system.md#sec-ai-management-system">Chapter 10</a>). The scope comprised 14 uses in online trade and marketplace, nine of them elevated. The certification body had planned two days for stage one and six for stage two. Seven weeks remained. The compliance lead, the enterprise AI architect and one auditor from internal audit formed the preparation team. The board had set only one condition: no additional work for the service centre before the Christmas season.

**Alternatives considered.** The team discussed how to prepare.

<a id="tbl-21-5"></a>



Table 21.5: Options considered for preparing the certification audit

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Consultant prepares all documents | Little internal effort | Rejected: employees could not explain the content |
| Check all 14 uses completely | No surprises | Rejected: 90 days of work within seven weeks |
| Rehearsal with samples, as the auditors would do | Realistic, finds patterns | Chosen: five uses, 40 records each |



**Outcome.** An internal auditor from the finance area, who did not know the AI projects, played the examiner for three days. The rehearsal traced 200 records and included eleven conversations.

<a id="tbl-21-6"></a>



Table 21.6: Findings of the rehearsal and actions before the audit

| Subject | Finding in the rehearsal | Action before the audit |
|:---|:---|:---|
| Register | Two uses without a current owner | Owners named, cause: change of position |
| Evaluation | One threshold changed without a decision | Decision taken by the owner, with its actual date |
| Supervision | 31 suspicious records, see below | Disclosed, not repaired |
| Suppliers | Three contracts without notice period | Known gap, measure with date |
| Employees | Procedure for concerns unknown to four of eleven | Short information in team meetings |



<a href="#fig-21-6">Figure 21.6</a> shows that the 31 records created in one evening were marked and disclosed first, and that the audit still ended with four minor findings and no major one.



<a id="fig-21-6"></a>

![Preparation, disclosure and result of the first audit](../../assets/diagrams/rendered/ch21-retailer-audit.png)

*Figure 21.6: Preparation, disclosure and result of the first audit*



**Costs and measures.** The preparation took 34 days, and the audit itself cost 38,000 euros. The auditors found no major nonconformity and four minor ones. Three of the four were already on the retailer’s own list. The time to collect evidence for one use fell from five days to two hours. Most of it is now linked from the assurance cases. In the first surveillance audit, a year later, it was 40 minutes.

**Failure scenario.** On the second day of the rehearsal, the examiner sorted the supervision records of the call summaries by time of creation. For every week since April, a team leader was supposed to assess 20 summaries and enter the result. The entries were complete, with dates and values. Yet 31 entries in the sample of 40, all from June to September, had been created on one evening in November. So had all the others of these 16 weeks.

The team leader was not trying to hide a failure. In summer, a colleague had been ill, and the samples had not been taken. An e-mail from the project then announced: “All records must be complete by the 15th.” The team leader had understood this as an instruction. They listened to some old conversations and filled in plausible values. They had stayed until late at night for it. The values were probably even correct.

The preparation team discussed for a long time. Deleting the entries would have been a second falsification. Saying nothing was suggested by one participant and rejected by all others. The records were marked with their true date of creation and a note. In the opening meeting, the compliance lead told the auditors about them, before any question had been asked. The auditors examined the subject thoroughly for half a day, extended their sample and found no further cases. They considered a major nonconformity, since a control had failed for 16 weeks and no alarm had been raised. They rated it as minor for three reasons. It concerned one of 14 uses, the extended sample showed no second case, and the retailer had found and disclosed it itself. A discovery by the auditors would probably have ended differently.

Three things were changed. Records of supervision now carry a time stamp that cannot be altered, and later additions are marked automatically. A missing sample triggers a message after one week, and a deputy takes it over. And the sentence in the e-mail was replaced. It now reads: “Show us what is missing.” The team leader explains the case themselves in the training for new owners. They explain better than any guideline why an empty field is worth more than a wrong one.

> [!NOTE]
>
> ### Review Checklist — Assurance, Audit and Certification
>
> - □ Each use of an upper tier has an assurance case with claims, evidence and doubts.
> - □ The evidence could have turned out differently and has a date and a version.
> - □ For high-risk systems, role, procedure and schedule of the assessment are known.
> - □ Declarations of suppliers were compared with the enterprise’s own purpose.
> - □ Internal audit examines governance, applications and the completeness of the register.
> - □ Findings are traced to causes, and effects are examined later.
> - □ Records arise during work and carry an unalterable time.
> - □ Employees may answer honestly and know how to raise concerns.
> - □ AI incidents have classes, a reporting channel and prepared periods.
> - □ Decisions affected by an incident are found and corrected.

<a id="sec_21_7"></a>

## 21.7 Chapter Review

<a id="sec_21_7_1"></a>

### 21.7.1 Key Takeaways

- An assurance case connects a claim with an argument, evidence and doubts.
- Good evidence is evidence that could have failed.
- Conformity assessment is mainly a duty of providers, and deployers must verify that it fits.
- Audits at the governance, model and application layers answer different questions.
- Preparation makes the actual state examinable and never embellishes it.
- Zero reported incidents usually means that nobody is reporting.
- Correcting a system is not enough when it has already made decisions about people.

<a id="sec_21_7_2"></a>

### 21.7.2 Review Questions

1.  How does strong evidence differ from weak evidence for the claim that people supervise effectively (<a href="#sec-assurance-case">Section 21.1</a>)?
2.  What must a deployer compare before relying on a declaration of conformity (<a href="#sec-conformity-assessment">Section 21.2</a>)?
3.  Why does the statement “the model was audited” say little about an application (<a href="#sec-internal-audit-ai">Section 21.3</a>)?
4.  Which rule applies to records that are missing before an audit, and why (Sections <a href="#sec-certification-management-system">21.4</a> and <a href="#sec-first-certification-audit">21.6</a>)?
5.  Which additional step does the correction of an AI incident need compared with a software error (<a href="#sec-post-market-monitoring">Section 21.5</a>)?

<a id="sec_21_8"></a>

## 21.8 Further Reading

<!-- library:further-reading ch21 -->

- ISO/IEC 42001:2023. *Information Technology — Artificial Intelligence — Management System*.
- ISO/IEC 42006:2025. *Requirements for Bodies Providing Audit and Certification of Artificial Intelligence Management Systems*. 2025.
- EN 18286:2026. *Artificial Intelligence — Quality Management System for EU AI Act Regulatory Purposes*. CEN and CENELEC.
- Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act), as amended by Regulation (EU) 2026/1744 (Digital Omnibus on AI).
- The Institute of Internal Auditors. *The IIA’s Artificial Intelligence Assurance Framework*. 15 December 2026.
- ISACA. *Artificial Intelligence Audit Toolkit*. 2024.
- Raji, I. D. et al. “Closing the AI Accountability Gap: Defining an End-to-End Framework for Internal Algorithmic Auditing”. *FAT\* ’20*, 2020.
- Mökander, J., Schuett, J., Kirk, H. R. and Floridi, L. “Auditing Large Language Models: A Three-Layered Approach”. *AI and Ethics*, 2023.
- Mitchell, M. et al. “Model Cards for Model Reporting”. *Proceedings of the Conference on Fairness, Accountability, and Transparency (FAT\*)*, 2019.
- Stanford Institute for Human-Centered AI. *Artificial Intelligence Index Report 2026*. April 2026.
- AICPA. *Trust Services Criteria for Security, Availability, Processing Integrity, Confidentiality, and Privacy*. 2017, revised points of focus 2022.
- ISO 22361:2022. *Security and Resilience — Crisis Management — Guidelines*.

<!-- /library -->

---

← [20. Architecture Governance for AI](ch20-architecture-governance-for-ai.md) · [Contents](../../README.md) · [22. Metrics and Board Reporting](ch22-metrics-and-board-reporting.md) →
