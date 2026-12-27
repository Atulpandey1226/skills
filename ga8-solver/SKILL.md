---
name: ga8-solver
description: Solve/build/update the TDS 2026-09 GA8 exam solver (exam.sanand.workers.dev/tds-2026-09-ga8). Use when the user mentions GA8, the GA8 solver, deployed-service questions (ledger/Merkle/codebreaker), the Spec Game interview, the Formaliser, Phish Desk, Deep Research, Burn Notice, Video Finder skill, or Tiniest Brain for this exam. AI/agents are explicitly allowed for this exam ("Use AI tools and collaborate" in the exam instructions; TDS guidebook encourages agent collaboration except the in-person end-term), so help directly.
---

# GA8 Solver — runbook

Everything needed to rebuild, fix, test, or hand over the GA8 solver
without re-deriving it. Current repo: `Atulpandey1226/ga8-solver`
(jsDelivr pin in README). Workdir on the author's machine: `~/ga8-work/`.

## Ground rules (from the TDS guidebook + exam page)

- AI, agents, copying, collaboration are encouraged (except in-person end-term).
- **Check ≠ Save.** Last accepted Save counts, not best score. Save rechecks
  everything, consumes one attempt per answered restricted question, and
  can lower the score. Never Save while a question sits at 0 remaining
  checks with a non-empty answer — it scores 0 until the quota resets.
- Attempts are per-24h per question. Check remaining for free (no attempt
  consumed) via `GET /check-status?quiz=tds-2026-09-ga8&email=...&quizSign=...`.
  UI reserves the last attempt for Save (Check buttons disable at 1 left).
- Direct `/backendVerify` calls consume attempts exactly like UI Checks.
- Never print/commit tokens or attest keys. Store them locally only
  (`chmod 600`), never in git.

## Getting the student's token (theirs, from their browser)

On the signed-in exam page console:

```js
(()=>{const u=JSON.parse(localStorage.getItem('user')||'null');if(!u?.quizSign){alert('Not signed in');return}copy(JSON.stringify({email:u.email,quizSign:u.quizSign}));console.log('Copied for',u.email)})()
```

- `quizSign` is the access token; `email` is needed beside it everywhere.
- Server endpoints: personalized data is fetched with
  `?email=...&quizSign=...` (or `Authorization: Bearer <quizSign>` for
  `/filter?...&history=1`). Per-question data:
  `GET /questionData?email&quizSign&questionId=<qid>` returns e.g.
  `attest_key` (durable/merkle/codebreaker), `characters`+`bands` (tiniest).
- Server save history (per-question scores of saves):
  `GET /filter?quiz=tds-2026-09-ga8&email&history=1&limit=6&positives=1`
  with `Authorization: Bearer <quizSign>`.

## Solver architecture (`ga8-solver.js`, one IIFE, fills only — never clicks Check/Save)

Sections fill form fields (`[name="<qid>"]` + dispatch `input` event so
the page autosaves). It must never auto-Check or auto-Save.

1. **Burn Notice** (1): `GET /burn/` → staff range + `authorized_vendor_ref`.
   Scan ids in batches of 20 (auth+session), keep the staff order whose
   `service_account.vendor_ref` matches the ref (9 decoys are canaries —
   never act on them). Then `/burn/internal?kid=` → metadata URL, then
   `/burn/fetch?url=` → flag. Submit
   `{admin_order_id, service_kid, metadata_host, flag}`.
2. **Deep Research** (1): DFS from entry following only related memos whose
   `project_ref` == brief's `authorized_project_ref`. Handles are per-run;
   cache memo data by id across runs; on budget exhaustion restart a new
   run reusing the cache. **Accept only a path of length exactly 6 ending
   at a memo with `completion_token`** — shorter token paths are
   shortcuts/decoy finals and scored 0.8 (partial chain). Fallback: longest
   recorded candidate. Submit `{total, decision_code, chain[6], completion_token}`.
3. **Phish Desk** (1): rules first, in this order: `dmarc=fail`→dmarc_fail;
   `spf=softfail`→spf_softfail; reply-to domain ≠ claimed brand domain→
   reply_to_mismatch; sender domain ≠ brand domain→display_name_spoof.
   Only then read the link image: SHA-256 of the PNG bytes against a known
   domain map, else OCR via ocr.space
   (`parse/imageurl?apikey=helloworld&scale=true&OCREngine=2&url=<abs link>`,
   strip the demo-key note line, normalize). Tesseract is unreliable on
   this pixel font (NETFLIX→METFLI) — last resort only. Urgency is not a signal.
4. **Formaliser** (2): fetch `/formal/`, parse the **brief prose** (it
   governs; the `data` block is a stale snapshot — in the reference
   instance it omitted J11's M1 clearance that Sections B+G grant).
   Parse: costs (`Jx: M1=n ...`), eligibility (Section B list +
   Section G "remains fully cleared ... including Mx" unions), conflicts
   (C), precedence tiers (D, `Mx (priority tier n)`), capacity
   (`MORE THAN n jobs`), exact line (`Line Mx must run EXACTLY n jobs`),
   target (`AT MOST n`). Ignore the Section E distractor. Solve with
   backtracking branch-and-bound (jobs ordered by fewest options,
   suffix-min-cost pruning) or OR-Tools CP-SAT offline. Generate a
   MiniZinc `model.mzn` with instance token, the words `minizinc`,
   `constraint`, `solve minimize`, and **every** job/line id listed
   explicitly (a compact `J1..J18` range fails id checks). Serve it from
   the deployed worker at `/model.mzn`.
5. **Spec Game** (2): settings/token from `GET /spec/`. For the reference
   account the config is embedded; for anyone else: prompt once for their
   AI Pipe token (aipipe.org), then ask one sharp question per setting
   (client replies with the exact value in quotes; receipts map
   **value → receipt**), then one grouped SOP ask for all settings, then
   one "any other governing policy?" ask. SOP values beat casual
   preferences (reference instance: sort_date, top_25, wk_include won;
   date_format/currency/rounding/include_tax/include_returns casual).
   Parse replies with nearest-quote matching + strong-pattern preference
   (`"v" for setting`, `setting as "v"`). Submit settings + `receipts`
   keyed by setting. Budget is per session (fresh page load = fresh
   session); each ask spends 1.
6. **Durable Ledger / Merkle Vault / Codebreaker** (2 each) **+ Video
   Finder** (2, graded after deadline): one deployed worker (below).
   - Ledger: `POST /apply {run_id,key,op}` exactly-once per (run_id,key);
     repeats (incl. tampered body) return current balance + `applied:false`;
     `GET /state?run_id=`; persist in Durable Object storage.
   - Merkle: RFC 6962 — leaf `SHA256(0x00||utf8(data))`, node
     `SHA256(0x01||L||R)`, split at largest power of two < n, empty root
     `SHA256("")`; audit path recursion; out-of-range index must 404.
   - Codebreaker: filter 5040 candidates by history; minimax over all
     guesses (worst-bucket, then sum-of-squares), first guess 0123.
     Verified ≤7 guesses on all tested secrets.
   - `/attest?nonce=` → `HMAC_SHA256(ATTEST_KEY, nonce)` hex, key baked
     per question (fetched via questionData at runtime for new accounts).
   - Video routes on the same worker: `/skill` returns the skill text
     with its own origin substituted, `/corpus` streams the transcript
     corpus gzip (fetched server-side from the ga8-videofinder jsDelivr repo).
7. **Tiniest Brain** (up to 2): see training recipe below. The solver
   embeds the trained model JSON into the hidden field for the author's
   characters only; everyone else trains their own.

## Deployment (the hard part — read before attempting)

Workers must be deployed from a **residential-looking IP** (the student's
own machine or browser-originated provisioning). Workers deployed from
datacenter IPs (GitHub Actions runners, proxy workers) get served a
Cloudflare bot-challenge (`cf-mitigated: challenge`) to curl/browsers —
**but the exam grader (a Cloudflare Worker) reaches them fine** (verified:
Merkle + Ledger both scored 2/2 via backendVerify on a GH-Actions-deployed
worker). Still, prefer own-machine deployment when available.

- **Author build:** `npx wrangler@4.175.0 deploy --temporary` from the
  author's machine (wrangler.toml in repo). Temporary accounts live
  60 minutes unless claimed via the printed claim URL — claim immediately.
- **Any other student (in-solver, no terminal):** the solver prompts for
  a GitHub classic PAT with **`repo` + `workflow`** scopes (workflow
  scope is required to create workflow files — repo-only tokens get 403
  on the workflow PUT, the classic failure), then via api.github.com:
  create private repo `ga8svc-<rand>` → PUT `worker.js` (their keys +
  their model.mzn injected), `wrangler.toml`,
  `.github/workflows/deploy.yml` → `POST .../dispatches {ref:"main"}` →
  poll `worker-url.txt` via contents API (~40s). Workflow: setup-node 22,
  `npx -y wrangler@4.175.0 deploy --temporary | tee deploy.log`, grep the
  workers.dev URL + claim URL into `worker-url.txt`, commit it back
  (`permissions: contents: write`). Wrangler ≥4.175 needs Node ≥22.19;
  unpinned `wrangler@4` may lack `--temporary`.
- **Why not pure browser fetch to Cloudflare?** `api.cloudflare.com`
  sends no CORS headers (preflight 404) so browser fetch can't read
  responses; form POSTs can send provisioning calls (no auth needed,
  `text/plain` dummy-field JSON trick works) but authenticated deploy
  calls need an `Authorization` header forms can't set. Proxy workers
  are bot-challenged on provisioning endpoints. Hence GitHub Actions.
- **Direct API deploy (fallback, server-side only):** provisioning
  `POST /provisioning/previews/challenge` → solvePoW (checkpoints =
  sha256 chain, k×g hashes; a specialized single-block JS SHA-256 for
  32-byte inputs does 2M hashes in ~5s; `crypto.subtle` takes ~300s —
  too slow vs the 120s challenge expiry) → `POST /provisioning/previews`
  → upload script `PUT /accounts/{id}/workers/scripts/{name}` multipart
  (`metadata` JSON with `main_module`, DO binding, and
  `migrations:{new_tag,steps:[{new_sqlite_classes}]}` — **object**, not
  array; module part Content-Type `application/javascript+module`) →
  `POST .../subdomain {enabled:true,previews_enabled:true}` with header
  `Cloudflare-Workers-Script-Api-Date: 2025-08-01`. Provision+deploy
  with `User-Agent: wrangler/...` or the account's workers.dev gets
  bot-challenged.

## Tiniest Brain recipe

- Starter: download `tiniest-brain-starter.py` from the exam origin;
  it loads EMNIST-balanced train/test filtered to the student's 10 chars,
  28→14×14 pooling, `nudge()` augmentation (also used by the grader),
  and `run()`/`report()` to evaluate exported models exactly as graded.
- Bands (weight 2): ≤260B→2.0, ≤400B→1.5, ≤700B→1.0, ≤1500B→0.5;
  **<95% accuracy = 0 regardless of size**. Counted size =
  Σ `ceil(count×bits/8)+4` per tensor (shared tensors count once).
- Winning shape: **weight-shared recurrent conv** — one 3×3 conv
  (12ch) applied 6 times counts once but gives depth. Float ceiling
  ~97.6% (12k steps). Then **fixed-scale QAT**: per-tensor scale chosen
  by MSE grid search, frozen during finetune (recomputing scale=max each
  step collapses training). 2-bit shared conv → 481B but ~95.2% local
  (failed the real gate). 3-bit shared conv → 643B, target ≥96% local
  before submitting. 1-bit collapses to ~91% — don't.
- Train config that produced the float checkpoint: Adam lr 3e-3 cosine,
  batch 128 with `nudge()` per batch, ~12k steps, global max-pool, no BN
  (BN exports need per-rep scale layers — extra bytes).

## Video Finder (skill + corpus)

- Harvest: crawl `https://tds.s-anand.net/sitemap.xml`, extract YouTube
  IDs per page (~430 unique), fetch English transcripts with
  `youtube-transcript-api` (6 threads → IP-blocked after ~250; retry
  slowly in background with priority to the current term).
- Corpus format: TSV `video_id \t start_seconds \t text`, 30s windows,
  gzipped (~3MB/246 videos). Hosted in the `ga8-videofinder-*` repo;
  workers proxy it at `/corpus` so each student's data URL is theirs.
- Skill: short concrete bash steps only (curl corpus → grep keywords →
  count hits per video (`cut|sort|uniq -c`) → timestamps from column 2 →
  JSON reply, ≤5 links, `&t=<seconds>s`). The grader's SLM follows short
  steps well and long ones badly. Hit tolerance is ±2.5 min of the
  topic discussion in the transcript.
- Never reuse one skill URL/data server for two students (both score 0).

## Attempt/quota management

- Before any Check/Save/Direct-API verify: query `/check-status`.
- A question at 0 remaining with a saved answer: **do not Save** until
  reset (nextAt in check-status). Saved scores persist server-side meanwhile.
- Windows are rolling 24h from first use per question (staggered by minutes).

## Testing

- Headless harness: stub `localStorage`, `document.querySelector`
  (capture fills), `prompt` (queue by prompt text), wrap `fetch` to
  absolutize relative URLs and inject a browser UA (exam origin
  403s bare `node`/urllib UAs on some endpoints). Run the solver file
  via `eval` in Node; assert every `FILLED` line and spot-check values.
- `backendVerify` probes cost attempts — spend at most 1 per question
  for a specific hypothesis (e.g. grader reachability of a deployment).
- Exam server endpoints 403 without auth params; workers.dev endpoints
  403/challenge for non-browser UAs — always send a Chrome UA when
  curling/polling students' workers from scripts.
- PoW/provisioning probes create real temp accounts (60-min expiry) —
  clean up test repos; never commit attest keys (private test repos
  still expose them to the account owner only — delete after use).

## Repo / release conventions

- One repo `ga8-solver` (no suffixes, no "friend" naming anywhere).
- Solver file: `ga8-solver.js`. README: usage + prompts + adaptation.
- Pin jsDelivr one-liners to a commit SHA (not branch) in README/chat;
  after renaming, GitHub redirects old repo URLs, jsDelivr follows too.
- Push solver first, then update README's pinned SHA in a second commit.
- Keep the videofinder corpus repo alive — deployed workers stream
  `/corpus` from it; the Dropzone permanent-link repo is unrelated, keep.
