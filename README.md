# SkillCompass AI

**Place-IL AI Quest 1 — The Skill Analyzer**

SkillCompass AI is a personalized career intelligence automation for a computer science student targeting software engineering, AI/ML, backend and algorithms roles in Israel. It turns job listings into a practical learning roadmap.

## Workflow

| Stage | Implementation and rationale |
|---|---|
| Collection | Manual trigger and HTTP Request retrieve up to 50 listings from the HireMeTech search endpoint. |
| Filtering | JavaScript selects up to 10 student/intern listings in Israel with relevant title keywords and sufficient description content. |
| Skill extraction | Gemini analyzes Hebrew and English descriptions, normalizes skills and estimates relevance and eligibility. |
| Frequency analysis | JavaScript counts each required/preferred skill once per relevant listing (score >= 70), ranks skills and calculates sample percentages. |
| Candidate profile | Edit Fields stores a structured CV-derived profile and a five-hour weekly learning budget. |
| Career advisor | Gemini compares the profile and market sample, identifies three priority gaps, creates mini syllabi, suggests resources and a portfolio project, and generates a weekly task. |
| Notion | JavaScript splits priority gaps into individual records; the Notion node creates Skill Tracker rows with frequency, demand, priority, status and learning details. |
| Gmail | JavaScript generates an HTML report; Gmail delivers one personalized report per run. |

## Architecture

```mermaid
flowchart TD
 A[Manual Trigger] --> B[HireMeTech HTTP Request]
 B --> C[Filter and Normalize Jobs]
 C --> D[Gemini Skill Extraction]
 D --> E[Skill Frequency Analyzer]
 E --> F[Candidate Profile]
 F --> G[AI Career Advisor]
 G --> H[Prepare Notion Records]
 H --> I[Save Skills to Notion]
 G --> J[Generate Weekly Report]
 J --> K[Send Weekly Report]
```

## Tools

- n8n (local Docker deployment): workflow orchestration.
- Google Gemini: semantic extraction and personalized recommendations.
- JavaScript: deterministic filtering, counting, transformation and report rendering.
- Notion: persistent learning tracker.
- Gmail: formatted report delivery.

## Setup

1. Import `skillcompass-ai.json` into n8n.
2. Assign your own Gemini, Notion and Gmail credentials to the respective nodes. The shared export intentionally excludes credential references and private destination identifiers.
3. Replace `YOUR_NOTION_DATA_SOURCE_ID` in the Notion node with your own data source ID and `your-email@example.com` with your recipient address. Create matching properties (Skill as title; Frequency, Demand and Estimated Hours as numbers; Priority as select; Status as status; Reason, Learning Topics, Practical Exercise and Learning Objective as text; Resource as URL; Last Updated as date). Configure High/Medium/Low and To Learn/In Progress/Completed options.
4. Update Candidate Profile with your own CV-derived skills. Share only necessary professional information with the AI service.
5. Use authorized job data. The HireMeTech endpoint was tested manually; permission for recurring automated access has not been verified. Keep the workflow inactive until authorized. A permitted manual collection input is an alternative.
6. Run manually to test. Check Notion and Gmail outputs. No test data is pinned in this export.

## Demonstrated results (10 December 2026)

The email delivery test analyzed four relevant listings, identified 21 skills and classified one listing as potentially eligible. Python appeared in 4/4, C++ in 3/4 and Deep Learning in 2/4. The report contained a five-hour weekly plan, three priority gaps and a portfolio project. Notion record creation and Gmail delivery were tested successfully, although pinned Notion test data means a fresh end-to-end run has not yet been verified.

## Current limitations

- The demonstrated sample is below the target of 5–10 distinct relevant jobs and includes two potential duplicates. Percentages describe the sample, not the wider market.
- The workflow currently uses a manual trigger; weekly scheduling is not enabled.
- Notion uses Create, not upsert: repeated runs can create duplicate rows. Existing progress preservation is not implemented.
- Eligibility, learning recommendations and resource links are AI-generated and require human verification. Gemini availability can affect execution.
- The sanitized export has not been re-imported or executed; reconnect credentials and configure destinations before use.

## Deliverables

- Workflow JSON export
- Workflow canvas screenshot
- Notion tracker screenshot
- Gmail report screenshot
- This workflow explanation
