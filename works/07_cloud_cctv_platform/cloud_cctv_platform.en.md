# Cloud CCTV Platform

**Role:** Backend Developer

The Cloud CCTV Platform is a real-time video management system designed to reliably ingest, convert, store, and play back RTSP streams from a wide range of CCTV cameras in a scalable cloud environment. It provides an end-to-end media pipeline—from RTSP input to HLS-based playback, Object Storage archiving, CDN delivery, and Kafka-driven event processing—enabling consistent and seamless viewing across large-scale web and mobile environments.

In addition to its HLS-centric architecture, a separate WebRTC ultra-low-latency PoC was implemented to validate the feasibility of real-time monitoring. Compared to traditional on-premise CCTV systems, this platform reduces server maintenance overhead, improves large-scale concurrency handling, and offers instant accessibility across web and mobile devices.

As a Backend Engineer, I focused on improving system performance and stability while diagnosing and resolving low-level operational issues in production environments.

## 🚀 Summary

- **HLS Upload & Playback Module Development:** Implemented a reliable HLS segmentation and playlist-generation module that ingests RTSP streams and enables stable playback across web and mobile clients.
- **Storage & Delivery Optimization:** Introduced a Byte-Range–friendly TS storage format and a channel–bucket allocation model to improve storage scalability and optimize I/O load.
- **Operational stability improvements:** Eliminated major bottlenecks in storage latency, playback quality, and failure recovery to strengthen operational reliability.
- **Low-latency streaming capabilities:** Verified the feasibility of real-time monitoring via a WebRTC-based ultra-low-latency PoC.

## 📌 System Architecture
![Cloud CCTV Platform Architecture](assets/cloud_cctv_platform_architecture.png)

## 🔧 Responsibilities

### 1) HLS Upload & Playback Pipeline Development
- Implemented the HLS pipeline that converts RTSP streams into TS segments and generates m3u8 playlists
- Designed a stable upload/playback flow including stream state management and distributed processing
- Improved HLS output format for reliable compatibility across web and mobile clients

### 2) Object Storage Design & Optimization

#### ▷ Storage structure improvement
- Previous design allocated one bucket per channel, leading to bucket quota issues  
- Introduced a channel–bucket ownership model, allowing multiple channels to share a single bucket through prefix partitioning  
- Significantly reduced bucket count and improved scalability  

#### ▷ TS-based HLS storage & delivery optimization
- Replaced numerous small TS segments with larger bundled TS files to reduce Storage I/O pressure  
- Enabled HTTP Byte-Range requests so clients fetch only the necessary portions of the file  
- Resulted in reduced Storage I/O, improved CDN caching efficiency, and more stable playback  

### 3) WebRTC Ultra-Low-Latency Streaming PoC
- Designed the RTSP → WebRTC conversion path and analyzed latency across the pipeline  
- Validated ICE/TURN-based transmission  
- Achieved sub–1-second end-to-end latency  
- Demonstrated significantly higher immediacy compared to HLS-based streaming  

### 4) Operational Stability & Quality Management
- Performed RCA on storage/playback latency issues and implemented structured improvements  
- Strengthened monitoring and logging for better fault detection  
- Improved deployment and runtime environments to ensure stable long-term operation  

## 🧱 Tech Stack

- **Language:** Go  
- **Protocols:** RTSP, HLS (TS-based), Byte-Range, WebRTC  
- **Media Processing:** ffmpeg  
- **Infra:** Object Storage, CDN, Origin Server  
- **Messaging:** Kafka  
- **Orchestration:** Container-based distributed processing environment  

## 🏆 Achievements

- **Improved reliability foundation:** Refined storage architecture, playback workflow, and failure-handling mechanisms to reduce service interruptions and stabilize streaming quality.
- **Enhanced operational efficiency:** Reduced operational overhead through bucket structure redesign and Storage I/O optimizations, supporting scalable channel growth.
- **Verified low-latency monitoring capability:** Demonstrated the potential for new service models by validating sub–1-second WebRTC real-time monitoring.
- **Strengthened deployment & runtime quality:** Improved monitoring/logging systems and RCA processes, enabling faster incident response and more efficient operational troubleshooting.

