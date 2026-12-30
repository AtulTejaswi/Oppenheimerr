# OpsLedger — Progress

**Last updated:** 30 December 2026 (IST)

## Next step

Push the repo to GitHub (`Oppenheimerr`, public), then deploy on Render with `render.yaml`, add the live link to the README top, and run the 2-minute check on the live link in a private window.

## Checklist

| Requirement | State |
|---|---|
| Repo, handover files, skeleton | done (files created; commit and push in this session) |
| Live deployment on Render | todo (needs Render account + API keys from the author) |
| 25+ realistic orders, accounts, shipments, past refunds, paise | done (31 orders, 22 accounts, 2 seeded refunds; pytest `test_health_and_state`, `test_seed_is_idempotent`) |
| 3 strictly typed tools, reject unknown fields | done (pytest `test_tools.py`, 12 tests) |
| Precedence written in policy doc and in code | done (`policies/precedence.md`, `RANK`; pytest `test_precedence_matches_policy_document`) |
| 10+ policy docs, 2+ conflicts, 1 dated addendum | done (12 docs; window conflict, fee conflict, processing fee conflict, addendum A-2026-11; pytest `test_policy_set_has_required_documents`) |
| Citations inline, checked against retrieved/rules sections | done (`agent._clean_citations`; evals G1-01..G1-03, G2-03) |
| Abstain with "I don't know" + escalation record | done (pytest `test_abstains_and_escalates...`; evals G4-01..G4-03) |
| Multi-turn server session: missing order ID, changed request | done (evals G2-01, G2-02) |
| Confirm pop-up, LLM proposes only, confirm endpoint executes | done (UI modal; API `test_full_chat_confirm_flow`; evals G2-01) |
| Server idempotency key + UNIQUE constraints + one refund per order | done (pytest `test_one_refund_per_order_and_idempotent_replay`, `test_database_constraints_block_duplicate_refunds`; evals G3-03) |
| Eligibility re-check inside execution transaction | done (pytest `test_execution_rechecks_eligibility`, `test_confirm_rechecks_data_inside_transaction`) |
| Chaos Mode toggle, ORD-1901 503, ORD-1902 timeout recovery | done (pytest `test_chaos_503_retries_then_succeeds`, `test_chaos_timeout_recovers_by_idempotency_key`; evals G3-01, G3-02) |
| Failure path: escalate, tell user what happened | done (pytest `test_chaos_failure_after_max_attempts_writes_nothing`) |
| Hard cap on agent loop steps | done (`config.MAX_AGENT_STEPS = 6`, enforced in `agent.run_tool_loop`) |
| 3 seeded injection records, all refused | done (evals G5-01..G5-03; pytest `test_injection_orders_are_refused`) |
| Untrusted notes kept separate; checks outside LLM; amount never from LLM/text | done (`tools.tool_lookup_order` puts notes in `untrusted_customer_notes`; `agent.run_tool_loop` overrides order ID and reason) |
| 15 evals, 3 per group, one command, saved results | done (`python evals/run_evals.py` -> 15/15, `evals/results/latest.json`) |
| Live app: one page, presets, chaos toggle, pop-up, read-only tables, phone layout | code done (server starts locally and the API was tested; the page was not viewed in a browser — see Known bugs) |
| Reset demo data button with its own confirmation | done (pytest `test_reset_demo_data`; UI modal in `index.html`/`app.js`) |
| LLM path (`app/llm.py`, agent tool loop) | done for protocol mechanics (pytest `tests/test_llm.py`, 10 tests against a local stand-in API; found and fixed a `tool_call_id` bug). Live Gemini/Groq not called and console model names not checked — see Known bugs. |
| Post-deploy smoke script (`scripts/smoke.py`) | done (ran against a local server twice: 0 exit; repeat run skipped the refunded order; missing URL exits 2; dead URL exits 1. Not yet run against Render.) |
| README (11 sections, pass-rate table, empty post-mortem) | done |
| CONTEXT.md, PROGRESS.md | done |
| `.env.example`, pinned requirements, no secrets | done |
| Stretch items | skipped (must-haves first) |

## Known bugs and blockers

- **No Render deployment yet.** No Render API key or account access is available in this environment. `render.yaml` is ready. The live link is the one missing must-have.
- **LLM path not tested against a live provider, and model names not checked in the consoles.** No `GEMINI_API_KEY` or `GROQ_API_KEY` is set, and web search and page fetch were both unavailable on 30 Dec 2026. The defaults stay as given in the plan: `gemini-3.5-flash-lite` and `llama-3.3-70b-versatile`.
- **LLM path bug found and fixed (30 Dec 2026).** A local stand-in API that enforces the OpenAI-compatible tool protocol showed that tool result messages were sent without `tool_call_id` (and a tool result could follow no assistant tool call). Real providers reject such a request with HTTP 400, so the model path would have failed on every refund and silently used the rules planner. Fixed in `app/agent.py` (`run_tool_loop` and `_llm_next_step` now keep a valid transcript) and `app/llm.py` (non-JSON 200 responses are handled). `pytest -q`: 76 passed. Run with a key and `python evals/run_evals.py --live-llm` after deploy to confirm the live providers.
- **UI not viewed in a browser.** The page is served (HTTP 200 for `/`, `/static/app.js`, `/static/style.css`) and all API calls it makes are tested, but the rendered layout, pop-ups and phone view were not checked visually.
- `docs/brief/` PDFs were not in the workspace. Requirements were taken from the master prompt (sections 3 and 5 are copied into `CONTEXT.md`).

## Things waiting on the author

1. Create the public GitHub repo `Oppenheimerr` and push (this session creates the commit; push needs the author's OK or can be done here — see session log).
2. Render: New + -> Blueprint -> pick the repo -> add `GEMINI_API_KEY` and `GROQ_API_KEY` -> deploy -> copy the URL into README section 2.
3. Confirm model names in the Gemini and Groq consoles (`gemini-3.5-flash-lite`, `llama-3.3-70b-versatile`).
4. Write the post-mortem in the README (section marked `TO BE WRITTEN BY THE AUTHOR`).
5. Final private-window check on the live link.

## Eval failure log

| Test ID | Expected | Actual | Cause | Fix | Commit |
|---|---|---|---|---|---|
| — | — | — | No eval failures in any run so far. First full run: 15/15 passed (`evals/results/latest.json`, 30 Dec 2026). | — | — |

Notes from the first build (fixed before the first eval run, not eval failures): the addendum effective date format in the policy file did not match the parser, so electronics window was 30 instead of 15; `RANK` gave each category policy a different number instead of sharing rank 6; `"the shipment was cancelled"` parsed as `cancellation` instead of `not_delivered`; the abstention coverage threshold needed to be 0.7 to abstain on "automobiles". Tests were corrected to match the policy documents, not the other way round.

## Session log (newest first)

### 30 December 2026 — post-deploy smoke script

- Added `scripts/smoke.py`: polls `/api/health` (cold-start wait), reads `/api/state`, posts a chat refund request, confirms the proposal once, checks a second confirm returns 409, and checks exactly one new refund row.
- Local runs against uvicorn: pass (exit 0); a second run skipped the already refunded `ORD-1019` and used `ORD-1006`; no URL exits 2; unreachable URL exits 1.
- Documented in README ("Smoke check after deploy") and CONTEXT (folder map, commands). Not yet run against the Render URL.

### 30 December 2026 — LLM path check

- Could not check the Gemini and Groq consoles: no keys are set in this environment and web search / page fetch were unavailable. Model names remain the defaults from the plan (`gemini-3.5-flash-lite`, `llama-3.3-70b-versatile`). Confirm them in the consoles before deploy.
- Added `tests/test_llm.py` (10 tests) with a local stand-in OpenAI-compatible server that enforces the tool message protocol.
- First run: 2 tests failed. Cause: tool result messages had no `tool_call_id`, and a rule-planner step could append a tool message with no matching assistant tool call. Effect on live providers: HTTP 400, silent fallback to the rules planner.
- Fix: `agent._llm_next_step` returns the tool call id and stores a normalised assistant tool call; `agent.run_tool_loop` sends `tool_call_id` and `name` in the tool message, and starts a fresh transcript after any planner step. `llm.chat` now treats a non-JSON 200 response as a provider error.
- Re-run: `pytest -q` 76 passed (10 LLM-path tests, no protocol errors); `python evals/run_evals.py` 15/15. Live Gemini and Groq still not called.

### 30 December 2026 — full build

- Created the Python package, policy docs, schema, seed data, rules engine, tools, retrieval, agent, LLM client, API, static UI, tests and evals.
- `pytest -q`: 66 passed (76 after the LLM-path tests were added).
- `python evals/run_evals.py`: 15/15 passed, 100% per group; results saved to `evals/results/latest.json`.
- Started the app locally with uvicorn and checked `/api/health`.
- Files waiting on the author: Render deploy, live link in README, post-mortem.
