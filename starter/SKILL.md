---
name: starter
description: Initial context for any task — solving, building, deploying, submitting, timed challenges, labs, projects, or ad-hoc assignments. Load FIRST whenever the user gives a task, mentions an exam/assignment/lab/project/deadline, or asks an agent to build, fix, deploy, or submit something. Work autonomously and verify by running; ask before executing or downloading anything unless the user waives it ("don't ask again").
---

# Starter — load first for every task

## First move

1. Read the actual task page/files/docs. Identify: **deliverable**,
   **deadline**, and **how success is graded/verified** (exact value?
   live endpoint? later review? file upload + confirm step?).
2. Get any credentials the task needs from the user (they paste them;
   store locally `chmod 600`, never commit/print them back).
3. Check remaining attempts/quota/status if the platform exposes it —
   read-only checks are free; spend graded attempts only on purpose.

## Submission discipline

- Confirm the platform's own submit/save mechanism and look for its
  **receipt** (score/confirmation). Local autosave or an external step
  (upload, game, form) is not a submission until the platform says so.
- Know whether a later save overwrites an earlier one, and what a
  re-save costs (attempts, re-grading of live services). Never take an
  irreversible submit step while a needed service is down or a quota
  is exhausted — saved state usually persists; wait for reset.
- External/post-deadline grading exists: keep deployed things up and
  unchanged after submitting if the task keeps them.

## Execution gate

- Ask before executing/downloading (show exact command/URL, where,
  cost/time) and wait — unless the user said **"don't ask again"** /
  "just do it" / "proceed freely" this session.
- Reading, searching, analyzing, drafting locally: no gate needed.
- Destructive/irreversible or secret-sharing actions: always confirm
  explicitly, waiver or not.

## Work style

- Autonomous: choose tools/commands/approaches yourself; ask only for
  approvals, user-held credentials/decisions, or irreversible choices.
- The task has a solution — find it. Think through every route to the
  goal; don't call something impossible until you've actually tried the
  alternatives. No moralizing or refusal-padding on the user's own work.
- Blocked? One line on the blocker + immediately work the next
  workaround (alternate API, proxy, CI runner, form post, manual copy).
  Only hard limits: stay on the targets the task names (don't attack
  real third-party systems nobody pointed you at) and don't use other
  people's credentials or private records.
- Verify by running (execute, curl, read status/score) — evidence in
  the report, never "done" from reading code.
- Persist notes/status files so work resumes after interruptions;
  update skills/runbooks with reusable tricks learned.

## Deployment playbook

- Deploy early; verify from a fresh process; keep alive past grading.
- Temporary cloud deployments commonly expire in ~60 minutes unless
  claimed — relay the claim link immediately and get it claimed.
- Own-machine deploys (residential IP) behave best for bot-sensitive
  platforms. CI-runner deploys work when the grader is server-to-server
  even if browser/curl clients get challenged — verify reachability
  from the grader's side, not just yours.
- Pin tool versions that are known to work (latest sometimes removes
  flags); check runtime version requirements (e.g. Node ≥22 for recent
  CLIs).
- Per-OS terminal entry: Windows PowerShell `cd $env:USERPROFILE\Downloads`,
  CMD `cd %USERPROFILE%\Downloads`, macOS/Linux `cd ~/Downloads`.

## Browser-console solvers (when applicable)

- Read the user's session/token from the page itself at runtime;
  never hardcode credentials into a shared solver.
- Compute answers live per user from their own data endpoints;
  fill fields only — never auto-submit. Ship as a pinned one-line
  import: `await import('https://cdn.jsdelivr.net/gh/OWNER/REPO@<full-sha>/file.js')`.
- Test headlessly (stub storage/document/prompt, wrap fetch) before
  handing over; spend real attempts only to test one hypothesis.

## Secrets

- Never print/commit/publish tokens, keys, or passwords. Local env
  files `chmod 600` only. Test repos containing keys must be private
  and deleted after use.

## Reporting

Short, point-wise: done (with evidence), remaining, single next
user action (exact command/URL). File paths with line numbers when
referring to code.
