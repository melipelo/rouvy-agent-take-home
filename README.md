# ROUVY Session Adaptation Agent

Take-home assignment for the **Product Manager, Agentic AI** role at Kinetic Insurance.

When a rider's planned workout in ROUVY (an indoor cycling app) doesn't fit their day, an agent decides whether to complete, modify, replace, or rest. It keeps the session's training purpose and adds a workout only after the rider approves.

## What's here

| File | What it is |
|---|---|
| [`kinetic_take_home.ipynb`](kinetic_take_home.ipynb) | **Start here.** All six deliverables, in order |
| [`01_feature_pitch.md`](01_feature_pitch.md) | The feature pitch as a strict one-page version (also as [PDF](01_feature_pitch.pdf)) |
| [`prompts/`](prompts/) | The prompt package: system prompt, tool definitions, output schema |
| `requirements.txt` | Python packages needed to rerun section 4 |

## Rerunning the evidence (section 4)

```bash
pip install -r requirements.txt
export ANTHROPIC_API_KEY=...   # never commit keys
jupyter notebook kinetic_take_home.ipynb
```
