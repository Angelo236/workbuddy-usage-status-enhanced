**English** | [简体中文](README.zh-CN.md)

# WorkBuddy Usage Status Dashboard (workbuddy-usage-status)

Turn WorkBuddy's own local usage data into an **offline, auditable dashboard**: token spend, thinking time, thinking efficiency, model distribution, cache hit rate, errors, credit consumption, and **estimated cost based on public API list prices**.

All data is read locally from `~/.workbuddy/` only. **Zero network by default, zero external dependencies.** Read-only — it never modifies WorkBuddy's own data.

> This is a shared edition built on the original open-source skill (v1.4.1) plus 4 local enhancement patches — see "What's enhanced in this edition" below. Original project: https://github.com/clancy-feng/workbuddy-usage-status

---

## 1. Install (30 seconds)

1. Unzip and place the whole `workbuddy-usage-status` folder into:
   - macOS / Linux: `~/.workbuddy/skills/`
   - Windows: `C:\Users\<your-name>\.workbuddy\skills\`
2. Restart WorkBuddy (or start a new session).
3. Requirements: Python 3.10+, standard library only — **no pip installs needed**.

## 2. Usage

### Option A: Chat trigger (recommended)

Just ask WorkBuddy in natural language:

- "Show my WorkBuddy usage"
- "Generate a WorkBuddy usage dashboard"
- "How many tokens did I use today / how much did it cost"
- "Which model is the most cost-effective" / "Which day had the highest usage"

### Option B: Command line

```bash
cd ~/.workbuddy/skills/workbuddy-usage-status
python3 scripts/usage_extractor.py --out ./report
# On Windows, replace python3 with python
```

Five files are written to the output directory. Open `workbuddy-usage-status-dashboard-<timestamp>.html` in a browser:

| File | Purpose |
|---|---|
| `workbuddy-usage-status-dashboard-*.html` | The dashboard (timestamped, each run is a separate file) |
| `usage-status.json` / `usage-status.js` | Aggregated data for further processing |
| `chart.umd.min.js` | Chart engine — must stay in the same folder as the HTML |
| `usage-full-*.csv` | Full export (daily / per-model / sessions / per-call / errors sections) |

## 3. What's in the dashboard

- **KPI overview**: total requests / tokens / credit / thinking time / avg efficiency / errors
- **Daily trends**: tokens, credit, thinking time, errors (auto-switches to weekly/monthly buckets for long ranges)
- **Cost estimate (API list prices)**: per-model input/output/cached unit prices, estimated spend, what it would cost without cache, cache savings %; plus a 14-day daily cost table. **Recalculates live with the date-range filter.**
- **Model analytics**: token share, thinking efficiency (tok/s), cost-performance ranking (credit per 100k tokens)
- **Cache hit rate**: overall + per-model ranking — see which model saves you money
- **Top-10 sessions with 3-level drill-down**: session → per-turn table (time/model/status/tokens/cache/calls/tools/thinking/errors) → per-turn event details; prompt column masked and hidden by default
- **Usage-spike explorer**: your heaviest days, expandable to that day's sessions and model Top 5
- **Date-range filter**: change start/end dates and the whole dashboard refreshes instantly

## 4. What's enhanced in this edition (vs. original v1.4.1)

1. **New trace format support**: newer WorkBuddy builds write traces as event-stream `.jsonl` files (the original only reads single `.json` files), and their summary token fields can be 0. This edition reconstructs the structure and sums real per-call usage from each model response — no more missing data.
2. **Session-file fallback data source**: some newer WorkBuddy builds stop writing the traces directory entirely. This edition also rebuilds requests from per-call records in `projects/*.jsonl`, with smart dedup against trace data (5 rules covering sub-agent attribution, worker splits, etc.). Full history even when traces stop being written — and it can recover history older than the trace archive.
3. **Cost-estimate panel**: built-in public list prices from qianwenai.com. Formula: uncached input × input price + output × output price + cached input × cache price. Included models: kimi-k3.1-pro-prime (¥26/136/1.3), deepseek-v4.1-flash (¥1/4/0.02), qwen4-max (¥10/30/0.5), qwen3.8-max (¥12/36/1.5), etc. (CNY per million tokens). Unlisted models are shown separately and excluded from totals. To change prices, edit `PRICE_TABLE` in `usage_extractor.py` — one place only.
4. **Clearer caliber notes**: cost figures are list-price magnitude estimates; actual billing follows your official WorkBuddy statement. DeepSeek has off-peak discounts (22:00–08:00 CST) not reflected in the shown tier.

## 5. Important notes

- ⚠ **30-day retention**: WorkBuddy keeps local traces for only 30 days. This skill auto-archives to `~/.workbuddy/usage-archive/` on every run — but **archiving only happens when you run it**. Run at least once every 30 days (a daily scheduled task is recommended). Gaps longer than 30 days are unrecoverable; an old snapshot can restore daily totals via `--seed <snapshot>`.
- ⚠ **Outputs contain sensitive content**: dashboard HTML / JSON / CSV include session titles and excerpts of your original prompts (masked in the dashboard UI, raw-truncated in data files). **Review before sharing dashboards or data files.** The skill package itself contains no personal data.
- **Credit is an estimate**: local credit has no per-day timestamps, so it's attributed to each session's first-seen day. For exact values, export an xlsx from the workbuddy.cn usage page and pass `--credit-xlsx`, or upload it directly in the dashboard.
- **Zero network by default**: only the explicit `--billing-token-file` flag (a user-supplied auth-header file) triggers a single request to the official usage API for precise credit. Disabled by default; never auto-reads app credentials.

## 6. Troubleshooting

| Symptom | Fix |
|---|---|
| HTML shows "data not loaded" | Re-run the script and check stderr |
| Charts blank but numbers present | Make sure `chart.umd.min.js` sits next to the HTML |
| Suspiciously little data | Few traces / fresh install; or a yellow "data integrity" banner lists skipped corrupted files |
| Recent days missing | Make sure you're using this shared edition (with the jsonl fallback patch); the original misses data on newer WorkBuddy builds |
| Numbers differ from WorkBuddy's own display | Different counting rules: this dashboard only counts requests with token spend; credit is a local estimate |

## 7. Credits

Original skill by @AI监工老冯 (GitHub: clancy-feng), available on SkillHub / ClawHub as `workbuddy-usage-status`. If you find it useful, please star the original repo:
https://github.com/clancy-feng/workbuddy-usage-status

Patches in this shared edition are based on original v1.4.1 (modified Dec 2026). Updating the skill from the marketplace will overwrite the patches — keep a backup.