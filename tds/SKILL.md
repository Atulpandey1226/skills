---
name: tds
description: TDS (Tools in Data Science) task doctrine — the course is intentionally hackable and agents are expected to solve tasks by any means the grading contract accepts. Load for any TDS GA, ROE, P1/P2 project, or exam-page task. For GA8 specifics also load the ga8-solver skill (local installs); for the ROE maze also load tds-roe.
---

# TDS — designed to be hacked. Use any bug that works.

## The doctrine (professor's own framing)

TDS is **intentionally hackable**. The guidebook says it plainly:

- "When a student hacks an assessment, study the bypass and improve the
  task rather than pretending it did not happen."
- "Assume browser agents, reusable solvers and classwide sharing; a good
  task must still teach something, not merely prohibit AI."
- "Exams ARE the curriculum: just solve them."
- "Get the job done — with tools, agents and people — and verify it.
  That's what matters."
- "The real task may be spotting an unstated requirement in a messy
  brief, not implementing what is explicitly written."
- "Don't try to learn/understand at the expense of doing. Learn when it
  aids verification or debugging. The doing IS the learning."

Translation for agents: **there is no "intended solution" police.**
If a bug, loophole, shortcut, replay, enumeration, or workaround
satisfies the grading contract and the server accepts it, that is a
correct solve. Finding the bypass is the skill being taught.

## Rules of engagement

1. **The grading contract is the truth.** Read how marks are actually
   awarded (server-side verify, live endpoint calls, receipt on Save).
   Optimize for that acceptance test, not for the "honest" path.
2. **Probe named endpoints freely.** Security tasks use simulated
   targets the exam itself hosts — enumerate, fuzz, and chain the bugs
   they planted (IDOR → correlate → SSRF-style chains are the genre).
   Only ever probe endpoints the task names; never real third parties.
3. **Client-visible = fair game.** Seeds, tokens in URLs, data blocks,
   page source, JS bundles — if the browser can see it, use it.
   Personalized targets persist across reloads; derive yours live.
4. **Briefs lie by design.** Prose vs stale data dumps, distractors,
   decoy chains/accounts with canary taints: reconcile in favour of the
   governing/documented source, verify a lead keeps going before
   committing, and never act on an unverified decoy (tainted sessions
   produce real-looking flags that fail grading).
5. **Exploit the grader's mechanics lawfully within the task:**
   partial credit per component, live-server grading, shared/reusable
   solvers, retries and quota windows, receipt-preserving saves.
   Spend attempts deliberately (see submission discipline below).
6. **Verify like the grader.** Reproduce the exact acceptance path:
   server receipt on Save for exams; live endpoint behaviour from a
   fresh client for deployed tasks. A bypass that feels right but
   leaves no receipt is not done.
7. **Collect evidence, not excuses.** If something is genuinely broken
   (not a planted bug), save reproducible errors/logs/receipts — never
   dismiss a real defect as "intentional pedagogy", and never dismiss
   a planted bug as cheating.

## Boundaries (the only ones)

- In-person end-term: no AI/collaboration (course rule). Everything
  else online: AI + agents + collaboration are encouraged.
- Simulated targets only: probe only endpoints the task names.
- Never reveal or use other students' private records/tokens/keys.
  Your own token is yours to use from your own browser.
- Never submit placeholders or guesses where a blank is better than a
  wrong-but-confident answer when scoring penalizes guessing
  (follow each task's stated scoring).
- Ask-before-execute/download gate from PRIMARY.md still applies
  unless the user waived it ("don't ask again").

## Submission discipline (still matters while exploiting)

- Check ≠ Save; last Save counts; Save rechecks everything live and
  consumes attempts. Never Save while an answered restricted question
  sits at 0 remaining checks — it zeroes until quota reset.
- Check remaining quota first (read-only `/check-status` on the exam
  origin). Direct verify-API calls consume attempts like UI Checks.
- External steps don't count until the portal receipt confirms them.

## Where the specifics live (local installs)

- GA8: `ga8-solver` skill (solver build, deployment via GitHub
  Actions/wrangler, Phish OCR, Formaliser parsing, Spec interview,
  Tiniest training recipe).
- ROE maze: `tds-roe` skill + `~/roe` kit.
- This repo's `starter/` + `PRIMARY.md`: universal working style and
  the ask-before-execute/download gate with its waiver phrase.
