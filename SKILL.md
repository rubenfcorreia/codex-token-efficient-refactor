---
name: codex-token-efficient-refactor
description: token-efficient guidance for editing python repositories with codex or chatgpt. use when asked to refactor, reorganize files, move modules, fix imports, patch path assumptions, split large scripts, debug compile/import failures, or prepare prompts for codex in a large codebase such as codex_analysis. prioritizes targeted search, minimal context loading, narrow validation, and stopping after the requested behavior passes.
---

# Codex Token Efficient Refactor

## Purpose

Use this skill to perform or prepare repository edits in a token-efficient way. Prefer mechanical, narrow changes over broad exploration. Avoid spending context on unrelated files, documentation, or global code understanding unless a concrete error requires it.

## Core Rules

- Use targeted search before opening large files.
- Prefer `rg`, `find`, `grep`, `python -m compileall`, and focused import checks.
- Do not read entire large files unless targeted inspection fails.
- Do not inspect README files, docs, notebooks, or unrelated scripts unless the user asks or an error points there.
- Do not refactor logic, rename public functions, improve style, or reorganize beyond the requested scope.
- Preserve command-line behavior, output paths, cache paths, public APIs, and user-facing filenames unless explicitly asked to change them.
- Keep validation output short. Extract actionable error lines instead of pasting full logs.
- Stop when the requested behavior compiles or passes the narrow validation. Do not continue opportunistic cleanup.

## Token-Efficient Workflow

1. Restate the narrow goal in one sentence.
2. Build a minimal edit map before patching:
   - files to move or edit
   - imports/references likely affected
   - validation command to run
3. Use targeted searches to locate references:
   - `rg "symbol_or_module" path`
   - `rg "from .* import|import .*" path`
   - `rg "__file__|Path\(|sys.path|results/|analysis/" path`
4. Inspect only the relevant lines or functions.
5. Apply the smallest patch that satisfies the task.
6. Run the narrowest useful validation.
7. Fix only validation failures caused by the change.
8. Summarize changed files, validation result, and remaining risks.

## Default Validation Commands

Use the narrowest command that covers the changed area:

```bash
python -m compileall analysis/main_pipeline
```

For smaller edits, compile only the edited package or file:

```bash
python -m py_compile path/to/edited_file.py
python -m compileall path/to/changed_folder
```

For import smoke tests, keep them explicit and short:

```bash
python - <<'PY'
import analysis.main_pipeline.some_module
print('import ok')
PY
```

Avoid full test suites unless the user requests them or narrow validation is insufficient.

## Repo-Specific Guidance for codex_analysis

When working in `codex_analysis`:

- Treat `analysis/main_pipeline` as the main high-risk area.
- Preserve existing `results/main_pipeline` behavior unless the user requests a path change.
- Be especially careful with scripts that are both importable modules and CLI entry points.
- Avoid repeatedly reading `sleep_dendrite_spine_pipeline.py`; use `rg` to find specific symbols, imports, path constants, and entry points.
- Do not broadly modify all analysis families unless the user explicitly says the change should apply across all families.
- When reorganizing files into subfolders, first create a move map and then update imports mechanically.
- After moving files, search for old module names, old file paths, and direct script invocations.

Useful targeted searches:

```bash
rg "sleep_dendrite_spine_pipeline|main_pipeline" analysis
rg "from .*sleep_dendrite|import .*sleep_dendrite" analysis/main_pipeline
rg "__file__|Path\(|sys.path|results/main_pipeline" analysis/main_pipeline
rg "poster|demo|analysis_famil" analysis/main_pipeline
```

## Prompt Template for Codex

Use or adapt this prompt when asking Codex to edit a repository:

```text
Be token-efficient and make the smallest safe patch.

Goal: <specific goal>

Rules:
- Use rg/find before opening large files.
- Do not read entire large files unless targeted inspection fails.
- Do not inspect README/docs/notebooks unless a concrete error requires it.
- Do not refactor logic or improve style.
- Preserve CLI behavior and existing output/cache paths unless explicitly requested.
- First produce a minimal edit map.
- Patch only files needed for the goal.
- Validate with the narrowest useful compile/import check.
- Fix only errors caused by this change.
- Stop after validation passes and summarize changed files plus remaining risks.
```

For file moves or refactors, add:

```text
Workflow:
1. Build a move map using ls/find/rg only.
2. Move files.
3. Use rg to find broken imports/references.
4. Patch only those references.
5. Run python -m compileall <changed folder>.
6. Fix only compile/import errors.
7. Stop.
```

## Anti-Patterns to Avoid

- Reading large files from top to bottom before knowing the target symbols.
- Opening several README files to decide layout when the user already gave the desired layout.
- Running broad commands whose output floods the conversation.
- Making multiple unrelated improvements while fixing one requested issue.
- Rechecking the same large file after each small edit instead of using targeted search.
- Treating a mechanical import/path fix as a full architecture review.
