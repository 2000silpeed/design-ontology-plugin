# Preset Catalog

> Auto-generated from `presets/matrix.json` + each preset's `manifest.json` + `preview.md`. Do not edit by hand. Regenerate with `python3 scripts/build-catalog.py --output docs/CATALOG.md` in the harness repo.

The design-ontology plugin ships with a curated catalog of presets, each a complete design-system bundle (tokens, components, preview, adapter hints). Pick one, install it with `/design-start`, or browse the axis matrix below.

## At a glance

- Total presets: **20**
- Tiers: P0=5 · P1=5 · P2=5 · P3=5
- Axes: app_mode (×8) × brand_tone (×5)
- Tags in use: `ai`, `community`, `compliance`, `consumer`, `craft`, `creative`, `d2c`, `devtools`, `ecommerce`, `editorial`, `enterprise`, `fashion`, `fintech`, `ko`, `magazine`, `mobile-first`, `opinion`, `publishing`, `reading-heavy`, `reference-docs`, `saas`, `social`, `sports`, `startup`, `streetwear`, `wellness`, `writing`

## Filter axes

Use `/design-start` (4-question flow or natural-language one-liner) to pick a preset. Internally the matcher scores on these axes:

| Axis | Cardinality | Source |
|------|-------------|--------|
| `app_mode` | 8 (dashboard, document-content, marketing-landing, commerce, conversation-copilot, canvas-tool, community-feed, monitoring-ops) | matrix.json |
| `brand_tone` | 5 (minimal-tech, editorial-warm, bold-confident, playful-soft, corporate-trust) | matrix.json |
| `color_mode` | `light` / `dark` / `both` | manifest.color_modes |
| `tier` | `P0` / `P1` / `P2` / `P3` | manifest.tier |
| `tags` | open set (`ko`, `saas`, `fintech`, ...) | manifest.tags |

## Matrix — app_mode × brand_tone

| app_mode \ brand_tone | minimal-tech | editorial-warm | bold-confident | playful-soft | corporate-trust |
|---|---|---|---|---|---|
| **dashboard** | [dashboard--minimal-tech](#dashboard--minimal-tech) · `P0` | [dashboard--editorial-warm](#dashboard--editorial-warm) · `P2` | [dashboard--bold-confident](#dashboard--bold-confident) · `P3` | [dashboard--playful-soft](#dashboard--playful-soft) · `P3` | [dashboard--corporate-trust](#dashboard--corporate-trust) · `P1` |
| **document-content** | [document-content--minimal-tech](#document-content--minimal-tech) · `P1` | [document-content--editorial-warm](#document-content--editorial-warm) · `P0` | [document-content--bold-confident](#document-content--bold-confident) · `P2` | — | — |
| **marketing-landing** | [marketing-landing--minimal-tech](#marketing-landing--minimal-tech) · `P2` | [marketing-landing--editorial-warm](#marketing-landing--editorial-warm) · `P3` | [marketing-landing--bold-confident](#marketing-landing--bold-confident) · `P0` | — | — |
| **commerce** | — | [commerce--editorial-warm](#commerce--editorial-warm) · `P0` | [commerce--bold-confident](#commerce--bold-confident) · `P2` | [commerce--playful-soft](#commerce--playful-soft) · `P3` | — |
| **conversation-copilot** | [conversation-copilot--minimal-tech](#conversation-copilot--minimal-tech) · `P0` | [conversation-copilot--editorial-warm](#conversation-copilot--editorial-warm) · `P2` | — | — | [conversation-copilot--corporate-trust](#conversation-copilot--corporate-trust) · `P3` |
| **canvas-tool** | [canvas-tool--minimal-tech](#canvas-tool--minimal-tech) · `P1` | — | — | — | — |
| **community-feed** | — | — | — | [community-feed--playful-soft](#community-feed--playful-soft) · `P1` | — |
| **monitoring-ops** | [monitoring-ops--minimal-tech](#monitoring-ops--minimal-tech) · `P1` | — | — | — | — |

## Cards

Each card is derived from the preset's `manifest.json` + `preview.md`. `Core HEX` are the brand palette primaries (derived via `brand_profile.color_reference`). `⬛` / `⬜` swatches reflect perceived luminance.

### P0 · 5 preset(s)

#### `commerce--editorial-warm`

> 퍼스널컬러 기반 모바일 패션 커머스 — 에디토리얼 웜 톤, 코디/가격 비교 UX

- **tier**: `P0` · **app_mode**: `commerce` · **brand_tone**: `editorial-warm` · **default_color_mode**: `light`
- **color_modes**: `light`
- **tags**: `fashion`, `mobile-first`, `ko`
- **source_project**: `colorfit` · **owner**: `maintainer`
- **Core HEX**: _color_reference not configured — set `brand_profile.color_reference` in the source project to populate_
- **locale_pairings**: `ko` (heading=Pretendard / body=Pretendard)
- **Representative components** (top 3):
  - `primary-button` — parts: container, label, leading-icon(optional), trailing-icon(optional) | states: default, hover, active, disabled
  - `secondary-button` — parts: container, label, leading-icon(optional), trailing-icon(optional) | states: default, hover, active, disabled
  - `ghost-button` — parts: container, label, leading-icon(optional), trailing-icon(optional) | states: default, hover, active, disabled
- **추천 용도**: 퍼스널컬러 기반 모바일 패션 커머스 — 에디토리얼 웜 톤, 코디/가격 비교 UX
- **주의사항**:
  - image-derived hints는 advisory (truth source: system_spec.md, token_schema.json)
  - 이 프리셋과 맞지 않으면 `brand_tone` 축을 바꿔 재시도
- **links**: [preview.md](../presets/commerce--editorial-warm/preview.md) · [preset dir](../presets/commerce--editorial-warm/)

#### `conversation-copilot--minimal-tech`

> AI 코파일럿/대화형 워크스페이스 — 미니멀 테크 톤, chat + artifact + thread

- **tier**: `P0` · **app_mode**: `conversation-copilot` · **brand_tone**: `minimal-tech` · **default_color_mode**: `light`
- **color_modes**: `light`, `dark`
- **tags**: `ai`, `ko`
- **source_project**: `glacier` · **owner**: `maintainer`
- **Core HEX**:
  - primary: `#000080` ⬛
  - accent: `#CC7722` ⬜
  - surface_tint: `#87CEEB` ⬜
- **Typography**:
  - heading: Spoqa Han Sans Neo
  - body: Spoqa Han Sans Neo
  - mono: JetBrains Mono
  - korean: Spoqa Han Sans Neo
- **locale_pairings**: `ko` (heading=Pretendard / body=Pretendard)
- **Representative components** (top 3):
  - `primary-button` — parts: container, label, leading-icon(optional), trailing-icon(optional) | states: default, hover, active, disabled
  - `secondary-button` — parts: container, label, leading-icon(optional), trailing-icon(optional) | states: default, hover, active, disabled
  - `ghost-button` — parts: container, label, leading-icon(optional), trailing-icon(optional) | states: default, hover, active, disabled
- **추천 용도**: AI 코파일럿/대화형 워크스페이스 — 미니멀 테크 톤, chat + artifact + thread
- **주의사항**:
  - image-derived hints는 advisory (truth source: system_spec.md, token_schema.json)
  - 이 프리셋과 맞지 않으면 `brand_tone` 축을 바꿔 재시도
- **links**: [preview.md](../presets/conversation-copilot--minimal-tech/preview.md) · [preset dir](../presets/conversation-copilot--minimal-tech/)

#### `dashboard--minimal-tech`

> SaaS 팀을 위한 미니멀 테크 운영 대시보드 — 데이터 테이블·KPI·command palette 중심, 한국어 1급

- **tier**: `P0` · **app_mode**: `dashboard` · **brand_tone**: `minimal-tech` · **default_color_mode**: `light`
- **color_modes**: `light`, `dark`
- **tags**: `saas`, `ko`
- **source_project**: `orbit` · **owner**: `maintainer`
- **Core HEX**:
  - primary: `#000080` ⬛
  - accent: `#CC7722` ⬜
  - surface_tint: `#87CEEB` ⬜
- **Typography**:
  - heading: Spoqa Han Sans Neo
  - body: Spoqa Han Sans Neo
  - mono: JetBrains Mono
  - korean: Spoqa Han Sans Neo
- **locale_pairings**: `ko` (heading=Pretendard / body=Pretendard)
- **Representative components** (top 3):
  - `sidebar-nav` — parts: container, nav-item, icon(optional), label, indicator(active) | states: default, hover, active, collapsed
  - `stat-card` — parts: container, inner-content | states: default, hover, focus-visible
  - `insight-card` — parts: container, inner-content | states: default, hover, focus-visible
- **추천 용도**: SaaS 팀을 위한 미니멀 테크 운영 대시보드 — 데이터 테이블·KPI·command palette 중심, 한국어 1급
- **주의사항**:
  - image-derived hints는 advisory (truth source: system_spec.md, token_schema.json)
  - 이 프리셋과 맞지 않으면 `brand_tone` 축을 바꿔 재시도
- **links**: [preview.md](../presets/dashboard--minimal-tech/preview.md) · [preset dir](../presets/dashboard--minimal-tech/)

#### `document-content--editorial-warm`

> 작은 팀·제작자용 에디토리얼 워크스페이스 — 문서/콘텐츠 reading flow, split-pane, warm serif 페어링

- **tier**: `P0` · **app_mode**: `document-content` · **brand_tone**: `editorial-warm` · **default_color_mode**: `light`
- **color_modes**: `light`, `dark`
- **tags**: `reading-heavy`, `ko`
- **source_project**: `signal-desk` · **owner**: `maintainer`
- **Core HEX**:
  - primary: `#CC7722` ⬜
  - accent: `#FFB27F` ⬜
  - surface_tint: `#F5DEB3` ⬜
- **Typography**:
  - heading: Noto Serif KR
  - body: Pretendard
  - mono: Source Code Pro
  - korean: Pretendard
- **locale_pairings**: `ko` (heading=Pretendard / body=Lora)
- **Representative components** (top 3):
  - `autocomplete` — parts: backdrop, container, header, content, footer(optional) | states: closed, opening, open, closing
  - `hero-headline` — parts: heading-text | states: default
  - `cta-headline` — parts: heading-text | states: default
- **추천 용도**: 작은 팀·제작자용 에디토리얼 워크스페이스 — 문서/콘텐츠 reading flow, split-pane, warm serif 페어링
- **주의사항**:
  - image-derived hints는 advisory (truth source: system_spec.md, token_schema.json)
  - 이 프리셋과 맞지 않으면 `brand_tone` 축을 바꿔 재시도
- **links**: [preview.md](../presets/document-content--editorial-warm/preview.md) · [preset dir](../presets/document-content--editorial-warm/)

#### `marketing-landing--bold-confident`

> 프리미어리그 팬 허브 — 대담한 고대비 랜딩/마케팅, 팀·경기 시각 임팩트

- **tier**: `P0` · **app_mode**: `marketing-landing` · **brand_tone**: `bold-confident` · **default_color_mode**: `light`
- **color_modes**: `light`, `dark`
- **tags**: `sports`
- **source_project**: `premier-league` · **owner**: `maintainer`
- **Core HEX**:
  - primary: `#E90052` ⬛
  - accent: `#00FF85` ⬜
  - surface_tint: `#FFD700` ⬜
- **Typography**:
  - heading: Spoqa Han Sans Neo
  - body: Spoqa Han Sans Neo
  - mono: JetBrains Mono
  - korean: Spoqa Han Sans Neo
- **locale_pairings**: _none_
- **Representative components** (top 3):
  - `hero-cta-group` — parts: container, label, leading-icon(optional), trailing-icon(optional) | states: default, hover, active, disabled
  - `primary-button` — parts: container, label, leading-icon(optional), trailing-icon(optional) | states: default, hover, active, disabled
  - `hero-container` — parts: section-container, inner-max-width, content | states: default, in-view, hover
- **추천 용도**: 프리미어리그 팬 허브 — 대담한 고대비 랜딩/마케팅, 팀·경기 시각 임팩트
- **주의사항**:
  - image-derived hints는 advisory (truth source: system_spec.md, token_schema.json)
  - 이 프리셋과 맞지 않으면 `brand_tone` 축을 바꿔 재시도
- **links**: [preview.md](../presets/marketing-landing--bold-confident/preview.md) · [preset dir](../presets/marketing-landing--bold-confident/)

### P1 · 5 preset(s)

#### `canvas-tool--minimal-tech`

> 크리에이티브 팀을 위한 minimal-tech 톤 캔버스 · 레이어 · 인스펙터 도구 — keyboard-first, 한국어 1급

- **tier**: `P1` · **app_mode**: `canvas-tool` · **brand_tone**: `minimal-tech` · **default_color_mode**: `light`
- **color_modes**: `light`, `dark`
- **tags**: `creative`, `ko`
- **source_project**: `atelier` · **owner**: `maintainer`
- **Core HEX**:
  - primary: `#804AA8` ⬛
  - accent: `#FFBF00` ⬜
  - surface_tint: `#B5C7EB` ⬜
- **Typography**:
  - heading: Spoqa Han Sans Neo
  - body: Spoqa Han Sans Neo
  - mono: JetBrains Mono
  - korean: Spoqa Han Sans Neo
- **locale_pairings**: `ko` (heading=Pretendard / body=Pretendard)
- **Representative components** (top 3):
  - `layer-panel` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
  - `layer-item` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
  - `inspector-panel` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
- **추천 용도**: 크리에이티브 팀을 위한 minimal-tech 톤 캔버스 · 레이어 · 인스펙터 도구 — keyboard-first, 한국어 1급
- **주의사항**:
  - image-derived hints는 advisory (truth source: system_spec.md, token_schema.json)
  - 이 프리셋과 맞지 않으면 `brand_tone` 축을 바꿔 재시도
- **links**: [preview.md](../presets/canvas-tool--minimal-tech/preview.md) · [preset dir](../presets/canvas-tool--minimal-tech/)

#### `community-feed--playful-soft`

> 친근한 소셜 피드 · 스레드 · 프레즌스 · 알림 — playful-soft 톤, 한국어 1급

- **tier**: `P1` · **app_mode**: `community-feed` · **brand_tone**: `playful-soft` · **default_color_mode**: `light`
- **color_modes**: `light`, `dark`
- **tags**: `social`, `community`, `ko`
- **source_project**: `bloom` · **owner**: `maintainer`
- **Core HEX**:
  - primary: `#F88379` ⬜
  - accent: `#98FF98` ⬜
  - surface_tint: `#FFF8DC` ⬜
- **Typography**:
  - heading: SUIT
  - body: SUIT
  - mono: n/a
  - korean: SUIT
- **locale_pairings**: `ko` (heading=Pretendard / body=Pretendard)
- **Representative components** (top 3):
  - `feed-item` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
  - `thread-view` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
  - `comment-thread` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
- **추천 용도**: 친근한 소셜 피드 · 스레드 · 프레즌스 · 알림 — playful-soft 톤, 한국어 1급
- **주의사항**:
  - image-derived hints는 advisory (truth source: system_spec.md, token_schema.json)
  - 이 프리셋과 맞지 않으면 `brand_tone` 축을 바꿔 재시도
- **links**: [preview.md](../presets/community-feed--playful-soft/preview.md) · [preset dir](../presets/community-feed--playful-soft/)

#### `dashboard--corporate-trust`

> 기업·금융팀을 위한 corporate-trust 톤 핀테크 운영 대시보드 — 거래/잔고/컴플라이언스 콘솔, 한국어 1급

- **tier**: `P1` · **app_mode**: `dashboard` · **brand_tone**: `corporate-trust` · **default_color_mode**: `light`
- **color_modes**: `light`, `dark`
- **tags**: `fintech`, `ko`
- **source_project**: `ledger` · **owner**: `maintainer`
- **Core HEX**:
  - primary: `#003153` ⬛
  - accent: `#A97132` ⬛
  - surface_tint: `#D6EAF8` ⬜
- **Typography**:
  - heading: Pretendard
  - body: Pretendard
  - mono: IBM Plex Mono
  - korean: Pretendard
- **locale_pairings**: `ko` (heading=Pretendard / body=Pretendard)
- **Representative components** (top 3):
  - `sidebar-nav` — parts: container, nav-item, icon(optional), label, indicator(active) | states: default, hover, active, collapsed
  - `data-table` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
  - `filter-chip` — parts: container, label, input-area, helper-text(optional), leading-icon(optional) | states: default, focus, filled, error
- **추천 용도**: 기업·금융팀을 위한 corporate-trust 톤 핀테크 운영 대시보드 — 거래/잔고/컴플라이언스 콘솔, 한국어 1급
- **주의사항**:
  - image-derived hints는 advisory (truth source: system_spec.md, token_schema.json)
  - 이 프리셋과 맞지 않으면 `brand_tone` 축을 바꿔 재시도
- **links**: [preview.md](../presets/dashboard--corporate-trust/preview.md) · [preset dir](../presets/dashboard--corporate-trust/)

#### `document-content--minimal-tech`

> 개발자용 API 레퍼런스 · 기술 문서 — TOC + article + code block + callout, 한국어 1급

- **tier**: `P1` · **app_mode**: `document-content` · **brand_tone**: `minimal-tech` · **default_color_mode**: `light`
- **color_modes**: `light`, `dark`
- **tags**: `reference-docs`, `devtools`, `ko`
- **source_project**: `lattice` · **owner**: `maintainer`
- **Core HEX**:
  - primary: `#5A4FCF` ⬛
  - accent: `#2A52BE` ⬛
  - surface_tint: `#E6E6FA` ⬜
- **Typography**:
  - heading: Spoqa Han Sans Neo
  - body: Spoqa Han Sans Neo
  - mono: JetBrains Mono
  - korean: Spoqa Han Sans Neo
- **locale_pairings**: `ko` (heading=Pretendard / body=Pretendard)
- **Representative components** (top 3):
  - `article-body` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
  - `prose-block` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
  - `table-of-contents` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
- **추천 용도**: 개발자용 API 레퍼런스 · 기술 문서 — TOC + article + code block + callout, 한국어 1급
- **주의사항**:
  - image-derived hints는 advisory (truth source: system_spec.md, token_schema.json)
  - 이 프리셋과 맞지 않으면 `brand_tone` 축을 바꿔 재시도
- **links**: [preview.md](../presets/document-content--minimal-tech/preview.md) · [preset dir](../presets/document-content--minimal-tech/)

#### `monitoring-ops--minimal-tech`

> SRE/DevOps 실시간 observability 콘솔 — metric/alert/trace, 다크 기본, 한국어 1급

- **tier**: `P1` · **app_mode**: `monitoring-ops` · **brand_tone**: `minimal-tech` · **default_color_mode**: `dark`
- **color_modes**: `light`, `dark`
- **tags**: `devtools`, `ko`
- **source_project**: `pulse` · **owner**: `maintainer`
- **Core HEX**:
  - primary: `#007FFF` ⬛
  - accent: `#50C878` ⬜
  - surface_tint: `#D6EAF8` ⬜
- **Typography**:
  - heading: Spoqa Han Sans Neo
  - body: Spoqa Han Sans Neo
  - mono: JetBrains Mono
  - korean: Spoqa Han Sans Neo
- **locale_pairings**: `ko` (heading=Pretendard / body=Pretendard)
- **Representative components** (top 3):
  - `inline-alert` — parts: container, icon, message, action(optional), close-button(optional) | states: info, success, warning, danger
  - `chart-container` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
  - `chart-tooltip` — parts: backdrop, container, header, content, footer(optional) | states: closed, opening, open, closing
- **추천 용도**: SRE/DevOps 실시간 observability 콘솔 — metric/alert/trace, 다크 기본, 한국어 1급
- **주의사항**:
  - image-derived hints는 advisory (truth source: system_spec.md, token_schema.json)
  - 이 프리셋과 맞지 않으면 `brand_tone` 축을 바꿔 재시도
- **links**: [preview.md](../presets/monitoring-ops--minimal-tech/preview.md) · [preset dir](../presets/monitoring-ops--minimal-tech/)

### P2 · 5 preset(s)

#### `commerce--bold-confident`

> 젊은 B2C 커머스 — bold-confident 톤 드롭·제품 그리드·장바구니·체크아웃, 한국어 1급

- **tier**: `P2` · **app_mode**: `commerce` · **brand_tone**: `bold-confident` · **default_color_mode**: `light`
- **color_modes**: `light`, `dark`
- **tags**: `ecommerce`, `streetwear`, `ko`
- **source_project**: `drop` · **owner**: `maintainer`
- **Core HEX**:
  - primary: `#BD2E4A` ⬛
  - accent: `#6C3BAA` ⬛
  - surface_tint: `#F3E5AB` ⬜
- **Typography**:
  - heading: Spoqa Han Sans Neo
  - body: Wanted Sans
  - mono: JetBrains Mono
  - korean: Wanted Sans
- **locale_pairings**: `ko` (heading=Pretendard / body=Pretendard)
- **Representative components** (top 3):
  - `product-detail` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
  - `quick-view-modal` — parts: backdrop, container, header, content, footer(optional) | states: closed, opening, open, closing
  - `product-grid` — parts: grid-container | states: default
- **추천 용도**: 젊은 B2C 커머스 — bold-confident 톤 드롭·제품 그리드·장바구니·체크아웃, 한국어 1급
- **주의사항**:
  - image-derived hints는 advisory (truth source: system_spec.md, token_schema.json)
  - 이 프리셋과 맞지 않으면 `brand_tone` 축을 바꿔 재시도
- **links**: [preview.md](../presets/commerce--bold-confident/preview.md) · [preset dir](../presets/commerce--bold-confident/)

#### `conversation-copilot--editorial-warm`

> writing/editorial AI copilot — editorial-warm 톤, chat·prompt·artifact(draft)·thread·composer, 차분한 warm neutral + serif-ish pairing, 한국어 1급

- **tier**: `P2` · **app_mode**: `conversation-copilot` · **brand_tone**: `editorial-warm` · **default_color_mode**: `light`
- **color_modes**: `light`, `dark`
- **tags**: `writing`, `editorial`, `ko`
- **source_project**: `quill` · **owner**: `maintainer`
- **Core HEX**:
  - primary: `#964F4C` ⬛
  - accent: `#8A9A5B` ⬜
  - surface_tint: `#EEDC82` ⬜
- **Typography**:
  - heading: Noto Serif KR
  - body: Pretendard
  - mono: n/a
  - korean: Pretendard
- **locale_pairings**: `ko` (heading=Pretendard / body=Pretendard)
- **Representative components** (top 3):
  - `message-artifact` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
  - `prompt-composer` — parts: container, label, input-area, helper-text(optional), leading-icon(optional) | states: default, focus, filled, error
  - `chat-message` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
- **추천 용도**: writing/editorial AI copilot — editorial-warm 톤, chat·prompt·artifact(draft)·thread·composer, 차분한 warm neutral + serif-ish pairing, 한국어 1급
- **주의사항**:
  - image-derived hints는 advisory (truth source: system_spec.md, token_schema.json)
  - 이 프리셋과 맞지 않으면 `brand_tone` 축을 바꿔 재시도
- **links**: [preview.md](../presets/conversation-copilot--editorial-warm/preview.md) · [preset dir](../presets/conversation-copilot--editorial-warm/)

#### `dashboard--editorial-warm`

> editorial-warm 운영/큐레이션 대시보드 — sidebar-nav · data-table · kpi-card · filter-chip · editorial-calendar · curation-queue · publishing-pipeline, warm neutral + serif heading + muted accent, 한국어 1급

- **tier**: `P2` · **app_mode**: `dashboard` · **brand_tone**: `editorial-warm` · **default_color_mode**: `light`
- **color_modes**: `light`, `dark`
- **tags**: `editorial`, `publishing`, `ko`
- **source_project**: `curator` · **owner**: `maintainer`
- **Core HEX**:
  - primary: `#614051` ⬛
  - accent: `#FADA5E` ⬜
  - surface_tint: `#F9C0C4` ⬜
- **Typography**:
  - heading: Noto Serif KR
  - body: Pretendard
  - mono: Fira Code
  - korean: Pretendard
- **locale_pairings**: `ko` (heading=Pretendard / body=Pretendard)
- **Representative components** (top 3):
  - `curation-queue` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
  - `archive-shelf` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
  - `issue-planner` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
- **추천 용도**: editorial-warm 운영/큐레이션 대시보드 — sidebar-nav · data-table · kpi-card · filter-chip · editorial-calendar · curation-queue · publishing-pipeline, warm neutral + serif heading + muted accent, 한국어 1급
- **주의사항**:
  - image-derived hints는 advisory (truth source: system_spec.md, token_schema.json)
  - 이 프리셋과 맞지 않으면 `brand_tone` 축을 바꿔 재시도
- **links**: [preview.md](../presets/dashboard--editorial-warm/preview.md) · [preset dir](../presets/dashboard--editorial-warm/)

#### `document-content--bold-confident`

> bold-confident magazine/opinion long-form — saturated primary + high-contrast + impact typography, article · TOC · pull-quote · masthead, 한국어 1급

- **tier**: `P2` · **app_mode**: `document-content` · **brand_tone**: `bold-confident` · **default_color_mode**: `light`
- **color_modes**: `light`, `dark`
- **tags**: `magazine`, `opinion`, `ko`
- **source_project**: `broadside` · **owner**: `maintainer`
- **Core HEX**:
  - primary: `#0F4C81` ⬛
  - accent: `#CC142F` ⬛
  - surface_tint: `#F2552C` ⬛
- **Typography**:
  - heading: Pretendard
  - body: Pretendard
  - mono: n/a
  - korean: Pretendard
- **locale_pairings**: `ko` (heading=Pretendard / body=Pretendard)
- **Representative components** (top 3):
  - `feature-article` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
  - `reading-progress-bar` — parts: container, icon, message, action(optional), close-button(optional) | states: info, success, warning, danger
  - `article-body` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
- **추천 용도**: bold-confident magazine/opinion long-form — saturated primary + high-contrast + impact typography, article · TOC · pull-quote · masthead, 한국어 1급
- **주의사항**:
  - image-derived hints는 advisory (truth source: system_spec.md, token_schema.json)
  - 이 프리셋과 맞지 않으면 `brand_tone` 축을 바꿔 재시도
- **links**: [preview.md](../presets/document-content--bold-confident/preview.md) · [preset dir](../presets/document-content--bold-confident/)

#### `marketing-landing--minimal-tech`

> B2B/SaaS 팀을 위한 minimal-tech 톤 마케팅 랜딩 — hero·feature·pricing·social proof·testimonial·faq·cta, 한국어 1급

- **tier**: `P2` · **app_mode**: `marketing-landing` · **brand_tone**: `minimal-tech` · **default_color_mode**: `light`
- **color_modes**: `light`, `dark`
- **tags**: `saas`, `devtools`, `ko`
- **source_project**: `beacon` · **owner**: `maintainer`
- **Core HEX**:
  - primary: `#01889F` ⬛
  - accent: `#DAA520` ⬜
  - surface_tint: `#B0E0E6` ⬜
- **Typography**:
  - heading: Spoqa Han Sans Neo
  - body: Spoqa Han Sans Neo
  - mono: JetBrains Mono
  - korean: Spoqa Han Sans Neo
- **locale_pairings**: `ko` (heading=Pretendard / body=Pretendard)
- **Representative components** (top 3):
  - `hero-cta-group` — parts: container, label, leading-icon(optional), trailing-icon(optional) | states: default, hover, active, disabled
  - `primary-button` — parts: container, label, leading-icon(optional), trailing-icon(optional) | states: default, hover, active, disabled
  - `hero-container` — parts: section-container, inner-max-width, content | states: default, in-view, hover
- **추천 용도**: B2B/SaaS 팀을 위한 minimal-tech 톤 마케팅 랜딩 — hero·feature·pricing·social proof·testimonial·faq·cta, 한국어 1급
- **주의사항**:
  - image-derived hints는 advisory (truth source: system_spec.md, token_schema.json)
  - 이 프리셋과 맞지 않으면 `brand_tone` 축을 바꿔 재시도
- **links**: [preview.md](../presets/marketing-landing--minimal-tech/preview.md) · [preset dir](../presets/marketing-landing--minimal-tech/)

### P3 · 5 preset(s)

#### `commerce--playful-soft`

> friendly D2C craft snack commerce — playful-soft 톤 warm pastel consumer commerce, product-grid · rounded product-card · variant-chip · gentle add-to-cart · cart-drawer · soft checkout, 한국어 1급

- **tier**: `P3` · **app_mode**: `commerce` · **brand_tone**: `playful-soft` · **default_color_mode**: `light`
- **color_modes**: `light`, `dark`
- **tags**: `consumer`, `d2c`, `craft`, `ko`
- **source_project**: `orchard` · **owner**: `@alice-external`
- **Core HEX**:
  - primary: `#F7CAC9` ⬜
  - accent: `#E9967A` ⬜
  - surface_tint: `#FFEBCD` ⬜
- **Typography**:
  - heading: Nunito
  - body: Nunito
  - mono: n/a
  - korean: SUIT
- **locale_pairings**: `ko` (heading=Pretendard / body=Pretendard)
- **Representative components** (top 3):
  - `product-detail` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
  - `quick-view-modal` — parts: backdrop, container, header, content, footer(optional) | states: closed, opening, open, closing
  - `product-grid` — parts: grid-container | states: default
- **추천 용도**: friendly D2C craft snack commerce — playful-soft 톤 warm pastel consumer commerce, product-grid · rounded product-card · variant-chip · gentle add-to-cart · cart-drawer · soft checkout, 한국어 1급
- **주의사항**:
  - image-derived hints는 advisory (truth source: system_spec.md, token_schema.json)
  - 이 프리셋과 맞지 않으면 `brand_tone` 축을 바꿔 재시도
- **links**: [preview.md](../presets/commerce--playful-soft/preview.md) · [preset dir](../presets/commerce--playful-soft/)

#### `conversation-copilot--corporate-trust`

> 금융·보험 enterprise AI 챗봇 builder — conversation-copilot--corporate-trust 톤, workspace + thread + chat + compliance-artifact + audit-trail + policy-check + citation, super-sonic blue + copper + powder blue palette, 규제·감사 맥락 한국어 1급

- **tier**: `P3` · **app_mode**: `conversation-copilot` · **brand_tone**: `corporate-trust` · **default_color_mode**: `light`
- **color_modes**: `light`, `dark`
- **tags**: `fintech`, `enterprise`, `compliance`, `ko`
- **source_project**: `mercer` · **owner**: `@carol-external`
- **Core HEX**:
  - primary: `#0071A8` ⬛
  - accent: `#B87333` ⬛
  - surface_tint: `#B0E0E6` ⬜
- **Typography**:
  - heading: Pretendard
  - body: Pretendard
  - mono: IBM Plex Mono
  - korean: Pretendard
- **locale_pairings**: `ko` (heading=Pretendard / body=Pretendard)
- **Representative components** (top 3):
  - `message-artifact` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
  - `chat-message` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
  - `chat-thread` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
- **추천 용도**: 금융·보험 enterprise AI 챗봇 builder — conversation-copilot--corporate-trust 톤, workspace + thread + chat + compliance-artifact + audit-trail + policy-check + citation, super-sonic blue + copper + powder blue palette, 규제·감사 맥락 한국어 1급
- **주의사항**:
  - image-derived hints는 advisory (truth source: system_spec.md, token_schema.json)
  - 이 프리셋과 맞지 않으면 `brand_tone` 축을 바꿔 재시도
- **links**: [preview.md](../presets/conversation-copilot--corporate-trust/preview.md) · [preset dir](../presets/conversation-copilot--corporate-trust/)

#### `dashboard--bold-confident`

> B2C 스타트업 운영 대시보드 — bold-confident 톤 vivid 팔레트, 한국어 1급

- **tier**: `P3` · **app_mode**: `dashboard` · **brand_tone**: `bold-confident` · **default_color_mode**: `light`
- **color_modes**: `light`, `dark`
- **tags**: `saas`, `startup`, `ko`
- **source_project**: `lattice-dash` · **owner**: `@maintainer-dogfood`
- **Core HEX**:
  - primary: `#5F4B8B` ⬛
  - accent: `#F5DF4D` ⬜
  - surface_tint: `#FFD7A0` ⬜
- **Typography**:
  - heading: Spoqa Han Sans Neo
  - body: Spoqa Han Sans Neo
  - mono: JetBrains Mono
  - korean: Spoqa Han Sans Neo
- **locale_pairings**: `ko` (heading=Pretendard / body=Pretendard)
- **Representative components** (top 3):
  - `activation-funnel` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
  - `experiment-panel` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
  - `goal-tracker` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
- **추천 용도**: B2C 스타트업 운영 대시보드 — bold-confident 톤 vivid 팔레트, 한국어 1급
- **주의사항**:
  - image-derived hints는 advisory (truth source: system_spec.md, token_schema.json)
  - 이 프리셋과 맞지 않으면 `brand_tone` 축을 바꿔 재시도
- **links**: [preview.md](../presets/dashboard--bold-confident/preview.md) · [preset dir](../presets/dashboard--bold-confident/)

#### `dashboard--playful-soft`

> consumer wellness/habit admin — playful-soft 톤 pastel 팔레트, 한국어 1급

- **tier**: `P3` · **app_mode**: `dashboard` · **brand_tone**: `playful-soft` · **default_color_mode**: `light`
- **color_modes**: `light`, `dark`
- **tags**: `wellness`, `consumer`, `ko`
- **source_project**: `meadow` · **owner**: `@maintainer-dogfood`
- **Core HEX**:
  - primary: `#8E9AF1` ⬜
  - accent: `#FFDAB9` ⬜
  - surface_tint: `#E0B0FF` ⬜
- **Typography**:
  - heading: Noto Sans KR
  - body: Noto Sans KR
  - mono: Fira Code
  - korean: Noto Sans KR
- **locale_pairings**: `ko` (heading=Pretendard / body=Pretendard)
- **Representative components** (top 3):
  - `dashboard-card` — parts: container, inner-content | states: default, hover, focus-visible
  - `streak-indicator` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
  - `habit-calendar` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
- **추천 용도**: consumer wellness/habit admin — playful-soft 톤 pastel 팔레트, 한국어 1급
- **주의사항**:
  - image-derived hints는 advisory (truth source: system_spec.md, token_schema.json)
  - 이 프리셋과 맞지 않으면 `brand_tone` 축을 바꿔 재시도
- **links**: [preview.md](../presets/dashboard--playful-soft/preview.md) · [preset dir](../presets/dashboard--playful-soft/)

#### `marketing-landing--editorial-warm`

> 독립 뉴스레터·매거진 발행인용 editorial-warm 톤 마케팅 랜딩 — hero + featured issue + issue archive + subscribe pricing + testimonial + author profile + faq + cta, warm ochre + rust + wheat palette, reading-first, 한국어 1급

- **tier**: `P3` · **app_mode**: `marketing-landing` · **brand_tone**: `editorial-warm` · **default_color_mode**: `light`
- **color_modes**: `light`, `dark`
- **tags**: `publishing`, `editorial`, `reading-heavy`, `ko`
- **source_project**: `loom` · **owner**: `@bob-external`
- **Core HEX**:
  - primary: `#CB9D06` ⬜
  - accent: `#B7410E` ⬛
  - surface_tint: `#F5DEB3` ⬜
- **Typography**:
  - heading: Noto Serif KR
  - body: Pretendard
  - mono: n/a
  - korean: Pretendard
- **locale_pairings**: `ko` (heading=Pretendard / body=Pretendard)
- **Representative components** (top 3):
  - `hero-cta-group` — parts: container, label, leading-icon(optional), trailing-icon(optional) | states: default, hover, active, disabled
  - `cover-story` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
  - `drop-banner` — parts: container, header, content-area, footer(optional), action(optional) | states: default, loading, empty, error
- **추천 용도**: 독립 뉴스레터·매거진 발행인용 editorial-warm 톤 마케팅 랜딩 — hero + featured issue + issue archive + subscribe pricing + testimonial + author profile + faq + cta, warm ochre + rust + wheat palette, reading-first, 한국어 1급
- **주의사항**:
  - image-derived hints는 advisory (truth source: system_spec.md, token_schema.json)
  - 이 프리셋과 맞지 않으면 `brand_tone` 축을 바꿔 재시도
- **links**: [preview.md](../presets/marketing-landing--editorial-warm/preview.md) · [preset dir](../presets/marketing-landing--editorial-warm/)

## KB Sources & Credits

각 프리셋은 공개 디자인 시스템 / 매거진 / 커머스 레퍼런스를 KB 시드로 기록합니다. 아래는 `presets/<id>/sources.json` 에서 집계한 원본 참조 링크입니다.

### Per-preset seed index

| Preset | Seeds | Kinds |
|---|---|---|
| [`canvas-tool--minimal-tech`](../presets/canvas-tool--minimal-tech/sources.json) | 6 | design-system=2 · visual-reference=4 |
| [`commerce--bold-confident`](../presets/commerce--bold-confident/sources.json) | 6 | visual-reference=6 |
| [`commerce--editorial-warm`](../presets/commerce--editorial-warm/sources.json) | 3 | visual-reference=3 |
| [`commerce--playful-soft`](../presets/commerce--playful-soft/sources.json) | 5 | visual-reference=5 |
| [`community-feed--playful-soft`](../presets/community-feed--playful-soft/sources.json) | 5 | visual-reference=5 |
| [`conversation-copilot--corporate-trust`](../presets/conversation-copilot--corporate-trust/sources.json) | 5 | design-system=4 · reference-docs=1 |
| [`conversation-copilot--editorial-warm`](../presets/conversation-copilot--editorial-warm/sources.json) | 6 | design-system=2 · visual-reference=4 |
| [`conversation-copilot--minimal-tech`](../presets/conversation-copilot--minimal-tech/sources.json) | 3 | design-system=1 · visual-reference=2 |
| [`dashboard--bold-confident`](../presets/dashboard--bold-confident/sources.json) | 6 | design-system=6 |
| [`dashboard--corporate-trust`](../presets/dashboard--corporate-trust/sources.json) | 4 | design-system=4 |
| [`dashboard--editorial-warm`](../presets/dashboard--editorial-warm/sources.json) | 6 | design-system=2 · visual-reference=4 |
| [`dashboard--minimal-tech`](../presets/dashboard--minimal-tech/sources.json) | 3 | design-system=3 |
| [`dashboard--playful-soft`](../presets/dashboard--playful-soft/sources.json) | 6 | design-system=2 · visual-reference=4 |
| [`document-content--bold-confident`](../presets/document-content--bold-confident/sources.json) | 6 | visual-reference=6 |
| [`document-content--editorial-warm`](../presets/document-content--editorial-warm/sources.json) | 4 | article=1 · design-system=2 · visual-reference=1 |
| [`document-content--minimal-tech`](../presets/document-content--minimal-tech/sources.json) | 4 | reference-docs=4 |
| [`marketing-landing--bold-confident`](../presets/marketing-landing--bold-confident/sources.json) | 3 | visual-reference=3 |
| [`marketing-landing--editorial-warm`](../presets/marketing-landing--editorial-warm/sources.json) | 5 | article=4 · design-system=1 |
| [`marketing-landing--minimal-tech`](../presets/marketing-landing--minimal-tech/sources.json) | 5 | design-system=3 · visual-reference=2 |
| [`monitoring-ops--minimal-tech`](../presets/monitoring-ops--minimal-tech/sources.json) | 4 | design-system=4 |

### Aggregated references

| Source | Kind | Referenced by |
|---|---|---|
| [Notion AI](https://www.notion.so) | `design-system` | 4+ presets — `conversation-copilot--editorial-warm`, `dashboard--editorial-warm`, `dashboard--minimal-tech`, `dashboard--playful-soft` |
| [Substack](https://substack.com) | `visual-reference` | 3+ presets — `conversation-copilot--editorial-warm`, `dashboard--editorial-warm`, `marketing-landing--editorial-warm` |
| [29CM](https://www.29cm.co.kr) | `visual-reference` | 2+ presets — `commerce--bold-confident`, `commerce--editorial-warm` |
| [Ghost](https://ghost.org) | `design-system` | 2+ presets — `dashboard--editorial-warm`, `marketing-landing--editorial-warm` |
| [Linear](https://linear.app) | `design-system` | 2+ presets — `dashboard--minimal-tech`, `marketing-landing--minimal-tech` |
| [Musinsa](https://www.musinsa.com) | `visual-reference` | 2+ presets — `commerce--bold-confident`, `commerce--editorial-warm` |
| [SSENSE](https://www.ssense.com) | `visual-reference` | 2+ presets — `commerce--bold-confident`, `commerce--editorial-warm` |
| [Stripe](https://stripe.com) | `design-system` | 2+ presets — `dashboard--corporate-trust`, `marketing-landing--minimal-tech` |
| [Anthropic](https://www.anthropic.com/index) | `design-system` | `conversation-copilot--minimal-tech` |
| [Anthropic Claude for Enterprise](https://www.anthropic.com/enterprise) | `design-system` | `conversation-copilot--corporate-trust` |
| [Appsmith](https://www.appsmith.com) | `design-system` | `dashboard--bold-confident` |
| [Are.na](https://www.are.na) | `visual-reference` | `community-feed--playful-soft` |
| [Bluesky](https://bsky.app) | `visual-reference` | `community-feed--playful-soft` |
| [Brex](https://www.brex.com) | `design-system` | `dashboard--corporate-trust` |
| [Buttondown](https://buttondown.com) | `visual-reference` | `dashboard--editorial-warm` |
| [Cal.com](https://cal.com) | `design-system` | `dashboard--playful-soft` |
| [Calm](https://www.calm.com) | `visual-reference` | `dashboard--playful-soft` |
| [Caraway](https://www.caraway.com) | `visual-reference` | `commerce--playful-soft` |
| [ChatGPT](https://chat.openai.com) | `visual-reference` | `conversation-copilot--minimal-tech` |
| [ChatGPT Enterprise](https://openai.com/chatgpt/enterprise) | `design-system` | `conversation-copilot--corporate-trust` |
| [Claude](https://claude.ai) | `visual-reference` | `conversation-copilot--minimal-tech` |
| [Datadog](https://www.datadoghq.com) | `design-system` | `monitoring-ops--minimal-tech` |
| [Every](https://every.to) | `article` | `marketing-landing--editorial-warm` |
| [Excalidraw](https://excalidraw.com) | `visual-reference` | `canvas-tool--minimal-tech` |
| [FIFA](https://www.fifa.com) | `visual-reference` | `marketing-landing--bold-confident` |
| [Figma](https://www.figma.com) | `design-system` | `canvas-tool--minimal-tech` |
| [Finch](https://www.finchapp.com) | `visual-reference` | `dashboard--playful-soft` |
| [Flo](https://flo.health) | `visual-reference` | `dashboard--playful-soft` |
| [Framer](https://www.framer.com) | `design-system` | `canvas-tool--minimal-tech` |
| [Ghost Design](https://ghost.org/design) | `design-system` | `document-content--editorial-warm` |
| [Grafana](https://grafana.com) | `design-system` | `monitoring-ops--minimal-tech` |
| [Graza](https://graza.co) | `visual-reference` | `commerce--playful-soft` |
| [Headspace](https://www.headspace.com) | `visual-reference` | `dashboard--playful-soft` |
| [Height](https://height.app) | `design-system` | `dashboard--minimal-tech` |
| [Honeycomb](https://www.honeycomb.io) | `design-system` | `monitoring-ops--minimal-tech` |
| [Intercom Fin](https://www.intercom.com/fin) | `design-system` | `conversation-copilot--corporate-trust` |
| [Jasper](https://www.jasper.ai) | `visual-reference` | `conversation-copilot--editorial-warm` |
| [Kith](https://kith.com) | `visual-reference` | `commerce--bold-confident` |
| [Lex](https://lex.page) | `design-system` | `conversation-copilot--editorial-warm` |
| [Linear Docs](https://linear.app/docs) | `reference-docs` | `document-content--minimal-tech` |
| [Magic Spoon](https://magicspoon.com) | `visual-reference` | `commerce--playful-soft` |
| [Mastodon](https://joinmastodon.org) | `visual-reference` | `community-feed--playful-soft` |
| [MDN Web Docs](https://developer.mozilla.org) | `reference-docs` | `document-content--minimal-tech` |
| [Medium](https://medium.com) | `visual-reference` | `dashboard--editorial-warm` |
| [Medium Design](https://medium.design) | `design-system` | `document-content--editorial-warm` |
| [Mercury](https://mercury.com) | `design-system` | `dashboard--corporate-trust` |
| [Mixpanel](https://mixpanel.com) | `design-system` | `dashboard--bold-confident` |
| [NBA](https://www.nba.com) | `visual-reference` | `marketing-landing--bold-confident` |
| [Nike](https://www.nike.com) | `visual-reference` | `commerce--bold-confident` |
| [NY Times Magazine](https://www.nytimes.com) | `visual-reference` | `document-content--bold-confident` |
| [NYT Design Spotlight](https://www.nytimes.com/spotlight/design) | `article` | `document-content--editorial-warm` |
| [Olipop](https://drinkolipop.com) | `visual-reference` | `commerce--playful-soft` |
| [Pitchfork](https://pitchfork.com) | `visual-reference` | `document-content--bold-confident` |
| [Plausible](https://plausible.io) | `design-system` | `dashboard--bold-confident` |
| [Poppi](https://drinkpoppi.com) | `visual-reference` | `commerce--playful-soft` |
| [PostHog](https://posthog.com) | `design-system` | `dashboard--bold-confident` |
| [Premier League](https://www.premierleague.com) | `visual-reference` | `marketing-landing--bold-confident` |
| [Prometheus](https://prometheus.io) | `design-system` | `monitoring-ops--minimal-tech` |
| [Railway](https://railway.app) | `visual-reference` | `marketing-landing--minimal-tech` |
| [Ramp](https://ramp.com) | `design-system` | `dashboard--corporate-trust` |
| [Readwise](https://readwise.io) | `visual-reference` | `dashboard--editorial-warm` |
| [Readwise](https://www.readwise.io) | `visual-reference` | `document-content--editorial-warm` |
| [Retool](https://retool.com) | `design-system` | `dashboard--bold-confident` |
| [Rive](https://rive.app) | `visual-reference` | `canvas-tool--minimal-tech` |
| [Salesforce Einstein](https://www.salesforce.com/products/einstein/overview) | `design-system` | `conversation-copilot--corporate-trust` |
| [Spline](https://spline.design) | `visual-reference` | `canvas-tool--minimal-tech` |
| [Stratechery](https://stratechery.com) | `article` | `marketing-landing--editorial-warm` |
| [Stripe Dialog](https://stripe.com/docs/dialog) | `reference-docs` | `conversation-copilot--corporate-trust` |
| [Stripe Docs](https://docs.stripe.com) | `reference-docs` | `document-content--minimal-tech` |
| [Stripe Radar](https://stripe.com/radar) | `design-system` | `dashboard--bold-confident` |
| [Sudowrite](https://www.sudowrite.com) | `visual-reference` | `conversation-copilot--editorial-warm` |
| [Supabase](https://supabase.com) | `visual-reference` | `marketing-landing--minimal-tech` |
| [Supreme](https://www.supremenewyork.com) | `visual-reference` | `commerce--bold-confident` |
| [The Atlantic](https://www.theatlantic.com) | `visual-reference` | `document-content--bold-confident` |
| [The Guardian](https://www.theguardian.com) | `visual-reference` | `document-content--bold-confident` |
| [The New Yorker](https://www.newyorker.com) | `visual-reference` | `document-content--bold-confident` |
| [The Verge Newsletters](https://www.theverge.com/newsletters) | `article` | `marketing-landing--editorial-warm` |
| [Threads](https://www.threads.net) | `visual-reference` | `community-feed--playful-soft` |
| [tldraw](https://www.tldraw.com) | `visual-reference` | `canvas-tool--minimal-tech` |
| [Tumblr](https://www.tumblr.com) | `visual-reference` | `community-feed--playful-soft` |
| [Ulysses](https://ulysses.app) | `visual-reference` | `conversation-copilot--editorial-warm` |
| [Vercel Docs](https://vercel.com/docs) | `reference-docs` | `document-content--minimal-tech` |
| [Vercel Marketing](https://vercel.com) | `design-system` | `marketing-landing--minimal-tech` |
| [Vice](https://www.vice.com) | `visual-reference` | `document-content--bold-confident` |

### Bundled fonts

- **Pretendard Variable** — SIL OFL 1.1 © Kil Hyung-jin ([orioncactus/pretendard](https://github.com/orioncactus/pretendard) · [OFL text](https://scripts.sil.org/OFL)) — runtime fetch via `scripts/fetch-pretendard.mjs`, not bundled in the repo. Redistribution must preserve the OFL notice ([`LICENSE-FONTS`](../LICENSE-FONTS)).
- **Inter** — SIL OFL 1.1 (Google Fonts / [rsms/inter](https://rsms.me/inter/)) — default Latin heading/body.
- **JetBrains Mono** — SIL OFL 1.1 ([JetBrains/JetBrainsMono](https://github.com/JetBrains/JetBrainsMono)) — mono pairing when selected.
