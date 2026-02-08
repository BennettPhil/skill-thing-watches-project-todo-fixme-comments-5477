---
name: thing-watches-project-todo-fixme-comments-5477
description: a thing that watches my project for TODO and FIXME comments and makes a summary. ideally grouped by file an...
version: 0.1.0
license: Apache-2.0
---

# thing-watches-project-todo-fixme-comments-5477

## Purpose

Use this skill to implement and operate: a thing that watches my project for TODO and FIXME comments and makes a summary. ideally grouped by file and maybe with a priority if i put like TODO(high) or whatever.

## Instructions

1. Run `./scripts/run.sh --help` to inspect supported inputs.
2. Run `./scripts/run.sh "<target>"` to generate an execution plan and recommended checks.
3. Review the emitted checklist and adapt it for your repository or environment.

## Inputs

- A target name or path as the main argument.
- Optional `--context` text to provide extra constraints.

## Outputs

- A structured checklist printed to stdout.
- Exit code `0` on success and non-zero on invalid usage.

## Constraints

- This starter implementation is intentionally minimal.
- Tailor the generated checklist before using it in production workflows.
