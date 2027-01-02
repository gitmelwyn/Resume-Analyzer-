# Resume Analyzer

Live web app I built for recruiter screening. The link below opens the running
website. **The development/source repository is private** — this public page
contains only the description, screenshots and the live link.

**Live app:** <https://resume-analyzer-melwyn.vercel.app>

---

## What it does

A recruiter screening workspace that compares a company's requirement sheet with
an applicant sheet and suggests **Accept**, **Review** or **Decline** for every
applicant. The recruiter reviews the evidence, records the final decision and
writes a note for every override.

- Upload a **company needs sheet** and an **applicant sheet** — Excel (`.xlsx`,
  `.xls`) or CSV, detected by file contents rather than extension.
- Validates both sheets before analysis (required columns, empty cells, bad
  weights, duplicate applicant IDs, empty files) and explains problems in plain
  English.
- Sends one applicant at a time to an LLM with **name, email and phone removed**,
  including PII found inside other cells. Every "met" or "partial" answer must
  quote the applicant sheet exactly.
- Scores requirements deterministically from the weights: `met`, `partial`,
  `missing` or `unclear`, with transparent decision rules for Accept, Review and
  Decline.
- Ranks applicants in a results table with instant decision filtering and sorting,
  a live applicant count, and `.xlsx` export.
- Shows a requirement-by-requirement comparison, gaps, up to three interview
  questions, and an override form with live validation that keeps the original AI
  suggestion visible. Recruiters can copy any evidence quote and move between
  applicants with on-screen buttons or arrow-key paging. Overrides persist and
  appear in the export.
- Works on laptop and phone.

## Screenshots

| Upload and recent runs | Ranked results |
| --- | --- |
| <img src="screenshots/resume-upload-desktop.png?v=2" width="480" alt="Resume Analyzer upload page with two file cards and recent runs"> | <img src="screenshots/resume-results-desktop.png?v=2" width="480" alt="Resume Analyzer results table showing ranked applicants, live count and decisions"> |

| Applicant comparison | Phone view |
| --- | --- |
| <img src="screenshots/resume-applicant-desktop.png?v=2" width="480" alt="Resume Analyzer applicant page with requirement evidence, copy-quote buttons, interview questions, override form and pager"> | <img src="screenshots/resume-results-phone.png?v=2" width="200" alt="Resume Analyzer results on a phone"> |

## Built with

Python, Flask, pandas, openpyxl, Firebase Firestore (server-side REST with a
service account), Google Gemini API (free tier) for judging, plain HTML/CSS/JS,
deployed on Vercel.

Sample applicants in the screenshots are fictional.

## Source code

The full development repository is private to protect the source code. This page
shares only the live website, screenshots and project description.
