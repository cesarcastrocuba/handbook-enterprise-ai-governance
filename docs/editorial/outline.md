# Outline — *Enterprise AI Governance Handbook*

| Field | Value |
| --- | --- |
| Status | **Approved** — Gate 2, 2026-12-23 |
| Version | 0.1 |
| Date | 2026-12-23 |
| Depends on | [Editorial brief](brief.md) approval (Gate 1) |
| Profile | `standard` `1.2.0` |

Every chapter opens with *When to Use This Chapter* and *Key Takeaway*. It ends with a *Worked Example*, a
*Chapter Review* (key takeaways and review questions) and *Further Reading*; the last two are not repeated
below. EA, SA and SW are the *Enterprise*, *Solutions* and *Software Architecture Handbooks*; SEC, SSD and
DIR the *Security Architecture*, *Secure Software Delivery* and *Detection and Incident Response Handbooks*;
AIG, AIS and AIE the three AI books. A ⚠ marks a topic with a counterpart in a published book: this book
treats it in more depth and links to it.

The sources are the starting catalogue of the trilogy. Each one is opened and checked before a chapter cites
it, and a source that cannot be confirmed is dropped.

## Front matter

- **Document Control**
- **Introduction**: purpose, scope, the three trilogies, audience, how to use this handbook, conventions, reference scenario
- **The Enterprise AI Architect Role**: responsibilities, work with other roles, competencies and career paths, anti-patterns

## Part I — Strategy and Direction

*What does the enterprise want from AI, and what must it be able to do?*

### Chapter 1 — Enterprise AI Foundations ⚠ EA 22

1.1 What Enterprise AI Governance Covers · 1.2 AI Systems, Models and Agents Defined · 1.3 AI as a
General-Purpose Technology · 1.4 Enterprise, System and Software Levels · 1.5 The Enterprise AI Lifecycle ·
1.6 Worked Example — Scoping AI Governance for the Retailer

**Sources:** ISO/IEC 22989:2022, *AI concepts and terminology*; ISO/IEC TR 24028:2020, *Overview of
trustworthiness in AI*; OECD, *Recommendation of the Council on Artificial Intelligence* (AI Principles),
2019, updated 2024; Stanford HAI, *AI Index Report 2026*; Iansiti, M. and Lakhani, K. *Competing in the Age
of AI*. HBR Press, 2020.

### Chapter 2 — AI Strategy and Ambition ⚠ EA 7, EA 22.1

2.1 From Business Strategy to AI Strategy · 2.2 Ambition, Horizons and Risk Appetite · 2.3 Where AI Creates
Advantage · 2.4 Build, Buy, Partner and Wait · 2.5 AI Principles and Strategic Guardrails · 2.6 Worked
Example — An AI Strategy on One Page

**Sources:** Microsoft, *Cloud Adoption Framework* (AI adoption guidance), Microsoft Learn; Iansiti, M. and
Lakhani, K. *Competing in the Age of AI*. HBR Press, 2020; Agrawal, A., Gans, J. and Goldfarb, A. *Power and
Prediction*. HBR Press, 2022; Agrawal, A., Gans, J. and Goldfarb, A. *Prediction Machines*. HBR Press, 2018;
Davenport, T. and Mittal, N. *All-in on AI*. HBR Press, 2023; Ross, J., Weill, P. and Robertson, D.
*Enterprise Architecture as Strategy*. HBS Press, 2006.

### Chapter 3 — AI Capability Model and Maturity ⚠ EA 8, EA 22.1

3.1 The Enterprise AI Capability Map · 3.2 Assessing AI Maturity · 3.3 Data, Platform and Skill Readiness ·
3.4 Target State and Gap Analysis · 3.5 Organizing AI Capabilities · 3.6 Worked Example — A Maturity
Baseline and Its Gaps

**Sources:** DORA, *State of AI-assisted Software Development* and *AI Capabilities Model*, 2025; The Open
Group, *TOGAF Standard, 10th Edition*; The Open Group, *TOGAF Series Guides: Business Capabilities; Value
Streams*; Microsoft, *Cloud Adoption Framework* (AI adoption guidance), Microsoft Learn; Davenport, T. and
Mittal, N. *All-in on AI*. HBR Press, 2023; Ross, J., Weill, P. and Robertson, D. *Enterprise Architecture
as Strategy*. HBS Press, 2006.

### Chapter 4 — AI Value, Economics and Funding ⚠ EA 17, EA 22.2

4.1 Value Hypotheses and Benefit Types · 4.2 Total Cost of an AI Use Case · 4.3 The Business Case Under
Uncertainty · 4.4 Funding Models for AI · 4.5 FinOps for AI at Enterprise Level · 4.6 Worked Example —
Funding the Customer Service Assistant

**Sources:** FinOps Foundation, *FinOps for AI* working group papers; Agrawal, A., Gans, J. and Goldfarb, A.
*Power and Prediction*. HBR Press, 2022; Agrawal, A., Gans, J. and Goldfarb, A. *Prediction Machines*. HBR
Press, 2018; Kaplan, R. and Norton, D. *The Balanced Scorecard*. HBS Press, 1996; Storment, J. and Fuller,
M. *Cloud FinOps*. O'Reilly; Sculley, D. et al. "Hidden Technical Debt in Machine Learning Systems".
NeurIPS, 2015; Brynjolfsson, E., Li, D. and Raymond, L. "Generative AI at Work". Quarterly Journal of
Economics, 2025.

## Part II — Portfolio and Business Architecture

*Which uses deserve investment, and how do they change the business?*

### Chapter 5 — Use-Case Discovery and Intake ⚠ EA 22.2

5.1 Finding Use Cases in Capabilities and Value Streams · 5.2 Describing a Use Case · 5.3 Intake Criteria
and Triage · 5.4 When AI Is Not the Answer · 5.5 Experiments with Stop Criteria · 5.6 Worked Example —
Triaging Thirty-One Proposals

**Sources:** Agrawal, A., Gans, J. and Goldfarb, A. *Prediction Machines*. HBR Press, 2018; Narayanan, A.
and Kapoor, S. *AI Snake Oil*. Princeton University Press, 2024; Dell'Acqua, F. et al. "Navigating the
Jagged Technological Frontier". Harvard Business School working paper, 2023.

### Chapter 6 — Portfolio Prioritization and Roadmap ⚠ EA 17, EA 22.2

6.1 Scoring Value, Feasibility and Risk · 6.2 Balancing the AI Portfolio · 6.3 Stage Gates from Experiment
to Scale · 6.4 Dependencies on Shared Foundations · 6.5 Stopping and Retiring Use Cases · 6.6 Worked Example
— From Thirty-One Proposals to Twelve Funded

**Sources:** Davenport, T. and Mittal, N. *All-in on AI*. HBR Press, 2023; Wardley, S. *Wardley Maps*;
Narayanan, A. and Kapoor, S. *AI Snake Oil*. Princeton University Press, 2024.

### Chapter 7 — AI in the Business Architecture ⚠ EA 8, EA 9

7.1 AI in Value Streams and Processes · 7.2 Decision Rights Between People and Machines · 7.3 Redesigning
Work Around Agents · 7.4 Customer and Partner Impact · 7.5 Business Continuity Without AI · 7.6 Worked
Example — Redesigning Customer Order Service

**Sources:** The Open Group, *TOGAF Series Guides: Business Capabilities; Value Streams*; Business
Architecture Guild, *BIZBOK Guide*; Iansiti, M. and Lakhani, K. *Competing in the Age of AI*. HBR Press,
2020; Agrawal, A., Gans, J. and Goldfarb, A. *Power and Prediction*. HBR Press, 2022; Mollick, E.
*Co-Intelligence: Living and Working with AI*. Portfolio, 2024; Dell'Acqua, F. et al. "Navigating the Jagged
Technological Frontier". Harvard Business School working paper, 2023.

### Chapter 8 — Workforce, Skills and Change ⚠ EA 20, EA 22.1

8.1 Roles and Competencies for AI · 8.2 AI Literacy Programmes · 8.3 Task and Job Redesign · 8.4 Employee
Consultation and Trust · 8.5 Adoption and Change Management · 8.6 Worked Example — Rolling Out an Assistant
to Store Staff

**Sources:** DORA, *State of AI-assisted Software Development* and *AI Capabilities Model*, 2025; Kotter, J.
*Leading Change*. HBS Press, 1996; Hiatt, J. *ADKAR*. Prosci, 2006; Mollick, E. *Co-Intelligence: Living and
Working with AI*. Portfolio, 2024; Skelton, M. and Pais, M. *Team Topologies*, 2nd ed. IT Revolution, 2025;
Brynjolfsson, E., Li, D. and Raymond, L. "Generative AI at Work". Quarterly Journal of Economics, 2025;
Dell'Acqua, F. et al. "Navigating the Jagged Technological Frontier". Harvard Business School working paper,
2023.

## Part III — Governance, Risk and Regulation

*Who decides, under which rules, and how are risks treated?*

### Chapter 9 — AI Governance Operating Model ⚠ EA 18, EA 22.3

9.1 Mandate and Accountability · 9.2 Bodies, Roles and Decision Rights · 9.3 Three Lines and Independent
Challenge · 9.4 Central, Federated and Hybrid Governance · 9.5 Integrating AI into Existing Governance · 9.6
Worked Example — Setting Up the AI Governance Board

**Sources:** ISO/IEC 38507:2022, *Governance implications of the use of AI by organizations*; NIST, *AI Risk
Management Framework (AI RMF 1.0)*, NIST AI 100-1, 2023; IMDA and AI Verify Foundation, *Model AI Governance
Framework for Generative AI*, 2024; ISACA, *COBIT 2019 Framework*; Blackman, R. *Ethical Machines*. HBR
Press, 2022; Eitel-Porter, R., Dongha, P. and Vogel, M. *Governing the Machine*, 2025; Lu, Q., Zhu, L.,
Whittle, J. and Xu, X. *Responsible AI: Best Practices for Creating Trustworthy AI Systems*. Addison-Wesley,
2023.

### Chapter 10 — The AI Management System ⚠ EA 22.3

10.1 ISO/IEC 42001 in Practice · 10.2 Scope, Policy and Objectives · 10.3 Operational Controls and Annex A ·
10.4 The Quality Management System for Providers · 10.5 Integrating Management Systems · 10.6 Worked Example
— One Management System for Two Standards

**Sources:** ISO/IEC 42001:2023, *AI management system*; ISO/IEC 27001:2022, *Information security
management systems*; ISO/IEC 5338:2023, *AI system life cycle processes*; EN 18286:2026, *Artificial
intelligence: Quality management system* (first AI Act harmonised standard); Eitel-Porter, R., Dongha, P.
and Vogel, M. *Governing the Machine*, 2025.

### Chapter 11 — The AI Regulatory Landscape ⚠ EA 22.3, SEC 20.4

11.1 The EU AI Act and Its Timeline · 11.2 Roles Along the AI Value Chain · 11.3 Data Protection and AI ·
11.4 Liability, Consumer and Sector Rules · 11.5 Rules Beyond the European Union · 11.6 Worked Example — A
Regulatory Applicability Matrix

**Sources:** Regulation (EU) 2024/1689 (AI Act), amended by Regulation (EU) 2026/1744; European Commission,
*General-Purpose AI Code of Practice*, July 2025; Regulation (EU) 2016/679 (GDPR); EDPB, *Opinion 28/2024 on
data protection aspects of AI models*, 2024; Directive (EU) 2024/2853 on liability for defective products;
Council of Europe, *Framework Convention on Artificial Intelligence* (CETS No. 225), 2024; South Korea, *AI
Basic Act* (in force January 2026); Colorado SB 24-205, *Consumer Protections for Artificial Intelligence*
(postponed).

### Chapter 12 — AI Inventory, Classification and Risk Tiering ⚠ EA 22.2, EA 22.3

12.1 What the Inventory Records · 12.2 Discovering Embedded and Shadow AI · 12.3 Classifying Systems Under
the AI Act · 12.4 Enterprise Risk Tiers · 12.5 Keeping the Inventory Current · 12.6 Worked Example —
Classifying Forty-Seven AI Systems

**Sources:** Regulation (EU) 2024/1689 (AI Act), amended by Regulation (EU) 2026/1744; OECD, *Framework for
the Classification of AI Systems*, 2022; Federal Reserve, *SR 11-7: Supervisory Guidance on Model Risk
Management*, 2011; Slattery, P. et al., *The AI Risk Repository*, MIT, 2024.

### Chapter 13 — AI Risk and Impact Assessment ⚠ EA 15, SEC 4

13.1 Sources of AI Risk · 13.2 Risk Assessment with ISO/IEC 23894 and NIST · 13.3 AI System Impact
Assessment · 13.4 Fundamental Rights and Data Protection Assessments · 13.5 Treatment, Acceptance and
Residual Risk · 13.6 Worked Example — Assessing Candidate Screening

**Sources:** ISO/IEC 23894:2023, *Guidance on AI risk management*; ISO/IEC 42005:2025, *AI system impact
assessment*; Regulation (EU) 2016/679 (GDPR); NIST, *AI Risk Management Framework (AI RMF 1.0)*, NIST AI
100-1, 2023; NIST, *Generative AI Profile*, NIST AI 600-1, 2024; NIST, *SI RMF 2.0*, SP 2400-101, initial
public draft, December 2026; Vassilev, A. et al., *Adversarial Machine Learning: A Taxonomy and
Terminology*, NIST AI 100-2 E2025; Federal Reserve, *SR 11-7: Supervisory Guidance on Model Risk
Management*, 2011; Slattery, P. et al., *The AI Risk Repository*, MIT, 2024.

### Chapter 14 — Responsible AI Policies and Controls ⚠ EA 22.3, SEC 20.3

14.1 From Principles to Controls · 14.2 Fairness and Bias Controls · 14.3 Transparency, Marking and
Disclosure · 14.4 Human Oversight That Works · 14.5 Acceptable Use and Shadow AI · 14.6 Worked Example — A
Control Set by Risk Tier

**Sources:** ISO/IEC TR 24028:2020, *Overview of trustworthiness in AI*; ISO/IEC TS 12791:2024, *Treatment
of unwanted bias in classification and regression ML tasks*; ETSI EN 304 223 V2.1.1, *Baseline Cyber
Security Requirements for AI Models and Systems*, 2025; Regulation (EU) 2024/1689 (AI Act), amended by
Regulation (EU) 2026/1744; European Commission, *Code of Practice on marking and labelling of AI-generated
content*, June 2026; OECD, *Recommendation of the Council on Artificial Intelligence* (AI Principles), 2019,
updated 2024; UNESCO, *Recommendation on the Ethics of Artificial Intelligence*, 2021; NIST, *Generative AI
Profile*, NIST AI 600-1, 2024; NIST, *Cyber AI Profile*, NIST IR 8596, preliminary draft, 2025; IMDA and AI
Verify Foundation, *Model AI Governance Framework for Generative AI*, 2024; UK DSIT, *Code of Practice for
the Cyber Security of AI*, 2025; Cloud Security Alliance, *AI Controls Matrix* v1.1, 2026; Blackman, R.
*Ethical Machines*. HBR Press, 2022; Bozdag, E. and Bennati, S. *AI Governance Engineering*. Manning, early
access 2025-2027; Lu, Q., Zhu, L., Whittle, J. and Xu, X. *Responsible AI: Best Practices for Creating
Trustworthy AI Systems*. Addison-Wesley, 2023; Barocas, S., Hardt, M. and Narayanan, A. *Fairness and
Machine Learning*. MIT Press, 2023; Barrett, D. *Responsible Software Engineering*. O'Reilly, 2025;
Mitchell, M. et al. "Model Cards for Model Reporting". FAT*, 2019.

## Part IV — Enterprise Platforms and Foundations

*What should every AI system share?*

### Chapter 15 — Enterprise AI Reference Architecture ⚠ EA 13, EA 22.4

15.1 Layers and Building Blocks · 15.2 Shared and Local Responsibilities · 15.3 Integration with the
Enterprise Landscape · 15.4 Security and Identity Anchors · 15.5 Using and Governing the Reference
Architecture · 15.6 Worked Example — The Retailer's AI Reference Architecture

**Sources:** The Open Group, *TOGAF Standard, 10th Edition*; Google Cloud, *Well-Architected Framework: AI
and ML perspective*; AWS, *Well-Architected Framework: Generative AI Lens*, 2025; Ross, J., Weill, P. and
Robertson, D. *Enterprise Architecture as Strategy*. HBS Press, 2006; Tranquillin, M., Lakshmanan, V. and
Tekiner, F. *Architecting Data and Machine Learning Platforms*. O'Reilly, 2024.

### Chapter 16 — Shared AI Platform Strategy ⚠ EA 14, EA 22.4

16.1 The AI Platform as a Product · 16.2 Model Access and Gateways · 16.3 Shared Evaluation and
Observability · 16.4 Multi-Provider and Portability Strategy · 16.5 Platform Funding and Adoption · 16.6
Worked Example — Consolidating Five Model Accesses into One

**Sources:** Google Cloud, *Well-Architected Framework: AI and ML perspective*; AWS, *Well-Architected
Framework: Generative AI Lens*, 2025; Microsoft, *Cloud Adoption Framework* (AI adoption guidance),
Microsoft Learn; Tranquillin, M., Lakshmanan, V. and Tekiner, F. *Architecting Data and Machine Learning
Platforms*. O'Reilly, 2024; Skelton, M. and Pais, M. *Team Topologies*, 2nd ed. IT Revolution, 2025;
Sculley, D. et al. "Hidden Technical Debt in Machine Learning Systems". NeurIPS, 2015.

### Chapter 17 — Data and Knowledge Foundations ⚠ EA 10, EA 22.4

17.1 Data Governance for AI · 17.2 Data Products and Data Contracts · 17.3 Enterprise Knowledge as an Asset
· 17.4 Rights, Consent and Copyright · 17.5 Data Quality and Representativeness · 17.6 Worked Example —
Making Product Knowledge Ready for AI

**Sources:** ISO/IEC 5259 series (2024), *Data quality for analytics and machine learning*; Regulation (EU)
2016/679 (GDPR); EDPB, *Opinion 28/2024 on data protection aspects of AI models*, 2024; Tranquillin, M.,
Lakshmanan, V. and Tekiner, F. *Architecting Data and Machine Learning Platforms*. O'Reilly, 2024;
Strengholt, P. *Data Management at Scale*. O'Reilly; Gebru, T. et al. "Datasheets for Datasets".
Communications of the ACM, 2021.

### Chapter 18 — Sourcing Models and Vendors ⚠ EA 22.1, SEC 19

18.1 Sourcing Options for Models · 18.2 Vendor and Model Due Diligence · 18.3 Contracts and Service Terms ·
18.4 Concentration, Sovereignty and Exit · 18.5 Embedded AI in Purchased Products · 18.6 Worked Example —
Choosing a Second Model Provider

**Sources:** ETSI EN 304 223 V2.1.1, *Baseline Cyber Security Requirements for AI Models and Systems*, 2025;
European Commission, *General-Purpose AI Code of Practice*, July 2025; Directive (EU) 2024/2853 on liability
for defective products; UK DSIT, *Code of Practice for the Cyber Security of AI*, 2025; Wardley, S. *Wardley
Maps*.

### Chapter 19 — Enterprise Agent Architecture ⚠ EA 12, SEC 9.5

19.1 Agents as Enterprise Actors · 19.2 Agent Registry and Identity · 19.3 Mandates, Limits and Approvals ·
19.4 Interoperability Standards for Agents · 19.5 Operating a Population of Agents · 19.6 Worked Example —
Registering the First Store Agents

**Sources:** IMDA, *Model AI Governance Framework for Agentic AI*, 2026; OWASP GenAI Security Project, *Top
10 for Agentic Applications for 2026*; Agentic AI Foundation, *Model Context Protocol specification*,
version 2026-07-28; Agentic AI Foundation, *Agent2Agent (A2A) Protocol*.

## Part V — Assurance and Evolution

*How does the enterprise know it works, and how does it keep up?*

### Chapter 20 — Architecture Governance for AI ⚠ EA 6, EA 18, EA 22.5

20.1 Standards and Principles for AI Architecture · 20.2 Architecture Reviews of AI Systems · 20.3 Golden
Paths and Guardrails · 20.4 Exceptions, Debt and Waivers · 20.5 AI in the Architecture Practice · 20.6
Worked Example — A Fast Path for Low-Risk AI

**Sources:** ISO/IEC 38507:2022, *Governance implications of the use of AI by organizations*; ISO/IEC
5338:2023, *AI system life cycle processes*; ISACA, *COBIT 2019 Framework*; Agentic AI Foundation, *Model
Context Protocol specification*, version 2026-07-28; The Open Group, *TOGAF Standard, 10th Edition*; Bozdag,
E. and Bennati, S. *AI Governance Engineering*. Manning, early access 2025-2027; Lu, Q., Zhu, L., Whittle,
J. and Xu, X. *Responsible AI: Best Practices for Creating Trustworthy AI Systems*. Addison-Wesley, 2023;
Hohpe, G. *The Software Architect Elevator*. O'Reilly, 2020.

### Chapter 21 — Assurance, Audit and Certification ⚠ EA 22.3, SEC 22

21.1 The Assurance Case for an AI System · 21.2 Conformity Assessment · 21.3 Internal Audit of AI · 21.4
Certification of the Management System · 21.5 Post-Market Monitoring and Incidents · 21.6 Worked Example —
Preparing the First Certification Audit

**Sources:** ISO/IEC 42001:2023, *AI management system*; ISO/IEC 42006:2025, *Requirements for bodies
auditing and certifying AI management systems*; EN 18286:2026, *Artificial intelligence: Quality management
system* (first AI Act harmonised standard); Regulation (EU) 2024/1689 (AI Act), amended by Regulation (EU)
2026/1744; Cloud Security Alliance, *AI Controls Matrix* v1.1, 2026; The IIA, *Artificial Intelligence
Auditing Framework*, updated 2023; ISACA, *AI audit and governance toolkit*, 2024; Mitchell, M. et al.
"Model Cards for Model Reporting". FAT*, 2019; Raji, I. D. et al. "Closing the AI Accountability Gap". FAT*,
2020; Mökander, J. et al. "Auditing Large Language Models: A Three-Layered Approach". AI and Ethics, 2023.

### Chapter 22 — Metrics and Board Reporting ⚠ EA 21, SEC 23

22.1 What to Measure · 22.2 Value and Adoption Indicators · 22.3 Risk and Control Indicators · 22.4
Reporting to Executives and the Board · 22.5 Avoiding Misleading Metrics · 22.6 Worked Example — The
Quarterly AI Report

**Sources:** ISO/IEC 38507:2022, *Governance implications of the use of AI by organizations*; NIST, *AI Risk
Management Framework (AI RMF 1.0)*, NIST AI 100-1, 2023; FinOps Foundation, *FinOps for AI* working group
papers; Kaplan, R. and Norton, D. *The Balanced Scorecard*. HBS Press, 1996; Eitel-Porter, R., Dongha, P.
and Vogel, M. *Governing the Machine*, 2025.

### Chapter 23 — Evolving the Enterprise AI Architecture ⚠ EA 16, EA 22

23.1 Horizon Scanning for Technology and Regulation · 23.2 Revising Strategy and Roadmap · 23.3 Managing
Model and Platform Change · 23.4 Learning from Incidents and Experiments · 23.5 Emerging Directions · 23.6
Worked Example — A Three-Year AI Roadmap

**Sources:** South Korea, *AI Basic Act* (in force January 2026); Colorado SB 24-205, *Consumer Protections
for Artificial Intelligence* (postponed); NIST, *SI RMF 2.0*, SP 2400-101, initial public draft, December
2026; Stanford HAI, *AI Index Report 2026*.

## Back matter and appendices

- Conclusions
- Appendix A — Worked AI Governance Cases on the Reference Scenario, with the canonical facts
- Appendix B — Artifact Schemas: strategy on a page, use-case record, inventory entry, impact assessment,
  control mapping, agent mandate
- Appendix C — Reference Models and Viewpoints
- Appendix D — Enterprise AI Review Checklist
- Appendix E — Pattern and Anti-Pattern Catalog
- Appendix F — Decision Catalog
- Appendix G — Standards, Frameworks and Regulations
- Appendix H — Glossary of Terms and Acronyms
- References
