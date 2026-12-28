---
book: enterprise-ai-governance-handbook
book_commit: 82e1d3cbbc245f364eabab9b8c036e17e895d6a7
subject:
  kind: chapter
  source: manuscript/chapters/ch13-ai-risk-and-impact-assessment.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# Enterprise AI Governance Handbook: chapter 13, 13. AI Risk and Impact Assessment

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Describe risks as chains: cause, behaviour, effect on somebody.

Artificial intelligence risk and impact assessment. Every risk is a chain: a cause, a behavior, and
an effect on somebody.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.7.0,
  `handbook-render/cards/web/ch13-landscape-light.svg`)
- card: ch13
- reveal: main @checklist | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the review checklist: chains, tested frequencies, a
severity scale with harm to people, and residual risk accepted by name. In short, it looks at risks
to the enterprise and at impact on the people who carry the harm. The key ideas: what can be tested
should not be estimated, assessments share facts in one file, and assumptions about human
supervision decay, so they must be measured. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 13.6); the answer in Section 13.6
- screen: *Which assumption failed in candidate screening? @assumption | Answer: that a person
  decides every rejection @person | More questions in the chapter review @more

A question from the chapter review: which assumption failed in the retailer's candidate screening?
Think about it. That a person decides every rejection. Recruiters came to reject the lowest group
with one click. Counting how many applications were opened would have shown it early. The chapter
review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 13.6) and Study this chapter
- screen: Worked example: assessing candidate screening @example | Practice: flashcards, quiz, mind
  map, infographic @practice | *Study this chapter @study

To see it applied, the worked example assesses candidate screening in one file, after talking with
eleven applicants and testing old applications. Then practice the chapter with its flashcards, quiz,
mind map and infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Artificial Intelligence
Governance Handbook.
