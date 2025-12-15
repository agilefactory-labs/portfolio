# 💻 VoIP Media Engine (컴포넌트 기반 실시간 미디어 엔진)

**Role:** Main Architect & Core Developer (전체 설계, 코어 및 컴포넌트 개발)

VoIP Media Engine은 기존 기능별 Layer로 고착화된 Monolithic 구조의 확장성 한계를 극복하기 위해 설계된 **컴포넌트 기반(Component-based)의 Native 실시간 미디어 처리 엔진**입니다.

Source, Filter, Codec, Sink 등 미디어 처리의 각 단계를 독립적인 컴포넌트로 모듈화하여, 음성/영상 통화뿐만 아니라 PTT(Push-to-Talk), 영상 공유, 실시간 스트리밍 등 다양한 서비스에 유연하게 재사용할 수 있는 범용 엔진을 목표로 개발되었습니다.

Android, iOS, Windows, Linux 등 멀티플랫폼 환경에서 상용 수준의 품질을 확보하였으며, 국내 주요 통신사 및 글로벌 제조사 제품에 탑재되어 안정성을 검증받았습니다.

---

## 🚀 Summary

### 요구사항
* **VoIP 필수 품질 확보:** 낮은 지연(Low Latency), 정교한 A/V Sync, 필수 전/후처리 기술(AEC, NS, DTX, FEC, PLC, AGC) 내재화.
* **구조적 유연성:** Monolithic의 복잡성을 해소하고, 다양한 코덱과 플랫폼, 서비스 요구사항(대체 이미지/영상 전송, Rate Adaptation 등)을 수용할 수 있는 아키텍처.
* **High Performance:** 메모리/CPU 자원 최적화 및 Hardware Codec 적극 활용.
- **멀티플랫폼:** 4개 OS(Android/iOS/Linux/Win32)에서 동일하게 동작
- **범용성:** VoIP 통화 외 다른 실시간 미디어 서비스에도 엔진 코어 재사용 가능.

### 해결 방안
- **Component-based Architecture:** 미디어 처리 단위를 모듈화하고, 비즈니스 로직에 따라 컴포넌트 그래프(Graph)를 동적으로 구성하여 코드 재사용성 극대화.
* **Direct Integration Strategy (Zero Overhead):** FFmpeg 같은 무거운 통합 프레임워크를 지양하고, 필요한 코어 로직과 오픈소스 코덱만을 직접 연동(Direct Binding)하여 불필요한 성능 누수(Performance Leak) 제거.
- **Platform Abstraction:** OS 종속적 요소(Thread, Socket)는 PAL로, 포팅 차이가 큰 UI/Media 등은 별도 컴포넌트로 격리하여 유지보수 효율화.
* **Robust Network Logic:** 와이파이 환경의 패킷 몰림(Burst)과 지터를 방어하기 위한 **독자적인 Jitter Buffer 알고리즘** 연구 개발.
* **Custom Engine:** 네트워크 변동 상황에서도 품질을 보장하는 자체 Bitrate Adaptation 로직 및 대체 영상 처리 컴포넌트 개발.

---

### 📌 System Architecture

![VoIP Media Engine Architecture](assets/voip_media_engine_architecture.png)

---

### 🔥 Responsibilities

#### Core Architecture & Pipeline 설계 / 개발
- **Component 설계:** 입출력 노드를 가지는 컴포넌트의 기본설계와 각 컴포넌트 간의 연결 및 상태 관리를 담당하는 기능을 비롯한 **엔진 코어 프레임워크** 개발
- **파이프라인 설계:** Source(입력) → Filter(가공) → Codec(압축) → Sink(출력/전송)로 이어지는 데이터 흐름을 노드 기반 그래프로 설계하고 제어하는 로직 개발
* **Zero-copy 시스템:** 대용량 미디어 데이터를 처리할 때 메모리 복사로 인한 성능 저하를 막기 위해, Reference Counting 기반의 MediaBuffer 구조를 설계하여 데이터 이동 비용을 최소화
* **Base Components:** 데이터 흐름을 분기(Tee)하거나, 여러 입력 중 하나를 선택(Select)하고, 비동기 처리를 위한 큐(Queue)를 구성하는 등 파이프라인 제어에 필수적인 기본 컴포넌트들을 개발

#### Audio Processing
- **Codec Components:** AMR-NB/WB, G.711, Opus, SILK, AAC, PCM 등 다수 코덱 컴포넌트 개발
- **Audio DSP Pipeline:** AEC(에코 캔슬링), NS(노이즈 억제), AGC, VAD(음성 감지) 등 통화 품질에 직결되는 DSP 모듈들을 컴포넌트화 하여 파이프라인에 통합하고, 다양한 단말 환경에서 최적의 소리를 낼 수 있도록 튜닝 
* **고성능 자체 알고리즘 개발:** 오픈소스에만 의존하지 않고, 성능 최적화를 위해 **오디오 Normalize** 로직과 네트워크 지터/패킷 손실을 방어하는 고성능 **Jitter Buffer** 및 PLC(Packet Loss Concealment) 적용 알고리즘을 독자적으로 연구하여 구현

#### Video Processing
* **Codec Components:** H.263, H.264, MJPEG, VP8 등 비디오 코덱 컴포넌트 개발
- **코덱 직접 연동:** 통합 프레임워크 오버헤드 없이 오픈소스 Software Codec 라이브러리를 직접 연동.
* **H/W 가속:** 플랫폼별 **Hardware Codec(Encoder/Decoder)** 의 Native API를 엔진에 직접 바인딩하여 고성능/저전력 구현.
- **영상 처리 로직 구현:** 색상 공간 변환(Color Space Conversion), 해상도 조절(Rescaling) 등의 영상 처리 로직 개발

#### Real-time Transmission & Adaptation
- **RTP/RTCP Stack:** RFC 표준 패킷 Packetize/Depacketize, DTMF 전송, A/V Sync 로직 구현.
- **Bitrate Adaptation Engine:** RTCP APP 패킷을 이용한 자체 대역폭 추정 알고리즘 적용, 실시간 해상도/비트레이트 동적 제어

#### Session Forwarding
- **효율적인 미디어 라우팅:** 멀티 세션 환경에서 미디어 스트림을 전달할 때, 불필요한 디코딩/인코딩 과정을 거치지 않고 패킷 단위로 바이패스(Bypass)하거나 교차 연결하는 구조를 설계하여 기능 확장
- **대체 영상:** 해당 기능으로 카메라 영상 대신 대체 이미지나 영상을 송출하는 기능을 개발

#### Cross-Platform Engineering
- **API Abstraction:** JNI(Android), Objective-C++(iOS), Win32 API 등 상이한 네이티브 환경을 단일 C++ 인터페이스로 통일.
- **Build System:** Make 기반의 멀티플랫폼 통합 빌드 환경 구성.

---

### 🧱 Tech Stack

- **Language:** C, C++, Java
- **Media Protocol:** RTP, RTCP, RTSP
- **Codec & Format:** H.264, VP8/VP9, G.711, AMR-NB/WB, Opus, SILK, PCM, YUV, MJPEG
- **Signal Processing:** AEC, AGC, NS, VAD, PLC, FEC, Jitter Buffer
- **Platform API:** Android NDK (MediaCodec), iOS, Windows (DShow/MF)
- **Architecture:** Component-based Pipeline, Platform Abstraction Layer
- **ETC:** JNI, Objective-C++, Native Library, Real-time Media Processing  

---

### 🏆 Achievements

- **상용화 및 안정성 검증:** 국내 유·무선 통신사 및 글로벌 단말 제조사의 핵심 커뮤니케이션 모듈로 탑재되어 대규모 사용자가 이용하는 실제 서비스 환경에서 안정성을 입증.
- **비즈니스 유연성 확보:** 초기 VoIP 엔진으로 개발되었으나, 유연한 구조 덕분에 - - **PTT(무전기) 솔루션** 및 **실시간 영상 공유 솔루션**으로 빠르게 파생 개발하여 판매 성과 달성.
- **품질 고도화:** 독자 연구한 지터버퍼 및 QoS 알고리즘을 통해 열악한 WiFi 환경에서도 우수한 패킷 처리 및 품질 입증.
- **개발 효율화:** 단일 엔진 코드로 다양한 OS(Android, iOS, Windows, Linux)를 커버하여 플랫폼별 개발 비용 절감.
