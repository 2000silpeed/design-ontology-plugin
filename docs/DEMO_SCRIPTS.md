# Demo Scripts

Six end-to-end demo scenarios for the `design-ontology` plugin — three in Korean, three in English. Each scenario documents the **free-text input**, the **expected matcher output**, the **install command**, and a **text preview of what lands in the target repo**.

No GIFs or videos in this file. When screencasting (Phase 14-5 follow-up), use these as the shooting script.

Each scenario assumes the plugin has been installed:

```bash
/plugin marketplace add github:2000silpeed/design-ontology-plugin
/plugin install design-ontology
```

Time budget per scenario: **2–3 minutes** (question flow + install + one round of `/design-system-architect`).

---

## 한국어 시나리오

### 🇰🇷 Demo 1 — 한국어 SaaS 대시보드 (`dashboard--minimal-tech`)

**상황**: B2B SaaS 팀이 새 관리자 콘솔을 만들려 합니다. Next + Tailwind + shadcn 이 이미 세팅된 레포.

**입력 (자연어 한 줄)**:
```
/design-start "한국어 SaaS 관리자 대시보드, 미니멀 테크, light/dark 둘 다, Next+shadcn, 한글 UI"
```

**예상 매칭 출력**:
```
1. ⭐ dashboard--minimal-tech  [High]
   · SaaS 팀을 위한 미니멀 테크 운영 대시보드 — 데이터 테이블·KPI·command palette 중심, 한국어 1급
   · color_modes: light, dark  |  tags: saas, ko

2. ◎ dashboard--corporate-trust  [Medium]
   · 기업·금융팀을 위한 corporate-trust 톤 핀테크 운영 대시보드
   · tags: fintech, ko

3. ◎ monitoring-ops--minimal-tech  [Medium]
   · SRE/DevOps 실시간 observability 콘솔
   · tags: devtools, ko

[인라인 프리뷰]
  primary:  #000080 ⬛
  accent:   #CC7722 ⬜
  surface:  #87CEEB ⬜
  Typography: Pretendard (heading+body) / JetBrains Mono (code)
  대표 컴포넌트: sidebar-nav · stat-card · insight-card
```

**설치**: `Y` → 다음이 실행됩니다.
```bash
design-ontology install-preset \
  --preset-id dashboard--minimal-tech \
  --target-repo "$(pwd)" \
  --adapter nextjs-tailwind-shadcn \
  --color-mode light --locale ko --json
```

**결과 요약**:
```
✅ design-ontology 프리셋 설치 완료
   preset:     dashboard--minimal-tech  (preset_api v1.0.0)
   adapter:    nextjs-tailwind-shadcn@0.1.0
   color_mode: light  /  locale: ko
   파일:       created=6 merged=2 overwritten=0 proposed=1

   생성: design-system/{INSTALLED.json, manifest.json, blueprint/*, components/*}
         public/fonts/PretendardVariable.woff2
   병합: tailwind.config.ts (theme.extend) / app/globals.css (CSS vars)
   제안: components.json.ds-proposed  ← 기존 components.json 감지, 수동 머지
```

---

### 🇰🇷 Demo 2 — AI 글쓰기 코파일럿 (`conversation-copilot--editorial-warm`)

**상황**: 한국어 뉴스레터 작가가 AI 글쓰기 도구를 만들려 합니다. 차분한 editorial 톤, 다크 선호, Vite 레포.

**입력**:
```
/design-start "AI 글쓰기 코파일럿, 차분하고 editorial, 뉴스레터 드래프트, 다크 기본, Vite 쓰고 있어요, 한글"
```

**예상 매칭 출력**:
```
1. ⭐ conversation-copilot--editorial-warm  [High]
   · writing/editorial AI copilot — chat·prompt·artifact(draft)·thread·composer, 차분한 warm neutral + serif-ish pairing, 한국어 1급
   · color_modes: light, dark  |  tags: writing, editorial, ko

2. ◎ conversation-copilot--minimal-tech  [Medium]
   · AI 코파일럿/대화형 워크스페이스 — 미니멀 테크 톤
   · tags: ai, ko
```

> ⚠️  Vite 어댑터(`vite-tailwind`)는 beta — 공개 지원 예정이므로 alpha 기간에는 `raw-css-variables` 로 떨어집니다.

**설치**:
```bash
design-ontology install-preset \
  --preset-id conversation-copilot--editorial-warm \
  --target-repo "$(pwd)" \
  --adapter raw-css-variables \
  --color-mode dark --locale ko --json
```

**결과 요약**:
```
✅ 프리셋 설치 완료
   preset:     conversation-copilot--editorial-warm
   adapter:    raw-css-variables
   color_mode: dark  /  locale: ko

   생성: design-system/{tokens.css, fonts.css, README.md, INSTALLED.json,
                        blueprint/*, components/*, fonts/PretendardVariable.woff2}
   User repo 루트에는 파일을 절대 만들지 않음 (design-system/ 로 격리)

다음 단계:
  - src/index.css 에서 `@import "./design-system/tokens.css";` 추가
  - [data-theme='dark'] 을 <html> 에 토글
  - /design-system-architect 로 layout plan 정렬
```

---

### 🇰🇷 Demo 3 — 패션 모바일 커머스 (`commerce--editorial-warm`)

**상황**: 신생 패션 브랜드가 모바일-first 커머스 앱을 만들려 합니다. 퍼스널컬러 기반 추천 기능이 핵심.

**입력**:
```
/design-start
? 뭘 만들고 있어요?  → ④ commerce
? 분위기는?           → ② editorial-warm
? 색상 모드?          → ② light
? 스택?               → ① nextjs-tailwind-shadcn
? 한글 UI 인가요?     → Y
```

**예상 매칭 출력**:
```
1. ⭐ commerce--editorial-warm  [High]
   · 퍼스널컬러 기반 모바일 패션 커머스 — 에디토리얼 웜 톤, 코디/가격 비교 UX
   · color_modes: light  |  tags: fashion, mobile-first, ko

2. ◎ commerce--bold-confident  [Medium]
   · 젊은 B2C 커머스 — bold-confident 톤 드롭·제품 그리드
   · tags: ecommerce, streetwear, ko
```

**설치 결과**:
```
   생성: design-system/blueprint/*, components/*, public/fonts/PretendardVariable.woff2
   병합: tailwind.config.ts / app/globals.css
```

---

## English scenarios

### 🇺🇸 Demo 4 — Developer docs (`document-content--minimal-tech`)

**Context**: A devtools startup building an API reference site. Stripe-style minimalism, dark-mode default, Next + shadcn.

**Input**:
```
/design-start "API reference site, developer docs, minimal clean, Linear/Stripe feel, Next+shadcn, English"
```

**Expected match**:
```
1. ⭐ document-content--minimal-tech  [High]
   · 개발자용 API 레퍼런스 · 기술 문서 — TOC + article + code block + callout, 한국어 1급
   · color_modes: light, dark  |  tags: reference-docs, devtools, ko

2. ◎ document-content--editorial-warm  [Medium]
   · 작은 팀·제작자용 에디토리얼 워크스페이스
```

**Install**:
```bash
design-ontology install-preset \
  --preset-id document-content--minimal-tech \
  --target-repo "$(pwd)" \
  --adapter nextjs-tailwind-shadcn \
  --color-mode light --locale en --json
```

(No `public/fonts/` is installed for `locale=en` — English defaults to Inter.)

---

### 🇺🇸 Demo 5 — Streetwear drop e-commerce (`commerce--bold-confident`)

**Context**: A streetwear label doing timed product drops — Nike/Supreme/Kith territory.

**Input**:
```
/design-start "bold streetwear drop ecommerce, saturated colors, countdown timers, cart drawer, Next+shadcn"
```

**Expected match**:
```
1. ⭐ commerce--bold-confident  [High]
   · 젊은 B2C 커머스 — bold-confident 톤 드롭·제품 그리드·장바구니·체크아웃
   · color_modes: light, dark  |  tags: ecommerce, streetwear, ko

2. △ marketing-landing--bold-confident  [Low]
   · 프리미어리그 팬 허브 — 대담한 고대비 랜딩
```

**Install preview**:
```
   preset:     commerce--bold-confident
   Core HEX:   primary=#BD2E4A ⬛  accent=#6C3BAA ⬛  surface_tint=#F3E5AB ⬜
   Components: product-detail · quick-view-modal · product-grid (+32 more)
```

---

### 🇺🇸 Demo 6 — SRE observability console (`monitoring-ops--minimal-tech`)

**Context**: An infra team cloning a Grafana-style dashboard for internal observability.

**Input**:
```
/design-start "SRE observability dashboard, Grafana/Datadog style, dense tables, dark default, alert feed"
```

**Expected match**:
```
1. ⭐ monitoring-ops--minimal-tech  [High]
   · SRE/DevOps 실시간 observability 콘솔 — metric/alert/trace, 다크 기본
   · color_modes: light, dark  |  default: dark  |  tags: devtools, ko

2. ◎ dashboard--corporate-trust  [Medium]
   · 기업·금융팀 대시보드
```

**Install**:
```bash
design-ontology install-preset \
  --preset-id monitoring-ops--minimal-tech \
  --target-repo "$(pwd)" \
  --adapter nextjs-tailwind-shadcn \
  --color-mode dark --locale en --json
```

**Result**:
```
   primary:    #007FFF (Azure Blue) ⬛
   components: inline-alert · chart-container · chart-tooltip
   globals.css: [data-theme='dark'] set as root (default_color_mode: dark)
```

---

## Recording notes (Phase 14-5 follow-up)

When these scenarios turn into short clips:

- Keep terminal font large enough to read at 1080p (≥16pt).
- Record each scenario in **one take** — no cuts. The whole point is "under 3 minutes from prompt to tokens."
- For `locale=ko` demos, show Korean text rendering with Pretendard after install.
- Don't record the marketplace `/plugin install` step every time — do it once in the intro and reuse across scenarios.
- No voiceover required; the terminal output is the narration.
