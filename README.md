# Claude Commands

개인용 Claude Code 슬래시 커맨드 모음.

## 설치

```bash
# 전체 커맨드를 ~/.claude/commands/에 심볼릭 링크로 설치
for f in *.md; do
  [ "$f" = README.md ] && continue
  ln -sf "$(pwd)/$f" ~/.claude/commands/"$f"
done
```

## 커맨드 목록

| 커맨드 | 설명 |
|--------|------|
| `/commit` | 이번 세션에서 작업한 변경을 커밋 |
| `/git-init` | 프로젝트 분석, README(en/ko) 작성, GitHub 저장소 생성 후 커밋·push |
| `/homepage-agency` | 홈페이지 제작 에이전시 워크플로우 |
| `/patrol` | 최근 Claude Code 세션(ast)과 git 워크트리를 읽기 전용으로 점검 |
| `/promote` | 프로젝트의 스킬/에이전트/커맨드를 전역(~/.claude) 또는 공유 저장소에 배포 |
| `/release` | 버전 올림, 문서 갱신, 커밋·push, develop → main 병합 |
| `/rl` | 이번 세션에서 계획된 잔여 작업 나열(읽기 전용) |
| `/rw` | 워크트리 브랜치를 기준 브랜치에 병합하고 워크트리·브랜치·메모리 정리 |
| `/tvl` | tavlet 보드에 이번 세션 작업 등록·추적 |

## 커맨드 추가 방법

1. 저장소 루트에 `이름.md` 파일 생성
2. frontmatter `description`과 동작 순서, 규칙을 마크다운으로 기술
3. 설치 스크립트를 다시 실행하여 심볼릭 링크 생성
