<html>
<body>
<!--StartFragment--><html><head></head><body><h1>System Architecture</h1><h2>Overview</h2><p>본 시스템은 Detection, Defense, Analysis의 3단계 구조를 기반으로 동작한다. FUSE를 이용하여 파일 이벤트를 실시간으로 감시하고, 머신러닝 기반 위험도 분석과 차등적인 방어 정책을 통해 파일 손상을 최소화한다. 또한 EDR 및 LLM 기반 분석 기능을 통해 지능형 침해 분석 환경을 제공한다.</p><hr><h2>Overall Architecture</h2><pre><code class="language-text">                          User Process
                               |
                               v
                    +----------------------+
                    |  File System (FUSE)  |
                    +----------------------+
                               |
                               v
                    +----------------------+
                    |   Event Monitoring   |
                    +----------------------+
                               |
                               v
             +--------------------------------------+
             |        Lightweight Detection          |
             |--------------------------------------|
             | • Honeypot Detection                 |
             | • Extension Detection                |
             | • High Entropy Detection             |
             +--------------------------------------+
                               |
                               v
                    +----------------------+
                    |  Feature Extraction  |
                    +----------------------+
                               |
                               v
                    +----------------------+
                    |   ML Risk Analyzer   |
                    +----------------------+
                               |
                               v
                    +----------------------+
                    |  File Importance      |
                    +----------------------+
                               |
                               v
                    +----------------------+
                    | Risk Score Calculation|
                    +----------------------+
                               |
                               v
                    +----------------------+
                    |    Defense Policy     |
                    +----------------------+
                               |
                               v
                    +----------------------+
                    |  EDR + LLM Analysis  |
                    +----------------------+
                               |
                               v
                      User Alert / Dashboard
</code></pre><hr><h2>Components</h2><h3>FUSE Layer</h3><p>FUSE를 이용하여 파일 생성, 수정, 삭제 및 이름 변경과 같은 파일 시스템 이벤트를 실시간으로 수집한다.</p><h3>Detection Modules</h3><p>경량 탐지를 수행하여 의심스러운 프로세스를 식별한다.</p><ul><li><p>Honeypot Detection</p></li><li><p>Extension Detection</p></li><li><p>High Entropy Detection</p></li></ul><h3>Feature Extraction</h3><p>탐지 과정에서 수집된 특징 정보를 추출하여 머신러닝 모델의 입력으로 사용한다.</p><h3>ML Risk Analyzer</h3><p>동적 모델과 정적 모델을 이용하여 프로세스의 위험도를 분석한다.</p><h3>File Importance</h3><p>접근 대상 파일의 중요도를 계산하여 최종 위험도 산정에 반영한다.</p><h3>Defense Policy</h3><p>최종 위험도에 따라 적절한 방어 정책을 적용한다.</p>
Risk Level | Action
-- | --
LOW | Allow
MEDIUM | Delay
HIGH | Block

<h3>Analysis Module</h3><p>MEDIUM 및 HIGH 이벤트에 대해 포렌식 로그 수집, EDR 연동 및 LLM 기반 행위 분석을 수행한다.</p><hr><h2>Data Flow</h2><pre><code class="language-text">File Event
     ↓
FUSE Monitoring
     ↓
Lightweight Detection
     ↓
Feature Extraction
     ↓
ML Risk Analysis
     ↓
File Importance
     ↓
Risk Score Calculation
     ↓
Defense Policy
     ↓
EDR + LLM Analysis
     ↓
User Notification
</code></pre></body></html><!--EndFragment-->
</body>
</html>