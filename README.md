# llm-cache-policy-check

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check llm-cache-policy-check`. This repository is archived.

Check LLM response cache policies for privacy, TTL, and key-scope gaps.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `no-ttl` | high | Cache TTL missing | Set cache TTL |
| `pii-cache` | medium | PII may be cached | Disable or isolate sensitive caching |
| `global-scope` | low | Cache scope is global | Use tenant or user scoped keys |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/llm-cache-policy-check.git
cd llm-cache-policy-check
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
cache enabled ttl none pii true scope global
```

```bash
llm-cache-policy-check examples/sample.txt
```

```text
# llm-cache-policy-check report

risk level: **high**
score: `9`
records scanned: `1`

## Findings

- **high** `no-ttl` in `line:1`: cache TTL missing
  - recommendation: set cache TTL
- **medium** `pii-cache` in `line:1`: PII may be cached
  - recommendation: disable or isolate sensitive caching
- **low** `global-scope` in `line:1`: cache scope is global
  - recommendation: use tenant or user scoped keys
```

A record that passes every check looks like this:

```text
cache enabled ttl 1h pii false scope tenant
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/llm_cache_policy_check/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
