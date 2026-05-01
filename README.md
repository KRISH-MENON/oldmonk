# oldmonk

Reusable [Claude Code](https://claude.ai/claude-code) skills for codebase auditing and engineering productivity.

## Skills

### `/ask-musk` — Codebase Audit

A systematic codebase audit using Musk's 5-step algorithm:

1. **Make requirements less dumb** — Find things that exist without a clear owner or purpose
2. **Delete the part or process** — Identify what should be removed entirely
3. **Simplify or optimize** — Find what can be merged, deduplicated, or simplified
4. **Accelerate cycle time** — Identify what slows development down
5. **Automate** — Find manual steps that should be automated

The skill performs a full inventory of your project, applies all 5 steps, and produces actionable recommendations in three tiers: do now, do next sprint, don't do yet.

## Installation

Copy any `.md` skill file to your Claude Code skills directory:

```bash
# Global (available in all projects)
cp ask-musk.md ~/.claude/skills/

# Project-specific (available only in one project)
cp ask-musk.md .claude/skills/
```

## Usage

In Claude Code, invoke with:

```
/ask-musk
```

The skill will scan your entire codebase, identify dead code, duplicates, unnecessary complexity, and present a prioritised cleanup plan. It asks for confirmation before deleting anything.

## License

MIT
