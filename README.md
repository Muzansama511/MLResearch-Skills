# MLResearch-Skills

Concise, composable skill instructions for ML research agents. Each skill is a standalone directory with a single `SKILL.md` file.

## Skills

| Skill | Purpose |
|-------|---------|
| `lit-review` | Literature discovery, paper retrieval, evidence extraction |
| `karpathy-dev` | Minimal, deliberate coding with scientific verification |
| `plot-insight` | Insight-driven scientific plotting |
| `git-clean` | Git hygiene and disciplined commits |
| `research-ideation` | Challenge novelty, identify assumptions, form hypotheses |
| `paper-implementation` | Translate mathematical formulations into faithful code |
| `experiment-design` | Design ablations, controls, baselines, metrics, statistical comparisons |
| `experiment-tracking` | Track configs, seeds, checkpoints, metrics, code revisions |
| `scientific-debugging` | Diagnose instability, collapse, numerical issues, data leakage |
| `critical-review` | Skeptical review; identify methodological flaws and unsupported claims |

## Design philosophy

- Keep each `SKILL.md` short — one page or less.
- Invoke skills contextually, not all at once. Core engineering principles always apply; research skills run when relevant.
- Prefer minimal code changes over unnecessary abstractions.
- No local RAG/vector databases; load references only when necessary.

## Usage

Load the relevant skill directory's `SKILL.md` when an agent needs that capability:

```
skills: [lit-review, karpathy-dev]
```

Keep changes to each skill small and focused. Update a skill only when its guidance demonstrably improves research quality.
