# ROUVY Session Adaptation Agent

Take-home assignment for the **Product Manager, Agentic AI** role at Kinetic Insurance.

When a rider's planned workout in ROUVY (an indoor cycling app) doesn't fit their day, an agent decides whether to complete, modify, replace, or rest. It keeps the session's training purpose and adds a workout only after the rider approves.

## What's here

| File | What it is |
|---|---|
| [`kinetic_take_home.ipynb`](kinetic_take_home.ipynb) | **Start here.** All six deliverables, in order |
| [`prompts/`](prompts/) | The prompt package (v1 and v2 system prompts, tools, output schema) and the safety classifier prompt |
| [`evals/`](evals/) | Test cases, workout library and test harness |
| [`results/`](results/) | Saved results of each run |
| `requirements.txt` | Python packages needed to rerun section 4 |

## Rerunning the evidence (section 4)

Results in the notebook come from `claude-sonnet-5-5`, one run per prompt version.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export ANTHROPIC_API_KEY=...   # only to call the model again; never commit keys
jupyter notebook kinetic_take_home.ipynb
```

The run cells load the saved results in `results/`, so Restart & Run All reproduces the notebook without an API key. To call the model again, use `H.run_suite(client, MODEL, "v1", rerun=True)` (this overwrites the saved run). An interrupted run resumes where it stopped when you run the cell again.
