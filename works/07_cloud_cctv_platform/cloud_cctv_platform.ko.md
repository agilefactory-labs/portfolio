# Cloud CCTV Platform 

**Role:** Backend Developer

Cloud CCTV Platform은 다양한 CCTV 카메라에서 송출되는 RTSP 스트림을 클라우드 환경에서 안정적으로 수집·변환·저장·재생할 수 있도록 설계된 실시간 영상 관리 시스템입니다. RTSP 입력부터 HLS 기반 재생, Object Storage 아카이빙, CDN 전송, Kafka 기반 이벤트 처리에 이르는 엔드 투 엔드 미디어 파이프라인을 제공하여 웹·모바일에서의 대규모 시청 환경을 일관되고 매끄럽게 지원합니다.

HLS 중심 구조 외에도, 초저지연 WebRTC 스트리밍 PoC를 별도로 구현하여 실시간 모니터링 서비스로의 확장 가능성을 검증했습니다. 기존 온프레미스 CCTV와 비교하면 서버 운영 부담이 줄어들고, 대규모 동시 조회 처리 능력이 향상되며, 웹·모바일에서 즉시 접근 가능한 유연한 환경을 제공합니다.

본 프로젝트에서 Backend Engineer로 참여하여 전체 시스템의 성능과 안정성을 개선하고, 실제 운영 환경에서 발생한 저수준 이슈를 분석·해결하는 역할을 수행했습니다.

## 🚀 Summary (핵심 요약)


- **HLS 업로드 및 재생 모듈 개발:** RTSP 입력을 TS·m3u8 기반 HLS로 안정적으로 변환·업로드하고 웹/모바일 재생 호환성을 확보하는 핵심 모듈을 구현함.
- **Storage·전송 효율 개선:** Byte-Range 적용을 위한 TS 저장 방식과 채널-버킷 점유 구조를 도입해 Storage 확장성과 I/O 부하를 최적화.
- **운영 및 안정성 향상:** 저장 지연·재생 품질·장애 대응 등 운영 상의 핵심 문제를 해결해 관리 효율을 강화.
- **초저지연 스트리밍 기술 검증:** WebRTC 기반 실시간 모니터링 PoC를 통해 HLS 중심 구조의 기술적 확장 가능성 확인.

## 📌 System Architecture
![Cloud CCTV Platform Architecture](assets/cloud_cctv_platform_architecture.png)

## 🔧 Responsibilities (주요 역할)

### 1) HLS 업로드 및 재생 파이프라인 개발
- RTSP 스트림을 TS 세그먼트로 변환(muxing)하고 m3u8 플레이리스트를 생성하는 HLS 파이프라인 구현
- 스트림 상태 관리와 분산 처리를 포함한 안정적인 업로드·재생 흐름 설계
- 웹/모바일 클라이언트 재생 호환성을 고려한 HLS 출력 구조 정비

### 2) Object Storage 및 저장 구조 개선
▷ Object Storage 구조 개선  
- 채널마다 버킷을 생성하던 기존 구조로 인해 버킷 생성 제한(quota) 문제가 발생  
- 이를 해결하기 위해 채널-버킷 점유(ownership) 구조를 도입하여 하나의 버킷을 prefix 기반으로 여러 채널이 공유하도록 개선  
- 버킷 수를 크게 줄이며 서비스 확장성 확보  

▷ TS 기반 HLS 저장·전송 최적화  
- 작은 TS 세그먼트가 대량 생성되며 발생하던 Storage I/O 부담을 줄이기 위해 여러 세그먼트를 묶은 큰 TS 파일 업로드 구조로 변경  
- 재생 시 필요한 구간만 읽도록 HTTP Byte-Range 요청 방식 적용  
- 결과적으로 Storage I/O 비용 절감, CDN 캐싱 효율 상승, 재생 품질 안정화 달성  

### 3) WebRTC 기반 초저지연 스트리밍 PoC
- RTSP → WebRTC 변환 경로 설계 및 구간별 지연 분석  
- ICE/TURN 기반 전송 구조 검증  
- End-to-end 기준 1초 미만 지연 달성  
- HLS 대비 즉시성 높은 실시간 모니터링 가능성 확인  

### 4) 운영 안정성 및 품질 관리
- 저장·재생 지연 및 오류 원인 분석(RCA) 및 개선 작업 수행  
- 장애 대응을 위한 모니터링·로그 구조 보완  
- 배포·운영 환경을 개선하여 안정적 시스템 운영을 지원  

## 🧱 Tech Stack

- **Language:** Go  
- **Protocols:** RTSP, HLS (TS 기반), Byte-Range, WebRTC  
- **Media Processing:** ffmpeg  
- **Infra:** Object Storage, CDN, Origin Server  
- **Messaging:** Kafka  
- **Orchestration:** 컨테이너 기반 분산 처리 환경  

## 🏆 Achievements (주요 성과)

- **서비스 안정성 향상 기반 마련:** 저장 구조, 재생 흐름, 장애 대응 체계를 재정비하여 이전 대비 운영 중단 이슈가 감소하고, 스트리밍 품질 편차를 안정적으로 통제할 수 있는 구조를 확립함.
- **운영 효율성 개선:** 버킷 구조 개편과 Storage I/O 최적화를 통해운영비 절감 효과를 가져왔으며, 대규모 채널 확장 시 관리 부담을 크게 줄임.
- **저지연 모니터링 기술 검증:** WebRTC 기반 실시간 시청 PoC를 통해 기존 HLS 중심 시스템의 한계를 넘어 새로운 서비스 모델 확장의 가능성을 제시함.
- **배포·운영 환경 품질 향상:** 모니터링·로그 체계 개선과 장애 원인 분석(RCA)을 지속적으로 수행하여 운영팀의 장애 대응 속도와 문제 해석 효율을 향상시킴.

