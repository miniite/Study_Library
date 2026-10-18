---
id: "Certifications/Azure_Certification/AZ_900/Source_Validation"
level: 3
type: "topic"
tools: ["Azure"]
---

# AZ-900 source validation

[↑ AZ-900](<../_index.md>)

> The 25 AZ-900 files from the Telegram download folder were extracted and checked against the [Master Study Guide](<../Master_Study_Guide/AZ900_Master_Study_Guide.md>). The question banks are **not copied into the library**. They are exam dumps, and the master deliberately excludes them. The raw text stays in `_pipeline/az900_sources/` for personal use. Only the findings and gap-fill notes are here.

## Result in one paragraph

The master is strong. Of 96 topic areas the question banks test, **89 are already in the master**, 2 were only in the other notes and **7 were missing**. The biggest gap is **Azure support plans**, which the master does not mention at all. Others: Activity Log, Azure Bastion, local network gateway, Microsoft Sentinel, a handful of smaller services, and the product renames since the dumps were written. These are filled in the [Gap-fill addendum](<Gap_Fill_Addendum.md>). A few source answers are outdated (for example Cost Management "requires an EA").

- [Gap-fill addendum](<Gap_Fill_Addendum.md>): what to add to your revision
- [Topic coverage check](<Topic_Coverage_Check.md>): all 96 topics, with question counts
- [Image-only answers](<Image_Answer_Pass.md>): the picture answers, read in a second pass

## Source inventory

25 files were given. Checksums show only **12 are different documents**; the rest are byte-identical copies.

| Source | Copies | Type | Pages | Unique questions it added |
|---|---:|---|---:|---:|
| AZ-900.pdf | 1 | Dump (exam A, with explanations) | 396 | 222 |
| 4AZ900-text.pdf | 1 | Dump (223q, v18) | 85 | 196 |
| AZ-900 Updated.pdf | 1 | Dump (v20.11) | 144 | 119 |
| AZ-900 new exam.pdf | 1 | Dump (community-vote style) | 326 | 110 |
| Microsoft.VCEup AZ-900 2022-July-07 236q | 2 | Dump | 171 | 51 |
| Microsoft.Premium.AZ-900 VCEplus 48q demo | 2 | Dump | 32 | 18 |
| 2passeasy 175q = 16535.pdf | 6 | Dump (135 Q&As) | 8 | 12 |
| AZ 900.pdf | 1 | Dump (v16) | 174 | 2 (almost all overlap) |
| Microsoft.Pass4sure AZ-900 19q | 2 | Dump | 12 | 0 (all overlap) |
| az-900-pdf.pdf | 2 | Dump demo (10 of 298) | 10 | 0 (overlap) |
| AZ-900-Official-Course-Study-Guide-v1.8.1.pdf | 4 | Scott Duffy's Udemy guide | 27 | already **Part 2** of the master |
| Azure Fundamentals AZ-900 Study Guide (2023).epub | 2 | Philip Anderson study guide | n/a | already **Part 3** of the master |

Counts: about 1,980 raw question entries became **730 unique questions** after matching on the question text (1,252 repeats were merged). Matching is on text, so a few near-duplicates remain.

Note: "Official Course Study Guide" is Scott Duffy's Udemy document, not a Microsoft file.

## Method

1. Text pulled from every PDF with PyMuPDF and from the EPUB (`26_az900_parse_sources.py`).
2. Questions split, answers and explanations attached, repeats merged.
3. Every question scored against the master and the MS Learn notes (`27_az900_coverage.py`). Vocabulary coverage is high (median 94%), so word matching alone cannot find gaps.
4. A 96-topic checklist built from what the questions test, tested against the master (`28_az900_topic_check.py`). This found the 7 gaps.
5. Product names in the questions compared against the notes to catch services the master never names.
6. Picture answers: embedded answer images extracted and read (`29_az900_extract_answer_images.py`).
7. Answers read by hand for roughly the first 250 questions (cloud concepts, core services, security, governance, cost, SLAs, support), plus topic-by-topic checks for the rest.

## What was not validated

- **Image-only answers** (about 120 hotspot and drag-and-drop questions) were read in a second pass: see [Image-only answers](<Image_Answer_Pass.md>). Six could not be located.
- 77 questions have no parsed answer line, and about 60 pages across the PDFs are mostly images.
- Answer-by-answer checking was done by hand for about a third of the questions, not all 730. The rest are covered at topic level.
- Dump answers are often wrong or old. Treat the dumps as a topic checklist, not as a source of truth.
- Nothing was changed in the generated master file. The rebuild script (`25_rebuild_az900_master.py`) wipes that folder, so the additions live here instead.
