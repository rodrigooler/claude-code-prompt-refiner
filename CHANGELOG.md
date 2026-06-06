# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-06-06

### Added
- Initial release of the `prompt-refiner` plugin for Claude Code.
- On-demand `/refine` skill that restates a rough request as a sharp brief, then proceeds.
- Precision and creativity modes, chosen by task intent.
- Writes the refined block in the user's language.
- Strictly on-demand via `disable-model-invocation` — never fires on its own.

[1.0.0]: https://github.com/rodrigooler/claude-code-prompt-refiner/releases/tag/v1.0.0
