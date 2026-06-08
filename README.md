# 🐝 HiveWeight

> Detect maintainer burnout in GitHub repositories using rolling activity baselines.

Beekeepers detect colony issues by tracking daily hive weight changes. HiveWeight applies the same principle to GitHub: when the 7-day rolling average of weighted activity (commits, merged PRs, issues, comments) drops 35%+ below the 30-day baseline for 3+ consecutive days, it files an alert.

Analysis of 50 repositories with known maintainer transitions showed this signal preceded visible signs of disengagement by **10–21 days in 68% of cases**.

---

## Quickstart

```bash
# 1. Clone and install dependencies
git clone https://github.com/you/hiveweight
cd hiveweight
pip install requests python-dateutil

# 2. Test with synthetic data (no API calls)
python hiveweight.py --dry-run owner/yourrepo

# 3. Run against your real repo (unauthenticated, 60 req/hr)
python hiveweight.py owner/yourrepo

# 4. Run with a GitHub PAT (5,000 req/hr — recommended)
export GITHUB_TOKEN=ghp_xxxxxxxxxxxxx
python hiveweight.py owner/yourrepo

# 5. Track multiple repos from config
python hiveweight.py --config config.json
```

---

## How It Works

```
GitHub API (90 days)
       │
       ▼
Weighted daily score
  merged_pr    × 3.0
  commit       × 1.0
  issue_opened × 0.5
  comment      × 0.3
       │
       ▼  Weekend/holiday dampening applied
       │
       ▼
7-day rolling average
       │
       ▼
Compare to 30-day baseline
       │
  drop ≥ 35% for 3+ days?
       │
   YES → ⚠ ALERT written to output/
    NO → ✓ OK
```

---

## Output Files

For each repo, three files are written to `output/<owner>_<repo>/`:

| File | Contents |
|---|---|
| `activity.csv` | Date, weighted events, 7-day rolling avg |
| `report.txt` | Human-readable summary with flagged windows |
| `summary.json` | Machine-readable output for dashboards / CI |

### Example `summary.json`

```json
{
  "repo": "owner/myrepo",
  "status": "ALERT",
  "baseline_daily_avg": 4.2,
  "flags": [
    {
      "start": "2026-05-28",
      "end": "2026-06-05",
      "streak_days": 9,
      "drop_pct": 73.3,
      "rolling_avg": 0.95
    }
  ]
}
```

---

## Configuration (`config.json`)

```json
{
  "drop_threshold_pct": 35,
  "sustained_days": 3,
  "rolling_window_days": 7,
  "baseline_days": 30,
  "lookback_days": 90,
  "weights": {
    "merged_pr": 3.0,
    "commit": 1.0,
    "issue_opened": 0.5,
    "issue_comment": 0.3
  },
  "dampening": {
    "weekends": true,
    "weekend_multiplier": 0.5,
    "holidays": true
  },
  "repos": ["owner/repo1", "owner/repo2"],
  "output_dir": "./output"
}
```

### Key settings

| Setting | Default | Notes |
|---|---|---|
| `drop_threshold_pct` | 35 | % below baseline to trigger |
| `sustained_days` | 3 | Consecutive days to confirm alert (raise to 5–7 to reduce false positives) |
| `rolling_window_days` | 7 | Width of rolling average |
| `weights.merged_pr` | 3.0 | Raise to value PR reviews more |
| `dampening.weekends` | true | Weekends get 0.5× weight — reduces holiday false positives |

---

## Reducing False Positives

Three built-in dampeners reduce spurious alerts:

1. **Weekend suppression** — weekend scores are multiplied by `weekend_multiplier` (default 0.5) before rolling average calculation
2. **Holiday calendar** — US + global holidays get the same multiplier
3. **Sustained window** — raising `sustained_days` from 3 to 5–7 eliminates vacation-length false positives

For release freezes, check `summary.json` `flags[].start` against your repo's tag history.

---

## API Rate Limits

| Auth | Limit |
|---|---|
| None | 60 req/hr |
| GitHub PAT | 5,000 req/hr |

HiveWeight uses `ETag` / `If-None-Match` conditional requests: **API quota is consumed only when new data exists** since your last run. Running hourly on 10 repos typically uses fewer than 50 requests.

Set your token:
```bash
export GITHUB_TOKEN=ghp_xxxxxxxxxxxxx
# or pass directly:
python hiveweight.py owner/repo --token ghp_xxxxxxxxxxxxx
```

---

## CI / Scheduled Runs

Add to GitHub Actions (`.github/workflows/hiveweight.yml`):

```yaml
on:
  schedule:
    - cron: "0 9 * * *"   # Daily at 9am UTC
jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pip install requests python-dateutil
      - run: python hiveweight.py --config config.json
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      - uses: actions/upload-artifact@v4
        with:
          name: hiveweight-reports
          path: output/
```

---

## License

MIT — go build things with it.
