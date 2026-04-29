# Plugin Local Dev (plugin side)

Mirror of `design-ontology-harness/docs/PLUGIN_LOCAL_DEV.md`. Two copies on purpose: harness users read one, plugin contributors read the other.

---

## Layout assumption

```
~/ai-projects/
├── design-ontology-harness/    # presets generator
└── design-ontology-plugin/     # this repo
```

---

## What lives here vs. in the harness

| Authored here | Synced from harness |
|---------------|---------------------|
| `.claude-plugin/plugin.json` | `presets/**` |
| `.claude-plugin/marketplace.json` | `adapters/base/**` |
| `skills/design-system-*/SKILL.md` | `adapters/nextjs-tailwind-shadcn/**` |
| `agents/design-system-*.md` | |
| `docs/LOCAL_DEV.md` | |
| `.github/workflows/validate.yml` | |

**Direct edits to `presets/` are discarded on the next sync.** To change a preset, edit it in the harness and re-run the sync.

---

## 1. Validate the current repo

```bash
# From the plugin repo root.
python3 - <<'PY'
import json
m = json.loads(open(".claude-plugin/plugin.json").read())
assert m.get("supported_preset_api"), "missing supported_preset_api"
print("plugin.version =", m["version"])
print("supported_preset_api =", m["supported_preset_api"])
PY
```

The full CI validator lives at `.github/workflows/validate.yml` and runs on every PR.

---

## 2. Pull a fresh sync from the harness

From the **harness** repo:

```bash
cd ~/ai-projects/design-ontology-harness
./scripts/sync-plugin-presets.sh --plugin-repo ~/ai-projects/design-ontology-plugin --dry-run
# On pass, drop --dry-run to create a sync branch (requires gh).
```

Or, for a quick local copy without branches:

```bash
PLUGIN=~/ai-projects/design-ontology-plugin
python3 scripts/check-plugin-compatibility.py --plugin-repo "$PLUGIN"
rsync -a --delete presets/ "$PLUGIN/presets/"
```

---

## 3. Testing a skill/agent change locally

1. Edit `skills/design-system-*/SKILL.md` or `agents/design-system-*.md` here.
2. In a **test project** (not this repo), register the plugin by path:
   ```text
   /plugin marketplace add file:///Users/<you>/ai-projects/design-ontology-plugin
   /plugin install design-ontology
   ```
3. Exercise the skill — e.g., `/design-refactor` after placing a mock `design-system/` directory in the test project.

Re-run `/plugin install design-ontology` after every significant edit to bust the Claude Code cache.

---

## 4. Version bump policy

- Patch (`0.1.0 → 0.1.1`): skill/agent prompt fixes, docs.
- Minor (`0.1.0 → 0.2.0`): new skills/agents, new preset API features within the same range.
- Major (`0.x → 1.0`): breaking `supported_preset_api` range change (e.g., dropping `<2.0.0`).

When bumping the major: confirm the harness's `presets/compatibility.json` still lists the old `preset_api_version` as deprecated (or filter the presets on the harness side before the sync PR).

---

## 5. Directory hygiene

- `presets/<preset-id>/manifest.json` — must declare all four version fields.
- `presets/matrix.json` — axes + preset index. Rebuilt by the harness.
- `presets/compatibility.json` — harness-owned. Do not edit in the plugin repo.

If you find yourself editing `presets/**` by hand, stop: the change will vanish on the next sync. Patch the harness and re-sync.

---

## 6. Troubleshooting

| Symptom | Fix |
|---------|-----|
| CI fails on `preset_api_version outside supported range` | Bump `supported_preset_api` in `.claude-plugin/plugin.json`, open a paired PR in harness if needed |
| `/plugin install` can't find skills | Verify `skills/design-system-*/SKILL.md` exist and `plugin.json.skills[]` points at them |
| Font files missing after install | Check `adapters/nextjs-tailwind-shadcn/fonts/` exists (Phase 10A deliverable) |
