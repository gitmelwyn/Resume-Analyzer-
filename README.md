# Project Portfolio

Live web apps I have designed and built. Each project below links to the running
website. **Source code is kept in private repositories** — this public portfolio
contains only descriptions, screenshots and links to the live apps.

---

## Resume Analyzer

**Live app:** <https://resume-analyzer-melwyn.vercel.app>

A recruiter screening workspace that compares a company's requirement sheet with
an applicant sheet and suggests **Accept**, **Review** or **Decline** for every
applicant. The recruiter reviews the evidence, records the final decision and
writes a note for every override.

### What it does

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
- Ranks applicants in a results table with filters, sorting and `.xlsx` export.
- Shows a requirement-by-requirement comparison, gaps, up to three interview
  questions, and an override form that keeps the original AI suggestion visible.
  Overrides persist and appear in the export.
- Works on laptop and phone.

### Screenshots

| Upload and recent runs | Ranked results |
| --- | --- |
| <img src="screenshots/resume-upload-desktop.png" width="480" alt="Resume Analyzer upload page with two file cards and recent runs"> | <img src="screenshots/resume-results-desktop.png" width="480" alt="Resume Analyzer results table showing ranked applicants and decisions"> |

| Applicant comparison | Phone view |
| --- | --- |
| <img src="screenshots/resume-applicant-desktop.png" width="480" alt="Resume Analyzer applicant page with requirement evidence, gaps, interview questions and override form"> | <img src="screenshots/resume-results-phone.png" width="200" alt="Resume Analyzer results on a phone"> |

### Built with

Python, Flask, pandas, openpyxl, Firebase Firestore (server-side REST with a
service account), Google Gemini API (free tier) for judging, plain HTML/CSS/JS,
deployed on Vercel.

Sample applicants in the screenshots are fictional.

---

## Moolya — Bengaluru Property Price Guide

**Live app:** <https://moolya-sepia.vercel.app>

An interactive guide to indicative house and land price ranges across Bengaluru.
Explore neighbourhoods on a map, compare localities, check Kaveri guidance
values and estimate quick-sale, fair and high prices.

### Screenshots

| Home and sign-in | Phone view |
| --- | --- |
| <img src="screenshots/moolya-home-desktop.png" width="560" alt="Moolya landing page with sign-in form"> | <img src="screenshots/moolya-home-phone.png" width="200" alt="Moolya on a phone"> |

### Built with

Vite web app, Firebase Firestore, interactive OpenStreetMap, deployed on Vercel.
