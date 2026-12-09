# Goal-Oriented Robotics Agent

**An LLM agent that plans robot missions, while code-level safety checks decide what the robot is actually allowed to do.**

Built with **LangGraph**, **LangChain**, **Llama 3.3 on Groq**, and **Pydantic**.

![Demo run of the four test scenarios](docs/demo.gif)

> 🔒 The source code is in a private repository. **It's available on request**, and a runnable
> notebook demo is linked below. Contact me on LinkedIn or GitHub.
>
> ▶️ **Run it yourself in the browser (no setup, no API key):** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1qeX-F2zMbArrrAv9RVraEREANn4_LAdH)
> Click the link, then **Runtime → Run all**.

---

## The problem

LLMs are good at planning, but you can't trust one to keep a robot safe. It can return a plan that
cuts through a hazardous area, goes between rooms that aren't connected, or ignores a draining
battery. Real autonomy needs the model's flexibility **and** guarantees it can't break.

## The approach: the LLM proposes, the code verifies

![Architecture](docs/architecture.png)

| Node | What it does |
|---|---|
| **plan** | Llama 3.3 returns a structured `Plan` (a Pydantic schema) of ordered sub-goals, based on battery, position, blocked paths, and why it's replanning. Every plan is **checked against the facility map** before the robot acts on it. Unsafe or invalid plans are rejected and replaced by a deterministic safe-route search. |
| **safety** | Hard invariants run **before every step**: no entering hazard zones, return to dock when battery drops below 20%, hard abort below 10%, and abort if anything goes wrong while already heading home. |
| **execute_step** | Simulates each step, drains battery, and applies scripted telemetry (blocked paths, battery faults, hazard alerts), so closed-loop behaviour is repeatable and testable. |

**Design decisions**
- **Plans are verified, never trusted blindly.** A test shows a "reckless" planner routing through the reactor bay being overruled.
- **No infinite loops.** Obstacle replans are capped at 2, and a second safety trip on the way home is a hard abort.
- **Graceful degradation.** If the LLM is unavailable or returns bad output, the agent falls back to a deterministic planner and keeps operating safely.
- **Typed state.** A `TypedDict` world model (goal, plan, telemetry, safety) with an append-only mission history and JSONL logging.

## Results

Four scripted scenarios, each with automated pass/fail checks (plus a pytest suite):

| Scenario | What happens | Outcome |
|---|---|---|
| **Nominal** | dock → corridor A → lab, inspect | ✅ Goal achieved, 75% battery, 0 replans |
| **Obstacle & replan** | corridor A turns out to be blocked | ✅ Replans via corridor B → storage → lab, goal achieved, 63% battery |
| **Low-battery abort** | battery fault drops charge to 18% mid-mission | ✅ Safety blocks entering the lab, robot returns to dock |
| **Hazard abort** | hazard alert issued for the target zone | ✅ Robot never enters the hazard, returns to dock |

All 18 scenario checks and 5 unit tests pass. Full output: [`docs/sample_run.txt`](docs/sample_run.txt)

## Tech
`Python` · `LangGraph` (StateGraph, conditional edges, reducers) · `LangChain` (prompt templates,
structured output) · `Groq` (Llama 3.3 70B) · `Pydantic` · `pytest`

## What I'd add next
- A real robot simulator (ROS 2 / Gazebo) in place of the scripted telemetry
- Human-in-the-loop approval before entering any new zone, using LangGraph interrupts
- Evaluating plan quality across LLMs (Llama vs. local Ollama models)
