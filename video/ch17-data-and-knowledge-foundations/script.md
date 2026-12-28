---
book: enterprise-ai-governance-handbook
book_commit: 82e1d3cbbc245f364eabab9b8c036e17e895d6a7
subject:
  kind: chapter
  source: manuscript/chapters/ch17-data-and-knowledge-foundations.qmd
language: en
target_seconds: 90
voice: owner-clone
status: approved
---

# Enterprise AI Governance Handbook: chapter 17, 17. Data and Knowledge Foundations

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Prepare data and knowledge for a use and not for "AI" in general.

Data and knowledge foundations. Data and knowledge are prepared for a use, not for artificial
intelligence in general.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.7.0,
  `handbook-render/cards/web/ch17-landscape-light.svg`)
- card: ch17
- reveal: main @decision | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the decision on where data governance for these
systems lives: existing data governance, its own, or a joint team. In short, models can be rented,
but the enterprise's own maintained knowledge cannot. The key ideas: training, context, test and
records are four uses with different risks, documents without an owner are the largest gap, and
permission concerns acts. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 17.6); the answer in Section 17.6
- screen: *Why did a correct field not prevent quoting test reports? @field | Answer: reading is not
  quoting; the form now lists four acts @quoted | More questions in the chapter review @more

A question from the chapter review: why did a correctly completed field not prevent quoting test
reports? Think about it. It said internal use permitted, meant for a colleague who reads, but the
assistant quoted the reports to customers. The form now asks which acts are allowed: read, search,
summarize, or quote to customers. The chapter review has more questions, each naming the section
that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 17.6) and Study this chapter
- screen: Worked example: making product knowledge ready for AI @example | Practice: flashcards,
  quiz, mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example gives each product category a knowledge owner and raises
usable electronics texts from a third to almost three quarters. Then practice the chapter with its
flashcards, quiz, mind map and infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Artificial Intelligence
Governance Handbook.
