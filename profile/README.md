
<div align="center">

  <img width="600" alt="banner" src="https://github.com/user-attachments/assets/278b425a-9771-4fd2-b1cd-529e8e76e864" />

  <h3>이 길로 보내도 될까, 데이터로 답합니다.</h3>
  <p>공공데이터와 AI를 활용한 어린이 통학로 위험 분석 서비스</p>
  <p>2026 안양시 공공데이터 AI활용 대학생 경진대회 · 팀 아이좋아</p>

  <a href="https://ibom-web.vercel.app/"><strong>🔗 서비스 바로가기</strong></a>

</div>

---
## 00. Architecture
<img width="1920" height="1080" alt="ibom_architecture_people" src="https://github.com/user-attachments/assets/be5d2445-66c7-4d71-b858-3bfcf150527e" />

## 01. Project Overview | 프로젝트 소개

**아이봄**은 어린이의 통학로 위험을 공공데이터로 분석하고, AI를 통해 위험도와 판단 근거를 제공하는 서비스입니다.

단순히 아이의 현재 위치를 확인하는 것을 넘어, 아이가 지나가는 길의 위험도를 확인하고 부모에게는 판단 근거를, 아이에게는 이해하기 쉬운 안내를, 행정에는 개선 우선순위를 제공합니다.

| 학부모 | 어린이 | 행정 |
| :---: | :---: | :---: |
| 통학로 위험도 및 판단 근거 확인 | 위험구역별 이해하기 쉬운 안내 | 개선 후보지와 우선순위 확인 |

---

## 02. Problem | 문제 정의

안양시 2023~2025년 교통사고 데이터 3,818건을 분석한 결과, 사고 위험은 지역과 환경에 따라 고르게 분포하지 않았습니다.

| 분석 항목 | 결과 |
| :--- | ---: |
| 전체 사고 심각 비율 | 28.0% |
| 횡단 중 사고 심각 비율 | **56.0%** |
| 어린이 피해 사고 중 운전자 과실 | **65/68건 (약 96%)** |

아이봄은 어린이에게 주의를 요구하는 것에 그치지 않고, 통학로 자체의 위험을 파악할 수 있도록 설계했습니다.

---

## 03. Key Features | 핵심 기능

### 3-1. 위험도 지도 및 맞춤 안내

<p align="center">
  <img width="160" alt="app-risk-map" src="https://github.com/user-attachments/assets/70622f61-4591-4b8d-ae06-da22650295f3" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img width="160" alt="app-risk-alert" src="https://github.com/user-attachments/assets/b989a703-4555-4de2-aba5-34785d814509" />
</p>

<p align="center">
  <b>위험도 지도 · 위험구역 안내</b>
</p>

- 아이의 위치·방향과 위험도 4색 지도
- 사고 이력 및 위험도 판단 근거 제공
- 부모와 어린이를 위한 맞춤형 안내

### 3-2. 위험구역 분석 대시보드

<p align="center">
  <img width="520" alt="web-risk-dashboard" src="https://github.com/user-attachments/assets/b94f0110-b604-42af-91ca-e1379594de81" />
</p>

사고 이력과 환경 데이터를 바탕으로 위험구역 및 격자별 위험도를 시각화합니다.

### 3-3. 행정용 분기 리포트

<p align="center">
  <img width="480" alt="admin-report" src="https://github.com/user-attachments/assets/ba8e8be1-e7d0-4d33-bd04-f8beb472f09e" />
</p>

학부모 제보를 사고 이력 및 CCTV 데이터와 결합하고, 개선 후보지의 우선순위를 제시하는 분기 리포트로 연결합니다. 최종 행정 판단은 현장 확인을 거칩니다.

---

## 04. Public Data | 공공데이터 활용

| 데이터 | 활용 목적 |
| :--- | :--- |
| TAAS 교통사고 데이터 | 사고 위험도 산정 |
| 공공데이터포털 사고다발지역 | 위험구역 교차검증 |
| 행정안전부 CCTV 표준데이터 | 주변 환경 조건 분석 |
| 안양시 어린이보호구역 데이터 | 보호구역 관련 모델 입력값 산출 |
| 공간정보오픈플랫폼 브이월드 | 지도 시각화 |

- 교통사고 3,818건 중 3,815건 좌표 확보
- 사망사고 46건 모두 유지
- 사고 이력이 없는 370개 격자도 평가

---

## 05. AI Pipeline | AI 분석 구조

<p align="center">
  <img width="560" alt="ai-pipeline" src="https://github.com/user-attachments/assets/3617c549-3017-4dd0-8050-4911919c0cff" />
</p>

| 단계 | 기술 | 역할 |
| :--- | :--- | :--- |
| 위험구역 도출 | DBSCAN | 사고 데이터를 기반으로 위험구역 79개 도출 |
| 위험도 예측 및 설명 | XGBoost + SHAP | 819개 격자의 위험도 예측과 판단 근거 제시 |
| 안내문 생성 | LLM | 분석 결과를 부모·어린이용 안내문으로 변환 |

생성형 AI는 위험도를 직접 판단하지 않습니다. 산출된 등급, 사고 건수, EPDO, 판정 이유를 읽기 쉬운 문장으로 변환하며, 숫자 대조 및 안전 단정 표현 차단을 거칩니다.

<p align="center">
  <img height="100" alt="mascot-parent" src="https://github.com/user-attachments/assets/64d69cca-9d8f-45fa-9e58-5df56f4eaa39" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img height="100" alt="mascot-child" src="https://github.com/user-attachments/assets/df8ac46d-e177-405a-961f-07f84b3ea6eb" />
</p>

**부모용 안내 예시**

> 흥안대로 교차로에서 3년간 사고 60건, 사망 1건·중상 13명이 있었습니다. 이 교차로를 피하는 경로로 보내주세요.

**아이용 안내 예시**

> 이 큰 사거리는 크게 다친 사람이 있던 곳이야. 다른 길로 돌아가자.

---

## 06. Validation | 모델 검증

### 6-1. 위험구역 교차검증

<p align="center">
  <img width="190" alt="risk-validation" src="https://github.com/user-attachments/assets/5c722d3a-407d-44ac-8167-34160d77a12f" />
</p>

DBSCAN으로 도출한 위험구역과 공식 사고다발지역을 비교한 결과, 공식 118개소 중 95개소가 겹쳤습니다(약 81%).

### 6-2. 사고 예측 성능

2023~2024년 조건으로 학습하고 2025년 사고 여부를 기준으로 평가했습니다.

| AUC | PR-AUC | Precision | Recall |
| :---: | :---: | :---: | :---: |
| **0.892** | **0.868** | 0.796 | 0.748 |

<p align="center">
  <img width="520" alt="model-performance" src="https://github.com/user-attachments/assets/fe097a91-f652-413b-abe2-ca5e38b25219" />
</p>

### 6-3. 생성형 AI 검증

226개 구역의 안내문에 대해 숫자 원본 대조 및 안전 단정 표현 검증을 진행했으며, 발표 자료 기준 전량 통과 및 문장 중복 0건을 기록했습니다.

---

## 07. Differentiation | 서비스 차별성

**기존 서비스가 '어디 있나'를 묻는다면, 아이봄은 '이 길이 괜찮나'를 묻습니다.**

<p align="center">
  <img width="560" alt="service-comparison" src="https://github.com/user-attachments/assets/ee0c774d-c381-45f1-9d9b-ebdeebcffa95" />
</p>

---

## 08. Tech Stack | 핵심 기술

<p align="center">
  <img src="https://img.shields.io/badge/DBSCAN-3498DB?style=flat-square" />
  <img src="https://img.shields.io/badge/XGBoost-FF6600?style=flat-square" />
  <img src="https://img.shields.io/badge/SHAP-7952B3?style=flat-square" />
  <img src="https://img.shields.io/badge/LLM-333333?style=flat-square" />
  <img src="https://img.shields.io/badge/VWorld-4CAF50?style=flat-square" />
</p>

| 구분 | 기술 |
| :--- | :--- |
| 공간 군집 분석 | DBSCAN |
| 위험도 예측 | XGBoost |
| 설명 가능한 AI | SHAP |
| 자연어 안내 생성 | LLM |
| 공간정보 | 브이월드 |

---

## 09. Our Team | 팀 아이좋아

| 박준태 | 문서인 | 강성은 |
| :---: | :---: | :---: |
| 팀원 | 팀원 | 팀원 |

---

## 10. Project | 프로젝트 정보

- **대회:** 2026 안양시 공공데이터 AI활용 대학생 경진대회
- **팀명:** 아이좋아
- **서비스명:** 아이봄
- **서비스:** [ibom-web.vercel.app](https://ibom-web.vercel.app/)

> 본 페이지의 분석 수치, 모델 평가 결과 및 서비스 비교는 아이봄 발표 자료를 기준으로 작성되었습니다.

---

<div align="center">

  <img width="100" alt="mascot-walking" src="https://github.com/user-attachments/assets/32f62271-4322-4a1c-8704-adcfdc0e6780" />

  <h3>아이가 덜 조심해도 되는 길로, 아이봄.</h3>

  <img width="130" alt="logo-orange" src="https://github.com/user-attachments/assets/88738f91-25e0-406f-b8a2-d93c19a43fe6" />

</div>
