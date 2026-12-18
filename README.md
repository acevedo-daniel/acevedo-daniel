# Daniel Acevedo

**Software Developer · Backend & Web Systems**

Since late 2025, I’ve built WhatsApp automations and internal tools for small businesses as an independent developer. In 2026, I also tutored students in Databases (SQL), Algorithms, and Programming at UTN FRRe.

I hold a University Technician in Programming degree and study Information Systems Engineering at UTN FRRe.

I work mainly with **TypeScript, Node.js, and PostgreSQL**. I like finding the rules behind everyday tasks, from how a parking lot handles its last available spot to how a tutoring program corrects an hour balance.

## Selected work

### [parkcore](https://github.com/acevedo-daniel/parkcore)

A parking operations demo for independent owners. Each stay keeps the rate in effect at check-in, even if the owner changes prices before checkout.

I used serializable transactions and PostgreSQL constraints to prevent simultaneous check-ins from exceeding capacity or admitting the same vehicle twice. The React app uses TypeScript types generated from OpenAPI. CI checks that the types and contract stay in sync.

**TypeScript · Node.js · Express · PostgreSQL · Prisma · OpenAPI · React · Playwright**

[Live demo](https://parkcore-app.vercel.app/) · [Repository](https://github.com/acevedo-daniel/parkcore)

### [dms-demo](https://github.com/acevedo-daniel/dms-demo)

A dental practice demo built with fictional patient records. The schedule checks for overlapping appointments across the entire practice, even when different chairs are selected.

I used a fixed clock and seeded data so each test run starts from the same schedule. Playwright runs end-to-end tests and automated WCAG 2.1 AA checks on the main views.

**TypeScript · Next.js · PostgreSQL · Drizzle · Better Auth · Vitest · Playwright**

[Live demo](https://dms-showcase.vercel.app/) · [Repository](https://github.com/acevedo-daniel/dms-demo)

### [caffeine-lane](https://github.com/acevedo-daniel/caffeine-lane)

A bilingual journal about café racer builds, workshop techniques, and motorcycle reviews. It started as a team project at Informatorio. I later rebuilt it independently with server-rendered Django pages.

PostgreSQL full-text search ranks articles by relevance. Readers can reply to comments, and moderators can hide comments that need review.

**Python · Django · PostgreSQL · Tailwind CSS · Pytest · Playwright**

[Live demo](https://caffeine-lane.vercel.app/) · [Repository](https://github.com/acevedo-daniel/caffeine-lane)

## Working on

### [sgta](https://github.com/SGTA-UTN-FRRe/sgta)

I’m the main code contributor to a community project I’m building with classmates for the Tutorías team at UTN FRRe. We’re working toward our first release.

Tutor hour balances come from a ledger. Each correction adds an entry, keeping the original record intact. Administrators review consultations imported from Google Sheets before adding them to the permanent records.

**TypeScript · Next.js · PostgreSQL · Drizzle · Better Auth · Testcontainers · Playwright**

## Tooling & workflows

- **[engineering-playbook](https://github.com/acevedo-daniel/engineering-playbook)** brings together 11 reusable skills for coding agents, including code review and testing. An offline Python runner checks whether agents completed the steps each task requires.
- **[study-workbench](https://github.com/acevedo-daniel/study-workbench)** turns course materials into a study plan, a source index, and tutor instructions for ChatGPT Projects or Google NotebookLM. A Python validator checks links and keeps the base instructions within a 6,200-character budget.

## Beyond code

- **Academic Tutor (UTN FRRe, 2026)** · I met with students one-on-one, online and in person, to work through SQL queries and programming exercises.
- **[HackLab 2026 CTF](https://gissic.frc.utn.edu.ar/hacklab-utn2026/)** · Our two-person team earned a special mention and placed 18th out of 168 teams. We solved 14 challenges in 32 hours and were the first to solve FabiFiber.

## Working with

**Core:** TypeScript · Node.js · PostgreSQL · SQL · Express · OpenAPI · Zod

**Also:** Next.js · React · Redis · Python · Django · WhatsApp Business Cloud API

**Engineering:** Prisma · Drizzle · Vitest · Playwright · Testcontainers · Docker · GitHub Actions · Vercel

## Contact

I’m looking for a backend or backend-focused full-stack role on a team that designs APIs, models business rules, and tests how the system behaves under concurrent requests.

[LinkedIn](https://www.linkedin.com/in/danielmarioacevedo/) · [Email](mailto:danielacevedo.dev@gmail.com)
