# Claude Marketplace (`claude-marketplace`)

`https://github.com/ai-agents-srp-hub` Organization에서 제공하는 **Anthropic Claude Code** 전용 플러그인 마켓플레이스 저장소입니다.

## 등록된 플러그인 목록

| 플러그인 | 버전 | 설명 | 저장소 |
| :--- | :---: | :--- | :--- |
| `claude-plugin-merge-request-pipeline` | `2.0.1` | `git worktree` 격리 환경 기반 `develop` → `main` 순차 PR/MR 생성, 머지 완료 실시간 감지(구독) 및 Fast-Forward 동기화 파이프라인 | [claude-plugin-merge-request-pipeline](https://github.com/ai-agents-srp-hub/claude-plugin-merge-request-pipeline) |

| `claude-plugin-docs-governance` | `1.0.0` | `STD-DOC-001` 표준 기반 프로젝트 문서(`docs/`)·통합 Wiki·이슈 거버넌스 SessionStart 훅 및 내용별 6개 전문 스킬 올인원 번들 | [claude-plugin-docs-governance](https://github.com/ai-agents-srp-hub/claude-plugin-docs-governance) |

## 사용 방법

### 1. 마켓플레이스 등록

Claude Code 세션에서 아래 명령으로 마켓플레이스를 추가합니다.

```text
/plugin marketplace add ai-agents-srp-hub/claude-marketplace
```

### 2. 플러그인 설치

```text
/plugin install claude-plugin-merge-request-pipeline@aa-srp-hub-claude-marketplace
/plugin install claude-plugin-docs-governance@aa-srp-hub-claude-marketplace
```

## 카탈로그 검증 방법

```bash
claude plugin validate .
```

## 라이선스

[Apache License 2.0](./LICENSE)
