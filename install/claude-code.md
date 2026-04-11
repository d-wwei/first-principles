# Install — Claude Code

> **Recommended**: Run `./install.sh` from the repo root for automated installation with dual-mode support (@ reference + inline fallback).
> The manual steps below are for reference or troubleshooting.

## Quick install

```bash
# 1. Inject core rules into CLAUDE.md (direct content injection — works on all versions)
cat cognitive-protocol.md >> ~/.claude/CLAUDE.md
```

## What gets loaded where

| File | Destination | Purpose |
|---|---|---|
| `cognitive-protocol.md` | `~/.claude/CLAUDE.md` (appended) | Always-on core rules (~30 lines) |
| `SKILL.md` | `~/.claude/skills/first-principles/SKILL.md` | Full reference (loaded on demand) |
| `anti-patterns.md` | `~/.claude/skills/first-principles/anti-patterns.md` | Detailed anti-pattern guide |
| `examples.md` | `~/.claude/skills/first-principles/examples.md` | Before/after reference |

## Full install (with skill files)

```bash
# 1. Core rules (inject directly into CLAUDE.md)
cat cognitive-protocol.md >> ~/.claude/CLAUDE.md

# 2. Skill files
mkdir -p ~/.claude/skills/first-principles
cp SKILL.md ~/.claude/skills/first-principles/
cp anti-patterns.md ~/.claude/skills/first-principles/
cp examples.md ~/.claude/skills/first-principles/

# 3. (Core rules already injected in step 1)
```

## Verify

Ask Claude Code: "What are the first-principles cognitive rules you're following?" It should list the five sections from `cognitive-protocol.md`: audit before analyzing, decompose to verifiable atoms, rebuild don't reassemble, test for genuine reasoning, output self-check.

## Stacking with Tacit Knowledge

If Tacit Knowledge is already injected into `CLAUDE.md`, no changes needed. Both protocols load independently. Tacit Knowledge governs output quality; First Principles governs reasoning input quality. No conflicts.

## Uninstall

```bash
# Remove the First Principles section from ~/.claude/CLAUDE.md (search for "# First Principles — Cognitive Protocol" header)
rm -rf ~/.claude/skills/first-principles
```
