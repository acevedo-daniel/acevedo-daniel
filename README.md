# Daniel Acevedo

**Software Developer · Backend & Web Systems**

University Technician in Programming · Information Systems Engineering student (UTN FRRe)

Since late 2025 I've built independent software for small businesses: WhatsApp automations, internal admin tools, and an Excel-to-dashboard workflow. In 2026 I also tutored university students in Databases (SQL), Algorithms, and Programming at UTN FRRe.

My core stack is **TypeScript, Node.js, and PostgreSQL**. Before picking tools, I look at the actual process: what gets repeated every day, where errors slip in, and which rules belong in the server and the database.

## Selected work

### [ParkCore](https://github.com/acevedo-daniel/parkcore)

A finished parking operations demo for independent owners, built around check-ins, active stays, live occupancy, and checkout.

Serializable transactions and PostgreSQL constraints prevent simultaneous check-ins from exceeding capacity or duplicating an active vehicle, checkout preserves the rate captured on entry, every API route is rate-limited, and the React client is generated from the OpenAPI contract with a CI drift check.

**TypeScript · Node.js · Express · PostgreSQL · Prisma · OpenAPI · React · Playwright**

[Live demo](https://parkcore-app.vercel.app/) · [Repository](https://github.com/acevedo-daniel/parkcore)

### [DMS](https://github.com/acevedo-daniel/dms-demo)

A finished dental practice workspace demo covering appointments, patient records, treatment context, and daily coordination using fictional data.

Overlapping appointments on the same chair are rejected in PostgreSQL, server-provisioned demo sessions run on a fixed clock and deterministic seed, and Playwright tests run against a production server with automated WCAG 2.1 AA accessibility checks across every primary route.

**TypeScript · Next.js · PostgreSQL · Drizzle · Better Auth · Vitest · Playwright**

[Live demo](https://dms-showcase.vercel.app/) · [Repository](https://github.com/acevedo-daniel/dms-demo)

### [Caffeine Lane](https://github.com/acevedo-daniel/caffeine-lane)

A finished editorial web app (v1.1.0) for cafe racer motorcycle builds with technical spec sheets, workshop guides, reviews, and reader discussions.

Started as a team final project at Informatorio and rebuilt independently: server-rendered Django instead of a SPA, weighted PostgreSQL full-text search, moderated comments, rate-limited public forms, and an enforced Content Security Policy with per-request nonces.

**Python · Django · PostgreSQL · Tailwind CSS · Pytest · Playwright**

[Live demo](https://caffeine-lane.vercel.app/) · [Repository](https://github.com/acevedo-daniel/caffeine-lane)

### [SGTA](https://github.com/SGTA-UTN-FRRe/sgta)

A community management workspace built with classmates for the Tutorías area at UTN FRRe: tutors, schedules, hour balances, consultations, and reports, with a read-only view for each tutor.

Hour balances derive from an append-only movement ledger so corrections never rewrite history, Google Sheets imports pass through a review area before reaching permanent tables, and PostgreSQL integration tests run on Testcontainers. Currently paused while scoping a focused first release.

**TypeScript · Next.js · PostgreSQL · Drizzle · Better Auth · Vitest · Playwright · Testcontainers**

[Repository](https://github.com/SGTA-UTN-FRRe/sgta)

## Tooling & workflows

- **[Engineering Playbook](https://github.com/acevedo-daniel/engineering-playbook):** Reusable Agent Skills for planning, testing, CI setup, and Git delivery with coding agents, backed by Bash/PowerShell installers, Linux/Windows CI, and an offline Python skill-evaluation runner.

## Beyond code

- **University Tutor (UTN FRRe, 2026):** 1-on-1 consultations, ongoing follow-ups, study plans, and practice exams in Databases (SQL), Algorithms, and Programming.
- **HackLab 2026 CTF (GISSIC, UTN):** 18th out of 168 teams from Argentina and Mexico (14 challenges solved in 32 hours) and first team to solve FabiFiber.

## Working with

**Core:** TypeScript · Node.js · PostgreSQL · SQL · Express · OpenAPI · Zod

**Also:** Next.js · React · Redis · Python · Django · WhatsApp Business Cloud API

**Engineering:** Prisma · Drizzle · Vitest · Playwright · Testcontainers · Docker · GitHub Actions · Vercel

## Contact

Open to Software Developer, Backend, and backend-focused Full-Stack roles in teams that care about business rules, tests, and maintainable server-side code.

[LinkedIn](https://www.linkedin.com/in/danielmarioacevedo/) · [Email](mailto:danielacevedo.dev@gmail.com)
