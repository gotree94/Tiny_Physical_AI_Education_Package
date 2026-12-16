# Tiny Physical AI 교육·개발 마스터 기획서

> **하나의 공통 플랫폼으로, 다양한 로봇을, 원하는 기간과 수준에 맞춰 교육한다.**  
> Jetson Nano 4GB에서도 실행 가능한 Tiny Physical AI를 최소 기준으로 설계하고, Jetson Orin Nano 및 RTX 5090 PC에서 기능과 성능을 확장하는 교육·개발 전략이다.

- 문서 버전: 1.0
- 작성 기준: 2026-12
- 대상 과정: 2 ~ 3일 / 4 ~ 5일 / 3 ~ 4주
- 전문 분야: Tiny Alpamayo / Tiny VLA / Tiny AGV·AMR / Integrated Physical AI

![Tiny Physical AI 교육 플랫폼 개요](images/tiny_physical_ai_overview.png)

![](img/Tiny-Physical-AI-교육-로드맵-인포그래픽.png)

![](img/Tiny-Physical-AI-종합-교육-로드맵.png)

![](img/피지컬-AI-교육-플랫폼-로드맵.png)

---

## 목차

1. [기획 배경과 목표](#1-기획-배경과-목표)
2. [교육 플랫폼 전체 구조](#2-교육-플랫폼-전체-구조)
3. [하드웨어 전략: Jetson Nano와 Orin Nano](#3-하드웨어-전략-jetson-nano와-orin-nano)
4. [Tiny AI 메모리·모델 최적화](#4-tiny-ai-메모리모델-최적화)
5. [공통 Tiny Physical AI 아키텍처](#5-공통-tiny-physical-ai-아키텍처)
6. [4개 전문 프로젝트 트랙](#6-4개-전문-프로젝트-트랙)
7. [교육 기간별 운영 모델](#7-교육-기간별-운영-모델)
8. [12개 교육과정 카탈로그](#8-12개-교육과정-카탈로그)
9. [중기과정 상세 로드맵](#9-중기과정-상세-로드맵)
10. [공통 하드웨어 및 소프트웨어 플랫폼](#10-공통-하드웨어-및-소프트웨어-플랫폼)
11. [개발 순서 및 산출물](#11-개발-순서-및-산출물)
12. [교육 평가 및 성능 측정](#12-교육-평가-및-성능-측정)
13. [기술적 주의사항과 리스크](#13-기술적-주의사항과-리스크)
14. [Git 프로젝트 구조 제안](#14-git-프로젝트-구조-제안)
15. [최종 권고](#15-최종-권고)

---

## 1. 기획 배경과 목표

최근 LLM 및 멀티모달 모델은 모델 양자화, CPU/GPU 오프로딩, 메모리 매핑, SSD 기반 가중치 로딩 등으로 제한된 하드웨어에서 실행 가능성을 높이고 있다. 이 기획은 이러한 최적화 기술을 피지컬 AI 교육에 적용하는 것을 목표로 한다.

핵심은 고성능 하드웨어만 사용하는 것이 아니라, **제한된 메모리와 연산 능력을 가진 Jetson Nano급 장비에서도 작동하는 시스템을 먼저 설계하고, Orin Nano에서 확장하는 것**이다.

### 1.1 교육 목표

- 카메라·센서 데이터를 이용한 환경 인식
- 경량 Vision 모델 및 Tiny LLM의 로컬 추론
- 모델 양자화와 메모리 사용량 최적화
- LLM의 상황 이해와 행동 계획
- ROS 2 및 MCU 기반 실제 로봇 제어
- 시뮬레이션과 실제 로봇 간 Sim-to-Real
- 데이터 수집, 모델 개선, 성능 검증

### 1.2 원본 Alpamayo와 교육용 Tiny Alpamayo의 관계

NVIDIA Alpamayo는 자율주행을 위한 대규모 추론형 모델·도구 생태계의 사례다. 교육용 Tiny Alpamayo는 원본 모델을 단순 축소하거나 그대로 실행하는 것을 의미하지 않는다. 원본에서 다루는 핵심 기능을 작은 구성요소로 나누어 재구성한다.

| Alpamayo 계열 개념 | 교육용 Tiny 구현 |
|---|---|
| 영상 기반 환경 인식 | MobileNet / 경량 YOLO / OpenCV |
| 상황 이해 | 객체·차선·장애물 상태 표현 |
| 인과적 추론 | 상황-원인-결과 구조화 |
| 주행 계획 | 규칙 기반 계획 / MLP / GRU |
| 궤적 생성 | Waypoint / 속도 명령 |
| 차량 제어 | ROS 2 + MCU |

원본 모델과 동일한 성능·구조를 재현한다고 표현하지 않고, **기능적 교육용 프로토타입**으로 정의한다.

---

## 2. 교육 플랫폼 전체 구조

공통 코어와 4개 전문 트랙을 분리한다.

```mermaid
flowchart TB
    A["공통 코어<br/>Linux · Python · AI · Sensor · MCU · ROS 2"] --> B["Tiny Physical AI 공통 런타임"]
    B --> C["Tiny Alpamayo<br/>자율주행 자동차"]
    B --> D["Tiny VLA<br/>로봇팔"]
    B --> E["Tiny AGV/AMR<br/>모바일 로봇"]
    B --> F["Integrated Physical AI<br/>자율주행 + 로봇팔"]
    C --> G["Perception → Reasoning → Planning → Action"]
    D --> G
    E --> G
    F --> G
    G --> H["Simulation → Real Robot → Data Collection → Optimization"]
```

### 2.1 공통 코어

- Linux / Ubuntu / Git
- Python 및 C++
- OpenCV 및 경량 Vision AI
- Tiny LLM 및 로컬 추론
- 센서 입력 및 데이터 처리
- STM32 / ESP32 제어
- ROS 2 Node / Topic / Service / TF
- 성능 측정 및 로그 분석

### 2.2 공통 설계 원칙

1. AI 인식·추론과 실시간 모터 제어를 분리한다.
2. Nano에서 실행 가능한 최소 기능을 정의한다.
3. Orin Nano에서는 동일한 인터페이스로 모델을 확장한다.
4. 하드웨어 종속 코드는 드라이버·어댑터 계층으로 격리한다.
5. 교육생이 모델·데이터·하드웨어를 단계별로 교체할 수 있게 한다.

---

## 3. 하드웨어 전략: Jetson Nano와 Orin Nano

아래 사양은 대표 개발자 키트 기준이다. Jetson Nano는 4GB 모델, Orin Nano는 8GB 모델을 기준으로 비교한다.

| 항목 | Jetson Nano 4GB | Jetson Orin Nano 8GB |
|---|---:|---:|
| GPU 아키텍처 | Maxwell | Ampere |
| CUDA 코어 | 128 | 1,024 |
| Tensor Core | 없음 | 32 |
| 메모리 | 4GB LPDDR4 | 8GB LPDDR5 |
| 메모리 대역폭 | 약 25.6GB/s | 약 102GB/s |
| AI 성능 표기 | 세대가 다른 구형 플랫폼 | Super 구성 최대 67 INT8 TOPS |
| 교육상 역할 | 최소 실행·최적화 기준 | 고성능 추론·확장 기준 |

> Orin Nano Super의 성능 표기는 해당 Super 전력·소프트웨어 구성 기준이다. 모든 Orin Nano 보드가 동일한 조건에서 동작하는 것은 아니다.

### 3.1 역할 분담

| 시스템 | 담당 업무 |
|---|---|
| RTX 5090 PC | 데이터 생성, 모델 학습·변환, 시뮬레이션, 기준 성능 측정 |
| Jetson Orin Nano | 고성능 Edge AI 추론, 멀티모달 처리, 통합 검증 |
| Jetson Nano 4GB | 경량 추론, 양자화, 메모리 최적화, 최소 사양 검증 |
| Raspberry Pi | ROS 2 노드, 센서 인터페이스, 보조 컴퓨팅 |
| STM32 / ESP32 | 실시간 센서 수집, PWM, 엔코더, 안전 제어 |

### 3.2 호환성 원칙

Jetson Nano와 Orin Nano는 세대와 지원 소프트웨어 스택이 다르다. 동일한 OS 이미지와 CUDA/TensorRT 패키지를 무조건 공유하지 않는다.

- 공통 소스 코드와 ROS 메시지 인터페이스를 유지한다.
- 플랫폼별 빌드 설정과 컨테이너/패키지 버전을 분리한다.
- 실제 보드에서 설치 가능한 JetPack, CUDA, TensorRT, PyTorch, ROS 2 조합을 먼저 검증한다.
- 구형 Nano는 최신 프레임워크가 지원되지 않을 수 있으므로 C++ 및 호환 가능한 런타임을 우선 검토한다.

---

## 4. Tiny AI 메모리·모델 최적화

메모리 제약은 단순히 SSD를 연결하는 것으로 해결되지 않는다. 모델 가중치, KV Cache, 활성화 메모리, 런타임, 카메라 버퍼가 모두 RAM을 사용한다.

### 4.1 핵심 기술

| 기술 | 목적 | 교육 실험 |
|---|---|---|
| Quantization | 가중치 정밀도 및 크기 감소 | FP16 / INT8 / INT4 |
| CPU/GPU Offloading | 연산·가중치 배치 분산 | CPU only / GPU / 혼합 |
| Memory Mapping | 파일을 가상 메모리 공간에 매핑 | mmap 로딩 |
| SSD Offloading | RAM보다 큰 모델의 일부를 저장장치에서 읽기 | RAM 적재 대비 |
| Context 최적화 | KV Cache 사용량 제어 | 512 / 1024 / 2048 토큰 |
| 모델 분리 | Vision·Language·Policy 독립 실행 | 단일 모델 대비 |

### 4.2 중요한 현실적 제한

- SSD는 RAM과 같은 지연시간·대역폭을 제공하지 않는다.
- 랜덤 접근이 잦은 가중치 오프로딩은 추론 속도를 크게 저하시킬 수 있다.
- Jetson Nano의 저장장치 인터페이스와 연결 방식에 따라 SSD 성능이 달라진다.
- INT4 모델이 항상 INT8보다 빠른 것은 아니다. 하드웨어와 런타임 커널 지원이 중요하다.
- 구형 Maxwell GPU에서는 최신 양자화·TensorRT 기능이 제한될 수 있다.

### 4.3 권장 실험

| 실험 ID | 비교 | 측정 항목 |
|---|---|---|
| MEM-01 | FP16 / INT8 / INT4 | 모델 크기, RAM, 정확도 |
| MEM-02 | RAM 상주 / mmap | 로딩 시간, 토큰 생성 속도 |
| MEM-03 | CPU / GPU / 혼합 | Latency, 처리량 |
| MEM-04 | Context 길이 변경 | KV Cache, RAM |
| MEM-05 | SD / USB SSD / NVMe | 읽기 속도, 추론 지연 |
| MEM-06 | Vision과 LLM 동시 실행 | 총 RAM, FPS, 응답시간 |

**권장 전략:** 실제 로봇의 주행·조작 루프에 필요한 모델은 가급적 RAM에 상주시키고, SSD 오프로딩은 교육용 성능 실험이나 비실시간 작업에 우선 적용한다.

---

## 5. 공통 Tiny Physical AI 아키텍처

```mermaid
flowchart TB
    S["Camera · IMU · Encoder · LiDAR · Ultrasonic"] --> P["Perception"]
    P --> V["Vision: Detection · Tracking · Depth"]
    S --> F["Sensor Fusion / Localization"]
    V --> W["World State"]
    F --> W
    W --> R["Tiny Reasoning Engine"]
    R --> A["Action Policy / Planner"]
    A --> G["Safety Gate"]
    G --> ROS["ROS 2"]
    ROS --> MCU["STM32 / ESP32"]
    MCU --> M["Motor · Servo · Gripper"]
    M --> S
```

### 5.1 계층별 역할

| 계층 | 역할 | 대표 구현 |
|---|---|---|
| Sensor | 센서 데이터 취득 | Camera, IMU, Encoder, LiDAR |
| Perception | 물체·공간 인식 | OpenCV, MobileNet, YOLO |
| World State | 환경 상태 통합 | 객체 위치, 속도, 거리 |
| Reasoning | 상황 해석 및 작업 판단 | Tiny LLM, 규칙 엔진 |
| Planning | 경로·행동 생성 | Waypoint, MLP, GRU, Nav2 |
| Safety Gate | 위험 명령 차단 | 속도 제한, 충돌 정지 |
| Control | 실시간 구동 | MCU PID, PWM, Encoder |

### 5.2 안전 원칙

LLM은 모터 PWM이나 서보 목표값을 직접 무제한 출력하지 않는다.

LLM은 허용된 고수준 행동(예: STOP, TURN_LEFT, MOVE_TO_WAYPOINT, PICK)을 선택한다. 독립된 안전 계층이 센서 상태, 속도 제한, 작업 영역, 비상정지 상태를 검사한 후 MCU에 명령을 전달한다.

---

## 6. 4개 전문 프로젝트 트랙

### 6.1 Track A — Tiny Alpamayo: 소형 자율주행 자동차

**목표:** 카메라와 센서로 주행 상황을 인식하고, 위험을 판단하며, 안전한 주행 행동을 선택한다.

| 기능 | 구현 후보 |
|---|---|
| 객체 인식 | MobileNet SSD / 경량 YOLO |
| 차선·주행영역 | OpenCV 기반 |
| 거리 추정 | Stereo / Depth / 초음파 |
| 상황 추론 | Tiny LLM + 규칙 기반 검증 |
| 경로 계획 | Waypoint / MLP / GRU |
| 차량 제어 | ROS 2 + MCU |

**단계별 실습**
1. 카메라 캘리브레이션 및 영상 수집
2. 객체·차선·장애물 인식
3. 거리 및 상대 위치 추정
4. 상황-원인-결과 데이터 구성
5. 정지·감속·회피 정책 구현
6. Waypoint 및 속도 제어
7. 실제 주행 평가

**최종 결과:** 전방 환경을 인식하고 장애물에 대응하는 교육용 자율주행 미니카.

### 6.2 Track B — Tiny VLA: 로봇팔

**목표:** 자연어 명령과 카메라 입력을 바탕으로 로봇팔의 물체 조작을 수행한다.

| 기능 | 구현 후보 |
|---|---|
| 명령 이해 | Tiny LLM |
| 물체 인식 | 경량 Vision 모델 |
| 좌표 계산 | Camera Calibration |
| 관절 계산 | Forward / Inverse Kinematics |
| 행동 학습 | Behavior Cloning |
| 실행 | ROS 2 + MCU |

**단계별 실습**
1. 로봇팔 구조 및 관절 제어
2. 좌표계와 기구학
3. 카메라 기반 물체 위치 추정
4. 자연어 명령을 제한된 행동 명령으로 변환
5. Pick & Place 시연 데이터 수집
6. Behavior Cloning 정책 학습
7. 실제 조작 성공률 평가

**최종 결과:** 물체와 목표 위치를 인식하고 자연어 지시에 따라 Pick & Place를 수행하는 로봇팔.

### 6.3 Track C — Tiny AGV/AMR: 이동형 모바일 로봇

**목표:** 자신의 위치를 추정하고, 지도와 경로를 이용하여 목적지까지 자율 이동한다.

| 기능 | 구현 후보 |
|---|---|
| 구동 | Differential Drive |
| 위치 추정 | Encoder / IMU / Odometry |
| 거리 인식 | 2D LiDAR / Depth Camera |
| 지도 작성 | SLAM |
| 위치 추정 | Localization |
| 경로 계획 | ROS 2 Nav2 |
| 장애물 대응 | Costmap / Recovery |

**단계별 실습**
1. 모터·엔코더·IMU 연결
2. Odometry 계산
3. LiDAR 데이터 처리
4. ROS 2 TF 및 센서 메시지
5. SLAM 지도 작성
6. Localization 및 Nav2
7. 목적지 이동과 장애물 회피

**최종 결과:** 실내 지도에서 목적지를 지정하면 자율 이동하는 AGV/AMR.

### 6.4 Track D — Integrated Physical AI: 자율주행 + 로봇팔

**목표:** 모바일 로봇이 작업 장소로 이동하고, 로봇팔로 물체를 조작한 후 지정 장소로 운반한다.

```mermaid
flowchart LR
    A["Task Command"] --> B["Task Planner"]
    B --> C["Navigate to Object"]
    C --> D["Vision / Object Pose"]
    D --> E["Arm Pick"]
    E --> F["Navigate to Destination"]
    F --> G["Arm Place"]
    G --> H["Task Verification"]
```

**단계별 실습**
1. 모바일 베이스 및 로봇팔 통합
2. 이동 플랫폼 SLAM 및 Navigation
3. 로봇팔 기구학 및 좌표계 정합
4. 카메라 기반 물체 위치 인식
5. 작업 계획 및 행동 상태 머신
6. 이동·조작 통합
7. 작업 성공 여부 및 복구 동작

**최종 결과:** 물체를 찾아 이동하고, 집어서 목적지로 운반하는 모바일 매니퓰레이터.

---

## 7. 교육 기간별 운영 모델

| 구분 | 2~3일 | 4~5일 | 3~4주 |
|---|---|---|---|
| 성격 | 체험·입문 | 집중 실습 | 프로젝트 개발 |
| 목표 | AI와 로봇 연결 경험 | 실제 로봇 동작 | 설계·구현·검증 |
| 모델 | 사전 학습 모델 | 경량 모델 변경·비교 | 데이터 수집·학습·최적화 |
| 제어 | 제공 코드 활용 | ROS 2 및 MCU 수정 | 노드·제어 로직 직접 구현 |
| 결과물 | 미니 데모 | 동작하는 소형 로봇 | 완성형 프로젝트 |
| 평가 | 동작 확인 | 기능·성능 비교 | 설계·구현·성능·발표 |

### 7.1 2~3일 과정

- 1일차: Physical AI 개념, Jetson, 카메라, 센서, AI 추론
- 2일차: ROS 2, 행동 판단, MCU 연동, 미니 프로젝트
- 3일차(선택): 분야별 통합, 성능 확인, 발표

2일 과정은 사전 설치된 환경과 준비된 하드웨어를 사용한다. 모델 학습과 복잡한 환경 설치는 최소화한다.

### 7.2 4~5일 과정

| 일차 | 교육 내용 | 결과 |
|---|---|---|
| 1일 | Jetson, Linux, 카메라, 센서 | 데이터 입력 |
| 2일 | Vision AI, Tiny LLM | 인식·추론 |
| 3일 | ROS 2, MCU, 모터 | 로봇 제어 |
| 4일 | 분야별 프로젝트 | 자율 행동 |
| 5일 | 통합·최적화·발표 | 최종 시연 |

4일 과정은 5일차의 최적화 및 발표를 축약하거나 선택 과제로 운영한다.

---

## 8. 12개 교육과정 카탈로그

| 전문 분야 | 2~3일 체험형 | 4~5일 집중형 | 3~4주 프로젝트형 |
|---|---|---|---|
| Tiny Alpamayo | 카메라 자율주행 체험 | 인식·판단·회피 구현 | Tiny 자율주행 개발 |
| Tiny VLA | AI 로봇팔 체험 | Vision 기반 조작 | Tiny VLA 및 행동학습 |
| Tiny AGV/AMR | 모바일 로봇 체험 | 센서 기반 자율이동 | SLAM/Nav2 개발 |
| Integrated AI | 이동·조작 체험 | 운반·Pick & Place | 통합 Physical AI 개발 |

### 과정별 차별화

**Tiny Alpamayo**
- 2~3일: 객체 인식 및 장애물 정지
- 4~5일: 차선·장애물·상황 판단·회피
- 3~4주: Sensor Fusion·Trajectory·데이터 기반 개선

**Tiny VLA**
- 2~3일: 색상 물체 인식 및 Pick & Place
- 4~5일: 자연어 명령과 좌표 변환
- 3~4주: 시연 데이터·Behavior Cloning·정책 개선

**Tiny AGV/AMR**
- 2~3일: 목적지 이동 및 장애물 정지
- 4~5일: Odometry·LiDAR·ROS 2
- 3~4주: SLAM·Localization·Nav2

**Integrated Physical AI**
- 2~3일: 이동 후 물체 집기 데모
- 4~5일: 이동·조작 상태 머신 통합
- 3~4주: 작업 계획·좌표 정합·복구·평가

---

## 9. 중기과정 상세 로드맵

3~4주 과정은 주 5일, 하루 6~7시간을 가정한다. 총 교육시간은 약 90~140시간이다.

### 9.1 공통 기초 1주차

| 일차 | 주제 | 주요 내용 |
|---|---|---|
| 1일 | Linux / Python / Git | 개발환경, 패키지, 프로젝트 관리 |
| 2일 | 임베디드 및 센서 | Arduino, STM32, ESP32, UART/I2C/SPI |
| 3일 | Vision AI | OpenCV, CNN, 객체 검출 |
| 4일 | Edge AI | Jetson, ONNX, TensorRT 개념 및 실습 |
| 5일 | Tiny LLM | 로컬 추론, 양자화, Context |

### 9.2 전문화 2~3주차

| 트랙 | 2주차 | 3주차 |
|---|---|---|
| Alpamayo | Calibration, 객체·차선·장애물, Depth, Sensor Fusion | Tiny Reasoning, 경로·속도, Waypoint, 주행 제어 |
| VLA | 로봇팔, 좌표계, Calibration, 객체 인식, IK | 자연어 명령, Behavior Cloning, Action Policy |
| AGV/AMR | 차동구동, Encoder, IMU, Odometry, LiDAR, ROS 2 | SLAM, Localization, Nav2, 장애물 회피 |
| Integrated | 모바일 베이스, 로봇팔, 좌표계 및 기구학 | Vision, 작업 계획, 이동·조작 통합 |

### 9.3 4주차 선택 모듈

| 주제 | 내용 |
|---|---|
| Tiny AI Optimization | INT8/INT4, 메모리, CPU/GPU Offloading, SSD |
| Model Training | Fine-tuning, Behavior Cloning |
| Simulation | Gazebo, Isaac Sim, MuJoCo |
| Sim-to-Real | 시뮬레이션과 실제 로봇 비교 |
| Evaluation | FPS, Latency, 정확도, 메모리 |
| Capstone | 통합 프로젝트 및 발표 |

Isaac Sim은 고성능 PC 수량이 제한된 경우 소수의 시뮬레이션 스테이션을 공동 활용하고, 나머지 교육생은 Gazebo 또는 실제 로봇 실습을 병행한다.

---

## 10. 공통 하드웨어 및 소프트웨어 플랫폼

### 10.1 컴퓨팅 플랫폼

| 장치 | 주요 역할 |
|---|---|
| Jetson Nano 4GB | 최소 실행 사양 및 경량 최적화 |
| Jetson Orin Nano | 고성능 Edge AI 및 통합 추론 |
| Raspberry Pi | ROS 2 보조 노드, 센서 인터페이스 |
| STM32 | 실시간 모터·센서 제어 |
| ESP32 | 저비용 센서·액추에이터 노드 |
| RTX 5090 PC | 모델 학습·변환·시뮬레이션 |

### 10.2 로봇별 구동부 및 센서

| 로봇 | 구동부 | 주요 센서 | 추가 구성 |
|---|---|---|---|
| 자율주행 자동차 | DC 모터, 조향 서보 | Camera, IMU, 거리 센서 | 차체 |
| 로봇팔 | Servo / BLDC | Camera, Encoder | Gripper |
| AGV/AMR | 차동구동 모터 | LiDAR, IMU, Encoder | 이동 플랫폼 |
| 통합형 | 이동 모터 + 관절 모터 | Camera, LiDAR, IMU | 로봇팔, Gripper |

### 10.3 소프트웨어 스택

| 계층 | 기술 후보 |
|---|---|
| OS | Ubuntu / Jetson Linux |
| 개발 | Python / C++ / Git |
| Vision | OpenCV / MobileNet / YOLO |
| 모델 형식 | PyTorch / ONNX |
| 추론 | ONNX Runtime / TensorRT / llama.cpp 계열 검토 |
| 로봇 미들웨어 | ROS 2 |
| MCU 통신 | UART / CAN / USB / Micro-ROS |
| 시뮬레이션 | Gazebo / Isaac Sim / MuJoCo |
| 데이터 | CSV / JSON / rosbag |

**주의:** Jetson Nano에서 모든 최신 패키지가 설치되는 것은 아니다. 각 장비별 검증된 소프트웨어 버전표를 별도로 관리한다.

---

## 11. 개발 순서 및 산출물

### 11.1 권장 개발 순서

1. 공통 Tiny AI 플랫폼
2. Tiny AGV/AMR
3. Tiny Alpamayo
4. Tiny VLA
5. Integrated Physical AI
6. 교육과정 패키징

AGV/AMR를 먼저 개발하면 센서, ROS 2, 모터 제어, Odometry 등 공통 기술을 실제 장비에서 검증할 수 있다.

### 11.2 5개 핵심 산출물

| 산출물 | 포함 내용 |
|---|---|
| 공통 플랫폼 설계서 | Jetson, 모델, 메모리, ROS 2, MCU |
| 하드웨어 설계서 | 자동차, 로봇팔, AGV, 통합형 |
| AI 모델 및 데이터 | Vision, LLM, VLA, 학습 데이터 |
| 교육과정 | 2~3일, 4~5일, 3~4주 |
| 실습 패키지 | 소스, 회로도, CAD, README, 평가자료 |

### 11.3 개발 단계별 완료 기준

| 단계 | 완료 기준 |
|---|---|
| 공통 플랫폼 | Nano/Orin에서 공통 메시지 인터페이스 검증 |
| AGV/AMR | 지도 작성, 위치 추정, 목적지 이동 |
| Alpamayo | 환경 인식, 위험 판단, 안전 정지·회피 |
| VLA | 명령 해석, 물체 인식, 조작 수행 |
| 통합형 | 이동·조작 작업의 연속 실행 |
| 교육 패키지 | 강의자료, 실습코드, 평가표, 초기화 절차 |

---

## 12. 교육 평가 및 성능 측정

### 12.1 AI 성능

- 객체 검출 정확도: Precision / Recall / mAP
- Vision 처리 속도: FPS
- LLM 응답 지연: First Token Latency / Tokens per Second
- 모델 용량: MB / GB
- 메모리 사용량: RAM / GPU 메모리
- CPU/GPU 사용률
- 전력 및 온도

### 12.2 로봇 성능

| 분야 | 평가 지표 |
|---|---|
| 자율주행 | 경로 완주율, 충돌·정지 성공률, 경로 오차 |
| 로봇팔 | Pick 성공률, 위치 오차, 작업 시간 |
| AGV/AMR | 목적지 도달률, 위치 오차, 장애물 회피 |
| 통합형 | 전체 작업 성공률, 작업 시간, 복구 성공률 |

### 12.3 교육생 평가

1. 기본 기능 구현
2. 데이터 수집 및 분석
3. AI 모델 및 제어 통합
4. 성능 측정과 개선
5. 최종 시연 및 기술 발표

---

## 13. 기술적 주의사항과 리스크

### 13.1 Nano와 Orin의 호환성

- Jetson Nano는 구형 Maxwell GPU 기반이다.
- 최신 JetPack 및 TensorRT 기능을 모두 지원하지 않는다.
- Orin Nano와 Nano의 빌드·패키지 환경을 구분한다.
- 공통 API와 메시지 규격을 유지한다.

### 13.2 SSD 오프로딩

- SSD는 RAM 대체재가 아니다.
- 비실시간 추론과 모델 로딩 실험부터 적용한다.
- 실시간 제어용 모델은 RAM 상주를 우선한다.
- 저장장치 연결 방식과 실제 처리량을 측정한다.

### 13.3 실시간 제어와 안전

- LLM은 고수준 행동 결정에 사용한다.
- MCU는 주기적 제어와 안전 정지를 담당한다.
- 비상정지와 속도 제한은 AI와 독립적으로 구현한다.
- 실제 주행은 저속·제한된 실험 공간에서 시작한다.

### 13.4 교육 운영

- 교육 전 Jetson 이미지와 패키지 버전을 고정한다.
- 카메라, 센서, 모터의 예비 부품을 준비한다.
- 사전 설치된 실습 환경을 제공한다.
- 단기과정은 설치·학습 시간을 줄이고 체험 중심으로 운영한다.
- 중기과정은 교육생이 직접 데이터와 코드를 수정하도록 한다.

---

## 14. Git 프로젝트 구조 제안

```text
Tiny_Physical_AI/
│
├── 00_Common_Platform/
│   ├── Jetson_Setup/
│   ├── Tiny_LLM/
│   ├── Vision_AI/
│   ├── Memory_Optimization/
│   ├── ROS2/
│   └── MCU_Interface/
│
├── 01_Tiny_Alpamayo/
│   ├── Hardware/
│   ├── Perception/
│   ├── Reasoning/
│   ├── Trajectory/
│   └── Control/
│
├── 02_Tiny_VLA/
│   ├── Robot_Arm/
│   ├── Vision/
│   ├── Kinematics/
│   ├── Behavior_Cloning/
│   └── Action_Policy/
│
├── 03_Tiny_AGV_AMR/
│   ├── Hardware/
│   ├── Odometry/
│   ├── SLAM/
│   ├── Navigation/
│   └── Control/
│
├── 04_Integrated_Physical_AI/
│   ├── Mobile_Manipulator/
│   ├── Task_Planning/
│   └── Integration/
│
├── 05_Curriculum/
│   ├── Short_2_3_Days/
│   ├── Short_4_5_Days/
│   └── Medium_3_4_Weeks/
│
├── 06_Datasets/
├── 07_Evaluation/
├── 08_Documentation/
└── README.md
```

---

## 15. 최종 권고

이 사업의 핵심 차별화는 고성능 Jetson을 활용하는 데 있지 않다.

**Jetson Nano 4GB에서도 실행 가능한 Tiny Physical AI를 설계하고, Orin Nano에서는 같은 시스템을 확장하며, RTX 5090 PC에서는 학습과 검증을 수행하는 계층형 교육 플랫폼**을 만드는 데 있다.

### 우선 추진할 개발 항목

1. Jetson Nano / Orin Nano 공통 실행환경과 소프트웨어 호환성 표
2. Tiny LLM 및 Vision 모델의 메모리·속도 비교 실험
3. 공통 ROS 2 및 MCU 인터페이스
4. Tiny AGV/AMR 기준 하드웨어 플랫폼
5. 네 가지 전문 트랙의 공통 실습 모듈
6. 12개 교육과정의 강의안·실습서·평가표

### 핵심 운영 전략

- 공통 코어는 한 번 개발하고 네 트랙에서 재사용한다.
- 단기과정은 사전 준비된 환경으로 완성도 높은 체험을 제공한다.
- 중기과정은 데이터·모델·제어를 직접 개발하도록 한다.
- Nano를 최소 실행 기준으로 삼고 Orin Nano를 확장 기준으로 삼는다.
- 모든 교육과정은 실제 동작과 정량적 성능 평가를 포함한다.

> **최종 비전: 하나의 Tiny Physical AI 플랫폼을 기반으로 자율주행, 로봇 조작, 물류 자동화, 통합형 지능 로봇까지 확장 가능한 모듈형 교육 생태계를 구축한다.**

---

## 참고 자료 및 공식 문서

실제 개발을 시작할 때는 아래 공식 자료에서 하드웨어 및 소프트웨어 지원 상태를 다시 확인한다.

- NVIDIA Jetson: https://developer.nvidia.com/embedded/jetson
- NVIDIA Jetson Linux Developer Guide: https://docs.nvidia.com/jetson/
- NVIDIA Isaac Sim: https://developer.nvidia.com/isaac/sim
- ROS 2 Documentation: https://docs.ros.org/
- ROS 2 Navigation: https://navigation.ros.org/
- Gazebo: https://gazebosim.org/
- Hugging Face: https://huggingface.co/
- llama.cpp: https://github.com/ggml-org/llama.cpp

*본 문서는 교육 기획 및 개발 아키텍처 초안이다. 특정 모델의 Jetson Nano 구동 가능성, 정확한 FPS, 메모리 요구량은 실제 보드·JetPack·모델 버전·양자화 방식으로 검증해야 한다.*
