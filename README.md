# Claude Commands

개인용 Claude Code 슬래시 커맨드 모음.

## 설치

```bash
# 전체 커맨드를 ~/.claude/commands/에 심볼릭 링크로 설치
for f in commands/*.md; do
  ln -sf "$(pwd)/$f" ~/.claude/commands/"$(basename $f)"
done
```

## 커맨드 목록

| 커맨드 | 설명 |
|--------|------|
| `/commit` | 타입 체크 → 스모크 테스트 → 린트 → 커밋 자동화 워크플로우 |
| `/promote` | 프로젝트 스킬/에이전트/커맨드를 전역 또는 공유 저장소에 배포 |

## 사용법

Claude Code에서 `/커맨드명`으로 실행:

```
/commit
/promote
```

## 커맨드 추가 방법

1. `commands/` 디렉토리에 `이름.md` 파일 생성
2. 첫 줄에 `# /이름` 형식의 제목 작성
3. 동작 순서, 규칙 등을 마크다운으로 기술
4. 설치 스크립트를 다시 실행하여 심볼릭 링크 생성
