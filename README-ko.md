# dsh-claim-verify

[简体中文](README.md) · [繁體中文](README-zh-TW.md) · [English](README-en.md) · [日本語](README-ja.md) · [한국어](README-ko.md) · [हिन्दी](README-hi.md) · [Español](README-es.md) · [Português](README-pt.md) · [Français](README-fr.md) · [Deutsch](README-de.md) · [Русский](README-ru.md)

**원문 대비 결정론적 바이트 수준 주장 검증 — 축어 인용 구간, 숫자, 라벨 값, 부정 극성 및 완화 표현(hedging)을 점검합니다.**

- **호환성**: DeepSeek Harness `>=0.4.0-rc.1 <0.5.0-0` (`0.4.1-alpha.1` PTC 기본 모드 지원) · Node.js `^24.22.3 || >=26.13.1` · Windows / macOS / Linux · Apache-2.0

![dsh-claim-verify 도구 카드](docs/assets/dsh-claim-verify-tool-card-2026-12-13.png)

## 개요

`dsh-claim-verify`는 확률적 LLM 추측에 의존하지 않고 인용된 원문이 실제 주장을 뒷받침하는지 결정론적으로 검사합니다. 모든 판정은 원문만으로 재현 가능합니다.

일치하는 축어 구간이나 리터럴이 없는 의역은 `supported`가 아니라 `insufficient`로 표시되며, 숫자·라벨 통계량·부정 극성·인과 강도가 모순되면 정확한 구간과 함께 `disproven` 또는 `contradicted`를 반환합니다.

## 빠른 시작

DeepSeek Harness 프로필에 설치합니다:

```bash
dsh plugin --profile <name> add dsh-claim-verify
```

`claim_check`로 주장과 원문 발췌를 검증하고, `claim_bind`로 `dsh-doc-anchor` 또는 `dsh-cite-verify`의 REP 증거를 연결한 뒤 `claim_report`로 Markdown 및 SARIF 2.1.0 보고서를 생성하세요.

## 핵심 기능

- **축어 구간 검사**: 공백 및 Unicode 정규화 후 인용된 문구가 원문에 그대로 존재하는지 검증합니다.
- **숫자 리터럴 검사**: 표기 허용(예: `2.50`과 `2.5`)을 적용해 주장의 모든 숫자가 원문에 존재하는지 확인합니다.
- **라벨 값 모순 탐지**: `d = 0.80` 대 `d = 0.45`처럼 라벨이 붙은 수치가 불일치하면 양쪽 값을 함께 제시하며 `disproven`으로 표시합니다.
- **부정 극성 검사**: `"not significant"` 같은 부정 원문에서 긍정 주장을 도출한 경우 `contradicted`로 표시합니다.
- **완화·인과 강도 검사**: `"may be associated"`, `"preliminary"` 같은 상관/유보 표현을 `"proves"`, `"demonstrates"`로 과장한 경우 `contradicted`로 표시합니다.

## 작동 방식

![dsh-claim-verify 결정론적 검증 흐름](docs/assets/dsh-claim-verify-flow-v5-light.svg)

1. `claim_check`가 5가지 결정론적 검사(축어 구간, 숫자, 라벨 값, 극성, 완화 강도)를 수행합니다.
2. `dsh-research-core`가 마운트된 경우 `claim_bind`가 `dsh-doc-anchor` 또는 `dsh-cite-verify`의 REP v1 증거 ID에 연결합니다.
3. `claim_report`가 Markdown 요약표와 SARIF 2.1.0 보고서를 출력합니다.

## 명령, 도구 및 UI

| 도구 | 용도 |
| :--- | :--- |
| `claim_check` | 축어 구간, 숫자, 라벨 값, 부정 극성, 완화 강도를 결정론적으로 검증 |
| `claim_bind` | 검증 결과를 기존 `doc_anchor` 또는 `cite_verify` REP v1 증거 항목에 바인딩 |
| `claim_report` | 구조화된 Markdown 및 SARIF 2.1.0 주장 검증 보고서 내보내기 |

## 설정

매개변수 스키마, 정규화 임계값, REP 연동 설정은 [docs/configuration.md](docs/configuration.md)를 참고하세요.

## 보안 경계, 권한 및 알려진 제한 사항

- **오프라인 및 결정론적 실행**: 네트워크 요청과 LLM 호출 없이 로컬에서 완전히 동작합니다.
- **엄격한 증거 기준**: 일치하는 축어 구간이나 리터럴이 없는 의미적 의역은 의도적으로 `insufficient`로 보고합니다.
- **적용 범위**: 주장과 제공된 원문 간의 충실도만 검사하며 원문 연구 자체의 과학적 타당성은 평가하지 않습니다.

## 호환성

DeepSeek Harness `>=0.4.0-rc.1 <0.5.0-0` (`0.4.1-alpha.1` PTC 기본 모드 지원) · Node.js `^24.22.3 || >=26.13.1` · Windows / macOS / Linux · Apache-2.0.

## 확장 및 고급 사용법

- **종단간 증거 체인**: `dsh-doc-anchor`(원문 앵커), `dsh-cite-verify`(서지 검증), `claim_bind` + `claim_report`를 결합해 원고 심사용 감사 가능 SARIF 게이트를 구성할 수 있습니다.

## 자주 묻는 질문

- **합리적인 요약이 왜 `insufficient`를 반환하나요?** 기계적으로 입증할 수 없는 의역은 사람이 검토하도록 의도적으로 바이트 수준 결정론 검증을 적용합니다.
- **`dsh-research-core` 없이도 `claim_check`를 실행할 수 있나요?** 네, 단독으로 동작하며 `dsh-research-core` 연동 시 REP v1 바인딩과 봉인이 활성화됩니다.

## 생태계 및 상호 운용성

`dsh-research-pack`에 포함되어 있으며 `dsh-doc-anchor`, `dsh-cite-verify`, `dsh-research-core`와 기본 통합됩니다. 전체 목록은 [docs/family.md](docs/family.md)를 참고하세요.

## 개발 및 라이선스

```bash
pnpm install
pnpm test
pnpm build
```

[Apache-2.0 라이선스](LICENSE)로 배포됩니다. 커뮤니티 플러그인이며 DeepSeek 공식 프로젝트가 아닙니다.
