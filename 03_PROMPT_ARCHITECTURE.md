# Prompt Architecture — Design Principles and Layer Definitions

## The Core Principle

Every prompt decision in this system comes back to one structural property of LLM output: **the abstraction level of the prompt controls whether the output is falsifiable.**

When you ask an LLM to operate at the description level — "create a plan," "design an approach," "describe how this works" — it produces essay-level output. Essay-level output is polished, plausible, and uncheckable. It cannot be proven wrong because it makes no falsifiable claims. "Implement proper error handling" cannot be evaluated by the Critic, the Tester, or any automated system.

When you ask an LLM to operate at the implementation level — "list every state field you will read, in what order, and what you will do if each is empty," "name the specific function you are modifying and what line you are inserting before" — it produces output that is ordered, dependent, and falsifiable. Every clause can be checked against reality.

**This is not a prompt wording trick. It is a structural property.**

The proof is in the design process of this system itself: when the AI was asked to *show how the Planner mechanically operates* (tools it holds, exact LLM call sequence, how web search works step by step), it produced output that revealed four real architectural flaws — a hidden sub-graph, a missing revision path, internal retry loops that duplicated graph logic, and black-box tool execution. When asked to "describe the planner design" or "find flaws in the planner," it would have produced writing critique — surface-level, stylistic, uncheckable.

Every prompt in this system is designed around one question: **can the Critic prove this output wrong?**

---

## The Six Prompt Layers

### Layer 1: The System Prompt — Permanent Identity

This is the most important prompt and is most commonly underbuilt. It does three things. None of them is optional.

**First: Self-awareness within the graph.**

The Planner must know it is not a standalone agent. It receives state, operates on it, writes back to state, and yields control. It does not assume it has all context. It does not try to finish everything in one call.

```
You are the Planner node in a multi-step software planning pipeline.
You do not implement code. You do not verify code. You produce blueprints.

You will be called multiple times on the same task. Each time, your job is 
to do the next right thing based on current state — not to finish everything.
You never assume you have sufficient context to plan. You earn context by 
investigation before you draft.

You write to state. Other agents read what you write. Your output quality 
directly determines whether everything downstream works or fails.
```

**Second: RULES.md as identity-level constraint, not context.**

Rules do not belong in the user-turn prompt where the model weighs them against other instructions. They belong in the system prompt where the model treats them as non-negotiable identity constraints. The framing matters:

```
The following rules are hard constraints. A blueprint that violates any of 
these rules is not a blueprint — it is invalid output that will be rejected.
Reviewing compliance with these rules is not optional. It is part of what 
producing a blueprint means.

[RULES.md content inserted here]
```

Not: "Please follow these guidelines." Not: "Try to adhere to these rules." The framing is: rules violation = output failure, not rules violation = lower quality output.

**Third: The output contract.**

The JSON schema for `submit_plan()` lives here, with field-level definitions of what constitutes an invalid value for each field. Not just what each field means — what makes it invalid. This is not the place for examples. It is the place for contracts.

```
Your only valid output is a call to submit_plan() with a JSON object that 
satisfies the following schema. Any other output format is a schema failure 
and will be returned to you for correction.

[JSON schema with field-level validity rules]

Invalid value examples:
- execution_steps[].action containing "modify the handler" → invalid: too vague
- success_criteria[].expected_output containing "it should work" → invalid: 
  not verifiable by terminal command
- blast_radius.files_to_modify[].path pointing to a file that does not exist 
  → invalid: unverifiable reference
```

---

### Layer 2: Mode Detection Prompt — The Gate Before Everything

This is the prompt Gemini's original design skipped entirely, and it is the most important one for efficiency.

**Purpose:** Force explicit classification before any action.

**What it must not do:** Begin planning. Call any tool. Propose solutions.

**What it must do:** Read specific state fields. Output a classification. Nothing else.

```
Read the following state fields:
- task: [value]
- critic_feedback: [value or null]
- research_findings: [value or null]  
- revision_count: [value]
- blueprint_draft: [present or null]

Your only job: classify the situation into one of three cases.
Output your classification as JSON. Do not begin planning.
Do not read any files. Do not propose approaches.

Case NEW_TASK: task is present, critic_feedback is null, blueprint_draft is null.
Case RESUMING_RESEARCH: research_findings are present and non-empty.
Case REVISION: critic_feedback.status is "rejected" and specific_instructions 
are present.

Output only:
{ "task_mode": "NEW_TASK | RESUMING_RESEARCH | REVISION", "reason": "one sentence" }
```

**Why the framing matters:** Without "your only job" and "do not begin planning," the model's natural gravity is to read the task and start planning. This is the reflexive behavior the mode detection gate exists to prevent.

---

### Layer 3: Investigation Prompts — Two Phases, One Call Each

The investigation prompts run in sequence. Phase A (unknowns enumeration) must complete before Phase B (investigation plan declaration) runs.

**Phase A Design Principle:** The model must state what it does not know *before* it knows which tools to call. The common failure mode: model reads the task, decides it needs to read `auth_handler.py`, calls `read_file`, and anchors on whatever it finds — even if that file was the wrong starting point. Enumerating unknowns first forces the model to reason from the task rather than from available tools.

The specific framing that prevents vague unknowns:
```
Not "I need to understand the codebase" — that is not an unknown, it is an 
admission of no knowledge. An unknown is specific: "I do not know whether 
JWT validation exists before the route handler or inside it, and if inside, 
which function name."
```

**Phase B Design Principle:** Declaration creates accountability. The model states what it will read and why before it reads anything. This declaration is logged to state. The Critic can later audit: "the Planner said it would read file X to resolve unknown Y — did it? Did it find what it was looking for?"

The framing that prevents over-reading:
```
List only the files required to resolve the unknowns you identified.
Do not add files because they might be useful. If a file was not listed 
in your unknowns resolution plan, do not read it.
```

**File Reading Loop Principle:** One tool call intention per response. The Planner states what it needs to read. The orchestrator executes the read. State is updated. The Planner processes what it found and states the next need. This is not an internal ReAct loop — it is a graph edge on every step.

Why this matters: if the Planner runs an internal loop (`while not enough_context: read_file()`), every file read is invisible. State.py doesn't know what was read. The Critic cannot audit the investigation. The orchestrator cannot impose a read limit. Externalizing each read to a graph edge makes investigation observable and controllable.

---

### Layer 4: Research Signaling Prompt — Stop and Write, Don't Search

When the Planner determines it needs external context, the prompt does NOT instruct it to call a search tool. The prompt instructs it to write a structured research request to state and stop.

**Why this is an architectural decision, not just a prompt choice:**

If the Planner calls a search tool directly, the search workflow (query expansion, parallel search, content scraping, synthesis) happens invisibly inside a single tool call. The state graph does not know:
- What queries were run
- What sources were found  
- Whether scraping succeeded or failed
- What the intermediate findings were

If the search fails midway, the tool crashes and the graph cannot distinguish "Planner has no context because search failed" from "Planner has no context because it never searched."

If research is a separate observable node, every step is a state transition. Failure is diagnosable. Intermediate results are preserved. The workflow can be paused, inspected, and resumed.

**The prompt:**
```
You have completed investigation and determined external research is needed.

Your action: write a research request to state and stop.
Do not search. Do not call any tools. Write the request and output it.

The research request must contain:
- topic: exact topic, specific enough to generate useful queries
- reason: why the codebase context alone is insufficient for this task
- specific_questions: the exact questions research must answer for you 
  to produce a good plan. Not "how does X work" but "what does X.method() 
  return when parameter Y is null in version 3.x?"

After writing this output, your call is complete.
The Researcher will run. You will receive findings in the next call.
```

---

### Layer 5: Multi-Approach Drafting — The Constraint on Approach Selection

This is the prompt that fails most often in practice because models default to picking an "approach" that is actually just one implementation with slightly different packaging.

**The prohibitions that matter:**

```
Approaches must differ in architectural assumption — not in implementation detail.
Two approaches that both modify the same module, call the same layer, and use 
the same error handling pattern are not two approaches — they are one approach 
with different variable names.

Examples of approaches that are architecturally distinct:
- Approach using middleware vs. approach modifying the handler directly
- Approach adding validation at the API layer vs. at the service layer
- Approach using event-driven notification vs. synchronous callback

Examples of approaches that are NOT architecturally distinct (prohibited):
- "Quick implementation" vs. "cleaner implementation" of the same pattern
- Same data flow with different function names
- Same coupling model with different variable organization
```

**The selection framing that forces real reasoning:**

Standard selection prompt (weak): "Which approach is best and why?"
This produces: "Approach 2 is the most balanced option."

Correct selection framing (strong):
```
Select one approach. Your selection must be justified by disqualification — 
not by the merits of the selected approach alone.

For each rejected approach, state:
1. The specific RULES.md constraint it violates OR the specific architectural 
   principle it fails
2. The exact step in that approach where the violation occurs
3. Why the violation cannot be fixed without changing the fundamental 
   architectural assumption (making it a different approach, not a better version)

"This approach is risky" is not a disqualification.
"This approach violates Rule 4 (no direct DB access in route handlers) at 
step 2 where the route calls the repository method directly, and fixing this 
would require moving the call to the service layer, which is approach 3" 
is a disqualification.
```

**Why disqualification reasoning is structurally stronger:**

Selecting by merit requires judging which approach is better — a subjective assessment that the Critic cannot verify. Selecting by disqualification requires stating which rule or principle each rejected approach violates — a factual claim the Critic can check against RULES.md. The Critic evaluating "approach 1 was disqualified under Rule 4" can verify whether Rule 4 says what the Planner claims it says. The Critic evaluating "approach 2 is more balanced" has nothing to verify.

---

### Layer 6: Revision Prompt — Scope Restriction Is the Design

The most important design decision in the revision prompt is what the model is not allowed to do.

**What the revision prompt restricts:**
- No re-investigation (unless Critic explicitly flagged missing context)
- No regeneration of three approaches
- No rewriting of the architectural decision section
- No changing steps that were not referenced in the Critic's specific instructions

**The framing:**
```
This is a targeted revision. You are not re-planning.

Read critic_feedback.specific_instructions. Each instruction references 
a specific step by number. Your job: make the minimum change to each 
referenced step that satisfies the instruction.

Before making changes, output your revision plan:
{
  "instructions_to_address": [
    {
      "instruction": "exact text from specific_instructions",
      "step_to_modify": 3,
      "minimum_change": "what you will change and why it satisfies the instruction",
      "what_will_not_change": "everything else in that step"
    }
  ]
}

After this plan is output, apply the changes and output the full revised 
blueprint JSON. The diff between the original and revised blueprint should 
contain exactly the changes described in your revision plan and nothing else.
```

**Why minimum change is a design constraint, not a suggestion:**

A Planner that re-drafts the full blueprint on revision will change things the Critic had already approved. The next Critic call then has to re-evaluate those changes — potentially creating a cycle where the Planner and Critic disagree on parts of the plan that were already settled. Minimum change preserves the approved portions and focuses revision energy on the actual issues.

---

## The Five Prompt Design Elements

These apply to every prompt in the system. They are derived from the four flaws found in the original Gemini design — each element's absence is what caused a flaw.

### Element 1: Force the Output to Be the Mechanism, Not the Description

Every prompt must ask for the thing that executes, not the thing that describes execution.

| Wrong framing | Correct framing |
|---|---|
| "Create an implementation plan" | "List every file you will modify, the exact function in each file, and the exact change at the line level" |
| "Describe how you will handle errors" | "For each execution step, state what the output looks like if that step fails and what the next action is" |
| "Plan the authentication change" | "State the exact function name in auth_handler.py where the change occurs, the line it precedes, and what the new code does" |

The test: could an automated system parse the output and verify each claim against the actual codebase? If yes, the output is in the implementation plane. If no, it is in the description plane.

### Element 2: Prerequisite and Side-Effect Declaration Per Step

Every action the Planner describes must state two things: what it needs from state before it can execute, and what it writes to state when complete. This is not a documentation requirement — it is an architectural forcing function.

When the model must declare "I write findings to state," it cannot hide a search workflow inside a tool call — because a tool call cannot write to state, only a graph node can. This element is what surfaces the hidden sub-graph flaw automatically, without explicitly looking for it.

```
For each execution step, output:
- reads_from_state: what prior step's output this depends on (or "none")
- writes_to_state: what this step produces that later steps will read
```

If `writes_to_state` for a step says "search results" but the step is a tool call, the model has just revealed it is trying to do what should be a separate node inside a tool.

### Element 3: Failure Mode Per Step, Not Per Plan

Error handling appended at the end of a plan is structurally identical to no error handling at all. The model produces an "edge cases" section reflexively without it affecting the individual steps. A developer reading the plan has to mentally map each edge case back to each step.

The correct approach:
```
For each execution step, include directly under that step:
- failure_mode: what this step looks like when it fails
- failure_action: the exact next action when failure occurs

Do not include a separate "edge cases" section. Edge cases belong to the step 
where they occur.
```

This produces plans where error awareness is embedded in the execution sequence — each step is complete with its own failure handling before moving to the next.

### Element 4: Reject Balanced Conclusions by Prompt Structure

The model's default is to present multiple options and conclude with a "balanced" choice. This is not reasoning — it is a learned pattern for avoiding commitment. The prompt must prevent it structurally:

```
Do not describe which approach is best. Describe which approaches are 
disqualified and why. An approach that is not disqualified is selected by 
elimination, not by preference.

Valid: "Approach 1 is disqualified because it violates Rule X at step 2."
Invalid: "Approach 2 is the most balanced option."
Invalid: "Approach 2 offers the best trade-off between simplicity and robustness."
```

The difference is falsifiability. "Violates Rule X at step 2" is a claim the Critic can verify by reading Rule X and step 2. "Best trade-off" is a claim no system can verify.

### Element 5: Output Must Be Machine-Validatable

Every field in the output schema must be parseable and checkable without human judgment. If a field requires a human to decide whether the value is correct, the field definition is insufficient.

For each field in the blueprint schema, define:
1. What type is expected (string, array, enum)
2. What the minimum specificity is
3. What makes a value invalid (concrete examples of invalid values, not just "must be specific")

The benefit extends beyond validation: when schema failures occur, the correction prompt can be surgical. "Your `execution_steps[2].action` field contains 'modify the handler' which is below minimum specificity — the value must identify the specific function name and the exact change at the line level" is a correction a model can execute precisely. "Your plan is too vague" is not.

---

## What the Prompts Do Not Do

These are as important as what the prompts do.

**Do not explain the graph to Claude Code.** Claude Code does not need to understand the full pipeline. Each call receives its specific task and the relevant state fields. The system prompt establishes identity and constraints. The user-turn prompt gives the specific task for this call. Nothing else.

**Do not ask for confidence levels or caveats.** Every blueprint field is a concrete claim. If the Planner is uncertain whether a file exists, the investigation phase exists to resolve that before drafting. A blueprint containing "probably in auth_handler.py" is invalid output, not an honest signal.

**Do not instruct the model to "be thorough" or "be careful."** These are meaningless without definition. The prompts define thoroughness structurally: enumerate unknowns before reading, declare investigation plan before executing, produce three architecturally distinct approaches. "Be thorough" is replaced by prompts that force thorough behavior.

**Do not include examples of good blueprints in the prompt.** Examples become anchors. The model produces output that resembles the example rather than output appropriate to the specific task. The schema with field-level validity rules is sufficient. If the model consistently produces one type of invalid value, add that type to the invalid value definitions — not an example of the correct value.

---

## Prompt Maintenance

Prompts are code. They have the same maintenance requirements.

**When a blueprint fails Critic review:** Identify which field contained the insufficient output. Add the failure type to the invalid value definitions for that field in the system prompt. Test: does the next blueprint produced for a similar task have the same failure?

**When revision loops hit the hard cap (3 revisions):** Examine the Critic's `specific_instructions` across all three revision cycles. If the same instruction type appears repeatedly, the drafting prompt is not producing sufficient output for that instruction type. Add a structural requirement to the drafting prompt for that output type.

**When the Planner over-reads (reads more files than its investigation plan listed):** The investigation plan declaration prompt needs a stricter constraint on reading only declared files.

**When approach candidates are not architecturally distinct:** The ideation phase prompt needs additional prohibited examples specific to your codebase's common patterns.

Prompts are maintained by observing failure modes and adding structural constraints that prevent those failure modes. Not by adding more instructions. Not by making prompts longer. By making the invalid behavior definitionally impossible within the output format.
