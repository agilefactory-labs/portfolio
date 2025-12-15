# 애자일팩토리

## 🏢 애자일팩토리에 대하여

애자일팩토리는 **실시간 미디어·저지연 스트리밍 방송·클라우드** 분야에 특화된 기술 전문 조직입니다. 국내 주요 ICT 기업에서 서비스 및 플랫폼을 직접 설계·구축해 온 경험을 기반으로, 방송, 화상회의, CCTV, Native(Embedded) 미디어엔진 등 고난도 도메인에서 **End-to-End 기술 역량** 을 제공합니다.

우리는 단순 개발을 넘어 **아키텍처 설계 -> 코어 엔진 개발 -> 클라우드 운영 -> 품질 최적화**까지 전체 기술 스택 전반을 직접 다루며, 고객 요구에 맞는 신뢰도 높은 기술 솔루션을 제안합니다.

---


## ⚙️  핵심 역량

#### ■ 실시간 미디어  
실시간 미디어 기술 전반에 대해 클라이언트부터 서버까지 End-to-End로 구현해온 경험을 보유하고 있습니다. 멀티플랫폼 기반의 클라이언트 미디어엔진은 국내 주요 유·무선 통신사 및 글로벌 제조사의 상용 서비스에 적용된 바 있으며, 서버 영역에서는 200명 동시접속 및 49 참여자 비디오 동시노출을 처리하는 고성능 미디어 서버를 설계·구현하였습니다. 또한 Janus·Jitsi 기반 분산형 미디어 서버 운영 경험을 보유하고 있으며, RTP/RTCP, A/V Sync, Jitter Buffer, Network Adaptation, Media DSP 등 실시간 품질을 결정하는 핵심 요소를 직접 구현·튜닝해 온 노하우를 기반으로 다양한 네트워크·디바이스 환경에서 발생하는 문제를 정교하게 진단·해결할 수 있습니다.

#### ■ 저지연 스트리밍 방송 
RTSP·RTMP 등 다양한 입력 소스를 안정적으로 수집하고, 서비스 목적에 적합한 HTTP 기반 라이브 스트리밍 포맷으로 변환·전송할 수 있는 백엔드 구조를 설계합니다. 입력 스트림을 저지연 재생에 적합한 적응형 스트리밍 형태로 가공하는 파이프라인을 구성하고, HLS -> LowLatency HLS 등 여러 전송 방식을 지원하여 다양한 디바이스 환경에서도 일관된 품질을 제공할 수 있습니다. 대규모 동시 접속에도 안정적으로 동작하도록 스토리지 기반 확장형 저장 구조와 CDN·캐시 계층을 결합해 전송 부하를 효율적으로 분산하며, 스트림 상태·전송 이벤트·백엔드 작업 흐름을 실시간으로 추적·제어할 수 있는 비동기 처리 구조를 적용해 전체 스트리밍 흐름의 신뢰성과 지연 특성을 최적화합니다.

#### ■ 임베디드 / 네이티브 SDK 개발  
ARM 및 x86 Embedded Linux 디바이스에서 동작하는 경량 WebRTC 엔진과 실시간 통신 SDK를 자체 개발한 경험을 보유하고 있습니다. V4L2/ALSA 기반 Media I/O 제어와 다양한 플랫폼에서 재사용 가능한 Capture → Encode → Transport → Decode -> Render 파이프라인 구성, Android/iOS 등 멀티플랫폼 환경에서도 통일된 Native Media Engine을 제공함으로써 IoT·모바일·PC 기반의 실시간 기능을 안정적으로 구현합니다.

#### ■ 시스템 아키텍처 및 기술 리딩  
Kubernetes 기반 Cloud-Native 아키텍처 설계 경험을 바탕으로, 실시간 서비스 특성에 맞는 안정적 구조와 운영 자동화를 구축합니다. Control Plane 기반 멀티 노드 오케스트레이션, 부하 기반 분산 처리, 장애 대응 체계 설계 등을 통해 서비스 품질을 보장하는 아키텍처를 제안할 수 있으며, PL 역할을 포함한 기술 기획·PoC·구조 개선 등 프로젝트 전반을 리드합니다.

---

## 🧩 기술적 접근 방식

애자일 팩토리는 문제 정의 단계부터 아키텍처 설계, 개발, 운영까지 전체 과정을 책임감 있게 수행하며, 고객 서비스가 요구하는 지연·품질·안정성 요소를 중심으로 구조적 최적화를 진행합니다. 빠른 PoC로 핵심 기능을 검증한 뒤 이를 체계화하고 고도화하는 방식을 통해 안정성과 확장성을 모두 갖춘 서비스를 구축합니다.

또한 명확한 문서화와 효율적인 협업 프로세스를 기반으로 유지보수와 기능 확장이 용이한 구조를 지향하며, 단순한 개발 대행이 아닌 고객사와의 장기적 신뢰에 기반한 기술 파트너십을 가장 중요한 가치로 삼고 있습니다.

---

## 🚀 대표 프로젝트

아래 목록은 실시간 미디어·플랫폼 분야에서 다루어 온 주요 프로젝트들을 정리한 것입니다.  
각 프로젝트의 상세 기술 구조와 역할은 works/ 디렉토리 내 개별 페이지에서 확인할 수 있습니다.

#### **01. Conference Media Server**
대규모 화상회의 환경에서 실시간 미디어 처리 및 분산 전송 구조를 설계한 프로젝트입니다.  
🔗 [`상세 보기`](./works/01_conference_media_server/conference_media_server.ko.md)

#### **02. Cloud Meeting Service**
클라우드 기반 실시간 화상회의 SaaS 플랫폼으로, UI·백엔드·미디어를 통합 설계한 서비스입니다.  
🔗 [`상세 보기`](./works/02_cloud_meeting_service/cloud_meeting_service.ko.md)

#### **03. Multi-Streamer Broadcasting**
여러 스트리머의 영상·음성을 동시 수집·합성해 송출하는 실시간 방송 플랫폼입니다.  
🔗 [`상세 보기`](./works/03_multi_streamer_broadcasting/multi_streamer_broadcasting.ko.md)

#### **04. VoIP Media Engine**
음성·영상 기반의 실시간 통신을 위한 Native Media Engine을 설계·구현한 프로젝트입니다.  
🔗 [`상세 보기`](./works/04_voip_media_engine/voip_media_engine.ko.md)

#### **05. Live Painting System**
실시간 드로잉·수업 기능을 제공하는 고성능 인터랙션 미디어 시스템입니다.  
🔗 [`상세 보기`](./works/05_live_painting_system/live_painting_system.ko.md)

#### **06. UCC Media System Refactoring**
기존 대규모 미디어 시스템을 MSA 기반으로 재설계해 안정성·확장성을 개선한 프로젝트입니다.  
🔗 [`상세 보기`](./works/06_ucc_media_system_refactoring/ucc_media_system_refactoring.ko.md)

#### **07. Cloud CCTV Platform**
RTSP 기반 CCTV 스트림을 클라우드에서 안정적으로 수집·변환·저장·재생하는 플랫폼입니다.  
🔗 [`상세 보기`](./works/07_cloud_cctv_platform/cloud_cctv_platform.ko.md)

#### **08. Cloud Live/VOD CMS**
대규모 라이브·VOD 콘텐츠를 업로드·저장·검색·배포하는 클라우드 CMS 엔진입니다.  
🔗 [`상세 보기`](./works/08_cloud_live_vod_cms/cloud_live_vod_cms.ko.md)

#### **09. Embedded WebRTC SDK**
ARM/x86 Embedded Linux 디바이스용 경량 WebRTC Native SDK 개발 프로젝트입니다.  
🔗 [`상세 보기`](./works/09_embedded_webrtc_sdk/embedded_webrtc_sdk.ko.md)

#### **10. SoC Platform Media Engineering**
다양한 SoC 환경에서 실시간 미디어 엔진을 포팅·최적화한 프로젝트입니다.  
🔗 [`상세 보기`](./works/10_soc_platform_media_engineering/soc_platform_media_engineering.ko.md)

---


## 👥 구성원 정보

애자일팩토리는 **20년 이상의 실시간 미디어·플랫폼 기술 경험을 지닌 엔지니어** 들이 각자 전문 분야를 살려 실시간 미디어 시스템 전반을 폭넓게 커버합니다.   

### 👤 테크 리드 & 시스템 아키텍트 (20+ 년)  

**학력**  
- KAIST 산업공학과 (기계공학 부전공)

**전문 역량**  
- WebRTC/VoIP 기반 실시간 미디어 서버 및 PaaS 개발  
- C/C++/Go 기반 Native Media Engine 및 프로토콜 구현  
- Embedded/IoT 디바이스 미디어 엔진  
- Sync/Jitter Buffer·Rate Adaptation 등 코어 기술 설계  
- 온프레미스 및 클라우드 환경 인프라 구축
- 대규모 미디어 처리 시스템 MSA 설계  

**경력 요약**  
- Kakao Enterprise - 실시간 미디어 아키텍트
- Cyworld - 미디어서버팀 팀장
- TiSquare - VoIP/미디어 엔진 개발 리더
- ThinMultimedia - 멀티미디어 미디어엔진 개발 리더
- NeoMTel - 터미널개발팀 팀장
- 다수 기업에서 PL/아키텍트 역할 수행 
- EdTech 플랫폼 기술총괄


---

### 👤 소프트웨어·미디어 엔지니어 (10+ 년) 

**학력**  
- 한양대학교 공학대학원 컴퓨터공학 석사

**전문 역량**  
- Go/C/C++ 기반 실시간 미디어·서비스 개발
- Cloud/On-Prem 고가용성·확장성 아키텍처 설계
- 실시간 통신(WebRTC·VoIP) 프로토콜 설계 및 기술 개발
- 저지연 스트리밍 파이프라인 설계 및 최적화
- 국내·해외 엔지니어링 팀 PL 및 협업 리딩

**경력 요약**  
- NAVER Cloud - PL·백엔드 설계·개발  
- Kakao Enterprise - 백엔드 설계·개발  
- AfreecaTV - 기술 기획·풀스택 개발
- TiSquare - 임베디드 및 네이티브 SDK 개발
  
---

## 📞 연락처  
- GitHub: https://github.com/agilefactory-labs  
- Email: contact@agilefactory.net
