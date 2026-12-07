# Expiry VWAP Lab

Records and analyses the 15:00–15:45 IST window on NIFTY/SENSEX expiry days under SEBI's CAS 2.0 rules (from 7 Dec 2026):

- **Engine A:** live projection of the expiry settlement price from the 15:00–15:30 constituent VWAPs, with an uncertainty band.
- **Engine B:** settlement-implied fair value of expiring options against the executable book, with gated alerts.
- **Engine C:** 15:30–15:45 closing-auction radar (IEP-implied index, imbalance, next-week futures basis change).

**Observation only. No order placement, by design.**

## Read in this order
1. `docs/DUE_DILIGENCE.md`: what to verify before trusting anything
2. `docs/SPEC.md`: requirements, math, architecture
3. `docs/RUNBOOK.md`: what to run, when, this week
4. `docs/PROMPTS.md`: build prompts for Claude Code in VS Code
5. `CLAUDE.md`: rules the coding agent follows

## Quickstart
```bash
python -m pip install --user uv     # once
python -m uv sync
cp .env.example .env                # UPSTOX_ACCESS_TOKEN = Upstox *analytics* token (read-only, 1 year)
python -m uv run python -m evl resolve --index NIFTY --date 2026-12-08          # spot = live LTP; or --spot 26000
python -m uv run python -m evl check-feed --minutes 5 --date 2026-12-08
python -m uv run python -m evl record --from 14:50 --to 15:50 --date 2026-12-08
python -m uv run pytest -q && python -m uv run ruff check src tests
```
`config/settings.toml` is created from `settings.example.toml` on first run.

**Windows note:** Application Control on this machine blocks the generated `evl.exe` launcher (and, once, pyarrow's
Parquet DLL), so always run `python -m evl` through `uv run`. If Parquet can't load, tick parts are written as
Arrow IPC (`part-*.arrow`) instead; raw `.bin.zst` recording never depends on it.

## Outputs
| Path | What |
|---|---|
| `data/universe/<date>.json` | resolved instruments + counts |
| `data/raw/<date>/feed-HHMMSS.bin.zst` | **source of truth**: `[u64 recv_ns][u32 len][protobuf]`, little-endian, zstd |
| `data/raw/<date>/events.jsonl`, `session.json` | connects/disconnects/market status; versions, config hash, clock status |
| `data/ticks/<date>/part-*.parquet` | decoded ticks (SPEC §9.2 + `ltt_ms`, `feed_ts_ms`) |
| `out/<date>/check-feed-HHMMSS.json` | per-key feed health and field presence |
