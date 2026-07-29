# Gmail — User Research & Product Improvement Case Study

How do people actually use Gmail, where does it frustrate them, and what should Google build next? A 35-participant user research study leading to a concrete feature proposal: the **AI Assignment Inbox**.

**Transparency note:** live interviews could not be conducted, so the 35 responses are *simulated* — modeled on publicly reported Gmail user feedback (app reviews, forums, and 2025–26 press coverage of search and spam-filter complaints). The full dataset ships in this repo so the analysis can be checked. The method — segment design, interview guide, synthesis, persona construction — is the portfolio piece.

## What's in this repo

| File | Contents |
|---|---|
| `Gmail_Case_Study.docx` | Full case study: methodology, findings, 4 personas, journey map, feature proposal, rollout plan, success metrics |
| `Gmail_Case_Study_Deck.pptx` | 10-slide summary deck |
| `gmail_interview_data_simulated.csv` | All 35 participant responses: segment, age, usage, frustrations, favorite/missing features, satisfaction (1–10) |

## The research

35 participants across 4 segments — students (12), professionals (10), freelancers/small-business owners (7), casual users (6) — answering four core questions: biggest frustrations, favorite features, missing features, and daily usage patterns.

**Headline finding:** users love Gmail's capability (labels, spam filtering, ecosystem) but are drowning in its organization. The sharpest pain belongs to students — 7 of 12 said assignment and class emails get buried under promotions, and every missed-deadline story traced back to an email that arrived on time but was never seen.

> "Every deadline I've missed this year was sitting in my inbox the whole time." — P03, student, 20

## The proposal: AI Assignment Inbox

A smart view, on by default for school-linked Workspace accounts and opt-in for everyone else:

- **Auto-detection** — Gemini classifies school email (Classroom, LMS, professor addresses, .edu domains)
- **Deadline extraction** — dates become one-tap Google Tasks/Calendar entries with 48h and 4h reminders
- **Course grouping** with a per-course attachments strip
- **Priority pinning** of upcoming deadlines; **thread summaries** for group projects

Tagline: *"Never miss another deadline."* Rollout: 10-university private beta → .edu open beta → general availability, with gates on classification precision (≥95%), CSAT, and retention. Success metrics target satisfaction +1.5 points and −40% time-to-find-an-assignment.

**Why this wedge:** the same detection-and-extraction engine generalizes to follow-up reminders for freelancers, AI triage for professionals, and promo cleanup for casual users — the top request in every other segment.

---
*Harseet Tiwari · July 2026 · [LinkedIn](https://linkedin.com/in/hkharseet5)*
