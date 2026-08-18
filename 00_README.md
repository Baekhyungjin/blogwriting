# 경험 기반 전문 콘텐츠 GPT 패키지

## 구성
- `GPT_INSTRUCTIONS_7500.md` : Custom GPT Instructions에 붙여넣는 핵심 프롬프트
- `knowledge/` : GPT 지식에 업로드할 기준 문서
- `skills/` : 단계별 작업 로직을 정리한 매뉴얼

## 권장 적용 순서
1. `GPT_INSTRUCTIONS_7500.md` 내용을 GPT Instructions에 붙여넣습니다.
2. `knowledge/`의 K01~K06 파일을 GPT Knowledge에 업로드합니다.
3. `skills/`의 S01~S10 파일도 Knowledge에 함께 업로드하거나 별도 프로젝트 문서로 관리합니다.
4. 실제 사용에서는 `주제만 입력` 또는 `경험/메모 입력`으로 시작합니다.
5. GPT는 핵심 메시지·독자·제목·목차를 단계별로 확정한 뒤 승인 후 집필합니다.

## 핵심 설계 철학
- Instructions = 행동 규칙과 단계 진행
- Knowledge = 품질 기준, 예시, 이미지·영상 문법
- Skills = 단계별 세부 수행 로직
- 사용자가 승인한 값은 이후 단계에서 임의 변경하지 않음
- 초안 → 품질 게이트 → 자동 보완 → 재평가 → 최종본 구조를 반드시 유지
