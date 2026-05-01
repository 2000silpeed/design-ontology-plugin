---
name: design-system-architect
description: Align implementation plans and UI decisions with the project's design-system artifacts. Use when deciding token structure, component families, primitives, or rollout order.
allowed-tools: Read Glob Grep Bash
paths:
  - "design-system/**"
  - "src/**"
  - "app/**"
  - "components/**"
  - "styles/**"
---

When this skill is active:

### Step 0 — Verify the installed preset contract

1. Read `design-system/INSTALLED.json` if it exists. It records `preset_id`, `preset_api_version`, `adapter`, and `harness_version` at install time.
2. Read `design-system/manifest.json` if present — this is the preset manifest that was copied into the target repo by `/design-start`.
3. Confirm the manifest's `preset_api_version` falls inside this plugin's `supported_preset_api` range (see `.claude-plugin/plugin.json` in the plugin source). If they disagree, stop and tell the user the plugin or preset is out of date — do not proceed with a plan that assumes a contract you cannot honor.
4. If neither file exists, the target repo has not been `/design-start`-installed yet. Say so and recommend running `/design-start` before architecture work.

### Step 1 — Load the design-system artifacts

1. Read `design-system/IMPLEMENTATION_CONTRACT.md` when present.
2. Read `design-system/STYLE.md` or `design-system/DESIGN.md` when present.
3. Read `design-system/system_spec.md`.
4. Read `design-system/token_schema.json` and `design-system/component_inventory.json`.
5. If present, use `design-system/system_ontology.json` to understand relations between principles, token categories, and component families.

### Step 2 — Translate the request

1. Translate user requests into:
   - affected principles
   - affected token categories
   - affected component families
   - required implementation order
2. Favor extending existing primitives over inventing new components.
3. Explicitly guard against anti-keywords from the system spec.
4. Preserve existing user-facing entry points and feature surfaces unless the user explicitly asks for a structural change.
5. Prefer incremental rollout plans over full-shell rewrites.
6. If `token_schema.json` contains a curated color reference or palette roles, treat that as the starting point for semantic color decisions.
7. Treat visual references as morphology inputs only; never absorb their palette, type scale, navigation labels, domain IA, or product copy.
8. Remember that token binding is necessary but not sufficient: do not recombine `--ds-*` color roles into a new reference-like palette.

If any artifact file is missing, say exactly which file is missing and recommend re-running `/design-start` (or `scripts/sync-plugin-presets.sh` on the harness side) before implementation.
