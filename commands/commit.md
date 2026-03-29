# /commit

커밋 전 검증 후 커밋을 수행하는 표준 워크플로우.

## 순서

1. **타입 체크**: `npx tsc --noEmit` 실행. 오류 있으면 보고하고 중단.
2. **스모크 테스트**: `npm run test -- --project=unit --testPathPattern="smoke|health|sanity" --passWithNoTests` 실행. 실패 시 보고하고 중단. (full test는 수행하지 않음)
3. **린트**: `npm run lint` 실행. 오류 있으면 보고하고 중단.
4. **변경사항 확인**: `git diff` 및 `git status` 실행해 변경 내용 파악.
5. **커밋 메시지 작성**: diff 기반으로 간결한 conventional commit 메시지 작성.
   - feat: 새 기능
   - fix: 버그 수정
   - refactor: 리팩터링
   - chore: 설정/빌드
   - style: 스타일 변경
6. **스테이징**: 관련 파일만 선택적으로 `git add`.
7. **커밋**: `git commit -m "..."` 실행.
   - `Co-Authored-By` 라인 포함하지 않음.
8. **결과 출력**: 커밋 해시와 변경 요약 출력.

## 규칙

- 현재 윈도우에서 작업한 내용만 커밋 대상임.
- 모든 단계 통과 후에만 커밋. 중간 실패 시 사용자에게 보고하고 중단.
- 불필요한 확인 질문 없이 순서대로 실행.
- `.env` 등 민감한 파일은 스테이징하지 않음.
