← [7. AI in the Business Architecture](ch07-ai-in-the-business-architecture.md) · [Contents](../../README.md) · [9. AI Governance Operating Model](ch09-ai-governance-operating-model.md) →

<a id="sec-workforce-skills-change"></a>

# 8. Workforce, Skills and Change

People decide whether AI creates value, and they decide it every day in small ways. They try a tool twice and return to the old one. They copy an answer without reading it. They discover a use that nobody had planned, and keep it to themselves because they fear the consequences. No architecture can prevent this, and a good one takes it into account. This chapter treats people as part of the enterprise AI architecture. It names the roles that are new and the competencies that existing roles need. It describes literacy programmes that go beyond a video. It shows how tasks and jobs can be redesigned without destroying the skills on which supervision depends. It discusses consultation and trust, and it applies proven methods of change to a technology that itself keeps changing. In the final example, the retailer brings an assistant to its 180 own stores and almost loses one region through a single spreadsheet.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Licences have been distributed, and usage falls after the first month.
> - Job descriptions do not mention AI, although it has changed the work.
> - Training exists, and errors caused by uncritical use continue.
> - Employees or their representatives are worried, and rumours travel faster than information.
> - Experienced people leave, and the remaining ones can no longer judge the system.

> [!TIP]
>
> ### Key Takeaway
>
> Plan people as carefully as platforms. Give new responsibilities a role with time. Teach judgement in the tasks of each group, protect the skills that supervision needs, and consult early. Measure adoption by better work and never by watching individuals.

<a id="sec-roles-competencies-ai"></a>

## 8.1 Roles and Competencies for AI

AI work has produced many new titles. Most of the need, however, lies in familiar roles that receive new duties. This section separates the few roles that must be created from the many that must grow. It links both to competencies that can be observed.

For engineering teams, the *AI Software Engineering Handbook* covers the skills engineers need when agents write code in [Section 22.2](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch22-teams-skills-and-careers.md#sec-skills-needed). <a href="#fig-8-1">Figure 8.1</a> shows that only three roles are new, while many existing roles change and everybody needs the same basic literacy.



<a id="fig-8-1"></a>

![Few new roles, many changed ones, and basic literacy for everybody](../../assets/diagrams/rendered/ch08-roles.png)

*Figure 8.1: Few new roles, many changed ones, and basic literacy for everybody*



<a id="sec_8_1_1"></a>

### 8.1.1 Roles That Are New

**Definition.** A new role is a bundle of duties that no existing position covers and that needs its own time, competence and accountability.

**Purpose.** It ensures that essential work is done by somebody who was chosen for it.

**What it includes.** The table lists the roles that most medium and large enterprises need. A small enterprise may combine several in one person. The titles are less important than the duties. Decision rights for each role follow in <a href="ch09-ai-governance-operating-model.md#sec-ai-governance-operating-model">Chapter 9</a>.

<a id="tbl-8-1"></a>



Table 8.1: New AI roles and the roles they are often combined with

| Role | Main duty | Often combined with |
|:---|:---|:---|
| Enterprise AI architect | Coherence of strategy, portfolio, platforms and controls | Chief or domain architect |
| AI product owner | Value, quality and life of one use | Product owner of the process |
| Evaluation lead | Methods, test cases, thresholds | Quality or data science |
| AI supervisor | Daily observation and correction of a system | Experienced specialist in the domain |
| AI risk specialist | Assessment, controls, independent challenge | Risk, privacy or security |



**Why it is needed.** When supervision is “part of the job”, it is the first thing to disappear on a busy day. A role with hours in the staffing plan survives. The opposite error is also common. Creating a “prompt engineer” for each department isolates an ability that everybody will soon need.

<a id="sec_8_1_2"></a>

### 8.1.2 Roles That Change

**Definition.** A changed role keeps its aim and receives new tasks, loses some old ones or needs another level of judgement.

**Purpose.** It directs attention to the many people whose work is affected without any change of title.

**What it includes.** Buyers who ask suppliers about models and data. Team leaders who assess work that was partly generated. Lawyers who review the use of data for instructions and evaluation. Internal auditors who take samples of AI decisions. Trainers, writers and analysts whose main product can now be drafted in seconds. For each group: which tasks go, which come and which become more important.

**Why it is needed.** Programmes concentrate on specialists. They forget the head of a store, who must decide whether an employee may rely on an answer. If changed roles are described, expectations become clear. If they are not, each manager invents a private rule, and employees learn to ask the one who says yes.

<a id="sec_8_1_3"></a>

### 8.1.3 Competencies That Can Be Observed

**Definition.** A competency is the demonstrated ability to do something well in a real situation.

**Purpose.** It replaces statements such as “good knowledge of AI” with behaviour that can be seen and trained.

**What it includes.** Five competencies matter for almost everybody who works with AI. They are described at three levels, so that a team can compare itself with them in an hour.

<a id="tbl-8-2"></a>



Table 8.2: AI competencies at three levels

| Competency | Basic | Skilled | Leading |
|:---|:---|:---|:---|
| Choosing the task | Knows what is allowed | Recognizes suitable and unsuitable tasks | Finds new uses and describes them |
| Giving context | Uses given templates | Provides facts, limits and examples | Creates templates for others |
| Checking results | Verifies facts before use | Knows typical errors of the task | Designs checks and samples |
| Protecting data and people | Knows the data classes | Notices unfair effects | Advises in difficult cases |
| Taking responsibility | Discloses AI use where required | Rejects a poor result with reasons | Stops a system when necessary |



**Why it is needed.** Knowledge of a product ages with its next version. The five competencies remain valid when the tool changes. They also show an uncomfortable truth: checking results requires knowledge of the subject. AI does not reduce the need for people who know their field.

<a id="sec_8_1_4"></a>

### 8.1.4 Hiring, Developing or Borrowing

**Definition.** The sourcing of skills is the decision about which competencies the enterprise develops internally, hires or obtains from partners.

**Purpose.** It obtains scarce knowledge in time and keeps the critical part in the enterprise.

**What it includes.** <a href="ch03-ai-capability-model-and-maturity.md#sec_3_5_4">Section 3.5.4</a> sets the plan: build broadly, hire a few and borrow with a transfer. This unit adds a test for each choice. Hire when nobody inside could judge the candidate’s work after a year. Develop when knowledge of the process decides the quality of the result. Borrow when the need ends on a known date. Ownership of uses, evaluation and the judgement of risk are never only external. Pay and career paths allow experts to stay experts.

**Why it is needed.** The market offers many people who know the tools and few who know both the tools and the returns process. The second group can be created from the enterprise’s own staff. A partner who takes all the knowledge home at the end of the contract leaves a system that nobody can judge.

<a id="sec_8_1_5"></a>

### 8.1.5 Teams with a Reasonable Load

**Definition.** A reasonable load means that the number of systems, tools and responsibilities of a team stays within what its members can understand well.

**Purpose.** It prevents AI from becoming an additional burden on teams that are already full.

**What it includes.** An estimate of cognitive load for each team before it receives an AI system, following Matthew Skelton and Manuel Pais ([Section 20.3 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch20-operating-model-and-organization-design.md#sec-team-structures)). Something that leaves the team when something new arrives. Support from the AI hub for the first uses, with a planned end. Platforms and templates that hide technical detail. A question in each quarterly review: which team has received too much?

**Why it is needed.** Every use comes with a small service attached. It needs test cases, content, supervision, meetings and reports. A team with four such uses has acquired half a position without noticing it. The first sign is usually a decline in the quality of its original work.

**Example.** The retailer created only three new positions for its AI programme: the enterprise AI architect, an evaluation lead and a platform engineer. In the same period, 26 existing roles received a new paragraph in their description. The most debated one was the regional manager, who was now expected to discuss supervision results with each store. The paragraph had four lines. It raised more questions than all the new positions together, because it affected people who already had enough to do.

> [!WARNING]
>
> ### Common Pitfall
>
> Titles instead of duties. The organization chart shows an “AI champion” in each department, chosen because the person was enthusiastic. There are no hours, no tasks and no authority. After three months the enthusiasm has gone. Give the role half a day a week and a clear task, or do not create it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to obtain AI competence.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Hire specialists | No internal knowledge, demanding systems planned | Quick depth; they need time to learn the business |
> | Develop own staff | Deep process knowledge, stable workforce | Lasting and motivating; slower and needs protected time |
> | Work with a partner | Short-term peak or special subject | Immediate; ownership, evaluation and risk must stay inside |

<a id="sec-ai-literacy-programmes"></a>

## 8.2 AI Literacy Programmes

AI literacy is the ability to use AI sensibly and to recognize its limits in one’s own work. It is a legal topic in the European Union and a practical one everywhere. This section describes programmes that change behaviour. A course that everybody has completed and nobody remembers does not belong among them.

For engineering teams, the *AI Software Engineering Handbook* covers why beginners are needed and how they learn in [Section 22.3](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch22-teams-skills-and-careers.md#sec-junior-engineers). <a href="#fig-8-2">Figure 8.2</a> shows that literacy is built in layers and ends in a practical test at work, not in a course completed.



<a id="fig-8-2"></a>

![A literacy programme in layers, from common rules to practice in the job](../../assets/diagrams/rendered/ch08-literacy.png)

*Figure 8.2: A literacy programme in layers, from common rules to practice in the job*



<a id="sec_8_2_1"></a>

### 8.2.1 What the Law Expects

**Definition.** Article 4 of the <span data-source="eu-regulation-2024-1689">EU AI Act</span> requires providers and deployers to take measures that support AI literacy. It covers their staff and others who operate AI systems for them.

**Purpose.** It makes basic competence part of the responsible use of AI.

**What it includes.** Measures adapted to knowledge, experience, role and context. Regulation (EU) 2026/1744, in force since July 2026, changed the wording. The original text asked for a sufficient level of literacy; the present one asks for supporting measures and guarantees no level for an individual. The European Commission’s guidance requires neither a certificate nor an AI officer, and it recommends internal records. For high-risk systems, a stricter rule remains. Article 26 demands that oversight be assigned to people with the necessary competence, training and authority. For the systems listed in Annex III, this applies from 2 December 2027. <a href="ch11-ai-regulatory-landscape.md#sec-ai-regulatory-landscape">Chapter 11</a> covers the legal framework.

**Why it is needed.** Many programmes were designed for proof of attendance. The law never asked for that, and it asks for it even less now. An enterprise that can show which group learned what, and why, satisfies the requirement and gains something from it.

<a id="sec_8_2_2"></a>

### 8.2.2 Learning by Role

**Definition.** Role-based literacy gives each group the knowledge and practice that its own tasks require.

**Purpose.** It keeps training short, relevant and different for a driver and a director.

**What it includes.** A common core for everybody, of about one hour: what AI is and is not, permitted tools, data rules, typical errors, whom to ask. Then modules by group, as the table shows. Each module uses cases from the work of that group. People who are affected by AI without using it, such as warehouse staff with planned shifts, also receive an explanation.

<a id="tbl-8-3"></a>



Table 8.3: AI learning by role

| Group | Focus | Form | Time |
|:---|:---|:---|:---|
| All employees | Rules, limits, contact point | Short session with own examples | 1 hour |
| Regular users | Good tasks, context, checking | Workshop with real work | 3 hours, repeated |
| Supervisors and reviewers | Error patterns, authority, stopping | Exercises with faulty cases | 1 day and quarterly |
| Managers | Expectations, staffing, fairness | Discussion of cases | Half a day |
| Board and executives | Ambition, appetite, accountability | Two decisions simulated | 2 hours a year |



**Why it is needed.** A general course explains neural networks to cashiers. They forget it by the evening, rightly. Ten minutes on the question “when must I not trust the answer about allergens?” stay in memory, because the situation will occur tomorrow.

<a id="sec_8_2_3"></a>

### 8.2.3 Teaching Doubt

**Definition.** Teaching doubt means training people to notice when a plausible result is wrong.

**Purpose.** It builds the ability on which every form of human oversight depends.

**What it includes.** Exercises with outputs that contain real errors, found in the enterprise’s own systems. A discussion of the signs, and of the cases in which there were none. Rules for the depth of checking according to consequences. Practice in saying no to a confident machine and to a manager in a hurry. Results shared by the group, without ranking individuals.

**Why it is needed.** Introductory training can even increase misplaced trust. In the study of consultants described in <a href="ch05-use-case-discovery-and-intake.md#sec-use-case-discovery-intake">Chapter 5</a>, some participants received a short introduction to working with the model. On the task beyond the model’s abilities, this did not protect them from wrong answers. People need experience with failure, not only with successful examples.

<a id="sec_8_2_4"></a>

### 8.2.4 Practice at the Workplace

**Definition.** Workplace practice is learning that takes place in the actual task, with support from colleagues.

**Purpose.** It turns knowledge from a session into a habit.

**What it includes.** One hour of protected time a week in the first two months. A colleague in the team who can help, with time reserved for it. A collection of examples that worked and examples that did not. Short meetings in which people show each other how they solved a task. Templates that belong to the team and improve with use. A visible route from a good example to the official collection.

**Why it is needed.** Most of what people know about these tools they learned from a neighbour. The enterprise can leave this to chance or give it an hour a week. Ethan Mollick describes employees who hide their use of AI because they expect disapproval or more work. A place where methods are shown openly brings this hidden knowledge to light.

<a id="sec_8_2_5"></a>

### 8.2.5 Knowing Whether It Works

**Definition.** The effect of literacy is the change in behaviour and results that follows from it.

**Purpose.** It directs effort to the content that changes something and ends the rest.

**What it includes.** A short practical test before and after, with five cases to judge. Observation of typical errors in samples of work. The number of questions to the contact point, which should rise at first. Reports of doubtful results by users. Completion rates are recorded for legal reasons and not presented as success. The content is revised every six months, because tools and errors change.

**Why it is needed.** A completion rate of 97% is reassuring and empty. If the share of recognized errors in the practical test rises from 40% to 75%, something has been learned. The test also shows which groups still accept everything, and they can be supported before an incident does the teaching.

**Example.** The retailer’s first online course had 20 minutes of video and ten questions. Ninety-four percent of office staff passed it. An unannounced exercise followed, in which 200 employees received a generated supplier letter with three errors. Only 31% found at least two. The course was replaced by a session with real errors from the enterprise’s own systems, collected by the evaluation lead. Four months later, a similar exercise reached 72%. The collection of errors has since become the most requested document of the AI hub.

> [!WARNING]
>
> ### Common Pitfall
>
> Training on the tool alone. Employees learn where to click and how to phrase a request, and nobody mentions the situations in which they should not use it at all. The next incident comes from a well-trained user. Give the limits as much time as the functions.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the emphasis of the literacy programme.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Broad basic course for all | Start of the programme, legal expectations | Common language; little effect on daily work |
> | Role modules with real cases | Uses are known, groups differ | Changes behaviour; needs experts and preparation |
> | Learning in teams with protected time | Tools are in use, methods vary | Deep and lasting; managers must release the time |

<a id="sec-task-job-redesign"></a>

## 8.3 Task and Job Redesign

AI changes tasks, and tasks form jobs. Between the two lies a decision about how work should be composed. This section shows how to take that decision consciously, with attention to quality, to learning and to the people who will do the work.

For engineering teams, the *AI Software Engineering Handbook* covers overreliance and the skills that must remain in [Section 22.4](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch22-teams-skills-and-careers.md#sec-skill-loss). <a href="#fig-8-3">Figure 8.3</a> shows that a job is taken apart into tasks and put back together, with some skills protected by practice without AI.



<a id="fig-8-3"></a>

![From a job to its tasks and back to a new job](../../assets/diagrams/rendered/ch08-job-redesign.png)

*Figure 8.3: From a job to its tasks and back to a new job*



<a id="sec_8_3_1"></a>

### 8.3.1 Thinking in Tasks

**Definition.** A task analysis divides a job into its activities, with the time, the difficulty and the importance of each.

**Purpose.** It replaces the question “will this job disappear?” with one that can be answered.

**What it includes.** Between ten and twenty tasks per job, described by people who do it. For each: could AI take it over, support it or not contribute at all? The effect on the remaining tasks, which often become more important. Connections between tasks, for instance when a routine activity supplies the knowledge for a difficult one. A result for each task, not one percentage for the job.

**Why it is needed.** Early evidence suggests that work is reorganized before employment changes. Anders Humlum and Emilie Vestergaard linked surveys with administrative data in Denmark. Two years after the first popular chatbot, they found no measurable effect on earnings or hours. They did find new tasks and employers who were changing how work was organized. Such results may change, and they justify attention to tasks instead of headlines.

<a id="sec_8_3_2"></a>

### 8.3.2 Composing Good Jobs

**Definition.** Job composition is the combination of remaining, changed and new tasks into work that a person can do well and willingly.

**Purpose.** It prevents the job from becoming whatever the system left over.

**What it includes.** A sensible mixture of demanding and simpler tasks over the day. Complete pieces of work with a visible result. Influence on the system, at least through feedback that is answered. Contact with customers and colleagues. Reasonable targets for the new mixture. A trial with a few volunteers and an honest evaluation. Payment that reflects additional responsibility.

**Why it is needed.** If the machine receives all pleasant and easy cases, the person is left with complaints for eight hours. The numbers look excellent for two quarters. Then sickness and resignations rise, and the enterprise loses exactly the people who can handle complaints. Work should be designed for the third year and not for the third month.

<a id="sec_8_3_3"></a>

### 8.3.3 Who Gains and Who Does Not

**Definition.** The distribution of effects describes how AI changes performance and conditions for different groups of employees.

**Purpose.** It allows support to go where it is needed and avoids unfair comparisons.

**What it includes.** Results by experience, location, language and type of case. In the customer support study of <a href="ch04-ai-value-economics-and-funding.md#sec-ai-value-economics-funding">Chapter 4</a>, less experienced workers gained much and the most experienced gained little. This has consequences. Experts supply the knowledge that the system passes on, and they gain little themselves. Bonuses based on relative performance may suddenly punish them. Part-time staff may miss the training.

**Why it is needed.** Averages hide dissatisfaction. If the best specialist earns less because the system has lifted everybody else, that person will stop sharing knowledge. An agreement on recognition for contributions to the knowledge base costs little and keeps the source open.

<a id="sec_8_3_4"></a>

### 8.3.4 Protecting Skills

**Definition.** Skill protection consists of measures that preserve abilities which AI use would otherwise weaken.

**Purpose.** It keeps the enterprise able to supervise, to improve and to work without the system.

**What it includes.** A list of the skills that supervision and fallback require. Regular work without AI for the people who hold them. For beginners, an order of learning in which they do the task by hand before they supervise it. Rotation into difficult cases. Tests of unassisted performance in critical areas. A conscious farewell to skills that nobody needs any more.

**Why it is needed.** Medicine offers a warning. A 2025 study in Poland, published in *The Lancet Gastroenterology & Hepatology*, observed 19 experienced endoscopists. Their detection rate in examinations without AI fell from 28.4% to 22.4% after AI had been introduced. The study was observational and cannot prove the cause. It is still a good reason to measure what people can do when the system is absent.

<a id="sec_8_3_5"></a>

### 8.3.5 The Path of Beginners

**Definition.** The beginner’s path is the sequence of tasks through which a new employee becomes an expert.

**Purpose.** It secures the experts of the next decade.

**What it includes.** An inventory of entry-level tasks that AI now performs. A replacement for their learning effect, such as exercises with old cases, joint work with an expert or a period without assistance. AI as a tutor that explains instead of answering, where this works. More conversation with experienced colleagues, planned as part of the job. A yearly check: how many employees have reached the next level, compared with earlier years?

**Why it is needed.** Junior analysts learned by preparing simple reports. If a system prepares them, the enterprise saves the salary of the beginner and loses the training of the expert. The loss becomes visible after five years, when it can no longer be corrected quickly. No quarterly report will show it earlier.

**Example.** Demand planners at the retailer had spent 70% of their time on routine orders for 4,000 products. With the new forecast, this fell to 20%. The first plan reduced the team from 14 to 8. The head of planning proposed another composition. Eleven planners would look after exceptions, promotions and supplier negotiations. Each would plan one product group by hand for a week every quarter. Three positions were not refilled as people left. After a year, planners found 40% more errors in the forecast for promotions than before. Waste in fresh food was lower than the original plan had promised.

> [!WARNING]
>
> ### Common Pitfall
>
> Removing positions on the basis of the demonstration. The savings are booked in the budget before the system has shown its quality in daily work. When exceptions appear, the people who understood them have left. Adjust staffing after the evidence, and use natural turnover wherever the time allows it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose what happens to the time that AI releases.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | More volume with the same staff | Demand is growing | Accepted easily; benefit depends on growth |
> | Better quality and new tasks | Quality or service is a weakness | Motivating; benefit must be measured deliberately |
> | Fewer hours or positions | Cost pressure and proven quality | Visible in the budget; needs consultation, time and fairness |

<a id="sec-employee-consultation-trust"></a>

## 8.4 Employee Consultation and Trust

Employees judge an AI initiative by what it does to them and by how honestly it was explained. In many countries they also have legal rights to information and consultation. This section treats consultation as a source of better design and trust as something that can be damaged in one afternoon. <a href="#fig-8-4">Figure 8.4</a> shows that employees are told something different at each of the five stages, beginning at intake, not at release.



<a id="fig-8-4"></a>

![What employees need to know, and when they need to know it](../../assets/diagrams/rendered/ch08-consultation.png)

*Figure 8.4: What employees need to know, and when they need to know it*



<a id="sec_8_4_1"></a>

### 8.4.1 Early Information

**Definition.** Early information tells employees about a planned AI use before the important decisions have been taken.

**Purpose.** It allows them to contribute and prevents rumours from filling the silence.

**What it includes.** Six answers in plain language: what is planned, why, which data are used, what changes in the work, what will not happen, and who can be asked. An honest “we do not know yet” for open points, with a date. The same information for managers, one day earlier, because employees will ask them first. A repetition at each gate.

**Why it is needed.** People interpret silence, and they rarely interpret it favourably. A vague announcement such as “we are exploring AI to increase efficiency” is read as a plan for dismissals. A precise one about sorting delivery notes causes fewer worries, even if the effect on tasks is the same.

<a id="sec_8_4_2"></a>

### 8.4.2 Rights of Employees and Their Representatives

**Definition.** Consultation rights are legal or agreed rights of employees and their representatives to be informed, heard or asked for consent.

**Purpose.** They balance the interests of employer and employees when technology affects work.

**What it includes.** National rules differ widely, so local advice is necessary. In the European Union, Directive 2002/14/EC sets a general framework, which national law fills in. It includes information and consultation on decisions that may substantially change the organization of work. Many AI uses can meet that description, whatever their risk tier. Article 26 of the <span data-source="eu-regulation-2024-1689">AI Act</span> adds a common minimum for high-risk systems. From 2 December 2027, employers who deploy one at the workplace must inform the affected workers and their representatives before use. Data protection law applies whenever performance or behaviour can be observed. Many enterprises conclude a framework agreement on AI. It covers purposes, data, evaluation of performance and training, so that each use needs only a short supplement.

**Why it is needed.** Late consultation is expensive. A works council that learns about a system after the contract has been signed can only delay it or give in. Both damage the relationship. If it knows the plan at intake, its questions often improve the design. At the retailer, the best list of exceptions for returns came from an employee representative.

<a id="sec_8_4_3"></a>

### 8.4.3 Limits on Monitoring

**Definition.** Limits on monitoring are binding statements about which data on employees an AI system may produce and how they may be used.

**Purpose.** They allow people to use and criticize a system without fear.

**What it includes.** No evaluation of individuals from usage data, except for a security incident with a defined procedure. Results reported for groups of a minimum size. Short retention for questions and conversations. No inference of emotions at work, which the AI Act prohibits apart from medical and safety reasons. Technical enforcement: a report that does not exist cannot be requested. A named person who can be contacted about violations.

**Why it is needed.** An employee who asks the assistant ten times a day may be careful, new or curious. In a ranking, that employee appears weak. After the first such ranking, nobody will ask anything. The enterprise loses its best source of information about gaps in its own knowledge.

<a id="sec_8_4_4"></a>

### 8.4.4 Psychological Safety in the Use of AI

**Definition.** Psychological safety means that people can report errors, doubts and ideas about AI without disadvantage.

**Purpose.** It makes problems visible while they are still small.

**What it includes.** Leaders who speak about their own errors with AI. A simple way to report a wrong result, with an answer within days. Credit for those who stop a system for good reason, even if the alarm proves false. No punishment for disclosed use of an unapproved tool, followed by help in finding an approved one. A clear distinction between honest error and deliberate violation. The cultural side is developed in [Section 20.5 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch20-operating-model-and-organization-design.md#sec-architecture-culture).

**Why it is needed.** Systems fail in patterns, and employees see the pattern first. A cashier knows after two days that the price reader confuses two labels. Whether the enterprise learns this in two days or two months depends on what happened to the last person who complained.

<a id="sec_8_4_5"></a>

### 8.4.5 Fair Treatment Through Change

**Definition.** Fair treatment means that the burden and the benefits of AI are distributed according to stated and defensible principles.

**Purpose.** It maintains cooperation, including the cooperation of those whose work changes most.

**What it includes.** Commitments made early and kept: notice periods, retraining before replacement, priority for internal applicants. Time and money for retraining, in a realistic amount. Support for people for whom the new work is unsuitable. A share of the benefit for the teams that made it possible, for instance better equipment or shorter shifts. Openness about positions that will not be refilled.

**Why it is needed.** The people who know the process are the ones who can make the system good. If they expect to lose from its success, they will not say what is missing in the test cases. A credible commitment is therefore a condition for quality and not an act of generosity.

**Example.** The retailer negotiated a framework agreement on AI with its works council within three months. It has five pages. Two sentences took half of that time. One states that no employee will be assessed on the basis of data from an AI assistant. The other states that nobody will be dismissed because of an AI use within twelve months after its introduction. In return, new uses of the two lower tiers need only a notification with five days for objections. Of the first 20 notifications, two led to a conversation and none to a delay.

> [!WARNING]
>
> ### Common Pitfall
>
> Promising that nothing will change. The sentence calms people for a few weeks and costs credibility for years. Say what will change, what is certain and what is open. People can deal with a difficult truth better than with a friendly untruth that they have already recognized.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to involve employee representatives.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Case by case | Few uses, or no established relationship | Thorough; slow when the portfolio grows |
> | Framework agreement with notification by tier | Many uses, stable relationship | Fast and predictable; requires initial negotiation |
> | Permanent seat on the governance board | AI affects many jobs | Early influence and shared responsibility; needs training for representatives |

<a id="sec-adoption-change-management"></a>

## 8.5 Adoption and Change Management

The general methods of change management apply to AI, and [Section 19.4 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch19-enterprise-transformation-and-modernization.md#sec-change-adoption) describes them. Three features make AI different. The product changes after its introduction, its quality varies from case to case, and people hold strong opinions before they have seen it. This section adapts the methods to these conditions.

For engineering teams, the *AI Software Engineering Handbook* covers the adoption stages of AI in engineering teams in [Section 23.1](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch23-adopting-and-evolving-the-practice.md#sec-adoption-stages). <a href="#fig-8-5">Figure 8.5</a> shows that adoption is a loop in which feedback improves the system before the next group is invited.



<a id="fig-8-5"></a>

![Adoption as a loop between use, feedback and improvement](../../assets/diagrams/rendered/ch08-adoption.png)

*Figure 8.5: Adoption as a loop between use, feedback and improvement*



<a id="sec_8_5_1"></a>

### 8.5.1 A Reason to Change

**Definition.** The reason to change is a convincing answer to the question why this group should work differently.

**Purpose.** It creates willingness, which neither instruction nor training can replace.

**What it includes.** Jeffrey Hiatt’s ADKAR model lists five conditions for an individual: awareness, desire, knowledge, ability and reinforcement. AI programmes often begin with the third. The first two require a problem that the group itself recognizes, a benefit for its own day and an honest statement of disadvantages. John Kotter’s advice on urgency and on early visible successes completes the picture at the level of the organization. The message comes from the direct manager and not only from the top.

**Why it is needed.** “The enterprise must become AI-ready” gives nobody a reason to change on Monday morning. “You will no longer have to call the regional office for every question about a return” does. If no such sentence can be found for a group, the use may not be made for that group.

<a id="sec_8_5_2"></a>

### 8.5.2 Clear Permission

**Definition.** Clear permission is a published statement of which tools and uses are allowed, which are not and which are encouraged.

**Purpose.** It removes the uncertainty that keeps careful people away and lets careless people continue.

**What it includes.** One page with three lists and examples. Who decides in doubtful cases, with an answer within two days. Expectations for each group: may use, should use or must use. Rules on disclosure. The research programme DORA studied AI in software development and found that a clear and communicated position on AI strengthens its benefits. According to the study, clarity matters more than the content of the position.

**Why it is needed.** Without a statement, conscientious employees wait and others experiment in secret. Both groups believe that they are acting correctly. One page ends the situation, and it can be written in a day. Many enterprises have used AI for two years without it.

<a id="sec_8_5_3"></a>

### 8.5.3 Introduction in Steps

**Definition.** A stepwise introduction brings the system to groups one after another and improves it between the steps.

**Purpose.** It limits the effect of early errors and lets each group profit from the experience of the previous one.

**What it includes.** A first group that contains volunteers and sceptics. Steps of increasing size, with a pause for corrections. Conditions for the next step, such as quality, number of open problems and satisfaction. A local contact person for each unit. Support in the first two weeks at the place of work, during working hours and also during the late shift. A comparison with groups that are still waiting.

**Why it is needed.** The first impression of an AI system lasts. If a store receives two wrong answers on the first day, it will not return after the improvement. Each error found in the first ten stores is an error that 170 stores never see.

<a id="sec_8_5_4"></a>

### 8.5.4 Measuring Adoption Properly

**Definition.** Adoption is the regular and sensible use of a system by its intended users, for the tasks that it suits.

**Purpose.** It shows whether the investment has arrived in the work.

**What it includes.** The table distinguishes four levels. All figures refer to groups. Low use is treated as a question to the product and not as a fault of the users. Interviews with people who stopped using the system are especially valuable, because they had a reason.

<a id="tbl-8-4"></a>



Table 8.4: Levels of adoption and example measures

| Level | Question | Example of a measure |
|:---|:---|:---|
| Access | Can people use it? | Share with device, account and training |
| Use | Do they return? | Active in at least three of four weeks |
| Fit | Do they use it for the right tasks? | Share of questions within the scope |
| Effect | Is the work better? | Time to answer, errors, satisfaction |



**Why it is needed.** Numbers of logins rise whenever a manager asks for them. They say nothing about value. A system used by 45% for the right cases may be more successful than one used by 90% because its button cannot be avoided.

<a id="sec_8_5_5"></a>

### 8.5.5 Lasting Change

**Definition.** Lasting change is reached when the new way of working continues without special attention.

**Purpose.** It protects the benefit after the project team has left.

**What it includes.** Handover to a permanent owner with a budget. The old way switched off when the fallback no longer needs it. New working methods in instructions, introductions for new staff and targets. Information about each significant change of the system, because a new model may behave differently. A yearly refresher with new error examples. Recognition for teams that improved the use.

**Why it is needed.** AI systems are updated far more often than people are trained. An employee who has learned to trust the answers about returns should know that the model behind them changed on Tuesday. A short message in the tool is enough. Without it, trust is transferred to something that has not earned it.

**Example.** The agents’ copilot reached 80% regular use in two teams and 35% in a third. The project team wanted to repeat the training. The team leader of the third group suggested sitting beside the agents for a day. The reason was the position of the window: it covered the customer’s address, which this team needed for every call. The window was moved. Use rose to 74% within two weeks, without a minute of training. The adoption checklist now begins with a day of observation.

> [!WARNING]
>
> ### Common Pitfall
>
> Explaining low use with resistance. The report says that employees “are not ready for AI”. In most cases they tried it, it did not help, and they returned to their work. Ask five of them what happened the last time. The answer is usually specific and often cheap to correct.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how strongly to require the use of an AI system.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Voluntary | General tools, varied work | Honest signal about value; slow and uneven spread |
> | Expected, with support | Clear benefit, proven quality | Reaches most people; managers must explain and listen |
> | Part of the process | The flow has been redesigned around it | Complete effect; needs a fallback and a way to object |

<a id="sec-rolling-out-store-assistant"></a>

## 8.6 Worked Example — Rolling Out an Assistant to Store Staff

**Context and constraints.** The policy search for stores belonged to the second wave of the portfolio. The retailer had about 220 stores and 7,200 employees. This roll-out covered the 180 own stores; the 40 acquired stores followed once they used the group’s store systems. Operating rules filled 1,900 pages in four systems. Employees with a question called the regional office, asked a colleague or guessed. The regional offices answered 5,200 calls a month, with a median wait of eleven minutes. Store staff had no personal e-mail account and shared about six handheld devices per store. Many worked part-time or in the evening, and 23 first languages were spoken in the stores. The budget allowed no additional staff in the stores.

**Alternatives considered.** The team from store operations compared three ways of introduction.

<a id="tbl-8-5"></a>



Table 8.5: Options considered for introducing the store assistant

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| All stores on one day, with a video | Fast, cheap | Rejected: no correction possible, evening staff not reached |
| Volunteers first, others when they ask | Friendly | Rejected: results from volunteers would say little |
| Steps of about 28 stores, mixed groups | Learning between steps | Chosen, with waiting stores as comparison |



**Outcome.** The scope was limited to four topics that caused 70% of the calls: returns, promotions, food safety and cash handling. Every answer shows its source, and questions about allergens lead directly to the product database. The assistant answers in the language of the question. It states the rule in the official language as well, so that a supervisor can check it.

The pilot took place in twelve stores, of which six had volunteered and six had been drawn by lot. The works council received the design at intake and added two rules: no names in the log, and deletion of questions after 30 days. Afterwards, six steps of 28 stores followed at intervals of two weeks. <a href="#fig-8-6">Figure 8.6</a> shows that the introduction reached all 180 stores only after the pilot met its condition, in six steps of 28 stores.



<a id="fig-8-6"></a>

![The introduction in stores, with the condition for each next step](../../assets/diagrams/rendered/ch08-retailer-rollout.png)

*Figure 8.6: The introduction in stores, with the condition for each next step*



Each store had one contact person with four paid hours a month. Training took 25 minutes in groups of five, on the sales floor and with the device in hand. Its central part was an exercise with three wrong answers. The next step began only when at least 90% of sampled answers were correct, no serious error was open and the contact people agreed.

**Costs and measures.** Training used 3,000 working hours, and the contact people needed 720 hours a month across all stores. This was the largest cost of the whole use, larger than the technology. Measured by avoided calls alone, the use would not have paid. It was justified by shorter waits for customers and by correct answers on food safety. The first pilot weeks had shown that 14% of the questions had no answer in the manuals. Store operations wrote 86 missing rules before the third step. The table shows the results six months after the last step.

<a id="tbl-8-6"></a>



Table 8.6: Results six months after the store assistant roll-out

| Measure                                            |       Before |     After |
|:---------------------------------------------------|-------------:|----------:|
| Calls to regional offices per month                |        5,200 |     3,200 |
| Median time to an answer                           |   11 minutes | 2 minutes |
| Correct answers in monthly sample                  | Not measured |       94% |
| Employees using it in at least three of four weeks |           0% |       54% |



**Failure scenario.** In the fourth step, use in one region fell from 61% to 22% within ten days. The system worked, and quality had not changed. A visit revealed the cause. A regional manager had wanted to encourage the stores and had asked the device team for data on activity per handheld. Together with the shift plan, the data showed who had asked how often. The manager sent a ranking to the stores, meant as a friendly competition. Employees at the bottom felt exposed, and those at the top were asked why they knew so little. The agreement with the works council had been broken, although nobody had touched the assistant’s own log.

The chief operating officer stopped the ranking on the same day and apologized to the stores in writing. The device data were reduced to daily totals per store. Regional managers received the training for managers, which had been planned for the following quarter. Use returned to 50% after three months, and in the two stores at the bottom of the list it never recovered completely. The lesson entered the policy. Limits on monitoring apply to all data from which use can be derived, and not only to the data of the AI system.

> [!NOTE]
>
> ### Review Checklist — Workforce, Skills and Change
>
> - □ New roles have duties, hours and authority; changed roles have a revised description.
> - □ Ownership, evaluation and the judgement of risk are not left to external partners.
> - □ Literacy differs by role and uses real errors from the enterprise’s own systems.
> - □ The effect of training is tested in practice, not by completion rates.
> - □ Jobs were redesigned from tasks, together with the people who do them.
> - □ Skills needed for supervision and fallback are practised without AI.
> - □ Beginners have a path to expertise although simple tasks are automated.
> - □ Employees and representatives are informed before decisions are final.
> - □ No individual is assessed through usage data from any system.
> - □ Introduction proceeds in steps with conditions, local support and a comparison group.

*Developed as a case:* [The work around two assistants](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/work-around-assistants/index.html).

<a id="sec_8_7"></a>

## 8.7 Chapter Review

<a id="sec_8_7_1"></a>

### 8.7.1 Key Takeaways

- AI needs a few new roles and changes many existing ones; both need time and clear duties.
- Checking AI results requires knowledge of the subject, so expertise becomes more valuable.
- Literacy grows through practice with real errors and not through completed courses.
- Jobs should be composed for people and not consist of what the system has left over.
- Skills that are not practised decline, including those on which supervision depends.
- Trust needs early information, kept commitments and technical limits on monitoring.
- Low adoption is information about the product and the process before it is a problem of people.

<a id="sec_8_7_2"></a>

### 8.7.2 Review Questions

1.  Which duties justify a new AI role, and which belong in the description of an existing one (<a href="#sec-roles-competencies-ai">Section 8.1</a>)?
2.  How did Regulation (EU) 2026/1744 change the literacy requirement of the <span data-source="eu-regulation-2024-1689">EU AI Act</span>, and what stayed in place for high-risk systems (<a href="#sec-ai-literacy-programmes">Section 8.2</a>)?
3.  Why can automating entry-level tasks harm an enterprise years later (<a href="#sec-task-job-redesign">Section 8.3</a>)?
4.  Why should limits on monitoring be enforced technically and not only promised (<a href="#sec-employee-consultation-trust">Section 8.4</a>)?
5.  In the retailer’s case, how was the agreement on monitoring broken without access to the assistant’s log (<a href="#sec-rolling-out-store-assistant">Section 8.6</a>)?

<a id="sec_8_8"></a>

## 8.8 Further Reading

<!-- library:further-reading ch08 -->

- European Commission. *AI Literacy: Questions and Answers*. Consulted December 2026.
- Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act), as amended by Regulation (EU) 2026/1744 (Digital Omnibus on AI). Articles 4 and
  26. 
- European Union. *Directive 2002/14/EC Establishing a General Framework for Informing and Consulting Employees in the European Community*. 2002.
- Brynjolfsson, E., Li, D. and Raymond, L. R. “Generative AI at Work”. *The Quarterly Journal of Economics*, 140(2), 2025.
- Humlum, A. and Vestergaard, E. *Still Waters, Rapid Currents: Early Labor Market Transformation under Generative AI*. NBER Working Paper 33777, 2025.
- Budzyń, K. et al. “Endoscopist Deskilling Risk after Exposure to Artificial Intelligence in Colonoscopy: A Multicentre, Observational Study”. *The Lancet Gastroenterology & Hepatology*,
  2025. 
- Dell’Acqua, F. et al. “Navigating the Jagged Technological Frontier: Field Experimental Evidence of the Effects of Artificial Intelligence on Knowledge Worker Productivity and Quality”. *Organization Science*, 37(2), 2026; first published as a Harvard Business School working paper,
  2023. 
- DORA. *State of AI-assisted Software Development*. Google Cloud, 2025.
- DORA. *DORA AI Capabilities Model*. Google Cloud, 2025.
- Mollick, E. *Co-Intelligence: Living and Working with AI*. Portfolio, 2024.
- Hiatt, J. *ADKAR: A Model for Change in Business, Government and Our Community*. Prosci, 2006.
- Kotter, J. P. *Leading Change*. Harvard Business School Press, 1996.
- Skelton, M. and Pais, M. *Team Topologies: Organizing Business and Technology Teams for Fast Flow*, 2nd ed. IT Revolution, 2025.

<!-- /library -->

---

← [7. AI in the Business Architecture](ch07-ai-in-the-business-architecture.md) · [Contents](../../README.md) · [9. AI Governance Operating Model](ch09-ai-governance-operating-model.md) →
