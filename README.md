# spider_project (S.P.I.D.E.R)
Smart Predictive & Integrated Defect Evaluation Robot

설비 센서 데이터와 이미지 데이터를 통합 분석하여  
설비 이상 징후를 사전에 감지하고,  
제품 불량을 실시간으로 검출하는 AI 기반 스마트팩토리 시스템입니다.

---

#### 📌 프로젝트 개요
S.P.I.D.E.R는 스마트팩토리 환경을 가정하여  
설비 센서 데이터와 비전 데이터를 함께 활용하는  
**예지 보전 및 품질 검사 통합 시스템**입니다.

실시간 데이터 수집 → AI 분석 → 웹 대시보드 시각화까지  
하나의 흐름으로 연결된 구조를 목표로 설계되었습니다.

---

#### 🛠 사용 기술
- **Frontend**: React, Socket.io
- **Backend**: Flask, Spring Boot
- **AI**: LSTM (시계열 예측), YOLO (객체 탐지)
- **Database**: MySQL
- **Infra / Communication**: MQTT, Raspberry Pi

---

#### 👤 담당 역할

#### 1️⃣ 센서 데이터 기반 예지 보전 기능
- 온도, 습도, 소음 등 설비 센서 데이터 수집 및 처리
- LSTM 기반 시계열 모델을 활용한 다음 센서 값 예측
- 예측 결과를 기반으로 설비 상태 변화를 확인하는 로직 구현
- Flask 서버에서 모델 추론 API 구성 및 백엔드 연동
- 예측 결과를 프론트엔드 대시보드에 시각화

#### 2️⃣ 데이터 흐름 및 시스템 연동 경험
- MQTT 기반 실시간 센서 데이터 수신 구조 이해
- Flask ↔ Spring ↔ Frontend 간 데이터 흐름 파악
- 실시간 데이터 특성을 고려한 백엔드 처리 방식 경험

---

#### 🧠 작업 과정에서의 고민
센서 데이터는 단순한 값 비교만으로는  
설비 상태 변화를 직관적으로 파악하기 어렵다고 느꼈습니다.

이에 따라 **센서 값의 변화 추이와 예측 결과를 함께 시각화**하여  
설비 상태를 한눈에 확인할 수 있도록 구성했습니다.

---

#### 🔍 아쉬웠던 점 및 개선 방향
- 실제 산업 환경 데이터가 아닌 시뮬레이션 기반 데이터라는 한계가 있었습니다.
- **개선** : 향후 실제 설비 데이터가 확보된다면 위험도 산정 로직 고도화 및 모델 성능 개선을 진행해보고 싶습니다.
- 프로젝트 진행 당시에는 전체 시스템 흐름과 기능 구현에 집중하다 보니 실시간 데이터 증가에 따른 서버 부하나 확장성까지는 충분히 고려하지 못했습니다.
- **개선** : 이후 AI 모델을 실제 서비스에 적용하기 위해서는 데이터 처리 구조와 운영 관점의 설계가 중요하다는 점을 인식하게 되었습니다.   

---

#### 🔧 Post-Project Improvement

프로젝트 종료 이후 모델과 위험 기준을 개인적으로 보완한 버전은
아래 개인 레포에서 확인할 수 있습니다.

👉 [S.P.I.D.E.R Flask AI 개선 버전 링크](https://github.com/guswlsl1216/spider_flask)

---

#### 🔗 레포지토리 링크
- **Frontend**: [🔗 front Github](https://github.com/betterproject-dev/spider_front)
- **Backend (Flask)**: [🔗 Flask Github](https://github.com/betterproject-dev/spider_flask)  -  Python 기반 데이터 전처리 및 AI 모델 추론 엔진 <br/>
- **Backend (Spring)**: [🔗 Spring Github](https://github.com/betterproject-dev/spider_spring) - Java 기반 설비·이력 관리 및 비즈니스 로직 API
