# ML Paper Prereq Scanner

**Theme:** Education / Learning Tool for Students and Outsiders
**One-liner:** Paste an arXiv paper, answer a short targeted quiz, get a color-coded dependency graph of what you already know vs. what you need to review before the paper will make sense.

## Problem

You open an ML paper and 20 minutes in you're lost — but you don't know whether you're missing linear algebra, variational inference, or just notation. Reading on is futile; jumping to prerequisites is guesswork. Students entering adjacent subfields and self-taught developers picking up research papers waste hours on this diagnosis without resolving it.

## The sketch

User pastes an arXiv URL or uploads a PDF. A parsing step pulls the introduction, background, and notation sections, then an LLM extracts a list of implicit prerequisite concepts the paper assumes (e.g., ELBO, KL divergence, reparameterization trick). A quiz agent generates 5-7 targeted multiple-choice questions per concept cluster — not "have you heard of VAEs" but questions designed to catch the specific misconception a partial-knower would hold. After the quiz, a force-directed concept graph renders in the browser: green nodes for demonstrated knowledge, red for gaps, yellow for shaky ground, with directed edges showing which concepts unlock which sections of the paper. Each red node links to a two-paragraph plain-language explanation and the earliest paper section where it's used. The user gets a "safe to read now" checklist and a "review these first" reading list.

## Why now

Claude's PDF reading and extended context make full-paper concept extraction reliable enough to use in a weekend tool. Existing paper readers (Semantic Scholar, Elicit, SciSpace) are built for researchers who already understand the field, not for learners who need a diagnostic before they start.

## Demo surface

A 60-second screen recording: paste an arXiv URL, click through a 10-question quiz, watch nodes on the dependency graph flip from grey to green or red in real time as you answer. Final frame shows the personalized reading plan.

## Risks / honest take

Quiz quality is the load-bearing piece, and generating questions that discriminate between surface familiarity and real understanding is hard even for domain experts. Weak questions produce false confidence, which is worse than no quiz. A beta version probably needs a human-curated question bank for the 20 most common ML prerequisites rather than relying entirely on generated questions.

## Stack guess

Python + FastAPI, React + D3.js for the graph, Claude claude-sonnet-4-6 for concept extraction and quiz generation, arXiv API + PyMuPDF for PDF ingestion.

---

_Spawned from [auto-brainstorm](https://github.com/zizhao-hu/auto-brainstorm) on 2026-04-24. Theme: `education`. This repo is auto-generated — if no one stars, forks, or files an issue within 7 days, it gets garbage-collected._
