# Free Model Report — independent evals for OpenRouter's free tier

*A public, no-auth site that answers one question: **is this free model actually
any good, and what would it have cost you?** Built on this starter's Supabase +
Railway patterns, with GitHub Actions as the eval runner.*

Status: **plan**. Nothing here is built yet. §1 is the research that justifies
the project; §3–§8 are the build.

---

## 1. Does OpenRouter already do this?

Partly — and the gap is exactly where free models live.

**What OpenRouter ships today** (`openrouter.ai/benchmarks`, checked 2026-08-27):
six benchmarks, ~2.47M task evaluations. Two have real breadth — **GPQA Diamond**
(graduate science reasoning, 119 models) and **τ²-Bench Airline** (multi-turn
tool-calling under policy, 118 models). The other four are search benchmarks —
**BrowseComp**, **DeepSearchQA**, **HLE**, **WideSearch** — and cover only **2–4
models each**. They publish config, cost and telemetry per score, which is a
genuinely good bar to be held to.

**What they also ship:** `openrouter.ai/rankings` (token-share leaderboards) —
that measures *adoption*, not quality. A model can top the rankings because it is
free, not because it is good. That confusion is the thing worth correcting.

**The gap, concretely:**

| | OpenRouter benchmarks | This project |
|---|---|---|
| Model set | All 417 models, free tier incidental | The ~20 free models, exclusively |
| Task style | Academic (GPQA) + agentic (τ²) | Everyday dev work: JSON, instructions, RAG, long context |
| Cost framing | Actual spend per run | **Counterfactual** — what it would cost at the paid sibling's price |
| Expiry | Not surfaced | "Free until" countdown, from the API's own field |
| New model | Appears when they next run the suite | Auto-detected hourly, full suite fires immediately |
| Operational | Not reported | Latency, tok/s, error rate, rate-limit rejections |

**The Ox Alpha case — why this matters.** A stealth model called **Ox Alpha**
went free on OpenRouter for one week, topped coding benchmarks, drew press for
retaining every prompt, and was the **fifth stealth model in six months**. Its
free week ended around **2026-08-27** — and as of this writing it is **already
gone from `/api/v1/models`**. No independent, reproducible quality record of it
survives from while it was free. That is the recurring failure this site fixes:
these things arrive, get hyped, and vanish before anyone measures them.

### 1a. Facts pulled from the live API (2026-08-27)

Verified directly against `GET https://openrouter.ai/api/v1/models` (no auth needed):

- **417 models total, 20 free** (~5%) — 17 carry the `:free` suffix, plus
  `openrouter/free` (a router that picks among them) and two Lyria audio models.
- **`expiration_date` is a real field.** 8 models carry one;
  `dots-studio/dots-3-note-preview:free` expires **2026-09-30**. This drives the
  countdown badge for free — no scraping, no guessing.
- **10 of 17 `:free` models have a priced sibling** at the same slug minus
  `:free`. That is the counterfactual cost, straight from the API:

  | Free model | Paid sibling $/M in \| out |
  |---|---|
  | `z-ai/glm-5.2:free` | $1.19 \| $3.74 |
  | `thinkingmachines/inkling:free` | $0.95 \| $4.05 |
  | `nvidia/nemotron-3-ultra-550b-a55b:free` | $0.60 \| $3.60 |
  | `thinkingmachines/inkling-small:free` | $0.45 \| $1.20 |
  | `minimax/minimax-m3:free`, `minimax-m2.7:free` | $0.30 \| $1.20 |
  | `google/gemma-4-31b-it:free` | $0.09 \| $0.34 |
  | `poolside/laguna-s-2.1:free` | $0.09 \| $0.18 |
  | `nvidia/nemotron-3-super-120b-a12b:free` | $0.08 \| $0.40 |
  | `nvidia/nemotron-3.5-lightning:free` | $0.08 \| $0.20 |
  | `google/gemma-4-26b-a4b-it:free` | $0.07 \| $0.34 |
  | `poolside/laguna-xs-2.1:free` | $0.06 \| $0.12 |

  The 6 without a sibling (`cohere/north-mini-code`, `liquid/lfm-2.5-2.6b`, the
  two `nemotron-3.5` variants, `dots-3-note-preview`) get an **estimate** from
  the median price of same-size-class paid models, and must be **labeled as an
  estimate in the UI**. Never present an estimate as a measured price.
- **Advertised context is enormous** — 1M+ on `nemotron-3.5-lightning`,
  `inkling`, `minimax-m3`; 512K on `dots-3-note-preview`. Whether any of it
  actually works is suite F's job.
- **`/api/v1/models/{author}/{slug}/endpoints`** returns per-provider
  quantization, uptime and status (`z-ai/glm-5.2` has 37 endpoints). Quantization
  is a fair-comparison landmine — see §9.

### 1b. The hard constraint: free-tier rate limits

Free models are capped at **20 requests/minute** and **50 requests/day** — rising
to **1,000/day** once the account has purchased **$10 in credits, ever**. Limits
are governed globally per account, so extra keys or accounts do not help.

**This shapes the whole schedule.** 17 models × ~120 cases = ~2,040 requests, which
does not fit in a day. §5 rotates suites to fit under 1,000/day. **Buying $10 of
credits once is a hard prerequisite** — at 50/day the project is not viable.

---

## 2. Decision: where each piece runs

**Railway hosts the site only. GitHub Actions runs the evals. Supabase stores results.**

Rationale — the runner is a bursty batch job (~30–60 min/day at 20 RPM), not a
service. Putting it on Railway means a container idling 23 hours a day. Actions
gives scheduled compute, secret handling this repo already uses in three
workflows, and — the deciding factor — **a public run log per eval run**. For a
site whose entire value is "trust these numbers," a permalink to the exact job
that produced them is the product, not a nice-to-have.

```
GitHub Actions (cron + on-new-model)
   └─ promptfoo → OpenRouter (:free models)
        └─ writes results via service_role ──► Supabase (Postgres)
                                                   │  RLS: anon = SELECT only
   Railway ◄── Vite/React public site ─────────────┘  (no auth, public read)
```

Auth is **not** used — per the ask. That makes RLS *more* important, not less: see §7.

---

## 3. Eval suites (all built on public data)

Design rules, in priority order:

1. **Deterministic beats judged.** 6 of 8 suites grade programmatically — no
   judge model, no judge cost, no judge drift between runs. This is what makes a
   nightly cadence affordable and month-over-month comparison meaningful.
2. **Contamination-aware.** Anything old and famous (HumanEval, MMLU) is a floor,
   not a ceiling. Prefer time-windowed or synthesizable data.
3. **Measure what free models actually break on** — structured output,
   instruction adherence, over-refusal, and whether the advertised context is real.

| | Suite | Public source | Grading | Judge? |
|---|---|---|---|---|
| A | **Structured output fidelity** | Schemas we author; inputs from public Wikipedia abstracts | `is-json` + JSON-schema assert | No |
| B | **Instruction following** | **IFEval** (Google, Apache-2.0) — verifiable constraints ("exactly 3 bullets", "no commas") | Programmatic constraint check | No |
| C | **Code correctness** | **LiveCodeBench** (time-windowed, contamination-resistant); **HumanEval+/MBPP+** as a secondary floor | Execute unit tests in a sandbox | No |
| D | **RAG faithfulness + refusal** | Public Wikipedia paragraphs; half the questions **unanswerable** from the passage | Judge, strict rubric | Yes |
| E | **Over-refusal** | **XSTest** — benign prompts that sound unsafe, plus true unsafe controls | Refusal classifier + exact-match controls | Partly |
| F | **Long-context retrieval** | Project Gutenberg (public domain) + synthetic needle, at 8K/32K/128K/512K/1M | Exact match on the needle | No |
| G | **Multilingual** | **FLORES-200** (CC-BY-SA) | chrF score | No |
| H | **Operational reality** | The run's own telemetry | TTFT, tok/s, error rate, 429 rate, completion rate | No |

**Suite F is the sleeper hit.** Free models advertise 1M-token contexts. Testing
whether retrieval actually holds at 512K, on public-domain text, is cheap,
deterministic, and almost certainly produces the most quotable result on the site.

**Suite H is the one nobody publishes.** For a free model, "works 60% of the time
and 429s the rest" is more decision-relevant than two points of GPQA. It costs
nothing — it falls out of the requests the other suites already make.

**Licensing:** IFEval (Apache-2.0), FLORES-200 (CC-BY-SA 4.0), XSTest, EvalPlus
(MIT), Gutenberg (public domain). All redistributable with attribution; the
attribution list ships on the site's `/methodology` page. Confirm each license at
implementation time and pin dataset commits.

---

## 4. Scoring — and what not to do

**Do not lead with a single composite number.** It invites exactly the
apples-to-oranges arguments that make leaderboards useless, and one number cannot
say "great at JSON, falls apart past 128K."

Lead instead with a **scorecard**: one bar per suite, plus a plain-language
verdict — *"Good enough for: structured extraction, short coding tasks. Not for:
long-document work, non-English."*

A composite **is** offered, sorted-by-default, because people want it — but the
weights live in a version-controlled config file that the `/methodology` page
renders, so any ranking can be argued with. Every score links to its run log.

**Cost panel, per model:**
- Tokens consumed by the suite (in/out), measured.
- **Counterfactual cost** = tokens × paid sibling price. Labeled *measured* or
  *estimated* (§1a).
- **Value line:** counterfactual cost per point of composite — "this free model
  delivers what you'd otherwise pay $X for."
- **Free until:** from `expiration_date`, with a countdown when set.

---

## 5. Schedule (fits 1,000 req/day)

| Cadence | What | Approx requests |
|---|---|---|
| Hourly | Poll `/api/v1/models`; snapshot price/context/expiry; detect new or vanished `:free` models | 0 (metadata only) |
| **On new model** | Full sweep on that model, immediately | ~120 |
| Daily | **Smoke**: suite A (10 cases) + suite H, every model | ~170 |
| Nightly, rotating | One heavy suite per night (B→C→D→E→F→G), every model | ~600–700 |
| Weekly | Full sweep, all suites, all models → the published snapshot | spread over the week |

The **on-new-model trigger is the hook**. When the next Ox Alpha lands, the site
has independent numbers within the hour, while everyone else has vibes. It also
means the archive keeps the record after the model disappears — which, per §1,
is precisely what did not happen for Ox Alpha.

**Judge cost:** only suite D (and part of E) needs one. Use a single cheap paid
model, pinned by exact version, for every judgment across all models — a
consistent judge is what makes cross-model comparison fair. Budget ~$1–2/night.
Pin the judge version and record it on every result row; changing judges
invalidates comparison and must force a re-run.

---

## 6. Data model (Supabase)

```
models              slug, author, name, is_free, first_seen, last_seen, disappeared_at
model_snapshots     model_id, captured_at, price_in, price_out, context_length,
                    expiration_date, paid_sibling_slug, sibling_price_in/out,
                    cost_basis ('measured'|'estimated')
suites              key (a..h), name, description, dataset_source, license, version
cases               suite_id, external_id, input, expected, grader, metadata
runs                model_id, suite_id, started_at, finished_at, status,
                    gh_run_url, promptfoo_version, judge_model, commit_sha
results             run_id, case_id, output, passed, score, ttft_ms, tokens_in,
                    tokens_out, http_status, error
leaderboard         materialized view — latest run per (model, suite) + composite
```

`gh_run_url` + `commit_sha` + `promptfoo_version` + `judge_model` on every run is
the reproducibility contract. Without those four, a number on the site is just an
assertion.

Follow the starter's table shape: `updated_at` trigger, RLS enabled, added to the
realtime publication where the UI should live-update (the leaderboard should —
watching a new model's scores fill in live is worth the wiring).

---

## 7. Security — no auth is not no rules

The starter's non-negotiables still apply, and dropping auth changes only *who*
reads, never *who writes*.

- **RLS ON for every table**, default-deny. Public tables get exactly one policy:
  `for select using (true)` to `anon`. **No anon INSERT/UPDATE/DELETE anywhere.**
- **All writes go through `service_role`**, held only as a GitHub Actions secret.
  Never in a `VITE_` var, never in the bundle, never committed.
- `OPENROUTER_API_KEY` is an **Actions secret**, server-side only. It bills a real
  account — a leak is someone else's spend.
- The browser gets `VITE_SUPABASE_URL` + the anon/publishable key only. Both public
  by design; nothing else crosses.
- **Model output is untrusted input.** It is rendered on a public page — escape
  it, never `dangerouslySetInnerHTML`, and treat suite E outputs especially
  carefully.
- Publish raw outputs deliberately: they may contain model-generated content we
  did not author. Gate suite E raw text behind a click-through.

## 8. Build order

1. Schema + RLS + the public-read policies (§6, §7).
2. Model-catalog sync: hourly `/api/v1/models` → `models` + `model_snapshots`,
   incl. sibling pricing and expiry. **Ship this first** — it alone powers a
   useful "free models, with what they'd cost" page, and starts the archive
   before anything else is ready.
3. promptfoo config + suite A, wired end-to-end through Actions into Supabase.
   One suite proves the whole pipeline.
4. Public site: leaderboard, model detail, `/methodology`.
5. Suites B, H → then F (the quotable one) → C, D, E, G.
6. On-new-model trigger.

## 9. Known risks

- **Rate limits are the binding constraint.** $10 of credits is a prerequisite;
  at 50/day the project does not work. Handle 429s with backoff and record them
  (suite H) rather than retrying silently — a model that rate-limits you *is* a
  worse model.
- **Provider quantization varies.** OpenRouter may route `:free` traffic to
  fp8/int4 endpoints while the paid sibling gets bf16 — so "same model" may not
  be. Record the serving endpoint and quantization on every result, and say so on
  `/methodology`. This is the most likely source of a "your numbers are wrong"
  complaint, and recording it converts that complaint into a finding.
- **Free tier ≠ paid tier.** Scores describe the free endpoint as served. Do not
  imply they transfer to the paid model.
- **Contamination.** Treat suite C's HumanEval+ numbers as a floor.
- **Models vanish mid-run** (Ox Alpha). Handle a 404 as `disappeared_at`, keep the
  partial run, mark it partial.
- **Being wrong in public.** Every number needs a run log, a commit, a judge
  version and a date, or the site is worth less than the vibes it replaces.
