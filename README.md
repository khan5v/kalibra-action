# Kalibra Action

GitHub Action for [Kalibra](https://github.com/khan5v/kalibra) — statistical regression detection for AI agent traces.

Compares two JSONL trace files, runs quality gates, and posts a markdown report as a PR comment.

## Usage

### With config file

```yaml
- uses: khan5v/kalibra-action@v1
  with:
    baseline: baselines/production.jsonl
    current: current.jsonl
    config: kalibra.yml
```

### With inline gates

```yaml
- uses: khan5v/kalibra-action@v1
  with:
    baseline: baselines/production.jsonl
    current: current.jsonl
    require: |
      success_rate_delta >= -5
      cost_delta_pct <= 20
```

### Full workflow example

```yaml
name: Agent Quality Gate
on: [pull_request]

jobs:
  kalibra:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
    steps:
      - uses: actions/checkout@v5

      - name: Run evaluation
        run: python eval.py --output current.jsonl

      - name: Quality gate
        uses: khan5v/kalibra-action@v1
        with:
          baseline: baselines/production.jsonl
          current: current.jsonl
          config: kalibra.yml
```

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `baseline` | Yes | | Path to baseline JSONL trace file |
| `current` | Yes | | Path to current JSONL trace file |
| `require` | No | | Threshold expressions, one per line (replaces config gates) |
| `config` | No | | Path to kalibra.yml config file |
| `post-comment` | No | `true` | Post markdown report as PR comment |
| `verbose` | No | `false` | Show CIs, per-task/per-span detail |
| `python-version` | No | `3.12` | Python version to use |
| `kalibra-version` | No | latest | Kalibra version to install |

## Outputs

| Output | Description |
|--------|-------------|
| `direction` | Overall direction: `upgrade`, `same`, `degradation`, `inconclusive`, `n/a` |
| `passed` | Whether all quality gates passed: `true` or `false` |
| `report` | Path to the generated markdown report file |

## What it does

1. Installs Kalibra from PyPI
2. Runs `kalibra compare` via the Python API
3. Prints terminal output in the Actions log
4. Generates a markdown report
5. Posts the report as a sticky PR comment (on pull_request events)
6. Exits with code 1 if any quality gate fails

## License

MIT
