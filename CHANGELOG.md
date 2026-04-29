# Changelog

모든 주목할만한 변경 사항은 이 파일에 기록됩니다. 포맷은 [Keep a Changelog](https://keepachangelog.com/ko/1.1.0/) 를 따르며, 버전 체계는 [Semantic Versioning](https://semver.org/lang/ko/) 을 따릅니다.

사용자는 플러그인을 `/plugin marketplace add github:2000silpeed/design-ontology-plugin` → `/plugin install design-ontology` 로 설치합니다. 자세한 설치·사용은 [`README.md`](./README.md) 참고.

## Unreleased

- (아직 태그되지 않은 변경 사항을 여기 기록)

## v0.1.0 — 2026-04-20 (alpha, initial)

### ✨ Features

- `/design-start` 4단계 질문 플로우 + 자연어 한 줄 매칭 (Phase 11)
- `/design-customize` 프리셋 복사본 편집 스킬 (Phase 11)
- 설계 시스템 스킬 4종 (`design-system-{architect,implement,refactor,rebuild}`) + 대응 에이전트 4종 이식 (Phase 9)
- 15종 프리셋 카탈로그 (P0 × 5 + P1 × 5 + P2 × 5)
  - P0: `dashboard--minimal-tech`, `document-content--editorial-warm`, `commerce--editorial-warm`, `marketing-landing--bold-confident`, `conversation-copilot--minimal-tech`
  - P1: `dashboard--corporate-trust`, `monitoring-ops--minimal-tech`, `document-content--minimal-tech`, `community-feed--playful-soft`, `canvas-tool--minimal-tech`
  - P2: `marketing-landing--minimal-tech`, `commerce--bold-confident`, `conversation-copilot--editorial-warm`, `document-content--bold-confident`, `dashboard--editorial-warm`
- 스택 어댑터 2종 (Phase 10A/10B)
  - `nextjs-tailwind-shadcn` — `tailwind.config.ts` extend · `app/globals.css` CSS vars + dark mode · `components.json` · `public/fonts/PretendardVariable.woff2` (ko)
  - `raw-css-variables` — `design-system/tokens.css` + `design-system/fonts.css` + Pretendard 스캐폴드
- 한글 로케일 1급 지원 — Pretendard 번들 + `keep-all` / `tabular-nums` 가드레일
- 버전 계약 4필드 (`schema_version`, `preset_api_version`, `generated_by_harness_version`, `preview_version`)
- 매칭 엔진 coarse-bucket 출력 (High / Medium / Low — raw_score 소수점 비노출)
- 설치 오케스트레이터 — `design-system/INSTALLED.json` 기록 + idempotent 재설치 + `.ds-proposed` 충돌 파일 생성

### 📦 Chores / sync

- harness → plugin sync 파이프라인 (`scripts/sync-plugin-presets.sh` + harness CI `.github/workflows/sync-plugin.yml`)
- plugin CI validator (`.github/workflows/validate.yml`) — 두 번째 compatibility 게이트

### 📝 Docs

- `README.md` 3분 Quick Start + 프리셋 카탈로그 요약 + 어댑터 매트릭스 + 한글 지원 + 설치 후 생성 파일 + 버전 계약
- `docs/CATALOG.md` (자동 생성, `scripts/build-catalog.py` in harness) — 15종 카드 + 축 매트릭스 + Core HEX 스와치
- `docs/DEMO_SCRIPTS.md` — 한국어 3 + 영문 3 데모 시나리오
- `docs/LOCAL_DEV.md` — 로컬 이터레이션 가이드

### 🧪 Tests

- harness 측 117 passed (preset matcher 라벨 30건 · adapter round-trip · preview linter · build-catalog 5건)
- validate-presets / lint-previews 15/15 OK

### Known gaps / upcoming

- P0 선택적 정적 스크린샷 (Phase 12B) — alpha 후
- `vite-tailwind` 어댑터 공개 지원 (Phase 10C beta)
- P3 커뮤니티 기여 경로 (Phase 13-11 ~ 13-12)
- 라이프사이클 정책 운영 (Phase 15 — `catalog-health`, promote, deprecate)
