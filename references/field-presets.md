# Field presets

At setup, the user picks a `search.field`. Use its defaults to fill any setting the user leaves empty. The user's own answers always win. Presets are starting points, not limits: a user in any field can add titles, boards or companies.

Every preset also uses the field-neutral sources: Gmail job alerts (LinkedIn, Indeed and other alert senders), ZipRecruiter, Indeed, and web search across Greenhouse, Lever, Ashby, Workday and company careers pages.

## tech-product
For software engineering, data, ML/AI, product management, design, IT, security and DevOps.

- Example titles by seniority:
  - executive: VP Engineering, Director of Engineering, Head of Product, VP Data, CTO (small companies)
  - manager: Engineering Manager, Product Manager (people lead), Design Manager, Data Science Manager
  - ic: Senior / Staff Software Engineer, Data Engineer, ML Engineer, Product Manager, Product Designer, SRE, Security Engineer
  - early-career: Junior Developer, Associate Product Manager, Graduate Data Analyst, Software Engineering Intern
- Sources: Dice **on** (tech only), ZipRecruiter on, Indeed on, web on.
- Extra boards: Wellfound (startups), Built In, Hacker News "Who is hiring", Otta/Welcome to the Jungle, Dribbble Jobs (design), Levels.fyi jobs.
- Skip by default: sales engineering and pre-sales, unless asked; mechanical, civil or electrical engineering; hardware-only roles unless the focus includes them.
- Pay notes: postings in many US states, Canadian provinces and the EU must show ranges; Levels.fyi has comparables.

## business
For sales, marketing, finance, accounting, operations, HR/people, customer success, consulting, legal and strategy.

- Example titles by seniority:
  - executive: VP Sales, CMO, CFO, VP Operations, Head of People, Managing Director
  - manager: Sales Manager, Marketing Manager, Finance Manager, Operations Manager, HR Business Partner
  - ic: Account Executive, Financial Analyst, Marketing Specialist, Operations Analyst, Recruiter, Consultant
  - early-career: Sales Development Representative, Marketing Coordinator, Junior Accountant, Business Analyst (graduate)
- Sources: Dice **off**, ZipRecruiter on, Indeed on, web on.
- Extra boards: company careers pages, industry associations (e.g. CPA bodies, HR associations), executive search firm listings for executive roles.
- Skip by default: commission-only roles, MLM/"be your own boss" postings, roles with no base pay.
- Pay notes: sales roles often post OTE (base + commission); record base and OTE separately in `pay`, and compare the floor against base unless the user says OTE.

## healthcare-education
For clinical and allied health, health administration, public health, teaching, school and university administration, research and academia.

- Example titles by seniority:
  - executive: Chief Nursing Officer, Director of Clinical Operations, Principal, Dean, Superintendent
  - manager: Nurse Manager, Clinic Manager, Department Head, Program Manager
  - ic: Registered Nurse, Physiotherapist, Pharmacist, Teacher, Lecturer, Research Associate
  - early-career: New-graduate RN, Teaching Assistant, Research Assistant, Health Care Aide
- Sources: Dice **off**, ZipRecruiter on, Indeed on, web on.
- Extra boards: public-sector and hospital career sites (health authorities, government job banks), school district boards, HigherEdJobs, Times Higher Education jobs, university HR pages.
- Skip by default: roles requiring a licence or registration the user doesn't hold (ask at setup which licences they hold and where).
- Pay notes: many roles post union scales or hourly rates; record the step range and convert hourly to annual with `pay.hours_per_year`. Shift premiums are not part of base.

## generic
No defaults. Ask the user for titles, sources, boards and skip rules at setup, and turn Dice off unless the field is tech.

## Seniority (`search.seniority`)
A list, so a user can target more than one level (e.g. `[manager, executive]`).

- **executive**: leads leaders, owns a function or business line. Skip line-manager and IC roles unless asked.
- **manager**: leads a team directly. Skip IC roles unless they include people management; skip executive roles unless asked as a stretch.
- **ic**: individual contributor. Skip people-management roles unless asked.
- **early-career**: 0–3 years of experience, graduate programmes, internships, apprenticeships. Skip roles asking for 5+ years.

Pick the story packs in `story-packs/` that match the user's seniority levels at setup.
