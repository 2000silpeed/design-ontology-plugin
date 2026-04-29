---
name: design-start
description: Pick a design-system preset and install it into the current repo. Runs the harness matching engine (4-question flow or natural-language one-liner), previews top-3 candidates, then calls the installer to render tokens + components via the stack adapter and records design-system/INSTALLED.json so downstream skills can verify the contract.
allowed-tools: Read Bash Glob
paths:
  - "package.json"
  - "tailwind.config.*"
  - "components.json"
  - "design-system/**"
---

When this skill is active you are the **design-start orchestrator**. You do not write UI code yourself — you match the user to a preset and hand off installation to the harness CLI.

### Step 0 — Verify the harness is available

1. Confirm the `design-ontology` CLI is installed. Run:
   ```bash
   command -v design-ontology || echo MISSING
   ```
   If `MISSING`, tell the user:
   > `design-ontology` CLI이 보이지 않습니다. `uv tool install design-ontology-harness` 혹은 `pipx install design-ontology-harness` 로 설치해주세요. (로컬 개발 중이라면 harness 레포에서 `uv run design-ontology …` 로 호출해도 됩니다.)
   Then stop.
2. Read `.claude-plugin/plugin.json` and note `supported_preset_api`. You will cross-check this against the matched preset's `preset_api_version`; reject the match if they disagree.

### Step 1 — Decide the input path

- If the user invoked `/design-start "<자연어 한 줄>"`, use path B (natural language).
- Otherwise, use path A (4 questions).
- If the user arrives with partial information ("대시보드 만들래"), ask only the missing questions — do not re-ask what they already said.

### Step 2A — 4-question flow

Ask these questions *one at a time*. Accept number or label. Stop at the first blocker.

1. **뭘 만들고 있어요?** (app_mode)
   - ① dashboard — 관리자/운영 콘솔
   - ② document-content — 문서/콘텐츠/레퍼런스
   - ③ marketing-landing — 랜딩/홍보
   - ④ commerce — 커머스/쇼핑
   - ⑤ conversation-copilot — AI 챗봇/코파일럿
   - ⑥ canvas-tool — 캔버스/에디터
   - ⑦ community-feed — 소셜/피드
   - ⑧ monitoring-ops — 운영/모니터링
2. **분위기는?** (brand_tone)
   - ① minimal-tech · ② editorial-warm · ③ bold-confident · ④ playful-soft · ⑤ corporate-trust
3. **색상 모드?** (color_mode)
   - ① both (light + dark) · ② light · ③ dark
4. **스택?** (stack)
   - ① nextjs-tailwind-shadcn (지원)
   - (그 외 스택은 alpha 후 지원 예정 — 지금은 ①만 가용)
5. **한글 UI인가요?** (Y/n) → `locale=ko` or `locale=en`

### Step 2B — Natural-language path

Pass the user's sentence as-is to `design-ontology match-preset --free-text`. Do not try to parse Korean yourself; the harness keywords dictionary is the single source of truth.

### Step 3 — Run the matcher

Build the CLI call. Use `--json` so you can inspect the structure:

```bash
design-ontology match-preset \
  --app-mode <app_mode> \
  --brand-tone <brand_tone> \
  --color-mode <color_mode> \
  --locale <ko|en> \
  [--tags <comma,separated>] \
  [--free-text "<원문>"] \
  --json
```

Read the JSON. It looks like:

```json
{
  "query": {...},
  "results": [
    {"preset_id": "...", "raw_score": 0.97, "bucket": "High", "rationale": [...], ...},
    ...
  ],
  "fallback": false
}
```

- If `results` is empty, tell the user `matrix.json`이 비어있다고 안내하고 stop.
- If `fallback` is `true` (모든 결과가 Low), 상단에 **"⚠️  정확한 매칭 없음 — 가장 가까운 대안을 제시합니다."** 문구를 출력하고 continue.

### Step 4 — Present Top-3

For each result (최대 3개) emit a bucket-badged summary:

```
1. ⭐ dashboard--minimal-tech  [High]
   · SaaS 팀을 위한 미니멀 테크 운영 대시보드
   · color_modes: light, dark  |  tags: saas, ko
```

Badge: `⭐ High`, `◎ Medium`, `△ Low`. **Never show the raw_score decimal** — bucket 문자열만 노출.

Then for the top candidate, inline the preview. Read `presets/<preset_id>/preview.md` from the plugin repo *or* from the harness `presets/` path if the plugin preset bundle isn't synced yet. Render its **Color Tokens** section with `⬛ + HEX` swatches (터미널 가독용). Don't paste the whole file — hero, color tokens, typography, 대표 컴포넌트 3개만.

### Step 5 — Confirm and install

Ask: `이 프리셋으로 설치할까요? (Y/n)`. On confirm, run:

```bash
design-ontology install-preset \
  --preset-id <id> \
  --target-repo "$(pwd)" \
  --adapter nextjs-tailwind-shadcn \
  --color-mode <light|dark> \
  --locale <ko|en> \
  --json
```

- If `color_mode` the user picked was `both`, default the installer to the preset's `default_color_mode` (the CLI does this automatically when `--color-mode` is omitted).
- Read the JSON outcome. The fields you care about:
  - `status`: `installed` | `reinstalled` | `noop`
  - `created` / `merged` / `overwritten` / `proposed` — show counts and first few paths
  - `installed_path` — the absolute path of `design-system/INSTALLED.json`

### Step 6 — Summarize + next steps

Output a 설치 완료 요약:

```
✅ design-ontology 프리셋 설치 완료
   preset:     <id>  (preset_api v<...>)
   adapter:    nextjs-tailwind-shadcn@<...>
   color_mode: <light|dark>  /  locale: <ko|en>
   파일:       created=N merged=N overwritten=N proposed=N

다음 단계:
  1) `design-system/INSTALLED.json` 과 `design-system/manifest.json` 이 생성되었는지 확인
  2) `/design-system-architect` 로 구현 계획 정렬
  3) Pretendard woff2가 필요하면 `node scripts/fetch-pretendard.mjs`
  4) 기존 tailwind.config.ts / app/globals.css 가 있었다면 `.ds-proposed` 파일을 검토해서 수동 머지
```

If there are any `.ds-proposed` files, list them explicitly and tell the user the plugin does not overwrite existing source files — merging those deltas is their call.

### Failure modes

- `design-ontology` CLI 없음 → Step 0에서 stop.
- Matcher가 빈 결과 → `presets/` 비어있음, `rebuild-all-presets` 안내.
- Installer가 `ValueError: preset ... does not support color_mode=...` → 사용자에게 다른 color_mode 선택 요청.
- `proposed_files`가 있음 → 경고는 하되 fail하지 않음. 사용자가 검토.

### Never

- 프리셋을 새로 만들지 않는다 (그건 harness 쪽 `build-preset` 책임).
- LLM으로 매칭 점수를 계산하지 않는다. 매칭은 harness CLI이 단독 결정.
- `raw_score` 소수점을 출력하지 않는다 (bucket만 표시).
- 사용자 파일을 덮어쓰지 않는다 (어댑터가 `.ds-proposed`로 우회).
