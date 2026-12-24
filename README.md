# With Love, Math

## Purpose

Maintain intention when designing with an agent.

With Love, Math is a framework for not losing the feeling or the reason mid-build. Put simply, it's a framework for maintaining intention when designing with an agent. If you're looking for something to vibe code harder, look elsewhere.

- R1 · Recursive Grounding traces every choice back to where it started
- R2 · Emotion as Invariant names the feeling before you begin and holds it steady through every change.

## Mechanism

Four principles (R1 Recursive Grounding — every choice traces to its origin; R2 Emotion as Invariant — a named feeling survives every iteration; R3 Distinction Within Unity; R4 Scale the Invariance), one loop (WHY → WHO → FEEL → EVOKE), one ten-position map ending at Find the Math (name the pattern/ratio/symmetry under the decision; if none exists, that absence is a finding), and one invariant: WONDER.

Output is a fixed template: DECISION / GOAL / LOOP / PRINCIPLES … [Pass|Weak|Fail] … / VERDICT: Aligned | Needs Revision — and on Needs Revision, the single first move.

## Architecture

Five commands (`/decide`, `/diagnose`, `/map`, `/teach`, `/lexicon`); seven skills; three subagents (`gregorian-decision` full run, `invariant-checker` fast scalpel → Preserved/Lost, `ten-position-mapper` cartography) with `disallowedTools: Write, Edit` — they evaluate, they don't modify. Each subagent is mirrored as a portable skill so hosts without subagents still run the specialists. Two non-blocking hooks: a session greeting and a `PreToolUse` reminder on `*.design.md`.

## AI-agent value-add

It's a discipline, and it's packaged so any agent can run it without tooling. The value is forcing function: an agent given a project will cheerfully drift; `/diagnose` audits an existing work item against R1–R4 and returns a prescription; the "single first move" output is designed to be actionable, not diagnostic-only. The aligned/needs-revision verdict grammar is the same pattern as the Docket's PASS/FAIL — this author consistently makes the model commit to a binary and name the failing criterion.

## Install

Per-agent instructions

Seven install routes, one repository: Claude Code, Hermes Agent, Codex, Cursor, GitHub Copilot, Pi Agent, and any SKILL.md agent.

| Agent | Route |
| --- | --- |
| Claude Code | `claude --plugin-dir ./With-Love-Math` |
| Hermes Agent | `hermes plugins install … --no-enable` |
| Codex | CLI plugin browser or ChatGPT desktop app |
| Cursor | Customize page or `~/.cursor/plugins/local` |
| GitHub Copilot | `copilot plugin install` or VS Code "Install Plugin From Source" |
| Pi Agent | clone into `~/.pi/agent/skills/` |
| Any other SKILL.md-compatible agent | copy a skill folder |

<a name="claude-code" id="claude-code"></a>
<details>
<summary><strong>Claude Code</strong> · <code>claude --plugin-dir ./With-Love-Math</code></summary>

Requires [Claude Code](https://code.claude.com/docs).

```bash
git clone https://github.com/AlastairZeved/With-Love-Math.git
claude --plugin-dir ./With-Love-Math
```

The `--plugin-dir` flag loads the plugin straight from the folder you cloned above and skips the marketplace route entirely. A marketplace, in Claude Code, is only a catalog file listing what is on offer; this repository ships no such file, so `/plugin marketplace add AlastairZeved/With-Love-Math` has nothing to read and will not work. `--plugin-dir` is the documented direct-load path.

The five commands, three subagents, and both hooks live under the [`com.anthropic.claude/`](com.anthropic.claude) client namespace — the folder named for Claude Code — declared in [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json). (Hooks are small scripts the client runs on its own at set moments — the start of a session, the moment a file is saved.) `claude plugin validate .` passes on this repository as shipped.

To install permanently, copy the plugin into your personal skills directory — the folder Claude Code scans on startup for anything it can load:

```bash
cp -r ./With-Love-Math ~/.claude/skills/with-love-math
```

Claude Code auto-discovers plugins in `~/.claude/skills/` that carry a `.claude-plugin/plugin.json` manifest, so it loads on the next session as `with-love-math@skills-dir`. Manage it afterward with `claude plugin disable with-love-math@skills-dir`, `claude plugin enable with-love-math@skills-dir`, or `rm -rf ~/.claude/skills/with-love-math` to uninstall.

</details>

<a name="hermes-agent" id="hermes-agent"></a>
<details>
<summary><strong>Hermes Agent</strong> · <code>hermes plugins install … --no-enable</code></summary>

```bash
hermes plugins install AlastairZeved/With-Love-Math --no-enable
hermes plugins enable with-love-math
hermes gateway restart
```

An Agent Plugins package arrives switched off — enable it explicitly, then restart the gateway (the background service that runs your agent) so the skills are picked up. The four portable skills are discovered from the root manifest; `hermes plugins validate <repo-dir>` and `hermes plugins show with-love-math` check the install, and `hermes plugins remove with-love-math` takes it out again.

</details>

<a name="codex" id="codex"></a>
<details>
<summary><strong>Codex</strong> · CLI plugin browser or ChatGPT desktop app</summary>

Requires [Codex](https://developers.openai.com/codex). Codex reads the portable root [`plugin.json`](plugin.json) — the file that both declares the standard it follows and carries a small block of OpenAI-specific extras under `extensions["com.openai"]` (display name "With Love, Math", category "decision-making").

OpenAI documents the `.codex-plugin/plugin.json` manifest as a backwards-compatible alternative for packages already built on that older layout.

In **Codex CLI**, open the plugin browser and install from a configured marketplace:

```text
/plugins
```

To make the plugin installable from this repository, add the repo as a marketplace source:

```bash
codex plugin marketplace add AlastairZeved/With-Love-Math
```

For **local testing**, OpenAI's packaging documentation routes local plugins through a marketplace file — a small catalog of what is on offer, the same idea as Claude Code's marketplace above — either a repo-scoped `.agents/plugins/marketplace.json` (with the plugin folder under `$REPO_ROOT/plugins/`) or a personal one at `~/.agents/plugins/marketplace.json`.

Install from the marketplace in the CLI browser or the ChatGPT desktop app and start a new session. Bundled skills become available in the new session. The `.codex-plugin/plugin.json` fallback ships for environments still expecting the old layout.

The three subagents stay in the Claude namespace — Codex describes its own subagents in TOML files, a different text format, and this repository ships none.

</details>

<a name="cursor" id="cursor"></a>
<details>
<summary><strong>Cursor</strong> · Customize page or <code>~/.cursor/plugins/local</code></summary>

Requires [Cursor](https://cursor.com/docs/plugins). Cursor supports the Agent Plugins open standard: a package with a root `plugin.json` loads in Cursor without changes.

Cursor-specific components keep working through the [`.cursor-plugin/plugin.json`](.cursor-plugin/plugin.json) manifest, which points at the portable `skills/` directory and at the Claude-namespace `commands/` and `agents/`.

Install from a marketplace: open **Customize** in the sidebar, find the plugin, and select **Install** — choosing whether it applies to this one project or to everything you open.

Develop locally without a marketplace:

```bash
ln -s /path/to/With-Love-Math ~/.cursor/plugins/local/With-Love-Math
```

then restart Cursor (or run **Developer: Reload Window**) and confirm the skills and components under **Customize**. Cursor discovers plugins in that folder when local plugin imports are allowed (on Teams and Enterprise, an admin setting controls this).

</details>

<a name="github-copilot" id="github-copilot"></a>
<details>
<summary><strong>GitHub Copilot</strong> · <code>copilot plugin install</code> or VS Code "Install Plugin From Source"</summary>

Requires Copilot in VS Code, the Copilot CLI, or the app. Copilot supports Agent Plugins 1.0.0: it reads the portable `skills/` directory and the root `plugin.json`.

Copilot-specific components come from the [`com.github.copilot/`](com.github.copilot) client namespace — the three specialists as `.agent.md` custom agents (the file format VS Code uses for one) and the five command procedures as command wrappers — so Copilot users get the full plugin, not only the portable skills.

From the Copilot CLI, installing straight from the repository is a documented path:

```bash
copilot plugin install AlastairZeved/With-Love-Math
```

The `install` command accepts the `OWNER/REPO` shorthand you already see in GitHub URLs, a Git URL, or a local directory. From **VS Code**, run **Chat: Install Plugin From Source** from the Command Palette (or **Install Plugin from Source** on the Plugins page of the Agent Customizations editor) and enter the repository URL:

```text
https://github.com/AlastairZeved/With-Love-Math
```

Support for agent plugins can be toggled with the `chat.plugins.enabled` VS Code setting. Skills appear in the **Configure Skills** menu; the specialist agents appear alongside custom agents.

</details>

<a name="pi-agent" id="pi-agent"></a>
<details>
<summary><strong>Pi Agent</strong> · clone into <code>~/.pi/agent/skills/</code></summary>

Pi finds skills by scanning its config directory for any folder that holds a `SKILL.md` — the single markdown file, sitting at the top of a folder, that makes that folder a skill. Clone the repository into Pi's global skills directory and the four portable skills are found automatically; no manifest needed.

```bash
git clone https://github.com/AlastairZeved/With-Love-Math.git ~/.pi/agent/skills/with-love-math
```

(Project-scoped alternative: clone into `.pi/skills/` in a trusted project.)

</details>

<a name="any-skillmd-agent" id="any-skillmd-agent"></a>
<details>
<summary><strong>Any other SKILL.md-compatible agent</strong> · copy a skill folder</summary>

Copy any folder under `skills/` into the agent's skills directory. Each skill is a self-contained `SKILL.md` with a small header at the top — a name and a description, between two `---` lines — and nothing else is required.

```bash
git clone https://github.com/AlastairZeved/With-Love-Math.git
mkdir -p ~/.your-agent/skills
cp -r With-Love-Math/skills/* ~/.your-agent/skills/
```

</details>

## The Framework

| Principle | Question | What it enforces |
| --- | --- | --- |
| R1 · Recursive Grounding | "Why am I doing this?" | Every decision traces back to its origin. |
| R2 · Emotion as Invariant | "What feeling must I preserve?" | A chosen feeling survives every iteration unchanged. |
| R3 · Distinction Within Unity | "How do these parts make one whole?" | Parts stay individually legible while cohering — "distinct colors, one shape." |
| R4 · Scale the Invariance | "Does this work at every size?" | Integrity holds from 2-inch icon to 10-foot mural. |

## The Decision Loop

WHY, WHO, FEEL, EVOKE, returning forever.

- WHY — the reason this exists
- WHO — who it is for, who receives it
- FEEL — the feeling that must be preserved
- EVOKE — how you produce that feeling in the person who receives it

## Commands

Five flat command files in [com.anthropic.claude/commands/](com.anthropic.claude/commands) — `decide.md`, `diagnose.md`, `map.md`, `teach.md`, `lexicon.md`. Copilot users get the same five doors as command wrappers under [com.github.copilot/commands/](com.github.copilot/commands).

## Skills

Seven skills in [skills/](skills), each a `SKILL.md`:

| Skill | Carries |
| --- | --- |
| decision-engine | Principles, loop, and the structured output format (backs /decide) |
| diagnostic | The audit process: where an existing work loses the invariant (backs /diagnose) |
| tutor | The canon plus a teaching structure and level-adaptation rules (backs /teach) |
| lexicon | The canon plus the full glossary (backs /lexicon) |
| gregorian-decision | Mirror of the Claude Code subagent, runnable in any host |
| invariant-checker | Mirror of the Claude Code subagent, runnable in any host |
| ten-position-mapper | Mirror of the Claude Code subagent, runnable in any host |

The last three mirror the subagents below so hosts without a subagent mechanism (Hermes' portable plugin loader, generic agents that copy skills/*) can still run the specialists — as a delegated subagent where delegation exists, in-session otherwise.

## Subagents

Three subagents in [com.anthropic.claude/agents/](com.anthropic.claude/agents), all with `disallowedTools: Write, Edit` — they evaluate, they do not modify.

| Agent | Job | Effort | Turns |
| --- | --- | --- | --- |
| gregorian-decision | The full framework run → structured verdict | medium | 15 |
| invariant-checker | The fast narrow pass → Preserved / Lost | low | 8 |
| ten-position-mapper | Structural cartography → map plus gaps | medium | 12 |

## Hooks

Two hooks in [com.anthropic.claude/hooks/hooks.json](com.anthropic.claude/hooks/hooks.json), both non-blocking:

- `SessionStart` runs [com.anthropic.claude/scripts/welcome.sh](com.anthropic.claude/scripts/welcome.sh), which greets you and lists the commands.
- `PreToolUse` on `Write|Edit` runs [com.anthropic.claude/scripts/design-reminder.sh](com.anthropic.claude/scripts/design-reminder.sh), which fires only when the file being touched matches `*.design.md` and reminds you to check the invariant (R2) and scale (R4). It exits 0 — it reminds, it does not gate.

The hook commands reference `${CLAUDE_PLUGIN_ROOT}` — the plugin root — so the scripts resolve through the namespace path (`com.anthropic.claude/scripts/`) and nothing escapes the plugin directory.

Hooks are Claude-namespace components; agents without a hook mechanism simply run without them.

## License

[MIT](LICENSE) © AlastairZeved

The plugin collects no data. See the [Privacy Policy](PRIVACY.md).
