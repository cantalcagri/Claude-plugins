# Career Hunter

End-to-end job-search automation for Claude. Interview once, then let Claude
hunt matching roles, submit applications in your name, and keep a Google Sheets
tracker in sync with your Gmail — for any role type (data engineer, security
engineer, PM, designer…), tuned to your titles, salary floor, location, and
work-authorization answers.

## What's inside

| Skill | Invoke with | What it does |
|---|---|---|
| **setup** | "set up career hunter" | Guided interview → generates your personal `career-profile.md`, creates the Google Sheets tracker from scratch, configures caps/schedule/notifications, and asks the key safety question: fully-automatic submission, or review-each-application-before-submit. |
| **apply** | "run the job hunt" | Searches LinkedIn Jobs, Indeed, and Greenhouse/Lever/Ashby boards for roles matching your profile, scores them, picks your best-matching resume variant if you have more than one, fills and submits applications (honoring your submission mode), logs every one to the tracker (including which resume was used), and reports a summary. |
| **sync** | "sync my job search" | Scans Gmail since the last sync for confirmations, rejections, interview invites, and engaged recruiter threads; appends/updates tracker rows; creates a calendar event for each confirmed interview; and pushes a notification when an interview lands. |

## Requirements

- **Claude desktop app** with the **Claude-in-Chrome extension** connected
  (all form-filling and sheet edits happen in your own Chrome, with your own
  logged-in sessions).
- **Gmail**, **Google Drive**, and **Google Calendar** connectors enabled.
- A resume PDF.

> Installing the plugin only adds the skills — it can't turn connectors on for
> you. The first time you run **"set up career hunter,"** setup checks that
> Gmail, Drive, and Calendar are connected and tells you exactly what's missing
> before continuing.

## Quick start

1. Install the plugin (see the marketplace README for terminal vs. desktop steps),
   then **restart Claude Code / reload the desktop app** so the skills register.
2. Open or create a folder to use as your job-search workspace and say
   **"set up career hunter"** — always run setup **first**; the other skills depend
   on the profile and config it creates and will redirect you here if they're missing.
3. Answer the interview (role, titles, salary, location, work auth, EEO defaults,
   submission mode). Setup creates:
   - `career-profile.md` — your answers; edit it by hand any time
   - `career-hunter-state/` — config and run state
   - a `Job_Search_Tracker` Google Sheet with **Applications, Interview Notes,
     Contacts, and Dashboard** tabs
4. Say **"run the job hunt"** to apply, **"sync my job search"** to reconcile
   Gmail with the tracker — or let setup schedule both.

## Safety model

- Every form answer comes from `career-profile.md` or your resume — nothing is
  ever invented. Unanswerable questions mean the application is skipped and
  flagged, never guessed.
- SSN/DOB/government IDs are never entered. Assessments and video interviews
  are never started. Captchas are never solved. Passwords are never typed —
  only "Continue with Google" SSO, and only if you allowed it in setup.
- "Review before submit" mode keeps a human click on every submission.
- Applications are sent in your name: even in fully-automatic mode, you own the
  results. Check the tracker and summaries regularly.

## Multiple resumes

If you have more than one tailored resume (e.g. one leading with streaming/Kafka
experience, one leading with AI/LLM work), list them all during setup. Apply
scores each job against your variants' tags and picks the closest match,
falling back to your designated default when nothing fits well — so a
strong-fit role doesn't go out with whichever resume happens to be cached from
your last application. You can add a new variant any time by editing the Resume
variants table in `career-profile.md`.

## Per-job resume tailoring (optional)

Beyond picking among your existing variants, apply can also generate a **new**
resume tailored to a specific JD — reordering and rewording your real
experience to mirror the posting's language, never inventing anything (see
`skills/apply/references/resume-tailoring.md` for the exact guardrails). Each
tailored file is saved to `<Company>/<Job Title>/` in your workspace, so your
folder ends up organized the same way as if you'd tailored and filed each one
by hand.

This is off by default (`resume_tailoring_mode: "off"` — variant selection
only) because it's slower and needs a local docx→PDF tool (LibreOffice, or
Microsoft Word on macOS). Turn it on during setup, or edit
`career-hunter-state/config.json` directly:

- `"top-picks"` — tailor only your best-scoring matches each run (capped, default 3)
- `"all"` — tailor every application

## Changelog

- **0.3.0** — Two additions to how apply handles resumes:
  - **Multiple resumes:** score-and-select the best-matching variant per job
    instead of assuming a single resume file, including on LinkedIn Easy Apply
    where a previously-uploaded resume otherwise stays cached and gets reused
    by default.
  - **Per-job tailoring (optional, off by default):** generate a new resume for
    a specific JD — reorder/reword real content only, never invent — and file
    it under `<Company>/<Job Title>/` in the workspace.
  Both log which resume was used per application (tracker Notes/Additional columns).
- **0.2.0** — See prior release notes.
