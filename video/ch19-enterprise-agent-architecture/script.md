---
book: enterprise-ai-governance-handbook
book_commit: 82e1d3cbbc245f364eabab9b8c036e17e895d6a7
subject:
  kind: chapter
  source: manuscript/chapters/ch19-enterprise-agent-architecture.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# Enterprise AI Governance Handbook: chapter 19, 19. Enterprise Agent Architecture

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Give every agent an identity, an owner, a written mandate and an off switch before it
  receives access to a tool.

Enterprise agent architecture. Every agent gets an identity, an owner, a mandate and an off switch
before it touches a tool.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter
- source: the chapter's reference card (edition 1.7.0,
  `handbook-render/cards/web/ch19-landscape-light.svg`)
- card: ch19
- reveal: main @sections | panel-info @short | panel-takeaways panel-when @ideas

Here is the chapter at a glance. At its center, the sections in order, from agents as enterprise
actors to registering the first store agents. In short, an assistant that answers wrongly makes a
mistake; an agent that acts wrongly causes an event. The key ideas: access depends on a registry
entry, limits hold outside the model, and the behavior of a population is owned separately.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 19.5 and 19.6); the answer in
  Section 19.5 and 19.6
- screen: *Why did limits per agent not stop the loop? @tests | Answer: two agents fed each other;
  agents are now tested together @price | More questions in the chapter review @more

A question from the chapter review: why did individual tests and limits not prevent the loop in the
stores? Think about it. The price agent cut salmon by forty percent, so the order agent saw high
sales and ordered more, each within its limits. The registry now asks for indirect effects, and new
agents are tested with their neighbors. The chapter review has more questions, each naming the
section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 19.6) and Study this chapter
- screen: Worked example: registering the first store agents @example | Practice: flashcards, quiz,
  mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example registers three store agents, with a control point that
enforces their limits. Then practice the chapter with its flashcards, quiz, mind map and
infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Artificial Intelligence
Governance Handbook.
