# TC Bonder 2.0
### AI-Assisted Educational Flip Chip Thermo-Compression Bonder Digital Twin Simulator

![Version](https://img.shields.io/badge/Version-V0.6-blue)
![CAD](https://img.shields.io/badge/CAD-Fusion%20360-orange)
![Platform](https://img.shields.io/badge/Platform-Web%20Simulator-green)
![Development](https://img.shields.io/badge/Development-AI%20Assisted-purple)

## 1. Project Overview | 프로젝트 개요

본 프로젝트는 반도체 첨단 패키징 공정에 사용되는 Flip Chip Thermo-Compression Bonder의 구조와 동작 원리를 학습하기 위한 교육용 가상 장비 개발 프로젝트이다.

중간과제에서 설계한 Fusion 360 기반 장비를 바탕으로 3D CAD 모델, 온도 및 하중 제어 알고리즘, 비전 정렬, 자동 공정 시퀀스, 안전 인터록 시스템을 통합하였다.

생성형 AI를 활용하여 코드 개발, 알고리즘 통합, 오류 분석 및 사용자 인터페이스 개선을 수행하였다.

## 2. Project Objectives | 개발 목표

- 실제 장비 설계 형상을 활용한 3D 가상 장비 구현
- 온도, 하중 및 정렬 조건에 따른 공정 제어 구현
- 자동 본딩 시퀀스 및 실시간 모니터링 구현
- 장비 이상 상황에 대한 안전 인터록 및 Troubleshooting 구현
- 시뮬레이션 결과의 정량적 분석 및 데이터 저장
- GitHub 기반 협업 및 버전 관리

## 3. System Architecture | 시스템 구성

| Module | Function |
|---|---|
| 3D CAD Model | Fusion 360 기반 19개 부품 시각화 |
| Motion Control | Z축, XY Stage 및 Theta 회전 제어 |
| Force Controller | PID 기반 본딩 하중 제어 |
| Temperature Controller | PI 기반 온도 제어 |
| Vision Alignment | 위치 및 회전 오차 보정 시뮬레이션 |
| HMI | 공정 조건 입력 및 실시간 모니터링 |
| Safety Interlock | 이상 감지 및 공정 정지 |
| Data Analysis | 제어 성능 분석 및 CSV 출력 |

## 4. Automatic Bonding Sequence | 자동 본딩 공정

1. ALIGN — 칩과 기판의 위치 정렬
2. HEAT — 목표 온도까지 가열
3. APPROACH — 본딩 헤드 하강
4. PRESS — 목표 하중 인가
5. DWELL — 설정 온도 및 하중 유지
6. RELEASE — 하중 해제 및 헤드 상승
7. COOL — 냉각
8. COMPLETE — 공정 종료 및 결과 분석

## 5. Development History | 개발 이력

| Version | Major Improvements |
|---|---|
| V0.1 | 3D CAD 시각화 및 수동 모션 제어 |
| V0.2 | 자동 본딩 시퀀스 및 실시간 그래프 |
| V0.3 | 안전 인터록, 이상 상황 주입 및 비상 정지 |
| V0.4 | 오류 진단, Troubleshooting 및 실행 이력 관리 |
| V0.5 | Developer A와 B의 제어 및 HMI 통합 |
| V0.6 | 통합 시스템 오류 수정 및 안정성 개선 |

## 6. Safety and Troubleshooting | 안전 및 오류 진단

| Fault | System Response |
|---|---|
| Overheat | 온도 이상 감지 및 공정 정지 |
| Overload | 하중 이상 감지 및 공정 정지 |
| Sensor Failure | 센서 유효성 오류 감지 |
| Alignment Failure | 정렬 오류 감지 및 공정 정지 |
| Emergency Stop | 비상 정지 및 구동 제한 |

이상 상황 발생 시 경고 메시지와 점검 방향을 제공하며, 오류 발생 시점의 시뮬레이션 데이터를 기록한다.

## 7. Simulation Results | 시뮬레이션 검증 결과

### Normal Operation — V0.6

Process recipe: 150°C / 30 N / 10 s

| Performance Indicator | Result |
|---|---:|
| Peak Temperature | 150.01°C |
| Peak Force | 30.08 N |
| Temperature Overshoot | 0.00% |
| Force Overshoot | 0.28% |
| Temperature Settling Time | 20.0 s |
| Force Settling Time | 0.3 s |
| Dwell Temperature Bias | 0.090°C |
| Dwell Force Bias | 0.003 N |
| Recorded Samples | 560 |
| Process Result | COMPLETE |

정상 공정과 이상 상황 시뮬레이션을 통해 자동 공정 시퀀스, 제어 알고리즘, 오류 감지 및 데이터 기록 기능의 동작을 확인하였다.

## 8. How to Run | 실행 방법

1. TC_Bonder_HMI_V06.html 파일을 다운로드한다.
2. Chrome 또는 Microsoft Edge에서 파일을 실행한다.
3. Process Recipe에서 목표 온도, 하중 및 유지 시간을 설정한다.
4. START AUTO 버튼을 눌러 자동 본딩 공정을 실행한다.
5. 실시간 그래프와 Run Analysis를 확인한다.
6. Fault Injection 기능을 활용하여 장비 이상 상황을 실습한다.
7. CSV 파일을 출력하여 공정 결과를 분석한다.

## 9. Repository Contents | 파일 구성

| File | Description |
|---|---|
| 01_Force_Control.ipynb | 하중 PID 제어 |
| 02_Temperature_Control.ipynb | 온도 PI 제어 |
| 03_Vision_Alignment.ipynb | 비전 정렬 알고리즘 |
| 04_Integrated_Control_Demo.ipynb | 통합 제어 시뮬레이션 |
| TC_Bonder_A_Module.zip | Developer A 개발 모듈 |
| TC_Bonder_Manual_V01.html | 초기 수동 제어 모델 |
| TC_Bonder_HMI_V02.html | 자동 공정 모델 |
| TC_Bonder_HMI_V03.html | 안전 기능 추가 모델 |
| TC_Bonder_HMI_V04.html | 진단 기능 개선 모델 |
| TC_Bonder_HMI_V06.html | 최종 통합 시뮬레이터 |
| cad_model.json | 3D CAD 형상 데이터 |
| tc_bonder_run_summary.csv | 시뮬레이션 실행 결과 |

## 10. Team Collaboration | 역할 분담

### Developer A

- Force PID Control
- Temperature PI Control
- Vision Alignment Algorithm
- Integrated Control Module

### Developer B

- 3D CAD Visualization
- Equipment Motion Control
- Human-Machine Interface
- Automatic Bonding Sequence
- Safety Interlock and Troubleshooting
- Simulation Data Analysis

두 개발자의 결과물을 GitHub Branch, Commit, Pull Request, Code Review 및 Merge를 통해 관리하고 통합하였다.

## 11. AI-Assisted Development | AI 활용

- 장비 구동 및 제어 코드 개발 지원
- CAD 형상 데이터 변환 및 시각화
- 웹 기반 HMI 설계
- 제어 알고리즘 통합
- 코드 오류 분석 및 디버깅
- 테스트 시나리오 설계 및 결과 분석
- 기술 문서 작성 지원

## 12. Limitations and Future Work | 한계 및 향후 개선 방향

본 시스템은 교육용 가상 프로토타입으로, 실제 장비의 센서 측정값이 아닌 시뮬레이션 모델 및 합성 센서 데이터를 사용한다.

실제 장비 적용을 위해서는 물리적 접촉 검증, 센서 교정, 열·구조 해석 연계, 제어 파라미터 최적화 및 하드웨어 안전 검증이 추가적으로 필요하다.

---

**TC Bonder 2.0 | Advanced Semiconductor Packaging Engineering**

AI-Assisted Design · Simulation · Control · System Integration
