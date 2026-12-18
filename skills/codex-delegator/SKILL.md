---
name: codex-delegator
description: >-
  General-purpose, model-agnostic delegation protocol for OpenAI Codex CLI
  (defaulting to the latest Astra model at xhigh reasoning, with explicit model
  override) while Antigravity acts as orchestrator, salon co-thinker,
  supervisor, and objective verifier. Default to Codex Execute (rather than
  Antigravity coding + Codex reviewing) for non-trivial coding, engineering
  builds, simulations, and structured multi-source deliverables. Use Discussion
  for 3-way salons on unsettled direction, trade-offs, or root-cause diagnosis,
  and Review for bounded adversarial audits. Skip only for genuinely trivial
  local edits outside mandatory Review triggers, workflows bound to
  Antigravity-exclusive tools/sidecars, or rapid interactive steering better
  suited to Codex Desktop/TUI.
---

# Codex Delegator (3-Mode Delegation Protocol)

Antigravity acts as orchestrator, independent salon co-thinker, supervisor, and
objective verifier. Codex CLI (`codex`, defaulting to the latest Astra model at
`xhigh`) is the **default execution engine** for non-trivial coding and
high-density engineering delivery, plus an independent peer for `Review` and
3-way `Discussion`.

**Core Principles**:
1. **Codex-first `Execute` for non-trivial coding**: Because Codex + Astra
   outperforms Antigravity on sustained multi-file coding, delegate non-trivial
   implementation directly to Codex `Execute` instead of coding in Antigravity
   and running multi-round Codex review loops.
2. **Outcome-driven `Execute` specs**: Describe only **objective**,
   **boundaries/constraints**, **acceptance/verification criteria**, and **raw
   source paths**. Leave *how* to implement to Codex—do not pre-compress raw
   evidence and do not write natural-language pseudo-code.
3. **Zero domain hardcoding**: Inject project specs, rubrics, and verifiers
   dynamically from the active task rather than hardcoding future constraints.

**Autonomy policy**: Launch Codex CLI without pre-approval whenever the task
fits the routing below and has a concrete isolation mode and objective
verification oracle.

## Defaults

- **Model (Dynamic, Latest Astra by Default)**: Never hardcode a versioned
  model ID or rely on `~/.codex/config.toml`. Resolve the model slug at runtime
  via `codex debug models` (`--bundled` offline fallback; see
  [isolation-and-oracles.md](./references/isolation-and-oracles.md)):
  - **Default**: Lowest `priority` visible (`visibility == "list"`) model
    matching `astra`, passed via `-m <model>`.
  - **User override**: Exact slug -> `-m <slug>` verbatim; family name (e.g.,
    `sol`, `terra`, `luna`) -> latest visible model in that family.
- **Reasoning Effort**: `-c model_reasoning_effort=xhigh` by default (verify
  against `supported_reasoning_levels` if overriding models; change only when
  the user requests another tier).
- **Artifacts & Session Persistence**: Persist prompts, JSONL logs, `-o`
  summaries, and `meta.json` (including `thread_id`) outside the workspace
  under the OS temp directory (`$env:TEMP\codex-delegator\<run-id>\` on
  Windows; `${TMPDIR:-/tmp}/codex-delegator/<run-id>/` on macOS/Linux).
- **Environment**: Cross-platform—supports **Windows PowerShell (`pwsh`)** and
  **macOS / Linux (`bash`/`zsh`)** (use the matching shell snippets in
  [isolation-and-oracles.md](./references/isolation-and-oracles.md)). Pipe
  prompts via stdin (`-`). Pass `--skip-git-repo-check` outside Git repos, and
  `-i <file>` (repeatable) for visual inputs.

## Routing

- **Codex `Execute` (Default for Non-Trivial Builds)**:
  - Non-trivial coding, multi-file implementation, refactors, test harnesses,
    non-local bug fixes, engineering/simulation builds, or structured
    multi-source deliverables (optionally with `--output-schema`).
  - **Prefer Codex `Execute` directly** over "Antigravity codes + Codex
    reviews".
- **Codex `Review` (Bounded Independent Audit)**:
  - Fresh `-s read-only` audit of Antigravity-authored or external work, or a
    high-stakes final merge/launch gate.
  - **Mandatory fresh-session `Review` triggers (never self-waive)**:
    1. **Cross-ticket integration**: After combining `>=2` bounded `Execute`
       tickets (or `Execute` + orchestrator glue edits), capture the pre-merge
       baseline commit and audit the **full integrated branch diff**
       (`git diff <base> --` plus staged/unstaged/untracked deliverables)
       against verbatim approved requirements so cross-ticket interface gaps
       cannot hide between narrow ticket scopes.
    2. **Specs, prompts & `>30 min` launch gates**: Before registering or
       freezing evaluation/benchmark specs or prompts, or launching any
       `>30 min` experiment/run—including all orchestrator-written glue configs
       and launch flags.
    3. **Paper/reference reproduction & visual deliverables**: Must render
       output PNGs first (plus rendered primary reference figures/photos
       whenever reproducing or comparing against a paper/reference) and pass
       them via `codex exec -i <file.png>` to `Review`.
  - Skip fresh-session `Review` **only** on single-ticket, low-blast-radius
    `Execute` runs outside the mandatory triggers above, where automated
    objective oracles and full `git diff` inspection already prove end-to-end
    closure with no unreviewed glue.
- **Codex `Discussion` (3-Way Salon: User + Antigravity + Codex)**:
  - Unsettled direction, architecture/research trade-offs, or unclear root
    causes where two independent high-reasoning perspectives materially improve
    the user's decision.
  - Do not insert `Discussion` before a task whose direction and boundaries are
    already clear—go straight to `Execute`.
- **Handle Directly in Antigravity**:
  - Small, unambiguous local edits (quick fixes, docs/index sync, tiny
    post-review tweaks) where CLI launch + verification costs more than doing
    it directly. *(Subordinate to mandatory `Review` triggers: never classify
    evaluation/benchmark spec or prompt registration/freezing, cross-module
    glue, or `>30 min` experiment launch configs as exempt "small edits".)*
  - Workflows bound to Antigravity-exclusive MCP servers, browser subagent,
    plugins, or sidecars.
- **Recommend Interactive Codex (Desktop/TUI)**:
  - Tasks requiring rapid, continuous human mid-turn `steer` or live GUI
    supervision.

## Pre-Flight Contract (4 Orthogonal Axes)

Resolve all 4 axes before launching `codex exec`:

1. **Mode (`Execute` | `Review` | `Discussion`)**:
   - `Execute`: End-to-end delivery (single-shot or sequential milestones on
     one `thread_id`).
   - `Review`: Fresh `-s read-only` adversarial audit against original approved
     requirements and current scope.
   - `Discussion`: 3-way salon; default `-s read-only`, or an isolated temp
     scratch dir (`Output-Isolated`) if quick empirical checks are needed to
     settle a technical dispute.
2. **Isolation** *(exact commands in
   [isolation-and-oracles.md](./references/isolation-and-oracles.md))*:
   - `Read-Only` (`-s read-only`)
   - `Git-Isolated` (temp branch `codex/<slug>-<YYYYMMDD-HHMM>` via worktree
     default, or in-place branch fallback; merge + delete after verification)
   - `Output-Isolated` (untouched inputs, dedicated `<outDir>`,
     `--skip-git-repo-check`, `--add-dir` as needed)
   - `In-Place Controlled` (fallback only when toolchains forbid relocation;
     capture pre-run state/backup)
3. **Input Framing** *(templates in
   [prompt-patterns.md](./references/prompt-patterns.md))*:
   - **`Execute`**: State **Objective**, **Raw Inputs**, **Boundaries / Hard
     Constraints**, and **Acceptance / Verification Criteria**. Leave
     implementation details to Codex. Only mention open trade-offs when a
     genuine unresolved choice exists—never invent edge-case questions for
     clear tasks. When a mandatory pre-launch `Review` gate applies (e.g., a
     `>30 min` run), bound `Execute` to prepare runnable artifacts, fast
     preflight/smoke checks, and the exact launch command, **stopping before
     launching the `>30 min` run** until the fresh read-only `Review` passes.
   - **`Discussion`**:
     - *Anti-Anchoring*: Form Antigravity's own thesis first, but send Codex
       Round 1 only the raw question, raw evidence, and hard constraints—do not
       leak Antigravity's conclusion (unless explicitly stress-testing an
       existing proposal, clearly labeled as such).
     - *Zero-Distortion*: Never only paraphrase Codex—preserve its core thesis,
       sharpest disagreements, and key verbatim quotes alongside the raw path
       to `<runDir>/last_message_round_N.md`.
   - **`Review`**: Pass verbatim approved requirements (or exact spec paths),
     current scope/Non-Goals, and the **full integrated diff** (`git diff <base> --`
     plus staged/unstaged/untracked deliverables and glue/launch configs—never
     isolated ticket slices or `..HEAD` alone when uncommitted edits exist).
     For visual/spatial/chart deliverables or paper/reference reproductions,
     render output PNGs first (plus rendered source reference figures whenever a
     paper/reference applies) and attach them via `-i <file.png>`.
4. **Verification Oracle(s)** *(checklists in
   [isolation-and-oracles.md](./references/isolation-and-oracles.md))*:
   - Commit to at least one objective oracle before launch (`Executable`,
     `Artifact / Diff`, `Visual / Perceptual`, `Traceability`). A model summary
     is never a valid oracle. For paper/reference reproductions and spatial or
     graphical deliverables, `Visual / Perceptual` (rendered output PNGs—plus
     rendered source reference figures when reproducing/comparing against a
     reference—passed via `-i` in `Review`) is **mandatory**, never replaced by
     text/code or scalar metrics alone.
   - Same-thread `Self-Audit` (`resume`) is **optional**: use only when
     objective automated oracles cannot fully cover design/product quality or
     initial diff inspection looks incomplete (skip when automated oracles and
     `git diff` are already clean).

## End-to-End SOP

### 1. Compose & Isolate
- Write `<runDir>/prompt_round_1.md` from
  [prompt-patterns.md](./references/prompt-patterns.md) and record run metadata
  in `<runDir>/meta.json`.
- Set up isolation per
  [isolation-and-oracles.md](./references/isolation-and-oracles.md).

### 2. Launch, Watchdog & Steer
- Launch asynchronously via `run_command` (`WaitMsBeforeAsync: 1000`).
- Arm a reactive watchdog immediately via `schedule` (`DurationSeconds: 120`,
  then `180` while healthy, `TimerCondition` = background `TaskId`; never use
  `sleep` / `Start-Sleep` or polling loops).
- On wakeup while still running: inspect `manage_task(Action="status")` + real
  progress (`events_round_N.jsonl` growth + `git diff --stat` or output dir).
  Re-arm `schedule` if progressing; if stalled across 2 consecutive checks or
  looping, `kill`, diagnose from `events_round_N.jsonl`, and `resume` with
  targeted steering.
- Reuse `thread_id` via `codex exec resume <threadId>` for follow-ups, salon
  Round 2+, fixes, or `Discussion -> Execute` transitions (passing explicit
  `-c sandbox_mode=...` when upgrading from `-s read-only`); use `fork` to
  explore competing branches without polluting the main thread.

### 3. Resolve & Verify (By Mode)
Always extract `thread_id` into `<runDir>/meta.json` and read
`last_message_round_N.md`, never taking claims at face value:

- **`Discussion` (3-Way Salon)**:
  1. Fact-check any disputed files, numbers, or claims directly.
  2. Report clearly to the user: **(a) Consensus**, **(b) Core Divergence**
     (Antigravity's view vs. Codex's view with verbatim key excerpts + raw
     file link), **(c) Conditional Trade-Offs** (under what assumptions each
     option wins, checking against self-rationalization), and **(d) Decision
     Forks** (continue salon via `resume` with user input + rebuttal, or lock
     the decision and move to `Execute`).

- **`Execute`**:
  1. Independently run every pre-committed objective oracle and inspect the
     actual diff/artifacts (check for half-done stubs or unverified claims).
  2. *(Optional)* Run 1 concise same-thread `Self-Audit` via `resume` only if
     automated oracles don't cover key design/content risks or diff inspection
     flags gaps (inspect edits to reject scope creep).
  3. **Fix routing**: Tiny local fix -> Antigravity directly; structural or
     incomplete gap -> concrete defect delta via `resume` (max 3 fix rounds per
     milestone before re-framing or escalating to the user).
  4. **Mandatory `Review` gate**: Whenever any mandatory `Review` trigger under
     `## Routing` applies (`>=2` tickets or `Execute` + orchestrator glue,
     registering/freezing evaluation specs or prompts, paper/reference
     reproduction & visual deliverables, or before launching a `>30 min` run),
     run 1 fresh `-s read-only` `Review` on the full integrated branch state
     (`git diff <base> --` + untracked deliverables, attaching rendered PNGs via
     `-i` per trigger 3) before declaring readiness or launching the gated run.

- **`Review` (Strict Bounds & Adjudication)**:
  - **No-Veto & 2-Round Cap**: Codex is an independent auditor, never a
    blocking release gate. Cap at **max 1 full review + 1 optional delta
    re-verify** (strictly checking Round-1 `Fix Now` closures and regressions).
    Never enter Round 3+ autonomously—escalate to the user if consequential
    issues remain.
  - **Pre-Fix Git Checkpoint**: Ensure prior work sits on a clean baseline
    commit before applying non-trivial review fixes.
  - **Mandatory Transparency**: Preserve Codex's raw, unfiltered findings
    verbatim for the user.
  - **Independent Adjudication**: Fact-check cited anchors against actual code
    and specs, distinguish real-workflow risk from synthetic adversarial edge
    cases against heuristic checks, then classify every finding into:
    - `Fix Now` (breaks approved requirement/invariant or real primary usage)
    - `Re-frame / Simplify` (stop patch spirals on brittle heuristics; simplify
      or remove ill-posed gates)
    - `Defer (Later)` (out-of-scope improvement; record revisit condition)
    - `Reject` (factually wrong, handled elsewhere, conflicts with Non-Goal, or
      cost exceeds real risk)
    - `Escalate to User` (genuine ambiguity or consequential trade-off)
  - Whenever rejecting, deferring, or re-framing a Codex `Blocker`/`Major`
    finding, call it out explicitly alongside Codex's raw text with exact
    anchors.

### 4. Finalize & Cleanup
- `Git-Isolated`: Commit verified work on `<tempBranch>`, merge into
  `<baseBranch>` (re-verifying after any conflict resolution), and immediately
  remove the temp worktree and delete `<tempBranch>`.
- `Output-Isolated`: Verify final manifest, promote if staged, clean temp
  staging.
- On abort/failure: Always remove temporary worktrees/staging dirs and either
  delete unmerged temp branches or report their exact path/name if preserving
  partial work.
