# Pipe-flow

주 대화에서 `$pipe-flow:plan`을 사용해 임시 워크플로우를 구성하고 실행 상태를 확인합니다. [Pipe-flow](https://github.com/opnay/pipe-flow) 서버를 시작하고 CLI를 PATH에 등록하세요. 웹에서 대상 프로젝트와 캔버스를 선택하세요.

`codex plugin add pipe-flow@opnay-plugins`로 설치합니다. 기본 계획 도구로 쓰려면 주 CLI 사용자 지침에 계획이 필요할 때 이 스킬을 사용하도록 지정하세요. ACP 전용 환경에는 설치하지 않습니다.

“검색 초기화 기능의 계획만 만들어줘”는 계획 ID와 범위만 반환합니다. 실행 요청이 있으면 해당 범위에서 실행하고 결과를 확인합니다. 플러그인은 서버를 설치하거나 실행 권한을 부여하지 않습니다.
