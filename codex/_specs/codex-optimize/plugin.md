## 사용자 스펙 의도

- ASD-STE100의 작성·검토 원칙을 skill로 사용하며 영어 단어 관련 내용은 references에서 다루고 싶습니다.

---

# Codex Optimize 플러그인 스펙

## 플러그인 목적

`codex-optimize`는 ASD-STE100 원칙으로 기술 지시의 명확성을 개선하는 플러그인입니다.
`.agents/sessions/{YYYYMMDD}` session folder convention은 호출 가능한 skill이 아니라 문서 수준의 참고 규칙으로만 유지합니다.

## 플러그인 경계와 비목표

- 포함:
  - Codex 지침·skill·기술 문서·운영 절차에 ASD-STE100 기반 작성·검토 원칙 적용
- 제외:
  - plugin·skill 제작 계약: `codex-creator`가 소유합니다.
  - 일반 제품 구현 workflow
  - 특정 도메인 기능 구현 가이드
  - `codex-optimize` 목적과 무관한 generic utility accumulation

## 처리하려는 작업 형태

- 기술 지시의 대상·행동·조건·순서를 명확히 하고 영어 어휘·용법을 별도 reference로 검토하는 작업

## 대표 표면

- 대표 스펙: `codex/_specs/codex-optimize/plugin.md`
- skill 상세 스펙 위치: `codex/_specs/codex-optimize/skills/<skill-name>/spec.md`

## 내장 skill 체계

- `asd-ste100`: 기술 지시와 agent instruction의 명확성을 개선하고, 영어 어휘·용법은 references에서 다룹니다. 일반 원칙 적용과 공식 규격 준수 검토를 구분합니다.
  - spec: `codex/_specs/codex-optimize/skills/asd-ste100/spec.md`

## Skill 사용 기준

- `$codex-optimize:asd-ste100`: 기술 지시·skill 본문·운영 절차의 대상·행동·조건·순서를 명확히 하거나 STE 작성·검토를 요청할 때 사용합니다.
- 영어 전용 규칙은 영어 산문에만 적용합니다.

## SDD 운영 원칙

- plugin spec은 bundle 목적, 경계, usage surface, skill composition만 소유한다.
- 각 skill의 목적, 처리 계약, 독립성 원칙은 반드시 별도 `skills/<skill-name>/spec.md` 또는 folder-based `skills/<skill-name>/spec.md`에 둔다.
- skill 책임이 바뀌면 해당 skill spec과 `plugin.md`를 같은 변경 단위로 갱신한다.
- skill 선택 기준이 바뀌면 `plugin.md`, manifest prompt, 관련 skill spec을 함께 점검한다.

## 현재 구조 메모

- normative skill spec은 모두 `skills/` 아래에 둔다.
- 이 플러그인의 주요 리스크는 일반 workflow guidance나 unrelated convenience feature로 범위가 흐려지는 것이다.
