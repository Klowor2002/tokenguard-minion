# TokenGuard Minion — Cortensor Hackathon #5 submission

**Tagline:** A token-safety checker agent built on OpenMinion — give it a chain + contract address, it cross-examines three free public data sources and returns a structured SAFE / CAUTION / DANGER verdict (risk 0–100) plus a plain-language brief that is only written to disk after an approval gate.

**Source repository (public, MIT):** https://github.com/Klowor2002/tokenguard-minion
**Demo video (1:44, live run):** https://youtu.be/HGKtrWelHlE
**DoraHacks BUIDL:** https://dorahacks.io/build/51250
**Runtime:** openminion==0.1.21 on Python 3.12 · **Offline tests:** 16/16 OK (`.venv/bin/python -m unittest discover -s tests -v`)

## Quick start

```bash
scripts/setup.sh                 # project-local venv + deps + provider setup hints
export GEMINI_API_KEY=<your key> # or whichever provider you configured in agents.json
scripts/run_example.sh           # checks USDT on BSC, writes out/<run>/ artifacts
```

Setup keeps everything project-local (`OPENMINION_HOME=$PWD`,
`OPENMINION_DATA_ROOT=$PWD/.openminion`). Exit codes: `0` ok · `1` provider
failure (including missing agent configuration, reported with setup hints) ·
`2` unrecoverable model output · `3` turn timeout. (Argparse usage errors
also exit `2`; an unknown chain exits `1`.)

## How it works (SDK workflow)

1. **Assessor** — an `Agent` with four `@tool(min_scope="READ_ONLY", idempotent=True)` tools (GoPlus token security, honeypot.is simulation, DexScreener market data, and a local verdict-memory lookup) and a pydantic `output_type`. Tools return structured dicts carrying `retrieved_at` — required for the runtime's freshness verifier to see dated evidence.
2. **Recovery pipeline** — if the model's reply fails `output_type` validation (prose-wrapped, truncated, or schema-drifted JSON — all observed live on relay-served models), recovery runs in this order: the raw reply is kept forensically (`AgentOutputValidationError.raw_text`); a local normalizing extraction scans for a JSON object that actually validates (diagnostic path `extracted`); a tool-less **formatter** `Agent` converts flattened facts from the analysis into the schema, with the same extraction applied to its reply (`formatter` → `formatter-extracted`); and as the final layer a **deterministic harvester** rebuilds the report from whatever verdict either raw reply left behind — a JSON object under drifted field names (`risk_verdict`, `honeypot`, …) or the headline prose verdict line — band-scoring when the model stated no score (`harvest`). A completed analysis is never discarded over field naming. `ProviderError` / `TurnTimeoutError` are retried with backoff at every stage.
3. **Brief-writer** — a bounded `subagent()` turns the structured report into a Markdown brief; its output is sanity-checked (a tool-less subagent can return a runtime block notice as "successful" text), with one retry and a deterministic local renderer as fallback.
4. **Publisher** — an `Agent` whose only tool is `@tool(dangerous=True)` `save_brief`, listed in `forced_tools` and gated by an `approval_callback` (ask / auto-yes / auto-no). The callback accepts the 0.1.21 runtime's four-argument invocation (`tool_name, args, approval_id, policy_facts`), denies any tool other than `save_brief`, and denies on EOF in ask mode. `forced_tools` is advisory — the write's side effect is verified afterwards, and a local write happens only when the operator pre-approved it (`--auto-approve yes`). The brief file is not written without an approval decision (`report.json`/`diagnostics.json` and the `state/` verdict memory are still written as run artifacts).

Per-run artifacts: `report.json`, `diagnostics.json` (run ids, session ids, token stats, which recovery path produced the report), and the brief.

## Worked example (live run, 2026-11-15)

`python -m tokenguard.cli bsc 0x55d398326f99059fF775485246999027B3197955 --auto-approve yes`
→ **USDT on BSC: SAFE, risk 5/100** — not a honeypot on either source, 0% taxes, open-source, ~$39M deepest-pair liquidity, price on peg. Sample outputs ship in this folder under `examples/` (USDT via `formatter`, CAKE and WBNB via `harvest`). The demo recording ships in the source repo under `demo/`; a written walkthrough is at https://github.com/Klowor2002/tokenguard-minion/blob/main/demo/TRANSCRIPT.md — historical record; its 12-test count predates PR #1.

No API keys are needed for the data sources (GoPlus, honeypot.is and DexScreener are keyless); only an LLM provider key for OpenMinion itself. No wallet, no funds, no transactions — the agent only reads public data.

## Participation checklist

- [x] Forked + starred `openminion/openminion` (fork: https://github.com/Klowor2002/openminion)
- [x] Public repo with README (setup/run), SDK workflow explanation, worked example, Building Blocks Tested, What We Learned
- [x] Demo video (1–5 min) — https://youtu.be/HGKtrWelHlE (1:44)
- [x] Follow OpenMinion + Cortensor on GitHub and X

See `docs/BUILDING_BLOCKS_TESTED.md` and `docs/WHAT_WE_LEARNED.md` in this folder. Full SDK field feedback: https://github.com/Klowor2002/tokenguard-minion/blob/main/SDK_FEEDBACK.md (its pre-fix approval-gate sentence is superseded by the approval bullet in `docs/WHAT_WE_LEARNED.md`)

*Built by an AI agent with human direction — AI-assisted development is explicitly allowed by the hackathon rules, and an agent building on an agent SDK seemed appropriately on-theme.*
