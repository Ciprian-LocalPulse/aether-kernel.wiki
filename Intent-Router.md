# Intent Router (`intent-router/`, Python)

*Part of the Aether Kernel Wiki — authored by **Ciprian Ștefan Pleșca**.*

The Intent Router translates high-level human intent (voice, text, gesture) into concrete, multi-device action plans.

## Pipeline

```mermaid
graph LR
    U["Utterance\n(voice / text / gesture)"] --> NLU["NLU\nintent + entities"]
    NLU --> PLAN["Planner\n(GOAP / PDDL)"]
    PLAN --> COORD["Coordination\n(Contract Net)"]
    COORD --> EXEC["Executor"]
    EXEC --> SDK["Aether SDK calls"]

    style U fill:#334155,color:#fff
    style EXEC fill:#4f46e5,color:#fff
```

## Modules

| File | Responsibility |
|---|---|
| `nlu.py` | Natural-language understanding: text → `Intent` + entities |
| `planner.py` | Goal-Oriented Action Planning (GOAP) over a simple world-state model |
| `executor.py` | Executes a `Plan` step by step, reporting progress/failures |
| `coordination.py` | Contract-Net-style multi-agent task allocation |
| `models.py` | Shared `pydantic` data models: `Intent`, `Action`, `Plan`, `AgentCapability` |

## NLU → Intent

`nlu.py` ships a rule-based/keyword `RuleBasedNlu` backend by default (no API key required) and defines an `LlmNluBackend` protocol so a real LLM can be dropped in without touching the planner or executor.

```mermaid
classDiagram
    class NluBackend {
        <<interface>>
        +parse(text) Intent
    }
    class RuleBasedNlu {
        +parse(text) Intent
    }
    class LlmNluBackend {
        <<protocol, Stage 5 target>>
        +parse(text) Intent
    }
    NluBackend <|.. RuleBasedNlu : default, shipped today
    NluBackend <|.. LlmNluBackend : GPT-4 / Claude / Llama 3 via vLLM
```

## GOAP planning

```mermaid
stateDiagram-v2
    [*] --> WorldState
    WorldState --> Planning: Intent{fetch_object}
    Planning --> ActionSelected: pick lowest-cost action satisfying preconditions
    ActionSelected --> WorldState: apply effects (simulated)
    WorldState --> GoalCheck
    GoalCheck --> Planning: goal not met
    GoalCheck --> PlanReady: goal met
    PlanReady --> [*]
```

## Multi-agent coordination (Contract Net)

```mermaid
sequenceDiagram
    participant Coord as Coordinator
    participant AgentA as Agent A (robot arm)
    participant AgentB as Agent B (mobile base)

    Coord->>AgentA: Call for Proposal: pick_up_glass
    Coord->>AgentB: Call for Proposal: pick_up_glass
    AgentA-->>Coord: Bid (cost=2.0)
    AgentB-->>Coord: Bid (cost=5.5)
    Coord->>AgentA: Award: pick_up_glass
    AgentA-->>Coord: Ack + execution report
```

## Execution and capability enforcement

The Executor runs a `Plan` step by step and reports progress/failures. Per the [Threat Model](Threat-Model) (**T10**), Intent → Action translation must **re-check the issuing user's capabilities at the Executor layer** and never trust NLU output as pre-authorized — this enforcement is designed but flagged `TODO` in the current scaffold.

## Example

```python
from aether_intent_router.nlu import RuleBasedNlu
from aether_intent_router.planner import GoapPlanner
from aether_intent_router.executor import Executor

nlu = RuleBasedNlu()
intent = nlu.parse("bring me a glass of water")

planner = GoapPlanner()
plan = planner.plan(intent, world_state={"robot_at": "kitchen", "has_glass": False})

executor = Executor()
for result in executor.run(plan):
    print(result)
```

## Install & test

```bash
cd intent-router
pip install -e ".[dev]"
pytest
```

---

*Intent Router design by **Ciprian Ștefan Pleșca**. See [Architecture Overview](Architecture-Overview) · [Threat Model](Threat-Model) · [Roadmap](Roadmap) Stage 5.*
