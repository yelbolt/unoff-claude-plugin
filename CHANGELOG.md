# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.5] - 2026-12-26

### Changed

- The plugin's text is 18% smaller: the plugin directory refused 0.2.4 because it could not finish checking it
- `ui/state-management.md`, `ui/i18n.md` and `ui/external-services.md` — rewritten from the code of the Figma and Penpot templates. They described Zustand stores, a hand-written translation service and password sign-in, none of which the templates use
- `ui/component-mapping.md` — Storybook and Figma links are now built from the IDs in the tables, instead of a full address in every row
- `ui/performance.md`, `ui/error-handling.md`, `ui/component-patterns.md` and `config/feature-flags.md` — sections repeated from another file are replaced with a link to it
- `README.md` — shorter development section

### Removed

- `agents/README.md`, `agents/layers.json` and `skills-lock.json` — not used by the plugin. The first two stay in [yelbolt/unoff-skills](https://github.com/yelbolt/unoff-skills), where `@unoff/cli` reads them

## Earlier versions

See the [changelog of version 0.2.4](https://github.com/yelbolt/unoff-claude-plugin/blob/094cb8f/CHANGELOG.md).
