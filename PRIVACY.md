# Privacy Policy

*With Love, Math plugin, version 1.0.0. Last updated 22 December 2026.*

**The plugin collects no data.** It has no server, account, analytics, telemetry, or cookies, and nothing in it sends information to the maintainer.

## What touches your data

| Part | What it sees | What it does with it | Stored or sent by the plugin |
| --- | --- | --- | --- |
| Skills, commands, and subagents | What you ask, plus whatever your agent reads to answer | Nothing itself: these are written instructions your agent follows | No |
| Session-start hook ([`welcome.sh`](com.anthropic.claude/scripts/welcome.sh)) | Nothing | Prints a fixed greeting | No |
| Edit hook ([`design-reminder.sh`](com.anthropic.claude/scripts/design-reminder.sh)) | The details your agent passes with each pending file write or edit: the file's path, the new content, and session details such as the working folder | Checks that text on your machine for `.design.md`, prints a reminder if found, then exits | No |

The two hooks run only in agents that load the plugin's Claude Code components. They are short shell scripts you can read in full at the links above.

## What the plugin does not control

- **Your agent and its model provider.** Your agent (Claude Code, Codex, Cursor, Copilot, or another) handles your prompts, files, and the plugin's instructions, and usually sends them to a model provider. It may also keep transcripts or use other tools you have given it. Its provider's privacy policy and your settings apply, because the plugin cannot see or change that handling.
- **GitHub.** Visiting, cloning, or installing from the repository is covered by [GitHub's privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). GitHub shows the maintainer aggregate traffic figures, such as view and clone counts. Issues and pull requests are public, along with the username you post them under.
- **README badges.** The badge images come from [shields.io](https://shields.io). Opening the README in a viewer that loads remote images may send that service, or a proxy such as GitHub's, an ordinary image request. Running the plugin does not load them.

## Access and deletion

The maintainer holds no plugin data about you, so there is none to access, correct, or delete. For transcripts and prompts, go to your agent's provider. You can edit or close what you post on GitHub through GitHub itself.

## Changes

If a future version collects or sends data, this policy must be updated in the same release, so that the two never disagree. Past versions stay in the repository's [commit history](https://github.com/AlastairZeved/With-Love-Math/commits/main/PRIVACY.md).

## Questions

[Open an issue](https://github.com/AlastairZeved/With-Love-Math/issues). Issues are public, so leave out anything private.
