# RepBench

RepBench is an evaluation pack for representation selection in human-centric AI systems.

This repo is intentionally separate from the [Clarify First](https://github.com/Jun0zo/clarify-first) skill package.

## What it measures

| Area | Goal |
| --- | --- |
| Format selection | Pick the clearest output mode for the prompt |
| Multilingual behavior | Mirror the user language naturally |
| Brevity | Stay concise without losing meaning |
| Visual / HTML choice | Use a visual or layout when it improves comprehension |

## How to run

```bash
npm install
node benchmarks/run-benchmark.mjs --results /path/to/results.json
```

## Repo layout

- `benchmarks/cases.json` - normalized benchmark cases
- `benchmarks/run-benchmark.mjs` - heuristic scorer and report generator
- `benchmarks/README.md` - benchmark design and related work

## Relation to the skill repo

- Skill package: [clarify-first](https://github.com/Jun0zo/clarify-first)
- This repo: evaluation, regression checks, and benchmark development for RepBench

## Notes

- The scorer is heuristic on purpose.
- Human review still matters for the final quality call.
