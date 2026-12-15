---
name: import-and-install
description: Convert external agent artifacts (Claude skills, hooks, subagents, commands, CLAUDE.md guidance) into Polytoken format and install them to project or global config with conflict confirmation, post-install validation, and a full inventory report. Use when porting artifacts from Claude Code or a similar harness, or when the operator asks to import/install an agent definition.
polytoken:
  tags: [polytoken, migration]
---

# import-and-install — port external agent artifacts to Polytoken

## 1. Source inventory

Enumerate before converting: Claude plugin dirs, `.claude/`, `skills/`, `commands/`, `agents/`, `hooks.json`, and CLAUDE.md guidance worth porting. List every artifact found with a one-line purpose before touching anything.

## 2. Mapping tables

### Skills

- Claude frontmatter → Polytoken `description` (one line, written for skill-selection) + `polytoken.tags`.
- Rewrite cross-references to `@skill:<name>`.
- Companion reference files stay next to the skill with plain relative links.

### Hooks

| Claude event | Polytoken event |
|---|---|
| PreToolUse | pre_tool_use |
| PostToolUse | post_tool_use |
| UserPromptSubmit | pre_user_prompt |
| Stop | stop |
| SessionStart | session_start |

Verify unfamiliar event names against the Polytoken hooks docs before installing — Polytoken rejects unknown event names at load. Pick events by firing condition, not name similarity: the docs list 15 supported events, and near-misses matter (`pre_user_prompt` fires when the user submits a prompt; `pre_model_turn` fires before every model call, including continuations). Handlers become bash strings; hook script files go to project `.polytoken/hooks/` or `~/.config/polytoken/hooks/`.

### Subagents

Install to `~/.config/polytoken/subagents/` (global) or project `subagents/`; check the frontmatter against `polytoken print schema subagent-frontmatter`.

## 3. Adaptation rules

Preserve intent; strip provider-specific instructions. The operator has previously demanded approval for substantive judgment calls: use `ask_user_question` when a conversion is non-mechanical (behavior changes, dropped features, rewritten logic). Mechanical ports (renames, path moves, frontmatter rewrites) proceed without asking.

## 4. Conflict policy

If a same-name artifact already exists, show an intent-level diff and ask replace / rename / skip. Never silently overwrite.

## 5. Install targets

| Artifact | Project scope | Global scope |
|---|---|---|
| Skills | `.polytoken/skills/` | `~/.config/polytoken/skills/` |
| Facets | `.polytoken/facets/` | `~/.config/polytoken/facets/` |
| Subagents | `subagents/` | `~/.config/polytoken/subagents/` |
| Hook scripts | `.polytoken/hooks/` | `~/.config/polytoken/hooks/` |
| Hook entries | project hooks config | `~/.config/polytoken/hooks.json` |

Support files (`references/`, `scripts/`) travel with their skill directory.

## 6. Verify

- `polytoken validate skill <each installed SKILL.md>` (and `polytoken validate facet` / `polytoken validate subagent` for those types).
- `polytoken config validate --user` after global installs; `polytoken config validate --project` after project installs.
- Parse any edited hooks.json (`python3 -m json.tool` or `jq`) before finishing.
- Remind the operator that changes load on `/daemon-reload` or a new session — installed-but-unloaded is not installed.

## 7. Inventory report

The operator's most repeated ask: list everything installed or updated — path plus one-line purpose each — including hooks.json entries added. Call out anything skipped and why.

## 8. Secrets

Never copy secrets. Keep env-var references as references and flag them: `$VAR` stays `$VAR`, and the report names the variable without any value.
