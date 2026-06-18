# Core Modules

## Detection Modules

### Honeypot Detection

허니팟 파일에 대한 접근 여부를 감시하여 비정상적인 행위를 탐지한다.

#### Purpose

- 랜섬웨어 및 악성 프로그램 조기 탐지
- 정상 사용자가 접근하지 않는 파일 활용

#### Detection Target

- Honeypot file access
- Unauthorized modification
- Unauthorized deletion

---

### Extension Detection

비정상적인 파일 확장자 변경을 탐지하여 랜섬웨어 행위를 식별한다.

#### Purpose

- 대량 확장자 변경 탐지
- 랜섬웨어 암호화 행위 식별

#### Detection Target

- Massive extension changes
- Suspicious file renaming

---

### High Entropy Detection

파일의 엔트로피 변화를 분석하여 암호화 여부를 판단한다.

#### Purpose

- 암호화된 파일 탐지
- 랜섬웨어 행위 식별

#### Detection Target

- Sudden entropy increase
- Encrypted file patterns

---

## Analysis Modules

### Feature Extraction

탐지 과정에서 수집된 정보를 특징(feature)으로 변환하여 머신러닝 모델의 입력으로 사용한다.

#### Extracted Features

- File extension
- Entropy value
- File size
- Access frequency
- Honeypot access

---

### ML Risk Analysis

동적 모델과 정적 모델을 이용하여 의심 프로세스의 위험도를 분석한다.

#### Models

- Dynamic Model (System Call Sequence)
- Static Model (ELF + Opcode Features)

---

### File Importance

접근 대상 파일의 중요도를 계산하여 최종 위험도 산정에 반영한다.

#### Factors

- File extension
- Directory
- User-defined priority

---

### Risk Score Calculation

동적 모델, 정적 모델 및 파일 중요도를 종합하여 최종 위험도를 계산한다.

#### Risk Levels

| Level | Action |
|---------|---------|
| LOW | Allow |
| MEDIUM | Delay |
| HIGH | Block |

---

## Analysis Module

### EDR Integration

MEDIUM 및 HIGH 이벤트를 EDR 서버로 전송하여 대시보드에 표시한다.

### LLM Behavior Analysis

수집된 이벤트 로그를 분석하여 공격 경위, MITRE ATT&CK 기법 및 대응 방안을 자연어 형태로 제공한다.

---

## Module Flow

```mermaid
flowchart TD

A[File Event]
--> B[Lightweight Detection]

B --> C[Feature Extraction]

C --> D[Dynamic Model]
C --> E[Static Model]

D --> F[Risk Score Calculation]
E --> F

F --> G[File Importance]

G --> H[Defense Policy]

H --> I[EDR Integration]

I --> J[LLM Behavior Analysis]

J --> K[User Dashboard]
```