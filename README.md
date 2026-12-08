# Unoff on Claude Code

A [Claude Code](https://code.claude.com/) plugin for building, debugging, and extending **Figma** and **Penpot** plugins on the unoff stack — Preact UI, Canvas bridge, `@unoff/ui`, Nanostores, Tolgee, Supabase, and the dual Vite build.

It ships the [unoff skill library](https://github.com/yelbolt/unoff-skills) plus five layer-specialized agents that plan, implement, and gate changes across the architecture.

## Install

From inside Claude Code, add the [yelbolt marketplace](https://github.com/yelbolt/claude-marketplace) once, then install the plugin:

```bash
/plugin marketplace add yelbolt/claude-marketplace
/plugin install unoff@yelbolt
```

The marketplace is shared with the other yelbolt plugins, so `/plugin marketplace add` is only needed the first time. To pick up a new release later:

```bash
/plugin marketplace update yelbolt
```

## Agents

| Agent                        | Owns                                                                                                 |
| ---------------------------- | ---------------------------------------------------------------------------------------------------- |
| `unoff-plugin-architect`     | **Entry point.** Resolves the target platform, decomposes work by layer, sequences it, delegates, assembles |
| `unoff-canvas-bridge`        | `src/index.ts`, `src/canvas/`, `src/bridges/` — Canvas APIs, storage, document generation, UI↔Canvas messaging |
| `unoff-ui`                   | `src/app/` — Preact components, `@unoff/ui`, Nanostores, theming, Tolgee i18n, a11y, types            |
| `unoff-platform-services`    | `global.config.ts`, Vite build, feature flags, credits, Supabase/Sentry/Mixpanel, payments, design implementation |
| `unoff-conformance-reviewer` | Quality gate — stack conventions, message-contract completeness, Figma/Penpot parity, build integrity |

The architect always finishes by handing the diff to the reviewer.

To run a whole session as the architect, start Claude Code with:

```bash
claude --agent unoff:unoff-plugin-architect
```

Or set `"agent": "unoff:unoff-plugin-architect"` in your own `.claude/settings.json`. Otherwise Claude Code delegates to the agents on its own when a task matches their description.

## Skills

| Skill                 | Description                                                                                          | Source                                                                |
| --------------------- | ---------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `unoff-create-plugin` | Master index for the unoff plugin skill library — Canvas, Bridge, UI, Config, and Externals layers   | [yelbolt/unoff-skills](https://github.com/yelbolt/unoff-skills)          |

Skills are sourced from [skills.sh](https://skills.sh) and vendored into `skills/`, with provenance tracked in `skills-lock.json`. Installing the plugin is enough — you do not need to add them separately.

### Using the skills without the plugin

The same library can be pulled into an unoff plugin project on its own, for a different agent or a pinned copy in the repo:

- **`@unoff/cli`** — its `add skills` command tracks the library as a git submodule you update with `git submodule update --remote`. Best when you want the version pinned in your project's history.
- **[skills.sh](https://skills.sh)** — add the `yelbolt/unoff-skills` source with the skills CLI, following the install instructions on skills.sh. It copies the files into every detected agent directory (`.claude/`, `.cursor/`, …). Best for quick, agent-agnostic use.

## Development

```bash
git clone https://github.com/yelbolt/unoff-claude-plugin.git
cd unoff-claude-plugin
claude plugin validate .
```

To refresh the vendored skills from source, use the skills CLI (see [skills.sh](https://skills.sh) for how to run it) to add the `unoff-create-plugin` skill from `yelbolt/unoff-skills` in copy mode, then move it into place:

```bash
rm -rf skills/unoff-create-plugin
mv .claude/skills/unoff-create-plugin skills/unoff-create-plugin
rm -rf .agents .claude .kiro
```

The CLI fans out into per-agent directories (`.agents/`, `.claude/`, `.kiro/`); a plugin needs the skill in `skills/`, so the payload is relocated and the extra directories dropped. Keep `skills-lock.json` — its `skillPath` is rewritten to the plugin destination (`skills/unoff-create-plugin/SKILL.md`).

## License

[Mozilla Public License 2.0](LICENSE)
