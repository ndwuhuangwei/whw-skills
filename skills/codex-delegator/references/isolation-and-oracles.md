# Execution Mechanics: CLI Invocations, Isolation & Verification Oracles

Verified against `codex-cli 0.170.0`. Cross-platform command references for
**Windows (PowerShell `pwsh`)** and **macOS / Linux (`bash` / `zsh`)**.

---

## 1. Run Directory, Metadata & CLI Patterns

Always store run artifacts outside the target workspace:

**Windows (PowerShell `pwsh`):**
```powershell
$runId  = "$slug-$(Get-Date -Format 'yyyyMMdd-HHmmss')"
$runDir = Join-Path $env:TEMP "codex-delegator\$runId"
New-Item -ItemType Directory -Force -Path $runDir | Out-Null
```

**macOS / Linux (`bash` / `zsh`):**
```bash
TMP_ROOT="${TMPDIR:-/tmp}"
TMP_ROOT="${TMP_ROOT%/}"
RUN_ID="${SLUG}-$(date +%Y%m%d-%H%M%S)"
RUN_DIR="${TMP_ROOT}/codex-delegator/${RUN_ID}"
mkdir -p "$RUN_DIR"
```

### Dynamic Model & Reasoning Resolution

Never hardcode a versioned model ID and never assume `~/.codex/config.toml` is
up to date. Query Codex's live model catalog before launch (`codex debug models`,
falling back to `--bundled` if offline):

**Windows (PowerShell `pwsh`):**
```powershell
# Optional user overrides: $requestedModel (exact slug OR family keyword), $requestedEffort
$catalog = try {
  (codex debug models 2>$null) | ConvertFrom-Json
} catch { $null }
if (-not $catalog -or -not $catalog.models) {
  $catalog = (codex debug models --bundled) | ConvertFrom-Json
}

if ($requestedModel) {
  $exact = $catalog.models | Where-Object { $_.slug -eq $requestedModel } | Select-Object -First 1
  if ($exact) {
    $modelEntry = $exact
    $model = $exact.slug
  } else {
    $pat = [regex]::Escape($requestedModel)
    $modelEntry = $catalog.models |
      Where-Object { $_.visibility -eq 'list' -and ($_.slug -match "(?i)$pat" -or $_.display_name -match "(?i)$pat") } |
      Sort-Object priority |
      Select-Object -First 1
    $model = if ($modelEntry) { $modelEntry.slug } else { $requestedModel }
  }
} else {
  $modelEntry = $catalog.models |
    Where-Object { $_.visibility -eq 'list' -and $_.slug -match '(?i)astra' } |
    Sort-Object priority |
    Select-Object -First 1
  if (-not $modelEntry) { throw 'No visible Astra model found in codex debug models.' }
  $model = $modelEntry.slug
}

$effortVal = if ($requestedEffort) { $requestedEffort } else { 'xhigh' }
```

**macOS / Linux (`bash` / `zsh`, uses `python3` with zero extra deps):**
```bash
# Optional user overrides: REQUESTED_MODEL (exact slug OR family keyword), REQUESTED_EFFORT
MODELS_JSON="$RUN_DIR/models.json"
if ! codex debug models > "$MODELS_JSON" 2>/dev/null || ! python3 -c 'import json,sys; d=json.load(open(sys.argv[1])); assert d.get("models")' "$MODELS_JSON" 2>/dev/null; then
  codex debug models --bundled > "$MODELS_JSON"
fi

MODEL="$(python3 - "$MODELS_JSON" "${REQUESTED_MODEL:-}" <<'PY'
import json, sys

catalog_path, requested = sys.argv[1], sys.argv[2].strip()
with open(catalog_path, "r", encoding="utf-8") as f:
    models = json.load(f).get("models", [])

entry = None
if requested:
    entry = next((m for m in models if m.get("slug") == requested), None)
    if entry is None:
        pat = requested.lower()
        cands = [
            m for m in models
            if m.get("visibility") == "list"
            and (pat in m.get("slug", "").lower() or pat in m.get("display_name", "").lower())
        ]
        cands.sort(key=lambda m: m.get("priority", 9999))
        entry = cands[0] if cands else None
    print(entry["slug"] if entry else requested)
else:
    cands = [
        m for m in models
        if m.get("visibility") == "list"
        and "astra" in m.get("slug", "").lower()
    ]
    cands.sort(key=lambda m: m.get("priority", 9999))
    if not cands:
        raise SystemExit("No visible Astra model found in codex debug models.")
    print(cands[0]["slug"])
PY
)"
EFFORT_VAL="${REQUESTED_EFFORT:-xhigh}"
```

*(If overriding to a non-Astra model whose `supported_reasoning_levels` does not
include the requested effort, inspect `supported_reasoning_levels` in the
catalog entry and confirm or adjust before launching.)*

Persist resolved metadata in `<runDir>/meta.json` (update `thread_id` as soon
as the first `events.jsonl` emits `thread.started`):

**Windows (PowerShell `pwsh`):**
```powershell
$meta = [ordered]@{
  run_id      = $runId
  model       = $model         # exact resolved slug from codex debug models
  effort      = $effortVal
  mode        = $mode          # Execute | Review | Discussion
  isolation   = $isolation     # Read-Only | Git-Isolated | Output-Isolated | In-Place
  work_dir    = $workDir
  base_branch = $baseBranch    # $null if not Git-Isolated
  temp_branch = $tempBranch    # $null if not Git-Isolated
  wt_dir      = $wtDir         # $null if worktree not used
  out_dir     = $outDir        # $null if not Output-Isolated
  oracles     = $oracles       # e.g. @('Executable', 'Artifact')
  thread_id   = $null
}
$meta | ConvertTo-Json -Depth 4 | Set-Content -Encoding UTF8 "$runDir\meta.json"
```

**macOS / Linux (`bash` / `zsh`):**
```bash
RUN_ID="$RUN_ID" MODEL="$MODEL" EFFORT_VAL="$EFFORT_VAL" MODE="$MODE" \
ISOLATION="$ISOLATION" WORK_DIR="$WORK_DIR" BASE_BRANCH="${BASE_BRANCH:-}" \
TEMP_BRANCH="${TEMP_BRANCH:-}" WT_DIR="${WT_DIR:-}" OUT_DIR="${OUT_DIR:-}" \
ORACLES="${ORACLES:-Executable,Artifact}" \
python3 - "$RUN_DIR/meta.json" <<'PY'
import json, os, sys

def opt(key):
    val = os.environ.get(key, "")
    return val if val else None

meta = {
    "run_id": os.environ["RUN_ID"],
    "model": os.environ["MODEL"],
    "effort": os.environ["EFFORT_VAL"],
    "mode": os.environ["MODE"],
    "isolation": os.environ["ISOLATION"],
    "work_dir": os.environ["WORK_DIR"],
    "base_branch": opt("BASE_BRANCH"),
    "temp_branch": opt("TEMP_BRANCH"),
    "wt_dir": opt("WT_DIR"),
    "out_dir": opt("OUT_DIR"),
    "oracles": [x.strip() for x in os.environ.get("ORACLES", "").split(",") if x.strip()],
    "thread_id": None,
}
with open(sys.argv[1], "w", encoding="utf-8") as f:
    json.dump(meta, f, indent=2)
PY
```

### Initial Launch (`codex exec`)

Add optional flags strictly as needed:
- `-s read-only` for `Read-Only` isolation (`Review`, `Discussion`, or read-only `Execute` queries)
- `-s workspace-write` when restricting writes strictly to `<workDir>` (+ `--add-dir`)
- `--skip-git-repo-check` whenever `<workDir>` is NOT a Git repo
- `--add-dir <dir>` (repeatable) for additional accessible directories
- `-i <image-path>` (repeatable) to attach visual evidence
- `--output-schema <schema.json>` when enforcing structured JSON output

**Windows (PowerShell `pwsh`):**
```powershell
Get-Content -Raw -Encoding UTF8 "$runDir\prompt_round_1.md" |
  codex exec -C $workDir `
    -m $model `
    -c "model_reasoning_effort=$effortVal" `
    --json `
    -o "$runDir\last_message_round_1.md" `
    - | Tee-Object -FilePath "$runDir\events_round_1.jsonl"
```

**macOS / Linux (`bash` / `zsh`):**
```bash
set -o pipefail
codex exec -C "$WORK_DIR" \
  -m "$MODEL" \
  -c "model_reasoning_effort=$EFFORT_VAL" \
  --json \
  -o "$RUN_DIR/last_message_round_1.md" \
  - < "$RUN_DIR/prompt_round_1.md" | tee "$RUN_DIR/events_round_1.jsonl"
```

*(Omit `-s` on writable runs when external toolchains/paths configured in
`~/.codex/config.toml` are required; always pass `-s read-only` on `Read-Only`
runs because `config.toml` may default to a broader sandbox.)*

### Extracting `thread_id`

**Windows (PowerShell `pwsh`):**
```powershell
$threadId = (Get-Content "$runDir\events_round_1.jsonl" |
  ForEach-Object { try { $_ | ConvertFrom-Json } catch { $null } } |
  Where-Object { $_.type -eq 'thread.started' } |
  Select-Object -First 1).thread_id
```

**macOS / Linux (`bash` / `zsh`):**
```bash
THREAD_ID="$(python3 - "$RUN_DIR/events_round_1.jsonl" <<'PY'
import json, sys

with open(sys.argv[1], "r", encoding="utf-8") as f:
    for line in f:
        try:
            ev = json.loads(line)
        except Exception:
            continue
        if ev.get("type") == "thread.started" and ev.get("thread_id"):
            print(ev["thread_id"])
            break
PY
)"
```

### Resuming Same Thread (`codex exec resume`)

Important CLI constraints verified on `codex-cli 0.170.0`:
- `codex exec resume` does **not** accept `-C`, `-s`, or `--add-dir`. Always
  change into `<workDir>` first (`Set-Location` / `cd`).
- `codex exec resume` **does** accept `-c key=value`, `-i <image>`,
  `--skip-git-repo-check`, `--output-schema`, `--json`, `-o`.
- **Upgrading from a `-s read-only` `Discussion` turn to a writable `Execute` turn**:
  explicitly pass `-c sandbox_mode=workspace-write` (or
  `-c sandbox_mode=danger-full-access` when external toolchains/paths are
  needed) so the resumed turn is deterministically writable.

**Windows (PowerShell `pwsh`):**
```powershell
Set-Location $workDir
Get-Content -Raw -Encoding UTF8 "$runDir\prompt_round_N.md" |
  codex exec resume $threadId `
    -m $model `
    -c "model_reasoning_effort=$effortVal" `
    --json `
    -o "$runDir\last_message_round_N.md" `
    - | Tee-Object -FilePath "$runDir\events_round_N.jsonl"
```

**macOS / Linux (`bash` / `zsh`):**
```bash
set -o pipefail
(
  cd "$WORK_DIR"
  codex exec resume "$THREAD_ID" \
    -m "$MODEL" \
    -c "model_reasoning_effort=$EFFORT_VAL" \
    --json \
    -o "$RUN_DIR/last_message_round_N.md" \
    - < "$RUN_DIR/prompt_round_N.md" | tee "$RUN_DIR/events_round_N.jsonl"
)
```

*(Fallback to `--last` only if `thread_id` could not be parsed.)*

### Forking an Alternative Branch of Thought (`codex exec fork`)

Use when comparing competing design/plan options without mutating the primary
thread's conversation history:

**Windows (PowerShell `pwsh`):**
```powershell
Set-Location $workDir
Get-Content -Raw -Encoding UTF8 "$runDir\fork_prompt.md" |
  codex exec fork $threadId `
    -m $model `
    -c "model_reasoning_effort=$effortVal" `
    --json `
    -o "$runDir\last_message_fork.md" `
    - | Tee-Object -FilePath "$runDir\events_fork.jsonl"
```

**macOS / Linux (`bash` / `zsh`):**
```bash
set -o pipefail
(
  cd "$WORK_DIR"
  codex exec fork "$THREAD_ID" \
    -m "$MODEL" \
    -c "model_reasoning_effort=$EFFORT_VAL" \
    --json \
    -o "$RUN_DIR/last_message_fork.md" \
    - < "$RUN_DIR/fork_prompt.md" | tee "$RUN_DIR/events_fork.jsonl"
)
```

---

## 2. Axis 2: Workspace & Mutation Isolation Mechanics

Choose strictly by observable filesystem and mutation state—not by task topic.

### A. `Read-Only`
- **When**: `Review`, `Discussion` (standard salon without scratch scripts), or
  read-only analysis whose output is returned via `-o` / stdout with zero
  workspace edits.
- **Launch**: Pass `-s read-only` (and `--skip-git-repo-check` if outside Git).
- **Progress Check**:
  - Windows (`pwsh`): `Get-Item "$runDir\events_round_N.jsonl" | Select-Object Length, LastWriteTime`
  - macOS / Linux (`bash`/`zsh`): `ls -l "$RUN_DIR/events_round_N.jsonl"`
- **Cleanup**: None required inside workspace.

### B. `Git-Isolated`
- **When**: Mutating tracked text/files inside a Git repository.
- **Setup (Windows PowerShell `pwsh`)**:
  ```powershell
  $baseBranch = (git -C $repo rev-parse --abbrev-ref HEAD).Trim()
  $tempBranch = "codex/$slug-$(Get-Date -Format 'yyyyMMdd-HHmm')"
  # Default (Git Worktree) — keeps primary working tree clean:
  $wtDir = Join-Path $env:TEMP "codex-wt-$slug-$(Get-Date -Format 'yyyyMMdd-HHmm')"
  git -C $repo worktree add -b $tempBranch $wtDir HEAD
  $workDir = $wtDir
  ```
- **Setup (macOS / Linux `bash` / `zsh`)**:
  ```bash
  BASE_BRANCH="$(git -C "$REPO" rev-parse --abbrev-ref HEAD)"
  TEMP_BRANCH="codex/${SLUG}-$(date +%Y%m%d-%H%M)"
  # Default (Git Worktree) — keeps primary working tree clean:
  WT_DIR="${TMP_ROOT}/codex-wt-${SLUG}-$(date +%Y%m%d-%H%M)"
  git -C "$REPO" worktree add -b "$TEMP_BRANCH" "$WT_DIR" HEAD
  WORK_DIR="$WT_DIR"
  ```
- **Fallback (In-Place Branch)** — when large untracked local deps/caches
  (`.venv`, `node_modules`, datasets, build caches) are unavailable in a fresh
  worktree AND the primary working tree is clean:
  ```bash
  git -C "$REPO" checkout -b "$TEMP_BRANCH"
  WORK_DIR="$REPO"
  ```
- **`Discussion -> Execute` tip**: Run exploratory `Discussion` read-only on
  `<repo>`, then launch a fresh `Git-Isolated` worktree for `Execute` once the
  user decides. Pre-create `<wtDir>` / `<tempBranch>` before Stage 1 only when
  you specifically plan to `resume` the exact same `thread_id` into immediate
  coding inside `<wtDir>`.
- **Progress Check**:
  ```bash
  # Check events_round_N.jsonl growth (Get-Item on pwsh / ls -l on Unix), then:
  git -C "$WORK_DIR" status --short
  git -C "$WORK_DIR" diff --stat
  ```
- **Finalize & Mandatory Cleanup (after verification passes)**:
  1. Ensure no stray temp files exist and commit verified changes on
     `<tempBranch>` (skip commit if Codex already committed cleanly):
     ```bash
     git -C "$WORK_DIR" status --short
     git -C "$WORK_DIR" add -A
     git -C "$WORK_DIR" commit -m "<clear commit message>"
     ```
  2. Merge into `<baseBranch>` in `<repo>` (if in-place branch mode was used,
     `git -C "$REPO" checkout "$BASE_BRANCH"` first):
     ```bash
     git -C "$REPO" merge "$TEMP_BRANCH"
     ```
     Resolve any merge conflicts carefully and re-run objective verification on
     `<baseBranch>`.
  3. **Immediately delete temporary worktree and branch**:
     ```bash
     # If worktree mode was used:
     git -C "$REPO" worktree remove "$WT_DIR"
     # Always delete temporary branch:
     git -C "$REPO" branch -d "$TEMP_BRANCH"
     ```
  4. Verify `git -C "$REPO" status --short` and `git -C "$REPO" branch` are
     clean before reporting completion.
- **Abort Cleanup**: `git -C "$REPO" worktree remove --force "$WT_DIR"` (if
  used) and either `git -C "$REPO" branch -D "$TEMP_BRANCH"` or explicitly tell
  the user `<tempBranch>` if preserving partial work for inspection.

### C. `Output-Isolated`
- **When**: Target is outside a Git repo, OR task transforms/generates binary,
  large, document, media, or model artifacts where Git branching is unhelpful,
  OR a `Discussion` turn needs an isolated temp scratch dir to run empirical
  checks without touching repo files.
- **Setup**:
  - Keep raw input directories untouched (never overwrite originals in place).
  - Create a dedicated output directory `<outDir>` (e.g., a versioned target
    subfolder or staging dir under `$env:TEMP\codex-out-...` /
    `${TMP_ROOT}/codex-out-...`).
  - Pass `--skip-git-repo-check`. Use `--add-dir` if Codex reads from separate
    source roots while writing to `<outDir>`.
- **Progress Check**:
  - Windows (`pwsh`):
    ```powershell
    Get-Item "$runDir\events_round_N.jsonl" | Select-Object Length, LastWriteTime
    Get-ChildItem -Recurse $outDir | Select-Object FullName, Length, LastWriteTime
    ```
  - macOS / Linux (`bash` / `zsh`):
    ```bash
    ls -l "$RUN_DIR/events_round_N.jsonl"
    ls -laR "$OUT_DIR"
    ```
- **Finalize & Cleanup**:
  - Verify every expected artifact exists in `<outDir>` and passes objective
    oracles. If staged in temp, copy/move verified deliverables to their final
    destination and remove temporary staging files.
  - On abort, delete temporary staging dir or inform the user of its exact path
    if preserving partial outputs.

### D. `In-Place Controlled`
- **When**: External toolchains, locked paths, or non-Git state strictly
  require mutating existing files in place.
- **Setup**: Capture a pre-run inventory/backup (hash list, timestamp snapshot,
  or backup copy of target files) before launching, and state explicit file
  write boundaries under `Hard Invariants`.
- **Finalize / Abort**: Diff final state against pre-run inventory to confirm
  no out-of-scope mutations occurred; restore from backup on abort.

---

## 3. Axis 4: Objective Verification Oracles

Never accept a run based solely on Codex's self-reported summary. Commit to at
least one oracle below before launch and execute it independently in
Antigravity after Codex finishes (combining multiple oracles for hybrid tasks):

| Oracle Type | What It Proves | Mandatory Antigravity Check | Concrete Anchor Examples |
| :--- | :--- | :--- | :--- |
| **Executable** | Deterministic pass/fail or numeric properties hold | Independently re-run the exact verification commands/scripts in `<workDir>` and inspect raw exit codes & metrics | Compilers, linters, unit/integration tests, numerical/simulation scripts, geometry/manifold/clearance validation scripts, schema/link checkers |
| **Artifact / Diff** | Exact expected deliverables exist, match contracts, and contain no stubs or scope creep | Inspect actual files, `git diff`, manifests, or `--output-schema` JSON directly; check for TODOs, placeholders, or silent deletions | `git diff` review, generated file manifest & non-empty sizes, JSON schema validation, parameter/config table inspection |
| **Visual / Perceptual** | Spatial, graphical, physical-reference, or layout correctness | Render concrete output PNG snapshots before verification (plus rendered primary source paper figures/photos whenever reproducing or comparing against a reference); inspect them directly (or via a visual QA subagent per image-hygiene rules) **and** pass them via `codex exec -i <file.png>` during `Review` | Rendered reference paper figures vs. orthographic/section renders of 3D/CAD models, plotted figures, slide/PDF pages, UI screenshots, diagrams |
| **Traceability** | Claims, syntheses, discussions, reviews, or numbers are grounded in primary evidence | Spot-check cited source anchors directly against raw files; independently recompute critical derived figures; verify contradictions were not hidden; when auditing Codex's `Review` or `Discussion` claims, verify each cited defect/assertion against actual artifacts, surrounding context, and approved specs to catch misreads, missed upstream guards, or invented requirements | File/line/page/section/quote anchors, data row verification, formula/unit spot-checks, checking raw sources for omitted items, fact-checking claims against upstream guards/specs |

**Invalid Oracles (Forbidden)**:
- "Read `last_message_round_N.md` and trust that Codex ran the checks."
- "Skim the output and see if it looks reasonable."
- Replacing objective oracles with only a same-thread `Self-Audit` (self-audit
  catches design/product blind spots, whereas objective oracles catch
  confirmation bias and factual/mechanical errors).
- Paraphrasing Codex's `Discussion` or `Review` position without preserving its
  core verbatim arguments/findings and raw artifact path for the user.
- Accepting Codex's `Review` findings at face value without independently
  fact-checking cited anchors, separating real-input risks from synthetic
  adversarial counterexamples, and adjudicating scope/timing (`Fix Now` /
  `Re-frame / Simplify` / `Defer` / `Reject` / `Escalate`).
- Using Codex's binary `APPROVE` verdict as an unbounded blocking release gate
  across repeated full-repo fuzzing rounds instead of enforcing objective
  oracles, real-distribution checks, and the 2-round review cap.
- Auditing multi-ticket or glue-integrated work only per isolated ticket diff
  (or via `git diff <base>..HEAD` when uncommitted edits exist) without running
  a fresh read-only `Review` across `git diff <base> --`, untracked
  deliverables, glue configs, registered/frozen specs or prompts, and launch
  commands against verbatim user requirements.
- Accepting paper/reference reproductions, 3D/spatial geometries, or figure
  deliverables from scalar scores or text/code inspection alone without
  rendering output PNGs (plus rendered source figures when a paper/reference
  applies) and passing `-i` to `Review`.
