← [16. Shared AI Platform Strategy](ch16-shared-ai-platform-strategy.md) · [Contents](../../README.md) · [18. Sourcing Models and Vendors](ch18-sourcing-models-and-vendors.md) →

<a id="sec-data-knowledge-foundations"></a>

# 17. Data and Knowledge Foundations

Every competitor can rent the same models. What they cannot rent is the enterprise’s own knowledge of its products, customers and processes. This knowledge decides whether an AI use is valuable, and its condition decides whether the use is safe. In most enterprises, that condition is disappointing. Tables have been governed for years, while the documents that a language model reads have no owner, no date and several versions. This chapter extends data governance to the new uses. It treats knowledge as an asset with owners, clarifies who may use which content for what, and explains quality as fitness for a purpose. The final example prepares the product knowledge of the retailer for AI. It ends with a letter from a publisher whose test reports an assistant had been quoting to customers.

The data trilogy develops the subject of this chapter in three books. The *Data Governance Handbook* covers policy, privacy and the data lifecycle from [Section 1.1](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch01-data-governance-foundations.md#sec-what-data-governance-is-for). The *Data Architecture Handbook* covers stores, platforms and resilience from [Section 1.1](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch01-data-architecture-foundations.md#sec-what-data-architecture-decides). The *Data Engineering Handbook* covers pipelines, data products and their operation from [Section 1.1](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch01-data-engineering-foundations.md#sec-de-lifecycle).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Pilots work with prepared data and fail with the real data of the enterprise.
> - An assistant gives answers from documents that are outdated or contradict each other.
> - Nobody can say whether certain data may be used for training or for prompts.
> - Each AI team builds its own copy of the same documents.
> - A model works well on average and badly for a certain group or region.

> [!TIP]
>
> ### Key Takeaway
>
> Prepare data and knowledge for a use and not for “AI” in general. Every source that a model reads needs an owner, a validity, a permitted purpose and a way of being removed. If one of these four is missing, the source is a risk that looks like an asset.

<a id="sec-data-governance-ai"></a>

## 17.1 Data Governance for AI

Data governance exists in most large enterprises. It was created for reports, master data and data protection. AI adds new kinds of use and asks old questions in a new way. This section shows what remains and what must be added. The organization of data governance as such is described in [Section 10.5 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch10-enterprise-information-and-data-architecture.md#sec-data-governance).

<a href="#fig-17-1">Figure 17.1</a> shows that AI needs only four additions to the data governance most enterprises already have, starting with owners for documents.



<a id="fig-17-1"></a>

![Existing data governance and the additions for AI](../../assets/diagrams/rendered/ch17-governance.png)

*Figure 17.1: Existing data governance and the additions for AI*



<a id="sec_17_1_1"></a>

### 17.1.1 Four Ways of Using Data

**Definition.** AI uses data in four ways: to train or adapt a model, as context for an answer, as test data, and as records of operation.

**Purpose.** The distinction makes rules precise, since each way has its own risks.

**What it includes.** The table shows the four ways and the question that matters most for each. The same document can be harmless as context and problematic in training. Once a model has been trained with it, the content cannot simply be deleted. Rules that speak of “the use of data for AI” without this distinction are either too strict or too weak.

<a id="tbl-17-1"></a>



Table 17.1: Four ways AI uses data

| Way of use | Example | Decisive question |
|:---|:---|:---|
| Training or adaptation | Sales history for a forecast | May the content remain in the model permanently? |
| Context | Return rules for an answer | Is it valid today, and may this person see it? |
| Test | Real customer questions | Does it represent reality, and is it protected? |
| Records | Prompts and answers | How long do we keep what people wrote? |



**Why it is needed.** Many policies were written for training, because that was the first public discussion. In practice, most enterprises train little and use a great deal as context. The most frequent errors are therefore outdated texts and missing access rights, and the policy is silent about both.

<a id="sec_17_1_2"></a>

### 17.1.2 Extending Roles, Not Inventing Them

**Definition.** Extended data roles add tasks for AI to existing owners and stewards of data.

**Purpose.** They avoid a second organization for the same data.

**What it includes.** The data owner decides on new purposes, including training. The steward maintains descriptions that a machine can use as well. A knowledge owner is added for documents that previously had none. The AI product owner names the sources of a use and is responsible for their selection. The data protection officer advises on personal data. Disputes go to the existing data board. The AI board receives only cases that affect the tier of a use.

**Why it is needed.** An enterprise that creates “AI data stewards” beside existing ones has two people for one table and none for the documents. The gap lies in unstructured content. There, new owners are really needed, and they are found in the business departments that write the texts.

<a id="sec_17_1_3"></a>

### 17.1.3 Purpose and Permission

**Definition.** A data permission states for which AI purposes a data set may be used, and under which conditions.

**Purpose.** It answers the question of teams once, instead of in each project.

**What it includes.** A field in the catalogue for each of the four ways: permitted, permitted with conditions, not permitted, not yet decided. Conditions such as removal of names, own environment only, no transfer to providers. Reason and date. The decision of the owner, prepared with data protection and legal functions. A short route for data that is “not yet decided”. Inheritance: what is derived from a data set carries its restrictions.

**Why it is needed.** Without this field, each team asks four functions and receives four answers after six weeks. Or it asks nobody. The retailer decided on its 60 most requested data sets in eleven afternoons. Since then, two thirds of the questions are answered by looking in the catalogue.

<a id="sec_17_1_4"></a>

### 17.1.4 Lineage From Source to Answer

**Definition.** Lineage for AI makes it traceable which sources contributed to a model, a test or an answer.

**Purpose.** It allows the correction of errors at their origin and shows the effect of changes.

**What it includes.** For answers: the sources with version and place, stored in the record. For models: the data sets of the training with their state and filters. For indexes: when each document was included. In the reverse direction: which uses depend on this document? A level of detail according to tier. For purchased models, only the provider’s public summary may be available, which is a gap that is noted.

**Why it is needed.** A customer receives a wrong statement. The team corrects the prompt, although the error was in a document that three other uses are reading too. With lineage, the question “who else reads this?” takes a minute. Without it, the answer comes from the next customer.

<a id="sec_17_1_5"></a>

### 17.1.5 Protection of Data in AI Flows

**Definition.** Data protection in AI flows applies classification, access and minimization to prompts, indexes, tests and records.

**Purpose.** It prevents an AI use from becoming a side entrance to protected data.

**What it includes.** Access rights of the source apply to search results as well. Classification travels with the copy. Only the necessary fields enter a prompt. Personal details are removed or replaced where the task does not need them. Records have a period of storage and restricted access. A search for sensitive content before a collection is indexed. The controls for data are described in [Section 14.5 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch14-data-security-architecture.md#sec-securing-analytics), and the analysis of threats to privacy in [Section 16.1](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch16-privacy-engineering-architecture.md#sec-privacy-threat-modelling).

**Why it is needed.** An index makes everything easy to find, including things that were safe only because they were hard to find. Many enterprises learned this with their first general assistant. A folder with salary lists had been open to everybody for years. The assistant did not create the hole. It put a signpost in front of it.

**Example.** The retailer had 214 data sets in its catalogue and good roles for them. The review for the first twelve uses showed that they were reading 31 data sets and 11 collections of documents. All 31 data sets had owners. Of the 11 collections, two had one. The return rules, for example, existed in the legal department, in the service handbook and on the intranet, in three versions. The data board created the role of knowledge owner. It filled the nine empty places within a month, all with people from the business.

> [!WARNING]
>
> ### Common Pitfall
>
> First clean up everything. The enterprise decides that AI must wait until all data has been cleaned. The programme takes three years and has no measurable goal, because the uses never said which quality they need. Clean the sources of the funded uses, in the order of the roadmap.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where governance of data for AI is located.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Extension of existing data governance | Roles exist and work | One place for all data; needs competence for documents |
> | Part of AI governance | Data governance is weak or missing | Quick for the first uses; creates a parallel structure |
> | Joint team for the first year | Both exist, many documents without owner | Learning together; must be dissolved on time |

<a id="sec-data-products-contracts"></a>

## 17.2 Data Products and Data Contracts

A data product offers data with an owner, a description and a promise on quality. The concept is introduced in [Section 10.3 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch10-enterprise-information-and-data-architecture.md#sec-data-strategy-products). This section explains which additional promises AI uses need from a data product, and what they give back.

At system level, the *AI Systems Architecture Handbook* covers checks, lineage and versions of data in the pipelines in [Section 5.4](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch05-data-architecture-for-ai-systems.md#sec-quality-lineage-versioning). <a href="#fig-17-2">Figure 17.2</a> shows one data product under one contract serving reports, forecasts and answers, with errors and gaps reported back to the source owners.



<a id="fig-17-2"></a>

![A data product serves reports, models and answers with one contract](../../assets/diagrams/rendered/ch17-products.png)

*Figure 17.2: A data product serves reports, models and answers with one contract*



<a id="sec_17_2_1"></a>

### 17.2.1 Data Products for AI Uses

**Definition.** A data product for AI uses is a maintained data offering whose form, description and guarantees suit models and assistants.

**Purpose.** It allows several uses to work with the same reliable source.

**What it includes.** Stable identifiers for products, customers and orders. Access by query for single facts and in bulk for training. Descriptions of fields in complete sentences, since a model reads them too. Units, permitted values and the meaning of empty fields. History with the state at any point in time, which is needed to train forecasts correctly. Examples. Contact and expected response time.

**Why it is needed.** A person who sees “Status 7” asks a colleague. A model invents a meaning. Good descriptions were always useful, and now they affect the quality of answers directly. The same effort helps new employees, who have been guessing the meaning of status 7 for years.

<a id="sec_17_2_2"></a>

### 17.2.2 What a Data Contract Promises

**Definition.** A data contract is a verifiable agreement between producer and consumers on structure, meaning, quality and changes of data.

**Purpose.** It protects consumers against unannounced changes and producers against unfulfillable expectations.

**What it includes.** The table shows the usual elements and the additions for AI. The contract is a file next to the data product and is checked automatically. A violation produces a message to both sides. <a href="ch15-enterprise-ai-reference-architecture.md#sec-enterprise-ai-reference-architecture">Chapter 15</a> showed why freshness belongs in it.

<a id="tbl-17-2"></a>



Table 17.2: What a data contract promises, with additions for AI

| Element | Usual promise | Addition for AI |
|:---|:---|:---|
| Structure | Fields, types | Descriptions that a model can understand |
| Quality | Completeness, correctness | Coverage of groups, regions, languages |
| Freshness | Time of update | Time until deletion takes effect in copies |
| Permission | Access roles | Permitted ways of use |
| Change | Notice period | Notice also of changes in distribution |



**Why it is needed.** Software fails loudly when a field disappears. A model fails silently when the meaning of a field changes. If “available” suddenly includes reserved goods, all values remain valid and the forecast becomes wrong. Only an announced change or a check of the distribution reveals this.

<a id="sec_17_2_3"></a>

### 17.2.3 Distribution as Part of Quality

**Definition.** The distribution of data describes how often values and combinations occur, and how this changes over time.

**Purpose.** Observing it shows whether a model still works in the world for which it was built.

**What it includes.** Simple measures for important fields: mean value, shares of categories, share of empty fields. Comparison with the period of training. Limits at which somebody is informed. Expected changes, such as season or a new product group. Assignment: the data producer reports changes, and the owner of the use assesses the effect. A small number of fields, chosen by their influence.

**Why it is needed.** Models learn from yesterday. If customers behave differently after a change of the delivery fee, the data is correct and the model is outdated. This difference is important for responsibility. The producer has done nothing wrong, and yet the use needs attention.

<a id="sec_17_2_4"></a>

### 17.2.4 Avoiding Private Copies

**Definition.** Private copies are extracts that AI teams create for themselves without connection to the source.

**Purpose.** Avoiding them keeps data current, deletable and protected.

**What it includes.** Reasons for copies: speed, format, missing access, missing trust. Permitted copies with a register entry, expiry and automatic update. Indexes count as copies. A deletion in the source must reach all of them within a defined time. Training data is a special case: it is intentionally frozen for reproducibility, and access to it is restricted. An annual search for forgotten extracts.

**Why it is needed.** AI experiments create copies like no other work. Six months after the end of a pilot, a file with customer conversations is still sitting in a storage area. A request for deletion by a customer cannot be fulfilled for an unknown copy. The register of uses helps here too: when a use ends, its copies end.

<a id="sec_17_2_5"></a>

### 17.2.5 Feedback From Uses to Sources

**Definition.** Feedback to sources reports errors and gaps discovered by AI uses to those responsible for the data.

**Purpose.** It improves data where the improvement is worth something.

**What it includes.** Automatic reports: contradictions between sources, questions without an answer, missing attributes. Corrections by employees, passed on to the source and not stored in the use. A list for each data owner, ordered by the number of affected answers. A response time. Recognition for solved cases. Reports to the data board on sources with many open cases.

**Why it is needed.** Data quality programmes suffer from the question of where to begin. AI uses answer it every day. They show which of the thousand gaps annoys customers. An owner who sees “340 questions failed because the dimensions are missing” needs no further argument.

**Example.** In one week in March, the fresh-food forecast lost a third of its accuracy. No system reported an error. The data team found the cause after five days: the merchandise system now recorded promotions with the day of planning and no longer with the day of start. All fields were filled correctly. The contract had only promised structure and time of update. Since then, it also contains the meaning of nine important fields, and changes to them need three weeks’ notice. In the following year, the notice was given four times, and nothing happened four times.

> [!WARNING]
>
> ### Common Pitfall
>
> Contracts for everything. A programme writes contracts for 200 data sets, most of which have one consumer. The effort is immense, and compliance is never checked. Begin where a use of an upper tier depends on data from another team. There, five promises with automatic checks are worth more than 200 documents.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how AI uses obtain operational data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Direct query of the source through a service | Current facts, single records | Always fresh; load on the source system |
> | Data product on the data platform | Several uses, history needed | Reusable and tested; some delay |
> | Extract for one use | Test phase, frozen training data | Quick; needs expiry and register entry |

<a id="sec-enterprise-knowledge-asset"></a>

## 17.3 Enterprise Knowledge as an Asset

Language models have given value to a neglected part of the enterprise: its documents. Rules, manuals, contracts and minutes become a source for answers. This section shows how a collection of documents becomes reliable knowledge.

At system level, the *AI Systems Architecture Handbook* covers permissions, freshness and citations in retrieval in [Section 6.5](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.md#sec-permissions-freshness-citations). <a href="#fig-17-3">Figure 17.3</a> shows the steps from scattered documents to one source that serves all uses and is reviewed and pruned.



<a id="fig-17-3"></a>

![From scattered documents to maintained knowledge](../../assets/diagrams/rendered/ch17-knowledge.png)

*Figure 17.3: From scattered documents to maintained knowledge*



<a id="sec_17_3_1"></a>

### 17.3.1 What Counts as Knowledge

**Definition.** Enterprise knowledge comprises the approved statements on products, rules, processes and experience with which employees and systems work.

**Purpose.** Defining it separates reliable statements from everything that somebody once wrote.

**What it includes.** Four classes. Binding: contracts, policies, laws. Approved: manuals, instructions, product information. Experience: solved cases, tips, lessons learned. Unclassified: e-mails, drafts, chats, minutes. An AI use states which classes it may read and how it presents them. Tacit knowledge in people’s heads is a fifth class, and it must first be recorded.

**Why it is needed.** “We connect the assistant to all our documents” sounds generous. For the model, the draft from 2021 and the valid rule look equal, and the draft may be written more clearly. A person knows from the folder and the author what a text is worth. A machine only knows it if it is told.

<a id="sec_17_3_2"></a>

### 17.3.2 Knowledge Owners

**Definition.** A knowledge owner is a named person in the business who is responsible for the correctness, validity and completeness of a knowledge area.

**Purpose.** The role ensures that answers have a responsible origin.

**What it includes.** Decision on what is included and removed. Review at fixed intervals and on events. Answers to reports of errors within an agreed time. Time for the task, typically two to six hours a week for an active area. A deputy. A view of how often the texts are used and where answers fail. The owner writes or approves. The platform team is responsible for technology and not for content.

**Why it is needed.** An assistant makes wrong texts visible. Earlier, a wrong page in the handbook annoyed ten readers a year. Now it is quoted 200 times a day. Without an owner, the reports go to the platform team, which cannot know how long a mattress may be returned.

<a id="sec_17_3_3"></a>

### 17.3.3 Writing for People and Machines

**Definition.** Machine-readable writing is a way of structuring texts so that parts of them can be understood correctly without their surroundings.

**Purpose.** It improves answers without any change to technology.

**What it includes.** One subject per section, with a heading that names it. Conditions in the same sentence as the rule. Exceptions next to the rule and not in an appendix. Complete names instead of “see above”. Tables with headings, and no information in images alone. Validity, region and target group at the beginning. An example for difficult rules. All of this helps human readers as well.

**Why it is needed.** Retrieval gives a model a passage and not the entire document. If the passage says “in this case, the period is extended to 30 days”, everything depends on which case is meant. The retailer rewrote 40 pages of return rules and gained more correct answers than from two changes of model.

<a id="sec_17_3_4"></a>

### 17.3.4 Structure: From Documents to Relationships

**Definition.** Knowledge structure connects statements through terms, categories and relationships that can be queried.

**Purpose.** It makes possible answers that are not found in any single document.

**What it includes.** Levels with increasing effort: metadata on documents, a common glossary, a classification of products and subjects, and a knowledge graph with explicit relationships. The glossary of the enterprise is the most useful beginning, because it exists in many places ([Section 10.1 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-model)). A graph is worthwhile for questions such as “which products contain a part from this supplier?”. Models can help to extract relationships, and people confirm them.

**Why it is needed.** A search finds similar texts. The question about the supplier’s part is not answered in any text; the answer results from three. Whether this need is frequent enough should be determined first. Many enterprises build a graph with great ambition and then find that 90% of questions needed only a well-maintained document.

<a id="sec_17_3_5"></a>

### 17.3.5 The Life of a Knowledge Item

**Definition.** The knowledge life cycle describes how an item is created, approved, used, reviewed and removed.

**Purpose.** It ensures that knowledge does not become older than its validity.

**What it includes.** Creation with owner, class, validity and rights. Approval by the owner. Publication in one place, from which all uses read. Review on a date or on an event, such as a change of law. Removal that reaches indexes and stored answers. The previous version stays in an archive, outside the search, for evidence. Measures: share of items within their review date, and time from change to correct answer.

**Why it is needed.** Creating documents is satisfying, and removing them is not in any job description. In the retailer’s service handbook, 38% of pages described processes that no longer existed. The assistant quoted them politely. Removal improved the quality of answers more than the addition of new texts.

**Example.** The service handbook had 2,300 pages. Three knowledge owners and two experienced agents reviewed it for five weeks, beginning with the pages quoted most often. They deleted 870 pages, merged 540 and rewrote 160. The remaining ones received an owner and a review date. The share of correct answers of the copilot rose from 81% to 93%, with an unchanged model. The new employees of that quarter needed two weeks less for their training. That had not been a goal, but it paid for the entire work.

> [!WARNING]
>
> ### Common Pitfall
>
> Connecting everything. The search is connected to the complete file storage, and the enterprise is proud of eleven million documents. Answers contain drafts, private notes and three versions of every rule. Begin with a few hundred approved documents. Extend the collection when questions remain unanswered, and record who asked for it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the organization of enterprise knowledge.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One knowledge base for all | Small enterprise, uniform rules | Simple; large differences in needs become difficult |
> | Knowledge areas with owners on a common platform | Several domains, shared search | Responsibility near the business; needs common rules |
> | Knowledge graph for selected areas | Frequent questions about relationships | Precise answers; high effort to build and maintain |

<a id="sec-rights-consent-copyright"></a>

## 17.4 Rights, Consent and Copyright

Technical access is not permission. Data and texts have authors, subjects and contracts, and each may set limits. This section gives an orientation for architects. It does not replace legal advice, and the legal situation is still developing in several points. <a href="#fig-17-4">Figure 17.4</a> shows the four questions of rights, on persons, copyright, contract and result, that together decide which acts are permitted.



<a id="fig-17-4"></a>

![Four questions of rights before a source is used](../../assets/diagrams/rendered/ch17-rights.png)

*Figure 17.4: Four questions of rights before a source is used*



<a id="sec_17_4_1"></a>

### 17.4.1 Personal Data in AI

**Definition.** Personal data in AI comprises information on identified or identifiable people in training data, prompts, sources, tests and records.

**Purpose.** Recognizing it is the condition for lawful use.

**What it includes.** Under the <span data-source="eu-regulation-2016-679">GDPR</span>: a legal basis, a defined purpose, minimization, informing the people concerned, storage limits, and the rights of access, correction and deletion. In its Opinion 28/2024, the European Data Protection Board dealt with models trained with personal data. Whether such a model is anonymous must be examined case by case. The legitimate interest can be a legal basis if a three-step test is passed. Unlawful processing in development can affect later use.

**Why it is needed.** The second purpose is the most frequent problem. Conversations were recorded to solve complaints. Now they are to be used to train a model. The data is there, the intention is good, and the purpose is a different one. The question must be asked before the first copy, because it can hardly be repaired afterwards.

<a id="sec_17_4_2"></a>

### 17.4.2 Copyright and Licences

**Definition.** Copyright and licences determine whether texts, images and data of others may be used in training, as a source or in output.

**Purpose.** Clarifying them prevents claims and respects the work of others.

**What it includes.** In the European Union, <span data-source="eu-directive-2019-790">Directive (EU) 2019/790</span> permits text and data mining of lawfully accessible works. The rights holder can reserve this use, for online content in a machine-readable way. A crawler must therefore read and record such reservations. Quoting to customers is another act and needs its own basis. A Munich court held in November 2025 that song lyrics stored in a model were copies; that decision was under appeal in 2026. In November 2026, an Advocate General gave an opinion on chatbot answers from press articles in case C-250/25, *Like Company*. In that opinion, an answer that recognizably reuses the expression of an article can infringe the publisher’s rights. A report of mere facts does not. The judgment was still pending in December 2026. Courts in other countries judge differently. Subscriptions often permit reading by employees and nothing else.

**Why it is needed.** “We have paid for it” is the most common misunderstanding. The enterprise has paid for one kind of use. An assistant changes the kind, from the reading of ten experts to the answering of thousands of questions. For each external source, the permitted use must therefore be read in the contract, not presumed.

<a id="sec_17_4_3"></a>

### 17.4.3 Contracts With Customers and Partners

**Definition.** Contractual limits are agreements with customers, suppliers and partners on the use of the data they provide.

**Purpose.** Observing them protects trust and avoids breaches of contract.

**What it includes.** Confidentiality agreements, which often permit use only for the purpose of cooperation. Data from marketplace sellers, which must not serve the enterprise’s own purchasing. Supplier documents with technical drawings. Data of business customers. Standard clauses for new contracts that clarify the four ways of use. For old contracts, a list of the most important ones with a legal assessment.

**Why it is needed.** Partners read the news. The question “do you train models with our data?” now appears in every larger negotiation. An enterprise that can answer with one page has an advantage. One that must ask internally for three weeks loses trust, even if the answer is no.

<a id="sec_17_4_4"></a>

### 17.4.4 Consent and Objection

**Definition.** Consent and objection are declarations by people that permit or end certain uses of their data.

**Purpose.** They give people influence and set limits that technology must be able to implement.

**What it includes.** Consent that is freely given, specific, informed and revocable, and therefore rarely a stable basis for training. In relationships with employees, consent is usually not voluntary. Objection to processing on the basis of legitimate interest. Technical consequence: a mark on the person that reaches every copy, index and next training. An honest statement on what cannot be reversed, such as the influence on a finished model.

**Why it is needed.** The legal department writes: “Customers may object at any time”. The architecture must make this true. If the route from an objection to the training data is unknown, the sentence is a promise without a basis. The simplest solution is often to avoid personal data in training altogether.

<a id="sec_17_4_5"></a>

### 17.4.5 Rights in the Results

**Definition.** Rights in results concern who may use the outputs of a model, whether they are protected, and who is liable for violations.

**Purpose.** Clarifying them prevents surprises with content that is important for the business.

**What it includes.** In many legal systems, purely machine-generated content has no copyright protection, since a human author is missing. For the advertising text of a week, this is irrelevant. For a logo or a brand figure, it is not. Similarity to existing works remains possible. Some providers offer indemnity under conditions, such as active filters (<a href="ch18-sourcing-models-and-vendors.md#sec-sourcing-models-vendors">Chapter 18</a>). Rules: people shape important works and document their contribution. A search for similar works is made for prominent content.

**Why it is needed.** Marketing generates a figure for a campaign, and customers like it. A competitor uses it as well. The lawyers ask who drew it, and the honest answer is a problem. It costs little to decide in advance which creations should belong to the enterprise.

**Example.** The retailer wanted to use 1.2 million recorded service conversations to adapt a model. The purpose stated to customers had been “quality assurance and handling of your request”. The data protection function considered the new purpose not covered. The team examined what it really needed: examples of questions, not customers. It created 9,000 invented conversations based on the most frequent subjects and had agents check 600 of them. The result was 2 percentage points below the variant with real data. It could be used at once, in all nine countries, and no objection had to be technically implemented.

> [!WARNING]
>
> ### Common Pitfall
>
> It is on the internet, so it is free to use. A team collects texts and images from public websites for a source or a test set. Public accessibility says nothing about permitted use. Terms, reservations against data mining and personal data apply there as well. Record for each external source where it came from, when, and on what basis it is used.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide on the use of personal data for adapting models.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | None: synthetic or anonymized data | The task does not depend on people | Simple legal position; small loss of quality possible |
> | Personal data within the original purpose | Purpose covers it, tests show the need | Better quality; duties to delete and inform |
> | New purpose with a separate legal basis | High benefit, careful examination passed | Long preparation; objections must be implemented |

<a id="sec-data-quality-representativeness"></a>

## 17.5 Data Quality and Representativeness

Good data for a report can be bad data for a model. Quality depends on the use. This section explains how to determine and document fitness, and how to deal with gaps that affect certain groups of people. <a href="#fig-17-5">Figure 17.5</a> shows that data quality is judged against what the use decides, and that known gaps are written down rather than hidden.



<a id="fig-17-5"></a>

![Quality is judged against the use and documented with the data](../../assets/diagrams/rendered/ch17-quality.png)

*Figure 17.5: Quality is judged against the use and documented with the data*



<a id="sec_17_5_1"></a>

### 17.5.1 Fitness for a Use

**Definition.** Fitness for a use is the degree to which data fulfils the requirements of a specific AI use.

**Purpose.** It replaces the general wish for “good data” with verifiable requirements.

**What it includes.** Requirements derived from the decision that the use supports. For a forecast: complete sales, marked promotions, days on which goods were missing. For an assistant: valid rules, complete exceptions. The ISO/IEC 5259 series offers terms, measures, management requirements and a process for data quality in analytics and machine learning. Its fifth part, from 2025, deals with governance. For high-risk systems, Article 10 of the <span data-source="eu-regulation-2024-1689">AI Act</span> requires suitable governance of training, validation and test data.

**Why it is needed.** A sales table can be perfect for the balance sheet and mislead a forecast. If the shelf was empty, sales were zero, and the model learns that there was no demand. The table contains no error. It answers a different question from the one the model is asking.

<a id="sec_17_5_2"></a>

### 17.5.2 Representativeness

**Definition.** Data is representative when it reflects the people, situations and conditions in which the use will operate.

**Purpose.** It prevents a use from working well for some and badly for others.

**What it includes.** Comparison of the data with the intended field of use, by region, language, age group, shop size and season. Attention to those who are missing: customers without an online account, stores with little data. Causes of gaps, since some groups avoid a service for good reasons. Measures: additional collection, weighting, separate evaluation, or limiting the use. The result for each important group is reported, not only the average.

**Why it is needed.** An average of 92% can consist of 95% for the majority and 60% for a minority. The minority will notice this sooner than the dashboard. In the case of candidate selection (Chapter 13), the gap was a question of rights. In the case of a product search, it is a question of sales. The method is the same.

<a id="sec_17_5_3"></a>

### 17.5.3 Labels and Human Judgement

**Definition.** Labels are assessments or categories that people assign to data and from which models learn or are tested.

**Purpose.** Their quality limits the quality of everything built on them.

**What it includes.** Instructions with examples and borderline cases. Two people for a sample, and a measure of their agreement. Discussion of differences, since these often reveal an unclear rule. Selection of assessors who know the subject. Fair payment and protection from distressing content. Documentation of who labelled what. Old decisions as labels only with care, because they contain old prejudices.

**Why it is needed.** If two experts agree in only 70% of cases, a value of 95% for a model has no clear meaning. Somebody must first decide whose judgement counts as correct. In this case, more data does not help. The rule must become clearer, and this is a task for the business and not for data science.

<a id="sec_17_5_4"></a>

### 17.5.4 Documenting Data Sets

**Definition.** Data set documentation describes the origin, content, collection, limits and recommended uses of a data set.

**Purpose.** It lets others judge whether the data suits their use.

**What it includes.** Timnit Gebru and co-authors proposed “Datasheets for Datasets”, with questions on motivation, composition, collection, preparation, uses, distribution and maintenance. A short form with one page is enough for most data sets. Known gaps are its most valuable part. For training data of high-risk systems, the documentation is part of the technical documentation. It is created together with the data set, and it is stored in the same place.

**Why it is needed.** Data sets survive the people who know them. Three years later, somebody finds “customers_final_v2” and trains a model with it. Its limit, online customers from one country, is forgotten. One sentence would have been enough, and only one person could have written it.

<a id="sec_17_5_5"></a>

### 17.5.5 Synthetic Data

**Definition.** Synthetic data is artificially generated data that reproduces certain properties of real data.

**Purpose.** It fills gaps and avoids the use of sensitive data.

**What it includes.** Suitable purposes: rare cases for tests, training without personal data, development environments. Limits: it contains only what its creator or model knows. Surprises of reality are missing. Close imitation of a small data set can reveal real people. Marking as synthetic in the catalogue. A test with real data before release. A limit on the share, and no repeated training on the results of the same model.

**Why it is needed.** Synthetic data is tempting, because it is available immediately and in any quantity. A test set of invented questions, however, tests whether the assistant understands the inventor. Real customers write with errors, mix two subjects and are annoyed. A mixture has proved useful: invented cases for breadth, and real ones for truth.

**Example.** The product search with voice and text worked for 91% of test questions. The digital team divided the result by groups. For questions in the second language of a region, it was 64%. For customers over 70, who describe products in different words, it was 71%. Both groups were hardly present in the test set, which came from the web shop’s log files. The team collected 500 questions in eleven stores, with consent and without names. After an adjustment of the synonyms, the values rose to 84% and 86%. Sales through the search increased most in exactly these two groups.

> [!WARNING]
>
> ### Common Pitfall
>
> Data quality as a percentage. A dashboard shows 98.7% quality for all data. It measures filled fields and valid formats. The missing 1.3% includes all allergen information of one supplier. Measure quality for each use, with the weight of consequences, and name the gaps instead of averaging them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to deal with a group that the data represents poorly.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Collect additional data | The group will use the service, collection is possible | Best result; time, cost and consent |
> | Limit the use and offer another way | Gap cannot be closed soon | Honest and safe; the benefit is postponed for the group |
> | Release with separate monitoring | Small difference, minor consequences | Quick; needs a threshold and a date for improvement |

<a id="sec-product-knowledge-ready"></a>

## 17.6 Worked Example — Making Product Knowledge Ready for AI

**Context and constraints.** Three funded uses of the retailer needed product knowledge: the order assistant, the store assistant and the generator of product texts. The knowledge was spread across the product system, 340 suppliers’ data sheets, manuals, the notes of category managers and test reports. The product system contained 48,000 active articles. For electronics, 34% of generated texts had been usable in the first test, mainly because attributes were missing. The team had four months, two data specialists and half the time of six category managers.

**Alternatives considered.** The team discussed three ways.

<a id="tbl-17-3"></a>



Table 17.3: Options considered for making product knowledge ready

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Clean all 48,000 articles | Complete | Rejected: two years at the available capacity |
| Index all documents as they are | Ready in three weeks | Rejected: contradictions and missing owners |
| Prepare the articles behind 80% of questions | Early benefit, limited scope | Chosen: 6,200 articles in five categories |



**Outcome.** Each category received a knowledge owner. A model compared data sheets with the product system and proposed corrections, which a person confirmed. Every source received four fields.

<a id="tbl-17-4"></a>



Table 17.4: Four fields for every knowledge source, before and after

| Field | Question | State before | State after four months |
|:---|:---|:---|:---|
| Owner | Who is responsible for the content? | 2 of 9 source types | 9 of 9 |
| Validity | From when until when is it true? | Not recorded | For all items |
| Purpose | For which uses is it permitted? | Unknown | Recorded, see below |
| Removal | How fast does a deletion take effect? | Up to 3 weeks | 4 hours |



Attributes for the 6,200 articles were 96% complete, compared with 61% before. The share of usable texts for electronics rose from 34% to 72%, which exceeded the break-even value of 55% from Chapter 4. <a href="#fig-17-6">Figure 17.6</a> shows 48,000 articles and three other sources reduced to 6,200 maintained articles with five owners, which serve three uses.



<a id="fig-17-6"></a>

![One maintained source of product knowledge for three uses](../../assets/diagrams/rendered/ch17-retailer-product.png)

*Figure 17.6: One maintained source of product knowledge for three uses*



**Costs and measures.** The work took 410 days, of which 260 were spent by category managers. This had been underestimated by half. Reports of errors go directly to the owner, and 90% are answered within three days. Returns for the reason “not as described” fell by 12% in the five categories. This saving, about 230,000 euros a year, was larger than the net benefit of the order assistant (<a href="ch04-ai-value-economics-and-funding.md#sec-funding-assistant">Section 4.6</a>).

**Failure scenario.** In the third month after the start, a letter arrived from a publisher of consumer tests. The store assistant had answered questions about vacuum cleaners and mattresses with complete sentences from its test reports. A journalist had noticed it in a store. The retailer had a subscription for eight category managers. The reports had been stored in the folder with other product documents, and the folder had been indexed.

The log files showed 2,300 answers with quotations in five weeks. The field “purpose” had been filled in for all documents. For the reports, it said “internal use permitted”, and this was correct as far as it went. The person who had entered it was thinking of a colleague who reads. The assistant was used by employees, so it seemed internal as well. The difference between reading and quoting to customers had not come up.

The reports were removed on the same day, and thanks to the new process, they had disappeared from all answers after four hours. The retailer paid 26,000 euros and later agreed on a licence for summaries with a link to the source. More important was the change in the form. The field no longer asks “internal or external”. It asks which of four acts are permitted: read, search, summarize, quote to customers. Sources from third parties need a reference to the clause in the contract. A check of all 9 source types found two more cases, a manual with a restriction and a photo collection. Both were clarified before anyone wrote a letter.

> [!NOTE]
>
> ### Review Checklist — Data and Knowledge Foundations
>
> - □ Rules distinguish training, context, test and records.
> - □ Every source of an AI use has a named owner in the business.
> - □ Permitted acts are recorded for each source, with a contract reference for third parties.
> - □ Access rights of the source apply to search results and answers.
> - □ Contracts for important data cover meaning, freshness and changes in distribution.
> - □ Knowledge items have a validity and a review date.
> - □ A deletion reaches indexes, copies and stored answers within a defined time.
> - □ Personal data is used only for a covered purpose, and alternatives were examined.
> - □ Quality is reported by group and by use, not as one average.
> - □ Errors found by AI uses flow back to the owner of the source.

<a id="sec_17_7"></a>

## 17.7 Chapter Review

<a id="sec_17_7_1"></a>

### 17.7.1 Key Takeaways

- Models can be rented, and the enterprise’s own maintained knowledge cannot.
- Training, context, test and records are four different uses of data with different risks.
- The largest gap is usually documents without an owner and not tables.
- Contracts for AI must cover meaning, freshness, deletion and distribution.
- Permission concerns acts: reading, searching, summarizing and quoting are different.
- Data is good for a use or not good for it, and averages hide the groups that suffer.
- Removing outdated knowledge often improves answers more than a better model.

<a id="sec_17_7_2"></a>

### 17.7.2 Review Questions

1.  Why does a rule on “the use of data for AI” need the distinction of four ways of use (Section 17.1)?
2.  Which promises should a data contract add for AI uses, and what can go wrong without them (<a href="#sec-data-products-contracts">Section 17.2</a>)?
3.  What does a knowledge owner do that a platform team cannot (<a href="#sec-enterprise-knowledge-asset">Section 17.3</a>)?
4.  How can the purpose for which conversations were recorded limit their use for a model (Section 17.4)?
5.  Why did a correctly completed field not prevent the quotation of the test reports (<a href="#sec-product-knowledge-ready">Section 17.6</a>)?

<a id="sec_17_8"></a>

## 17.8 Further Reading

<!-- library:further-reading ch17 -->

- ISO/IEC 5259 series. *Artificial intelligence — Data quality for analytics and machine learning (ML)*, Parts 1 to 5. 2024 and 2025.
- Regulation (EU) 2016/679 (General Data Protection Regulation). 2016.
- European Data Protection Board. *Opinion 28/2024 on Certain Data Protection Aspects Related to the Processing of Personal Data in the Context of AI Models*. December 2024.
- Directive (EU) 2019/790. *Directive on Copyright and Related Rights in the Digital Single Market*.
  2019. 
- Court of Justice of the European Union. *Case C-250/25, Like Company v Google Ireland*. Opinion of the Advocate General, 3 November 2026.
- Tranquillin, M., Lakshmanan, V. and Tekiner, F. *Architecting Data and Machine Learning Platforms*. O’Reilly Media, 2023.
- Strengholt, P. *Data Management at Scale*, 2nd ed. O’Reilly Media, 2023.
- Gebru, T. et al. “Datasheets for Datasets”. *Communications of the ACM*, 64(12), 2021.
- DAMA International. *DAMA-DMBOK: Data Management Body of Knowledge*. Technics Publications, 2nd edition, 2017.
- Dehghani, Z. *Data Mesh: Delivering Data-Driven Value at Scale*. O’Reilly Media, 2022.
- Lewis, P. et al. “Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks”. *Advances in Neural Information Processing Systems 33*, 2020.
- Reis, J. and Housley, M. *Fundamentals of Data Engineering*. O’Reilly Media, 2022.

<!-- /library -->

- Section 17.1 in the data trilogy: *Data Governance Handbook*, [Section 19.1, Rights to Use Data for Training and Grounding](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch19-governing-data-for-ai.md#sec-rights-to-use-data) and [Section 19.4, Provenance and Data Documentation for Models](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch19-governing-data-for-ai.md#sec-provenance-and-documentation).
- Section 17.2 in the data trilogy: *Data Architecture Handbook*, [Section 15.3, Data Product Architecture](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch15-data-mesh-fabric-data-products.md#sec-data-product-architecture); *Data Engineering Handbook*, [Section 12.1, What a Contract Holds](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch12-data-contracts-in-code.md#sec-what-a-contract-holds).
- Section 17.3 in the data trilogy: *Data Governance Handbook*, [Section 19.2, Documents Exposed to Assistants](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch19-governing-data-for-ai.md#sec-documents-exposed-to-assistants); *Data Architecture Handbook*, [Section 21.1, Indexers over Object and File Storage](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch21-retrieval-over-enterprise-storage.md#sec-indexers-over-object-and-file-storage).
- Section 17.4 in the data trilogy: *Data Governance Handbook*, [Section 14.3, Consent, Transparency and Dark Patterns](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch14-data-ethics-and-responsible-use.md#sec-consent-and-transparency).
- Section 17.5 in the data trilogy: *Data Governance Handbook*, [Section 7.1, Quality Dimensions](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch07-data-quality-management.md#sec-quality-dimensions) and [Section 14.2, Fairness and Bias in Data](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch14-data-ethics-and-responsible-use.md#sec-fairness-and-bias).

---

← [16. Shared AI Platform Strategy](ch16-shared-ai-platform-strategy.md) · [Contents](../../README.md) · [18. Sourcing Models and Vendors](ch18-sourcing-models-and-vendors.md) →
