# 💻 SoC & 플랫폼 미디어 엔지니어링

**Role:** Tech Lead / 개발

DMB 미들웨어 솔루션 공급 프로젝트에 참여하여, 핵심 코어인 **자체 개발된 C언어 기반 미디어 엔진을 타겟 시스템에 맞게 이식(Porting)하고 최적화**하는 업무를 전담하여 수행했습니다.

단순한 소스 코드 이식을 넘어, 각 제조사에서 제공하는 **BSP(Board Support Package)와 하드웨어 스펙을 면밀히 분석**하고, 이에 맞춰 미디어 엔진을 커스터마이징했습니다. 이를 통해 아키텍처가 상이한 Windows, WinCE, Android 등 다양한 플랫폼과 SoC 환경에서 미디어 엔진이 안정적으로 동작하도록 상용화에 성공했습니다.

또한 안드로이드 기반 단말 제조사의 신규 미디어 기능 개발 요청에 대응하기 위해, 기존 어플리케이션 레벨의 접근 방식이 아닌 **Android Framework 소스 코드 자체를 수정하고 기능을 확장하는 시스템 레벨의 개발**을 주도했습니다.

이 과정에서 요구사항을 온전히 시스템에 탑재하기 위해 다음과 같은 심도 있는 개발을 수행했습니다.

- **Android Framework Development:** 하드웨어 드라이버 및 커널 영역부터, Native C++ 라이브러리 계층, 그리고 상위 Java Application 프레임워크 계층까지 전체 스택을 아우르는 수정을 진행했습니다.
- **IPC & Service Binder Design:** 각 계층 간의 유기적인 데이터 통신과 제어를 위해 새로운 시스템 서비스를 정의하고, 이를 위한 **바인더(Binder)를 직접 설계 및 추가**하여 미디어 처리 파이프라인을 구축했습니다.
- **Hardware Integration:** 제조사 고유의 하드웨어 가속 블록(이미지 버퍼, 이미지 처리, 이미지 믹싱, 인/디코더 등)을 직접 연동하여 시스템 성능 및 리소스 효율을 극대화했습니다.

---

## 🚀 Summary

### 핵심 역량
- **System Level Development:** 제조사 Android Framework(Native C++)의 구조적 분석 및 소스 코드 수정을 통한 시스템 기능 확장 및 커스터마이징
- **Hardware Interfacing:** H/W SoC 고유의 Video Processor, Graphic Accelerator, Encoder/Decoder 및 OpenMAX IL 등 SoC 벤더가 제공하는 하드웨어 가속 IP 직접 제어
- **Embedded Optimization:** 리소스가 제한된 WinCE 및 초기 Android 환경에서 메모리 풀(Memory Pool) 관리, 링 버퍼(Ring Buffer) 최적화, 스레드 동기화를 통한 퍼포먼스 튜닝
- **Network Media Streaming:** UDP/TCP 소켓 프로토콜 설계부터 MPEG-2 TS over RTP 등 표준 프로토콜까지, 유무선 네트워크 환경에서의 저지연(Low-Latency) 미디어 전송 기술 구현

---

## 📌 Architecture

#### TDMB 미디어엔진 (Android) Architecture
![tdmb_media_engine_android](assets/tdmb_media_engine_android.png)

#### 커스텀 스트림 재생 기능 Architecture
![custom_stream_playback](assets/custom_stream_playback.png)

#### 실시간 화면 전송 S/W Architecture
![screen_casting_software](assets/screen_casting_software.png)

---

## 🔥 Responsibilities (주요 역할)

### 1. TDMB 방송 수신 및 재생 솔루션 (Cross-Platform)
자체 미디어 엔진 소스를 기반으로 Windows, WinCE, Android 등 다양한 OS와 칩셋 환경에서 안정적인 방송 수신과 재생이 가능하도록 최적화하여 제조사에 SDK 형태로 공급 및 상용화했습니다.

#### Windows 기반 PC 플레이어 개발
- **디코딩 엔진 포팅:** USB 수신 동글로부터 유입되는 MPEG-2 TS(Transport Stream) 신호를 실시간으로 처리하기 위해 디코딩 엔진을 x86/Windows 환경에 맞게 포팅
- **UI/UX 개발:** Windows MFC 프레임워크를 활용하여 채널 스캔, 방송 시청 및 녹화 기능을 갖춘 전용 플레이어 개발

#### WinCE 임베디드 미디어 엔진 최적화
- **Media BSP 연동:** 각 칩셋 벤더(Alchemy, Samsung)에서 제공하는 Media BSP를 엔진과 연동, 하드웨어 가속기를 사용하여 CPU 점유율을 감소시킴
- **메모리 및 버퍼 최적화:** 가용 메모리가 부족한 임베디드 환경 특성을 고려하여, 링 버퍼(Ring Buffer) 및 Zero-Copy 기법을 사용해 데이터 복사 오버헤드 최소화

#### Android 내장형 TDMB 솔루션 상용화
- **자체 엔진 기반 최적화:** 당시 안드로이드 표준 미디어 프레임워크인 OpenCore를 사용하지 않고, 자체 개발 미디어 엔진을 탑재하여 영상 출력 및 성능 최적화
- **OpenMAX IL 직접 제어:** Android 상위 레벨에서 H/W 디코더 연동이 가능한 API가 부재하여, Native(C++) 단에서 OpenMAX IL 인터페이스를 직접 호출해 오버헤드를 줄이고 디코딩 성능 극대화
- **고급 기능 구현:** 타임머신(Time-Shift), 실시간 스트림 녹화, 백그라운드 오디오 재생 기능 구현

### 2. 스크린 미러링 및 실시간 스트리밍 엔진 (Android Framework)
단말제조사의 요청으로 TV에서 송출하는 화면을 단말에서 동시에 재생하는 **TV 미러링 기능**을 개발하였으며, 반대로 단말의 화면과 소리를 다른 디바이스로 전송하는 **스크린 캐스팅 기능**을 연구개발 하였습니다. 두 가지 모두 단말 제조사의 Android Framework 소스 코드 전반을 직접 수정 및 추가하여 적용하였습니다.

#### TV 미러링 서비스 재생 기술
- **프레임워크 개조:** TV에서 송출하는 비디오/오디오 스트림을 수신하고 디먹싱 및 암호화를 해제하여 디코딩 후 화면에 출력하는 전체 파이프라인을 프레임워크 내부에 구현했습니다. 이를 제어할 수 있는 시스템 서비스(Binder) 및 인터페이스를 설계했습니다.
- **보안 규격(HDCP) 준수:** 프리미엄 콘텐츠 재생 시 저작권 보호를 위해 HDCP(High-bandwidth Digital Content Protection) 호환 모듈을 프레임워크 레벨에서 연동하여 암호화 전송을 구현했습니다.
- **기술 내재화 및 확장:** - 해당 기술을 제조사의 전 단말 공통 기능으로 탑재하기 위해, 제조사와 협업하여 시스템 서비스 수정 및 안정화 작업을 수행했습니다.
    - **커스텀 스트림 지원:** TV 송출 스트림뿐만 아니라 범용으로 사용할 수 있도록 커스텀 오디오/비디오 스트림 재생 기능을 안드로이드 프레임워크에 추가했습니다. 이를 위해 새로운 소스 형태를 처리할 수 있도록 Android Media Service Binder에 항목을 추가하고, Stagefright Player를 수정하는 등 연관된 요소들을 Framework에 반영했습니다.

#### 실시간 화면 전송(Screen Casting) 기술 선행 개발
- **독자 전송 기술 개발:** Miracast 표준화 이전, **UDP/TCP 소켓 통신**을 기반으로 Android 단말 화면을 PC나 동글로 전송하는 저지연(Low-Latency) 프로토콜을 구현하고 최적화했습니다.
- **Audio Capture 구현:** Android Framework의 **AudioFlinger**를 수정하여 단말에서 재생되는 오디오 신호를 캡처하는 기능을 구현했습니다.
- **Hardware 가속:**
    - 모바일 AP의 **FIMC(Video Processor)**를 직접 제어하여 색공간 변환(Color Space Conversion, YUV↔RGB) 및 리사이징 수행
    - **FIMG(3D Graphics Accelerator)**를 활용하여 UI 합성 성능 가속화
- **Miracast 상용화 참여:** 선행 개발된 화면 전송 기술 노하우를 바탕으로, 추후 제조사 단말에 정식 **Miracast** 기능 탑재 시 개발 작업에 참여했습니다.

---

## 🧱 Tech Stack
- **Languages:** C, C++, Java
- **Hardware (SoC):** Au1250 (Alchemy), Samsung S5PC100, S5PV210
- **System Internals:**
    - Android Media Framework (Stagefright)
    - AudioFlinger, Binder IPC
    - **HW IPs:** FIMC, FIMG, MFC(Multi-Format Codec), OpenMAX IL, Media BSP
- **Networking & Protocols:** TCP/UDP Socket Programming, MPEG-4 TS, RTP, HDCP

---

## 🏆 Achievements
- **멀티 플랫폼 상용화 성공:** 단일 미디어 엔진 소스 코드를 기반으로 아키텍처가 상이한 Windows, WinCE, Android 시스템에 모두 탑재하여 제품 출시 성공
- **기술 내재화 기여:** 선행 기술로 연구 개발된 스크린 미러링 엔진을 제조사 플래그십 모델의 기본 기능으로 채택시켜 제품 경쟁력 강화에 기여
- **임베디드 성능 극대화:** 리소스가 제한된 SoC 환경에서 하드웨어 가속을 100% 활용하여 고화질 재생 성능 확보