# Style Capsule

`STYLE.md`와 `DESIGN.md`는 `/design-start` 또는 `install-preset` 이후 target repo의 `design-system/`에 설치되는 짧은 실행 브리프입니다.

이 문서는 외부 reference를 새 기준으로 삼는 문서가 아닙니다. 프리셋의 온톨로지, 토큰, 컴포넌트 스펙, governance rule을 압축해서 Claude/Codex/사람 구현자가 먼저 읽을 수 있게 만든 문서입니다.

## 설치 위치

```text
<target-repo>/design-system/
  IMPLEMENTATION_CONTRACT.md
  STYLE.md
  DESIGN.md
  tokens.css
  fonts.css
  system_spec.md
  token_schema.json
  component_inventory.json
  components/component_specs.md
```

`STYLE.md`와 `DESIGN.md`는 현재 같은 내용을 담습니다.

- `STYLE.md`: 사람이 읽기 쉬운 이름
- `DESIGN.md`: agent-ready convention을 위한 이름

## 에이전트 입력 순서

작업 전 이 순서로 읽습니다.

1. `design-system/IMPLEMENTATION_CONTRACT.md`
2. `design-system/STYLE.md` 또는 `design-system/DESIGN.md`
3. `design-system/token_schema.json`
4. `design-system/components/component_specs.md`
5. `design-system/system_spec.md`

## Reference Absorption Rule

허용:

- component morphology
- layout density
- panel/card proportions
- hierarchy rhythm
- interaction affordance patterns

금지:

- color palette
- palette composition or derived secondary palettes
- typography family or scale
- semantic status colors
- product copy
- product data model
- navigation labels
- domain information architecture
- redistributable imagery unless explicitly licensed

## Token Binding Is Not Enough

`--ds-*` 토큰을 썼더라도 여러 chromatic color role을 섞어 reference처럼 보이는 새 palette를 만들면 실패입니다.

나쁜 예:

```css
:root {
  --local-dashboard-rail: color-mix(
    in srgb,
    var(--ds-color-info),
    var(--ds-color-surface-tint)
  );
}
```

좋은 예:

```css
.panel {
  color: var(--ds-color-ink);
  background: var(--ds-color-surface);
  border-color: var(--ds-color-border);
}

.badge {
  color: var(--ds-color-primary);
  background: color-mix(in srgb, var(--ds-color-primary) 10%, transparent);
}
```

한 semantic role을 neutral surface 또는 transparent와 섞는 것은 허용됩니다. 여러 chromatic role을 섞어 새 palette mood를 만드는 것은 금지입니다.

## 권장 프롬프트

```text
design-system/IMPLEMENTATION_CONTRACT.md,
design-system/STYLE.md,
design-system/token_schema.json,
design-system/components/component_specs.md 기준으로 이 화면을 리팩해줘.

외부 참고 이미지는 형태, 밀도, 컴포넌트 비례만 반영하고
색상, 폰트, IA, 카피는 온톨로지와 토큰을 우선해.
```
