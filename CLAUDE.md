# CLAUDE.md: operating instructions for the coding agent

You are building **Expiry VWAP Lab**, a local, observation-only tool that records and analyses the 15:00–15:45 IST window on Indian index expiry days under SEBI's CAS 2.0 rules (effective 7 Dec 2026).

## Read first, every session
1. `docs/SPEC.md`: requirements, math, architecture. **It is the contract.** If code and SPEC disagree, stop and ask.
2. `docs/DUE_DILIGENCE.md`: open questions. Anything marked ❓ must be a config flag, never an assumption baked into code.
3. `docs/RUNBOOK.md`: live-session timeline (deadlines drive priorities).

## Hard rules
- **Never** call any order, GTT, position-modifying or fund-transfer endpoint. No code path may import an order API. If asked to, refuse and point to SPEC §1 non-goals.
- **Recording is sacred.** The socket reader does only read → timestamp → write raw → enqueue. No parsing-heavy work, no logging spam, no awaits on disk in the reader.
- **Engine is pure.** `src/evl/engine/*` must not import network, filesystem, `time`, or `datetime.now`. Time comes from ticks. Same input → same output, byte for byte.
- Window boundaries use **exchange timestamps**, IST (`Asia/Kolkata`), never naive datetimes.
- Never compute edge against LTP. Use best bid/ask + quantity (SPEC §7.2).
- Never sum `ltq` for volume. Use `vtt` deltas or the `atp·vtt` exact method (SPEC §6.2–6.3).
- Secrets only via `.env` (git-ignored). Never print tokens. Never commit `data/`, `out/`, `reports/` raw outputs.
- No new dependency without saying why, in one line, in the PR/commit message. Prefer the stdlib.

## Stack
Python 3.11+, `uv` for env, `upstox-python-sdk` (or `websockets` + `protobuf` with the V3 `.proto`), `pyarrow`, `numpy`, `zstandard`, `rich`, `typer`, `pydantic-settings`, `pytest`, `hypothesis`. Type hints everywhere; `ruff` + `mypy --strict` on `src/evl/engine`.

## Working style
- Work in the phase order of SPEC §12. Don't start a later phase until the current one's acceptance checks pass.
- For each task: (1) restate the acceptance criteria, (2) write tests first for engine code, (3) implement, (4) run `pytest -q` and `ruff`, (5) show a short diff summary and the next step. Stop for review at the end of each phase.
- When a field's meaning is uncertain (e.g. `iiqM` sign), write code that **logs it raw** and computes the derived value behind a config flag.
- Keep modules small (< 300 lines). Docstrings must cite the SPEC section they implement, e.g. `"""SPEC §6.2 exact window VWAP."""`.
- Numbers: float64 for prices; never round inside the engine; round only in the UI.
- Commit messages: `phaseN: <what>`; small commits.

## Definition of done (any phase)
Tests green · ruff clean · works in replay on the latest fixture · README/CLI help updated · no TODOs in engine code without a linked D-item.
