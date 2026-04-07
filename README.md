# Neural-Sync — Detailed Presentation (Project Redefinition)

**Tagline**: Stop Resolving Strings. Start Synthesizing Intent.  
**One-liner**: Neural-Sync is an autonomous Git merge conflict resolution system, integrated inside VS Code, that synthesizes a correct hybrid from both branches while supporting a Zero-Trust privacy posture (local-first inference).

This document is intentionally written as a **presentation-ready** project explanation. It contains the full detail needed to describe Neural-Sync in reviews, demos, and pitch settings.

---

## 1) Problem statement

### The real pain: merge conflicts are not “text problems”
When teams do large refactors, parallel feature work, or long-lived branches, Git conflicts are unavoidable. The core issue is that **traditional merge tools treat code as strings**. Their UI typically offers:

- **Accept Current** (ours)
- **Accept Incoming** (theirs)
- **Accept Both** (often breaks logic)
- Manual editing (time-consuming and error-prone)

But modern conflicts often include:
- refactors + new features happening together
- variable renames, moved files, and changed function signatures
- logic changes that must be combined carefully (not concatenated)

### Business impact (why this matters)
Merge conflicts create a chain reaction:
- **Lost developer hours**: time spent understanding intent + re-implementing logic
- **Hidden defects**: “looks resolved” but introduces runtime bugs
- **Release risk**: late-cycle integration conflicts delay deployments
- **Team friction**: reviewers spend time on conflict cleanup instead of quality

### Security problem with current “AI helpers”
Many AI assistants require sending code to third-party servers. For enterprises this triggers:
- **IP leakage risk** (proprietary source code leaves the org boundary)
- **Compliance blockers** (zero-trust / data residency requirements)
- **Policy conflicts** (restricted repositories and regulated environments)

Neural-Sync explicitly targets both issues: **semantic correctness** and **privacy constraints**.

---

## 2) Proposed idea (solution)

### Core idea
Neural-Sync introduces **intent-based synthesis** for conflicts:

- Instead of choosing “ours” or “theirs”, it **understands both changes**.
- It generates a **functional hybrid** that preserves business logic while integrating improvements/refactors from the other branch.
- It operates **inside the developer workflow** (VS Code), minimizing context switching and manual cleanup.

### What Neural-Sync actually does when a conflict happens
At conflict time, Neural-Sync:
- **Detects** conflict markers (e.g., `<<<<<<< HEAD`) in the active editor.
- **Extracts context** around the conflict (the local version + incoming version + surrounding code).
- **Sends a structured payload** to an inference middleware (FastAPI).
- **Runs inference** (cloud in early prototype; local-first “privacy pivot” for zero-trust environments).
- **Validates and injects** the synthesized result back into the editor, stripping Git markers.

### Why this works (principle)
Merge conflicts are “intent collisions”. The correct resolution is usually:
- keep *feature logic* from one side
- keep *refactor / quality improvement* from the other
- ensure the combined output compiles and preserves behavior

Neural-Sync is designed to explicitly search for that combined intent, not do naive concatenation.

---

## 3) Architecture

Neural-Sync is a **3-part system**: IDE client + middleware + inference engine.

### Components
- **Tripwire (Frontend / VS Code Extension)**  
  - Native TypeScript extension that listens for edits and checks for conflict markers.  
  - Reference behavior from the project: `vscode.workspace.onDidChangeTextDocument` with a **1000ms debounce** to avoid performance overhead.

- **Middleware (Backend / FastAPI)**  
  - Python FastAPI service that orchestrates the workflow.  
  - Responsibilities typically include:
    - payload validation (Pydantic)
    - CORS policy controls (e.g., allowing `vscode-webview://`)
    - context shaping (prompt synthesis / schema building)
    - calling the inference engine (cloud or local)
    - returning a strict structured response to the extension

- **Inference Engine (AI Runtime / Cloud or Local-first)**  
  - **Prototype / cloud**: LLM via Groq (e.g., LLaMA-family) for fast iteration.  
  - **Zero-trust path**: Local inference via Ollama with a code model (e.g., Qwen 2.5 Coder class) so **no source code leaves the machine**.

### Architecture diagram (mermaid)

```mermaid
flowchart LR
  Developer["Developer_in_VSCode"] --> Tripwire["Tripwire_Extension_TS"]
  Tripwire -->|"Conflict_detected (<<<<<<< HEAD)"| WebviewUI["Webview_UI"]
  WebviewUI -->|"Resolve_with_NeuralSync"| Middleware["FastAPI_Middleware_Localhost"]
  Middleware -->|"Context_payload (ours,theirs,surrounding)"| Inference["Inference_Engine"]
  Inference -->|"Synthesized_resolution (strict_schema)"| Middleware
  Middleware -->|"Validated_result"| Tripwire
  Tripwire -->|"Inject_code + strip_markers"| Editor["Active_Editor_File"]
```

### Architectural constraints (non-negotiables)
- **Low overhead in IDE**: detection must be debounced and lightweight.
- **Schema-controlled output**: return must be structured (avoid markdown/codefence injection).
- **Security posture**: support “privacy pivot” where the inference runs locally.

---

## 4) Flow chart (end-to-end resolution)

### Conflict resolution flow (mermaid)

```mermaid
flowchart TD
  Start["Start"] --> Edit["Developer_edits_or_opens_conflicted_file"]
  Edit --> Detect{"Tripwire_detects_conflict_markers?"}
  Detect -- "No" --> Idle["Idle (no action)"] --> Edit
  Detect -- "Yes" --> UI["Show_webview_prompt"]
  UI --> Click{"User_clicks_resolve?"}
  Click -- "No" --> Manual["User_resolves_manually"] --> EndNode["End"]
  Click -- "Yes" --> Extract["Extract_ours_theirs_and_context"]
  Extract --> Build["Build_strict_request_payload"]
  Build --> Send["Send_to_FastAPI_endpoint"]
  Send --> Validate["Backend_validates_payload (Pydantic)"]
  Validate --> Infer["Run_inference (cloud_or_local)"]
  Infer --> Guard["Safety_checks (schema + sanity)"]
  Guard --> Apply["Return_resolution_to_extension"]
  Apply --> Inject["Inject_resolved_code_and_remove_markers"]
  Inject --> EndOk["End (resolved_in_editor)"]
```

### Talk-track (what to say during a demo)
- “Neural-Sync detects the conflict in real time.”
- “I click one button; the backend packages context safely.”
- “The model synthesizes a hybrid that keeps both intents.”
- “The extension injects the final code—no manual copy/paste.”

---

## 5) Used technologies and tools

### Client (IDE)
- **VS Code Extension API** (TypeScript)
  - file-change listener: `vscode.workspace.onDidChangeTextDocument`
  - UI layer: **Webview**
  - injection: apply edits to the active editor document

### Backend (Middleware)
- **Python** + **FastAPI**
- **Pydantic** for request/response validation
- **CORS controls** (notably for `vscode-webview://` origins)
- **Uvicorn** for the local dev server (e.g., `uvicorn main:app --reload --port 8000`)

### AI / Inference
- **Cloud prototype**: Groq API + a code-capable LLM (noted in the reference repo)
- **Local-first path**: Ollama + code model (e.g., Qwen 2.5 Coder family)

### Dev + Ops
- **Git** (merge conflict workflow target)
- **Node.js / npm** for extension dependencies
- **Vercel** (noted in the reference repo for backend deployment path in earlier iterations)

---

## 6) Future scope

Neural-Sync can expand from “single conflict block synthesis” to a full **semantic merge system**:

- **AST-aware merging (Tree-sitter)**  
  Move from text context → structured parse trees to understand symbols, scopes, and transformations.

- **Multi-file context tracking**  
  When a conflict is caused by a refactor across files, Neural-Sync should load and reason about related definitions and usages.

- **Deterministic validation**  
  Add automated guards before injection:
  - lint checks
  - type checks (TS/JS projects)
  - unit tests (optional quick-run)

- **Better enterprise controls**
  - policy toggles: local-only vs cloud-allowed
  - audit logs of what was changed (diff summaries)
  - configurable redaction rules for sensitive strings

---

## 7) Further developments (planned improvements)

These are “next engineering steps” that improve product readiness:

- **Resolution quality scoring**  
  Provide a confidence score and show a preview diff in the UI before injection.

- **Conflict clustering**
  Detect multiple conflict blocks in a file and resolve them as a single coherent batch.

- **Prompt / schema hardening**
  - strict JSON-only exchange
  - whitelist allowed fields (no unbounded free text)

- **Performance & acceleration**
  - local caching of embeddings/context
  - GPU/WebGPU acceleration for local inference and faster turnaround

---

## 8) How is it useful? (practical value)

### For developers
- Cuts the “conflict tax” from minutes/hours to a quick assisted workflow.
- Reduces mistakes by synthesizing a coherent result rather than manual stitching.
- Keeps work inside the IDE with minimal context switching.

### For teams / organizations
- Faster integration and fewer late-stage release delays.
- Less reviewer time wasted on conflict cleanup commits.
- Enables AI assistance **without violating security posture** (local-first inference option).

---

## 9) Advantages

- **Intent-based merging**: combines the meaning of both branches, not the literal text.
- **IDE-native workflow**: no extra CLI steps; resolution is triggered in VS Code.
- **Autonomous + fast loop**: one-click resolve with automatic marker stripping and injection.
- **Security-aware design**: supports a “privacy pivot” where code never leaves the machine.
- **Extensible architecture**: can evolve from LLM text synthesis → AST-based semantic merge engine.

---

## 10) What makes Neural-Sync special?

### 1) It treats merge conflicts as a product problem, not a developer chore
Most tools provide better UI for manual editing. Neural-Sync is built to **produce the resolution**, not just display the conflict.

### 2) It targets the highest-friction moment in engineering workflow
Merge conflicts happen under deadline pressure. Neural-Sync is designed to intervene exactly at that moment with minimal overhead.

### 3) It is built for enterprise constraints
The “privacy pivot” (local inference) is not an afterthought—it is part of the core positioning:
- **Zero-trust compatible** path
- **No source-code exfiltration** required to get AI assistance

---

## Short closing (presentation ending)

Neural-Sync is a practical, IDE-native system for **semantic conflict synthesis** that reduces integration risk and developer waste while supporting a **local-first, zero-trust** deployment model. The roadmap evolves it from fast LLM-based resolution into a robust AST-aware semantic merge engine.
