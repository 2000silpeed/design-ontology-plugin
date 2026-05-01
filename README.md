# design-ontology

Claude Code plugin that turns the `design-ontology-harness` preset library into a one-command design-system installer.

> **Status: alpha** · 20 curated presets (P0×5 / P1×5 / P2×5 / P3×5), 2 stack adapters (Next+Tailwind+shadcn, Raw CSS Variables), 4 design-system skills + 4 specialist agents, Korean-first (Pretendard runtime fetch + OFL notice).
>
> Catalog auto-generated from the harness: **[`docs/CATALOG.md`](./docs/CATALOG.md)**.

```bash
# From any Claude Code session
/plugin marketplace add github:2000silpeed/design-ontology-plugin
/plugin install design-ontology

# Inside your target repo
/design-start
```

---

## 3분 Quick Start

1. **마켓플레이스 등록** — `/plugin marketplace add github:2000silpeed/design-ontology-plugin`
2. **플러그인 설치** — `/plugin install design-ontology`
3. **프로젝트에서 실행** — 타겟 레포에서 `/design-start` 호출
4. **4단계 질문에 답** (또는 자연어 한 줄)
   - ① 뭘 만들고 있어요? (`dashboard` · `document-content` · `marketing-landing` · `commerce` · `conversation-copilot` · `canvas-tool` · `community-feed` · `monitoring-ops`)
   - ② 분위기는? (`minimal-tech` · `editorial-warm` · `bold-confident` · `playful-soft` · `corporate-trust`)
   - ③ 색상 모드? (`both` · `light` · `dark`)
   - ④ 스택? (`nextjs-tailwind-shadcn` · `raw-css-variables`) + 한글 UI 여부
5. **Top-3 매칭 결과 검토** — High / Medium / Low 버킷으로 표시, 각 프리셋의 Color / Typography / 대표 컴포넌트 3개 텍스트 프리뷰
6. **설치 확인** → `design-system/` 아래 `IMPLEMENTATION_CONTRACT.md`, `STYLE.md`, `DESIGN.md`, 토큰·컴포넌트 스펙 + 어댑터가 `tailwind.config.ts` / `app/globals.css` / `components.json` / `public/fonts/PretendardVariable.woff2` 자동 주입

한 줄 자연어 매칭:

```bash
/design-start "AI 글쓰기, 차분하고 editorial, 다크 기본, Next+shadcn, 한글"
# → conversation-copilot--editorial-warm (High)
```

> 로컬에서 먼저 테스트하고 싶으면 [`docs/LOCAL_DEV.md`](./docs/LOCAL_DEV.md) 참고.

---

## 프리셋 카탈로그 (20종)

전체 카드 + 축 매트릭스 + Core HEX 스와치 + 대표 컴포넌트는 **[`docs/CATALOG.md`](./docs/CATALOG.md)** 에서 확인하세요. 이 문서는 `scripts/build-catalog.py` 가 harness `presets/matrix.json` + `manifest.json` + `preview.md` 에서 자동 생성합니다.

요약 (app_mode × brand_tone 매트릭스):

| app_mode \ brand_tone | minimal-tech | editorial-warm | bold-confident | playful-soft | corporate-trust |
|---|---|---|---|---|---|
| **dashboard** | `P0` orbit | `P2` curator | `P3` lattice-dash | `P3` meadow | `P1` ledger |
| **document-content** | `P1` lattice | `P0` signal-desk | `P2` broadside | — | — |
| **marketing-landing** | `P2` beacon | `P3` loom | `P0` premier-league | — | — |
| **commerce** | — | `P0` colorfit | `P2` drop | `P3` orchard | — |
| **conversation-copilot** | `P0` glacier | `P2` quill | — | — | `P3` mercer |
| **canvas-tool** | `P1` atelier | — | — | — | — |
| **community-feed** | — | — | — | `P1` bloom | — |
| **monitoring-ops** | `P1` pulse | — | — | — | — |

Tier 정의 (harness PLAN §4.8):
- **P0** (5) — 기존 4프로젝트 승격 + 신규 `dashboard--minimal-tech`
- **P1** (5) — fintech/observability/reference-docs/social/canvas 수요 상위
- **P2** (5) — 톤 다변화 (기존 app_mode 두번째/세번째 tone)
- **P3** (5) — 커뮤니티 기여 · dogfood 검증 완료, 실수요에 따라 승급 후보

---

## 어댑터 매트릭스

설치 단계에서 타깃 레포를 감지해 아래 어댑터 중 하나를 선택합니다. `/design-start` 에서 `--adapter` 로 명시할 수도 있습니다.

| Adapter | 상태 | 감지 신호 | 생성/수정 |
|---------|------|-----------|-----------|
| `nextjs-tailwind-shadcn` | **MVP 기본** | `package.json` next, `tailwind.config.*`, `components.json` | `tailwind.config.ts` extend · `app/globals.css` CSS vars + dark mode · `components.json` · `design-system/` · `public/fonts/PretendardVariable.woff2` (ko) |
| `raw-css-variables` | **alpha 포함** | 프레임워크 감지 실패 · 순수 HTML/CSS | `design-system/tokens.css` (`:root` + `[data-theme='dark']` + `@media prefers-color-scheme`) · `design-system/fonts.css` (ko) · Pretendard 스캐폴드 · `design-system/README.md` |
| `vite-tailwind` | beta (공개 지원 예정) | `package.json` vite + tailwind | `tailwind.config.ts` + `src/index.css` |

충돌 정책:
- 파일 존재 → 병합 시도 (tailwind `theme.extend` 등)
- 병합 불가 → `<file>.ds-proposed` + 경고
- 사용자 코드는 절대 덮어쓰지 않음

---

## 한글 지원 (1급)

Korean UI 는 실험 기능이 아니라 1급 지원입니다:

- `/design-start` 마지막 단계에서 `한글 UI인가요? [Y/n]` → `locale=ko`
- 매칭 프리셋에 `locale_pairings.ko` 가 정의돼 있으면 Pretendard (또는 매칭 시 Lora 등) 자동 페어링
- 어댑터가 `public/fonts/PretendardVariable.woff2` (Next) 또는 `design-system/fonts/` (raw) 에 자산 주입 + `@font-face` 블록 생성
- Pretendard 번들은 SIL OFL 라이선스 (`LICENSE-FONTS` 참고)
- 한글 타이포그래피 가드레일: `keep-all`, `line-height 1.5–1.7` (reading-first 는 1.6–1.8), 숫자는 `tabular-nums` 영문 고정

현재 `ko` locale pairing 이 설정된 프리셋은 총 19/20입니다. 자세한 목록은 [`docs/CATALOG.md`](./docs/CATALOG.md)의 각 카드 `locale_pairings`를 확인하세요.

---

## 설치 후 생성 파일

`/design-start` 가 성공하면 타깃 레포에 다음이 생성됩니다:

```
<target-repo>/
├── design-system/
│   ├── INSTALLED.json         # preset_id, preset_api_version, adapter, harness_version, timestamp
│   ├── IMPLEMENTATION_CONTRACT.md # reference 흡수 범위 + 구현 preflight
│   ├── STYLE.md               # 사람이 읽는 스타일 캡슐
│   ├── DESIGN.md              # agent-ready 스타일 캡슐
│   ├── manifest.json          # 매칭된 프리셋 매니페스트 복사본 (계약 검증용)
│   ├── blueprint/
│   │   ├── system_spec.md     # 21섹션 설계 스펙
│   │   ├── token_schema.json  # 토큰 계층 구조
│   │   └── system_ontology.json
│   └── components/
│       ├── component_specs.md
│       └── component_specs.json
├── tailwind.config.ts         # (Next 어댑터) theme.extend 병합
├── app/globals.css            # (Next 어댑터) CSS vars + [data-theme='dark']
├── components.json            # (Next 어댑터) shadcn 토큰 매핑
└── public/fonts/              # (ko locale) PretendardVariable.woff2
```

`raw-css-variables` 어댑터를 쓰면 `tailwind.config.*` / `components.json` / `app/*` 대신 `design-system/tokens.css` + `design-system/fonts.css` + `design-system/README.md` 만 생성합니다. 프레임워크 무관.

기존 파일과 충돌하면 `<file>.ds-proposed` 로 나란히 떨어지며 사용자가 병합합니다.

### 에이전트가 먼저 읽는 파일

설치 후 `/design-refactor`, `/design-rebuild`, `/design-system-architect` 같은 스킬은 아래 순서로 산출물을 읽어야 합니다.

1. `design-system/IMPLEMENTATION_CONTRACT.md`
2. `design-system/STYLE.md` 또는 `design-system/DESIGN.md`
3. `design-system/token_schema.json`
4. `design-system/components/component_specs.md`
5. `design-system/system_spec.md`

외부 reference 이미지는 component morphology, layout density, panel/card proportion, hierarchy rhythm만 참고합니다. 색상 조합, 폰트 스케일, 제품 copy, navigation label, domain IA는 프리셋의 온톨로지와 토큰이 우선입니다.

자세한 설명은 [`docs/STYLE_CAPSULE.md`](./docs/STYLE_CAPSULE.md)를 참고하세요.

---

## What ships here

| Path | Contents | Origin |
|------|----------|--------|
| `.claude-plugin/plugin.json` | Plugin manifest (name, version, `supported_preset_api`) | Authored here |
| `.claude-plugin/marketplace.json` | Marketplace entry | Authored here |
| `skills/design-start/SKILL.md` | `/design-start` 매칭·설치 오케스트레이터 | Authored here |
| `skills/design-customize/SKILL.md` | `/design-customize` 프리셋 복사본 편집 | Authored here |
| `skills/design-system-*/SKILL.md` | 4 design-system skills (architect/implement/refactor/rebuild) | Synced + hardened from harness |
| `agents/design-system-*.md` | 4 design-system agents | Synced + hardened from harness |
| `presets/<preset-id>/` | Preset artifacts (manifest, tokens, components, preview, STYLE.md, DESIGN.md) | **Synced** from `design-ontology-harness/presets/` |
| `presets/matrix.json` · `presets/compatibility.json` | Axis map + preset_api_version matrix | Synced |
| `adapters/base/` | Shared adapter utilities | Synced |
| `adapters/nextjs-tailwind-shadcn/` · `adapters/raw-css-variables/` | Stack adapters | Synced |
| `docs/CATALOG.md` | Auto-generated preset catalog | Synced (rebuilt via `scripts/build-catalog.py`) |

All plugin code is MIT. Bundled fonts carry upstream licenses — see [`LICENSE-FONTS`](./LICENSE-FONTS). Pretendard is SIL OFL; redistribution allowed under its terms.

---

## Repository boundaries

- **This repo is consumer-facing.** No Python core, no KB crawler. Built to be `/plugin install`-able, not to regenerate presets.
- Presets are **synced** from [`design-ontology-harness`](https://github.com/2000silpeed/design-ontology-harness) via `scripts/sync-plugin-presets.sh`. Direct edits under `presets/` are discarded on the next sync.
- Skills (`design-start`, `design-customize`, `design-system-*`) and agents are authored here. Canonical copies live in this repo.
- To iterate locally (test skills, dry-run sync) see [`docs/LOCAL_DEV.md`](./docs/LOCAL_DEV.md).

---

## Version contract

Every preset manifest declares four version fields per the harness contract:

| Field | Meaning | Changes when |
|-------|---------|--------------|
| `schema_version` | token_schema 등 산출물 내부 스키마 | 산출물 구조 변경 |
| `preset_api_version` | 플러그인 소비 계약 | 매니페스트 필드 추가/삭제 |
| `generated_by_harness_version` | 생성 시점 Python 코어 버전 | 매 빌드마다 |
| `preview_version` | 프리뷰 아티팩트 포맷 | 텍스트/스크린샷 포맷 변경 |

Plugin `plugin.json` declares the **range** of `preset_api_version` it can consume via `supported_preset_api`.

Current contract:

- Plugin `supported_preset_api` → `>=1.0.0 <2.0.0`
- Plugin semver → `0.1.0` (alpha)
- Harness `current_preset_api_version` → `1.0.0`

The harness CI runs a compatibility check before opening a sync PR. This plugin's CI runs the same check as a second defense line — see `.github/workflows/validate.yml`.

---

## Demo scenarios

Six end-to-end scenarios (3 한국어 + 3 영문) live in [`docs/DEMO_SCRIPTS.md`](./docs/DEMO_SCRIPTS.md). Each one walks a user from free-text prompt to installed tokens.

---

## 피드백 & 이슈 / Feedback & Issues

이슈 템플릿 3종으로 표준화돼 있습니다 (한국어 primary + 영문 병기):

| 템플릿 | 언제 / When | 링크 |
|--------|-------------|------|
| **프리셋 피드백** (preset-feedback) | 카탈로그 20종 중 특정 프리셋이 아쉬웠을 때 — 색상/타이포/컴포넌트/매칭 정확도 등 | [`.github/ISSUE_TEMPLATE/preset-feedback.yml`](./.github/ISSUE_TEMPLATE/preset-feedback.yml) |
| **새 프리셋 요청** (new-preset) | `app_mode × brand_tone` 조합 중 비어있는 셀에 대한 신규 요청 (catalog 매트릭스 확인) | [`.github/ISSUE_TEMPLATE/new-preset-request.yml`](./.github/ISSUE_TEMPLATE/new-preset-request.yml) |
| **버그 리포트** (bug-report) | `/design-start` · 어댑터 · 매칭 · 설치 관련 버그. 재현 명령 + 환경 + 로그 포함 | [`.github/ISSUE_TEMPLATE/bug-report.yml`](./.github/ISSUE_TEMPLATE/bug-report.yml) |

직접 P3 프리셋을 기여하실 분은 `design-ontology-harness` 의 [`docs/CONTRIBUTING_PRESETS.md`](https://github.com/2000silpeed/design-ontology-harness/blob/main/docs/CONTRIBUTING_PRESETS.md) 5단계 절차를 따라주세요.

### 응답 SLA / Response SLA

- 이슈와 PR은 2주 이내 1차 반응을 목표로 합니다.
- P3 프리셋 PR은 4주 이내 리뷰 완료를 목표로 하며, 메인테이너 부재 시 지연될 수 있습니다.
- 보안 또는 CoC 제보는 공개 세부 정보 없이 먼저 메인테이너에게 알려주세요.

## Code of Conduct

이 프로젝트는 [Contributor Covenant v2.1](./CODE_OF_CONDUCT.md)을 따릅니다. 한국어/영문 CoC는 루트 `CODE_OF_CONDUCT.md`에 있으며, 브랜드 도용·비공개 디자인 자료 사용·괴롭힘 없는 협업 기준을 함께 적용합니다.

---

## License

한국어 (Korean)
- 플러그인 코드 & 문서: **MIT** 라이선스 — [`LICENSE`](./LICENSE)
- 번들 Pretendard 서체: **SIL Open Font License 1.1** — [`LICENSE-FONTS`](./LICENSE-FONTS) ([원문](https://scripts.sil.org/OFL))
- 각 프리셋의 KB 시드 레퍼런스 크레딧은 `presets/<id>/sources.json` 에서 확인 (Phase 15-9)
- Pretendard woff2 바이너리는 이 레포에 번들되지 않습니다 — 설치 시점에 `scripts/fetch-pretendard.mjs` 가 CDN 에서 내려받고, OFL 고지(`LICENSE-FONTS`)를 함께 복사합니다. **재배포 시 이 고지를 반드시 유지**해야 합니다.

English
- Plugin code & docs: **MIT** — [`LICENSE`](./LICENSE)
- Bundled Pretendard font: **SIL Open Font License 1.1** — [`LICENSE-FONTS`](./LICENSE-FONTS) (text at https://scripts.sil.org/OFL)
- Each preset's KB seed references & credits live under `presets/<id>/sources.json` (Phase 15-9)
- The Pretendard woff2 binary is **not** committed to this repo — `scripts/fetch-pretendard.mjs` fetches it from a CDN at install time, alongside the OFL notice. **Redistribution must preserve the OFL notice.**

Contributions welcome. P3 community preset 가이드는 harness 레포의 `docs/CONTRIBUTING_PRESETS.md` 에서 (Phase 13-12 이후).
