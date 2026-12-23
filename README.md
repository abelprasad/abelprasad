# Abel Prasad

I build AI tools that hold up in production.

I am an Associate Software Engineer at Ascensus, and I finished my Penn State CS degree in Dec 2026. I live in Philadelphia. Outside work I run a rescue platform with 1,468 dogs live, an MCP server that diagnosed a real sync failure in 17 seconds, and agents on hardware I host myself.

Some numbers: 1,468 dogs live across 26 shelter sources in 16 states, Snyk findings down from 41 to 23 with zero critical, and 6,000+ listings scored by Scout so I do not have to read them by hand.

---

## What I am working on

- Debrief. When production breaks, I end up checking GitHub, Vercel, and Supabase one by one. Debrief lines them up by commit and deploy window and gives my agent one diagnosis: the suspect, the evidence, what would prove it wrong, and whether to roll back. It has ten read-only tools at about 5.5k tokens total. It caught a real DOGSRUN sync failure in 17 seconds, where one shelter reported 13 dogs, the feed only saw 6, and the safety guard refused to hide the rest. It is private while I finish the launch audit.
- DOGSRUN. In Dec 2026 I audited my own platform and shipped the fixes: closed browser-write holes, repaired an alert pipeline that had been silently broken since May, locked down the sync, and rebuilt digests.

---

## Projects

### DOGSRUN, dogsrun.org
Shelters post dogs and rescues pull them. The matching used to happen in spreadsheets and group chats, so I built a platform for it. It carries 1,468 dogs from 26 shelter sources across 16 states through 2 adapters. The sync takes two misses before it hides a dog, and a mass-hide guard stops a broken source from wiping listings. The rescue team using it is non-technical, so I keep the interface plain and worry about the stack myself.
`Next.js 16` `Supabase` `TypeScript` `Vercel` `Resend`

### Debrief, private, launching soon
Official MCP servers mirror whole APIs, which uses a lot of context. Debrief has ten tools built around one question: why did production break? It correlates GitHub Actions, Vercel deploys, and Supabase errors into a suspect with a confidence level, a timeline, a falsifier, and rollback advice. It is read-only, scrubs secrets out of logs, and audit-logs every call. Fixture evals cover every tool so I can measure whether the diagnosis was right. It goes public after the security audit.
`TypeScript` `MCP` `Node.js`

### SENTINEL
I built this after getting interested in aircraft patterns. It watches live ADS-B data, learns what normal looks like for each aircraft, and flags anything unusual with an LLM summary. It has JWT auth, role-based access, and a live map, and it runs on a Linux server in my house.
`Java 21` `Spring Boot` `PostgreSQL` `Angular` `Docker`

### Scout
Scout is my own agent setup. It discovers listings, scores them, and only bothers me when something looks worth it. It has scored 6,000+ listings so far and cut my manual review by about 80%. It runs with bounded tools, approval gates, and memory that survives sessions.
`Python` `FastAPI` `Ollama` `SQLite`

---

## Experience

Associate Software Engineer, Ascensus (Jul 2026 to Present), Dresher, PA
- Took supply-chain security across 20 production manifests from 41 Snyk findings down to 23, with zero critical.
- Built an AI agent workflow that turns vulnerability reports into tested draft PRs for a human to approve.

Software Engineer, DOGSRUN (Feb 2026 to Present)
- Rebuilt the platform on Next.js and Supabase, scaled ingestion to 26 shelter sources, and shipped the Dec 2026 audit-hardening fixes.

---

## Tech
Languages: Java, Python, TypeScript, JavaScript, SQL
AI: MCP, LLM orchestration, agentic pipelines, evals, Ollama
Frontend: Angular, React, Next.js, Tailwind CSS
Backend: Spring Boot, FastAPI, Node.js, PostgreSQL, Supabase
Infra: Docker, GitHub Actions, Linux, Tailscale, Vercel

## Find me
Portfolio: abelprasad.dev
LinkedIn: linkedin.com/in/abel-prasad
Email: abelprasad4@gmail.com
