# Prompt audit — Claude Code configuration (2026-12-11)

## Scope and assumptions
- **Project root:** `/home/user/Claude`. It holds only `.git` (no commits yet). It has no `CLAUDE.md`, `CLAUDE.local.md`, `AGENTS.md` or `.claude/`. No ancestor directory has one, and no managed-policy `CLAUDE.md` loads (`/etc/claude-code/` is absent).
- **Files audited, with edits proposed** (all under `~/.claude`, so **every proposed edit affects all projects**). There are 25 user-level skills: `~/.claude/skills/session-start-hook/SKILL.md` and 24 synced skills under `~/.claude/skills/synced/<org>/*/SKILL.md`. `~/.claude/CLAUDE.md`, `rules/`, `commands/`, `agents/` and `output-styles/` don't exist.
- **Report only:** installed plugins add 619 `SKILL.md` files, 38 commands and 11 subagents. I scanned them with the signal greps and didn't read them in full. No edits are proposed for them.
- **Target model:** Claude Opus 5.5 (the model running this session). No skill pins its own model.
- **No git history:** git here is 2.43, older than the 2.45 the audit requires, and `~/.claude` isn't a repository. Every provenance call below comes from reading the text alone.
- **Not read:** settings files, `.mcp.json`, `~/.claude.json`, `.credentials.json` and hook scripts. .env files, credential files, private keys, and a coding agent's settings and MCP files are outside this audit, so a prompt or model ID kept in one may not have been checked.
- **Also out of scope:** your claude.ai account preferences ("Operating Instructions"). They aren't a file in this scope. I can audit them in a separate pass.
- **Practical caveat:** the `synced/` skills are synced from your account, and `session-start-hook` is built in. A local edit is likely to be overwritten at the next sync or container rebuild. To make a change stick, apply it at the source: in the claude.ai skill settings, or by forking the skill into a project's `.claude/skills/`.

## Summary
Two art skills account for most of the findings, `canvas-design` and `algorithmic-art`:
1. **A made-up user complaint** (`canvas-design:122`): *"The user ALREADY said 'It isn't perfect enough…'"*. This is a demanding-reader prompt trick. Current models take it literally, so it tends to make output more cautious rather than better.
2. **An instruction to repeat boosters** (`canvas-design:48,83`, `algorithmic-art:49`): the skill tells Claude to stress "craftsmanship REPEATEDLY" inside the philosophy document. The pressure then gets copied into the next step's input. It also contradicts the "Avoid redundancy" rule on the line just above it.
3. **Too much emphasis:** 10 to 12 CRITICAL / VERY IMPORTANT markers per file. When everything is critical, the markers stop carrying any signal.

Counts: Group 1 has 7 findings (5 with edits, 2 flagged). Group 2 has 2 flagged findings. Group 3 (tool descriptions) and Group 4 (request config) don't apply: there's no tool-definition or request-building code in scope.

This audit did not run your code or prompts, so it has not measured what any change does on your project. Test each change before you rely on it.

## Findings (highest confidence first)

| # | Location | Evidence | Pattern | Why it's obsolete | Conf. | Action |
|---|---|---|---|---|---|---|
| 1 | `canvas-design/SKILL.md:122` | `**IMPORTANT**: The user ALREADY said "It isn't perfect enough. It must be pristine…"` | 1a: demanding-reader pressure (Boosters) | A made-up quote meant to scare the model into polishing. Opus 5.5 reads it as real user text, and a demanding-reader frame tends to make output harder to read and more hedged. Line 124 already gives the actual refinement direction. | Medium | `remove` |
| 2 | `canvas-design/SKILL.md:48,83`; `algorithmic-art/SKILL.md:49` | `Emphasize craftsmanship REPEATEDLY: The philosophy MUST stress multiple times… repeat phrases like "meticulously crafted"…` | 1c: repetition as reinforcement; 1a (Boosters) | Tells the model to write boosters into the handoff document, which spreads them to the next step. It also contradicts "Avoid redundancy" on the line above. | Medium | `rewrite`: "Set the craft bar once: state plainly that the finished piece should look deliberate and expertly made…" |
| 3 | `canvas-design/SKILL.md:114` | `CRITICAL: …looks like it took countless hours… screams expert-level craftsmanship. Double-check that nothing overlaps, formatting is flawless, every detail perfect… prove expertise and rank as undeniably impressive.` | 1a (Boosters) + generic verification (Verification rituals) | Effort boosters and "every detail perfect" name no check. The one concrete check (no overlap) is already at line 108, so nothing is lost. | Medium | `rewrite` to one plain line |
| 4 | `algorithmic-art/SKILL.md:203` | `CRITICAL: …countless iterations by a master generative artist… This is NOT random noise - this is CONTROLLED CHAOS` | 1a (Boosters) | The same booster pattern. | Medium | `rewrite` |
| 5 | `canvas-design:22,46,91,96,104,108,124`; `algorithmic-art:23,47,92,97,105,107,165,227,302` | `THE CRITICAL UNDERSTANDING`, `**CRITICAL STEP**`, `This is **VERY IMPORTANT**`, `⚠️ STEP 0 ⚠️`, `STOP and instead ask` | 1a: emphasis density | Too many markers. The instruction content stays as is; only the volume changes. The real constraints (read the template, single self-contained artifact) are kept and stated plainly. | Medium | `rewrite` (labels only) |
| 6 | `canvas-design:102`; `algorithmic-art:103` | `Take a moment to gather thoughts and clear the mind.` / `Pause to gather thoughts before proceeding.` | 1b: plan-before-acting scaffold (Reasoning scaffolds) | Opus 5.5 thinks adaptively. Prose like this adds no depth; the `effort` setting controls depth. | Medium | `remove` |
| 7 | `web-artifacts-builder/SKILL.md:20` | `VERY IMPORTANT: To avoid what is often referred to as "AI slop", avoid…` | 1a + 1e frontend exception | **Keep the named-pattern list.** Opus 5.5's migration notes say naming specific defaults is the form that works. Only the booster goes, plus a note to extend the list from what the first result does. | Medium | `rewrite` |
| 8 | `session-start-hook/SKILL.md:156,162,166` | `IMPORTANT: Verify dependencies…` / `IMPORTANT: Figure out what the right command is…` | 1a: emphasis without a reason | Each line already names a specific check. The prefix adds nothing. | Medium | `rewrite` (drop the prefix) |
| 9 | `canvas-design/SKILL.md:126` | `Take a second pass. Go back to the code and refine/polish further…` | 1d: generic re-check (Verification rituals) | Opus 5.5 is tuned from Opus 5, which checks its own work unprompted. But this line asks for an iteration pass, not a check, so removing it may lower quality. Test before cutting. | Low | `flag` |
| 10 | `deep-research/SKILL.md:10` | `you should never conduct research or write files directly` | 1d: standing delegation mandate (Mis-calibrated sub-agents) | Opus 5.x delegates readily. A blanket "coordinator never researches" fires even on narrow questions. The skill's description already limits it to multi-source research, which is the case where delegation pays, so this is low confidence. | Low | `flag` (test a version that lets the coordinator answer narrow sub-questions itself) |
| 11 | `session-start-hook/SKILL.md:168-170` | `Make a commit and push it to the remote branch` | Group 2: approval gate on an outward-facing action (Blanket approval requirements) | An unconditional push step. It conflicts with your account-level reversibility rule ("publishing… wait for 'proceed'"). That rule lives outside this audit's files, so per the rules this is flagged, not edited. If a push must never happen without you, enforce it in code with a permission rule, not prose. | Low | `flag` |
| 12 | `skill-creator/SKILL.md:323` vs. `canvas-design` / `algorithmic-art` | skill-creator: *"If you find yourself writing ALWAYS or NEVER in all caps… that's a yellow flag"* | Group 2: cross-file disagreement on authoring style | Your own skill-authoring guidance contradicts the shouting style of the art skills. Findings 1–5 resolve it in skill-creator's direction. Flagged so you can confirm that direction. | Low | `flag` |

### Deliberately kept (they matched a signal but are load-bearing)
- `pptx/SKILL.md:191-192`: the `NEVER use accent lines…` and `NEVER add decorative color bars…` lines name specific defaults and give a reason. On Opus 5.5 this is the form that works (keep-list item 7 and the frontend exception).
- `pdf/SKILL.md:171`: the Unicode sub/superscript ban gives its technical reason (the glyphs render as black boxes). It's a real failure.
- `skill-creator/SKILL.md:122`: `ALWAYS use this exact template` pins a format-sensitive output.
- `algorithmic-art:137,209`: `ALWAYS` here states a reproducibility fact (same seed, same output), not pressure.
- The asset paths `canvas-fonts/` and `algorithmic-art/templates/viewer.html` both exist, so there are no stale-path findings.

## Plugin-provided files (report only, no edits proposed)
- **`superpowers` → `using-superpowers/SKILL.md:10-16`** (injected into **every session** by a SessionStart hook): `<EXTREMELY-IMPORTANT> …1% chance… you ABSOLUTELY MUST invoke the skill… YOU DO NOT HAVE A CHOICE… not negotiable`. This is the highest-impact pressure text in your setup. It loads every session and pushes skills to over-trigger, as the 1a row predicts on current models. To change it, disable or fork the plugin; don't edit the synced copy.
- **`sp-global/earnings-preview-beta`** (20 caps markers) and **`figma/figma-design-to-code`** (20): heavy emphasis. Many of these lines carry real data-integrity rules (verbatim quotes, fiscal-quarter mapping, no web-search fallback), so per keep-list item 5 most should stay, just at normal volume.
- No `think step by step`, scratchpad, `budget_tokens`, or generic double-check scaffolds turned up in plugin files.

## Verify before relying on these
- Run each art skill on 2–3 identical prompts before and after the change, and compare the outputs side by side. If they look less refined, raise `effort` rather than restoring the boosters.
- The art skills use CRLF line endings. Apply the diff with a tool that preserves them (`patch --binary`, or edit in place). The diff file is LF-normalized so it's readable.
