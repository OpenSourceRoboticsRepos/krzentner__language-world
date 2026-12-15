# CLAUDE.md

This file gives guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`language-world` is the benchmark package released with "Conditionally Combining Robot Skills
using Large Language Models" (Zentner, Julian, Ichter, Sukhatme, ICRA 2024). It adds a language
layer on top of Meta-World (MT50, v2 environments), without depending on Meta-World itself:

- `TASK_DESCRIPTIONS`: one natural-language description per MT50 task;
- scripted skills (`SCRIPTED_SKILL_NAMES`, `run_scripted_skill(name, obs) -> action`) that solve
  MT10, and one skill selector per MT10 task (`SKILL_SELECTORS[task](ParsedObs) -> skill name`),
  i.e. hand-written "plans";
- a query evaluator (`eval_queries(task, queries, obs, fuzzy=False)`) for template conditions
  such as "the robot's gripper is near the drawer handle", plus `enumerate_base_queries` /
  `enumerate_all_queries`.

The paper prompts LLMs (PaLM 2, GPT-3, GPT-3.5) to write conditional plans (`if check(cond):
robot.<skill>`), executes them with the scripted skills, and trains Plan-Conditioned Behavioral
Cloning (PCBC) policies. That experiment code, the vendored Meta-World (mujoco-py) and all cached
LLM plans and results live in the upstream branch `llm-skill-mixing` (not in this checkout).

## Layout

- `src/language_world/__init__.py` — the whole package (single module); its pytest tests are at
  the end of the file.
- `pyproject.toml`, `setup.py` — packaging (only dependency: numpy).

## Build / test

```
pip install .
pytest -o python_files=__init__.py src/language_world/__init__.py     # 130 tests; -o python_files=__init__.py is needed
```

Observation layout (39-dim Meta-World v2): `ParsedObs.from_obs` — hand xyz, gripper opening,
object 1/2 pose, previous frame, goal xyz.

## Docker (replication)

- `Dockerfile` — python:3.8-slim-bookworm, MuJoCo 2.1.0 + mujoco-py 2.1.2.14 (Cython < 3,
  osmesa), the `llm-skill-mixing` branch at commit 862267be (src/, vendored metaworld/, cached
  plans in data/{ulm340b,text-davinci-003,gpt-3.5-turbo}), this package; runs as user `demo`.
- `docker/demo/run_demo.py` — the default command: (1) pytest of the package; (2) MT10 skill
  selectors in Meta-World; (3) replay of the cached LLM plans with the authors'
  `ScriptedCondAgent` and comparison with the recorded `-perf.json` success rates. Prints
  `[demo] RESULT: PASS|FAIL` and writes `results.json` to `$DEMO_OUT` (default: a temp dir).

```
docker build --build-arg MAKEFLAGS=-j3 -t osrr/krzentner__language-world:demo .
docker run --rm --cpus=3 -e NVIDIA_VISIBLE_DEVICES=void osrr/krzentner__language-world:demo
# options: -e DEMO_EPISODES=100 -e DEMO_TASKS=mt50 -e DEMO_ATTEMPTS=0,1,2,3,4
#          -e DEMO_PLANS=ulm340b/chain_py,... -e DEMO_OUT=/out (with -v)
```

Notes: no GPU and no LLM API are used (plans are the cached LLM outputs). The branch's own
`sample_utils.eval_policy` no longer matches `ScriptedCondAgent.get_actions` at its last commit,
so the demo has its own equivalent episode loop (500 steps, no noise, success at any step).
PCBC / descriptor-conditioned training (`cond_agent.py`, `mlp_agent.py`) is not run.
