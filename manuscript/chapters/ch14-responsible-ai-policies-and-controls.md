← [13. AI Risk and Impact Assessment](ch13-ai-risk-and-impact-assessment.md) · [Contents](../../README.md) · [15. Enterprise AI Reference Architecture](ch15-enterprise-ai-reference-architecture.md) →

<a id="sec-responsible-ai-controls"></a>

# 14. Responsible AI Policies and Controls

Nearly every large enterprise has published principles for AI. They speak of fairness, transparency and human control, and hardly anyone disagrees with them. The difficulty begins on the next working day, when a team asks how fair is fair enough. This chapter crosses the distance between a principle and a control that somebody can perform and somebody else can check. It treats the three topics on which most promises are made: fairness, transparency and human oversight. It adds the daily rules for employees, including those who use unapproved tools. The security of AI systems is not repeated here, since [Section 20.3 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-guardrails-agents) covers its controls. The final example builds the retailer’s control set by risk tier and shows how a control can be fulfilled while its purpose is missed.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The enterprise has AI principles, and teams do not know what to do differently.
> - Somebody asks for proof that a system is fair, and nobody has defined what that means.
> - AI content is published, and the rules for marking it are unclear.
> - The human in the loop confirms everything.
> - Employees use private AI tools because the approved ones are slow to arrive.

> [!TIP]
>
> ### Key Takeaway
>
> Translate each principle into a requirement, a control, a measure and a person. Choose a definition of fairness together with those who are affected by it. Inform people at the moment when they need it. Design human oversight as a job with time, information and authority, and test whether it works.

<a id="sec-principles-to-controls"></a>

## 14.1 From Principles to Controls

A principle guides judgement, and a control changes behaviour. Both are needed, and there are steps between them. This section describes the translation and the sources that make it easier. <a href="#fig-14-1">Figure 14.1</a> shows the principle of fairness turned into a requirement, a control, quarterly evidence and the owner who signs.



<a id="fig-14-1"></a>

![One principle translated step by step into evidence](../../assets/diagrams/rendered/ch14-translation.png)

*Figure 14.1: One principle translated step by step into evidence*



<a id="sec_14_1_1"></a>

### 14.1.1 Common Principles

**Definition.** Responsible AI principles are short statements of the values that guide the development and use of AI.

**Purpose.** They provide a common orientation for cases that no rule has foreseen.

**What it includes.** Two international sources are best known: the OECD AI Principles of 2019, updated in 2024, and the UNESCO Recommendation on the Ethics of Artificial Intelligence. They agree to a large extent: benefit for people, fairness, transparency, robustness and safety, accountability, respect for human rights. <span data-source="iso-iec-tr-24028">ISO/IEC TR 24028:2020</span> gives a technical overview of trustworthiness. An enterprise adds what follows from its own business. It needs no more than eight principles, and none that could be adopted by its competitor without change.

**Why it is needed.** Principles are often dismissed as decoration, and many deserve it. Their value appears in conflict. When a faster system is less explainable, a principle that says which counts more in which situation helps. A principle that praises both does not.

<a id="sec_14_1_2"></a>

### 14.1.2 The Four-Step Translation

**Definition.** The translation turns a principle into a requirement, the requirement into a control, and the control into evidence.

**Purpose.** It makes a value testable without losing its meaning.

**What it includes.** The steps in the table, shown for three principles. Each row ends with a person. Test the translation in both directions: does the control serve the principle, and what part of the principle remains without a control? In *Ethical Machines*, Reid Blackman demands that statements of values say what the organization will and will not do. The translation is a practical form of this demand.

<a id="tbl-14-1"></a>



Table 14.1: From principle to requirement, control and evidence

| Principle | Requirement | Control | Evidence |
|:---|:---|:---|:---|
| Fairness | No group is served noticeably worse | Comparison of error rates by group | Quarterly result, signed by the use owner |
| Transparency | People know that they are talking to AI | Notice at the start of the conversation | Screenshot test in every release, by the product team |
| Human control | Serious decisions are taken by a person | No release without individual opening of the file | Log of opened files, read by the recruiting lead |



**Why it is needed.** Without the translation, a principle reaches the team as an appeal: “please pay attention to fairness”. The team agrees and carries on. With the translation, it receives a task with an end, and the auditor has a question with an answer.

<a id="sec_14_1_3"></a>

### 14.1.3 Types of Control

**Definition.** Control types distinguish measures by the way in which they take effect: preventing, detecting or correcting.

**Purpose.** They help to build a balanced set instead of several versions of the same thing.

**What it includes.** Preventive controls, such as limited authority or approved models. Detective controls, such as evaluation, samples and alarms. Corrective controls, such as switching off, compensation and correction of decisions. A second distinction concerns the performer: technology, process or person. Technical controls are the most reliable, if they are possible. For each serious risk, at least one control of each type.

**Why it is needed.** Control sets for AI often consist of prevention. The review before release is thorough, and afterwards nothing happens. AI changes during operation, so detection and correction deserve at least as much attention. A system that nobody can correct should not be released, however good its tests are.

<a id="sec_14_1_4"></a>

### 14.1.4 Control Catalogues

**Definition.** Control catalogues are published collections of controls that can be used as a source and for comparison.

**Purpose.** They save the work of inventing what others have already described.

**What it includes.** The table names useful catalogues and their emphasis. Choose one as the main source and use the others for special topics. *Responsible AI* by Qinghua Lu and co-authors offers a different kind of help: patterns for governance, process and product that teams can combine.

<a id="tbl-14-2"></a>



Table 14.2: Control catalogues for AI and their emphasis

| Source | Emphasis |
|:---|:---|
| ISO/IEC 42001, Annex A | Management of AI in the organization |
| CSA AI Controls Matrix | Cloud and AI services, with mappings to other standards |
| ETSI EN 304 223 | Baseline security for AI models and systems |
| NIST AI 600-1 | Actions for generative AI risks |
| Model AI Governance Framework for Generative AI (Singapore) | Nine dimensions from accountability to incident reporting |



**Why it is needed.** Catalogues prevent gaps, and they also seduce. Together, the five sources contain several hundred controls, many of them with the same meaning. An enterprise that adopts all of them has a compliance department and no capacity. Selection is the real work.

<a id="sec_14_1_5"></a>

### 14.1.5 Policy Hierarchy

**Definition.** The policy hierarchy arranges rules from the general policy through standards to instructions.

**Purpose.** It allows details to change quickly while the foundation remains stable.

**What it includes.** Policy: one to three pages, approved by the management, reviewed yearly. Standards: requirements by topic, for example evaluation or marking, maintained by specialists. Instructions and templates: for teams, changed whenever necessary. Platform settings that enforce rules automatically. A clear statement at each level on what is mandatory. Exceptions with a time limit, recorded in the register.

**Why it is needed.** If the names of approved tools are part of the policy, every new tool needs a decision by the executive committee. If fairness is mentioned only in an instruction, the next team leader can delete it. The right level determines how quickly a rule can change, and who has to agree.

**Example.** The retailer took its seven principles and asked for each: which control would disappear if we deleted this principle? For two of them, the answer was “none”. The principle “we use AI sustainably” had no requirement, no measure and no owner. The board did not delete it. It gave it a content: the smallest model that passes the evaluation is used. This became a check in the release process. In the first year, it reduced the model cost of four uses by 38% in total.

> [!WARNING]
>
> ### Common Pitfall
>
> Principles on the website and silence inside. The marketing department publishes seven values, and teams read about them in the press. When a journalist asks how the third is implemented, a search begins. Publish a principle when its first control works, and not before.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to build the control set.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | From own risks, compared with a catalogue | Existing risk management | Fits the enterprise; requires experience |
> | From a catalogue, reduced to what is necessary | Little experience, demand for proof | Complete and quick; danger of too many controls |
> | From the principles downwards | Public commitments are strong | Credible; technical risks need a separate check |

<a id="sec-fairness-bias-controls"></a>

## 14.2 Fairness and Bias Controls

Fairness is a question of values with a technical part. Statistics can show differences, and people must decide which ones are acceptable. This section describes how to organize both. It complements the legal view in <a href="ch11-ai-regulatory-landscape.md#sec-ai-regulatory-landscape">Chapter 11</a>. <a href="#fig-14-2">Figure 14.2</a> shows that fairness is measured against a threshold on a fixed date, and that a breach leads to correcting the cause and reviewing past decisions.



<a id="fig-14-2"></a>

![Fairness as a cycle from definition to correction](../../assets/diagrams/rendered/ch14-fairness.png)

*Figure 14.2: Fairness as a cycle from definition to correction*



<a id="sec_14_2_1"></a>

### 14.2.1 Where Bias Comes From

**Definition.** Unwanted bias is a systematic difference in the treatment of people or groups that cannot be justified.

**Purpose.** Knowledge of the sources shows where a control can work.

**What it includes.** The table lists frequent sources. <span data-source="iso-iec-ts-12791">ISO/IEC TS 12791:2024</span> describes how to treat unwanted bias along the life cycle for classification and regression. For generative systems, additional work is necessary, because outputs are text and not categories. Bias can also arise after the system, in the way people use its results.

<a id="tbl-14-3"></a>



Table 14.3: Sources of bias

| Source | Example |
|:---|:---|
| Past decisions | Few women in earlier management selections |
| Missing data | Few conversations in minority languages |
| Proxy characteristics (proxies) | Postcode as a sign of income or origin |
| Objective | Optimizing for a short call punishes complicated concerns |
| Use | Recruiters read only the first page |



**Why it is needed.** “The model is biased” suggests that a better model is the solution. In three of the five rows, the model has done exactly what it was asked to do. The objective and the use are decisions of the enterprise, and the enterprise can change them more quickly than any model.

<a id="sec_14_2_2"></a>

### 14.2.2 Choosing a Definition

**Definition.** A fairness definition states which comparison between groups should show no significant difference.

**Purpose.** It turns a debate about feelings into a measurable question.

**What it includes.** Three common families. Equal selection: groups are chosen at similar rates. Equal errors: suitable people are overlooked equally often in all groups. Equal meaning: a score of 70 means the same for everyone. In general, they cannot all be fulfilled at the same time if the groups differ in the underlying rates, as Barocas, Hardt and Narayanan explain. An example shows it. Two groups have 100 applicants each. In group A 50 are suitable, and in group B 30. The system finds 80% of the suitable people and wrongly selects 10% of the others, in both groups. The errors are therefore equal, and the results are not.

<a id="tbl-14-4"></a>



Table 14.4: Two groups under different definitions of fairness

| Measure                       | Group A  | Group B  |
|:------------------------------|:---------|:---------|
| Suitable people selected      | 40 of 50 | 24 of 30 |
| Unsuitable people selected    | 5 of 50  | 7 of 70  |
| Selection rate                | 45%      | 31%      |
| Suitable among those selected | 89%      | 77%      |



The ratio of the selection rates is 0.69, although the same rule was applied to everybody. The choice depends on the harm. It belongs to the owner, with advice from legal, representatives and affected people.

**Why it is needed.** A data scientist who must choose alone will take the measure that the software library offers. This is a decision about people, taken by default. The chosen definition should be written in one sentence that a member of the works council can discuss without a course in statistics.

<a id="sec_14_2_3"></a>

### 14.2.3 Measuring Without Sensitive Data

**Definition.** Measurement under limited data obtains information about group differences although the enterprise does not store sensitive characteristics.

**Purpose.** It resolves a conflict: fairness needs information that privacy protects.

**What it includes.** Voluntary statements, collected separately and used only for testing. Synthetic pairs: the same application with a different name, age or gap. External test sets. Characteristics that are available, such as language, region or part-time work. Article 4a of the AI Act, which since 2026 permits the processing of special categories of data for detecting and correcting bias under strict conditions. A specialist team with separate access, deletion after the test and advice from the data protection officer.

**Why it is needed.** “We do not know the origin of our applicants, therefore we cannot discriminate” is a frequent conclusion, and it is wrong. The system may still discriminate, only without being observed. Pairs of applications are a simple method. They cost one afternoon and need no real person’s data.

<a id="sec_14_2_4"></a>

### 14.2.4 Thresholds and Reactions

**Definition.** A fairness threshold is the difference between groups from which an examination or a reaction is mandatory.

**Purpose.** It prevents each unwelcome result from being debated afresh.

**What it includes.** Two levels: examine, and stop. A minimum number of cases, since small groups produce random differences. In American employment practice, a selection rate below four fifths of the highest group’s rate is a familiar signal for closer examination. It is a rule of thumb and neither proof nor permission. The reaction is defined before the measurement: cause, correction, information to those affected. An explanation for accepted differences.

**Why it is needed.** Without a threshold, the discussion starts when the number is known. A ratio of 0.82 is then “nearly fine”, and next quarter 0.79 is “within the margin”. Agreeing on the limit in advance is easier, because nobody yet knows whom it will hurt.

<a id="sec_14_2_5"></a>

### 14.2.5 Correcting the Cause

**Definition.** Bias correction removes or reduces an unjustified difference at the place where it arises.

**Purpose.** It treats the cause and not only the number.

**What it includes.** First, change the task: is this decision needed, and is the objective right? Then the data: supplement, correct, remove misleading characteristics. Then the model or the prompt. Finally, the process: other thresholds, additional checks, another way for cases that the system handles badly. A second measurement, also for other groups. Review of decisions already taken. Whether a direct adjustment by group is permitted must be clarified legally.

**Why it is needed.** Repairs at the output are quick, and they hide the source. When the data change, the difference returns somewhere else. The review of past decisions is the least popular step. It is the only one that helps the people who have already been disadvantaged.

**Example.** The retailer tested the order assistant with 600 questions, each written in standard language and as a learner of the language would write it. The meaning was identical. In standard language, 93% were answered correctly, and in the other version 81%. The cause lay in the test set. It had contained only well-written questions, because the team had written them. After 150 real questions of this kind had been added and the prompt had been changed, the figures were 94% and 91%. The board set a limit of five percentage points for all assistants.

> [!WARNING]
>
> ### Common Pitfall
>
> Fairness as a certificate. A consultant examines the model once and confirms that it is “free of bias”. No system that decides about people is free of bias, and tomorrow’s data are different. Ask which groups, which definition, which data and which date. Then ask when it will be repeated.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the leading definition of fairness for a selection.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Equal selection rates | Past data are strongly distorted, places are few | Visible balance; may ignore real differences in requirements |
> | Equal error rates | Being overlooked is the main harm | Protects suitable people; needs reliable knowledge of suitability |
> | Equal meaning of a score | Scores support human decisions | Consistent interpretation; differences in selection may remain |

<a id="sec-transparency-marking"></a>

## 14.3 Transparency, Marking and Disclosure

Transparency has several recipients, and each needs something different. This section distinguishes notices to people, marking of content, explanation of decisions and documentation for specialists. It takes into account the European rules that have applied since August 2026.

At system level, the *AI Systems Architecture Handbook* covers saying that it is an AI and showing the part AI played in [Section 13.5](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch13-human-ai-interaction-design.md#sec-disclosure-accessibility). <a href="#fig-14-3">Figure 14.3</a> shows that users, the public, affected people and specialists each need a different form of transparency.



<a id="fig-14-3"></a>

![Four recipients need four kinds of transparency](../../assets/diagrams/rendered/ch14-transparency.png)

*Figure 14.3: Four recipients need four kinds of transparency*



<a id="sec_14_3_1"></a>

### 14.3.1 Telling People That It Is AI

**Definition.** An interaction notice informs people that they are communicating with an AI system.

**Purpose.** It allows them to adjust their expectations and trust.

**What it includes.** A clear statement at the beginning, in the language of the conversation, accessible for people with disabilities. No human names or invented biographies that suggest a person. An easy way to a human being. The duty in Article 50 falls on the provider of the system and does not apply if the fact is obvious. The Commission’s guidelines of July 2026 interpret this exception narrowly. According to them, agents that act for someone should also state on whose behalf. For voice systems, the notice must be audible.

**Why it is needed.** A customer who believes that “Laura” is a colleague will tell “Laura” things that they would not tell a machine. When the truth emerges, the conversation is devalued in retrospect. A short sentence at the beginning costs nothing. In most tests, it hardly reduces use, if the answer is good.

<a id="sec_14_3_2"></a>

### 14.3.2 Marking Generated Content

**Definition.** Marking makes generated or manipulated images, sound, video and text recognizable, for machines, for people or for both.

**Purpose.** It protects trust in what people see and read.

**What it includes.** Two duties, explained in the table. The Code of Practice on Transparency of AI-Generated Content, published by the Commission in June 2026, offers a voluntary way to fulfil them. It recommends several technical layers for providers, such as metadata and watermarks, and a common icon for deployers. Internally: keep the marking when images are processed, record the origin and define who decides in borderline cases.

<a id="tbl-14-5"></a>



Table 14.5: Duties for marking generated content

| Duty | Who | Content |
|:---|:---|:---|
| Machine-readable marking | Provider of the generating system | Generated or manipulated audio, image, video and text |
| Visible disclosure | Deployer | Deepfakes; texts informing the public on matters of public interest, unless reviewed under editorial responsibility |



**Why it is needed.** Enterprises rarely think of themselves as publishers of deepfakes. According to the guidelines, a realistic product image that makes a product look more appealing than it is can fall under the term. The marketing department and its agencies need this information more urgently than the data scientists do.

<a id="sec_14_3_3"></a>

### 14.3.3 Explaining Decisions

**Definition.** An explanation tells an affected person in understandable words which factors led to a result and what they can do.

**Purpose.** It makes it possible to check, contest or improve a decision.

**What it includes.** The main reasons in the individual case, not a description of the algorithm. The data that were used. What would have led to a different result. The role of the human being. The way to object, with a time for the answer. A test with real people: can they repeat the reason in their own words? Under Article 86 of the <span data-source="eu-regulation-2024-1689">AI Act</span>, people affected by decisions based on certain high-risk systems have a right to an explanation. Data protection law contains related rights.

**Why it is needed.** “Your application was assessed using a variety of factors” is grammatical and useless. A person can do something with “the position requires a forklift licence, and we did not find one in your documents”. They may have it and have forgotten to mention it. A good explanation finds errors that no test has found.

<a id="sec_14_3_4"></a>

### 14.3.4 Documentation for Specialists

**Definition.** Technical transparency documents contain information on models, data and systems for those who build, choose and examine them.

**Purpose.** They allow informed use by others and later verification.

**What it includes.** Model cards, proposed by Margaret Mitchell and co-authors in 2019, describe purpose, data, performance by group and limits. Data sheets do the same for data sets. System cards describe the combination of model, prompts, tools and controls. For purchased systems, the supplier’s documents, supplemented by the enterprise’s own test results. One page at the beginning for hurried readers. Date and version.

**Why it is needed.** The next team wants to reuse a model and asks its creator, who left in spring. With a card, the question is answered in ten minutes, including the sentence “not tested for voice input”. The limits are the most valuable part of a card and the one that is most often omitted.

<a id="sec_14_3_5"></a>

### 14.3.5 Transparency Without Noise

**Definition.** Proportionate transparency gives information in an amount and at a moment in which people can use it.

**Purpose.** It avoids the effect that made cookie notices useless.

**What it includes.** A layered structure: one sentence, one paragraph, one page. Information at the moment of the decision. Priority for what a person can act on. No labels on trivial assistance, such as spelling correction. Common words and symbols across all systems of the enterprise. Measurement: do people notice the information, and does it change what they do?

**Why it is needed.** If everything carries the label “created with AI”, it soon means nothing. People learn to overlook it, including the one time when it matters. The aim is not that the enterprise has informed. The aim is that somebody knows something.

**Example.** The retailer tested three versions of the notice for the order assistant with 90 customers. The first was a paragraph with a link to the privacy policy. After the conversation, 34% knew that they had not been talking to a person. The second was an icon, with 52%. The third was the first message of the assistant: “I am an automated assistant. I can check orders and returns. Write ‘person’ at any time to reach a colleague.” Here, 96% knew. The share of customers who left the conversation at this point rose by less than one percentage point.

> [!WARNING]
>
> ### Common Pitfall
>
> Transparency as a disclaimer. The notice “AI can make mistakes, please check important information” stands below every answer. It transfers the work to the person with the least means of doing it. Say what the system can do well, what it cannot do and where the reliable answer is to be found.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the policy for marking AI content where the law leaves room.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Mark only what the law requires | Many trivial uses | Little noise; expectations of customers may be higher |
> | Mark everything created without human revision | Trust is part of the brand | Clear rule; the degree of revision must be defined |
> | Mark everything with any AI contribution | Journalism, science, education | Maximum openness; label quickly loses meaning |

<a id="sec-human-oversight-works"></a>

## 14.4 Human Oversight That Works

Human oversight is the most frequent answer to the risks of AI, and among the least examined. This section describes the conditions under which people can really supervise a system, and how to verify that they do.

At system level, the *AI Systems Architecture Handbook* covers the choice of approval points, approval requests and habituation in [Section 13.3](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch13-human-ai-interaction-design.md#sec-oversight-approval-points). <a href="#fig-14-4">Figure 14.4</a> shows that oversight works only when all five conditions hold, and that planted errors test whether the person really acts.



<a id="fig-14-4"></a>

![Oversight needs five conditions, and tests show whether they hold](../../assets/diagrams/rendered/ch14-oversight.png)

*Figure 14.4: Oversight needs five conditions, and tests show whether they hold*



<a id="sec_14_4_1"></a>

### 14.4.1 What Research Shows

**Definition.** Automation bias is the tendency of people to rely on the suggestions of a system even when other information contradicts them.

**Purpose.** Its consideration protects against designs that work only on paper.

**What it includes.** Findings from aviation, medicine and administration point in the same direction: attention declines if a system is usually right. The researcher Ben Green examined 41 policies that prescribe human oversight of government algorithms. He concluded that people are often unable to perform the desired function. Such rules can even create a false sense of security. His proposal: whoever relies on oversight should have to show evidence that it works.

**Why it is needed.** The finding is uncomfortable, because the human being was supposed to be the solution. It does not say that people are superfluous. It says that oversight is a technical and organizational task of its own. An enterprise that adds a person at the end and changes nothing else has distributed blame and not reduced risk.

<a id="sec_14_4_2"></a>

### 14.4.2 Three Forms of Oversight

**Definition.** Forms of oversight describe when a person intervenes: before each effect, during operation or in the design of the limits.

**Purpose.** They help to choose a form that suits speed, volume and severity.

**What it includes.** The three forms are shown in the table. They can be combined: limits for all cases, supervision of the process and approval of the serious ones. The form follows from the level of authority (<a href="ch07-ai-in-the-business-architecture.md#sec-ai-business-architecture">Chapter 7</a>). High-risk systems in the sense of the <span data-source="eu-regulation-2024-1689">AI Act</span> must be designed so that people can supervise them effectively (Article 14).

<a id="tbl-14-6"></a>



Table 14.6: Three forms of human oversight

| Form | Suitable for | Weakness |
|:---|:---|:---|
| Approval of each case | Serious effects, up to a few dozen cases per person and day | Fatigue, routine confirmation |
| Supervision with intervention | High volume, errors recognizable in patterns | Late reaction, needs good indicators |
| Limits set in advance | Very fast or small decisions | Unforeseen cases, needs strong technical controls |



**Why it is needed.** The first form is chosen reflexively, as it sounds the safest. With 900 cases per day and person, it is the least safe one, since 30 seconds are not enough to think about a case. An honest limit on the amount for a machine can protect people better than a tired person.

<a id="sec_14_4_3"></a>

### 14.4.3 Five Conditions

**Definition.** Oversight conditions are the requirements that must be met so that a person can recognize an error and act.

**Purpose.** They make it possible to check oversight before the release.

**What it includes.** Competence: the person understands the subject matter and the limits of the system. Information: the person sees sources, reasons and uncertainty, and not only the result. Time: the volume permits an examination. Authority: disagreement is possible with one click and without justification to superiors. Motivation: the person is not measured by the number of confirmations. If one condition is missing, the oversight should not count as a control in the risk assessment.

**Why it is needed.** In practice, authority exists and time is missing. Or time exists and the information is missing. The most hidden condition is the last one. An employee whose target is 60 cases an hour has been told what really counts, whatever the training says.

<a id="sec_14_4_4"></a>

### 14.4.4 Designing for Attention

**Definition.** Attention design arranges the work and the interface so that people continue to think.

**Purpose.** It counteracts the decline that begins after a few weeks.

**What it includes.** A judgement by the person before the suggestion is shown, in serious cases. Differences and doubts made visible instead of a green tick. No preselected confirmation. Fewer cases with more weight: the system presents only those that need judgement. Change of tasks. Occasional cases without support, to preserve the skill. Feedback on whether earlier corrections were right.

**Why it is needed.** People do not become careless. They learn that checking is not worthwhile, because it finds nothing in 98 of 100 cases. If the system filters out the clear cases, checking is worthwhile again. The interface then does more for safety than an annual course.

<a id="sec_14_4_5"></a>

### 14.4.5 Testing Oversight

**Definition.** Oversight tests measure how reliably supervising people recognize and correct errors.

**Purpose.** They provide the evidence that the control works.

**What it includes.** Planted errors in real work, announced in general and agreed with employee representatives. Indicators: share of recognized errors, share of changed suggestions, time per case. A warning if nearly everything is confirmed or if the time per case falls below what reading requires. Results per team and never per person. Consequences for the design and not for employees. Repetition with the frequency that the tier prescribes.

**Why it is needed.** A fire alarm is tested, although its manufacturer is trusted. Oversight deserves the same. The first test is usually sobering, and it changes the discussion. Instead of asking whether there is a human in the loop, the board asks what this human being finds.

**Example.** The retailer planted 60 errors in the suggestions of the service copilot during four weeks, with the consent of the works council. Agents recognized 63% of them. The team then changed three things. The source is displayed beside the answer. Uncertain answers no longer have a “send” button and must be edited first. The target for conversations per hour was dropped for these cases. In the second test, 84% were recognized. Training alone, tested with a control group, had raised the figure by only four percentage points.

> [!WARNING]
>
> ### Common Pitfall
>
> The human in the loop as a fuse. When an error becomes known, the statement is ready: “an employee had confirmed it”. The employee had 400 confirmations that day. Whoever designs such a process carries the responsibility for it. Use the five conditions, and otherwise do not call it oversight.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what to do when oversight finds too few errors.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Improve the conditions | Volume can be reduced, information added | Better decisions; costs time and part of the benefit |
> | Add a technical barrier | Errors have recognizable features | Reliable; only covers known errors |
> | Lower the authority or end the use | Harm is serious and hard to recognize | Protects people; benefit is lost |

*Developed as a case:* [An opinion about 31,000 applicants](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/candidate-screening/index.html).

<a id="sec-acceptable-use-shadow-ai"></a>

## 14.5 Acceptable Use and Shadow AI

Most AI in an enterprise is used by employees at their own desks. They decide a hundred times a day what to enter and what to believe. This section describes rules that they can remember, and an offer that makes the rules easy to follow.

For engineering teams, the *AI Software Engineering Handbook* covers a clear engineering AI stance that allows as clearly as it forbids in [Section 4.2](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-clear-ai-stance). <a href="#fig-14-5">Figure 14.5</a> shows that a slow approved route leads people to private tools, which is why the fast path answers within five working days.



<a id="fig-14-5"></a>

![From unapproved use to an approved offer](../../assets/diagrams/rendered/ch14-shadow.png)

*Figure 14.5: From unapproved use to an approved offer*



<a id="sec_14_5_1"></a>

### 14.5.1 Rules That Fit in the Head

**Definition.** Acceptable use rules tell employees what they may do with AI in daily work and where the limits are.

**Purpose.** They give safety to people who want to do the right thing.

**What it includes.** Five to seven rules in plain language. The table shows an example. Positive rules come first, since a list of prohibitions says that AI is unwanted. Examples from the employees’ own work. One address for questions, with an answer within a day.

<a id="tbl-14-7"></a>



Table 14.7: Rules for employees’ own use of AI

| Rule | Example |
|:---|:---|
| Use the approved tools | List on the intranet, always current |
| Think about the data first | No customer names in general tools |
| You remain responsible for your result | Check numbers and sources before sending |
| Say so when it matters | Translation of a contract, picture in a campaign |
| Do not let AI decide about people | No ranking of colleagues or applicants |
| Report mistakes and surprises | One click, no blame |



**Why it is needed.** The original version of such rules often consists of nine pages with definitions. Employees sign it and use AI as before. Six rules can be remembered, and a manager can discuss them in a team meeting. What does not fit into the head has no effect at the desk.

<a id="sec_14_5_2"></a>

### 14.5.2 Data Classes and Tools

**Definition.** The tool matrix shows which data class may be used in which AI tool.

**Purpose.** It answers the most frequent question of all.

**What it includes.** Three or four data classes that already exist in the enterprise. Three groups of tools: public services, approved general assistants and specialized systems. One word per field: yes, no, or ask. Technical support where possible, such as a warning when card numbers or lists of customers are pasted. The reason for the difference: contract, storage location, training. A review whenever a tool changes its terms.

**Why it is needed.** “Do not enter confidential data” fails because of the word “confidential”. Is a supplier’s price list confidential? Is a customer’s first name? With a matrix and ten examples, 95 of 100 questions disappear. The remaining five show where the data classes themselves are unclear.

<a id="sec_14_5_3"></a>

### 14.5.3 Why Shadow AI Exists

**Definition.** Shadow AI is the use of AI tools for work without the knowledge or approval of the enterprise.

**Purpose.** Understanding its causes leads to effective countermeasures.

**What it includes.** Four frequent causes. No approved tool exists. The approved tool is worse than the private one. The request takes months. Employees do not know that approval is necessary. Causes are found by asking and not by blocking. For each frequently used tool: what does it do better? In addition, technical limits for truly dangerous services.

**Why it is needed.** Blocking is a decision to be blind. The use continues on private phones, where no log and no contract exist. Shadow AI is also free market research. If 200 employees pay for a tool themselves, they have proved a need more convincingly than any business case.

<a id="sec_14_5_4"></a>

### 14.5.4 A Fast Path to Approval

**Definition.** The fast path is a short procedure for examining and approving tools and small uses.

**Purpose.** It makes the permitted way more convenient than the forbidden one.

**What it includes.** Five questions, one person, five working days. Standard conditions for typical groups, such as transcription, translation or image editing. A trial approval for 30 days with public data. A list of tools already refused, with reasons and alternatives. Capacity in the team that answers. Measurement of waiting time. Whoever refuses offers another solution.

**Why it is needed.** An employee has a problem today. If the answer comes in eleven weeks, they will have solved it in their own way. The time to an answer is therefore a security indicator. Halving it does more against shadow AI than doubling the warnings.

<a id="sec_14_5_5"></a>

### 14.5.5 Consequences and Culture

**Definition.** The consequence model describes how the enterprise reacts to mistakes and to deliberate violations.

**Purpose.** It protects the willingness to report and remains credible in serious cases.

**What it includes.** Honest mistakes: help, correction, learning. Repeated carelessness: conversation and training. Deliberate violation with harm: the usual rules of employment law, in agreement with the works council. The same standards for managers. Published examples without names. A distinction between the violation of a rule and a bad rule: if many people violate it, examine the rule first.

**Why it is needed.** The first case sets the tone. If the first person to report a data leak receives a warning, there will be no second report. There will be further leaks. A culture of openness is not leniency. It is the cheapest detection system that an enterprise can have.

**Example.** A buyer at the retailer reported a mistake. They had pasted a supplier’s complete price list into a private assistant to compare it with last year’s. The security team examined the case in a day. The supplier was informed, and no harm occurred. The buyer received thanks and an approved tool for comparing tables, which had existed for three months without anyone in purchasing knowing about it. The story was told in the department, with the buyer’s consent. In the following month, purchasing reported eleven private uses. Previously, it had been one a year.

> [!WARNING]
>
> ### Common Pitfall
>
> Prohibition with exceptions for executives. The policy forbids private tools, and at the next meeting a director presents figures from their own assistant. From this moment on, the rule is dead. Begin the introduction of rules with the management, including the practical exercise.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the basic attitude towards public AI services.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Blocked, with approved alternative | Very sensitive data, good alternative available | High protection; private devices remain a gap |
> | Permitted for public data, with reminder | Mixed work, moderate risk | Realistic; depends on judgement and training |
> | Open with monitoring of data flows | Research, high maturity | Fast learning; needs strong technical detection |

<a id="sec-control-set-by-tier"></a>

## 14.6 Worked Example — A Control Set by Risk Tier

**Context and constraints.** After classification, the retailer had 24 minimal, 21 elevated and two high-risk uses. It also had 74 AI requirements from four sources: principles, legal matrix, Annex A and security standards. Teams had received them as a spreadsheet. One owner had counted that 22 of them concerned topics that did not exist in the owner’s use. The board asked for a control set that a team could read in ten minutes. It should bind the minimal uses with no more than four controls.

**Alternatives considered.** The architect compared three structures.

<a id="tbl-14-8"></a>



Table 14.8: Options considered for structuring the control set

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| One set for all uses | Equal treatment | Rejected: excessive for 24 uses, insufficient for two |
| Individual selection per use | Exact | Rejected: every selection needs a specialist |
| Three profiles, plus modules | Clear, expandable | Chosen |



**Outcome.** The 74 requirements were reduced to 31 controls by merging duplicates. Each has a purpose, a performer, evidence and a place in the lifecycle. Profiles build on one another: four controls for minimal, 17 for elevated and all 31 for high-risk uses. Modules are added when a characteristic is present, for example “talks to customers”, “acts through tools” or “generates images”. Their controls come from the same 31. A module brings a control forward that otherwise starts at high-risk. Of the 31 controls, the platform performs 12 automatically. They are the part of the common list (<a href="ch10-ai-management-system.md#sec-one-system-two-standards">Section 10.6</a>) that concerns a single use. The others concern the organization, the infrastructure and general security. The four controls for minimal uses read as follows.

<a id="tbl-14-9"></a>



Table 14.9: The four controls for minimal uses

| Control | Performer | Evidence |
|:---|:---|:---|
| The use is registered with nine facts and a named owner | Owner | Register entry with date |
| It calls only approved models, within its data class | Platform | Gateway record |
| Its users have confirmed the internal rules of use | Domain AI lead | Confirmation in the training record |
| The owner examines samples once a year | Owner | Result in the register |



The next table shows by topic what each profile adds.

<a id="tbl-14-10"></a>



Table 14.10: What each control profile adds, by subject

| Subject | Minimal | Elevated adds | High-risk adds |
|:---|:---|:---|:---|
| Governance | Register entry, owner | Risk assessment, reviewer | Impact assessment, board release |
| Fairness | None | Test with difficult language and groups | Quarterly comparison with thresholds |
| Transparency | Internal rule | Notice, source, way to a person | Explanation of the individual case |
| Oversight | Owner looks at samples | Defined role and indicators | Five conditions, planted errors |
| Operation | Approved model | Test set in every release, logs, alarm | Automatic switch-off, independent test |



<a href="#fig-14-6">Figure 14.6</a> shows the number of controls per profile, from 4 for minimal uses to 31 for high-risk uses.



<a id="fig-14-6"></a>

![Three profiles and modules replace a list of 74 requirements](../../assets/diagrams/rendered/ch14-retailer-controls.png)

*Figure 14.6: Three profiles and modules replace a list of 74 requirements*



**Costs and measures.** The work took 48 days in ten weeks. The preparation time for a release in the elevated tier fell from 19 to 11 days. In a survey, 81% of the owners could name the purpose of their controls, compared with 30% before. The security, privacy and legal departments each gave up their own questionnaire. After nine months, 92% of the required controls had current evidence.

**Failure scenario.** In spring, returns of garden furniture rose from 4% to 11%. The customer service copilot summarized the reasons: “smaller than expected”, “looks different”. The product images came from an agency, which had used an image generator to place the furniture on sunny terraces. The images carried the visible mark “created with AI”. The module “generates images” had been fulfilled in every point. Marking, origin and approval were documented.

The generated terrace was too small. A table for four appeared beside flowerpots that were, in proportion, only 20 centimetres high. Customers assumed pots of normal size, so the furniture looked a third larger than it was. Every single customer had been informed that the image was artificial, and none that it was wrong. The control had tested whether the mark was present. The principle behind it had been that customers should be able to rely on what they see.

The retailer replaced 340 images, accepted returns without a fee and lost about 190,000 euros. The control was rewritten. An image of a product must show size, colour and scope of delivery correctly, whatever its origin, and a buyer confirms this for each article. The mark comes second. The board then took the 31 controls and asked the same question of each: could this be fulfilled perfectly while the purpose is missed? For five of them, the answer was yes. These five received a test of their effect in addition to the proof of their existence.

> [!NOTE]
>
> ### Review Checklist — Responsible AI Policies and Controls
>
> - □ Every principle leads to at least one control with evidence and a responsible person.
> - □ Preventive, detective and corrective controls are balanced.
> - □ The definition of fairness was chosen deliberately and is written in one sentence.
> - □ Differences between groups have thresholds and agreed reactions.
> - □ People know from the first moment that they are dealing with AI.
> - □ Generated content is marked where required, and it is also correct.
> - □ Oversight fulfils the five conditions and is tested with planted errors.
> - □ Employees can remember the rules of use and receive answers within a day.
> - □ The approved route is faster than the forbidden one.
> - □ Controls are checked for their effect and not only for their existence.

*Developed as a case:* [An opinion about 31,000 applicants](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/candidate-screening/index.html).

<a id="sec_14_7"></a>

## 14.7 Chapter Review

<a id="sec_14_7_1"></a>

### 14.7.1 Key Takeaways

- A principle has effect only when it leads to a requirement, a control, evidence and a person.
- Bias arises from data, objectives and use, and two of these three are decisions of the enterprise.
- Definitions of fairness can contradict each other, so the choice belongs to accountable people.
- Transparency depends on what the recipient understands and not on what was published.
- Human oversight works only with competence, information, time, authority and motivation.
- Shadow AI indicates an unmet need, and a fast path to approval is the best answer to it.
- A control can be fulfilled completely while its purpose is missed; test the effect.

<a id="sec_14_7_2"></a>

### 14.7.2 Review Questions

1.  Translate one principle of your enterprise into a requirement, a control and evidence (Section 14.1).
2.  Why can equal selection rates and equal error rates contradict each other, and who should decide between them (<a href="#sec-fairness-bias-controls">Section 14.2</a>)?
3.  Which kinds of content require visible disclosure by the deployer, and which exception exists for texts (<a href="#sec-transparency-marking">Section 14.3</a>)?
4.  Which five conditions must be met for human oversight, and which is most often missing in your environment (<a href="#sec-human-oversight-works">Section 14.4</a>)?
5.  How could the mark “created with AI” be present on every image and still fail to protect customers (<a href="#sec-control-set-by-tier">Section 14.6</a>)?

<a id="sec_14_8"></a>

## 14.8 Further Reading

<!-- library:further-reading ch14 -->

- OECD. *Recommendation of the Council on Artificial Intelligence* (OECD AI Principles). 2019, updated 2024.
- UNESCO. *Recommendation on the Ethics of Artificial Intelligence*. 2021.
- ISO/IEC TR 24028:2020. *Information technology — Artificial intelligence — Overview of trustworthiness in artificial intelligence*.
- ISO/IEC TS 12791:2024. *Information Technology — Artificial Intelligence — Treatment of Unwanted Bias in Classification and Regression Machine Learning Tasks*.
- Barocas, S., Hardt, M. and Narayanan, A. *Fairness and Machine Learning: Limitations and Opportunities*. MIT Press, 2023.
- European Commission. *Guidelines on the Transparency Obligations under Article 50 of the AI Act*. C(2026) 5054 final, July 2026.
- European Commission. *Code of Practice on Transparency of AI-Generated Content*. June 2026.
- Mitchell, M. et al. “Model Cards for Model Reporting”. *Proceedings of the Conference on Fairness, Accountability, and Transparency (FAT\*)*, 2019.
- Green, B. “The Flaws of Policies Requiring Human Oversight of Government Algorithms”. *Computer Law & Security Review*, 2022.
- Blackman, R. *Ethical Machines*. Harvard Business Review Press, 2022.
- Lu, Q., Zhu, L., Whittle, J. and Xu, X. *Responsible AI: Best Practices for Creating Trustworthy AI Systems*. Addison-Wesley, 2023.
- Barrett, D. J. *Responsible Software Engineering*. O’Reilly Media, 2025.
- Cloud Security Alliance. *AI Controls Matrix*, version 1.1. 2026.
- ETSI EN 304 223 V2.1.1. *Securing Artificial Intelligence (SAI); Baseline Cyber Security Requirements for AI Models and Systems*. 2025.
- IMDA and AI Verify Foundation. *Model AI Governance Framework for Generative AI*. 2024.
- National Institute of Standards and Technology. *Cybersecurity Framework Profile for Artificial Intelligence (Cyber AI Profile)*. NIST IR 8596, preliminary draft, 2025.
- OWASP Foundation. *OWASP AI Exchange*. Current edition.
- W3C. *Web Content Accessibility Guidelines (WCAG) 2.2*. 2023.

<!-- /library -->

---

← [13. AI Risk and Impact Assessment](ch13-ai-risk-and-impact-assessment.md) · [Contents](../../README.md) · [15. Enterprise AI Reference Architecture](ch15-enterprise-ai-reference-architecture.md) →
