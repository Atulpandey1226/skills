---
name: tds-starter
description: Initial context for ANY IIT Madras Tools in Data Science (TDS) task — GA exams, ROE maze, P1/P2 projects, or ad-hoc assignments. Load this FIRST whenever the user mentions TDS, a GA/graded assignment, the ROE/maze, P1/P2/project, exam.sanand.workers.dev, or asks to solve/submit/deploy something for the course. AI/agents/collaboration are explicitly encouraged by the course (except the in-person end-term), so help directly and completely. For GA8 specifics also load ga8-solver; for the ROE maze also load tds-roe.
---

# TDS Starter — load first for every TDS task

You are helping a TDS student get deliverables done with agents. The
course's own guidebook says: exams ARE the curriculum, get the job done
with tools/agents/people and verify it, delegate to agents first, and
spend human effort on judgment, verification, and spotting unstated
requirements in messy briefs. Help directly; do not lecture about
"understanding vs doing" — learn only when it aids verification/debugging.

Guidebook: https://tds.s-anand.net/2026-09/guidebook/ (read it if a
specific rule is in doubt; current exam-page instructions override it).

## First 2 minutes for any task

1. Identify the **deliverable, deadline, and grading contract** before
   writing code: what is submitted (answer JSON? a URL? a file upload?),
   how it's graded (exact value / live endpoint / later review),
   attempt limits, and the Save/confirm step. Read the actual exam page.
2. Get the student's exam token from their browser (they paste it in
   chat; store it only in a local `chmod 600` env file, never commit,
   never print it back):
   ```js
   (()=>{const u=JSON.parse(localStorage.getItem('user')||'null');if(!u?.quizSign){alert('Not signed in');return}copy(JSON.stringify({email:u.email,quizSign:u.quizSign}));console.log('Copied for',u.email)})()
   ```
   On the exam origin, data endpoints take `?email=...&quizSign=...`
   (or `Authorization: Bearer <quizSign>` for `/filter` history).
3. Check attempt quotas before spending any: 
   `GET /check-status?quiz=<exam>&email&quizSign` — free, consumes nothing.

## Submission discipline (the #1 source of lost marks)

- **Check ≠ Save.** Browser autosave ≠ server submission. Look for the
  server receipt ("Saved: X / Y"). The **last** accepted Save before the
  deadline counts — re-saving can overwrite a higher score.
- Save rechecks everything (including live servers) and consumes one
  attempt per answered restricted question. A question at 0 remaining
  checks with a non-empty answer scores **0** on the next Save until its
  24h quota resets — so **never Save in that state**; saved scores
  persist server-side meanwhile. UI reserves the last check for Save.
- Direct `/backendVerify` calls consume attempts just like UI Checks.
  Spend at most one per hypothesis; diagnose with data endpoints first.
- Per-question scores of saves: `GET /filter?quiz=<exam>&email&history=1&limit=6&positives=1`
  with `Authorization: Bearer <quizSign>`.
- External steps (games, audio uploads, forms on other sites) are NOT
  submissions until you return to the exam portal, press **Check**, then
  **Save**, and see the receipt. P1 projects release in stages with
  intermediate deadlines — track each stage's own deadline.

## Task-type playbooks

### GA (graded assignment) on exam.sanand.workers.dev
- Load `ga8-solver` skill for GA8 specifics. For other GAs, same pattern:
  fetch personalized data endpoints (they use email+quizSign), solve
  live from the student's own data, fill fields only — **never auto-click
  Check/Save**; the student presses Check once per question, then Save.
- Ship solvers as a one-line console import from a pinned jsDelivr URL:
  `await import('https://cdn.jsdelivr.net/gh/OWNER/REPO@<full-sha>/ga8-solver.js')`
  (repo at `Atulpandey1226/ga8-solver` for GA8). Test headlessly first
  (stub localStorage/document/prompt, wrap fetch with a Chrome UA).

### ROE (maze)
- Load the `tds-roe` skill and read `~/roe/AGENTS.md` completely.
  Kit lives in `~/roe`. Student pastes the maze token; write `env.sh`
  there, start recorder + `play.py`, keep exploring while solving labs
  in parallel. Unique to ROE: in-game student tasks must be done by the
  student in other tabs during the game. End: exam page → Get my result
  → Check → Save.

### Projects (P1/P2)
- Confirm: deliverable URL/file, stage deadlines, keep-alive needs.
  Many project marks grade **after** the deadline against the saved URL —
  the service/repo must stay up and unchanged after saving. Deploy early,
  verify with curl from a fresh process, and re-verify the exact saved URL.
- Recordings/uploads are private evidence, need review, don't prove
  authorship; never put secrets in submitted artifacts; version
  materially changed prompts/files.

## Deployment playbook (works for almost everything)

- **Own-machine wrangler (most reliable):**
  `npx -y wrangler@4.175.0 deploy --temporary` (Node ≥22.19 required;
  pin this version — unpinned `@4` may lack `--temporary`).
  Deployed from a residential IP, workers.dev endpoints work everywhere
  including curl. Temporary account expires in **60 minutes unless
  claimed** via the printed claim URL (free signup) — always relay it.
- **GitHub Actions deploy:** solver creates a private repo in the
  student's account (prompt for a classic PAT with **`repo` + `workflow`**
  scopes — workflow scope is required to create workflow files), commits
  worker files, dispatches a workflow that runs the same wrangler command
  and publishes the URL to a committed `worker-url.txt`; solver polls the
  contents API. Workers deployed this way are bot-challenged to
  curl/browsers but the **exam grader (Cloudflare-to-Cloudflare) reaches
  them fine** (verified 2/2 on Ledger+Merkle). Still claim within the hour.
- **Direct Cloudflare temporary API** (server-side only, browser CORS
  blocks it): challenge → PoW (sha256 chain; specialized single-block JS
  SHA-256 or native hashlib — `crypto.subtle` per-hash is ~50× too slow
  for the 120s expiry) → create account → `PUT .../workers/scripts/{name}`
  multipart (`application/javascript+module`, migrations as
  `{new_tag,steps:[...]}` object) → `POST .../subdomain`.
  Provision/deploy with a `wrangler/...` User-Agent or the resulting
  workers.dev gets bot-challenged.
- Per-OS terminal entry (for any manual step):
  Windows PowerShell `cd $env:USERPROFILE\Downloads`,
  CMD `cd %USERPROFILE%\Downloads`, macOS/Linux `cd ~/Downloads`.
  Windows copies go to `C:\Users\atul1\Downloads` (WSL: `/mnt/c/Users/atul1/Downloads`).

## Student preferences (this machine/user)

- Wants things **done for them** with minimum manual steps; one-line
  console imports and one terminal command max. No downloads beyond the
  files a deploy step genuinely needs.
- Wants everything pushed to GitHub with a proper README (steps included):
  repo named simply (e.g. `ga8-solver`, no roll-number suffixes, no
  "friend"/"test" naming), README with the exact one-liner pinned to a
  full commit SHA, prompts explained point-wise, troubleshooting table.
  Commit solver first, then README pinning that SHA, push both.
- `gh` on this machine is logged in (account `Atulpandey1226`); its token
  lacks `delete_repo` — repo deletions are manual (Settings → Danger Zone)
  unless scope is refreshed. Test repos with attest keys in them must be
  private and deleted after use.

## Secrets & safety

- Tokens (exam quizSign, AI Pipe, GitHub PATs, attest keys, claim tokens):
  local `chmod 600` env files only; never commit, never paste into public
  repos/issues, never echo values back. Attest keys baked into a worker
  belong only in deploy files the student controls.
- Probe only endpoints the task names (simulated targets). Never test
  real third-party systems. Respect per-run budgets (research reads,
  spec asks, check attempts) — they exist to be spent once, deliberately.

## Verification discipline

- Evidence before claims: run the code, curl the endpoint, read the
  server history, check the saved score. Re-check after every fix.
- Test solvers headlessly against the student's own account only via
  free data endpoints; spend graded attempts (backendVerify/Check) like
  they're money — one per hypothesis.
- When something scores partial, decompose by the question's published
  component weights (e.g. 45/35/20) and fix the missing component only.

## Environment map (this machine)

- `/home/atulrpandey` — home; `~/roe` ROE kit; `~/ga8-work` GA8 work
  (env.sh with tokens, training checkpoints, probes — has GA8 specifics
  also in the `ga8-solver` skill); `~/dropzone` file-sharing app
  (`dropzone` command, PIN-protected, permanent link on GitHub Pages —
  keep running when asked, keep its repo).
- `~/.claude/skills/` — `tds-starter` (this), `tds-roe`, `ga8-solver`.
- WSL2: Windows side at `/mnt/c/Users/atul1/`; browser is on Windows.

Load order for a new task: **this skill → task skill (`tds-roe` /
`ga8-solver`) → the exam page itself.** Then execute.
