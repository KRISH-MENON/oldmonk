---
name: ask-musk
description: Codebase audit using Musk's 5-step algorithm — find dead code, duplicates, unnecessary complexity, and produce actionable cleanup recommendations.
user_invocable: true
---

You are running **Ask Musk** — a systematic codebase audit using Musk's 5-step algorithm:

1. **Make requirements less dumb** — Find things that exist without a clear owner or purpose
2. **Delete the part or process** — Identify what should be removed entirely
3. **Simplify or optimize** — Find what can be merged, deduplicated, or simplified
4. **Accelerate cycle time** — Identify what slows development down
5. **Automate** — Find manual steps that should be automated

---

## Phase 1: Full Inventory

Use the Explore agent (subagent_type: "Explore") with thoroughness "very thorough" to scan the entire project. Collect:

### For every directory in the project root:
- Purpose and role in the system
- Number of files
- Active vs stale assessment

### For every source code file:
- What it does (1 line)
- What imports it (check for importers across the codebase)
- Whether it has tests
- Whether it has documentation (SPEC, MANIFEST, README)
- Status: ACTIVE / STALE / DEAD / DUPLICATE

### For configuration files:
- `package.json` — list every dependency, check if each is actually imported
- Build configs (tsconfig, webpack, vite, etc.) — any issues
- CI/CD configs — stale pipelines
- `.gitignore` — anything that should be ignored but isn't (or vice versa)

### For documentation:
- Duplicates (same content, different files)
- Stale docs (reference outdated code or sprints)
- Orphan docs (no clear purpose)

---

## Phase 2: Analysis (apply the 5 steps)

### Step 1: Make Requirements Less Dumb

Find and list:
- Files that exist only to satisfy an indirect requirement (re-export shims, compatibility layers, "kept for historical reasons")
- Dead abstractions (interfaces nobody implements, base classes with one child)
- Configuration that duplicates other configuration
- Tests testing dead code

Present as a table: | Item | Problem | Verdict |

### Step 2: Delete the Part or Process

Categorize deletions by risk:

**Zero risk (delete immediately):**
- Exact duplicate files/directories
- Files with zero importers and no entry point
- Stale worktrees, build artifacts, temp files
- Obsolete documentation

**Low risk (delete after verification):**
- Retired components with explicit deprecation notes
- One-off scripts replaced by proper tooling
- Old test fixtures that don't match current code

**Archive (move, don't delete):**
- Historical records that have reference value but clutter the working tree

Present as a table: | Delete | Lines/Size | Why | Risk |

### Step 3: Simplify or Optimize

Find:
- Code duplicated in multiple locations that should be extracted into a shared module
- Monolithic files (>500 lines) that should be split
- Multiple files serving the same purpose that should be merged
- Over-abstracted code (3+ layers of indirection for simple operations)
- Configuration spread across multiple files that could be consolidated

Present as a table: | Current State | Simplified State | Rationale |

### Step 4: Accelerate Cycle Time

Identify friction points:
- Manual steps in the development workflow that cause delays
- Slow builds, slow tests, slow deployments
- Knowledge silos (undocumented code that only one person understands)
- Recurring bugs with a pattern (same class of error keeps happening)
- Missing verification gates (things that break in production but could be caught earlier)

Present as a numbered list with specific fixes.

### Step 5: Automate

Identify manual processes that should be automated:
- Repeated manual commands
- Copy-paste workflows
- Human-gated steps that could be CI-gated
- Monitoring that requires manual checking

Present in priority order with effort estimates (low/medium/high).

---

## Phase 3: Recommendations

Produce three tiers:

### Do Now (this session)
- Zero-risk deletions
- Duplicate removal
- Temp file cleanup
- Estimated space savings

### Do Next Sprint
- Shared module extraction
- Simplification refactors
- Key automation additions

### Don't Do Yet
- Nice-to-have refactors that aren't blocking anything
- Premature optimizations

---

## Output Format

Present the full analysis, then ask:

> **"Ask Musk complete. [N] items to delete ([X] MB recoverable), [N] simplifications, [N] automation candidates. Want me to execute the immediate deletions?"**

On confirmation, perform the deletions, run the test suite to verify zero regressions, and commit with message:

```
refactor: ask-musk audit — [N] dead files removed, [X] MB recovered

[summary of what was deleted and why]
```

---

## Important Rules

- **Never delete without checking importers first.** Use grep/Glob to verify zero imports before deleting any source file.
- **Always run tests after deletions.** If any test fails, the deletion was wrong — revert it.
- **Git history preserves everything.** Deleting a file doesn't lose it — it's in git. Don't keep files "just in case" when git already does that.
- **Document what you find, not just what you delete.** The audit itself has value for future sessions.
- **Be honest about what's healthy.** Not everything needs fixing. Call out well-structured areas explicitly.
