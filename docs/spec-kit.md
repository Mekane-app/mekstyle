# Spec-kit

Spec-kit v1.5.1 with the Claude Code integration (`specify init --here --integration claude`):

- `.claude/skills/speckit-*/SKILL.md` — `/speckit-constitution`, `/speckit-specify`, `/speckit-clarify`,
  `/speckit-plan`, `/speckit-checklist`, `/speckit-tasks`, `/speckit-analyze`, `/speckit-implement`,
  `/speckit-converge`. The agent may invoke them itself.
- `.specify/` — templates, scripts and the constitution `.specify/memory/constitution.md` (the rules of
  `README.md` and `CLAUDE.md` in spec-kit form).
- `specs/` — feature folders, committed with the feature. Name them `specs/<task key>-<name>/` via
  `SPECIFY_FEATURE_DIRECTORY`; without it spec-kit uses a timestamp (`feature_numbering: timestamp`).

The `git` extension is not installed, so spec-kit creates no branches.

Update:

```bash
uv tool install --force "specify-cli @ git+https://github.com/github/spec-kit.git@vX.Y.Z"
specify integration upgrade claude
```

Check the diff afterwards: the constitution and `feature_numbering` must stay ours.
