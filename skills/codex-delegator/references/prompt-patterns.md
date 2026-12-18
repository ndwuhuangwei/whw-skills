# Codex Prompt Patterns

Domain-agnostic prompt templates for the 3 delegation modes (`Execute`,
`Discussion`, `Review`) plus same-thread follow-ups. Keep prompts grounded in
raw source paths rather than lossy summaries, and inject only the constraints
that genuinely belong to the active task.

---

## 1. Execute (Default Mode)

Core rule: describe **Objective**, **Raw Inputs**, **Boundaries**, and
**Acceptance / Verification Criteria**—leave *how* to implement to Codex. Do
not add speculative rules or manufacture open questions for clear tasks.

```markdown
# Execute: <Concise Deliverable / Milestone Title>

## Objective
<1-3 sentences: what outcome/deliverable we need and what done looks like.>

## Workspace & Raw Inputs
- Working root: `<workDir>`
- Scope / target deliverables:
  - `<path_or_dir_a>`: <expected role>
- Raw references (inspect directly; do not rely on summaries alone):
  - `<raw_spec_code_or_data_path>`
  - Attached images (`-i`, if any): <what each shows>

## Boundaries & Constraints
- <Hard contract, interface, tolerance, project rule, or explicit Non-Goal>
- <Additional active constraint, if any>

## Acceptance & Verification
Verify objectively before finishing:
1. `<Test suite, build/DRC/simulation command, render export, or traceability check>`
2. `<Second oracle, if applicable>`

## Completion
Execute end-to-end; you own the implementation design within the boundaries
above. If you encounter a concrete contradiction in the codebase or constraints
that blocks clean delivery, surface it with exact evidence rather than working
around it silently. Report:
1. Deliverables created/modified
2. Exact verification commands/checks run and observed results
3. Any concrete risks or contradictions found
```

*(For structured report/synthesis deliverables—optionally with
`--output-schema`—add exact source-anchor traceability under `Boundaries &
Constraints` rather than using a separate mode. When a mandatory pre-launch
`Review` gate applies—such as a `>30 min` experiment—explicitly instruct Codex
under `Boundaries & Constraints` to prepare runnable artifacts, fast preflight
checks, and the exact launch command, and **stop before launching the `>30 min`
run** until the fresh read-only `Review` is adjudicated.)*

---

## 2. Discussion (3-Way Salon: User + Antigravity + Codex)

Use when direction, trade-offs, or root causes are unsettled.

**Anti-Anchoring**: In Round 1, Antigravity forms its own thesis internally but
sends Codex only the raw question, raw evidence, and hard constraints—without
leaking Antigravity's conclusion (unless explicitly stress-testing an existing
proposal, clearly labeled as such).

### 2a. Salon Round 1 (`-s read-only`, or isolated temp scratch if empirical proof is needed)

```markdown
# Discussion (Round 1): <Topic or Decision Question>

## Question & Context (Verbatim User Framing)
<Verbatim user question/dilemma + brief factual context; omit Antigravity's own
conclusion.>

## Raw Evidence (Inspect Directly)
- `<raw_file_log_or_spec_path_1>`: <what it is>
- `<raw_file_log_or_spec_path_2>`: <what it is>
- Attached images (`-i`, if any): <what each shows>

## Hard Constraints
- <Non-negotiable physical, budget, timeline, compatibility, or scope boundary>

## Salon Mandate
Form your own **independent, first-principles position** for a 3-way discussion
with the user and Antigravity:
1. **Core Thesis & Recommendation**: Your view of the reality and best path
   forward, with reasoning.
2. **Assumptions Challenged & Blind Spots**: Hidden assumptions, false
   dichotomies, or failure modes in the current framing.
3. **Best Competing Option & Decision Boundary**: Strongest alternative and
   under what concrete assumptions/priorities each option wins.
4. **Evidence Anchors & Falsifier**: Ground claims in exact file/line/metric
   anchors, and state what evidence would change your mind.

Do NOT modify repository files (use only the designated temp scratch dir if
empirical checks are authorized).
```

### 2b. Salon Round 2+ (`resume <threadId>`)

```markdown
# Discussion (Round <N>): User Direction & Cross-Examination

## User's New Input / Constraints
<Verbatim user feedback, updated priorities, or rejected options.>

## Antigravity's Counter-Position / Rebuttal
<Where Antigravity agrees, where it disagrees with your Round <N-1> view, and
the evidence/trade-offs behind that pushback.>

## Required Response
Engage directly (no polite hedging):
1. **Concessions**: Where new constraints or evidence changed your position.
2. **Defenses**: Where you still hold your ground and what risk/evidence is
   being underestimated.
3. **Updated Decision Boundary**: Narrow the choice so the user can either
   conclude or transition directly into `Execute`.

Keep repository files untouched (read-only).
```

---

## 3. Review (Independent Adversarial Audit, `-s read-only`)

Use in a fresh `-s read-only` session for Antigravity/external work or
high-stakes final gates. Pass verbatim approved requirements (or exact spec
paths), preserve Codex's unfiltered findings for the user, and adjudicate
independently.

```markdown
# Independent Review: <Subject Under Review>

## Mandate
Audit the deliverables below against the original approved requirements and
current scope boundaries. Verify claims directly against the artifacts—do not
take summaries at face value. Equally, do not invent issues to fill a quota or
treat heuristic checks as a synthetic fuzzing target: if a dimension passes on
the real problem and invariants, say so clearly; if an existing check/gate
looks brittle or ill-posed, recommend simplifying or removing it.

## Original Approved Requirements (Source of Truth)
<Verbatim approved requirements or exact spec path(s):>
- `<path_to_approved_spec_or_raw_requirements>`

## Current Scope & Explicit Non-Goals
- Current stage & risk bar: <e.g., Milestone N / production release>
- Explicitly out of scope (Non-Goals): <intentional deferrals or simplifications>

## Deliverables & Evidence to Inspect
- Full integrated diff / scope against pre-integration baseline (use `git diff <base> --` plus `git status --short` / untracked deliverables so uncommitted worktree or orchestrator glue edits are never missed; include registered/frozen specs or prompts and launch scripts/flags): `<paths_or_diff_cmd>`
- `<artifact_or_directory_1>`
- Attached visual evidence (`-i`, mandatory for paper/reference reproductions, 3D/spatial geometry, and figures—attach rendered output PNGs, plus rendered primary source figures whenever reproducing or comparing against a reference): `<what each PNG shows>`
- Claimed verification summary (verify independently): <brief summary or path>

## What to Check
1. Omissions, scope shrinkage, half-implemented requirements, or cross-ticket/glue interface disconnects.
2. Unsupported or weakly verified completion claims (including visual/physical mismatch against attached reference figures).
3. Concrete product, design, physical, or logic flaws on real usage (including spec/prompt/launch-config hazards).
4. Maintainability defects, silent error swallowing, or broken invariants.

## Output Rules
- Read-only review: do NOT modify any files.
- Zero-Blocker outcomes are completely valid; this report informs the
  orchestrator/user rather than acting as a binary blocking gate.
- Calibrated severities:
  - `Blocker`: Breaks an approved requirement/hard invariant or causes a
    concrete, realistic failure in primary usage. Do NOT rate synthetic
    counterexamples against heuristic boundaries as `Blocker`.
  - `Major`: Significant correctness, design, generality, or maintainability
    defect with realistic impact in current scope.
  - `Minor / Deferrable`: Low-likelihood corner case, synthetic edge case,
    polish, or future hardening.
  - `Question / Trade-off`: Genuine ambiguity or consequential trade-off for
    human judgment.
- For each finding, provide: (1) exact evidence anchor, (2) basis & likelihood
  (`Real-Input` vs `Synthetic`), (3) impact, and (4) recommended action
  (`Fix Now`, `Simplify / Remove Gate`, or `Defer Later`).
```

### 3b. Delta Re-Verify (Round-2 Review Follow-Up Only, `-s read-only`)

```markdown
# Bounded Delta Re-Verification (Round 2 — Final Review Pass)

Verify ONLY whether the confirmed Round-1 fixes below are closed and whether
those edits introduced any concrete regression. Do NOT re-open a full-repo bug
hunt or craft new synthetic counterexamples against already-passing heuristics.

## Round-1 Fixes to Verify
1. **[<Item 1>]** `<file/path>` — Expected closure: <exact invariant/behavior>
2. **[<Item 2>]** `<file/path>` — Expected closure: <exact invariant/behavior>

Read-only: do NOT modify any files. Report per-item `Closed` / `Unclosed` with
exact evidence and any direct regression only.
```

---

## 4. Self-Audit (Optional Same-Thread `resume`)

Optional pre-acceptance check on the same `thread_id` when automated oracles do
not fully cover design/content quality or initial diff review flags gaps.

```markdown
# Self-Audit (Same-Thread Pre-Acceptance Check)

Critically audit your own work against the original objective, boundaries, and
acceptance criteria—do not merely summarize what you did.

Check for:
1. Real design/logic gaps or missed requirements.
2. Silent shortcuts, stubs, or unverified claims (confirm checks reflect the
   final state, not an earlier iteration).
3. Broken invariants or unclear/brittle code.

Fix concrete, in-scope defects cleanly and re-run objective verification. Do
not use self-audit for out-of-scope refactors or speculative corner-case
hardening—note worthwhile future ideas briefly instead.
```

---

## 5. Incremental Steer / Fix (Same-Thread `resume` or `fork`)

Use for mid-task deltas, defect fixes, `Discussion -> Execute` transitions
(passing `-c sandbox_mode=...`), or branching alternatives via `fork`.

```markdown
# Follow-Up Update (Round <N>)

Keep the original objective and unchanged boundaries intact. Incorporate:

## Delta / Required Fixes
1. **[<Location or requirement>]** <Concrete new constraint, user decision, or
   observed defect.> — Expected: <target outcome>
2. **[<Failed check>]** <Exact command and observed failure.>

Apply cleanly within scope, re-run objective verification (`<checks>`), and
report exact changes and observed results.
```
