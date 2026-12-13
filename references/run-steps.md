# Run steps

`S` below means the loaded settings (`settings/main`). Today's date is in the user's local time zone (ask once, or infer from `profile.home_city`).

## 1. Existing roles

`db_list` collection `roles`, limit 1000, follow `nextCursor`. Keep for each: id, company, role, url, status, linkStatus, linkChecked, prep, followUp, version. Roles with status `Passed` or `Rejected`, or `linkStatus` `closed` or `changed`, still count as existing: never add them again.

## 2. Sources

Run only sources with `on: true`. Load each connector's tools with a tool search; if a connector is not connected, skip it and say so in the report.

### Job alert emails in Gmail (read-only)
`search_threads` with query `(from:A OR from:B …) newer_than:<lookback_days>d` built from `S.sources.gmail_alerts.senders`, then `get_thread` on each. An alert can list several roles. For each role that looks like a fit by title, company and location, search the web for the company's own careers or ATS posting; use the alert's job link only if you find nothing better.

Build queries from `S.search.titles` (or the preset's titles for the user's field and seniority) and the employment types in `S.search.employment_types`. Search full-time and contract separately when both are wanted.

### Dice (tech roles only)
4–6 `search_jobs` calls, one per `S.sources.dice.keywords` entry (default: the user's titles): `workplace_types ["Remote"]`, `employment_types` mapped from `S.search.employment_types` (`FULLTIME`, `CONTRACTS`, `PARTTIME`), `jobs_per_page 25`, `posted_date "SEVEN"`, `sort "datePosted"`. Request only valid `fields` (e.g. `guid`, `title`, `companyName`, `salary`, `jobLocation.displayName`, `postedDate`, `detailsPageUrl`). Add one remote search with `location` = `S.profile.home_country`, and one search per `local_searches` entry (`"City | Hybrid, On-Site"`). For promising matches (right seniority, pay above floor, focus match) call `get_job_details` with the `guid` and read where it can be done from, its pay (note any home-country range) and its scope.

### ZipRecruiter
`search_jobs` only. One call per `S.sources.ziprecruiter.roles` entry (default: the user's titles) with `country_admin_code` = `S.sources.ziprecruiter.country` (default: the home country's ISO code), `location_types ["REMOTE"]`, `employment_types` mapped from `S.search.employment_types` (`FULL_TIME`, `CONTRACT`, `CONTRACT_TO_HIRE`, `PART_TIME`, `TEMPORARY`, `INTERNSHIP`), `max_posted_minutes_ago` = 1440 × min(7, max_posting_age_days). Plus one call per `local_searches` entry. Results are noisy: skip anything outside the user's field, titles and seniority. For the link, use the employer URL embedded in the base64 `match_token` (Workday, Greenhouse, Lever, careers URL; drop a trailing `/apply`) when present.

### Indeed
If on, one `search_jobs` per query; treat like ZipRecruiter.

### Web
5–8 searches (standard mode; extended only when thin). Build them from titles × primary focus × top locations (add "contract" for contract searches), plus `S.sources.web.queries`, the boards in `S.sources.web.boards` (default: the field preset's boards), and the careers pages of `S.sources.web.companies` and `S.search.watch_companies`.

### International market
If `S.sources.international.on`, 4–6 searches from its `queries`, `boards` and `companies`. Apply its `skip` rules. Skip recruiter posts that hide the employer unless clearly a strong fit. For roles with no posted pay, add a typical range if a salary guide in your results gives one, e.g. `Not posted (typically AED 50–70K/month, tax-free)`.

## 3. Verify each candidate

WebFetch the posting. Confirm title, location, pay, posting date, and that it is open: the page itself loads and shows the role with no "removed", "closed", "no longer accepting", or 404. Search snippets and aggregator pages are often stale. A cached copy of a page (the fetch says "stored copy" with an old date) is not proof it's open today.

## 4. Filter

Skip a role if any of these is true:
- Same company and essentially the same title as an existing role.
- Company is `S.profile.current_employer` or in `S.search.exclude_companies`.
- Wrong seniority for `S.search.seniority` (see field-presets.md), or matches `S.search.skip`.
- Employment type not in `S.search.employment_types`, or a contract shorter than `S.search.contract_length_min_months`.
- Requires a licence or registration not in `S.profile.licences` (when the posting says it's mandatory).
- Location matches no entry in `S.locations` (match words against the posting's location; check `kind`: remote vs hybrid/onsite). If `S.other_locations` is `remote-only`, a role elsewhere is allowed only if the posting clearly allows fully remote work from a listed place; write its location as e.g. `Remote Canada (listed as Toronto)`.
- Posted or reposted more than `S.search.max_posting_age_days` ago.
- Pay below the floors. Take the posted top of range; if it's hourly, check `S.pay.hourly_floor` and annualize with `S.pay.hours_per_year`; if it's a day rate, check `S.pay.day_rate_floor` and annualize with `S.pay.days_per_year`; monthly × 12. Convert to `S.pay.currency` with `S.pay.fx` (AED via USD at 3.6725 unless set) and compare with `S.pay.floor`. For sales roles posting base + commission, compare `base` or `OTE` per `S.pay.compare_sales_on`.
- No posted pay and `S.pay.allow_unposted` is false.
- Requires a language not in `S.search.languages`, or travel above `S.search.max_travel`.
- You cannot confirm it is open.

## 5. Score fit (1–5)

- **5**: title and seniority, primary focus, the user's #1 location, employment type and pay all match.
- **4**: one minor gap (relocation counts as one gap; secondary focus instead of primary; a contract-to-hire when full-time is preferred).
- **3**: a notable gap (pay unknown, lower-ranked location, lighter focus, shorter contract than ideal).
- **2**: a major gap (needs a work visa per `profile.needs_sponsorship_in`, pay well under target, stretch title).
- **1**: don't add.

## 6. Write new roles

`db_write` with one `set` op per role (≤ 20 ops per call) at `roles/<id>`, where `<id>` is a new lowercase slug of company and role (letters, digits, hyphens), checked against existing ids. Fields are listed in `tracker-schema.md`. Write pay with its currency prefix (`CA$`, `US$`, `£`, `€`, `A$`, `AED`) and its unit when not annual (`/hr`, `/day`, `/month`), e.g. `CA$85–100/hr`, so the page can annualize and convert it. For sales roles write base and OTE, e.g. `US$120K base, US$240K OTE`. Say "tax-free" where a location has `tax_free: true`. Set `employmentType` and, for contracts, `contractLength`. Then `db_list` (or `db_get` each) to confirm they are there.

## 7. Link check (if `S.run.link_check.on`)

For roles with status `To review` or `Shortlisted`, `linkStatus` not `closed`/`changed`, a non-empty url, and `linkChecked` missing or older than `recheck_days`: fetch the url, oldest first, up to `max_per_run`.
- `closed` only on clear evidence from the posting page: 404/410, "job not found", "removed", "no longer accepting", "position filled", or a redirect to the job list with an error flag.
- `changed` if the page now shows a different job title.
- `open` if it loads and shows the same role.
- Leave untouched if blocked (robots, login, e.g. LinkedIn), JavaScript-only, timed out, a bot check, a URL too long to fetch, or a stale cached copy. Never mark closed because a fetch failed.

Write one `update` op per decided role with `ifVersion` and data `{"linkStatus": "...", "linkChecked": "YYYY-MM-DD"}`. On a version conflict, `db_get` and retry once.

## 8. Prep guides (if `S.run.prep_guides.on`)

List `stories`. For roles with status `Applied`, `Recruiter screen`, `Interviewing` or `Offer` that have no `prep`, or whose status moved to `Recruiter screen`/`Interviewing` and differs from `prep.stage`: write a guide, at most `max_per_run`, furthest stage first. Research with 6–12 searches/fetches (employer site, news from the last 6 months, leadership, team or department pages, funding or public financials, interview reports on Glassdoor/Blind/Reddit, the posting). Tailor to the field: for public-sector, health or education roles, look for the hiring panel format, union scale and required credentials. Then one `update` op with `ifVersion` and `{"prep": {...}}`; fields in `tracker-schema.md`.

## 9. Story bank (if `S.run.story_bank.on`)

For stories with `answersDone: true` and `processedAt` missing or earlier than `answersAt` (up to `max_per_run`): write situation (1–2 sentences), task (1 sentence), action (3–5 first-person sentences), result (1–2 sentences, with the user's own numbers), lesson (only if the answers give one). Use only the answers and existing story text, in the user's voice, about 2 minutes spoken. Update with `ifVersion` and only `{situation, task, action, result, lesson, gaps, processedAt, status: "Draft"}`. Never change prompts or answers; never set `Ready`.

## 10. Inbox replies (if `S.run.inbox_replies.on`)

Search Gmail (read-only) for replies about roles in the tracker within `lookback_days`: rejections, interview requests, next steps, offers, and application confirmations. For each, `set` an `updates/<id>` document (`company`, `role`, `roleId`, `type` = `rejected|interview|next-step|offer|received`, `summary`, `emailDate`, `gmailUrl`). Do not change role statuses; the user does that.

## 11. Record the run

`db_get` `meta/status`; `update` with `ifVersion` if it exists, else `set`: `{"lastRun": "<ISO time>", "note": "<roles added, links closed, guides and stories written>"}`.
