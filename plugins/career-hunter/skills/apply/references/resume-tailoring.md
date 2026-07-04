# Per-JD resume tailoring

Optional step, gated by `config.json`'s `resume_tailoring_mode`. This generates
a **new** resume file for a specific job — reordering and rewording the base
resume's real content to mirror the JD's language — as opposed to variant
selection (`ats-playbook.md`), which only *picks among already-written* resumes.
The two are complementary: tailoring produces the file, variant selection would
otherwise have chosen the closest stored one.

**Only run this when `resume_tailoring_mode` is `"top-picks"` or `"all"`.**
It's slower and costs more than variant selection, so:

- `"off"` (default) — never tailor; variant selection only.
- `"top-picks"` — tailor only the run's highest-scoring matches, up to
  `resume_tailoring_cap_per_run` (config default: 3). Everything else uses
  variant selection.
- `"all"` — tailor every application. Only sensible with a low `daily_cap`.

## Truthfulness guardrail (absolute, no exceptions)

Tailoring **rewrites presentation, never invents content**:

- Reorder bullets and skills to put JD-relevant items first.
- Reword phrasing to mirror the JD's terminology for something the resume
  already says (e.g. "usage-tracking pipelines" → "telemetry pipelines" if
  that's the JD's term for the same work).
- Adjust which existing achievements the summary leads with.
- **Never** add a skill, tool, employer, title, date, degree, or certification
  that isn't already in the base resume. Never change numbers (years of
  experience, team size, metrics) to fit a JD's ask. If the JD wants something
  genuinely absent from the resume, tailoring can't fix that — apply anyway on
  overall fit, or skip per the normal scoring rules.
- Keep the same overall length and format (don't turn one page into two).

## Storage convention

Save tailored files under the **workspace root** (the folder setup ran in),
mirroring how the owner already organizes saved applications by hand:

```
<Company>/<Job Title>/<base resume filename>
```

Sanitize `Company` and `Job Title` for filesystem use (strip `/ \ : * ? " < > |`,
trim trailing periods/spaces). Use the exact base resume filename from the
profile's default variant (e.g. `Jane_Doe_Resume.pdf`) so every tailored copy
is named consistently. If a tailored file already exists at that path (re-run
of a previously tailored job), overwrite it — the JD didn't change, only
re-tailor if the JD text changed since last time.

## Producing the file

1. Copy the base resume to the target path above; work only on the copy.
2. If the base is a `.docx`: unpack → edit only the summary/skills-section text
   runs per the guardrail above → repack. (See the `docx` skill if installed;
   otherwise edit the XML directly — `word/document.xml` inside the zip.)
3. Convert to PDF (most ATSs parse PDF more reliably than docx) using whichever
   tool is actually present — check before assuming:
   - **LibreOffice** (`soffice --headless --convert-to pdf`) if installed —
     works cross-platform, prefer this first.
   - **Microsoft Word via AppleScript** (macOS) if LibreOffice isn't available:
     `open` the docx, `save as ... file format format PDF`, close. Word's
     AppleScript bridge can hang on a cold launch — if the first attempt times
     out, retry once against the now-open document before giving up.
   - **Neither available:** keep the tailored `.docx` and flag it in the run
     summary — most ATSs accept docx too, just less reliably than PDF.
4. Sanity-check the output: same page count as the base resume (a tailoring
   edit should never add/drop a page). If it doesn't match, don't use the
   file — fall back to variant selection for this job and flag it.
5. Use this file for the application's resume upload/selection step in place
   of whatever variant selection would have picked.

## Logging

Record the tailored file's path in the tracker's **Additional** column (Q per
`tracker-schema.md`'s default layout — re-read the actual header row and map by
name), e.g. `Resume: Acme Corp/Senior Data Engineer/Jane_Doe_Resume.pdf`. Also
note in the Notes column that this application used a tailored resume, not a
standing variant, so the owner can tell them apart later.

## LinkedIn Easy Apply specifics

A newly tailored file isn't in LinkedIn's stored-resume list yet, so
`file_upload` needs a file the user has shared with the session — a local
filesystem path alone will be rejected even with folder/workspace access
granted. Two ways to actually get it onto the form field:

- **Preferred, keeps the run unattended:** if the tailored file is reachable
  from an "uploads"/"outputs" folder the current session already has share
  access to (check what's available before assuming), `file_upload` works
  directly — use it.
- **Otherwise:** this one step needs the user. Pause with the exact file path
  and ask them to either attach it to the chat (then retry the upload) or use
  the OS file picker (Attach/Upload button → the picker's "go to folder"
  shortcut, e.g. Cmd+Shift+G on macOS, pasting the path). This is the only
  manual step in an otherwise `auto`-mode run — say so plainly in the summary
  rather than silently downgrading to variant selection.
- Once a tailored file has been uploaded to LinkedIn once, it appears in the
  stored-resume list for future applications — note this to the user so they
  understand later runs against similar roles may not need the manual step.
