---
title: ["Activities & skills"]
role: What I build when nobody assigns it
sign: Press P to print this sheet.
---

## Projects

### wise-code, Claude Code plugin | 10/2026 - present
Independent project, a fork of VibeWise

- Makes Claude Code teach instead of type: three {{assist levels|Hint: direction only. Pseudo: pseudocode and concepts. Full code: the agreed implementation. At Hint and Pseudo, Claude never edits your files; it reviews your changes and runs the checks.}}, you keep the design.
- My additions: lessons and quizzes, plan grilling, research with {{quotes checked by code|Every cited quote is fetched and checked against the live page before the report goes out.}}, a Codex reviewer side.
- 14 skills, a session hook, a Python CLI with tests, 50 merged PRs. Code: [github.com/UNtergas/wise-code](https://github.com/UNtergas/wise-code)

### RFP proposal scorer | 09/2026
24-hour hackathon, Frankfurt: architecture lead, team of four

- An AI reviewer for sales proposals. I designed the flow: simple rules in code catch amounts, dates and vague wording; the model (Gemini Flash) only does what rules can't, scoring seven criteria against the client's request.
- Every score must quote the proposal, and code checks that each quote really exists ({{fuzzy match|A near-exact match is kept and flagged, anything else is dropped. It guards the quote, not the judgment.}}).
- Tested on ten real public bids from the State of Michigan, with the State's own award decisions as the answer key: same ranking on {{two of three contracts|The third had hundreds of requirements, more than one read could cover, and the winning bid was a scanned image.}}, under $0.60 per bid.
- Python (FastAPI), React. Code: [github.com/UNtergas/SiviHack-2026-Team](https://github.com/UNtergas/SiviHack-2026-Team)

### Apprenticeship diary | 12/2024 - 02/2025
INSA Centre Val de Loire: 5th-year school project, planned for 2-3, done alone

- A web app to follow an apprenticeship, with three roles: the company assigns missions, the apprentice logs activities and rates their skills, the INSA tutor evaluates them.
- NestJS backend with a JWT cookie and role {{guards|Custom decorators and Nest guards check the user's role before an endpoint runs; a Next.js middleware blocks pages above the user's role.}}, Prisma, PostgreSQL; Next.js frontend; pnpm monorepo, Docker, Nginx.

### Appius, city-builder game | 10/2022 - 01/2023
INSA Centre Val de Loire: school project, team of six

- I split the tasks and gave everyone time to contribute. Three weeks before the deadline, I took the rest in hand and wrote {{about three quarters of the code|2,598 of about 3,413 lines in the final version, by git blame.}}.
- {{Core engine of the main game|The game scene's per-frame update, drawing and input, plus the world, camera and buildings. The menus and the switching between screens were a teammate's.}}: the in-game event system (calendar, game speed, fire risk and burning, housing, walkers, prefect patrols, water, house evolution), A* pathfinding for roads and walkers, immigrants who find a plot and settle, prefecture, engineer and well buildings, fire risk and water overlays.
- Engine, tuned for frame rate: {{map pre-rendered once|The ground is drawn once into one cached image; each frame shows that image at the camera position instead of redrawing every tile. Placing a building redraws only its tile on the cache.}}, only changed tiles redrawn, in 4 draw layers (ground, walkers, buildings, build preview); camera and minimap, animations, game speed control. Python. Code: [github.com/jumscrafteur/appius](https://github.com/jumscrafteur/appius/tree/legacy)

## Education

### Engineering degree, security and information technology | 2020 - 2026
INSA Centre Val de Loire

- Bourges, 2022-2026. Selective Franco-Vietnamese integrated preparatory programme in Huế, 2020-2022.

## Skills {grid}

- Languages: TypeScript, JavaScript, Python, SQL
- Backend: Node.js, Express, TSOA, NestJS, REST, OpenAPI, FastAPI
- Frontend: React, Next.js, Vite
- Data: MongoDB, TypeORM, PostgreSQL, Prisma, SQL
- Security: Authentication, RBAC, application security, Keycloak, Microsoft Entra ID
- Testing: Vitest (TDD, end-to-end), k6 load testing
- Build: Docker, GitLab CI, ESM, swc, esbuild, Node SEA, Grafana
- System: Linux (daily driver: niri, Hyprland), Bash, Git
- AI: Claude Code (plugin author: skills, hooks), Codex; code from my specs, reviewed by diff
- Spoken: English C1 (TOEIC 970/990), French B2 (DELF B2, 72.5/100), Vietnamese native
- Right to work: authorised to work in France, no sponsorship needed

## Interest {grid}
- Systems & simulation: relational Notion base for esports leagues: auto-ranking formulas, linked player/team/nation pages
- Bouldering: dyno and slab
- Philosophy: existentialism, ethics
- Music: jazz to RnB to Pop, and I like guitar
