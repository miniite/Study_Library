---
id: "Certifications/Azure_Certification/DP_800/01_Exam_Overview_Format_and_Scoring"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/DP_800"
tools: ["Azure", "SQL_Server"]
source: "https://youtu.be/jP38-a-waQA?t=337"
license: "Microsoft Reactor slides (c) Microsoft - personal study notes and screenshots, do not redistribute"
---

# DP-800 Exam Overview, Format and Scoring

[↑ DP-800 hub](<_index.md>) · [Domain 1 →](<02_Domain1_Design_and_Develop.md>)

<!-- explainer:start -->
> Who the exam is for, what it expects you to already know, how the exam is built (question types, 100 minutes, case study) and how the 700 passing score works.
<!-- explainer:end -->

## Who it is for

Official audience profile: a developer with subject-matter expertise in designing and developing **AI-enabled database solutions** across SQL Server, Azure SQL and SQL database in Fabric. Expected background:

- Writing **T-SQL** and designing relational databases for structured **and semi-structured** data (JSON).
- **CI/CD in GitHub**, AI-assisted dev tools (GitHub Copilot, Copilot in Fabric).
- AI concepts: **embeddings, vectors, models**.
- Works with app developers, DBAs, architects, AI engineers, DevSecOps and security/compliance admins.

![Exam card: platforms, key skills, role](<_media/exam_card_role_skills.jpg>)

Key message of the tour session: *"there is no longer a separation of data and AI"*. You are **not** asked to train models; you call existing models from SQL (external models, `sp_invoke_external_rest_endpoint`) and ground them with your own data (RAG). Hands-on practice is expected: the exam is not passable by reading alone.

## What the exam is built from

| Layer | What you must be able to do |
|---|---|
| Core SQL foundation | design tables/indexes/constraints, write views, functions, procedures, triggers, advanced T-SQL |
| Production engineering | security features, performance diagnosis, SQL Database Projects + GitHub pipelines, Azure services |
| AI on SQL | create external models, generate embeddings, vector + hybrid search, RAG with LLM calls |

Questions test **why and when** to use an object (e.g. "which feature fits this scenario"), not only the definition. The Microsoft Learn knowledge checks are the *easiest* tier; real questions wrap the same fact in a use case.

## Format

![Exam format slide](<_media/exam_format.jpg>)

- **~60 questions**, **100 minutes**, testing centre or online (virtual).
- Types: multiple choice, **build list** (ordering), **drag and drop**, **hot area**, **case study** (a long scenario followed by several questions), etc.
- Different candidates get different question sets and counts: do not plan around a fixed number.
- Case study and regular questions are **separate timed sections inside the same 100 minutes**. Before the clock starts, the exam shows how many questions are in each, so plan time then (see [Exam Day and Strategy](<06_Exam_Day_and_Strategy.md>)).
- Some sections lock: once you leave them (or take a break) you **cannot go back** to change answers. The screen warns you.

## Scoring

![How exams are scored](<_media/exam_scoring.jpg>)

- Scaled score **0-1000**, pass mark **700** for every exam. It is **not 70 %**.
- Questions are **not equally weighted**; some are worth more than one point.
- The cut score is set during exam development from the target audience's skills and the difficulty of the question pool, and may change when the exam is updated (roles exams are typically refreshed roughly every six months).
- **No negative marking**: always answer every question.
- A failed attempt gives a per-domain performance breakdown. Use it to target the retake. (During beta you get no result immediately.)
- Feedback at the end of the exam is read by Microsoft; disagreements with a question should be reported, especially in beta.

## Beta caveat (May-June 2026 sessions)

While DP-800 was in beta, Microsoft could eliminate or rewrite questions that everyone missed, and the presenters stressed that session content "is not guaranteed to be covered exactly as shown". The study guide states most questions cover **generally available** features; preview features can appear if they are commonly used.

## Official skills measured: where to read next

- [Domain 1: Design and develop database solutions (35-40 %)](<02_Domain1_Design_and_Develop.md>)
- [Domain 2: Secure, optimize, and deploy (35-40 %)](<03_Domain2_Secure_Optimize_Deploy.md>)
- [Domain 3: Implement AI capabilities (25-30 %)](<04_Domain3_AI_Capabilities.md>)

## Self-check

1. A friend scored 70 % on a practice test; is that a pass? *(No: 700/1000 is scaled, and question weights differ.)*
2. Which two exam sections share the 100-minute timer? *(Regular questions and the case study.)*
3. Should you leave a hard question blank? *(No: there is no penalty; answer and mark for review.)*
