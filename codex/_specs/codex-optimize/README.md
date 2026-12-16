# Codex Optimize

`codex-optimize`는 ASD-STE100 원칙으로 기술 지시의 명확성을 개선하는 플러그인입니다. 일반 실행 절차나 무관한 공용 도구는 제공하지 않습니다.
`.agents/sessions/{YYYYMMDD}`는 session-scoped operational artifact를 두는 기본 위치로만 문서화합니다.

`asd-ste100`은 Codex 지침, skill 본문, 기술 문서와 운영 절차의 대상·행동·조건·순서를 명확히 작성하거나 검토할 때 사용합니다. 본문은 언어 공통 원칙을, [영어 reference](../../codex-optimize/skills/asd-ste100/references/english-vocabulary.md)는 승인 어휘·의미·품사, 기술 용어, 영어 용법과 예시를 소유합니다. [준수 reference](../../codex-optimize/skills/asd-ste100/references/standard-scope.md)는 공식 출처·판본·검증 한계를 설명합니다.

호출 예: `$codex-optimize:asd-ste100 이 운영 절차의 의미와 조건을 유지하면서 명확하게 다듬어 주세요.`

영어 전용 규칙은 영어 산문에만 적용하며, 일반 원칙 적용은 공식 STE 준수 확인이 아닙니다. 공식 준수 검토에는 해당 판본의 전체 규칙·사전과 프로젝트 용어 근거가 필요합니다.

처리 계약은 [skill spec](skills/asd-ste100/spec.md), 플러그인 사용 기준은 [plugin spec](plugin.md)을 따릅니다.

기존 `advance-codex`는 `codex-optimize`로 이름이 바뀌었습니다. 호출은 `$codex-optimize:asd-ste100`을 사용해 주세요. 기존 설치와 사용자 지침은 자동 변경되지 않으므로 마켓을 갱신하고 새 이름의 플러그인을 선택해 주세요.
