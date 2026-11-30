# 02 · 시스템 아키텍처

HoldFS는 Linux의 FUSE 마운트를 통과하는 파일 요청을 처리합니다. 파일 연산에서 관찰한 행동으로 프로세스의 위험도를 평가하고, 현재 정책에 따라 변경을 실제 저장소에 반영하거나 보류·차단합니다. 처리 결과와 판정 근거는 로그를 통해 대시보드에서 확인할 수 있습니다.

## 1. 전체 구성

| 구성 요소 | 역할 | 소스 |
| --- | --- | --- |
| **FUSE 파일 연산 계층** | 파일 요청을 실제 저장소의 경로와 연결하고, PID 상태에 따라 파일 연산을 처리합니다. | [guardfs/fuse_fs](https://github.com/osulg/Capstone/tree/main/guardfs/fuse_fs) |
| **Stage 1 탐지** | 쓰기 엔트로피, 확장자 변경, 파일 연산 통계, 허니팟 접근에서 의심 신호를 찾습니다. | [guardfs/stage1](https://github.com/osulg/Capstone/tree/main/guardfs/stage1) |
| **Stage 2 위험도 평가** | 관찰된 파일 행동과 실행 파일의 특성으로 프로세스 위험도를 평가하고 재평가합니다. | [guardfs/stage2](https://github.com/osulg/Capstone/tree/main/guardfs/stage2) |
| **파일 보호 정책** | 상태와 파일 연산에 따라 허용·검증·보류·차단을 적용합니다. | [guardfs/stage2/policy](https://github.com/osulg/Capstone/tree/main/guardfs/stage2/policy) |
| **로그 에이전트와 대시보드** | HoldFS 로그를 수집해 이벤트, 파일 상태, 시스템 현황, AI 분석을 제공합니다. | [dashboard](https://github.com/osulg/Capstone/tree/main/dashboard) |
| **웹 시연** | 더미 파일을 사용하는 시나리오를 실행하고 진행 상태와 검증 결과를 제공합니다. | [demo-web](https://github.com/osulg/Capstone/tree/main/demo-web), [scenarios](https://github.com/osulg/Capstone/tree/main/scenarios) |

## 2. 파일 요청 처리 흐름

```mermaid
flowchart TD
    APP["사용자 프로그램"] --> MOUNT["FUSE 마운트"]
    MOUNT --> FUSE["HoldFS 파일 연산 계층"]
    FUSE --> S1["Stage 1 · 의심 신호 선별"]
    S1 -->|의심 PID와 행동 정보| S2["Stage 2 · 모델 평가와 재평가"]
    S2 --> STATE["프로세스 위험 상태"]
    FUSE --> POLICY["파일 연산별 정책"]
    STATE --> POLICY
    POLICY -->|허용| UNDERLAY["실제 저장소 · underlay"]
    POLICY -->|보류| STAGING["쓰기 버퍼 · 임시 보관"]
    POLICY -->|차단| BLOCK["해당 변경 차단"]
    STAGING -->|재평가 후 반영 또는 복원| UNDERLAY
```

### 마운트와 실제 저장소

| 경로 | 용도 |
| --- | --- |
| `~/guardfs_runtime/mount` | 프로그램이 파일에 접근하는 FUSE 마운트. HoldFS가 이 경로를 통과하는 파일 요청을 처리합니다. |
| `~/guardfs_runtime/underlay` | 허용되거나 확정된 변경이 저장되는 실제 디렉터리입니다. |
| `/tmp/guardfs_staging` | 일부 보류 작업에 사용하는 임시 보관 디렉터리입니다. 쓰기 버퍼는 별도로 관리합니다. |

예를 들어 프로그램이 `mount/report.txt`에 쓰면 HoldFS가 요청을 받아 현재 정책을 적용합니다. 허용된 쓰기는 `underlay/report.txt`에 반영됩니다. 같은 파일을 `underlay` 경로로 직접 수정하면 FUSE 계층을 거치지 않으므로 HoldFS의 파일 보호 정책이 적용되지 않습니다.

### Stage 1에서 Stage 2로

1. **파일 행동 관찰**  
   FUSE 계층에서 파일 요청을 처리하면서 쓰기·이름 변경·삭제 같은 행동을 관찰합니다. Stage 1은 이 과정에서 의심 신호를 찾고, 해당 프로세스를 Stage 2 평가 대상으로 전달합니다.

2. **프로세스 위험도 평가**  
   Stage 2의 동적 모델은 FUSE 이벤트에서 집계한 PID 단위 피처 22개를 사용합니다. 정적 모델은 실행 파일의 바이트 3-gram 특성을 사용합니다. 두 모델 점수를 결합해 평가하며, 동적 점수만으로 격상할 수 있는 기준도 있습니다. 관련 자식 프로세스의 행동을 부모 계보 단위로 집계하는 경로도 지원합니다.

3. **현재 상태에 따른 정책 적용**  
   FUSE 계층은 파일 요청을 처리할 때 현재 프로세스 상태와 연산 유형을 확인합니다. Stage 2가 추가 행동을 재평가하거나 파일 보호 정책이 검증 실패를 감지하면 상태가 바뀔 수 있습니다.

| 상태 | 파일 처리 |
| --- | --- |
| `LOW` | 허용된 파일 변경을 실제 저장소에 반영합니다. |
| `SUSPICIOUS` | 의심 프로세스를 추가로 관찰하고 Stage 2에서 재평가합니다. |
| `MEDIUM` | 파일 유형·크기·프로세스 신뢰도에 따라 쓰기를 검증·지연·버퍼링합니다. 삭제 대상은 임시 보관할 수 있습니다. |
| `HIGH` | 보류된 쓰기를 폐기하고 후속 파일 변조를 차단합니다. 임시 보관된 삭제 원본의 복원을 시도하며, 정책에 따라 프로세스를 일시 정지합니다. |

**예시 · 보류된 쓰기의 결과**  
`MEDIUM`에서 버퍼링 대상으로 처리된 쓰기는 실제 파일에 곧바로 반영되지 않습니다. 재평가 후 `LOW`로 돌아오면 검증을 통과한 쓰기를 반영합니다. `HIGH`로 격상하면 보류한 쓰기를 폐기합니다. 이미 실제 저장소에 반영된 변경은 이 버퍼 폐기의 대상에 포함되지 않습니다.

## 3. 로그 수집과 대시보드

```mermaid
flowchart LR
    ENGINE["HoldFS"] --> POLICYLOG["정책 로그"]
    ENGINE --> STDOUT["HoldFS 실행 출력"]
    POLICYLOG --> AGENT["로그 에이전트"]
    STDOUT --> AGENT
    AGENT -->|JSON 이벤트| API["Flask 대시보드 서버"]
    API --> WEB["React 대시보드"]
    WEB -->|분석 질문| CHAT["AI 분석관"]
    API -->|관련 이벤트| CHAT
    DOCS["HoldFS 정책 지식"] --> CHAT
    CHAT -->|분석 결과| WEB
```

| 정보원 | 수집하는 내용 |
| --- | --- |
| **정책 로그** `~/filesecurity.log` | 쓰기 버퍼링, 파일 연산 차단, 삭제 대상 임시 보관 등 정책 처리 결과 |
| **HoldFS 실행 출력** | Stage 2 모델 점수, 위험 상태 전이, 격상 사유, 허니팟 접근 등 실행 중 관찰된 정보 |
| **파일 상태 조회** | 실제 저장소에 남은 파일과 실행별 파일 현황. 대시보드 서버가 조회 시점의 상태를 읽습니다. |

이벤트는 **어떤 판단과 조치가 있었는지** 보여주고, 파일 현황은 **조회 시점에 어떤 파일이 남았는지** 보여줍니다. 예를 들어 `BUFFERED`는 쓰기가 보류된 시점을 나타냅니다. 최종 반영 여부는 같은 PID의 후속 이벤트와 실제 파일 상태를 함께 확인합니다.

AI 분석관은 관련 이벤트와 정책 문서를 검색해 격상 이유와 관찰된 행동을 요약합니다. 외부 LLM 또는 규칙 기반 로컬 모드를 사용할 수 있습니다. 파일 요청 처리와 차단 결정은 HoldFS 엔진에서 이루어집니다.

## 4. 웹 시연과의 연결

| 단계 | 담당 구성 요소 | 처리 내용 |
| --- | --- | --- |
| **실행 요청** | React 시연 화면 → FastAPI | 시나리오와 실행 모드를 선택하고 실행을 요청합니다. |
| **파일 작업** | 시나리오 실행기 → FUSE 마운트 | 실행별로 준비한 더미 파일을 대상으로 시나리오를 수행합니다. |
| **보호 정책 적용** | HoldFS | 마운트를 통해 들어온 파일 요청을 평가하고 상태별 정책을 적용합니다. |
| **결과 조회** | 웹 시연 화면 및 대시보드 | 시연 화면에서 작업 단계와 검증 결과를 열고, 대시보드에서 같은 실행에 연결된 이벤트와 파일 상태를 확인합니다. |

시연 중에는 **작업이 어느 단계까지 진행됐는지**, **HoldFS가 어떤 정책을 적용했는지**, **최종 파일 상태가 어떤지**를 함께 보면 보호 결과를 해석할 수 있습니다.

## 관련 문서

- [프로젝트 README와 빠른 실행](https://github.com/osulg/Capstone/blob/main/README.md)
- [탐지 임계값과 정책 설정](https://github.com/osulg/Capstone/blob/main/guardfs/common/config.py)
- [모델과 런타임 경로](https://github.com/osulg/Capstone/blob/main/guardfs/common/paths.py)
- [대시보드 구성과 API](https://github.com/osulg/Capstone/blob/main/dashboard/README.md)
- [웹 시연 연동 구조](https://github.com/osulg/Capstone/blob/main/docs/demo-web-scenario-integration.md)