# Tracker database schema

The tracker page (`assets/tracker.html`) reads these collections. Claude writes only the fields marked **scout**; everything else belongs to the user.

## settings/main
The user's settings, same keys as `settings.example.yaml` (snake_case). Written at setup and when the user asks to change a setting. The page reads `locations`, `pay`, `search.titles`, `search.field`, `search.seniority`, `search.focus_primary` and `run.schedule_text` for its labels, regions and pay conversion.

## roles/<id> — one per role
**scout** (written once, on `set`):

| Field | Type | Notes |
|---|---|---|
| company | string | |
| role | string | Job title |
| url | string | Must start with `https://` |
| fit | number 1–5 | |
| status | string | `"To review"` |
| pay | string | Posted pay with currency prefix and unit if not annual (`CA$85–100/hr`, `£550/day`), or `"Not posted"` |
| payVsFloor | string | e.g. "Meets target", "Top of range clears target", "Unknown" |
| location | string | e.g. "Remote Canada", "Vancouver hybrid (2 days/wk)", "Dubai, UAE · on-site (relocation)" |
| level | string | e.g. "Director", "Manager", "Senior", "Graduate" |
| employmentType | string | "Full-time", "Part-time", "Contract", "Contract-to-hire", "Temporary" or "Internship" |
| contractLength | string or null | Contracts only, e.g. "6 months, extendable" |
| why | string | One sentence tied to the user's background |
| gaps | string | One sentence |
| found | "YYYY-MM-DD" | Today |
| posted | "YYYY-MM-DD" or null | |
| next | string | Short next step |
| applied | null | |
| contact | null | |
| source | string | "Job alert", "Dice", "ZipRecruiter", "Indeed" or "Web" |

**scout** (later updates only): `linkStatus` (`open|closed|changed`), `linkChecked` (YYYY-MM-DD), `prep` (below).

**user**: status (`To review`, `Shortlisted`, `Applied`, `Recruiter screen`, `Interviewing`, `Offer`, `Rejected`, `Passed`), applied, followUp, notes, contacts, stages, referral, referralStatus, resumeUsed, hidden, hiddenAt, and link fields.

### prep
`{stage, updated, brief, loop, focus, questions: [{q, storyId, tip}] (8–12), study: [{topic, url}] (4–8), askThem: [string] (6–8), pay, sources: [{title, url}]}`
- brief: 4–6 sentences (what the employer does and for whom, size/stage, leadership, recent news, current priorities relevant to the user's focus, what the role owns).
- loop: likely stages and formats; say when unconfirmed and give the typical loop for the level.
- focus: 3–5 sentences on what to emphasise and which gaps to get ahead of.
- pay: posted range or what's known, the user's target, one line on leverage.

## stories/<id> — STAR story bank
`{title, theme, order, questions: [string], prompts: [{q, a}], answersDone, answersAt, situation, task, action, result, lesson, gaps, processedAt, status}`
status: `Needs your input` → `Draft` (scout) → `Ready` (user only).

## meta/status
`{lastRun, note}` — shown as "Job scout last ran".

## meta/questions
`{items: [{q, tip, storyId}]}` — general practice questions.

## recruiters/<id>
User-only recruiter log. Claude never writes here.

## updates/<id>
Inbox highlights (optional step): `{company, role, roleId, type, summary, emailDate, gmailUrl}`.
