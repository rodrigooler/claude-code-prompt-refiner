# Contributing to prompt-refiner

Thanks for helping! This is a tiny project — the entire plugin is one `SKILL.md` — so contributing is fast.

## Ground rules

- **English only** in code, comments, commits, and docs.
- Keep it **minimal** and **on-demand**. The skill must never fire on its own (`disable-model-invocation: true` stays).
- The refined block is written in the user's language. Don't hardcode one language.

## Project layout

```
.claude-plugin/
  marketplace.json   # marketplace catalog
  plugin.json        # plugin manifest
skills/
  refine/
    SKILL.md         # the behavior — this is what you edit
```

## Develop & test locally

```bash
claude plugin validate .      # validate manifests
claude --plugin-dir .         # load without installing, then try /refine
```

## Pull requests

- One focused change per PR.
- Show a before/after example in the PR body.
- Update `CHANGELOG.md`.
- Bump `version` in both `plugin.json` and `marketplace.json` if behavior changes.

## Code of conduct

By participating you agree to the [Code of Conduct](./CODE_OF_CONDUCT.md).
