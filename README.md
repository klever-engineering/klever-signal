# Klever Signal

I built Klever Signal to help teams see where coding agents repeat work, lose context, or make unusually many tool calls.

The Node.js CLI turns local Codex logs into an audit report with evidence, suggested changes, and metrics to check afterward.

Built by [Alián Rigñack](https://github.com/arignack).

[![CI](https://github.com/klever-engineering/klever-signal/actions/workflows/ci.yml/badge.svg)](https://github.com/klever-engineering/klever-signal/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Try it with a synthetic session

Use Node.js 20+ and a Bash-compatible shell. This demo creates one synthetic Codex session in a temporary directory. Node.js runs the CLI directly from the checkout.

```bash
git clone https://github.com/klever-engineering/klever-signal.git
cd klever-signal

demo_dir=$(mktemp -d)
mkdir -p "$demo_dir/sessions"
cat > "$demo_dir/sessions/rollout-demo.jsonl" <<'JSONL'
{"type":"session_meta","payload":{"session_id":"demo"}}
{"type":"turn_context","payload":{}}
{"type":"compacted","payload":{}}
{"type":"compacted","payload":{}}
JSONL

node bin/klever-signal.js --codex-home "$demo_dir" --format html --output reports/demo.html
```

Open `reports/demo.html` in a browser. The report shows one session, two context compactions, and **KS003 · Context churn**. The rule shows what triggered the finding, a suggested change to the agent handoff, and how to verify it.

## See a larger report

These screenshots show a point-in-time audit of 246 Codex sessions.

![Klever Signal audit overview](docs/screenshots/klever-signal-overview.png)

_Overview of the findings, rule inventory, and session distributions._

![Klever Signal rule details](docs/screenshots/klever-signal-rules.png)

_Each rule connects a signal to a suggested change, a verification step, and an outcome metric._

## What the CLI does

The Codex adapter reads rollout logs and counts turns, compactions, tool calls, and reported token usage. It groups sessions that share a fingerprint of their first actionable prompt. The CLI produces Markdown, HTML, and JSON.

Rules use stable IDs such as `KS003`. A finding gives you evidence to investigate, a proposed intervention, and a way to measure the result. Review the source session before acting on a threshold, and compare the named metric after the change.

| Rule | Pattern | Default signal | Practical response |
| --- | --- | --- | --- |
| `KS001` | Retry loop | A materially identical actionable prompt appears across sessions | Record the new evidence, workspace change, or strategy before retrying |
| `KS002` | Context sprawl | A session reaches 15 or more turns | Split the work at a clear boundary and carry a structured handoff |
| `KS003` | Context churn | At least two compactions, or compaction events equal to at least 15% of turns | Carry outcomes, decisions, non-goals, verification state, and blockers across compactions |
| `KS004` | Cache instability | Cached input is below 30% of reported input tokens | Keep durable instructions and tool contracts in a stable prefix |
| `KS005` | Tool-loop hotspot | A session reaches three times the average tool-call volume, with a floor of 50 calls | Decide what evidence the next batch should collect and when to stop |

## Audit your own sessions

Pass the path to your Codex home, which contains `sessions/`. Substitute that path for `./my-codex-home` below. Choose `--format markdown`, `--format html`, or `--format json` and give the report an output path.

```bash
node bin/klever-signal.js --codex-home ./my-codex-home --format markdown --output reports/audit.md
node bin/klever-signal.js --codex-home ./my-codex-home --format json --output reports/audit.json
node bin/klever-signal.js resume --codex-home ./my-codex-home --rule KS003 --output reports/ks003.md
```

Use `resume` with a rule from your report to get an implementation brief and a representative session example. The brief includes a suggested change, a verification step, and a metric to compare before and after.

The CLI reads transcripts in place and makes no network requests. Reports use derived metrics, source-relative paths, and prompt fingerprints. JSON output also includes the input directory path and session IDs. Review reports before sharing.

You can also run the CLI directly from GitHub with `npx --yes github:klever-engineering/klever-signal --help`. See the [release guide](docs/releasing.md) for npm publication steps.

## Development

```bash
npm test
npm run smoke
```

See the [changelog](CHANGELOG.md), [architecture](docs/architecture.md), [rule reference](docs/rules.md), [contributing guide](CONTRIBUTING.md), [security policy](SECURITY.md), and [code of conduct](CODE_OF_CONDUCT.md).

Before cutting a release, run the tests and the synthetic audit, review the package contents and license, and follow the [release checklist](docs/releasing.md).
