# Blueprint Pipeline — From Task to blueprint.md

## Overview

This document covers every step between receiving a task and producing `blueprint.md`. Each step is a discrete node in the orchestrator. Each node has a defined input (state fields it reads), a defined output (state fields it writes), and a defined failure condition (what happens when output is wrong or incomplete).

The pipeline is:

```
Task Input
    ↓
Mode Detection          ← what situation are we in?
    ↓
[New Task Path]
    ↓
Unknowns Enumeration    ← what don't we know?
    ↓
Investigation Plan      ← what do we need to read?
    ↓
File Reading Loop       ← one file per call, accumulate context
    ↓
Research Decision       ← do we need external context?
    ↓ (if yes)
Research Signaling      ← write request to state, stop
    ↓
Researcher Node         ← query expansion → search → synthesis → plan
    ↓
[Revision Path]
Read Critic Feedback    ← targeted revision only
    ↓
Multi-Approach Drafting ← 3 approaches, disqualify 2, draft 1
    ↓
Schema Validation       ← Python, no LLM
    ↓
Critic Review           ← 3-level critique, structured output
    ↓
[If Rejected]
Targeted Revision       ← revision_count++, hard cap at 3
    ↓
Blueprint Writer        ← JSON → blueprint.md
```

---

## Step 1: Mode Detection

### What It Does
Before anything else, the system reads current state and classifies the situation. This is the most important gate in the pipeline. Without it, the Planner runs a full investigation on every call — including revision calls that only need a two-sentence fix.

### The Three Cases

**Case 1: New Task**
State contains a task. `critic_feedback` is null. `research_findings` is null. `revision_count` is 0. Full investigation is needed.

**Case 2: Resuming After Research**
State contains `research_findings` with content. `blueprint_draft` is null or incomplete. The Researcher has returned. Planner should skip investigation and proceed directly to drafting using research findings.

**Case 3: Revision After Critic Rejection**
State contains `critic_feedback.status == "rejected"` and `critic_feedback.specific_instructions`. A previous blueprint was rejected. Planner should read the specific instructions and make targeted changes. Should not re-investigate unless `critic_feedback` explicitly flags missing context as the reason for rejection.

### The Prompt

```
You are reading the current state of a planning task.
Your job is to classify the situation and output your classification only.
Do not begin planning. Do not read any files. Do not propose solutions.

Read these state fields:
- task: {state["task"]}
- critic_feedback: {state.get("critic_feedback", "null")}
- research_findings: {state.get("research_findings", "null")}
- revision_count: {state.get("revision_count", 0)}
- blueprint_draft: {"present" if state.get("blueprint_draft") else "null"}

Classify into exactly one of:
- NEW_TASK: No prior planning exists. Full investigation required.
- RESUMING_RESEARCH: Research findings are present. Ready to draft.
- REVISION: Critic has rejected a plan. Targeted revision required.

Output format (JSON only, no other text):
{
  "task_mode": "NEW_TASK | RESUMING_RESEARCH | REVISION",
  "reason": "one sentence explaining exactly why you chose this classification",
  "requires_reinvestigation": true | false  // only relevant for REVISION case
}
```

### State Update After This Step
```python
state["task_mode"] = result["task_mode"]
state["mode_reason"] = result["reason"]
state["status"] = "mode_detected"
```

---

## Step 2: Unknowns Enumeration (New Task Path Only)

### What It Does
Forces the Planner to list what it does not know before touching any tool. This is the fix for reflexive tool-calling: an LLM that lists its unknowns first will call the right tools. One that jumps straight to tools calls whichever come to mind first.

### The Prompt

```
You are planning a software implementation task. Before taking any action or 
reading any files, complete this step only:

Task: {state["task"]}

List every piece of information you do not currently have that you would need 
to produce a precise implementation plan. Be specific. Not "I need to understand 
the codebase" but "I need to know whether auth_handler.py has existing JWT 
validation before the route, and if so, what function name."

For each unknown:
- State exactly what you don't know
- State why not knowing it could cause the plan to be wrong
- State what file or search would answer it

Output format (JSON only):
{
  "unknowns": [
    {
      "what": "specific thing you don't know",
      "risk_if_unknown": "how this causes the plan to fail",
      "how_to_resolve": "exact file path or search query"
    }
  ]
}
```

### State Update
```python
state["unknowns_list"] = result["unknowns"]
state["status"] = "unknowns_enumerated"
```

---

## Step 3: Investigation Plan Declaration

### What It Does
Planner declares exactly what it intends to read and why, before making the first file read. This produces a record of intent in state, which the Supervisor can use to verify investigation is complete.

### The Prompt

```
You have a list of unknowns to resolve before planning. 
Produce an investigation plan: an ordered list of exactly what you will read 
and what question each read answers.

Unknowns: {state["unknowns_list"]}

For each item you intend to read:
- Exact file path (not "the auth file" — the exact path)
- The specific unknown it resolves
- What you are looking for inside it (not "understand the file" — the specific 
  function name, variable, or pattern)

Do not read anything yet. Only declare the plan.

Output format (JSON only):
{
  "investigation_steps": [
    {
      "file_path": "src/auth/handler.py",
      "resolves_unknown": "whether JWT validation exists before routes",
      "looking_for": "function name and line of any existing token validation"
    }
  ],
  "estimated_reads": 4
}
```

### State Update
```python
state["investigation_plan"] = result["investigation_steps"]
state["status"] = "investigation_planned"
```

---

## Step 4: File Reading Loop

### What It Does
Executes the investigation plan one file at a time. Each iteration is one `claude -p` call with `read_file` allowed. The Planner reads the file, extracts what it was looking for, and states whether it now has enough context or needs the next file.

This is a loop. Each iteration returns one file's findings. The orchestrator runs the next iteration until the Planner signals investigation complete.

### The Prompt (Per Iteration)

```
You are executing step {i} of your investigation plan.

Investigation plan: {state["investigation_plan"]}
Files already read: {state.get("files_examined", [])}
Context accumulated so far: {state.get("codebase_context", "none")}

Your task for this call:
Read the file specified in step {i}: {state["investigation_plan"][i]["file_path"]}
Find specifically: {state["investigation_plan"][i]["looking_for"]}

After reading, output:
{
  "file_read": "exact path",
  "finding": "what you found — specific, not general",
  "unknown_resolved": "which unknown this resolves",
  "context_update": "one paragraph of what you now know that you didn't before",
  "investigation_complete": true | false,
  "reason_if_complete": "why you have enough context to proceed",
  "next_step_if_incomplete": "what you still need to read"
}
```

### Orchestrator Loop

```python
def run_investigation(state: dict) -> dict:
    i = 0
    while i < len(state["investigation_plan"]):
        result = call_claude(
            prompt=investigation_prompt(state, i),
            allowed_tools=["read_file", "list_directory"],
            state=state
        )
        state["files_examined"] = state.get("files_examined", []) + [result["file_read"]]
        state["codebase_context"] = (state.get("codebase_context", "") + 
                                     "\n\n" + result["context_update"])
        if result["investigation_complete"]:
            state["status"] = "investigation_complete"
            break
        i += 1
    return state
```

### What This Produces
A `codebase_context` field in state: an accumulated, structured summary of exactly what the Planner read and what it found. Every finding is tied to a specific unknown it resolved. This is the record of investigation — the Critic can audit exactly what the Planner looked at before drafting.

---

## Step 5: Research Decision

### What It Does
After investigation, Planner determines whether it needs external context to produce a good plan. This is a binary decision: does the task require knowledge of external APIs, frameworks, patterns, or implementation approaches that are not in the codebase?

### When Research Is Needed
- Feature task involving a library the codebase does not currently use
- Task requiring integration with an external service (Stripe, AWS, etc.)
- Task where the best implementation pattern is not clear from the codebase alone
- Debugging a dependency-related issue where the external package behavior matters

### When Research Is Not Needed
- Pure debugging within the existing codebase
- Refactoring of known patterns
- Adding a field to an existing model in a well-understood schema

### The Prompt

```
You have completed your codebase investigation.

Task: {state["task"]}
Codebase context: {state["codebase_context"]}

Answer one question: does producing a precise implementation plan for this task 
require external knowledge (library documentation, API patterns, framework 
conventions, external service behavior) that is not present in the codebase?

Be honest. Do not say yes to avoid making a decision. Do not say no to avoid 
the research step.

Output (JSON only):
{
  "needs_research": true | false,
  "reason": "specific explanation — what you need to know and why the codebase 
             doesn't tell you",
  "research_request": {  // only if needs_research is true
    "topic": "exact topic",
    "reason": "why this is needed for the plan",
    "specific_questions": [
      "what does the X library's Y method return when Z?"
    ]
  }
}
```

### State Update
```python
if result["needs_research"]:
    state["research_request"] = result["research_request"]
    state["status"] = "needs_research"
else:
    state["status"] = "ready_to_draft"
```

---

## Step 6: Researcher Node

### What It Does
When `status == "needs_research"`, the orchestrator routes to the Researcher. This is not a tool call inside the Planner. It is a separate `claude -p` call with web search enabled. The Planner stops. The Researcher runs. The Researcher writes findings to state. The orchestrator routes back to the Planner.

This keeps the research workflow observable. Every search query, every source, every finding is in state. If research fails, state shows exactly where and why.

### The Prompt

```
You are a research agent. Your job is to find implementation patterns and 
recommendations for a specific technical topic, then synthesize them into 
an actionable plan.

Research request: {state["research_request"]}
Specific questions to answer: {state["research_request"]["specific_questions"]}

Process:
1. Generate 3 distinct search queries that approach the topic from different angles
2. Search each query
3. For each search result that is relevant, fetch the full page content
4. Synthesize findings into a structured plan

Your output must be a synthesized plan — not a collection of links, not raw 
excerpts, not "according to source X." The Planner will use this plan to make 
architectural decisions. It needs concrete, actionable guidance.

Output format (JSON only):
{
  "queries_used": ["query 1", "query 2", "query 3"],
  "sources": ["url1", "url2"],
  "synthesized_plan": "A concrete, specific plan answering each of the questions 
                       in research_request.specific_questions. Include: recommended 
                       approach, specific patterns or methods to use, known pitfalls, 
                       dependencies required.",
  "confidence": "high | medium | low",
  "gaps": ["any questions that could not be answered from available sources"]
}
```

### Allowed Tools
`web_search`, `web_fetch`

### State Update
```python
state["research_findings"] = result
state["status"] = "resuming_research"
```

The orchestrator then routes back to Mode Detection, which classifies the situation as `RESUMING_RESEARCH` and routes to the drafting phase.

---

## Step 7: Multi-Approach Drafting

### What It Does
This is the core planning step. The Planner has full context: codebase investigation findings and research synthesized plan (if applicable). It generates three architecturally distinct approaches, evaluates each against RULES.md, selects one by disqualifying the others, and produces the blueprint JSON.

### Why Three Approaches and Why Disqualification Matters
The natural behavior of an LLM is to pick approach 2 and call it "balanced." This is not reasoning — it is pattern matching. The prompt must force the model to state what is *wrong* with the rejected approaches under specific RULES.md constraints. If it cannot articulate a specific rule violation, the approaches are not distinct enough. This is falsifiable: the Critic can verify whether the disqualification reasoning actually holds.

### The Prompt — Phase A: Ideation

```
You have investigated the codebase and have all context needed to plan.

Task: {state["task"]}
Codebase context: {state["codebase_context"]}
Research findings: {state.get("research_findings", {}).get("synthesized_plan", "N/A")}
RULES.md: {state["rules_md_content"]}

Generate exactly three approaches to implementing this task.

Approaches must differ in architectural assumption — not in implementation detail. 
"Quick patch vs slightly less quick patch" is not two approaches. 
If approaches 1 and 2 make the same architectural decision (same data flow, 
same coupling model, same error handling strategy), rewrite until they differ.

For each approach:
{
  "approach_id": 1 | 2 | 3,
  "architectural_assumption": "the core decision this approach makes",
  "summary": "what this approach does",
  "files_affected": ["exact paths"],
  "tradeoffs": {
    "strengths": ["specific strength"],
    "weaknesses": ["specific weakness"]
  }
}
```

### The Prompt — Phase B: Evaluation and Selection

```
Evaluate the three approaches against RULES.md. For each approach, produce 
a compliance check: for every rule in RULES.md, is this approach compliant or 
does it risk violation? State the specific rule name, not a paraphrase.

Then select exactly one approach. Your selection must be justified by 
disqualification: state why each rejected approach is disqualified under 
a specific RULES.md constraint or architectural principle. "Approach 2 is 
better" is not a valid selection. "Approach 1 is disqualified because it 
violates Rule 4 (no direct DB access in route handlers) by requiring the 
route to call the repository layer directly" is valid.

Output (JSON only):
{
  "evaluations": [
    {
      "approach_id": 1,
      "rules_compliance": [
        { "rule": "Rule name", "status": "compliant | at_risk | violated", "reason": "..." }
      ]
    }
  ],
  "selection": {
    "selected_approach_id": 2,
    "disqualification_of_1": "specific rule or principle violated, not a preference",
    "disqualification_of_3": "specific rule or principle violated, not a preference",
    "selection_reason": "why the selected approach is not disqualified by any rule"
  }
}
```

### The Prompt — Phase C: Blueprint Draft

```
You have selected an approach. Now produce the implementation blueprint.

Selected approach: {state["selected_approach"]}
Full context: codebase findings + research plan

The blueprint must be precise enough that a developer can implement it without 
asking a single clarifying question. Every claim must be falsifiable: 
not "modify the auth handler" but "in auth_handler.py, add signature 
verification before line 47 in the validate_token function."

Output the blueprint as structured JSON matching this schema exactly:
[see Blueprint JSON Schema below]

Call submit_plan() with the JSON. Any other output format is a schema failure.
```

---

## Step 8: Schema Validation

### What It Does
Before the Critic runs, a Python function validates the blueprint JSON against the required schema. This is deterministic — no LLM involved. It catches structural failures (missing required fields, wrong types, file paths pointing to nonexistent files) without spending tokens on a Critic call.

### The Validator

```python
import os

REQUIRED_FIELDS = [
    "objective", "task_type", "architectural_decision", 
    "blast_radius", "execution_steps", "edge_cases", 
    "success_criteria", "rules_compliance"
]

def validate_blueprint(blueprint: dict, project_root: str) -> list[str]:
    errors = []
    
    for field in REQUIRED_FIELDS:
        if field not in blueprint:
            errors.append(f"Missing required field: {field}")
    
    # Validate file paths exist
    for f in blueprint.get("blast_radius", {}).get("files_to_modify", []):
        if not os.path.exists(os.path.join(project_root, f["path"])):
            errors.append(f"File does not exist: {f['path']}")
    
    # Validate execution steps have required sub-fields
    for i, step in enumerate(blueprint.get("execution_steps", [])):
        for required in ["action", "file", "reads_from_state", "writes_to_state", "failure_mode"]:
            if required not in step:
                errors.append(f"Step {i+1} missing field: {required}")
    
    # Validate success_criteria has terminal commands
    for criterion in blueprint.get("success_criteria", []):
        if "terminal_command" not in criterion or "expected_output" not in criterion:
            errors.append("Success criterion missing terminal_command or expected_output")
    
    return errors

# In orchestrator:
errors = validate_blueprint(blueprint_draft, project_root="/path/to/project")
if errors:
    state["schema_errors"] = errors
    state["status"] = "schema_invalid"
    # Route back to Planner with targeted correction prompt — not a full re-plan
```

### Correction Prompt (Schema Failure)

```
Your previous blueprint output failed schema validation. 

Errors:
{state["schema_errors"]}

Reproduce the blueprint with exactly these fields corrected. 
Do not change any other fields. Do not re-plan. Do not re-investigate.
Fix only the schema errors listed above.
```

---

## Step 9: Critic Review

### What It Does
Reviews the validated blueprint at three levels. Produces a structured verdict — not a prose review.

### Level 1: Automated (Python, runs before LLM Critic call)
- Schema valid (already done in Step 8)
- All referenced files exist
- Execution steps are numbered and ordered
- Success criteria contain runnable terminal commands

### Level 2: Rules Compliance (LLM)

```
You are reviewing an implementation blueprint for compliance with RULES.md.

Blueprint: {state["blueprint_draft"]}
RULES.md: {state["rules_md_content"]}

For each rule in RULES.md:
- State whether the blueprint is compliant, at risk, or in violation
- If at risk or violated: state the exact step number and the exact wording 
  of what violates or risks the rule
- Do not produce general observations. Every finding must reference a specific 
  step by number and a specific rule by name.

Output (JSON only):
{
  "rules_audit": [
    {
      "rule": "exact rule name",
      "status": "compliant | at_risk | violated",
      "step_reference": 3,  // null if compliant
      "finding": "what specifically in that step violates or risks the rule"
    }
  ]
}
```

### Level 3: Architectural Soundness (LLM)

```
You are reviewing an implementation blueprint for architectural soundness.

Blueprint: {state["blueprint_draft"]}
Codebase context: {state["codebase_context"]}

Check for:
1. Tight coupling: does this plan introduce a dependency between modules 
   that currently don't depend on each other?
2. Blast radius accuracy: are there files that will be affected that are 
   not listed in blast_radius?
3. Missing edge cases: are there failure modes in the execution steps that 
   have no failure_mode defined?
4. Success criteria verifiability: can each success criterion actually be 
   verified by running the terminal command listed, or does it require 
   human judgment?

Output (JSON only):
{
  "architectural_issues": [
    {
      "type": "tight_coupling | blast_radius | missing_edge_case | unverifiable_criterion",
      "step_reference": 2,
      "description": "specific issue",
      "severity": "blocking | warning"
    }
  ]
}
```

### Final Verdict Assembly

```python
def assemble_verdict(rules_audit: dict, arch_review: dict) -> dict:
    blocking_violations = [
        v for v in rules_audit["rules_audit"] if v["status"] == "violated"
    ] + [
        v for v in arch_review["architectural_issues"] if v["severity"] == "blocking"
    ]
    
    status = "rejected" if blocking_violations else "approved"
    
    # Convert findings to specific instructions for the Planner revision prompt
    specific_instructions = []
    for v in blocking_violations:
        specific_instructions.append(
            f"Step {v.get('step_reference')}: {v['finding'] or v['description']}"
        )
    
    return {
        "status": status,
        "violations": blocking_violations,
        "specific_instructions": specific_instructions
    }
```

---

## Step 10: Revision Path

### Triggering Condition
`state["critic_feedback"]["status"] == "rejected"` and `state["revision_count"] < 3`

### What Is Different From a New Plan
The Planner does not re-investigate. It does not re-generate three approaches. It reads `critic_feedback.specific_instructions` — a list of targeted, step-level corrections — and applies them to the existing `blueprint_draft`.

### The Prompt

```
Your blueprint was rejected by the Critic with the following specific issues:

{state["critic_feedback"]["specific_instructions"]}

This is a targeted revision. You are not re-planning from scratch.
Read the existing blueprint and correct only the issues listed above.

For each instruction:
- Identify the step it refers to
- State what you are changing and why the change resolves the issue
- Make the change in the blueprint JSON

Output (JSON only):
{
  "changes_made": [
    {
      "instruction_addressed": "exact instruction text",
      "step_modified": 3,
      "what_changed": "specific change made",
      "why_this_resolves_it": "how this satisfies the Critic's concern"
    }
  ],
  "revised_blueprint": { ... full blueprint JSON with corrections applied ... }
}
```

### Escalation
```python
state["revision_count"] += 1
if state["revision_count"] >= 3:
    state["status"] = "escalate"
    # Write to a human-readable file: what the original task was, 
    # what all three revision attempts produced, what the Critic 
    # kept rejecting and why.
```

---

## The Blueprint JSON Schema

This is the contract that `submit_plan()` enforces. Every field has a defined invalid state.

```json
{
  "objective": "1-2 sentences. What is being achieved and why.",
  
  "task_type": "debug | feature | refactor",
  
  "architectural_decision": {
    "chosen_approach": "summary of the selected approach",
    "disqualification_of_rejected": [
      {
        "approach": "approach name",
        "disqualified_because": "specific rule or principle, not a preference"
      }
    ]
  },
  
  "blast_radius": {
    "files_to_modify": [
      { "path": "src/auth/handler.py", "reason": "contains the function being changed" }
    ],
    "files_possibly_affected": [
      { "path": "src/routes/user.py", "reason": "imports from auth/handler.py" }
    ],
    "files_explicitly_not_touched": [
      { "path": "src/db/schema.py", "reason": "schema change is not required" }
    ]
  },
  
  "execution_steps": [
    {
      "step": 1,
      "action": "exact description — not 'modify the handler' but 'add signature 
                 verification before line 47 in validate_token()'",
      "file": "src/auth/handler.py",
      "function": "validate_token",
      "reads_from_state": "what prior step's output this depends on",
      "writes_to_state": "what this step produces that later steps depend on",
      "failure_mode": "what it looks like if this step fails and what to do"
    }
  ],
  
  "edge_cases": [
    {
      "case": "what can go wrong",
      "at_step": 1,
      "handling": "what to do when it happens"
    }
  ],
  
  "success_criteria": [
    {
      "description": "what correct behavior looks like",
      "terminal_command": "exact command to run",
      "expected_output": "exact string or pattern expected in output"
    }
  ],
  
  "research_basis": "if research was conducted, summarize what patterns from 
                     the research plan informed the approach",
  
  "rules_compliance": [
    { "rule": "Rule name from RULES.md", "status": "compliant", "note": "optional" }
  ]
}
```

### Invalid Field Definitions (for schema validator)

| Field | Invalid Value |
|---|---|
| `objective` | More than 3 sentences. Vague language like "improve the system." |
| `task_type` | Any value not in enum |
| `blast_radius.files_to_modify[].path` | Path that does not exist in project |
| `execution_steps[].action` | Contains "modify," "update," or "handle" without specifying exact location |
| `execution_steps[].failure_mode` | "handle appropriately" or any phrase that requires judgment to interpret |
| `success_criteria[].terminal_command` | Not a runnable shell command |
| `success_criteria[].expected_output` | "it works" or any non-verifiable string |

---

## The blueprint.md Output

The Blueprint Writer node converts the JSON to formatted markdown. This is the file a developer (human or AI) reads to implement the task.

```markdown
# Blueprint: [objective sentence]

**Type:** feature | debug | refactor  
**Complexity:** simple | medium | complex  
**Research conducted:** yes | no

---

## Architectural Decision

[chosen approach summary]

**Rejected approaches:**
- [approach name]: disqualified because [specific rule/principle]
- [approach name]: disqualified because [specific rule/principle]

---

## Blast Radius

**Files to modify:**
- `src/auth/handler.py` — contains the function being changed

**Files possibly affected:**
- `src/routes/user.py` — imports from auth/handler.py

**Files not touched:**
- `src/db/schema.py` — schema change not required

---

## Execution Steps

### Step 1: [action name]
**File:** `src/auth/handler.py` | **Function:** `validate_token`  
**Action:** [exact description]  
**Depends on:** [prior step output]  
**Produces:** [what later steps need]  
**If this fails:** [exact failure handling]

**Edge case at this step:** [case] → [handling]

[... remaining steps]

---

## Success Criteria

| # | Description | Command | Expected Output |
|---|---|---|---|
| 1 | JWT validation rejects expired tokens | `python -m pytest tests/auth/test_validate.py::test_expired` | `1 passed` |

---

## Rules Compliance

| Rule | Status | Note |
|---|---|---|
| Rule 4: No direct DB in routes | Compliant | Auth handler does not touch DB layer |

---

## Research Basis

[If research was conducted: what the synthesized plan recommended and how it influenced the approach]
```
