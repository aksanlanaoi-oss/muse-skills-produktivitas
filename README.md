# Skill Muse — produktivitas (27 skill)

## Masalah yang diselesaikan

Skill produktivitas yang baik tersebar di banyak repo dengan format dan asumsi platform berbeda. Repo ini mengumpulkan 27 skill kelompok **produktivitas** yang berlisensi terbuka, sudah diseragamkan bahasanya untuk Muse (nama alat platform lain diganti tindakannya, path khusus diganti path umum), dan siap dipasang per folder.

## Isi kelompok

Tugas, kalender, catatan, rapat, dan perencanaan harian.

- [`dynamic-workflow-mode`](dynamic-workflow-mode/) — Design task-local harnesses, eval gates, and reusable skill extraction for Muse dynamic workflow mode and other adaptive agent harnesses. Use when building a ta
- [`ecc-recipes`](ecc-recipes/) — Map a described workflow to the right ECC command group with run-order and stop condition, or browse all command-group recipe families read live from the comman
- [`email-ops`](email-ops/) — Evidence-first mailbox triage, drafting, send verification, and sent-mail-safe follow-up workflow for ECC. Use when the user wants to organize email, draft or s
- [`google-workspace-ops`](google-workspace-ops/) — Operate across Google Drive, Docs, Sheets, and Slides as one workflow surface for plans, trackers, decks, and shared documents. Use when the user needs to find,
- [`hermes-imports`](hermes-imports/) — Convert local Hermes operator workflows into sanitized ECC skills and release-pack artifacts. Use when preparing a Hermes workflow for public ECC reuse without 
- [`inventory-demand-planning`](inventory-demand-planning/) — Codified demand planning expertise for multi-location retailers: demand forecasting method selection, ABC/XYZ segmentation, safety stock and reorder-point optim
- [`jakeschincariol-67`](jakeschincariol-67/) — Runs the task through six agents in parallel, each locked to a different strategy, then a seventh judge ranks the six attempts and synthesizes a final answer th
- [`jakeschincariol-arena`](jakeschincariol-arena/) — Make 100 versions of Muse fight to the death over one task. Spins up N worker steps (default 100, --quick for 16), gives every one the exact same task plus a di
- [`jakeschincariol-autopilot-chaos`](jakeschincariol-autopilot-chaos/) — Takes the whole task and runs it end to end without stopping to ask, leaving the user to review at the finish line; invoke via /autopilot-chaos when you want a 
- [`jakeschincariol-closer-follow-up`](jakeschincariol-closer-follow-up/) — Follow-Up. Keeps following up until a call is booked, then stops. Every morning it reads closer/pipeline.json and says who is due a closer-follow-up today, who 
- [`jakeschincariol-hunter-connector`](jakeschincariol-hunter-connector/) — The Connector. Finds the hiring manager for a role (from the posting, the team page and a LinkedIn search the user runs), researches them from public profession
- [`jakeschincariol-hunter-followup`](jakeschincariol-hunter-followup/) — Follow-up Manager. Sends polite follow-ups so no thread goes cold, and stops before anyone feels chased. Every morning it reads hunter/pipeline.json and lists w
- [`jakeschincariol-redneck-engineer`](jakeschincariol-redneck-engineer/) — Turns a vague idea into a clear build plan — short PRD, task list, user flows, constraints, and acceptance criteria — so Muse knows exactly what to build; invok
- [`jakeschincariol-scheduler`](jakeschincariol-scheduler/) — Scheduler. Puts every booked call on your calendar. Reads a reply like \"Thursday at 2 works\" and turns it into the right date and time, checks your calendar f
- [`jakeschincariol-speedrun`](jakeschincariol-speedrun/) — Finds the shortest path to done and takes it — no detours, no nice-to-haves; invoke via /speedrun when the only goal is to complete the task as fast as possible
- [`jakeschincariol-whale-follow-up`](jakeschincariol-whale-follow-up/) — Follow-Up. Keeps the deal moving. Tells you who is due today after a pitch or an offer, drafts the next note (a bump, something useful, a last note), waits for 
- [`jakeschincariol-zero-sleep`](jakeschincariol-zero-sleep/) — Holds the thread across a big multi-step build without losing the plot — long-haul endurance and context-keeping; invoke via /zero-sleep when a task spans many 
- [`mailtrap-email-integration`](mailtrap-email-integration/) — Guides agents through integrating transactional email sending via Mailtrap's Email API, including sandbox testing, domain verification, and API authentication. 
- [`master-agreement-generator`](master-agreement-generator/) — Generate review drafts of counterparty master agreements from one template plus a JSON spec, with role-selected clauses and a Schedule A workflow limited to the
- [`parallel-execution-optimizer`](parallel-execution-optimizer/) — Speed up a task by turning it into a dependency graph of parallel lanes with a lane matrix, batched reads and checks, write surfaces isolated by file, worktree,
- [`prediction-market-risk-review`](prediction-market-risk-review/) — Review prediction-market, basket, oracle, and trading-agent workflows for compliance, safety, data-quality, privacy, and execution risk. Use before any workflow
- [`product-capability`](product-capability/) — Translate PRD intent, roadmap asks, or product discussions into an implementation-ready capability plan that exposes constraints, invariants, interfaces, and un
- [`strategic-compact`](strategic-compact/) — Suggests manual context compaction at logical intervals to preserve context through task phases rather than arbitrary auto-compaction. Use when a session is app
- [`tdd-workflow`](tdd-workflow/) — Test-driven development workflow: write a failing test first, watch it fail, implement the smallest change to green, then refactor with 80%+ coverage across uni
- [`terminal-ops`](terminal-ops/) — Evidence-first repo execution workflow for ECC. Use when the user wants a command run, a repo checked, a CI failure debugged, or a narrow fix pushed with exact 
- [`unified-memory`](unified-memory/) — Share durable, inspectable context and handoffs between Muse, Codex, Hermes, Cursor, OpenCode, and other agents through the local ECC Memory Vault. Use when an 
- [`unified-notifications-ops`](unified-notifications-ops/) — Operate notifications as one ECC-native workflow across GitHub, Linear, desktop alerts, hooks, and connected communication surfaces. Use when the real problem i

## Cara kerja

Setiap skill adalah satu folder berisi `SKILL.md` (frontmatter `name`/`description` sebagai pemicu + instruksi), file pendukung bila ada, dan file lisensinya. Asisten membaca description untuk memutuskan kapan skill dipakai, lalu mengikuti instruksinya.

## Contoh nyata

Salin satu folder skill ke folder skill Muse kamu, lalu minta tugas sesuai description-nya — misalnya tugas khas kelompok ini — dan asisten akan mengikuti alur, daftar periksa, dan aturan keselamatan di dalam skill tersebut.

## Cara pasang

```bash
git clone https://github.com/aksanlanaoi-oss/muse-skills-produktivitas.git
cp -r muse-skills-produktivitas/<nama-skill> ~/workspace/custom-skills/
```

Pasang hanya skill yang kamu butuhkan, atau salin semuanya.

## Aturan keamanan

- Baca `SKILL.md` dan skrip pendukung sebelum menjalankan skill apa pun; skill bisa berisi skrip yang menjalankan kode di mesinmu.
- Skill di repo ini tidak membutuhkan API key berbayar untuk fungsi intinya; bila sebuah skill menyebut layanan luar, periksa dulu sebelum memberi kredensial apa pun.
- Jangan pernah menempelkan kata sandi, token, atau kunci API ke chat atau ke file skill.

## Atribusi dan lisensi

Skill di repo ini berasal dari beberapa sumber berlisensi terbuka dan **bukan** semuanya karya pemilik repo: ECC (MIT), anthropics/skills (Apache 2.0), NousResearch hermes-agent (MIT), phuryn/pm-skills (MIT, © Pawel Huryn), dan skill buatan sendiri pemilik repo (MIT, © 2027 aksanlanaoi-oss). Lisensi tiap skill ada di foldernya masing-masing dan berlaku untuk skill itu.

## Batas jujur

- Klasifikasi kelompok otomatis dari nama dan description; sesekali skill terasa lebih cocok di kelompok tetangga.
- Yang terverifikasi adalah format, lisensi, dan kebersihan dari data pribadi/rahasia — bukan setiap skill diuji satu per satu di semua lingkungan.
- Sebagian skill menyebut alat lokal yang mungkin perlu dipasang terpisah di mesinmu.
