# Planner Tool — System Overview

## What This Tool Is

This is a Python-based orchestration system that enforces a structured, multi-step process before any code is written or merged into a codebase. It is not a chatbot. It is not a wrapper that adds a retry loop. It is a process enforcer — a system where no downstream step is reachable until upstream gates have been passed.

The core problem it solves: AI code generation is a single pass. The user describes a problem, the AI reads some files, produces code, and that code goes into the codebase. Every step a real developer takes — studying the problem, proposing approaches, getting a senior review, writing tests, checking quality — is collapsed into one generation. The result is code that works but is not professionally solid: it ignores architectural constraints, misses edge cases, introduces coupling, skips error handling.

This tool simulates what actually happens when a task is given to a competent developer in a team:

```
Task given → Developer studies codebase → Proposes approach → 
Senior reviews plan → Developer implements → QA tests → 
Senior reviews quality → Only then: code merges
```

The most tangible deliverable, and the focus of v1, is **blueprint.md** — a machine-actionable implementation plan produced after multi-step investigation, research, multi-approach reasoning, and critique. The blueprint is not generated in a single call. It is the output of a pipeline that enforces quality at every step before it exists.

---

## What This Tool Is Not

- Not a replacement for Claude Code. Claude Code executes the implementation. This tool controls when, based on what plan, and under what constraints.
- Not a general AI agent. It has a fixed graph. The sequence of steps is deterministic. The graph enforces gates — the Developer node does not exist until the Critic has approved a blueprint.
- Not a prompt wrapper. The quality guarantees come from graph structure, not from better prompting.

---

## Execution Model

The tool uses a **Python orchestrator + `claude -p` subprocess** architecture.

### Why This Architecture

Claude Code, invoked via `claude -p`, has native codebase access. It reads files, understands project structure, runs terminal commands, and executes code without you building any of that infrastructure. This solves the hardest v1 problem — context extraction — before you write a single line.

Your Python orchestrator is the graph. It decides what prompt to send, what state to pass, what Claude Code is allowed to do on each call, and where to route based on the output. Claude Code is the worker — it executes one step at a time, returns structured output, and yields control back.

### The Subprocess Call

```python
import subprocess
import json

def call_claude(prompt: str, allowed_tools: list[str], state: dict) -> dict:
    full_prompt = f"""
STATE:
{json.dumps(state, indent=2)}

TASK:
{prompt}
"""
    result = subprocess.run(
        ["claude", "-p", full_prompt, "--output-format", "json",
         "--allowedTools", ",".join(allowed_tools)],
        capture_output=True,
        text=True,
        cwd="/path/to/your/project"
    )
    return json.loads(result.stdout)
```

Each call receives the full current state as context. State is passed as JSON in the prompt. Claude Code produces structured JSON output. Your orchestrator reads the output, updates state, decides the next step, and calls again.

### The Hanging Sub-Agent Problem

If Claude Code spawns its own sub-agents inside a `claude -p` call, those sub-agents hang on permission prompts with no terminal to answer them. The fix is absolute: **your Python orchestrator is the only thing that calls `claude -p`.** Claude Code never spawns its own agents. The orchestrator controls all sequencing.

### PostToolUse Hooks

Claude Code's lifecycle hooks run shell commands at specific events without an LLM call:

```json
// .claude/settings.json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "python scripts/validate_schema.py $CLAUDE_TOOL_OUTPUT" },
          { "type": "command", "command": "npm run lint" }
        ]
      }
    ]
  }
}
```

This means schema validation, linting, and test execution after file edits are deterministic shell operations — zero token cost, zero LLM judgment required.

---

## The Agent Roles

Each agent is one `claude -p` call with a specific prompt, specific allowed tools, and specific state fields it reads and writes. Agents do not make decisions outside their scope.

### Supervisor
Not an LLM call. Pure Python routing logic. Reads `state["status"]` and `state["current_node"]` and decides which agent runs next. Every routing decision is a Python if/else, not an LLM judgment.

```python
def route(state: dict) -> str:
    status = state.get("status")
    if status == "new_task":
        return "mode_detector"
    if status == "needs_investigation":
        return "investigator"
    if status == "needs_research":
        return "researcher"
    if status == "ready_to_draft":
        return "planner"
    if status == "draft_complete":
        return "critic"
    if status == "critic_rejected":
        return "planner"  # revision path
    if status == "critic_approved":
        return "blueprint_writer"
    if status == "blueprint_complete":
        return "DONE"
```

### Mode Detector
Reads state. Classifies the situation into exactly one of three cases: new task with no prior context, resuming after research, or revision after Critic rejection. Outputs only the classification and reason. Does not begin planning.

**Reads:** `task`, `critic_feedback`, `research_findings`, `revision_count`
**Writes:** `task_mode` (enum: `new | resuming_research | revision`), `mode_reason`

### Planner (Investigation Phase)
For new tasks: enumerates unknowns, declares investigation plan, reads files one call at a time. Each call returns one tool intention. The orchestrator executes it and calls again.

For revision tasks: reads `critic_feedback.specific_instructions` only. Does not re-investigate unless Critic flagged missing context.

**Reads:** `task`, `task_mode`, `codebase_context`, `research_findings`, `critic_feedback`
**Writes:** `unknowns_list`, `investigation_plan`, `files_examined`, `approach_candidates`, `selected_approach`, `blueprint_draft`

### Researcher
Triggered when Planner signals it needs external context. Runs query expansion, parallel search, content synthesis. Returns a structured research report with implementation patterns and recommendations synthesized into a plan.

**Reads:** `research_request`
**Writes:** `research_findings` (structured: queries used, sources, synthesized plan)

### Critic
Reviews the blueprint draft against three levels: schema validity (automated), RULES.md compliance (LLM), and architectural soundness (LLM). Produces a structured verdict object, not a prose review.

**Reads:** `blueprint_draft`, `rules_md_content`, `codebase_context`
**Writes:** `critic_feedback` (structured: `status`, `violations[]`, `specific_instructions[]`)

### Blueprint Writer
Converts `blueprint_draft` JSON into formatted `blueprint.md`. Only node that writes to the filesystem.

**Reads:** `blueprint_draft`, `selected_approach`, `research_findings`
**Writes:** `blueprint.md` to disk

---

## State Schema

State is the contract. Everything else — prompts, routing, output formats — depends on this. Define it before writing any agent.

```python
from typing import TypedDict, Optional, Literal

class Violation(TypedDict):
    rule: str
    step_number: int
    description: str
    severity: Literal["blocking", "warning"]

class CriticFeedback(TypedDict):
    status: Literal["approved", "rejected"]
    violations: list[Violation]
    specific_instructions: list[str]  # Each instruction is targeted and actionable

class ResearchFindings(TypedDict):
    queries_used: list[str]
    sources: list[str]
    synthesized_plan: str  # The Planner uses this — a plan, not raw code patterns

class PlannerState(TypedDict):
    # Task input
    task: str
    task_type: Optional[Literal["debug", "feature", "refactor"]]
    rules_md_content: str

    # Mode detection
    task_mode: Optional[Literal["new", "resuming_research", "revision"]]
    mode_reason: Optional[str]

    # Investigation
    unknowns_list: Optional[list[str]]
    investigation_plan: Optional[list[str]]
    files_examined: Optional[list[str]]
    codebase_context: Optional[str]  # Accumulated from file reads

    # Research
    research_request: Optional[dict]  # topic, reason, specific_questions[]
    research_findings: Optional[ResearchFindings]

    # Planning
    approach_candidates: Optional[list[dict]]
    selected_approach: Optional[dict]
    blueprint_draft: Optional[dict]

    # Critique
    critic_feedback: Optional[CriticFeedback]
    revision_count: int  # Increments on each Planner revision

    # Control
    status: str
    current_node: str
    error: Optional[str]
```

State is serialized to JSON and passed into every `claude -p` call. State is updated in Python after each call returns. No state mutation happens inside Claude Code.

---

## The Hard Gates

These are not behavioral — they are enforced by the orchestrator's routing logic.

1. **Planner cannot draft until investigation is complete.** `status` must be `ready_to_draft` before the drafting prompt runs. Investigation sets this status by writing `investigation_complete: true` to state.

2. **Developer does not exist until Critic approves.** The Developer node is not in v1 scope. But when it is added: the routing function literally has no path from `draft_complete` to `developer` without passing through `critic_approved`.

3. **Revision loop has a hard cap.** If `revision_count >= 3`, the orchestrator routes to a human escalation handler instead of Planner. This is a Python check, not a prompt instruction.

```python
def route(state: dict) -> str:
    if state.get("status") == "critic_rejected":
        if state.get("revision_count", 0) >= 3:
            return "escalate_to_human"
        return "planner"  # revision path
```

4. **Schema validation runs before Critic.** A Python validator checks the blueprint JSON structure before an LLM call is made. If schema is invalid, the orchestrator routes back to Planner with a targeted correction prompt — no Critic token cost wasted on a malformed input.

---

## What v1 Delivers

v1 scope is intentionally narrow: **task in → `blueprint.md` out**.

The Developer, Tester, Reviewer, and Documenter nodes are not in v1. The blueprint pipeline is the entire product for v1. Every architectural decision — state schema, routing logic, prompt design — is made compatible with adding those nodes later without rewriting the foundation.

The one thing v1 must get completely right: the blueprint must be precise enough that a Developer (human or AI) could implement it without asking a single clarifying question. If it cannot meet that bar, the downstream nodes are worthless regardless of how well they are built.
