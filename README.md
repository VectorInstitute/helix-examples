# helix-examples

A curated gallery of reproducible autonomous research helices, built with the
[helix](https://github.com/VectorInstitute/helix) framework.

Each example is a standalone git repo included here as a git submodule. Its commit
history is the research trail. `experiments.tsv` is the proof.

## Examples

| Helix | Domain | Optimizes |
|---|---|---|
| [helix-inference-opt](https://github.com/VectorInstitute/helix-inference-opt) | AI/ML | LLM inference throughput (`tokens_per_sec`) on WikiText-2 |
| [helix-nanolm](https://github.com/VectorInstitute/helix-nanolm) | AI/ML | GPT pretraining quality (`val_bpb`) within a fixed 5-minute budget |

## Quickstart

```bash
pip install helices

git clone --recurse-submodules git@github.com:VectorInstitute/helix-examples.git
cd helix-examples/inference-opt

uv run prepare.py   # one-time: download model + dataset
helix run
```

## Adding a new example

1. Create a new standalone helix repo (e.g. `VectorInstitute/helix-<name>`).
2. Add it as a submodule: `git submodule add git@github.com:VectorInstitute/helix-<name>.git <name>`
3. Commit and push.
4. Add a row to the table above.
