# Job Application Pipeline

Multi-agent system: paste a job posting into Slack → get back a fit score,
a tailored CV, a tailored cover letter, and a Slack notification — fully
unattended, with results logged to Google Sheets for long-term market-gap
analysis.

## How it works

```
[You paste job text in Slack]
            │
   slack_listener.py  (Socket Mode — always-on via launchd)
            │
            ▼
   run_pipeline.py → process_job_posting()
            │
   Agent 1 — fit_scorer.py  (Haiku mechanical pass + Sonnet judgment pass)
            │
   ┌────────┴────────┐
   │ hard filter hit  │──► Sheets row (status=skip, skip_type=hard_filter)
   └────────┬────────┘
            │ scored
   ┌────────┴─────────────────────────┐
   │ score < 55 / domain < 30  (skip) │──► Sheets row (status=skip)
   │ score 55-69               (hold) │──► Slack ping ──► Sheets row (status=hold)
   │ score ≥ 70              (apply)  │──► continue below
   └────────┬─────────────────────────┘
            ▼
   Agent 2 ↔ Agent 1  — cv_improver.py / fit_scorer.py (rescore loop, max 2 passes)
   Generalizable edits → data/master_cv.md (with timestamped backup)
   Job-specific edits  → outputs/<job_id>/
            │
            ▼
   Agent 3 ↔ Agent 4 — cover_letter_writer.py / cover_letter_scorer.py
   (uses data/cover_letter_rubric.md, max 2 passes)
            │
            ▼
   file_generator.py → outputs/<id>_<Company>_<Role>/CV.docx + CoverLetter.docx
            │
            ▼
   sheets_logger.py  → appends row to Google Sheet
   slack_notifier.py → posts result with file paths, score, gaps
```

The flow

Slack message
    → slack_listener.py
    → run_pipeline.py
    → pipeline.py (orchestrator)
         → fit_scorer.py        [Agent 1 — score the job]
         → cv_improver.py       [Agent 2 — tailor CV]
         → fit_scorer.py        [Agent 3 — rescore after CV edit]
         → cover_letter_writer.py [Agent 4 — write cover letter]
         → cover_letter_scorer.py [Agent 5 — score the letter]
         → file_generator.py    [render .docx files]
         → sheets_logger.py     [log to Google Sheet]
         → slack_notifier.py    [notify in Slack]
