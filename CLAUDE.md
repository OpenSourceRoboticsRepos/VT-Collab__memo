# CLAUDE.md

Guidance for working in this repository.

## What it is

MEMO (IROS 2026, "From Local Corrections to Generalized Skills: Improving Neuro-Symbolic Policies with MEMO"). A language
model splits a task into subtasks and writes Python code for a Franka Panda in PyBullet. Human corrections and templates of
successful code are stored in a skillbook, which is retrieved by sentence similarity and later condensed by the model.

## Layout

- `main.py`: the loop. `TASK`, `SCENE` and `MODEL` are constants to edit; the defaults (`<your task here>`, `cooking.yml`) do
  not run. Ctrl+C during a run opens a window for a correction.
- `pruning.py`: offline condensing of `data/skillbook.pkl`, one model call per key.
- `src/env/env.py`: `PandaEnv`, scene loading, the skill API (`top_grasp`, `side_align_*`, `move_to_position`, grippers) and
  `run_code`, which executes the generated text.
- `src/llm/llm.py`: Gemini and GPT clients; a model name with `qwen` goes to a local Ollama server.
- `src/llm/rag.py`: `SimpleRAG`, `DoubleSimRAG` (0.75 action + 0.25 objects).
- `config/scene/user_study/`: 25 scenes. The oven and apple tasks of the paper have no scene file here.

## Docker

- `docker build --target demo -t osrr/vt-collab__memo:demo .` then
  `docker run --rm --network none osrr/vt-collab__memo:demo`: checks without a language model (`docker/check_offline.py`).
- `--target llm` and `docker/run_llm.sh`: closed loop with a local model instead of Gemini and fixed sentences instead of
  human corrections. Its numbers are not comparable with the paper's.
- `docker/memo_sim.py`: headless environment and task tests on the simulator state.
- `docker/fetch_ycb.py`: gets the YCB meshes, which the scenes need and the repository lacks.

## Known traps

- `make_toast.yml` stops `generate_objects_table` (the toaster has one joint, `get_state` asks for link 1).
- Functions defined in generated code cannot see `self` or `math` (`exec` without a shared namespace).
- `pruning.py` output has no `branch` field: pass it through `utils.convert_from_simple_to_ds_rag` before `main.py` uses it.
- `pruning.py` finds no template for actions with two arguments, such as `PLACE(cube, cabinet)`.
