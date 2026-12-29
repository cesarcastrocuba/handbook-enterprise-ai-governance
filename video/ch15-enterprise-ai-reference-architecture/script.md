---
book: enterprise-ai-governance-handbook
book_commit: 82e1d3cbbc245f364eabab9b8c036e17e895d6a7
subject:
  kind: chapter
  source: manuscript/chapters/ch15-enterprise-ai-reference-architecture.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# Enterprise AI Governance Handbook: chapter 15, 15. Enterprise AI Reference Architecture

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Derive the reference architecture from real uses and keep it to a few blocks with clear
  owners.

Enterprise artificial intelligence reference architecture. The reference architecture comes from
real uses, kept to a few blocks with clear owners.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.7.0,
  `handbook-render/cards/web/ch15-landscape-light.svg`)
- card: ch15
- reveal: main @takeaway | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the key takeaway: a few blocks, shared or local and
why, careful connections, and working components. In short, it prevents three ways of calling a
model without turning every team into a customer in line. The key ideas: layers separate what
changes at different speeds, business rules live in the executing service, and the user's identity
travels with each request. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 15.6); the answer in Section 15.6
- screen: *Why did order proposals fail despite following the architecture? @proposals | Answer: the
  data was fourteen hours old; lines now carry quality values @stock | More questions in the chapter
  review @more

A question from the chapter review: why did the order proposals fail although every team followed
the architecture? Think about it. They read stock that was fourteen hours old, fine for analysis, so
stores reordered deliveries already received. Every line on the picture now carries freshness,
response time, availability and completeness. The chapter review has more questions, each naming the
section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 15.6) and Study this chapter
- screen: Worked example: the retailer's AI reference architecture @example | Practice: flashcards,
  quiz, mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example maps fifteen blocks, nine existing and six new, with four
patterns that teams can start from. Then practice the chapter with its flashcards, quiz, mind map
and infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Artificial Intelligence
Governance Handbook.
