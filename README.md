# IT Ticket Assistant

**AI 2010 · Introduction to Applied AI | Iowa State University | Individual project**

A prototype that reads technical support questions, recommends an IT support team, and sends unclear or multi-issue questions to human review. I built it to explore how an AI-assisted intake workflow compares with transparent keyword rules.

[View the project poster](docs/project_poster.pdf)

> **Final evaluation:** Gemini v2 correctly categorized **16/20 (80%)** held-out questions; keyword rules v1 categorized **12/20 (60%)**. These are results on a small, purposefully balanced project dataset, not production performance.

---

## Business Problem

Support teams must interpret free-text requests before assigning them. A product name alone does not establish whether a problem belongs to identity, application, network, or device support. A wrong route adds manual review and reassignment. This prototype recommends a first destination and flags cases where the evidence is insufficient.

## What I Built

1. Collected public Microsoft Q&A questions with a Python notebook and screened them for project relevance.
2. Manually labeled 60 selected questions under a project-specific policy: 40 for development and 20 for final evaluation. Microsoft tags were not treated as ground truth.
3. Built an n8n workflow that reads Google Sheets rows, classifies them with Gemini using structured output, maps categories to teams through fixed rules, and records results.
4. Built an n8n keyword baseline and improved the Gemini prompt after inspecting development errors.
5. Compared both frozen approaches on the same 20 held-out questions. Separately compared local Qwen and paid Claude on ten development prompts for the course exercise.

### Workflow

![Final Gemini routing workflow](docs/gemini-workflow.png)

`Google Sheets input → n8n sequential loop → Gemini classification → structured output validation → fixed team mapping → Google Sheets results`

The keyword workflow uses the same input and output structure with deterministic rules in place of Gemini. The five outcomes are `account_access` (Identity Support), `software` (Application Support), `network_connectivity` (Network Support), `hardware` (Device Support), and `review` (Human Review).

## Results

| Held-out measure | Gemini v2 | Keyword v1 |
| --- | ---: | ---: |
| Correct categories | **16/20 (80%)** | 12/20 (60%) |
| Expected review cases caught | 2/4 | 2/4 |
| Clear cases unnecessarily sent to review | 2/16 | 6/16 |

Both workflows produced 20 successful predictions with unique question IDs. The 20 percentage-point accuracy difference means **four more correct categories on this test**, not demonstrated time or cost savings. The two missed review cases mean this is appropriate as staff-facing decision support, not unattended routing.

The separate ten-question development comparison yielded **8/10** correct categories for local Qwen3 4B and **9/10** for paid Claude Opus 5.5. Because those were selected development questions, these figures are not directly comparable with the held-out results above.

## Repository Guide

| Path | Contents |
| --- | --- |
| `workflows/` | Credential-free n8n exports for Gemini and keyword development/final runs |
| `analysis/collect_microsoft_qa.ipynb` | Collection notebook with saved outputs cleared |
| `data/final-evaluation.csv` | Question IDs, manual expected labels, and paired final predictions |
| `data/development-evaluation.csv` | Question IDs and development predictions for prompt iteration |
| `docs/category-and-review-rules.md` | Human labeling and routing policy |

The compact data files omit question text. Question IDs identify public Microsoft Q&A posts. The original workflow exports referenced my Google Sheet and n8n credentials; these public copies remove those bindings and use placeholders for the sheet and tab IDs.

## Tools and Skills

**n8n · Google Sheets · Gemini · Python · Google Colab · JSON · prompt iteration · evaluation design · workflow automation**

This project demonstrates requirements and category design, source screening, structured LLM outputs, deterministic team mapping, benchmark development, and evaluation against a held-out set.

## Reproducing the Workflow

Import a JSON file from `workflows/` into your own n8n instance. Connect your own Google Sheets and Gemini credentials, replace the sheet and tab ID placeholders, then supply input rows with `question_id`, `title`, and `description`. The notebook captures a point-in-time collection process; changes to public pages or service behavior may affect a new run. The exports do not contain a Gemini API key or the original Google Sheet access.

## Limits

- Microsoft Q&A posts differ from internal employee tickets; the sample is small and intentionally balanced.
- The expected labels are my project-specific judgments, with no independent second annotator.
- Neither method caught every case needing review. No live help desk integration, resolution quality, labor savings, or financial return was measured.
- Do not use real employee tickets with external services without an organization's data-handling approval and controls.

---

**Created by Matt Abraham** · [LinkedIn](https://www.linkedin.com/in/mabe2124/) · [GitHub](https://github.com/mattabe212400)
