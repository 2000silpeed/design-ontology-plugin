<!--
Community preset 기여 PR 템플릿.
사용법: 새 PR 본문 첫 줄에 `?template=community-preset.md` 쿼리를 붙이거나,
GitHub 의 "Choose a template" 드롭다운에서 "community preset" 를 선택하세요.

기여 가이드: design-ontology-harness/docs/CONTRIBUTING_PRESETS.md 참고.
-->

## 기여 프리셋 요약

- **preset-id**: `<app_mode>--<brand_tone>`
- **tier**: `P3` (신규 기여는 P3 고정)
- **owner handle**: `@your-github-handle`
- **source_project**: `projects/<your-project>/`
- **color_modes**: `<light | dark | light,dark>`
- **default_color_mode**: `<light | dark>`
- **tags**: `<tag1, tag2, ko 또는 en>`
- **핵심 레퍼런스 (공공)**: `<링크 3개 이상>`

한 줄 소개 (preview.md 의 description 과 동일):

> _(여기에 한 줄 설명을 채워주세요)_

---

## 기여자 체크리스트

PR 머지 전 **모두 체크**:

- [ ] `docs/CONTRIBUTING_PRESETS.md` 를 읽었고 5단계 절차를 따랐습니다 (Step 1 `--kb-dir kb/default` · Step 2 `palette_roles` 가 color-reference.md 등록명 · Step 4 `--locale-pairings` · Step 4.5 `build-sources`).
- [ ] `axis 선택 가이드` (§4) 를 확인했고 **비어있는 셀** 또는 태그로 차별화된 조합을 선택했습니다.
- [ ] `projects/<your-project>/brand_profile.json` 에 KB 시드 **3개 이상** (공공 레퍼런스) 를 기록했습니다.
- [ ] `uv run design-ontology build-sources --preset-id <id> --force` 실행 → `presets/<id>/sources.json` 생성 + seeds ≥ 3 확인 (warnings 0).
- [ ] `presets/matrix.json` 에 본인 preset 엔트리를 **수동 추가** (id · app_mode · brand_tone · color_modes · default_color_mode · tags · source_project · owner · tier=P3 · locale_pairings).
- [ ] `uv run design-ontology validate-presets` 전체 통과.
- [ ] `uv run design-ontology lint-previews --preset-id <id>` 통과.
- [ ] `presets/<id>/STYLE.md` 와 `presets/<id>/DESIGN.md` 가 생성됐고 `Reference Governance` / `Agent Preflight` 섹션을 포함합니다.
- [ ] `python3 scripts/validate-community-preset.py --preset-id <id>` 결과를 PR 에 첨부 (errors=0, warnings 있으면 사유 기재).
- [ ] `uv run design-ontology match-preset --free-text "<your natural-language query>"` Top-1 이 본인 프리셋임을 확인 (쿼리에 다른 brand_tone 키워드 `warm`/`bold`/`minimal` 등은 피할 것).
- [ ] core HEX 3종 (primary/accent/surface_tint) 이 기존 프리셋과 **2개 이상 겹침 없음** (겹침 있으면 사유 기재). 동일 `brand_tone` 군 내에서는 0–1 겹침이 권장.
- [ ] preview.md 5개 필수 섹션 (어떤 제품에 맞나 / Color Tokens / Typography / 대표 컴포넌트 / 주의사항) 모두 채움.
- [ ] STYLE.md / DESIGN.md 를 수동 수정하지 않았습니다. 변경이 필요하면 harness의 governance 또는 `style_capsule.py`에서 수정했습니다.

---

## Owner 책임 확인

- [ ] **6개월 owner 유지** 에 동의합니다 ([`CONTRIBUTING_PRESETS.md`](../../docs/CONTRIBUTING_PRESETS.md) §7 참조).
- [ ] 피드백 이슈 (해당 프리셋 언급) 에 2주 이내 반응.
- [ ] harness 가 minor 버전을 릴리스하면 4주 이내 rebuild PR 제출.
- [ ] snapshot 회귀 테스트 실패 시 수정 또는 메인테이너에게 위임.

---

## 브랜드 IP 선언

- [ ] 공공 레퍼런스만 사용했고 특정 고객사의 비공개 Figma 파일을 참조하지 않았습니다.
- [ ] 로고·브랜드 마크·상표권 자산을 프리셋에 포함하지 않았습니다.
- [ ] 경쟁사 팔레트·토큰을 직접 복제하지 않았습니다 (영감은 OK).

---

## 리뷰어 참고

`validate-community-preset.py` 출력:

```
<여기에 붙여넣기>
```

매칭 스모크 테스트 (자연어 → Top-1):

```
uv run design-ontology match-preset --free-text "<your query>"
# 결과:
```

---

## 추가 사항 (optional)

- 이 프리셋이 채운 셀: `<app_mode>--<brand_tone>` (현재 카탈로그에서 비어 있었음 Y/N)
- 예상 이용처 / 레퍼런스 제품 사례:
- 승급 조건 (P2 로의 path) 에 대한 자가 평가:
