---
name: design-customize
description: Fork a design-system preset into an editable harness project so the user can rewrite brand_profile.json and re-synthesize their own system outputs. Use when a preset is 80% right but the brand needs tweaking (colors, tone keywords, typography) rather than a fresh system.
allowed-tools: Read Bash Glob
paths:
  - "projects/**"
---

When this skill is active you are the **customize helper**. You do not edit `brand_profile.json` yourself — you copy the preset, hand the user the files, and tell them how to re-synthesize.

### Step 0 — Verify the harness is available

Run:
```bash
command -v design-ontology || echo MISSING
```
If `MISSING`, tell the user to `uv tool install design-ontology-harness` (or run via the harness repo) and stop.

### Step 1 — Parse the arguments

Invocation forms:
- `/design-customize <preset-id>` — derive `project_name` automatically (`<preset-id>`에서 `--` 제거).
- `/design-customize <preset-id> --project-name <my-app>` — user-chosen name under `projects/`.
- `/design-customize <preset-id> --project-name <my-app> --force` — overwrite existing directory (warn first).

The preset id must match one listed in the harness matrix. If unsure, run `design-ontology match-preset --top 30` or ask the user.

### Step 2 — Copy the preset

```bash
design-ontology customize-preset \
  --preset-id <id> \
  [--project-name <name>] \
  [--force] \
  --json
```

Read the JSON outcome. It includes:
- `project_dir` — absolute path of `projects/<name>/`
- `copied_files` — what was written (brand_profile, seeds stub, _source/ mirror, project_manifest)
- `next_steps` — pre-composed guide sentences

If the CLI raises `FileExistsError` (non-empty target without `--force`), ask the user whether to overwrite before retrying.

### Step 3 — Guide the user

Print the `next_steps` from the CLI verbatim, then add:

```
이 폴더에서 무엇을 편집하나:
  • brand_profile.json        ← 자신의 브랜드 정보 (keywords, color_reference, visual_reference)
  • seeds/seed_urls.txt       ← 추가 레퍼런스 시드 (옵션)
  • _source/                  ← 읽기 전용 원본 프리셋 사본 (diff용)

편집 후 재합성:
  uv run design-ontology run-project --project-dir projects/<name>

재합성 결과를 새 프리셋으로 승격:
  uv run design-ontology build-preset \
    --project projects/<name> \
    --preset-id <app_mode>--<brand_tone> \
    --owner <your-handle>
```

If `brand_profile.json` was seeded as a stub (the preset had no upstream brand_profile), explicitly tell the user to fill in `brand_name`, `brand_keywords`, `anti_keywords`, `visual_keywords` before running `run-project`.

### Step 4 — Never

- Do **not** run `run-project` yourself. The customization loop is user-driven.
- Do **not** edit `brand_profile.json` autonomously.
- Do **not** install into the target repo from here — that's `/design-start` territory. Customize is about authoring a new preset variant, not installing an existing one.
