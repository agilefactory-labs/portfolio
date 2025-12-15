# 💻 Multi-Streamer Broadcasting (다중 스트리머 실시간 방송 플랫폼)

**Role:** Technical Lead (Native / WebRTC / SFU / Control Plane)

Multi-Streamer Broadcasting System은 여러 **스트리머**의 영상·음성을 동시에 수집하고, 송출 프로그램에서 단일 화면으로 합성해 대규모 시청자에게 전달하는 **실시간 방송 플랫폼**입니다.  
일반적인 화상회의가 `참여자 간 상호 소통`을 중심으로 한다면, 다자간 방송은 **송출 화면의 연출 품질·일관성·합성 정확성**이 핵심입니다.  
여러 스트리머의 트랙을 안정적으로 수집·복원하고 이를 방송용 단일 합성 화면으로 구성하는 설계가 특히 중요한 영역입니다.

본 프로젝트에서는 WebRTC Native 엔진, Windows 송출 프로그램, SFU Cluster(Janus), Control Plane 기반 오케스트레이션 등 **전체 기술 스택의 End-to-End 아키텍처를 직접 설계·구현**하여 상용 수준의 품질과 확장성을 확보했습니다.

---

## 🚀 Summary

- **실시간 Multi-Streamer 방송 아키텍처 구축:** SFU Cluster–Control Plane–Native 모듈 기반의 완전한 E2E 구조 설계  
- **WebRTC Native 미디어 엔진 개발:** Virtual Source/Sink 모듈을 구현하여 송출 프로그램과 WebRTC 트랙을 안정적으로 연동  
- **Windows 송출 프로그램 개발·정합:** Virtual Source/Sink 엔진을 기반으로 기존 송출 프로그램과 정합하고, 렌더링·합성·레이아웃·실시간 제어 기능을 직접 개발하여 일체형 송출 환경을 구축  
- **확장성·안정성 확보:** Multi-SFU 스케줄링, 장애 복구 로직, Room/Session 메타데이터 관리 구조 정비  
- **상용 환경 검증:** 실제 고트래픽 서비스 환경에서 장시간 실시간 방송 운영을 안정적으로 수행  

---

## 📌 System Architecture

![Multi-Streamer Broadcasting Architecture](assets/multi_streamer_broadcasting_architecture.png)

---

## 🔥 Responsibilities

### 1) 기술 기획 및 아키텍처 설계
- 스트리머 중심의 다자간 방송 요구사항 정의(레이아웃·합성·지연·품질 기준 수립)
- WebRTC Native · SFU · Control Plane을 통합한 End-to-End 아키텍처 설계
- PoC → 상용 구조 확정 → 부하 검증까지 기술 총괄

### 2) WebRTC Native 미디어 엔진 개발
- WebRTC Native를 **Win32 환경에 특화된 경량화 빌드**로 재구성  
  (불필요 모듈 제거, 빌드 플래그 조정, 의존성 최소화)
- Virtual Source/Sink 기반 실시간 송출/수신 엔진 개발
- 스트리머 트랙 복원·디코딩·전달 경로 최적화
- C/C++ DLL 형태로 엔진 전체를 패키징해 송출 프로그램과 정합

### 3) Windows 기반 합성·송출 프로그램 정합 및 기능 개발
- WebRTC 엔진을 기존 송출 프로그램과 정합해 다자간 방송 처리 구조 구축
- Win32/MFC 기반 렌더링·합성·레이아웃 기능을 직접 개발하여 프로그램 내부에 통합
- 스트리머 트랙 렌더링 및 실시간 제어 기능 구현

### 4) SFU 기반 Backend·미디어 아키텍처 설계
- Janus 기반 SFU Cluster 구성 및 트래픽 분산 구조 설계
- 스트리머 추가/삭제·레이아웃 변경에 따른 라우팅 로직 최적화
- Room lifecycle 개선 및 Custom Event Patch 적용(마지막 참여자 퇴장 감지 등)

### 5) Control Plane – Multi-Janus Manager 개발
- 스트리머의 상태를 Janus 상태와 매핑하여 중앙에서 일관되게 관리
- 여러 Janus 노드를 단일 클러스터로 묶어 제어하는 Control Plane 개발
- 실시간 부하 기반 SFU 스케줄링 로직 구현
- Janus Patch 이벤트를 활용한 빈 Room 즉시 회수 구조 구축

### 6) 서비스 운영 데이터 및 모니터링 설계
- Room/Session/Stream 메타데이터 저장 구조(MySQL/Redis) 설계
- SFU 및 Control Plane 상태 모니터링 시스템 구축
- 실시간 품질 분석 및 운영 지표 수집 구조 확보

---

## 🧱 Tech Stack

- **Native**: C/C++(WebRTC Native), Win32/MFC  
- **Media Server**: Janus SFU(Custom Patch), Coturn  
- **Control Plane**: Multi-Janus Manager(Go)  
- **Backend**: Go, MySQL, Redis

---

## 🏆 Achievements (주요 성과)

- **스트리머 협업 방송의 진입 장벽 절감:** 장소·장비·비용 제약 없이 여러 스트리머가 동시에 참여해 합성 방송을 제작할 수 있는 구조를 구축하여 협업 방송의 접근성을 크게 향상함.  
- **새로운 방송 연출 방식 제시:** 실시간 레이아웃·합성·트랙 제어 기능을 통해 기획·퀴즈·사주 등 다양한 테마형 멀티스트리머 방송을 구현할 수 있어, 기존 단독 송출 중심의 방송 방식 대비 새로운 콘텐츠 패러다임을 제시함.  
- **실서비스 검증을 통한 안정성과 운영성 확보:** Multi-SFU 라우팅·부하 분산·장애 복구 구조를 통해 고트래픽 상용 환경에서도 장시간 안정적으로 운영됨을 입증하고 향후 기능 확장 기반을 마련함.

