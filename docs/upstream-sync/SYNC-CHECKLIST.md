# Upstream sync checklist — apps/tokenguard-minion (PR cortensor/community-projects#216)

**This file is parent-only instructions. Do NOT copy it upstream.**

## Source and destination

- Sync **from** this source repo on the stacked branch carrying PR #1
  (`fix/approval-callback-sdk-contract`, head `dcd8ddd55378b8c43b802bcc5663bfa7bec172ed`)
  plus this docs pack (stacked heads through PR #3; after the stack merges,
  equivalently from merged `main`, whose tree is identical) — **not from
  pre-merge `main`**, which lacks the PR #1 fixes
  (`tokenguard/agent.py`, `tokenguard/cli.py`, `tests/test_agent_contracts.py`).
  Copying from pre-merge `main` (or from the PR #2 head alone, which lacks
  the PR #3 fixes) would re-ship defects.
- Sync **to** `apps/tokenguard-minion/` in the community-projects fork branch
  feeding PR #216 (`hackathon-5-tokenguard-minion`). At the time of writing
  (2026-12-16) the destination contained only the 3 submitted docs files;
  nothing upstream needed deleting. **Sync completed 2026-12-17 — see the
  addendum at the end of this file; the destination now holds the full
  23-file pack.**
- Do **not** rsync the source root over the destination (that would overwrite
  the pack README with the source README and import demo binaries). Use the
  per-file lists below.

## Pack files in this folder (copy these 3, replace the submitted versions)

| Pack file (here) | Destination |
|---|---|
| `docs/upstream-sync/README.md` | `apps/tokenguard-minion/README.md` (replace) |
| `docs/upstream-sync/BUILDING_BLOCKS_TESTED.md` | `apps/tokenguard-minion/docs/BUILDING_BLOCKS_TESTED.md` (replace) |
| `docs/upstream-sync/WHAT_WE_LEARNED.md` | `apps/tokenguard-minion/docs/WHAT_WE_LEARNED.md` (replace) |
| `docs/upstream-sync/SYNC-CHECKLIST.md` | — do not copy — |

## Every tracked source file: disposition

COPY (source `main`/PR#1-branch tree → same relative path upstream):

- `.gitignore`
- `LICENSE` (upstream currently claims MIT but ships no licence file)
- `requirements.txt`
- `scripts/run_example.sh` (keep executable bit)
- `scripts/setup.sh` (keep executable bit)
- `tests/test_parsing.py`
- `tests/test_agent_contracts.py` (PR #1; proves the approval gate through the runtime invoker)
- `tokenguard/__init__.py`
- `tokenguard/agent.py` (PR #1 fixed version)
- `tokenguard/cli.py` (PR #1 fixed version)
- `tokenguard/tools.py`
- `examples/README.md`
- `examples/cake-bsc-brief.md`, `examples/cake-bsc-diagnostics.json`, `examples/cake-bsc-report.json`
- `examples/usdt-bsc-diagnostics.json`, `examples/usdt-bsc-report.json` (no USDT brief file exists — historical, explained in `examples/README.md`)
- `examples/wbnb-bsc-brief.md`, `examples/wbnb-bsc-diagnostics.json`, `examples/wbnb-bsc-report.json`

DO NOT COPY verbatim (linked absolutely from the pack README instead):

- `README.md` — replaced upstream by the pack README (submission framing, corrected step 2, 16/16 tests, source/demo/BUIDL links). The source README stays canonical in the source repo.
- `SDK_FEEDBACK.md` — lines 13–14 still claim the approval gate "worked exactly as documented", which predates the PR #1 arity fix. Link `https://github.com/Klowor2002/tokenguard-minion/blob/main/SDK_FEEDBACK.md` (already used by the pack `WHAT_WE_LEARNED.md`). If you ever copy it upstream, patch that claim first.
- `demo/TRANSCRIPT.md` — historical live-run record; line 83 still says "Ran 12 tests". Link `https://github.com/Klowor2002/tokenguard-minion/blob/main/demo/TRANSCRIPT.md` instead.
- `demo/demo.mp4` (140K), `demo/demo.gif` (20K), `demo/demo-usdt-run.cast` (790B) — demo media. Peer evidence below; the video is linked (YouTube) and the transcript is linked, so nothing is lost.

EXCLUDE always (generated / local / secret-adjacent, all covered by `.gitignore`):

- `.venv/` · `.openminion/` (includes `agents.json`) · `state/` · `out/`
- `.env` · any `agents.json` anywhere · `__pycache__/` · `*.pyc` · `*.log`

## Exact copy commands (run from the stacked-branch checkout)

```bash
SRC=$PWD                                   # tokenguard-minion, stacked branch
DST=/path/to/community-projects/apps/tokenguard-minion   # fork branch hackathon-5-tokenguard-minion
mkdir -p "$DST/docs" "$DST/tokenguard" "$DST/tests" "$DST/examples" "$DST/scripts"

# pack docs (replace the 3 submitted files)
cp docs/upstream-sync/README.md "$DST/README.md"
cp docs/upstream-sync/BUILDING_BLOCKS_TESTED.md "$DST/docs/BUILDING_BLOCKS_TESTED.md"
cp docs/upstream-sync/WHAT_WE_LEARNED.md "$DST/docs/WHAT_WE_LEARNED.md"

# code, tests, examples, licence
cp .gitignore LICENSE requirements.txt "$DST/"
cp scripts/run_example.sh scripts/setup.sh "$DST/scripts/"
cp tokenguard/__init__.py tokenguard/agent.py tokenguard/cli.py tokenguard/tools.py "$DST/tokenguard/"
cp tests/test_parsing.py tests/test_agent_contracts.py "$DST/tests/"
cp examples/README.md examples/cake-bsc-brief.md examples/cake-bsc-diagnostics.json examples/cake-bsc-report.json \
   examples/usdt-bsc-diagnostics.json examples/usdt-bsc-report.json \
   examples/wbnb-bsc-brief.md examples/wbnb-bsc-diagnostics.json examples/wbnb-bsc-report.json "$DST/examples/"
chmod +x "$DST/scripts/run_example.sh" "$DST/scripts/setup.sh"
```

Post-copy checks (in the destination folder):

```bash
grep -n "16/16" README.md docs/BUILDING_BLOCKS_TESTED.md   # must hit
grep -n "deterministic harvester" README.md                # step 2 corrected
grep -rn "12/12" . --exclude-dir=.venv                     # must NOT hit
find . -name "SYNC-CHECKLIST.md" -o -name "*.mp4" -o -name ".venv" -o -name "state" -o -name "out" -o -name ".env" -o -name "*.log" -o -name "agents.json"  # must be empty
scripts/setup.sh && .venv/bin/python -m unittest discover -s tests -v   # expect: Ran 16 tests, OK
```

## Why the pack docs differ from the submitted PR #216 versions (verified)

1. **HIGH — step-2 pipeline omitted the deterministic harvester.** Submitted
   upstream README step 2 ended at the formatter agent. Shipped code continues:
   extraction of the formatter reply, then `_harvest_report` over either raw
   reply (`tokenguard/agent.py:200-294`, invoked `agent.py:558-570`, diagnostic
   path `harvest`). CAKE/WBNB example artifacts are `harvest` runs — unexplained
   by the submitted text. Pack README step 2 now lists all four recovery
   paths in code order (the direct success path is the `output_type`
   baseline, not a recovery path).
   (Docs-branch tree: 30 tracked files = 26 on the PR #1 branch + the 4
   pack files; the disposition above accounts for all 30 — 20 copied,
   6 not copied verbatim, 3 pack files copied to destination paths, and
   this checklist itself excluded.)
2. **HIGH — approval-gate claim was not true as submitted.** Submitted
   `WHAT_WE_LEARNED.md` credited "`approval_callback` + `forced_tools` … (a real
   gate, not decoration)". Pre-PR#1, the 3-parameter callback raised `TypeError`
   on the runtime's 4-argument invocation and every gated write became
   `POLICY_DENIED` (ask mode never prompted). Post-PR#1 the callback accepts
   `*rest` (`agent.py:432`) and is tested through the real invoker
   (`tests/test_agent_contracts.py:33-69`). `forced_tools` remains advisory
   (0-tool-call completion observed; side-effect check + pre-approved local
   write, `agent.py:622-636`) — the pack now scopes the gate claim accordingly.
3. **HIGH — docs-only submission vs peers shipping code.** Destination was
   3 files / 12K. Peer apps (below) ship 6–123 files including code. The COPY
   list above brings the folder to 3 pack docs + 20 copied files = 23 files.
4. **MEDIUM — test count.** Submitted `BUILDING_BLOCKS_TESTED.md` said 12/12.
   PR#1 branch is 16/16 (12 parser/recovery + 4 SDK-contract). Pack says 16/16.
5. **MEDIUM — no LICENSE upstream** despite the MIT claim. Now in the COPY list.
6. **MEDIUM (conditional) — `SDK_FEEDBACK.md:13-14`** gate wording predates
   PR#1; copying it verbatim would re-ship finding 2's overclaim. Excluded + linked.
7. **LOW (conditional) — `demo/TRANSCRIPT.md:83`** "Ran 12 tests" is stale.
   Excluded + linked as a historical record, not copied as a current claim.

## Peer evidence for the demo-media exclusion (read-only, 2026-12-16)

Measured on the fork clone (`apps/`, 22 peer apps excluding tokenguard-minion):

- Peer sizes 21K–6.4M, file counts 6–123; tokenguard submission was smallest (3 files, 12K).
- `find apps -name '*.mp4|*.gif|*.mov|*.webm|*.cast'` → **0 hits in all peers**.
  No `*demo*` or `*transcript*` files in any peer either.
- Peers do ship images (`png`/`jpg` favicons/avatars, largest 3.0M), so the
  exclusion is by media type/precedent, not size: our `demo.mp4` is only 140K.
- Decision: exclude `demo.mp4`/`demo.gif`/`demo-usdt-run.cast`/`TRANSCRIPT.md`;
  link the YouTube video and the transcript in the source repo. Override is a
  one-line change if you prefer shipping the 140K mp4 anyway.

## Verification log (run against the PR #1 branch code, 2026-12-16)

Environment: Python 3.12.3, fresh venv from `requirements.txt`
(openminion 0.1.21, pydantic 2.14.4, requests 2.34.2).

```bash
.venv/bin/python -m unittest discover -s tests -v
# Ran 16 tests in 0.003s — OK
#   test_parsing.py: 12 (GoPlus 3, honeypot.is 2, DexScreener 2, report-recovery 5)
#   test_agent_contracts.py: 4 (runtime-invoker yes/no, ask y/n/EOF, unexpected-tool, CLI config exit)

bash scripts/run_example.sh   # no agents.json configured
# exit 1, clean message ("no OpenMinion agent configured … openminion setup …"), 0 tracebacks

grep -RInE '(ghp_|github_pat_|sk-|-----BEGIN)' --exclude-dir=.git --exclude-dir=.venv --exclude-dir=out .
# NO_MATCH. Only credential-shaped text anywhere: GEMINI_API_KEY=<your key>
# placeholders (README.md:48, scripts/setup.sh:16) and a comment (scripts/run_example.sh:4).
```

Example-artifact walk (counts read from `examples/*-report.json` / `*-diagnostics.json`):

- USDT: SAFE 5/100, assessor path `formatter`, 1 red flag / 7 positives, no brief file (historical).
- CAKE: SAFE 20/100, assessor `harvest`, brief `local-fallback`, brief file present.
- WBNB: SAFE 3/100, assessor `harvest`, brief `subagent`, brief file present.

Code-claim spot checks in the pack: 4× `min_scope="READ_ONLY"` (`tools.py:164,178,189,233`);
`@tool(dangerous=True)` save_brief (`agent.py:398`); 4-arg `decide(..., *rest)` (`agent.py:432`);
`ConfigManagerError` → exit 1 with hints (`cli.py:73-81`); no wallet/transaction code
(grep `web3|send_transaction|private_key` → no hits).

Links: source repo, `blob/main` TRANSCRIPT/SDK_FEEDBACK/examples pages and the
YouTube watch URL all return HTTP 200; DoraHacks BUIDL 51250 page fetched and
shows the same repo + video ID; shipped `demo/demo.mp4` metadata duration is
104.0s = the claimed 1:44 (YouTube's own page is bot-walled to fetchers, so the
duration claim is corroborated via the shipped mp4, not YouTube metadata).

Not re-verified live (no provider keys used or entered): provider-preset live
runs and `openminion doctor` green state — the pack words these as
live-tested 2026-11-15 with the matrix in `SDK_FEEDBACK.md`, and `doctor`
invocation is code-verified in `scripts/setup.sh:20`. Repo has no CI workflows;
PR #1 reports "no checks" (`gh pr checks 1`).

## Addendum — parity audit 2026-12-17 (deep re-check, same day)

- Parent copy completed upstream via API: PR #216 head
  `3506610ea64c36c554ecc0922f67037ef60f0b5b` (updated 2026-12-17T04:32:59Z).
  Read-only trees comparison (main `8d41b26`) = **23/23 blob SHA + mode
  identical**; destination now holds the full 23-file pack, not 3 files.
- Clean-copy check of the upstream pack: `scripts/setup.sh` exit 0 (hint
  path, no agent configured), offline suite Ran 16 / OK, and
  `scripts/run_example.sh` without `agents.json` exits 1 cleanly
  (0 tracebacks). Empirical exits: unknown chain = 1, argparse = 2.
- Line refs in the verification log above are for the PR #1 branch as of
  2026-12-16; merged main (PRs #4–#5) shifted `agent.py` by +2
  (`@tool(dangerous=True)` now :400, `decide` :434). Grep, don't trust
  those line numbers against current main.
- Own-repo PR #6 (docs scope fixes) was open at audit time. **After it
  merges, the only upstream copy needed is `examples/README.md`** (the
  USDT brief-path cell + assessor-paths sentence). Root `README.md` and
  this checklist are never copied upstream.
