<!--
Sync Impact Report
- Version: template → 1.0.0 (first ratification, 2026-12-17)
- Principles I–V restate the rules already in force (README.md, CLAUDE.md); no new rules invented.
- Templates read this file at runtime; no edits needed.
-->

# mekstyle Constitution

The rules of this repository in spec-kit form: `/speckit-plan` runs its Constitution Check against them and
`/speckit-analyze` reports violations. It restates `README.md` and `CLAUDE.md` and adds nothing; where they differ,
they win and this file is fixed in the same pull request.

## Core Principles

### I. The style rules are the specification (NON-NEGOTIABLE)

Every training pair, prompt, brief and sample follows the style rules in `README.md`: no people, hands, silhouettes
or body parts (grey tools are allowed); only the part named in the step is orange (`#E8692A`), the rest grey on white;
parts stay where they are, nothing is added, removed or split apart; a circular arrow for loosening or tightening, an
arrow to the part for "where"; colour only where it carries meaning; a picture about a condition has no orange and
no tool. A phantom part is a defect, not a style choice.

### II. Checked data only

A training pair enters the dataset only after it has been checked by hand against Principle I. New versions are
trained from scratch on the current checked set, not fine-tuned from older versions or older sets. Evaluation uses
a fixed control set, and a result is reported as "good of total" on it.

### III. Weights and data stay out of git

Weights are published on Hugging Face, not committed (`*.safetensors`, `*.ckpt`, `*.pt` are ignored). The paired
dataset is not published: its source pictures come from third-party manuals and courses. Keys and tokens come from
the environment and never go into the repository, specs or rented machines.

### IV. Reproducible training

A released version ships its training config in `configs/` with the base model, trainer, rank, learning rate,
resolution and steps, so the result can be reproduced. Image generation and training at scale run on rented GPUs,
which are deleted after the run.

### V. Simplicity

Use the existing trainer and pipelines (ai-toolkit, ComfyUI, diffusers) before writing new tooling. A new
dependency or service needs a reason in the plan's "Complexity Tracking" table.

## Feature workflow

1. A task in the project tracker (Plane MAIN for work from the Mekane project).
2. `/speckit-specify` — what and why; folder `specs/<task key>-<short-name>/` (`SPECIFY_FEATURE_DIRECTORY`), a
   timestamp otherwise. `/speckit-clarify` for open questions.
3. `/speckit-plan` with the Constitution Check, then `/speckit-tasks` and `/speckit-analyze`.
4. `/speckit-implement`, then `/speckit-converge` until it reports "Converged".

Spec-kit is required for a new project or feature; a fix, a small edit or documentation goes without it.

## Governance

This constitution is subordinate to `CLAUDE.md` and `README.md`. Amend it with `/speckit-constitution` in a pull
request; versions follow semver (MAJOR: a principle removed or redefined, MINOR: a principle or section added,
PATCH: wording).

**Version**: 1.0.0 | **Ratified**: 2026-12-17 | **Last Amended**: 2026-12-17
