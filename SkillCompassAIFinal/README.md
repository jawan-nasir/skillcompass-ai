# SkillCompass AI
**Place-IL AI Quest 1 — The Skill Analyzer** | December 2026

SkillCompass AI is a personalized career intelligence automation for a computer science student targeting software engineering, AI/ML, backend and algorithms roles in Israel. It turns job descriptions into a prioritized learning roadmap instead of requiring the candidate to manually compare every vacancy with their CV.

![Final n8n workflow](docs/workflow.webp)

## Workflow architecture (14 nodes)

### Stage 1 — Job collection
- **Manual Trigger / Schedule Trigger:** supports on-demand execution and a configured weekly trigger at 09:00. The schedule is inactive in the export.
- **HTTP Request:** retrieves up to 100 listings from the HireMeTech search endpoint.
- **Filter and Normalize Jobs:** filters student/intern roles in Israel by technical title keywords and available description/requirements; removes exact normalized title-and-description duplicates and selects up to ten listings.

### Stage 2 — Skill analysis and personalization
- **AI Skill Extraction:** Google Gemini extracts required and preferred skills from Hebrew and English job text, evaluates relevance and estimates eligibility. Job text is treated as untrusted input.
- **Skill Frequency Analyzer:** JavaScript retains jobs scored at least 70/100, counts each skill at most once per job and ranks by frequency. Demand percentage is frequency divided by relevant sample size, rounded to an integer.
- **Candidate Profile:** structured CV-derived information about education, skills, projects and career preferences, including a five-hour weekly learning budget.
- **AI Career Advisor:** Gemini compares market skills with the candidate profile, identifies three priority gaps and generates learning topics, resources, exercises, measurable objectives, a portfolio project and a weekly action plan.

### Stage 3 — Tracking and reporting
- **Prepare Notion Records:** converts priority gaps into database records.
- **Get Existing Skills:** reads the existing Notion tracker.
- **Prevent Duplicate Skills:** skips skill names already present (case-insensitive, trimmed), preserving existing learning statuses.
- **Save Skills to Notion:** creates new skill records with demand, frequency, priority, status, estimated hours, resources and exercises.
- **Generate Weekly Report:** formats market results, skill gaps, project and weekly task into HTML; escapes dynamic text.
- **Send Weekly Report:** delivers the report through Gmail.

## Technologies and rationale
| Technology | Purpose |
|---|---|
| n8n | Visual orchestration, branching, execution and triggers |
| Docker | Reproducible local hosting |
| HireMeTech | Job-listing source used in the prototype |
| Google Gemini (gemini-3-flash-preview) | Semantic extraction and personalized recommendations |
| JavaScript | Deterministic filtering, counting, deduplication and HTML formatting |
| Notion | Persistent learning tracker with editable progress status |
| Gmail OAuth2 | Personalized HTML report delivery |
| Git / GitHub | Version control and reproducibility |

## Demonstrated results — 10 December 2026
The final manual execution analyzed six relevant listings, identified 22 distinct extracted skill labels and classified two positions as potentially eligible. Python appeared in 5/6 listings (83%), C++ in 4/6 (67%), and Object-Oriented Programming in 2/6 (33%, tied with several other skills). The Notion duplicate filter returned one new recommendation, Object-Oriented Design (OOD), and the user confirmed its insertion and receipt of the new email. These are prototype sample results, not market-wide estimates or verified hiring eligibility.

![Notion tracker — earlier successful test](docs/notion-tracker.webp)
![Notion learning details — earlier successful test](docs/notion-details.webp)
![Gmail report — earlier successful test](docs/email-report.png)

## Setup
1. Run n8n locally (the project uses Docker and Asia/Jerusalem timezone).
2. Import `workflows/skillcompass-ai.json` into n8n.
3. Configure Gemini credentials in both AI nodes, Notion credentials in both Notion nodes, and Gmail OAuth2 credentials in the email node.
4. Create a Notion data source with title **Skill**; numbers **Frequency**, **Demand**, **Estimated Hours**; select **Priority** (High/Medium/Low); status **Status** (To Learn/In Progress/Completed); rich text **Reason**, **Learning Topics**, **Practical Exercise**, **Learning Objective**; URL **Resource**; date **Last Updated**. Replace the placeholder data source ID in both Notion nodes.
5. Edit Candidate Profile and the extraction prompt to reflect the intended candidate; replace the recipient email. Enable Return All in Get Existing Skills if needed to cover a larger tracker.
6. Use the manual trigger for permitted retrieval and testing. Enable a recurring schedule only after confirming source permission and verifying the intended weekday, timezone and credential availability.

## Limitations and responsible use
- Automated access permission for the HireMeTech endpoint is not confirmed; the weekly trigger remains inactive. The export stores a weekly 09:00 setting but does not explicitly store the weekday. Local n8n must be running for scheduled execution.
- Six listings were analyzed, including two similar deep-learning postings that may be near-duplicates. Exact duplicates are filtered, but near-duplicates can bias counts. Some source listings lack usable descriptions, and the sample may vary.
- Eligibility and skill extraction are AI estimates, not definitive assessments. Some extracted labels may be nontechnical, and generated resource links and learning time estimates require review.
- Existing Notion records are skipped rather than refreshed; the duplicate check is based on exact normalized names among retrieved pages. Synonyms and concurrent executions are not fully handled.
- The shared JSON removes credential references, private destination IDs, email and selected personal profile details. It has not been re-imported or executed after sanitization; the original workflow was tested. Screenshots of outputs are from earlier successful component tests; the workflow image is the final architecture.
