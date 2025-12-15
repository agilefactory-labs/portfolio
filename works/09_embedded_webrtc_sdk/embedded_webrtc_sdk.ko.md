# 💻 Embedded Linux WebRTC SDK 

**Role:** Developer

Embedded Linux WebRTC SDK는 ARM·x86 기반 Embedded Linux 기기에서 실시간 영상·음성·데이터 통신을 안정적으로 제공하기 위해 개발된 경량 WebRTC 엔진 및 Embedded Linux SDK입니다.

본 SDK는 Capture → Encode → Transport(WebRTC) → Decode → Render로 이어지는 전체 A/V 파이프라인을 임베디드 환경에 적합하도록 최적화했으며, 저사양 디바이스에서도 WebRTC가 동작할 수 있도록 메모리·처리 흐름을 전반적으로 경량화했습니다.

Native WebRTC Stack의 복잡한 내부 구조를 캡슐화하고 Peer·Signaling·Stream 중심의 고수준 API를 제공하여, 임베디드 제품 개발자가 내부 엔진 로직을 다루지 않고도 WebRTC 기능을 빠르게 연동할 수 있도록 SDK 형태로 설계되었습니다.

---

## 🚀 Summary (핵심 요약)

- **WebRTC 경량화 및 최적화**: Native WebRTC 엔진을 Embedded 환경에 맞게 경량화하고 저사양 SoC에서도 안정적으로 동작하도록 구조 개선.
- **멀티 Vendor SoC 포팅 및 상용 수준 검증**: ARM·x86 기반 다양한 칩셋에 WebRTC Stack을 포팅하고 실환경 테스트를 통해 상용 수준의 안정성을 확보.
- **개발자 친화적 SDK 제공**: 일관된 API와 문서·샘플·기술지원 체계를 구축하여 개발 편의성을 향상.
- **제품 홍보 및 시연 기기 제작**: 전시·데모 환경용 시연 기기 및 테스트 애플리케이션을 제작해 프로모션 및 PoC 과정에 활용.

---

## 📌 System Architecture
![Embedded WebRTC SDK Architecture](assets/embedded_webrtc_sdk_architecture.png)

---

## 🔥 Responsibilities (주요 역할)

### 1) WebRTC Native Stack Porting (ARM · x86)
- Raspberry Pi B+, Pi 2, Rockchip 2928/3128, Intel Edison 등 5종 이상의 SoC 포팅
- GN/Ninja 기반 크로스 컴파일 환경 구성
- WebRTC 빌드 플래그 최적화 및 모듈 커스터마이징
- V4L2·ALSA 환경에 맞춘 Capture/Output 구조 정비

### 2) 저사양 디바이스 엔진 최적화
- 불필요 모듈 제거 및 패킷 처리 경량화
- 메모리 사용량 최소화
- 고부하 모듈 리팩터링 및 CPU 사용률 개선

### 3) Embedded WebRTC SDK 개발
- Peer/Connection/Signaling 기반 고수준 API 설계
- Local/Remote Stream 인터페이스 제공
- Connect/Stream/Data/Error Observer 구조 설계
- Resolution/Framerate/Audio 옵션 런타임 조정 기능
- 엔진 내부 로직 완전 캡슐화로 개발자 경험 개선

### 4) 실사용 기반 품질 검증 및 연동 지원
- Web/Native 간 상호 호환성 검증
- 저대역폭·고지연 환경 테스트 수행
- 장시간(24h+) 스트레스 테스트 및 Restart Loop 대응 검증
- 실서비스 개발팀과의 WebRTC 연동 지원

---

## 🧱 Tech Stack

- **Native**: C/C++, Embedded Linux  
- **Media**: WebRTC Stack, V4L2, ALSA  
- **Platform**: ARM, x86  
- **Build**: GN/Ninja, Cross Toolchain  
- **Network**: ICE, SRTP, DTLS, Custom Signaling  

---

## 🏆 Achievements (주요 성과)

- **Embedded 실시간 통신 기술 확보**: 성능 제약이 큰 임베디드 환경에서 WebRTC Native Stack을 완전 포팅해 상용 수준의 안정성·지연 시간을 확보하며 고난도 기술 과제를 성공적으로 수행했습니다.
- **공식적인 기술 역량 인정**: 이종 SoC 환경 문제와 실시간 미디어 처리 난제를 해결한 공로로 발주사로부터 우수 기술 성과 표창을 수여받았습니다.
- **신규 서비스·디바이스 개발 기반 마련**: 개발된 SDK는 화장실 비상벨, 소형 IoT 영상 장치, 토이 제품 등 후속 서비스 개발의 핵심 기반 기술로 활용되었습니다.
- **국제 전시를 통한 기술 소개**: Intel Developer Forum(IDF) 부스에서 SDK 데모를 운영하며 기술을 소개할 기회를 가졌으며, 특히 Edison 칩셋 기반 WebRTC 적용 사례가 기술적 가치로 긍정적인 평가를 받았습니다.

