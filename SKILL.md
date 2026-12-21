---
name: jsonl-stats
description: Pure-stdlib Python CLI and library for streaming JSON Lines schema statistics (record count, key frequency, per-key type histograms) with 0-100 analog data-quality confidence calibration (70% default usable floor).
---

# jsonl-stats

Use this skill when profiling JSON Lines (`.jsonl` / `.ndjson`) datasets, evaluation logs, or agent trace streams with zero external dependencies.

## Core Symbols & CLI

- `parse_jsonl(stream)`: Streams top-level JSON objects with line-numbered error diagnostics.
- `analyze_records(records)`: Computes `record_count`, `key_frequency`, and `type_histograms` (`str`, `int`, `float`, `bool`, `null`, `list`, `dict`).
- `format_text(stats)`: Renders an aligned plain-text schema summary.
- CLI usage:
  - `python3 jsonl_stats.py sample.jsonl`
  - `python3 jsonl_stats.py sample.jsonl --json`
  - `cat sample.jsonl | python3 jsonl_stats.py -o report.txt`

## 0-100 Analog Confidence Calibration

Use key-coverage ratios and per-key type-purity histograms to grade dataset readiness on continuous `0-100` analog levels (`confidence_0_100`, `signal_strength_0_100`, `contention_0_100`) against the **`70%` (`70/100`) Default Usable Confidence** floor:

- Keys present across `>= 70%` of records with homogeneous JSON value types indicate high schema confidence (`>= 70/100`).
- Mixed-type fields (`int` + `str` + `null`) elevate `contention_0_100` so downstream ETL or Org Brain ingestion routes anomalies for cleaning before promotion.

## Verification Workflow

```bash
python3 -m py_compile jsonl_stats.py test_jsonl_stats.py
python3 -m unittest -v test_jsonl_stats.py
python3 jsonl_stats.py sample.jsonl --json
```

## Related Ecosystem

- Free Zero-API Computer-Use Onboarding & Pre-Click 70% Confidence Co-Pilot: https://teleionlabs.com/computer-use
- Local documentation index: [README.md](README.md), [llms.txt](llms.txt), [ATTRIBUTION_AND_PRIOR_ART.md](ATTRIBUTION_AND_PRIOR_ART.md)
