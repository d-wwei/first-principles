# Install — Claude Code

## Quick install

```bash
# 1. Copy cognitive protocol to Claude's config
cp cognitive-protocol.md ~/.claude/first-principles.md

# 2. Add reference in CLAUDE.md
echo '@~/.claude/first-principles.md' >> ~/.claude/CLAUDE.md
```

## What gets loaded where

| File | Destination | Purpose |
|---|---|---|
| `cognitive-protocol.md` | `~/.claude/first-principles.md` | Always-on core rules (~30 lines) |
| `SKILL.md` | `~/.claude/skills/first-principles/SKILL.md` | Full reference (loaded on demand) |
| `anti-patterns.md` | `~/.claude/skills/first-principles/anti-patterns.md` | Detailed anti-pattern guide |
| `examples.md` | `~/.claude/skills/first-principles/examples.md` | Before/after reference |

## Full install (with skill files)

```bash
# 1. Core rules
cp cognitive-protocol.md ~/.claude/first-principles.md

# 2. Skill files
mkdir -p ~/.claude/skills/first-principles
cp SKILL.md ~/.claude/skills/first-principles/
cp anti-patterns.md ~/.claude/skills/first-principles/
cp examples.md ~/.claude/skills/first-principles/

# 3. Register in CLAUDE.md
echo '@~/.claude/first-principles.md' >> ~/.claude/CLAUDE.md
```

## Verify

Ask Claude Code: "What are the first-principles cognitive rules you're following?" It should list the five sections from `cognitive-protocol.md`: audit before analyzing, decompose to verifiable atoms, rebuild don't reassemble, test for genuine reasoning, output self-check.

## Stacking with Tacit Knowledge

If `~/.claude/tacit-knowledge.md` is already referenced in `CLAUDE.md`, no changes needed. Both protocols load independently. Tacit Knowledge governs output quality; First Principles governs reasoning input quality. No conflicts.

## Uninstall

```bash
rm ~/.claude/first-principles.md
rm -rf ~/.claude/skills/first-principles
# Remove the @~/.claude/first-principles.md line from ~/.claude/CLAUDE.md
```
