← [19. Enterprise Agent Architecture](ch19-enterprise-agent-architecture.md) · [Contents](../../README.md) · [21. Assurance, Audit and Certification](ch21-assurance-audit-and-certification.md) →

<a id="sec-architecture-governance-ai"></a>

# 20. Architecture Governance for AI

The previous part described how the shared foundations of AI are built. This chapter asks how an enterprise ensures that they are used, that solutions fit together and that good decisions are repeated. Architecture governance exists in most enterprises, and it often has a mixed reputation. With AI, its weaknesses become more visible. There are more solutions, and the technology changes faster. A review every second Thursday is too late for a team that built its assistant in a week. The answer is not less governance. It is a different distribution: standards that are few and current, reviews for what is really new, and paths on which the right solution is also the easiest one. The chapter also looks at the architects themselves, who use AI for their own work. In the final example, the retailer creates a fast path for low-risk uses. A team then follows it five times in three weeks, correctly each time, and builds something that should never have been allowed.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - AI solutions wait for weeks for an architecture review, or they avoid it.
> - Standards for AI are missing, or they were outdated when they were published.
> - Every team solves access, evaluation and logging in its own way.
> - Exceptions are granted, and nobody knows how many are still valid.
> - Architects use AI for analyses and documents without agreed rules.

> [!TIP]
>
> ### Key Takeaway
>
> Put governance into the path and not beside it. Build standards into templates and automatic checks, and use the time of experienced people for new and risky questions. Always assess what the parts achieve together, since the effect lies in the decision and not in the component.

<a id="sec-ai-architecture-standards"></a>

## 20.1 Standards and Principles for AI Architecture

Standards are decisions made once so that others do not have to make them again. AI needs them as much as other fields do, but with a shorter shelf life. This section shows which standards help and how they stay current. How principles become standards in general is described in [Section 6.1 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch06-enterprise-principles-policies-and-standards.md#sec-principles-hierarchy). <a href="#fig-20-1">Figure 20.1</a> shows the layers by how long they last, from principles reviewed every two to three years down to product recommendations, and that exceptions and incidents feed the review.



<a id="fig-20-1"></a>

![Principles last for years, standards for months](../../assets/diagrams/rendered/ch20-standards.png)

*Figure 20.1: Principles last for years, standards for months*



<a id="sec_20_1_1"></a>

### 20.1.1 Principles for AI Architecture

**Definition.** AI architecture principles are lasting guidelines that direct design decisions for AI solutions.

**Purpose.** They provide an answer when no standard exists for a question.

**What it includes.** Five to seven sentences with a reason and a consequence. The table shows the principles of the retailer. They complement the principles of the strategy (<a href="ch02-ai-strategy-and-ambition.md#sec-ai-strategy-and-ambition">Chapter 2</a>), which are addressed to the business. A test for good principles: a team could reasonably decide otherwise. “We value quality” is not a principle, since nobody would claim the opposite.

<a id="tbl-20-1"></a>



Table 20.1: Principles for AI architecture and their consequences

| Principle | Consequence |
|:---|:---|
| The model is replaceable, the knowledge is ours | Test cases and sources outside the provider’s product |
| Facts come from systems, language comes from models | No prices or stock from the model’s memory |
| Limits are enforced outside the model | Control point before every action |
| The simplest solution that passes the test | Rule before workflow, workflow before agent |
| Every answer can be traced | Sources and versions in the record |



**Why it is needed.** In a field with new products every month, detailed rules are always incomplete. A team that has to decide on an unknown technology on a Tuesday evening can use a principle. It cannot use a standard for last year’s version.

<a id="sec_20_1_2"></a>

### 20.1.2 Which Standards Are Needed

**Definition.** AI architecture standards are binding specifications for recurring technical questions of AI solutions.

**Purpose.** They create uniformity where differences bring no benefit.

**What it includes.** Access to models through the gateway. Identity of uses and agents. Format of records. Minimum of evaluation before release. Connection of tools with an approved protocol, for example the Model Context Protocol in a fixed version. Storage of prompts. Marking of AI-generated content. Not standardized: development framework, prompt style, user interface, as long as the principles are respected. Each standard fits on one page and names its owner, its scope and the automatic check. Five of the retailer’s standards show the form.

<a id="tbl-20-2"></a>



Table 20.2: Five AI architecture standards and their automatic checks

| Standard | Binding sentence | Automatic check |
|:---|:---|:---|
| Model access | Every call passes through the gateway | Build searches for direct connections |
| Identity | Each use and agent has its own identity | Gateway refuses shared accounts |
| Evaluation | No release without owned cases and a threshold | Release needs a result for this version |
| Tools | Only servers from the catalogue, in a fixed version | Comparison of configuration and catalogue |
| Records | Version, sources and action are stored for each answer | Daily sample for empty fields |



**Why it is needed.** The first catalogue is often too long. Forty standards are written because forty questions are conceivable. Teams read none of them. The retailer began with seven and has eleven after two years. Each came into being because at least three teams had solved the same question in different ways.

<a id="sec_20_1_3"></a>

### 20.1.3 States and Shelf Life

**Definition.** The standard life cycle gives each standard a state and a date on which it is examined again.

**Purpose.** It keeps the catalogue credible in a fast field.

**What it includes.** States: trial, recommended, binding, being phased out, ended. Shelf life: six months for young technology, twelve for others. If no one confirms a standard, it automatically falls back to “recommended”. Events that lead to an earlier review: a new version, an incident, several exceptions for the same reason. Announcement of changes with a transition period. The general life cycle of standards is described in [Section 6.3 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch06-enterprise-principles-policies-and-standards.md#sec-standard-lifecycle).

**Why it is needed.** A binding standard that everybody knows to be outdated harms all the others. Teams learn that rules are not meant seriously. The automatic fallback reverses the burden: not the abolition of a standard needs effort but its continuation. After the first year, two of nine standards had fallen back, and no team missed them.

<a id="sec_20_1_4"></a>

### 20.1.4 Mapping to External Frameworks

**Definition.** Framework mapping shows which external requirements are fulfilled by which internal standards and controls.

**Purpose.** It avoids double work and makes evidence reusable.

**What it includes.** Existing frameworks for architecture and IT governance, such as TOGAF and <span data-source="isaca-2026-cobit-7-framework">COBIT</span>, supply processes and terms and remain valid. <span data-source="iso-iec-38507">ISO/IEC 38507</span> describes the consequences of AI for the governing body. <span data-source="iso-iec-5338">ISO/IEC 5338</span> describes life cycle processes for AI systems, based on known standards for systems and software. The mapping is a table and not a new framework. It belongs to the control catalogue (<a href="ch14-responsible-ai-policies-and-controls.md#sec-responsible-ai-controls">Chapter 14</a>).

**Why it is needed.** Auditors, customers and authorities ask in their own language. If every question leads to a new internal rule, the enterprise has five sets of rules after five questions. With a mapping, the same standard answers all five, and the team only needs to know one.

<a id="sec_20_1_5"></a>

### 20.1.5 Decisions With Reasons

**Definition.** An architecture decision record documents an important decision with context, alternatives and consequences.

**Purpose.** It allows others to understand, reuse or revise the decision.

**What it includes.** For AI, three additions are useful. Which assumptions about models does the decision contain, for example on price, quality or context length? When will they be checked? Which measurement supports the decision? A record has one page and lies beside the solution. Decisions for several solutions go into a common, searchable collection. Rejected alternatives are described, since they return with new versions.

**Why it is needed.** “Why do we split documents into sections of 300 words?” In 2023, there was a good reason. The search model of that time read no more than 512 tokens. Without a record, the rule is still followed three years later, whether it helps or not. A recorded assumption with a date would have reported itself.

**Example.** The retailer published its standard “all model calls through the gateway” as binding on 1 March. A check in the build process searched for direct connections to model providers. It found 14 in the first week, of which nine were in one old library. The platform team replaced the library, and nine teams had fulfilled the standard without doing anything. The other five received help. The document explaining the standard has half a page. The check has 40 lines, and it has been read by more teams than the document.

> [!WARNING]
>
> ### Common Pitfall
>
> Standardizing a product because it is currently the best. Six months later, a better one appears, and the standard protects the past. Standardize the interface, the behaviour or the evidence that is required. Name products only as the current recommendation, with a date.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the degree of standardization in the AI field.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Few binding standards at the interfaces | Different domains, fast change | Freedom inside; some duplication accepted |
> | Complete reference stack | Few teams, scarce skills | Quick start, simple support; slower renewal |
> | Recommendations only | First year, still learning | Low resistance; differences grow and become expensive |

<a id="sec-ai-architecture-reviews"></a>

## 20.2 Architecture Reviews of AI Systems

A review is a conversation between people who know a solution and people who know the enterprise. At its best, it improves both. This section describes how to make reviews effective for AI, and when to do without them. [Section 18.2 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch18-enterprise-architecture-governance.md#sec-compliance-reviews) treats compliance reviews for all solutions.

At system level, the *AI Systems Architecture Handbook* covers decision records with evidence in [Section 1.5.2](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch01-ai-systems-architecture-foundations.md#sec_1_5_2). For engineering teams, the *AI Software Engineering Handbook* covers architecture reviews prepared and checked with AI in [Section 16.4](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch16-architecture-work-with-agents.md#sec-architecture-reviews). <a href="#fig-20-2">Figure 20.2</a> shows that the depth of review grows with tier and novelty, from automatic checks to a small group, and that each review ends in at most five findings.



<a id="fig-20-2"></a>

![Three depths of review, chosen by novelty and tier](../../assets/diagrams/rendered/ch20-reviews.png)

*Figure 20.2: Three depths of review, chosen by novelty and tier*



<a id="sec_20_2_1"></a>

### 20.2.1 When a Review Is Needed

**Definition.** Review criteria determine which AI solutions are examined by people, and at what depth.

**Purpose.** They concentrate scarce expertise on solutions in which it changes something.

**What it includes.** Two dimensions. Tier: how serious are the consequences? Novelty: is there an approved pattern for it? Minimal and known: automatic checks only. Minimal and new: a conversation of 30 minutes. Elevated and known: one architect, one hour, for the deviations. Elevated and new, or high-risk: a small group, two dates. <a href="../appendices/appendix-d-review-checklist.md#sec_d_1">Appendix D.1</a> shows the same rule as a table. The team classifies itself, and samples check this. The decision on risk and release is made by the AI governance bodies (<a href="ch09-ai-governance-operating-model.md#sec-ai-governance-operating-model">Chapter 9</a>). The architecture review provides its technical contribution, and it is held once for both.

**Why it is needed.** If all solutions are reviewed, each receives 20 minutes, and the dangerous ones are not distinguished from the others. The retailer’s board had 26 AI subjects in one quarter. In 19 of them, the only result was “no objections”. The remaining seven had deserved the time of the 19.

<a id="sec_20_2_2"></a>

### 20.2.2 The Right Moment

**Definition.** Review timing determines at which points in development an exchange takes place.

**Purpose.** It makes influence possible while changes are still cheap.

**What it includes.** An early conversation of 30 minutes before the first test: problem, idea, pattern, open questions. A second one before the release to real users, with results of the evaluation. For agents, a third when their authority is extended. No complete documents for the first date, a sketch is enough. Availability within three working days. Afterwards, contact with one architect as a permanent partner. Changes in operation are covered by triggers, for example a new source with personal data.

**Why it is needed.** The late review finds real problems and produces frustration, because the solution is finished. The team defends it, and the reviewers appear as opponents. In the early conversation, the same remark is a tip. Of the improvements that the retailer recorded, 80% came from the first 30 minutes.

<a id="sec_20_2_3"></a>

### 20.2.3 Questions That Matter for AI

**Definition.** AI review questions are a short list of subjects in which AI solutions typically fail.

**Purpose.** They guide the conversation to what experience has shown to be critical.

**What it includes.** The table shows eight questions. They supplement the general ones on security, operation and integration. A good answer contains an observation or a measurement. The complete checklist is in <a href="../appendices/appendix-d-review-checklist.md#sec_app_d">Appendix D</a>. The questions are known in advance, and teams can answer them before the conversation.

<a id="tbl-20-3"></a>



Table 20.3: Review questions that matter for AI and their warning signs

| Question | Warning sign |
|:---|:---|
| Which decision changes through the result? | “It supports employees” |
| Why not a simpler solution? | No comparison was made |
| Where do facts come from, and how fresh are they? | “From the model” |
| What happens when the answer is wrong? | “That practically never happens” |
| How do you know that it works? | Demonstration instead of test cases |
| What may it do by itself? | Rights of the developer’s account |
| What does a day at peak load cost? | Average values only |
| Who switches it off, and what then? | Silence |



**Why it is needed.** Experienced reviewers ask these questions automatically, and others do not dare to. With the list, a young architect can hold a good conversation. The question on the consequences of a wrong answer is the most productive. It leads to supervision, tests, limits and fallback within ten minutes.

<a id="sec_20_2_4"></a>

### 20.2.4 Results of a Review

**Definition.** Review results are recorded findings with importance, reason, responsibility and date.

**Purpose.** They turn a conversation into improvement and make reviews comparable.

**What it includes.** Three outcomes: approved, approved with conditions, not yet. Findings in two classes: must be solved before release, or should be improved until a date. At most five findings, ordered by importance. The reason refers to a principle, a standard or an incident. The result is one page and is available on the same day. Follow-up of conditions, automatically if possible. An appeal to the next level within a week.

**Why it is needed.** A list of 34 remarks is polite destruction. The team works on the easiest twenty and overlooks the two that matter. Limiting the number forces reviewers to think about importance. If they cannot name the five most important points, they have not yet understood the solution.

<a id="sec_20_2_5"></a>

### 20.2.5 Learning From Reviews

**Definition.** Review learning evaluates results across many solutions and improves standards, patterns and the platform.

**Purpose.** It ensures that the same finding does not have to be made ten times.

**What it includes.** A quarterly overview of findings by subject. If a finding appears three times, the cause is not the team. Possible answers: template, automatic check, function of the platform, training, change of a standard. Publication of good solutions with the names of the teams. Measures: share of solutions without a review, waiting time, findings that reappeared in operation as incidents. Feedback from teams after each review, one question.

**Why it is needed.** Reviews are expensive teaching. If only one team learns from them, they are private lessons. The retailer found “missing data on freshness” in five reviews in a row. After the sixth, the template received a mandatory field, and the finding disappeared. This was the most useful review of the year.

**Example.** The team for call summaries came to the early conversation with a sketch. It showed that each summary would be stored in the customer record. The architect asked what happens when the answer is wrong. The team had thought of a missing detail. A colleague from the service centre said: “The next agent believes it.” This changed the design. Summaries are now marked as machine-generated, show the three sentences on which they are based and expire after 90 days. The change took one afternoon. Two months later, it would have affected 400,000 records.

> [!WARNING]
>
> ### Common Pitfall
>
> The board as an exam. Teams prepare slides for two weeks, present a perfect world and hope for no questions. Reviewers look for errors in the slides. Both sides have learned nothing about the solution. Look at the running system together, with real inputs and with one that the team did not expect.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the form of architecture review for AI solutions.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central board | Few solutions, high risks | Consistent; becomes a bottleneck quickly |
> | Architects in the domains, common questions | Many solutions, experienced architects | Quick and close; needs exchange between architects |
> | Mutual review by teams | Strong engineering culture | Spreads knowledge; weak in enterprise-wide questions |

<a id="sec-golden-paths-guardrails"></a>

## 20.3 Golden Paths and Guardrails

A golden path is a prepared, supported way from the idea to operation. Guardrails are automatic limits that apply on and beside the path. Together they replace a large part of the reviews. The general concept is described in [Section 6.4 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch06-enterprise-principles-policies-and-standards.md#sec-guardrails-paved-roads), and this section applies it to AI.

For engineering teams, the *AI Software Engineering Handbook* covers architecture checks in the pipeline in [Section 17.4](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-architecture-checks-pipeline). <a href="#fig-20-3">Figure 20.3</a> shows that a team on the golden path gets its checks and evidence built in, while a team with its own solution must prove the same things in a review.



<a id="fig-20-3"></a>

![The golden path contains the checks that others must prove](../../assets/diagrams/rendered/ch20-golden-path.png)

*Figure 20.3: The golden path contains the checks that others must prove*



<a id="sec_20_3_1"></a>

### 20.3.1 What a Golden Path Contains

**Definition.** A golden path for AI is a complete template with which a team can build and operate a certain type of AI use.

**Purpose.** It makes the approved way the fastest one.

**What it includes.** One path per pattern (<a href="ch15-enterprise-ai-reference-architecture.md#sec-enterprise-ai-reference-architecture">Chapter 15</a>): grounded assistant, embedded function, prediction, acting agent. Contents: working example, connection to gateway, identity, evaluation with first test cases, dashboard, prompt storage, entry in the register, documentation prepared for the tier. One command to begin. A person who helps. The path is a product of the platform team, with versions and users. Leaving the path is permitted and has a price: the team must provide the evidence itself.

**Why it is needed.** Documents describe how something should be done. A path does it. With the retailer’s assistant template, a new team has a running system in one hour. Nine of 17 controls for the elevated tier are already fulfilled in it. The team never had to decide to be compliant.

<a id="sec_20_3_2"></a>

### 20.3.2 Guardrails as Code

**Definition.** Guardrails as code are automatic checks in development and operation that prevent or report deviations from standards.

**Purpose.** They enforce rules evenly, immediately and without discussion.

**What it includes.** During development: no direct connections to providers, no keys in the code, evaluation present, entry in the register. At release: thresholds reached, approval for the tier available. In operation: limits of cost and actions, sources with a valid date, model version supported. Two effects: block for serious cases, report for others. Every message explains the reason and the solution. An exception is possible in the same place. The checks themselves are tested and have an owner.

**Why it is needed.** A rule that a person must check is checked on good days. An automatic one works on Friday evening too. It is also fairer, because it does not know the team. Teams accept a machine’s “no” more easily if it comes after two seconds and tells them what to do.

<a id="sec_20_3_3"></a>

### 20.3.3 What Cannot Be Automated

**Definition.** The limits of automation are questions of governance that require human judgement.

**Purpose.** Naming them prevents a green check mark from replacing thinking.

**What it includes.** Is the purpose sensible and fair? Is the test set realistic? Is the supervising person really able to intervene? Do several uses affect the same people? Is the tier correct? Automatic checks can confirm that an answer is present, not that it is true. Therefore: samples by people on the golden path too, about one in ten. A check whose result is always green is examined for its usefulness.

**Why it is needed.** The more smoothly the path works, the greater the temptation to believe that everything on it is safe. A check can determine that an assessment exists. The retailer found one in which the field “affected groups” contained the text “none, see above”. Above it, there was nothing. The check had been satisfied for four months.

<a id="sec_20_3_4"></a>

### 20.3.4 Feedback From Those Who Leave the Path

**Definition.** Path feedback evaluates why teams do not use a golden path or leave it.

**Purpose.** It improves the path and discovers new patterns.

**What it includes.** A conversation of 15 minutes with every team that leaves, without reproach. Reasons in categories: missing function, unsuitable pattern, too slow, unknown, own preference. If the same reason appears three times, the path is changed. A good solution beside the path can become the next path. Measures: share of new uses on the path, time to first operation, satisfaction. A target of 80% is better than one of 100%.

**Why it is needed.** If all teams are on the path, it is either perfect or forced. The second is more probable. Those who leave are often the most experienced, and they know something that the platform team does not. The retailer’s path for documents with tables was created by a team that had left the assistant path with a lot of complaining.

<a id="sec_20_3_5"></a>

### 20.3.5 Maintaining the Path

**Definition.** Path maintenance keeps templates, checks and existing solutions up to date.

**Purpose.** It ensures that yesterday’s golden path does not become today’s debt.

**What it includes.** Versions of the template and a view of which solutions use which. Improvements to components, so that they reach existing solutions by update and not by copying. Automatic proposals for changes to teams. Support for the last two versions. A yearly test: does a new team reach the goal with the current template? Removal of old paths. A fixed budget, about one fifth of the platform team’s time.

**Why it is needed.** A template is copied, and from this moment the copy ages. After a year, there are 14 solutions with 14 states. If a security weakness is found, it must be corrected 14 times. The more is contained in shared components and the less in the copied part, the longer the path remains golden.

**Example.** The first golden path of the retailer was for assistants that answer from documents. Before it existed, a team needed eleven weeks from funding to a version in the test environment. With it, the time was four weeks (<a href="ch15-enterprise-ai-reference-architecture.md#sec-enterprise-ai-reference-architecture">Chapter 15</a>). In the first year, nine of eleven new assistants used the path. Two left it. One needed a language that the search did not support, which was then added. The other had a chief developer who preferred to do everything alone. After seven months, this solution was moved to the path, when the only person who understood it went on parental leave.

> [!WARNING]
>
> ### Common Pitfall
>
> A path that only leads to the start. The template creates a running example within an hour, and then the team is alone with operation, tests and evidence. Measure the path from the idea to the hundredth day of operation, and invest where teams lose the most time.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how strongly guardrails intervene.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Report only | New rule, unknown effects | Learning without obstruction; needs someone who reads |
> | Block at release | Tested rule, clear solution | Reliable; false alarms cost trust |
> | Block in operation | Danger to people, data or money | Strong protection; can stop business processes |

<a id="sec-ai-exceptions-debt"></a>

## 20.4 Exceptions, Debt and Waivers

No set of rules fits all cases, and AI produces unusual cases reliably. How an enterprise deals with exceptions says more about its governance than the rules do. [Section 6.5 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch06-enterprise-principles-policies-and-standards.md#sec-exceptions-dispensations) describes exceptions in general.

At system level, the *AI Systems Architecture Handbook* covers where technical debt accumulates in an AI system in [Section 23.2](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch23-evolving-ai-systems.md#sec-ai-technical-debt). <a href="#fig-20-4">Figure 20.4</a> shows that every exception has an owner and an end date, can be extended only once, and that more than three of the same kind change the standard.



<a id="fig-20-4"></a>

![An exception is a loan with a date and an owner](../../assets/diagrams/rendered/ch20-exceptions.png)

*Figure 20.4: An exception is a loan with a date and an owner*



<a id="sec_20_4_1"></a>

### 20.4.1 What an Exception Is

**Definition.** An exception is a limited, documented permission to deviate from a standard.

**Purpose.** It makes necessary deviations possible without hollowing out the rule.

**What it includes.** Request with the standard, reason, risk, compensating measure, end date and plan for return. Decision by the owner of the standard, or by the board for elevated risk. Answer within five days. Listing in a public register. Maximum duration of six months, with one extension. Not possible: exceptions from legal duties and from the red lines (<a href="ch02-ai-strategy-and-ambition.md#sec-ai-strategy-and-ambition">Chapter 2</a>). A request that shows the standard to be wrong leads to its change.

**Why it is needed.** If there is no official exception, there are unofficial ones. They have no date, no owner and no compensating measure. An easy, honest procedure makes them visible. The number of requests is information and not a disgrace, neither for the team nor for the standard.

<a id="sec_20_4_2"></a>

### 20.4.2 AI Debt

**Definition.** AI debt is the future effort created by today’s shortcuts in models, prompts, data, tests and connections.

**Purpose.** Recognizing it allows conscious decisions on when to incur and when to repay it.

**What it includes.** Typical forms: missing test cases, prompts with patches, copies of data, models before their end of support, knowledge in one head, manual steps in evaluation. For each: interest, meaning how much extra effort arises per month, and the event at which it falls due. A short list per use, reviewed every quarter. A share of capacity for repayment. It is part of the capacity for renewal in <a href="ch23-evolving-the-enterprise-ai-architecture.md#sec_23_3_3">Section 23.3.3</a> and is not added to it. The shared platform has debts as well (<a href="ch16-shared-ai-platform-strategy.md#sec-shared-ai-platform-strategy">Chapter 16</a>).

**Why it is needed.** AI debt has a special property: it falls due at a date set by others. If the provider retires the model in September, the missing test cases are due in August. Teams that knew their list planned the summer accordingly. The others discovered it.

<a id="sec_20_4_3"></a>

### 20.4.3 Exceptions for Experiments

**Definition.** Experimental freedom is a general, limited exception for tests in a protected environment.

**Purpose.** It allows quick learning without individual requests.

**What it includes.** A frame instead of a permission: invented or public data, no effect on customers and employees, cost limit, duration of up to eight weeks, separate environment. Inside this frame, any model and any tool may be used, except those that are generally prohibited. At the end, the experiment is deleted or enters the normal procedure. The environment expires automatically. A page with results, including those that failed.

**Why it is needed.** Standards protect operation and hinder discovery. If an experiment needs an exception with a plan for return, there will be no experiments. The opposite danger is the experiment that quietly becomes operation. The automatic expiry solves both, and it needs no discussion with anyone.

<a id="sec_20_4_4"></a>

### 20.4.4 Collective Deviations

**Definition.** A collective deviation exists when many solutions differ from the same standard.

**Purpose.** Recognizing it leads to a correction of the rule instead of a series of single cases.

**What it includes.** Evaluation of the exception register by standard. A threshold: more than three open exceptions with the same reason lead to a review of the standard. Results: change, clarify, improve the platform or insist and help. Notification of all those affected. Distinction between a standard that does not fit and one that is inconvenient. The second needs support or better reasons, and not abolition.

**Why it is needed.** After eight exceptions from one rule, the rule is the exception. Each one was granted for good reasons and by different people. Only the sum shows that the standard prescribes a storage period that no provider supports. Nobody had looked at the sum, since each case was closed.

<a id="sec_20_4_5"></a>

### 20.4.5 Ending Exceptions

**Definition.** Exception closure ensures that deviations are corrected or consciously continued at their end date.

**Purpose.** It prevents temporary solutions from becoming permanent.

**What it includes.** Automatic reminders eight and two weeks before the end. Three possibilities: closed with evidence, extended once with a new decision, or escalated. Report to the management of the domain, with cost and risk. A connection with the guardrails: the check that has been switched off is active again after the end date. Measure: share of exceptions beyond their date. Target below 5%.

**Why it is needed.** At the beginning, the retailer’s register contained 41 exceptions, 29 of them expired. The oldest came from a person who had left four years earlier. The re-activation of the check was announced eight weeks in advance. In these weeks, 22 of the 29 were corrected. Good will had not been the problem. There had simply never been a day on which it was necessary.

**Example.** The team for the invoice reader requested an exception from the standard on evaluation. Its supplier did not permit automatic access to the results. The compensating measure was a manual sample of 50 invoices per month. The exception was valid for six months. In the fifth month, two other teams had requested the same for other suppliers. The standard was not changed. Instead, purchasing received a new requirement for contracts: access to results in a machine-readable form (<a href="ch18-sourcing-models-and-vendors.md#sec-sourcing-models-vendors">Chapter 18</a>). The three exceptions ended with the next contract renewal, and there has been no fourth.

> [!WARNING]
>
> ### Common Pitfall
>
> The exception as a reward for persistence. Whoever asks long enough or high enough in the hierarchy receives permission. The others learn from it. Let the owner of the standard decide by written criteria, publish decisions, and treat a request from the managing director like any other.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to react when a use violates a standard and is already in operation.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Stop until corrected | Danger to people, data or law | Clear protection; business interruption |
> | Exception with compensating measure and date | Limited risk, correction takes weeks | Continuity; needs reliable follow-up |
> | Change the standard | Several cases, the rule does not fit | Honest; must not look like giving in |

<a id="sec-ai-architecture-practice"></a>

## 20.5 AI in the Architecture Practice

Architects govern AI, and they use it. Both roles should be consistent. [Section 22.5 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-in-ea-practice) describes the possibilities for the architecture practice. This section deals with rules, quality and effects on the profession.

For engineering teams, the *AI Software Engineering Handbook* covers the architecture decisions that stay human in [Section 16.5](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch16-architecture-work-with-agents.md#sec-decisions-stay-human). <a href="#fig-20-5">Figure 20.5</a> shows that AI collects, compares and drafts, while the architect checks, weighs and decides, and that questions without a good answer go back into the standards.



<a id="fig-20-5"></a>

![AI prepares, architects decide and remain responsible](../../assets/diagrams/rendered/ch20-practice.png)

*Figure 20.5: AI prepares, architects decide and remain responsible*



<a id="sec_20_5_1"></a>

### 20.5.1 Where AI Helps Architects

**Definition.** AI assistance in architecture supports the collection, analysis, drafting and communication of architecture information.

**Purpose.** It gives architects more time for conversations and decisions.

**What it includes.** Good results: summaries of long documents, comparison of a design with standards, first drafts of decision records, questions about the application landscape, explanations for different target groups. Moderate results: discovering interfaces in code, estimating the effects of changes. Weak results: weighing interests, recognizing unspoken concerns, deciding with incomplete knowledge. The division is reconsidered every year, because the limits move.

**Why it is needed.** Architects spend a large part of their time searching and writing. If this becomes faster, there are two possibilities: more documents, or more conversations. The first happens by itself. The second must be intended, and it is the one that improves solutions.

<a id="sec_20_5_2"></a>

### 20.5.2 An Assistant for Standards

**Definition.** A standards assistant answers questions of teams on principles, standards, patterns and paths, with sources.

**Purpose.** It makes architecture knowledge available at the moment of need.

**What it includes.** Sources: standards, decision records, golden paths, exceptions with reasons. Answers with a link and the state of the standard. A clear limit: it explains and does not approve. Hand-over to an architect with the conversation so far. Weekly evaluation of questions without a good answer, as a list of tasks. The assistant is itself an AI use, with owner, tier, evaluation and register entry. It follows the golden path.

**Why it is needed.** The assistant shows whether architects can live with their own rules. In the retailer’s case, the architecture team needed three weeks for its own approval. It had believed that it took one. Five improvements to the procedure followed from this experience, before a single question had been answered.

<a id="sec_20_5_3"></a>

### 20.5.3 Checking Designs With AI

**Definition.** AI-supported design checks compare designs or code with standards and patterns, and report possible deviations.

**Purpose.** They extend the reach of reviews beyond what people can read.

**What it includes.** Preliminary check before the review conversation: missing information, deviations from standards, similar existing solutions. Marking of each finding as a hint with its source. Decision by a person. Measurement: how many hints were useful? Below 50%, the check is improved or switched off. No use of the results to assess people. Deterministic checks have priority wherever a rule can be expressed exactly.

**Why it is needed.** Language models can read designs in any form, including drawings and prose. This is valuable, because half of architecture knowledge exists only there. They also find problems that do not exist, and describe them convincingly. An architect who passes on ten invented findings loses more trust than the tool can ever bring in.

<a id="sec_20_5_4"></a>

### 20.5.4 Quality and Honesty of Architecture Work

**Definition.** Honest use of AI in architecture means that contributions of AI are checked, and where relevant disclosed, by the responsible person.

**Purpose.** It preserves the credibility of architecture documents.

**What it includes.** Whoever signs has read, understood and checked. Facts on systems come from the repository and not from the model. Sources are opened and not only listed. Drafts are marked until they have been checked. Shorter documents: a text that its author did not want to write probably does not need to be read. Confidential information only in approved tools. The same rules apply to external consultants.

**Why it is needed.** A consultant delivered an analysis with 60 pages in two days. It was well written and contained three systems that the retailer had never owned. It took a week to notice, since no reader had reached the end. Both facts deserved attention.

<a id="sec_20_5_5"></a>

### 20.5.5 The Changing Role of Architects

**Definition.** The changing role describes how tasks and skills of architects shift when AI takes over parts of their work.

**Purpose.** It helps the practice to develop in time.

**What it includes.** Less: collecting, formatting, describing. More: clarifying problems, designing guardrails, connecting domains, explaining consequences. Gregor Hohpe’s image of the architect who rides the elevator between the engine room and the penthouse fits well. AI makes both ends more talkative, and the connection remains human work. New knowledge: evaluation, model behaviour, regulation. Practice for beginners, who used to learn by collecting and describing. The role of the enterprise AI architect is described at the beginning of this book.

**Why it is needed.** If an assistant answers questions on standards, architects who mainly answered such questions feel superfluous. In fact, teams come with better questions. After the introduction, the retailer’s architects held 30% fewer conversations, and these took twice as long. Three quarters of them concerned problems for which there was no standard.

**Example.** The standards assistant answered 1,900 questions in its first half year, 84% of them without an architect. The most frequent question was not technical: “Do I need a review for this?” It had been asked 310 times. The architecture team understood this as a finding about itself. It replaced its three-page procedure with four questions on the start page. In the following quarter, the question was asked 40 times.

> [!WARNING]
>
> ### Common Pitfall
>
> More paper with less effort. AI writes complete architecture documents, and governance accepts them because all chapters are filled. The amount of text grows, while the amount of thought remains the same. Reduce the required documents when writing becomes easy, and ask for decisions, measurements and open questions.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the role of AI in architecture reviews.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Preparation for reviewers only | Quality of hints is still unknown | Safe; benefit limited to architects |
> | Preliminary check for teams, before the conversation | Useful hints above 50% | Better designs arrive; false hints cost teams’ time |
> | Release without a person for the minimal tier | Exact rules, samples, reversible | Quick; needs supervision of the check itself |

<a id="sec-fast-path-low-risk"></a>

## 20.6 Worked Example — A Fast Path for Low-Risk AI

**Context and constraints.** In the second year, the retailer’s teams built small AI helpers in growing numbers: a translator for supplier e-mails, a search in manuals, a tool that sorts requests. The release procedure handled 46 new uses in the year, and 27 of them were minimal. For these, the median time was still 19 days, although nothing was ever changed. A quick procedure for purchased tools already existed (<a href="ch14-responsible-ai-policies-and-controls.md#sec-responsible-ai-controls">Chapter 14</a>). It did not cover solutions that teams build themselves. The architecture and AI governance functions were asked for a path of at most two days, without additional staff.

**Alternatives considered.** The working group had three proposals.

<a id="tbl-20-4"></a>



Table 20.4: Options considered for reviewing low-risk AI

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| No examination of minimal uses | No effort | Rejected: the classification itself would be unchecked |
| Delegation to domain architects | Knowledge of the business | Rejected as the only measure: 27 cases, still by hand |
| Automatic path with a declaration and samples | Hours instead of weeks | Chosen |



**Outcome.** The team answers six questions, starts from a golden path, and the platform checks nine points. The table shows the most important ones. If everything is fulfilled, the use is released immediately. One in ten is examined by a person afterwards.

<a id="tbl-20-5"></a>



Table 20.5: Steps of the fast path

| Step | Content | Performed by |
|:---|:---|:---|
| Declaration | Purpose, decision, data, people affected, actions, owner | Team, ten minutes |
| Automatic checks | Gateway, data class, no actions, test cases, budget, register | Platform, minutes |
| Release | Valid for twelve months, up to 200 users | Automatic |
| Sample | One in ten, within two weeks | Domain architect |



<a href="#fig-20-6">Figure 20.6</a> shows the fast path with the question that was added at its start, which decision the use feeds, after three uses were found to serve one decision.



<a id="fig-20-6"></a>

![The fast path, and the question that was missing at its beginning](../../assets/diagrams/rendered/ch20-retailer-fast-path.png)

*Figure 20.6: The fast path, and the question that was missing at its beginning*



**Costs and measures.** The path cost 65 days to build. The median time for minimal uses fell from 19 days to three hours. In the first half year, 52 uses took it. The agenda of the review meeting became shorter by a third, and the time per elevated use rose from 20 to 45 minutes. Of the six samples examined, five were in order. One had the wrong data class and was corrected.

**Failure scenario.** In the seventh month, an owner of a small hotel complained. The hotel had bought bed linen from the retailer on account for eleven years. Now its order had been refused, “for internal reasons”. The service centre could not explain it. The search led to the finance department for business customers, and to five small helpers.

The first summarized payment histories. The second collected public information on companies. The third sorted customers’ e-mails by tone. The fourth translated all of this into a table. The fifth suggested a payment limit from the table. Each had taken the fast path. Each declaration was true: internal, no actions, no personal data beyond the permitted class, support for employees. Employees accepted the suggestion in 96% of cases. Together, the five had assessed the creditworthiness of 1,300 business customers, and 210 of these were sole traders, thus individuals. For individuals, this is a high-risk use under the <span data-source="eu-regulation-2024-1689">AI Act</span>. It had no assessment, no information for those affected and no effective supervision.

The team had not tried to avoid the rules. It was proud of its simple parts, and the path had praised it five times. The suggestion function was switched off on the same day. All refusals of the previous ten weeks were examined by people, and 37 were corrected, the hotel among them. The use then went through the normal procedure and returned after four months, for companies only.

The fast path was kept. Its first question changed. It had asked: “What does this tool do?” Now it asks: “Which decision does the result feed, and which other tools feed the same one?” The register groups uses by decision. Three uses for the same decision trigger a conversation. The samples are no longer drawn at random only. They prefer teams with several releases in a short time. This is usually a sign of enthusiasm, and enthusiasm deserves company.

> [!NOTE]
>
> ### Review Checklist — Architecture Governance for AI
>
> - □ Principles are few, and a reasonable team could decide otherwise.
> - □ Every standard has an owner, a state, a review date and, where possible, a check.
> - □ Depth of review follows tier and novelty.
> - □ The first conversation takes place before the first test.
> - □ Reviews result in at most five findings with a reason and a date.
> - □ A golden path exists for each frequent pattern and includes operation.
> - □ Guardrails explain the reason and the solution.
> - □ Exceptions expire, and repeated ones lead to a review of the standard.
> - □ Architects follow their own rules when they use AI.
> - □ Uses are examined together when they contribute to the same decision.

<a id="sec_20_7"></a>

## 20.7 Chapter Review

<a id="sec_20_7_1"></a>

### 20.7.1 Key Takeaways

- Principles give orientation for years, while AI standards need a date of expiry.
- Reviews are most useful before the first test and for new or risky solutions.
- Golden paths make compliance a side effect of convenience.
- Automatic checks confirm that something is present, and people judge whether it is true.
- Exceptions are normal if they have a reason, an owner and an end.
- AI relieves architects of collecting and describing, not of deciding.
- Several harmless parts can form a high-risk decision.

<a id="sec_20_7_2"></a>

### 20.7.2 Review Questions

1.  Why should a standard lose its binding state automatically if nobody confirms it (<a href="#sec-ai-architecture-standards">Section 20.1</a>)?
2.  Which two dimensions determine the depth of a review (<a href="#sec-ai-architecture-reviews">Section 20.2</a>)?
3.  What can a guardrail check, and what must remain with people (<a href="#sec-golden-paths-guardrails">Section 20.3</a>)?
4.  How does AI debt differ from other technical debt with regard to its due date (<a href="#sec-ai-exceptions-debt">Section 20.4</a>)?
5.  Which change to the fast path makes it possible to recognize combined uses (<a href="#sec-fast-path-low-risk">Section 20.6</a>)?

<a id="sec_20_8"></a>

## 20.8 Further Reading

<!-- library:further-reading ch20 -->

- ISO/IEC 38507:2022. *Information technology — Governance of IT — Governance implications of the use of artificial intelligence by organizations*.
- ISO/IEC 5338:2023. *Information technology — Artificial intelligence — AI system life cycle processes*.
- ISACA. *COBIT 7: Governance and Management Objectives*. COBIT 7 Digital Platform, November 2026.
- The Open Group. *The TOGAF Standard, 10th Edition*. 2022.
- Agentic AI Foundation. *Model Context Protocol Specification*, version 2026-07-28.
- Bozdag, E. and Bennati, S. *AI Governance Engineering*. Manning, early access.
- Lu, Q., Zhu, L., Whittle, J. and Xu, X. *Responsible AI: Best Practices for Creating Trustworthy AI Systems*. Addison-Wesley, 2023.
- Hohpe, G. *The Software Architect Elevator*. O’Reilly Media, 2020.
- Ford, N., Parsons, R., Kua, P. and Sadalage, P. *Building Evolutionary Architectures*. O’Reilly Media, 2nd edition, 2022.
- MADR contributors. *Markdown Architectural Decision Records (MADR)*, version 4.0.0.
- Nygard, M. “Documenting Architecture Decisions”. Cognitect blog, 2011.

<!-- /library -->

---

← [19. Enterprise Agent Architecture](ch19-enterprise-agent-architecture.md) · [Contents](../../README.md) · [21. Assurance, Audit and Certification](ch21-assurance-audit-and-certification.md) →
