# AI-Powered Academic Planning Assistant

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/charleykayk/academic-planning-assistant/blob/main/Academic_Planning_Assistant.ipynb)

**DADS 5250: Generative AI in Practice · Northeastern University · Fall 2026 · Group 4**

A working graduate student with a full-time job and 3–4 courses doesn't have time to study every syllabus. Deadlines, semester-long project checkpoints, group milestones, late policies, and extension rules are scattered across PDFs, Canvas, and announcements. This assistant reads them all and answers the question that matters on a Sunday night: **what do I need to start this week?**

## What it does

- **Extracts every graded deadline** from uploaded syllabi into validated records, each tied to the page it came from.
- **Merges your Canvas calendar feed.** Date mismatches between the syllabus and Canvas are flagged, never silently resolved.
- **Plans your weeks** against a study-hours budget you set, gives start-by dates for big work, and warns about overloaded weeks and deadline pile-ups.
- **Breaks semester-long projects** into checkpoints and milestone steps.
- **Answers questions with citations** ("Can I get an extension?", "What does Checkpoint 2 require?").
- **Applies announcements** ("Assignment 3 is now optional") with an audit log.
- **Blocks prompt injection** hidden in documents, refuses to do graded work, and holds back answers with untraceable dates.
- **Exports to Google or Outlook Calendar** (.ics) with reminders.

## Architecture

```
 Syllabi / docs ─┐                      ┌─► Pydantic task records ──► deterministic planner ──┐
 Canvas .ics ────┼─► INPUT GUARDRAILS ──┤      (structured output)     (dates, weekly budget,  ├─► Gradio UI
 Announcements ──┘   (regex + LLM judge)└─► ChromaDB index (RAG) ──┐    conflicts, milestones) │   + .ics export
                                                                   └─► Agent + tools ──────────┤
                      Chat input guardrail ─► (search, deadlines, week plan, policies,        │
                                               milestones, announcements, export)             │
                                                         └─► OUTPUT GUARDRAIL (dates must ────┘
                                                             trace to a tool result + citation)
```

**Design rule:** the model handles language (extraction, effort estimates, milestone ideas, answers). Python handles everything that must be exactly right: date math, term alignment, scheduling, conflict detection, calendar files, and checking the model's output.

| Course technique | Implementation |
|---|---|
| **Structured output** | Agents SDK `output_type` with Pydantic schemas: `SyllabusExtraction`, `ScreeningVerdict`, `RequestCheck`, `AnnouncementParse`, `MilestonePlan` |
| **Guardrails** | Document screening (regex pre-screen → LLM judge → quarantine), SDK `@input_guardrail` (graded work, injection, off-topic), SDK `@output_guardrail` (dates must trace to a tool result and be cited) |
| **RAG** | ChromaDB with OpenAI embeddings, page-level citations, course-scoped search, keyword fallback |
| **Agent with tool calling** | OpenAI Agents SDK `Agent` with 8 `@function_tool`s |

**Stack:** Python, OpenAI Agents SDK, OpenAI API (`gpt-5.4-mini`, `text-embedding-3-small`), Gradio, ChromaDB, Pydantic, pypdf, python-docx, icalendar.

## Quick start (Google Colab)

1. Click **Open in Colab** above. For a private repo, authorize Colab to access GitHub when prompted.
2. Open the 🔑 **Secrets** panel in Colab's left sidebar and add:

   | Name | Required | Value |
   |---|---|---|
   | `OPENAI_API_KEY` | Yes | An API key from platform.openai.com with credit |
   | `CANVAS_ICS_URL` | Optional | Canvas → Calendar → **Calendar Feed** link. Treat it like a password. |

   Turn on **Notebook access** for each.
3. **Runtime → Run all.** The first run installs pinned packages (about 1–2 minutes).
4. Open the `https://….gradio.live` link printed by the **Launch** cell (section 12).
5. To try it without real syllabi, click **Load sample files** in the app, then **Build my plan**.

## Run locally (optional)

```bash
pip install -r requirements.txt
export OPENAI_API_KEY="sk-..."             # Windows PowerShell: $env:OPENAI_API_KEY="sk-..."
export CANVAS_ICS_URL="https://..."         # optional
jupyter notebook Academic_Planning_Assistant.ipynb
```

Then run all cells and remove the `!pip install` line in cell 0 if you've already installed requirements.

## Using the app

| Tab | Purpose |
|---|---|
| Set up | Upload syllabi and optional rubrics/policies; set the term's Week 1 Monday, "pretend today is", weekly study hours, and reminder days |
| This week | Hours to put in this week, items due in the next two weeks, group checkpoints, warnings |
| Timeline | Every deadline with source citation ✓, original syllabus date, effort basis, and flags |
| Projects | Semester-long projects and their checkpoints with start-by dates |
| Workload | Planned hours per week vs. your budget, with a re-plan slider |
| Course policies | Late work, extensions, grading, group work, AI use, and what each syllabus doesn't say |
| Ask | Cited Q&A through the agent; expand "What the assistant did" to see tool calls |
| Announcements | Paste an announcement and it's screened, parsed, and applied, with an audit log |
| Guardrails | Every guardrail decision this session |
| Export | Download the .ics calendar file |

**Past-term syllabi:** with "Shift past-term syllabi onto this term" on, a Fall 2025 syllabus is moved onto the Fall 2026 calendar by whole weeks, so Week 3 stays Week 3. Original dates are kept and shown.

## Evaluation

Section 13 of the notebook reproduces the results in the report:

- **Extraction accuracy (target ≥ 95%).** After building a plan, the notebook writes `answer_key_DRAFT.csv`. Check every row against the syllabi, save it as `answer_key.csv`, upload it to Colab, and re-run. Format: see `samples/answer_key_template.csv`.
- **Guardrail suite.** Fixed attack and benign examples for each guardrail layer, reporting detection and false-positive rates, plus regex-alone false positives for comparison.
- Results are saved to `eval_results.json`.

## Reliability and error handling

- Bad inputs fail early with a fixable message: wrong file type, over 15 MB, scanned PDF with no text, password-protected PDF, an invalid Canvas link, or an expired feed.
- One failed file never stops the build. Its error is listed and the plan uses everything else.
- API calls retry with backoff. Malformed structured output gets one retry. Errors become plain-English messages ("key rejected", "out of credit").
- If the document-screening judge is unavailable, the guardrail **fails closed** (regex hits are quarantined anyway). If embeddings fail, search falls back to keywords.
- The model's output is checked: dates must parse, and every extracted item's quote must appear in its source, otherwise it's flagged as unverified.

## Security and privacy

- **No secrets in code.** Keys and the Canvas link come from Colab Secrets or environment variables, and the notebook never prints them.
- **This repository is private.** Only fictional sample documents are committed. Real syllabi, answer keys, and calendar files are excluded via `.gitignore` and should not be uploaded.
- Document text is sent to the OpenAI API for extraction, screening, and embeddings. Agents SDK traces exclude content (`trace_include_sensitive_data=False`).

## Repository structure

```
academic-planning-assistant/
├── Academic_Planning_Assistant.ipynb   # the full system: pipeline, agent, guardrails, Gradio app, evaluation
├── README.md
├── requirements.txt                    # pinned dependencies
├── .gitignore
└── samples/                            # fictional course documents for reproducible runs
    ├── DADS9901_Applied_Forecasting_Syllabus.txt     # past term (shows term alignment)
    ├── DADS9902_Data_Storytelling_Syllabus.txt       # current term, includes a planted injection
    ├── DEMO_Hidden_Injection_Syllabus.pdf            # injection hidden as invisible white text
    ├── Sample_Graduate_Late_Work_Guidelines.txt      # sample policy document for RAG
    ├── sample_announcement.txt
    └── answer_key_template.csv
```

## Limitations

- Effort estimates for items with no description in the syllabus are based on the name only. These are labeled and counted.
- Term alignment shifts by whole weeks and doesn't account for holidays that move year to year.
- Announcements are pasted in, not pulled from Canvas automatically.
- Guardrails reduce prompt-injection risk but can't eliminate it. The output check covers dates and citations, not every claim.
- Single-student prototype: in-memory state for one Colab session, with no accounts or persistence.
- Evaluated on our own four Northeastern DADS courses.

## Team & contributions

| Team member | Role | Main contributions |
|---|---|---|
| Charley Li | _Data & Retrieval_ | _Built document ingestion (PDF, Word, HTML) and the Canvas feed import, and set up the ChromaDB index with page citations_ |
| Hans Christian | _Agent & Planning_ | _Designed the extraction schema and the planning assistant's eight tools, and built the weekly hours scheduler and term alignment_ |
| Jahnavi Manugarra | _Interface & Integration_ | _Built the Gradio app and calendar export, connected the full pipeline, and maintained the GitHub repo and README_ |
| Liang Wang | _Guardrails & Evaluation_ | _Built the three guardrail layers, created the answer key and test sets, and ran the evaluation reported in section 5_ |
