# Job Scout

A Claude skill that runs your job search in the background, in any field and at any level. It finds roles that match your settings, checks each posting is really open, scores the fit, and adds it to a tracker page you own. It handles full-time and contract work, and annual, hourly and day-rate pay. It also re-checks old links, writes interview prep guides for roles you've applied to, and turns rough notes into STAR interview stories.

It does research and record-keeping only. It never applies, emails, replies or messages anyone on your behalf.

## Who it's for

| Field preset | Examples |
|---|---|
| **Tech & product** | Software engineering, data and ML, product management, design, IT, security |
| **Business** | Sales, marketing, finance, operations, HR, consulting |
| **Healthcare & education** | Nursing and allied health, health administration, teaching, academia, research |
| **Generic** | Anything else; you set the titles, boards and filters |

Each preset sets sensible default job titles, sources, boards and filters, which you can override. For example, Dice is used only for tech roles, sales roles compare base pay or OTE, and healthcare roles check required licences.

| Seniority | Story pack and practice questions |
|---|---|
| Executive | Leading change, strategy, scaling an organization, influencing the board |
| Manager | Coaching, team delivery, conflict, hiring, under-performers |
| Individual contributor | Best work, hard problems, collaboration, ownership |
| Early career | Projects, teamwork, challenges, initiative |

## What you get

- **A tracker page** (a Claude artifact you own) with:
  - **Roles:** fit score, pay annualized and converted to your currency, full-time or contract tags, location ranked by your preferences, status, follow-ups, contacts and interview stages, an "apply next" ranking, a funnel and weekly pace, CSV export, and a recruiter log.
  - **Interview prep:** for every role you apply to, a research brief, the likely interview loop, questions mapped to your stories, and questions to ask, plus a practice mode with a 2-minute timer.
  - **Settings:** everything the scout uses, shown in one place.
- **A repeatable run** you can schedule, covering Gmail job alert emails, Dice, ZipRecruiter, Indeed and web searches, plus an optional second market such as the UAE.

## Install

1. Download this repository as a ZIP (or `git clone` it) and make sure the folder is named `job-scout`.
2. Add it as a skill:
   - **Claude (web, desktop or mobile):** zip the `job-scout` folder and upload it as a custom skill, if your plan or organization allows custom skills.
   - **Claude Code:** copy the folder to `~/.claude/skills/job-scout/` (or `.claude/skills/` in a project).
3. Connect the sources you want: Gmail (for job alert emails), ZipRecruiter, Indeed, and Dice for tech roles. All are optional.

## Set up (first run)

In a normal chat, say **"Run the job scout."** On the first run Claude asks for:

- your field, seniority and target job titles
- full-time, contract or both, and the shortest contract you'd take
- your locations in order of preference, your work authorization and any licences
- your home currency, annual target and floor, and hourly or day-rate floors if you take contracts
- your current employer to exclude, which sources to use, and whether you want prep guides and the story bank

It then creates your tracker, saves your answers in it, loads the story pack for your level, and gives you the link. Prefer files? Copy `settings.example.yaml` to `settings.yaml` beside `SKILL.md` and fill it in before the first run.

To change a setting later, just ask: *"set my hourly floor to 90"*, *"add Toronto hybrid as my second location"*, *"only show contract roles of 6 months or more"*.

## Schedule it

Create a scheduled task with the prompt in [`examples/scheduled-task-prompt.md`](examples/scheduled-task-prompt.md), for example Mon, Wed and Fri mornings. Each run sends a notification only when something is new or due.

## Settings reference

All settings and their defaults are documented in [`settings.example.yaml`](settings.example.yaml).

| Group | What it controls |
|---|---|
| `profile` | Name, current title and employer (excluded), home, experience, work authorization and visa needs, licences, summary and highlights used in "why it fits" |
| `search` | Field, seniority, titles and stretch titles, roles to skip, focus areas, industries, company stages, employment types and shortest contract, excluded and watched companies, posting age, minimum fit, roles per run, languages, travel |
| `locations` | Ranked list of places: remote, hybrid or on-site, words that identify them, relocation, tax-free |
| `pay` | Home currency, annual target and floor, hourly and day-rate floors, hours and days used to annualize, base versus OTE for sales, unposted pay, exchange rates |
| `sources` | Gmail alert senders, Dice, ZipRecruiter, Indeed, web queries, boards and companies, an optional international market |
| `stories` | Which story packs to load |
| `run` | Link check, prep guides, story bank, inbox replies, notifications, schedule label |

## Repository layout

```
job-scout/
├── SKILL.md                      # The procedure Claude follows
├── settings.example.yaml         # Every setting, documented
├── references/
│   ├── run-steps.md              # Detailed step-by-step run
│   ├── field-presets.md          # Defaults per field and seniority
│   ├── tracker-schema.md         # Database collections and fields
│   └── story-packs/              # executive, manager, ic, early-career
├── assets/tracker.html           # The tracker page template
└── examples/scheduled-task-prompt.md
```

## Privacy

Your settings, roles and stories live in your own tracker artifact, private to you until you share it. `settings.yaml` is in `.gitignore` so you don't commit your personal details by accident.

## Limits

- LinkedIn job pages block automated reading, so LinkedIn links can't be link-checked; the scout looks for the employer's own posting instead.
- Hourly and day rates are annualized with your settings (2,080 hours or 230 days by default), so treat the annual figure as a guide.
- Fit scores and research are a starting point. Check the posting before you apply.

## License

MIT
