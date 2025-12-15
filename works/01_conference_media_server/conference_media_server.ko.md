# 💻 WebRTC Conference Media Server Platform

**Role:** Main Architect & Core Developer

Google Meet 수준의 엔터프라이즈 화상회의 서비스 구축 및 PaaS 사업화를 위한 미디어 서버 플랫폼을 자체 개발했습니다.

널리 알려진 MCU/SFU 구현방법이나 기존의 WebRTC 미디어서버 오픈소스 솔루션들은 엔터프라이즈급 기능 확장성의 한계, 불필요한 Wrapper로 인한 리소스 낭비, 그리고 블랙박스 이슈로 인한  커스터마이징의 한계가 존재했습니다.

이를 극복하기 위해 Go 언어 기반의 WebRTC 스택(Pion)을 활용하여 전송 계층부터 미디어 처리, 비즈니스 로직까지 독자적으로 자체 미디어서버를 구현했습니다

---

## 🚀 Summary (핵심 요약)

### 목표
- **고성능 SFU 서버**
    - SFU(Selective Forwarding Unit) 방식을 채택하여 서버 리소스 효율 극대화
    - 단일 회의실 최대 200명 접속, 49개 영상(7x7 Grid) 동시 표출 지원
- **다기능 지원**
    - 화면 공유, 오디오 레벨 미터, 사용자 정의 레이아웃
    - 오디오 활동 감지(VAD) 기반 자동 화면 전환 기능 제공
- **최적화**
    - 미디어 서버 및 클라이언트 성능 최적화, 네트워크 대역폭 절감
    - 네트워크 상태 변화에 따른 적응형 처리 (Adaptive Streaming)
- **플랫폼화**
    - 사내 서비스를 넘어 외부 판매가 가능한 PaaS 형태의 API 및 SDK 구조 제공
- **부가기능**
    - 화상회의 녹화 기능, RTMP 재송출 기능

### 핵심 기술 요소
- **Media Processing**: RTP/RTCP 패킷 레벨 제어 및 분석.
- **Signaling**: SDP(Session Description Protocol) 기반의 커스텀 협상 로직.
- **Codec Control**: VP8/H.264 영상 코덱 및 Opus 오디오 코덱 핸들링

---

## 📌 System Architecture

![architecture](./assets/conference_media_server_architecture.png)

---

## 🔧 Responsibilities (주요 역할)

### 1) 코어 엔진 아키텍처 설계 및 구현
- 동시 참여자 200명, 동시 표출 49개의 고확장성/고성능을 보장하는 미디어서버 설계
- **transceiver 기반 미디어서버 독자 구현**: Pion(Go WebRTC Library)을 활용하여 미디어 서버의 모든 코어 기능을 독자적으로 설계 및 개발
- 최신 **SFU(Selective Forwarding Unit)** 를 근간으로 하는 transceiver 기반 구조를 채택하여 성능과 확장성을 동시에 확보

### 2) 커스텀 통신 프로토콜 및 시그널링
- 일반적인 WebSocket 방식의 WebRTC 시그널링을 넘어, 자체 서비스 환경에 최적화된 협상 과정 및 보안 프로토콜 구축
- **자체 WebRTC 협상(Signaling) 방식 구현**: WebRTC 협상 과정을 심층 연구하여 불필요한 오버헤드를 줄이고 통신 효율 극대화
- 유연한 시스템 활용을 위한 PaaS 형태의 **인증 방안**을 자체적으로 설계 및 개발하여 플랫폼의 안정성 확보


### 3) 고급 오디오/비디오 처리 및 사용자 경험
- 참여자별로 **커스텀 영상 표출 배열** 지원 방안 구현
- **오디오 슬롯 기반 음성 표출 방식 연구 및 적용**: 오디오 채널 처리 및 오디오 활동에 따른 화상 표출 자동 우선순위 결정 알고리즘을 개발하여 복잡한 회의 환경에서도 사용자 경험을 극대화
- **Audio Prioritization**: 오디오 활동(Voice Activity Detection)에 따라 발화자의 영상을 자동으로 우선순위 처리하고 표출하는 알고리즘 개발


### 4) 미디어 품질 최적화
- 클라이언트-서버 간 대역폭 변화에 따른 미디어 품질 적응 처리 및 서버 리소스 절감을 통한 운영 효율화
- **Simulcast & Layering**: 다중 품질 영상 스트림 처리를 통해 클라이언트 대역폭 절감 기술 구현.
- **WebRTC 네트워크 품질** 대응 문제(P2P와 SFU 경유 통신의 근본적 차이)를 자체 구현으로 해결


### 5) 인프라 구축 및 시스템 안정성 확보 (Infra & DevOps)
- **동시성 제어 및 상태 관리**: Redis Cluster를 심도 있게 활용하여 다중 회의방 개설 시 발생하는 Race Condition 및 중복 생성 문제를 원천 차단.
- **관제 시스템 구축**: TimescaleDB와 Grafana를 연동하여 실시간 미디어 품질 메트릭(Packet Loss, RTT, Jitter) 수집 체계 구축 및 OpenSearch 기반 디버깅 환경 마련.
- **Kubernetes 기반 배포**: AWS EKS 환경에서 Auto-scaling 및 리소스 관리를 위한 인프라 아키텍처 설계 (초기 PoC 및 인프라 팀 이관).


### 6) 녹화 및 재송출 시스템 구현 (Recording & Streaming)
- **독립적 녹화 프로세스**: 실제 회의실에 '참여자'처럼 접속하여 화면과 소리를 캡처하고 렌더링 된 화면을 녹화/RTMP로 재송출하는 독립 시스템 설계.
- **Headless Client 아키텍처**: 화상회의 녹화 구현을 위해 가상 웹 클라이언트를 CEF(Chromium Embedded Framework)기반으로 개발하여 서버 사이드에 배치.
- 미디어 서버의 안정성을 해치지 않고 클라이언트 화면과 동일한 형태의 고품질 합성 녹화 결과물을 보장하는 **창의적 아키텍처** 구축.


### 7) 기술 리딩 (Leadership)
- **Full-stack PoC 개발**: 기획 단계에서 Vue.js로 웹 클라이언트 PoC를 선행 개발하여 프론트엔드 팀의 개발 가이드라인 제시.
- **모바일 최적화 가이드**: 안드로이드 WebRTC 라이브러리 소스 레벨 분석을 통해 모바일 팀의 이슈 해결 리딩 및 수정 방안 가이드.
- **PaaS API 설계**: 외부 개발자가 쉽게 연동할 수 있는 직관적인 플랫폼 API 및 SDK 구조 설계.

---

## 🧱 Tech Stack
- **Core**: Go, C++, WebRTC
- **Infra & DevOps**: AWS EKS, Kubernetes, Helm, ArgoCD, EC2 API/Batch
- **Data & State**: Redis Cluster, MySQL
- **Observability**: OpenSearch, TimescaleDB, Grafana
- **Client (PoC)**: Vue.js, JavaScript
- **CEF (Chromium Embedded Framework)**

---

## 🏆 Achievements (주요 성과)
- **글로벌 솔루션 경쟁력 확보**
    - 개발된 플랫폼이 국내 대기업의 사내 표준 화상회의 시스템으로 채택되어 실제 운영됨.
    - 내부 벤치마크 테스트 과정에서 글로벌 상용 솔루션과 비교하여 화상 품질, 연결 속도 측면에서 비교 우위를 평가를 받음.

- **PaaS 사업 모델 확장**
    - 1개 서비스를 넘어, API 및 SDK 형태의 플랫폼 비즈니스로 확장하여 기술 자산 가치를 증대시킴.
