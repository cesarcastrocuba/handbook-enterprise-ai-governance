---
book: enterprise-ai-governance-handbook
book_commit: 82e1d3cbbc245f364eabab9b8c036e17e895d6a7
subject:
  kind: chapter
  source: manuscript/chapters/ch07-ai-in-the-business-architecture.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# Enterprise AI Governance Handbook: chapter 7, 7. AI in the Business Architecture

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Redesign the flow, not the step.

Artificial intelligence in the business architecture. A faster step rarely changes the result for
the customer unless the whole flow is redesigned.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.7.0,
  `handbook-render/cards/web/ch7-landscape-light.svg`)
- card: ch7
- reveal: main @redesign | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the redesign of customer order service, from its
constraints through the outcome to a failure on a peak Saturday. In short, it places uses in value
streams and decides which decisions stay with people. The key ideas: machine authority has levels,
review needs the power to disagree, and a fallback needs calculated capacity. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 7.6); the answer in Section 7.6
- screen: *Why was transfer to agents not enough? @transfer | Answer: nobody did the capacity math;
  now three practiced levels @replaced | More questions in the chapter review @more

A question from the chapter review: why was transfer to agents not a sufficient fallback? Think
about it. When the model supplier failed on a peak Saturday, waits rose from four to thirty eight
minutes. It was replaced by three levels: a second model, a status page, and a call back, practiced
every year. The chapter review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 7.6) and Study this chapter
- screen: Worked example: redesigning customer order service @example | Practice: flashcards, quiz,
  mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example redesigns order service around one outcome: the customer is
helped in a single contact. Then practice the chapter with its flashcards, quiz, mind map and
infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Artificial Intelligence
Governance Handbook.
