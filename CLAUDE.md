# mekstyle

A LoRA for FLUX.2 Klein 4B that redraws service-manual and lesson pictures in the flat Mekane style. What it is,
the style rules and how to use it — `README.md`. Weights live on Hugging Face, not here.

## New project or feature — spec-kit first

A new project or feature starts with [spec-kit](https://github.com/github/spec-kit): `/speckit-specify` →
`/speckit-plan` → `/speckit-tasks` (`/speckit-clarify` for open questions, `/speckit-analyze` before code), then
`/speckit-implement` and `/speckit-converge`. The plan is checked against the constitution
`.specify/memory/constitution.md`. A fix, a small edit or documentation goes without it. Details —
`docs/spec-kit.md`.

## Rules

- Every picture, prompt and training pair follows the style rules in `README.md`; a phantom part is a defect.
- Train new versions from scratch on the current hand-checked set; keep a fixed control set for evaluation.
- Do not commit weights, the paired dataset or keys. Keys come from the environment only.
- Rented GPUs are deleted after the run.
- Code comments and docs in English.
