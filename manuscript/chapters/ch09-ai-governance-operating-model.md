← [8. Workforce, Skills and Change](ch08-workforce-skills-and-change.md) · [Contents](../../README.md) · [10. The AI Management System](ch10-ai-management-system.md) →

<a id="sec-ai-governance-operating-model"></a>

# 9. AI Governance Operating Model

Rules do not govern. People do, when they know what they may decide, when they have the time to do it and when somebody checks the result. Many enterprises have an AI policy, an ethics statement and a committee. They still cannot answer a simple question: who can stop this system today? This chapter designs the organization behind the answer. It begins with the mandate, which must come from the top. It assigns decisions to bodies and roles, and keeps their number small. It separates those who build, those who challenge and those who assure. It compares central, federated and hybrid models, and connects AI with the governance that already exists, because few enterprises need another parallel structure. The final example sets up the retailer’s AI governance board, from its first agenda to a mistake that internal audit discovered.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - An AI committee exists, and nobody can list the decisions that it takes.
> - Responsibility for AI moves between IT, legal, risk and the business.
> - The people who approve AI systems also helped to build them.
> - Domains ask for freedom and the centre asks for control, and both have good arguments.
> - AI reviews duplicate the work of security, privacy and architecture boards.

> [!TIP]
>
> ### Key Takeaway
>
> Start with decisions and assign each one to a role before creating a body. Keep accountability in the business and challenge independent. Decide centrally only what must be common. Extend existing governance wherever it works, and measure governance by the quality and speed of its decisions.

<a id="sec-mandate-accountability"></a>

## 9.1 Mandate and Accountability

Governance without a mandate is advice. This section describes where authority over AI comes from and how it reaches the people who need it. It also explains why accountability cannot be delegated along with the work.

For engineering teams, the *AI Software Engineering Handbook* covers the accountability of author, reviewer and owner for generated work in [Section 4.3](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-accountability-generated-work). <a href="#fig-9-1">Figure 9.1</a> shows that mandate and limits flow down from the governing body, while accountability flows back up the same chain.



<a id="fig-9-1"></a>

![Mandate flows down, and accountability flows back](../../assets/diagrams/rendered/ch09-mandate.png)

*Figure 9.1: Mandate flows down, and accountability flows back*



<a id="sec_9_1_1"></a>

### 9.1.1 The Role of the Governing Body

**Definition.** The governing body is the group at the top of the enterprise, usually the board of directors. It answers for the conduct of the whole.

**Purpose.** It sets the direction and the limits for AI, and it ensures that both are respected.

**What it includes.** Approval of the ambition and the risk appetite (<a href="ch02-ai-strategy-and-ambition.md#sec-ai-strategy-and-ambition">Chapter 2</a>). A decision on who is accountable in the management. Regular information about value, risk and incidents. ISO/IEC 38507:2022 addresses these bodies directly. According to its approach, the governing body remains accountable for the use of AI through its whole life. It should check whether existing governance is still adequate, because AI changes how decisions are made and how fast. Knowledge matters too: at least one member should be able to ask a second question.

**Why it is needed.** Boards sometimes treat AI as an operational matter until the first public incident. They then discover that an algorithm has acted in the name of the enterprise for two years. The question “what are we willing to let machines decide?” belongs to the people who represent the enterprise.

<a id="sec_9_1_2"></a>

### 9.1.2 One Accountable Executive

**Definition.** The accountable executive is the member of the management who answers to the governing body for the governance of AI.

**Purpose.** It gives AI one address in the management and ends the search for responsibility.

**What it includes.** A named person with a written mandate, resources and access to the governing body. A distinction between two duties. One executive answers for value and strategy, and another for the system of governance. In a small enterprise, one person may hold both, if the conflict is known and controlled. The duty to report bad news. A deputy. Enough time: a mandate added to five others is a title.

**Why it is needed.** Shared responsibility works well for success. After a failure, a committee has no telephone number. With one accountable executive, the governing body knows whom to ask, and teams know who can settle a conflict. The NIST AI Risk Management Framework makes the same point: executive leadership takes responsibility for decisions about AI risks.

<a id="sec_9_1_3"></a>

### 9.1.3 Business Ownership of Uses

**Definition.** Business ownership means that the person who benefits from a use also answers for its results and its effects.

**Purpose.** It connects the power to decide on a use with the duty to bear its consequences.

**What it includes.** One owner per use, in the business and not in IT. Duties: confirm the purpose, accept the thresholds, provide supervision, react to incidents, propose retirement. The right to receive the information necessary for this. A successor when the owner moves on, confirmed in the register. A limit on the number of uses per owner, since one person cannot seriously answer for fifteen.

**Why it is needed.** Technical teams can explain how a system works. They cannot decide whether a 3% error rate is acceptable to customers, and they should not be asked to. Without a business owner, this decision is still taken. It is taken silently, by the person who sets the default value.

<a id="sec_9_1_4"></a>

### 9.1.4 Accountability Cannot Be Outsourced

**Definition.** Accountability remains with the enterprise that uses an AI system, even if a supplier has developed, trained or operates it.

**Purpose.** It prevents responsibility from disappearing along the supply chain.

**What it includes.** Tasks may be transferred to suppliers, together with duties, evidence and penalties. The answer to customers, employees and authorities stays with the enterprise. The same applies inside the enterprise: a shared platform takes over tasks, and the owner of the use remains accountable for the use. Law distributes additional duties between providers and deployers, as <a href="ch11-ai-regulatory-landscape.md#sec-ai-regulatory-landscape">Chapter 11</a> explains. Contracts must provide the information that the enterprise needs to fulfil its own part.

**Why it is needed.** “The supplier guarantees fairness” is a frequent sentence in procurement documents. The supplier has tested the product with its own data and does not know the enterprise’s applicants. If a group is treated unfairly, the letter from the lawyer will not be addressed to the supplier.

<a id="sec_9_1_5"></a>

### 9.1.5 A Charter of One Page

**Definition.** The AI governance charter is the document that records the mandate, the bodies, the decisions and the limits of AI governance.

**Purpose.** It makes authority visible to everybody and allows it to be challenged.

**What it includes.** The reason for the mandate and the name of the person who gave it. The scope. The central decisions, listed individually. The composition and rhythm of the board. Escalation, with times. The rights of the governance functions, including the right to stop a system. A date on which the charter expires unless it is renewed. Everything else, such as procedures and templates, lives in other documents that can change without the board.

**Why it is needed.** Long charters describe an ideal organization and are read once. A page can be shown in a dispute. The expiry date is useful in particular. After two years, some decisions will no longer need a central body, and somebody has to ask the question.

**Example.** The retailer tested its mandate with one question put to nine managers: who can switch off the order assistant on a Sunday? It received six different answers, and three people named each other. The charter now gives three roles this right without prior approval: the business owner, the supervisor on duty and the head of security operations. Each must inform the accountable executive within an hour. The right has been used twice since then, both times correctly.

> [!WARNING]
>
> ### Common Pitfall
>
> Governance from the middle. An enthusiastic team writes principles, creates a review process and invites others to take part. Nobody has authorized it. It works until the first important project says no. Obtain the mandate first, even if this takes two months, and use the time to collect the decisions that are missing.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the executive who answers for AI governance.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Chief risk or compliance officer | Regulation and trust are the main concerns | Independent and credible; may see value too late |
> | Chief information, data or technology officer | Platforms and data dominate | Close to systems; conflict between building and controlling |
> | Chief operating officer or business executive | AI changes the core of the business | Strong authority; needs an independent challenger beside it |

<a id="sec-bodies-roles-decision-rights"></a>

## 9.2 Bodies, Roles and Decision Rights

The design of an operating model begins with a list of decisions. Bodies and roles follow from it. The reverse order is more common, and it produces committees in search of a purpose. This section keeps to the first order. <a href="#fig-9-2">Figure 9.2</a> shows that most decisions go to one role, and that a board is created only for the few decisions that need one enterprise answer.



<a id="fig-9-2"></a>

![From the list of decisions to roles, and only then to bodies](../../assets/diagrams/rendered/ch09-decisions.png)

*Figure 9.2: From the list of decisions to roles, and only then to bodies*



<a id="sec_9_2_1"></a>

### 9.2.1 The Decision List

**Definition.** The decision list contains the recurring decisions about AI, with the person who decides, those who are heard and those who are informed.

**Purpose.** It makes governance concrete enough to be tested with a real case.

**What it includes.** Between twenty and forty decisions, collected from the four decision points of the lifecycle, from policies and from incidents. For each: one role that decides, the roles that must be heard, a maximum time and the evidence required. The table shows an extract. Decision matrices in general are described in [Section 18.1 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch18-enterprise-architecture-governance.md#sec-governance-structures).

<a id="tbl-9-1"></a>



Table 9.1: An extract of the decision list

| Decision | Decides | Must be heard | Time |
|:---|:---|:---|:---|
| Fund a use | Portfolio owner | Finance, architect | Next review |
| Confirm the risk tier | Domain AI lead | Risk specialist for the two upper tiers | 5 days |
| Release an elevated use | Business owner | Evaluation lead, security | 5 days |
| Release a high-risk use | AI governance board | Owner, legal, privacy, employee representatives | Next meeting |
| Approve a model for the platform | AI governance board | Platform, security, legal | 10 days |
| Pause a system | Owner, supervisor or security operations | Nobody before, executive afterwards | Immediately |



**Why it is needed.** A chart with boxes does not show what happens on Tuesday. A decision list does. When several roles believe that they decide the same thing, the list reveals it in an hour. In a project, the same discovery costs weeks.

<a id="sec_9_2_2"></a>

### 9.2.2 The AI Governance Board

**Definition.** The AI governance board is the body that takes the few AI decisions which must be made jointly and for the whole enterprise.

**Purpose.** It brings together the perspectives that no single function has.

**What it includes.** Five to nine members with authority to commit their functions: business, technology, risk, legal or privacy, security, human resources. A chair without a direct interest in the individual uses. Its own list of decisions, with nothing else on the agenda. Documents a week in advance, a decision in the meeting and a reason in the minutes. A way to decide urgent matters between meetings. Guests who present their use and then leave.

**Why it is needed.** Some questions have no single owner. Whether a model from a certain country may process customer data concerns law, security, cost and reputation. A board answers it once for all projects. If the board begins to discuss prompts, it has lost its purpose and everyone else has lost two hours.

<a id="sec_9_2_3"></a>

### 9.2.3 Ethical Advice

**Definition.** Ethical advice is a structured opinion on questions of value that remain open when all legal requirements are fulfilled.

**Purpose.** It helps decision-makers with cases in which “allowed” and “right” are different.

**What it includes.** A small panel with internal and external members, or a specialist whom the board can consult. Real cases and not general principles. A written opinion with arguments for and against. The decision remains with the accountable role, which explains any departure from the advice. In *Ethical Machines*, Reid Blackman argues that ethical risk can be managed systematically like other risks. For that, statements must be specific enough to guide decisions.

**Why it is needed.** The members of a governance board represent functions, and none of them represents the customer whose complaint was sorted as unimportant. Somebody has to speak for people who are not present. A panel without real cases, on the other hand, writes essays. Its influence should be measured by the decisions that it changed.

<a id="sec_9_2_4"></a>

### 9.2.4 Roles in the Domains

**Definition.** Domain roles are the people in business units who apply AI governance in daily work.

**Purpose.** They bring decisions close to the knowledge that they require.

**What it includes.** The domain AI lead, who confirms tiers, helps owners and keeps the register current. The business owners of uses. Supervisors. Contact people for data and policies. For all of them: a share of working time, access to training and a direct line to the hub. Regular exchange between the domains, in which cases are compared and not only reported.

**Why it is needed.** Without domain roles, every question travels to the centre and returns after two weeks. With them, most questions are answered by a colleague in the same corridor. The centre receives the difficult ones, and it can see from the comparison of cases whether domains apply the rules in the same way.

<a id="sec_9_2_5"></a>

### 9.2.5 Escalation

**Definition.** Escalation is the defined route for a decision that a role cannot or may not take alone.

**Purpose.** It resolves disagreements at a predictable speed and without damage to relationships.

**What it includes.** Triggers: disagreement between owner and specialist, an exception from a rule, a new kind of risk, a missed deadline. The next level, with a maximum time for each. A description of the disagreement written jointly by both sides on one page. The rule for the meantime: the system stays as it is, or is paused, depending on the tier. A yearly evaluation of all escalations, because repeated ones point to an unclear rule.

**Why it is needed.** In organizations without a route, disagreements are settled by persistence or by acquaintance. People then avoid raising them. A written route makes disagreement normal. “We see this differently, so it goes to the board on Thursday” is a calm sentence.

**Example.** The retailer began with the 34 decisions that its architect had collected (<a href="ch01-enterprise-ai-foundations.md#sec-enterprise-ai-foundations">Chapter 1</a>). Nine went to the board. The group then tested the list with three past cases. In the case of the candidate score, the list failed: no role was responsible for a feature that a supplier had activated by itself. A thirty-fifth decision was added, “accept or refuse a new AI feature in an existing product”, and assigned to the owner of the product. It has become the most frequent decision on the entire list.

> [!WARNING]
>
> ### Common Pitfall
>
> A matrix with several people who decide. To avoid conflict, the table shows three functions as responsible for the same approval. Each waits for the others, and the project waits for all. Allow only one decider per row. If two are really necessary, there are two decisions.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the form of the central body.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | New AI governance board | AI affects many functions, rules are new | Visible and focused; risk of a parallel structure |
> | Permanent agenda item in an existing board | Few uses, a functioning risk or architecture board | Little effort; AI competes with other topics |
> | Accountable executive with advisers | Small enterprise | Fast; needs documented reasons and an outside view |

<a id="sec-three-lines-challenge"></a>

## 9.3 Three Lines and Independent Challenge

People who build something believe in it. This is a condition for good work and a reason for having someone else examine it. This section applies the established three lines model to AI. It pays special attention to the difficulty of being both helpful and independent. <a href="#fig-9-3">Figure 9.3</a> shows that the second line supports and challenges the first, while internal audit reports independently to the governing body.



<a id="fig-9-3"></a>

![Three lines for AI, with separate reporting to the governing body](../../assets/diagrams/rendered/ch09-three-lines.png)

*Figure 9.3: Three lines for AI, with separate reporting to the governing body*



<a id="sec_9_3_1"></a>

### 9.3.1 The Three Lines Applied to AI

**Definition.** The <span data-source="iia-2026-three-lines-model">Three Lines Model</span> of the Institute of Internal Auditors, revised in 2020 and restated for boards in July 2026, distinguishes three kinds of role. Some deliver and manage risk, some support and challenge, and internal audit assures independently.

**Purpose.** It clarifies who manages AI risk, who questions the result and who assures the governing body.

**What it includes.** The table shows the assignment for AI. The model does not describe three stations in sequence. All lines work at the same time, and responsibility for managing risk stays with the first.

<a id="tbl-9-2"></a>



Table 9.2: The three lines applied to AI

| Line | AI roles | Typical question |
|:---|:---|:---|
| First: deliver and manage | Business owners, product teams, platform, supervisors | Does our system stay within its limits? |
| Second: support and challenge | AI risk, privacy, security, evaluation methods | Is the assessment complete, and do we agree with it? |
| Third: assure | Internal audit | Does the governance work as described? |



**Why it is needed.** Without the distinction, control is either missing or multiplied. Teams assume that “risk” has examined the system, and risk assumes that the team has. Or four functions ask the same questions. The model provides a common language that auditors and boards already understand.

<a id="sec_9_3_2"></a>

### 9.3.2 Effective Challenge

**Definition.** Effective challenge is critical examination by people who are competent, independent and influential enough to change something.

**Purpose.** It makes the second line more than a signature under the work of the first.

**What it includes.** The three conditions in the definition come from the supervision of banks, where models have been examined for decades. The guidance of the American banking supervisors of April 2026, which replaced SR 11-7, retains the principle. It explicitly excludes generative and agentic AI, so it cannot simply be copied. The idea transfers well. For AI, challenge includes own tests with own cases, questions about the purpose, and a written opinion with a consequence. The team must answer every finding.

**Why it is needed.** Competence without influence produces reports. Influence without competence produces resistance. Independence without both produces polite questions about documents. If a second line has never delayed a release, either the teams are perfect or the challenge is not effective.

<a id="sec_9_3_3"></a>

### 9.3.3 Help Without Losing Independence

**Definition.** The separation of help and review ensures that nobody examines work which they have designed or written themselves.

**Purpose.** It allows scarce specialists to support teams without destroying the value of their judgement.

**What it includes.** A simple rule: whoever helps with a use does not review that use. Two people or two functions that alternate, such as privacy and risk. In small organizations, an external reviewer for the highest tier. A note in the record that states who helped and who reviewed. General help, such as training, templates and examples, does not count as participation. The Three Lines Model permits combined roles, provided that independence is preserved where it matters.

**Why it is needed.** AI specialists are few, so the only person who can write a good impact assessment is often asked to approve it. The temptation is understandable, and the result is worthless at the moment when it is needed. An auditor will find it with one question: who wrote this?

<a id="sec_9_3_4"></a>

### 9.3.4 Internal Audit of AI

**Definition.** Internal audit examines independently whether the governance, the risk management and the controls for AI are suitable and effective.

**Purpose.** It gives the governing body a view that does not depend on the management.

**What it includes.** Audits of the system of governance, for instance the completeness of the inventory. Samples of individual uses, followed from the idea to the operation. Direct reporting to the governing body. Knowledge about AI, developed internally or obtained for specific audits. A programme based on risk, coordinated with external audits and certification. Audit may advise during the design of the governance, and it does not take decisions there. <a href="ch21-assurance-audit-and-certification.md#sec-assurance-audit-certification">Chapter 21</a> treats assurance in depth.

**Why it is needed.** The first and the second line know what should happen. Audit looks at what happened. It takes three systems at random and asks for the evidence. This simple method regularly finds what no report has mentioned, because no reporting line had an interest in looking there.

<a id="sec_9_3_5"></a>

### 9.3.5 Proportion

**Definition.** Proportion means that the intensity of challenge follows the risk tier, and that small enterprises combine roles without giving up the principle.

**Purpose.** It keeps the three lines affordable and credible.

**What it includes.** Minimal uses: self-assessment by the owner, with samples by the second line. Elevated uses: review of evidence by one specialist. High-risk uses: own tests by the second line and a decision by the board. In small enterprises, one person may cover several second-line topics, and an external auditor may take the third line. What must remain is the distance between the person who benefits and the person who judges.

**Why it is needed.** A model designed for banks can paralyse a company with 200 employees. The alternative is not to do without challenge. A competent person from another department, with real cases and the right to say no, achieves more in an hour than three functions on paper.

**Example.** The retailer’s second line consisted of two people for AI risk and one for privacy. In the first year they reviewed all 23 uses in the upper two tiers. Reviews took four weeks on average, and domains complained. The team analysed its own findings. In 15 reviews, the only finding had been a missing test set or a missing owner. These two points became an automatic check in the register. The specialists then concentrated on eight uses a year, with tests of their own. In one of them, they found that the copilot revealed employee discounts to customers.

> [!WARNING]
>
> ### Common Pitfall
>
> The second line as the author. To accelerate a project, the risk team writes the assessment, defines the controls and then approves them. Everybody praises the cooperation. The enterprise has lost its second opinion without noticing it. Let specialists explain and give examples, and let the owner write.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to organize independent challenge.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Dedicated AI risk team | Many uses in the upper tiers | Deep knowledge; expensive and hard to recruit |
> | Extended existing functions | Strong privacy, security or model risk functions | Uses existing authority; needs training and one coordinator |
> | Peer review between domains | Few high-risk uses, mature domains | Learning across domains; weaker independence, so audit must sample |

<a id="sec-central-federated-hybrid"></a>

## 9.4 Central, Federated and Hybrid Governance

Every large enterprise discusses the right degree of centralization, and AI has reopened the discussion. The answer differs by type of decision. This section offers criteria, describes the common models and explains how authority can move over time. <a href="#fig-9-4">Figure 9.4</a> shows that authority moves from the centre to a domain only when its conditions are met, and that it can be withdrawn.



<a id="fig-9-4"></a>

![Authority moves outward as domains prove that they can use it](../../assets/diagrams/rendered/ch09-federation.png)

*Figure 9.4: Authority moves outward as domains prove that they can use it*



<a id="sec_9_4_1"></a>

### 9.4.1 Three Models

**Definition.** A central model decides in one place, a federated model decides in the domains, and a hybrid model divides decisions by type.

**Purpose.** The comparison helps an enterprise to choose consciously instead of following the loudest unit.

**What it includes.** The table compares the models. Most enterprises arrive at the hybrid. It is described poorly by a percentage and well by a list: this decision here, that one there.

<a id="tbl-9-3"></a>



Table 9.3: Central, federated and hybrid AI governance

| Aspect | Central | Federated | Hybrid |
|:---|:---|:---|:---|
| Rules and tiers | Centre | Each domain | Centre |
| Choice and design of uses | Centre | Domain | Domain |
| Platform | One | Several | One, with extensions |
| Review of upper tiers | Centre | Domain | Centre or independent peer |
| Main weakness | Waiting times | Inconsistency | Unclear borders |



**Why it is needed.** Enterprises often move from one extreme to the other. An incident leads to centralization, and the resulting queue leads to liberation. Each swing costs a year. A division by decision type is less elegant, and it stays stable when people change.

<a id="sec_9_4_2"></a>

### 9.4.2 Criteria for the Centre

**Definition.** Criteria for the centre are the conditions under which a decision should be taken once for all.

**Purpose.** They limit central authority to cases in which it creates more value than delay.

**What it includes.** Four conditions, any one of which is sufficient. A wrong local decision would harm other units or the enterprise as a whole. The law or the governing body requires one answer. The decision is expensive to prepare and equal for all, such as the examination of a model supplier. Common choices create a benefit through scale. If none applies, the decision belongs to the domain. The burden of proof lies with the centre.

**Why it is needed.** “For consistency” is the usual argument for centralization, and it proves too much. Consistency has a price in waiting and in lost responsibility. It is worth the price for risk tiers. It is not worth it for the tone of an internal assistant in the warehouse.

<a id="sec_9_4_3"></a>

### 9.4.3 Minimum Rules for Domains

**Definition.** Minimum rules are the few obligations that every domain must fulfil, however independent it is.

**Purpose.** They make freedom possible, because they protect what all have in common.

**What it includes.** Register every use. Apply the common tiers. Use the approved models through the gateway, or request an exception. Respect the red lines. Report incidents within the agreed time. Provide evidence in the common format. Everything else is a recommendation and is marked as such. The rules fit on one page, and the common platform fulfils several of them automatically.

**Why it is needed.** Domains can accept six rules that they understand. If they receive sixty, they will follow the ones that are checked. The distinction between duty and recommendation needs discipline from the centre, since every specialist believes that their own topic is a duty.

<a id="sec_9_4_4"></a>

### 9.4.4 Earning Authority

**Definition.** Earned authority is the stepwise transfer of decisions to a domain that has shown it can take them well.

**Purpose.** It gives domains a reason to improve and the centre a safe way to let go.

**What it includes.** Published conditions: trained AI lead, complete register, results of samples, incidents handled properly. A transfer for specific decisions, for example the release of elevated uses. Samples by the centre afterwards, with decreasing frequency. Withdrawal under equally clear conditions. A visible status for each domain, without a ranking.

**Why it is needed.** Domains differ. Customer service may have run AI for three years, while logistics is beginning. A uniform rule is too strict for one or too loose for the other. Earned authority treats them differently for a reason that both can see.

<a id="sec_9_4_5"></a>

### 9.4.5 Groups, Countries and Acquisitions

**Definition.** Governance across legal entities applies the common rules to companies with their own management, law and history.

**Purpose.** It protects the group without ignoring local duties and circumstances.

**What it includes.** A clear statement on which rules apply in the entire group. Local additions for national law, collective agreements or sector rules. A person in each company who is accountable for AI. For acquisitions: an inventory in the first hundred days, red lines from the first day, and other rules in stages. Joint ventures and franchise partners through contracts. A register that can show results by company and by country.

**Why it is needed.** The parent company’s reputation does not stop at the border of a legal entity. An acquired business may use a tool that the group has prohibited, and customers will see only one brand. On the other hand, a rule from the head office may violate local law. Somebody has to know both.

**Example.** The retailer measured how long decisions took in the first year. The release of an elevated use took 26 days, of which 19 were spent waiting for the central risk specialists. The board allowed domains with a trained lead and three samples without serious findings to use their own reviewer. Customer service qualified first and logistics followed after five months. Human resources did not apply, because its uses are mostly high-risk. The median fell to nine days. In the first ten samples, the central team agreed with nine decisions and discussed the tenth with the domain.

> [!WARNING]
>
> ### Common Pitfall
>
> Hybrid as a word for undecided. The presentation shows a circle in the centre and circles around it, and everyone nods. Nobody has said which decisions belong where. Replace the picture with the decision list. If two units still claim the same row, the model has not been decided.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the starting point for the distribution of authority.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central, with planned transfer | Little experience, rules are new | Consistent start; the transfer must have dates |
> | Hybrid from the beginning | Some domains are already experienced | Fast for the strong; needs a precise decision list |
> | Federated with minimum rules | Holding with independent companies | Respects autonomy; needs strong assurance and a common register |

<a id="sec-integrating-ai-governance"></a>

## 9.5 Integrating AI into Existing Governance

Enterprises already govern investment, architecture, security, privacy, data, procurement and risk. AI touches all of them. Adding an eighth structure beside the seven is the most visible solution and usually the worst. This section shows how to connect AI with what exists and what remains to be added.

At system level, the *AI Systems Architecture Handbook* covers the evidence file that a system team hands over in [Section 22.5](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch22-system-governance-and-evidence.md#sec-handing-over-evidence). <a href="#fig-9-5">Figure 9.5</a> shows that a use passes through the existing processes with AI questions added, and that only three elements are new.



<a id="fig-9-5"></a>

![One route for a use through existing governance, with AI questions added](../../assets/diagrams/rendered/ch09-integration.png)

*Figure 9.5: One route for a use through existing governance, with AI questions added*



<a id="sec_9_5_1"></a>

### 9.5.1 A Map of Existing Governance

**Definition.** The governance map shows existing bodies and processes with their decisions, evidence and rhythm.

**Purpose.** It reveals which AI questions already have a home and which do not.

**What it includes.** For each process: its trigger, its questions, its documents and its duration. A comparison with the AI decision list. The result usually falls into three parts: covered, covered with an additional question, and missing. Missing are often the supervision of behaviour after release, the assessment of effects on people and the control of features that suppliers activate. Relations between governance frameworks are described in [Section 18.5 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch18-enterprise-architecture-governance.md#sec-governance-integration).

**Why it is needed.** AI programmes tend to rebuild from the beginning, because their members do not know what procurement already does. Teams then answer the question about data storage for the fourth time. An afternoon with the owners of the seven processes avoids a year of duplication.

<a id="sec_9_5_2"></a>

### 9.5.2 One Route for the Team

**Definition.** One route means that a delivery team goes through governance once, with one record, although several functions are involved.

**Purpose.** It places the coordination effort on governance and not on the team.

**What it includes.** One use record that all functions read and complete. Questions asked once and used by everybody. Functions that work in parallel and not one after another. One person who coordinates the answers. One date for the result. For lower tiers, most questions are answered by the platform and by standard solutions, so that no specialist is needed.

**Why it is needed.** From inside, each function sees a short form. The team sees seven. In the sum, governance then costs more time than development, and the clever teams learn to avoid it. The route should be designed by someone who has followed one team from the idea to the release.

<a id="sec_9_5_3"></a>

### 9.5.3 AI Questions in Existing Processes

**Definition.** AI questions are the few additions that make an existing process suitable for AI.

**Purpose.** They use familiar processes and their authority for a new topic.

**What it includes.** The table lists proven additions. Each has an owner in the existing function, who receives training for it. The AI hub supplies examples and helps with the first cases.

<a id="tbl-9-4"></a>



Table 9.4: AI questions added to existing processes

| Existing process | Added AI question | Owner |
|:---|:---|:---|
| Procurement | Does the product contain AI, or will it? Who may activate it? | Buyer |
| Architecture review | Which tier, pattern and approved model? | Architect |
| Security review | Can content influence the system’s actions? | Security |
| Privacy assessment | Is personal data used in prompts, logs or evaluation? | Privacy |
| Change management | Does the change require a new evaluation? | Service owner |
| Incident management | Was the behaviour wrong although the system was available? | Operations |
| Risk register | Which AI risks exceed the appetite? | Risk |



**Why it is needed.** A question in a process that everybody uses reaches more uses than a new process that nobody knows. The procurement question found six AI features at the retailer in the first quarter, before the contracts were signed. No AI review would have been informed of them.

<a id="sec_9_5_4"></a>

### 9.5.4 What Is Truly New

**Definition.** Truly new elements are the governance tasks for which no existing process is suitable.

**Purpose.** It concentrates the effort of building on the small part that requires it.

**What it includes.** Risk tiers for uses of AI. An inventory of uses instead of applications. Impact assessment for people and groups (<a href="ch13-ai-risk-and-impact-assessment.md#sec-ai-risk-impact-assessment">Chapter 13</a>). Evaluation as evidence for release and for operation. Decision on levels of authority for machines (<a href="ch07-ai-in-the-business-architecture.md#sec-ai-business-architecture">Chapter 7</a>). Supervision of the behaviour of agents (<a href="ch19-enterprise-agent-architecture.md#sec-enterprise-agent-architecture">Chapter 19</a>). An agreed answer when a supplier changes a model. Each new element starts small and is assigned to an existing function as soon as possible.

**Why it is needed.** The list is short, and this is good news. An enterprise that knows it can invest its limited attention in seven topics instead of a complete new system. It also becomes easier to explain to a sceptical executive why AI needs anything new at all.

<a id="sec_9_5_5"></a>

### 9.5.5 Measuring Governance Itself

**Definition.** Governance measures show whether the operating model takes good decisions at an acceptable speed.

**Purpose.** They allow governance to improve and to justify its cost.

**What it includes.** Time to a decision, by type and tier. The share of decisions taken at the intended level. Uses found outside the process. Findings that recur. Incidents in which governance had seen the risk, and those in which it had not. The opinion of teams, asked twice a year with three questions. A yearly review in which at least one rule is removed. Signs of healthy governance are described in [Section 18.6 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch18-enterprise-architecture-governance.md#sec-governance-effectiveness).

**Why it is needed.** Governance measures everybody except itself. Its costs appear in other people’s projects, and no report adds them up. A function that reports its own waiting times and removes its own rules earns the right to insist on the remaining ones.

**Example.** The retailer followed one use, the invoice reader, through its old processes. It had answered 143 questions in five forms, and 61 of them were duplicates. Together with the owners of the processes, the architect reduced them to 48 questions in one record. For a minimal use, 11 of them apply. The security team resisted at first, because its form had been certified. It agreed when the auditors confirmed that they needed the answers and not the form.

> [!WARNING]
>
> ### Common Pitfall
>
> AI governance as an island. A new office with its own forms, its own tool and its own vocabulary examines everything called AI. Projects describe themselves as “analytics” to avoid it. Security and privacy continue to ask their own questions. Integrate first and add second.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to connect AI with existing governance.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Add questions to existing processes | Processes work and have authority | Quick and widely accepted; needs one coordinator |
> | Separate AI process with links | Existing processes are weak or very slow | Complete control of quality; duplication and avoidance |
> | Integrated management system | Several certified standards | One system for all disciplines; larger effort at the start (<a href="ch10-ai-management-system.md#sec-ai-management-system">Chapter 10</a>) |

<a id="sec-setting-up-board"></a>

## 9.6 Worked Example — Setting Up the AI Governance Board

**Context and constraints.** After the scoping work, the retailer had a list of 34 decisions, nine of them central, and nobody to take them. Seventeen belonged to the domains, and eight stayed with security, privacy or data governance. The executive committee wanted a board within eight weeks. It set three conditions: no new full-time positions, no more than two hours a month for its members, and no delay for uses that were already funded. The chief risk officer was asked to chair it. The chief operating officer remained responsible for the AI strategy.

**Alternatives considered.** The committee discussed the form of the central body.

<a id="tbl-9-5"></a>



Table 9.5: Options considered for the central governance body

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Extend the architecture board | Exists and works | Rejected: no authority over people, law or suppliers |
| AI committee with all 14 department heads | Everybody involved | Rejected: too large to decide |
| Small board with a decision list | Fast, clear | Chosen, with yearly renewal of its charter |



**Outcome.** The charter has one page. The board has seven members. The chief risk officer is the chair. The others are the chief architect and the heads of data, customer operations, human resources, legal and privacy, and security. The enterprise AI architect prepares the meetings. A representative of the works council attends when a use affects employees. Internal audit receives all documents and does not vote. The nine central decisions form the entire agenda.

<a id="tbl-9-6"></a>



Table 9.6: The decisions of the AI governance board

| Group | Decisions of the board |
|:---|:---|
| Limits | Prohibited uses and red lines; proposals on risk appetite for the governing body |
| Rules | AI policy; risk tiers and their controls |
| Common choices | Approved models; approved suppliers of AI services; scope of the shared platform |
| Individual cases | Release of high-risk uses, with acceptance of serious residual risks; exceptions from controls |



The first meeting decided on the tiers and the red lines, using texts that had been sent two weeks earlier. The second approved three models for the gateway. From the third meeting onwards, every session began with the open decisions and their age. Decisions between meetings were possible with five votes and a written reason. <a href="#fig-9-6">Figure 9.6</a> shows that the board takes only nine decisions, while domains take seventeen and the existing functions keep eight.



<a id="fig-9-6"></a>

![The retailer’s AI governance board and its connections](../../assets/diagrams/rendered/ch09-retailer-board.png)

*Figure 9.6: The retailer’s AI governance board and its connections*



**Costs and measures.** The board was established in seven weeks. Its meetings cost about 170 hours a year, and preparation by the architect and two specialists took 60 days. In the first year it took 41 decisions. The median time from request to decision was 12 days, against a target of 15. Three requests were refused. Items that did not belong to the nine decisions fell from 45% in the first quarter to 8% in the fourth. The chair had returned them.

**Failure scenario.** In its fifth month, the board released a high-risk use. A feature of the workforce suite allocated shifts partly on the basis of individual performance. The assessment was excellent, and the second line had approved it without findings. Four months later, internal audit took a sample. The auditor asked who had written the assessment. It was one of the two AI risk specialists. The store operations department had been under pressure and had asked for help, and the same specialist had later signed the review. The document stated that results had been compared for part-time and full-time employees. The comparison had been planned and never carried out. When it was carried out, it showed that part-time employees received the less popular shifts 1.4 times as often.

The feature’s use of performance data was suspended for eight weeks. The cause was not dishonesty. Two people had tried to help each other. The charter received one new sentence: whoever contributes to an assessment does not review it. The register now has two fields, “supported by” and “reviewed by”, and refuses the same name in both. The board also changed its own behaviour. For every high-risk use, one member reads the evidence itself and not only the summary.

> [!NOTE]
>
> ### Review Checklist — AI Governance Operating Model
>
> - □ The governing body has approved the mandate, the ambition and the risk appetite.
> - □ One executive answers for AI governance, and every use has a business owner.
> - □ At least three roles may pause a system immediately, and everybody knows them.
> - □ Each recurring decision has one decider and a maximum time.
> - □ The board decides only what must be common, and returns everything else.
> - □ Whoever helps with an assessment does not review it.
> - □ Internal audit has access to all documents and reports to the governing body.
> - □ Domains can earn authority under published conditions.
> - □ AI questions are part of procurement, security, privacy and change processes.
> - □ Governance measures its own speed and removes rules every year.

<a id="sec_9_7"></a>

## 9.7 Chapter Review

<a id="sec_9_7_1"></a>

### 9.7.1 Key Takeaways

- AI governance needs a mandate from the governing body and one accountable executive.
- The business owner of a use answers for its value and its harm, even when a supplier provides it.
- A list of decisions comes before roles, and roles come before committees.
- Effective challenge requires competence, independence and influence at the same time.
- Specialists may help or review, but never both for the same use.
- Decisions should be central only for a stated reason, and domains can earn more authority.
- Most AI questions fit into existing processes; only a few elements are truly new.

<a id="sec_9_7_2"></a>

### 9.7.2 Review Questions

1.  Why does accountability remain with the enterprise when a supplier builds and operates the system (<a href="#sec-mandate-accountability">Section 9.1</a>)?
2.  What does a decision list reveal that an organization chart cannot show (<a href="#sec-bodies-roles-decision-rights">Section 9.2</a>)?
3.  Which three conditions make a challenge effective, and what happens if one is missing (Section 9.3)?
4.  Under which conditions should a decision be taken centrally (<a href="#sec-central-federated-hybrid">Section 9.4</a>)?
5.  In the retailer’s case, how did good intentions weaken the second line, and what prevents a repetition (<a href="#sec-setting-up-board">Section 9.6</a>)?

<a id="sec_9_8"></a>

## 9.8 Further Reading

<!-- library:further-reading ch09 -->

- ISO/IEC 38507:2022. *Information technology — Governance of IT — Governance implications of the use of artificial intelligence by organizations*.
- National Institute of Standards and Technology. *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*. NIST AI 100-1, 2023.
- Institute of Internal Auditors. *Three Lines Model*. Statement of Position, 8 July 2026.
- Federal Reserve, OCC and FDIC. *Revised Guidance on Model Risk Management* (SR 26-2). April 2026.
- ISACA. *COBIT 7: Governance and Management Objectives*. COBIT 7 Digital Platform, November 2026.
- IMDA and AI Verify Foundation. *Model AI Governance Framework for Generative AI*. 2024.
- Blackman, R. *Ethical Machines*. Harvard Business Review Press, 2022.
- Eitel-Porter, R., Dongha, P. and Vogel, M. *Governing the Machine: How to Navigate the Risks of AI and Unlock Its True Potential*. Bloomsbury, 2025.
- Lu, Q., Zhu, L., Whittle, J. and Xu, X. *Responsible AI: Best Practices for Creating Trustworthy AI Systems*. Addison-Wesley, 2023.
- ISO/IEC 38500:2024. *Information Technology — Governance of IT for the Organization*.

<!-- /library -->

---

← [8. Workforce, Skills and Change](ch08-workforce-skills-and-change.md) · [Contents](../../README.md) · [10. The AI Management System](ch10-ai-management-system.md) →
