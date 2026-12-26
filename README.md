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

The skill library is copied from [yelbolt/unoff-skills](https://github.com/yelbolt/unoff-skills) into `skills/`. Installing the plugin is enough — you do not need to add it separately.

To use the library without this plugin, or with another agent, follow the instructions in that repository.

## Development

The skills and agents are maintained in [yelbolt/unoff-skills](https://github.com/yelbolt/unoff-skills). Edit them there, then copy the `unoff-create-plugin` folder into `skills/` and the agent files into `agents/`. Check the result with `claude plugin validate .` before releasing.

## License

[Mozilla Public License 2.0](LICENSE)
