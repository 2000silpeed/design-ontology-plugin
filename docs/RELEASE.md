# Release Process

릴리스 자동화는 `.github/workflows/release.yml` 이 담당합니다. tag push (예: `v0.1.0`) 시:

1. `plugin.json` + `marketplace.json` 의 `version` 이 태그와 일치하는지 검증
2. `presets/<id>/manifest.json` 의 `preset_api_version` 이 `plugin.json.supported_preset_api` range 안에 있는지 2차 검증
3. Conventional Commits 로그 → 카테고리별 릴리스 노트 생성 (`✨ Features`, `🐛 Fixes`, `📦 Chores`, ...)
4. `CHANGELOG.md` 상단에 새 버전 섹션 삽입 (자동 PR 생성)
5. GitHub Release 생성 + 릴리스 노트 첨부

릴리스 태그 push 는 **사용자 수동 승인** 이후에만 실행합니다. 이 문서는 그 실행 절차를 기록합니다.

---

## 사전 준비 (1회)

### 필요한 권한

- **repo 소유자 / maintainer 권한** — GitHub Actions 가 레포에 자동 PR + Release 를 생성하므로 `contents: write` 권한 필요
- 기본 `GITHUB_TOKEN` 만으로 충분 (별도 PAT 불필요). 다만 CHANGELOG 자동 PR 이 조직 내 다른 레포를 건드려야 한다면 PAT 시크릿 (`GH_TOKEN`) 구성 필요
- 마켓플레이스 레포가 외부에 따로 있다면 `MARKETPLACE_REPO_TOKEN` (PAT) 을 Settings → Secrets and variables → Actions 에 추가

### 커밋 컨벤션

릴리스 노트 자동 생성이 정확하려면 [Conventional Commits](https://www.conventionalcommits.org/) 을 따르세요:

```
feat(match): 자연어 매칭 정확도 향상
fix(adapter): tailwind extend 병합 시 중복 키 처리
chore(sync): update presets from harness
docs(catalog): P2 5종 추가 반영
test(matcher): 라벨 30 → 50건 확장
refactor(installer): idempotent 재설치 경로 단순화
```

`feat:` / `fix:` / `chore:` / `docs:` / `test:` / `refactor:` 외의 커밋은 "Other" 섹션으로 분류됩니다.

---

## 릴리스 실행 절차

### 1. 버전 결정 (SemVer)

- **Patch** (`0.1.0 → 0.1.1`) — 스킬/에이전트 프롬프트 수정, 문서, bug fix
- **Minor** (`0.1.0 → 0.2.0`) — 새 스킬·에이전트 추가, preset_api 내에서의 기능 추가, 새 프리셋/어댑터
- **Major** (`0.x → 1.0`) — `supported_preset_api` range 변경 (예: `<2.0.0` 제거)

Major 전환 시 harness 의 `presets/compatibility.json` 과 조율 — deprecated 경로를 먼저 추가한 뒤 release 태그 push.

### 2. 로컬에서 버전 동기화

`.claude-plugin/plugin.json` 과 `.claude-plugin/marketplace.json` 양쪽의 `version` 을 같이 올립니다.

```bash
# 예: v0.1.0 → v0.2.0
python3 - <<'PY'
import json
from pathlib import Path
for path in (".claude-plugin/plugin.json", ".claude-plugin/marketplace.json"):
    p = Path(path)
    m = json.loads(p.read_text())
    m["version"] = "0.2.0"
    p.write_text(json.dumps(m, ensure_ascii=False, indent=2) + "\n")
    print(f"bumped {path} → 0.2.0")
PY

git add .claude-plugin/plugin.json .claude-plugin/marketplace.json
git commit -m "chore(release): bump to 0.2.0"
git push
```

### 3. 태그 push (실행 트리거)

```bash
# 태그 명명 규칙: v<major>.<minor>.<patch> 또는 pre-release v0.2.0-rc.1
git tag -a v0.2.0 -m "design-ontology 0.2.0"
git push origin v0.2.0
```

태그 push 직후 GitHub Actions `release` 워크플로우가 자동 실행됩니다. Actions 탭에서 진행 상황을 확인하세요.

### 4. 자동 생성된 PR 머지

CHANGELOG 자동 PR (`release/changelog-v0.2.0` 브랜치) 이 생성됩니다. 리뷰 후 머지하면 다음 릴리스의 base 에 반영됩니다.

### 5. GitHub Release 페이지 확인

`Releases` 탭에서 `design-ontology v0.2.0` 엔트리를 확인 — 노트가 conventional commit 로그 기반으로 자동 생성됐는지 점검. 필요 시 수동 편집.

### 6. 마켓플레이스 확인

`/plugin marketplace add github:2000silpeed/design-ontology-plugin` 를 새 터미널에서 실행해 새 버전이 노출되는지 확인.

---

## 재-릴리스 (실수 수정)

`workflow_dispatch` 로 `tag` input 을 주면 기존 태그의 노트를 다시 생성 + Release 재작성 가능:

```
Actions → release → Run workflow → Tag: v0.2.0
```

단, GitHub Release 가 이미 있으면 `gh release create` 가 실패합니다. 필요하면 먼저 `gh release delete v0.2.0` 으로 지우고 다시 실행.

---

## 롤백

잘못된 버전을 배포했을 때:

```bash
# 1. 태그 삭제
git push --delete origin v0.2.0
git tag -d v0.2.0

# 2. GitHub Release 삭제
gh release delete v0.2.0 --yes

# 3. 문제가 있는 커밋을 revert 하고 새 patch 버전으로 다시 릴리스
git revert <bad-commit-sha>
# plugin.json / marketplace.json version 을 0.2.1 로 올리고 다시 tag push
```

**Major 버전은 절대 삭제/재사용 금지** — 이미 설치한 사용자의 compatibility 계약이 깨집니다.

---

## 실패 모드

| 증상 | 원인 | 해결 |
|------|------|------|
| `plugin.json.version=X != tag Y` | manifest 버전 미동기화 | 2번 단계 재수행 |
| `preset_api_version outside supported` | sync 누락 or harness range 미조정 | harness 에서 `check-plugin-compatibility.py` 통과 후 re-sync |
| `gh release create` 실패 | 동일 태그 Release 존재 | 기존 Release 수동 삭제 후 `workflow_dispatch` 재실행 |
| CHANGELOG PR 실패 | `contents: write` 권한 누락 | repo Settings → Actions → "Read and write permissions" 활성화 |
| Notes 에 feature/fix 분류 누락 | conventional commit prefix 미준수 | 이후 커밋은 컨벤션 준수, 수동 편집으로 보완 |

---

## 관련 워크플로우

- `.github/workflows/validate.yml` — PR/push 시 preset 계약 + 매니페스트 검증 (pre-release 게이트)
- `.github/workflows/release.yml` — tag push 시 CHANGELOG + Release 자동 생성
- harness 쪽 `.github/workflows/sync-plugin.yml` — main push 시 plugin 으로 sync PR 자동 생성
