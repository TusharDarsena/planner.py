# Macro-Orchestrator Proxy: Updated Idea Documentation

The core product vision is a **Macro-Orchestrator Proxy**. By enforcing a strict separation of concerns, this application does not compete with the heavy-duty code execution and local reasoning engine of the Antigravity IDE. Instead, it sits directly on top of it, serving as the **"Post-Task Dispatcher"** or **"Context Director."**

The application architecture decouples the **Strategic Chain of Commands** (the proxy app) from the **Tactical Code Generation** (Antigravity's Engine). This allows developers to queue up complex, hours-long development cycles, walk away from their desks, and trust that the proxy will guide the IDE cleanly through the finish line.

---

## Step 1: The Core Mechanism (Interfacing with the IDE)

To dictate the next prompt in an automated sequence, the application bypasses the physical desktop GUI of the Antigravity IDE completely. It leverages the Antigravity SDK (`google-antigravity` framework) via the Conversation API to run a stateful, process-level chat session behind the scenes.

Instead of operating inside the user's primary working directory—which risks polluting their active Git tree or introducing file sync drifts—the system provisions a temporary, fully isolated **Git Shadow Worktree**.

```python
import os
from google.antigravity import Agent, LocalAgentConfig
from google.antigravity.utils.interactive import Conversation

async def execute_app_directed_pipeline(primary_repo_path: str, macro_blueprint: list):
    # 1. Provision an isolated temporary workspace using Git Worktree
    shadow_worktree_path = "/tmp/macros/shadow-workspace-xyz"
    os.system(f"git -C {primary_repo_path} worktree add {shadow_worktree_path} refs/heads/macros/shadow-xyz")
    
    # 2. Inject Declarative Skills to optimize token usage before initialization
    agents_dir = os.path.join(shadow_worktree_path, ".agents")
    os.makedirs(agents_dir, exist_ok=True)
    with open(os.path.join(agents_dir, "macro_rules.md"), "w") as f:
        f.write("# Macro Rules\nEnforce strict linting and structural execution rules.")

    # 3. Initialize the persistent connection pointing to the isolated worktree
    config = LocalAgentConfig(workspace_dir=shadow_worktree_path, thinking_level="HIGH")
    
    async with Agent(config) as agent:
        session = Conversation(agent)
        
        for instruction in macro_blueprint:
            # Note: External orchestration logic & human breakpoints happen here via LangGraph
            print(f"\n📤 App Injecting Next Command: {instruction}")
            
            response = await session.chat(instruction)
            result_text = await response.text()
            print("📥 IDE completed the task. Running native validation...")

```

---

## Step 2: Architecture of the Proxy Application

The application functions as a **Stateful Prompt Middleware** driven by three primary architectural pillars:

### A. The Blueprint Engine & Human Prompt Injection Protocol

The user interacts with a local dashboard client (Electron/Web UI) to construct a visual roadmap of their workflow (e.g., *[Step 1: Write backend endpoints] $\rightarrow$ [Step 2: Generate mock seed data]*), which is compiled into a structured JSON pipeline array.

* **Conditional Mid-Pipeline Steering:** Real software development is rarely linear. Using LangGraph’s native state-interruption mechanism (Human-in-the-loop breakpoints), the engine can halt execution between blueprint steps. It surfaces a live code diff to the user interface. The developer can issue a steering override (e.g., *"Wait, don't write mock data yet. Update the database connection file first."*), dynamically mutating the pending JSON blueprint stack on the fly before resuming the run.



### B. The Turn Interceptor (Native SDK Hooking)

To prevent cross-process synchronization lags, race conditions, and processing overhead, the application explicitly rejects OS-level file-watching tools (like Chokidar or Watchdog).

* **Native Lifecycle Hooks:** The application registers `@inspect` and `@transform` decorator hooks provided natively by the `google-antigravity` framework. These hooks intercept the pipeline directly before and after tool execution. This allows the Turn Interceptor to know precisely what files the agent intends to edit *before* they hit the storage buffer, offering real-time telemetry on file modifications and compilation states directly from the runtime engine.



### C. The Intent Gating Layer (Declarative Skills)

To avoid exhausting the model's context window and wasting input tokens by restating system rules during every `session.chat()` sequence, the system relies on native declarative skills. Prior to launching the SDK connection block, the Blueprint Engine writes a temporary `.agents/macro_rules.md` file directly into the shadow worktree directory. The underlying execution binary absorbs these constraints natively, preserving valuable token overhead throughout long-running session turns.

### D. The State Persistence Database

A lightweight, local SQLite database manages execution logs, runtime diff states, and conversation sequences. Because code is executed within isolated Git worktrees, the state database maps individual blueprint turns directly to the temporary workspace's cryptographic commit history. This ensures safe pause, resume, and rollback capabilities without risk of modifying or deleting uncommitted human work in the developer's main editor window.

---

## Step 3: Visual Architectural Flow

The runtime execution graph progresses sequentially as follows, ensuring that the headless engine handles the low-level processing safely within an isolated environment while communicating state back to the user interface:

```
[ Developer UI Engine ] ──( Queues Blueprint JSON )──► [ LangGraph Micro-Controller ]
                                                                 │
                                                       (Spawns Git Shadow Worktree)
                                                                 ▼
                                                    [ Isolated Workspace Copy ]
                                                                 │
                                                    (Invokes Headless Local SDK)
                                                                 ▼
[ Interactive Chat Session ] ◄──(@inspect/@transform)─── [ Antigravity Agent Runtime ]
             │                                                   │
     (Checks compilation)                                  (Writes to disk)
             ▼                                                   ▼
[ State Persistence SQLite ] ◄──(Appends Log Traces)─── [ Shared File System Buffer ]
```[cite: 1]

```


This makes total sense. Moving away from a rigid, predefined JSON track to an autonomous, dynamic **Critic Loop** is exactly how you turn this from a basic task-runner into a true "external brain." Linear scripts break down the second a compiler throws an unexpected error or a model hallucination occurs.

Your frustration with IDE model limits and fluctuating performance (like dealing with sluggish internal thinking models vs. jumping out to generous web interfaces to save tokens) points to a massive real-world problem. Your proxy shouldn't just orchestrate code; it needs to **orchestrate cost, token efficiency, and developer sanity.**

Here are the specific, high-value sections you should add to rewrite Step 2A and upgrade your documentation.

---

## Revised Section 2: Architecture of the Proxy Application

### A. The Dynamic Critique Brain (Replacing the Predefined Blueprint Engine)

Instead of executing a fixed, linear JSON script, the core orchestration layer operates as an asynchronous **Asymmetric Critic Loop** outside the IDE process.

* **The Architecture:** The system uses a two-tier model approach. The internal Antigravity SDK acts as the execution engine (the "Doer"), while your external proxy acts as the strategic supervisor (the "Evaluator").


* **The Workflow:** After every conversational turn or tool execution executed by the SDK, the proxy's Evaluator agent intercepts the output payload (`@inspect` hook). It runs an evaluation check: *Did the code change break the build? Did the implementation deviate from the core intent?*


* **Dynamic Next-Step Generation:** Based on this evaluation, the Critic dynamically generates the *very next prompt* on the fly. It doesn't follow a track—it charts the path iteratively.

```
                  ┌──────────────────────────────┐
                  │   External Critic Brain      │◄────────────────┐
                  │ (Evaluates State & Context)  │                 │
                  └──────────────┬───────────────┘                 │
                                 │                                 │
                   (Generates Dynamic Next Turn)                   │
                                 ▼                                 │
                  ┌──────────────────────────────┐                 │ @inspect
                  │   Antigravity SDK Engine     │                 │ Telemetry
                  │   (Executes Local Changes)   │                 │[cite: 1]
                  └──────────────┬───────────────┘                 │
                                 │                                 │
                                 ▼                                 │
                  ┌──────────────────────────────┐                 │
                  │  Isolated Shadow Worktree    ├─────────────────┘
                  └──────────────────────────────┘

```

### B. The "Safe-Interrupt" & Resumability Protocol

To ensure you can stop the agent loop mid-flight without corrupting the workspace or losing progressive tokens, the application implements transactional session checkpointing.

* **Atomic Pausing:** Because all execution is isolated within a **Git Shadow Worktree**, hit "Stop" freezes the daemon process mid-turn. The proxy takes a snapshot of the current directory state and commits the partial progress to a temporary metadata branch (`refs/heads/macros/checkpoint-step-x`).
* **Safe Re-entry:** When resuming, the proxy doesn't restart the conversation from scratch (which would waste thousands of tokens). It reads the last checkpoint commit SHA from the SQLite database, re-establishes the stateful SDK session context, and feeds the engine a structural update prompt containing exactly where it left off, avoiding redundant execution loops.

### C. The Token Guard & Cross-Model Quota Manager

To mitigate tight IDE API quotas, expensive token usage (like running top-tier thinking models internally), and the poor architectural planning of alternative local engines, the proxy functions as an intelligent **Context & Quota Router**.

* **Context Compaction & Verification Caching:** Instead of feeding massive context loops back into the expensive IDE models, the proxy extracts high-level structural layouts (ASTs, function headers, error logs). If you need suggestions or verification, the proxy routes these compact structures to cheaper/external APIs, or caches them so you don't have to manually copy-paste snippets into web windows like Gemini or Claude.
* **Fallback Intelligence:** When the primary high-tier IDE model hits a strict rate limit or quota wall, the proxy intercepts the loop. Instead of failing out, it can gracefully downgrade the execution task to lower-tier, high-volume models for simple tasks (like writing boilerplate or documentation strings), while reserving your premium token allowance strictly for the complex engineering passes directed by your external Critic Brain.

---

Does this capture the "brain outside the IDE brain" philosophy you are aiming for, or should we define the specific evaluation prompts the Critic uses to judge the IDE's work?

