# 💻 WebRTC Conference Media Server Platform

**Role:** Main Architect & Core Developer

I developed an in-house media server platform to build an enterprise-grade video conferencing service comparable to Google Meet and to facilitate a PaaS business model.

Existing MCU/SFU implementations and open-source WebRTC solutions presented limitations regarding enterprise-level scalability, resource inefficiency due to unnecessary wrappers, and "black-box" issues that hindered customization.

To overcome these challenges, I implemented a **proprietary media server from scratch**, utilizing the Go-based WebRTC stack (Pion) to control everything from the transport layer to media processing and business logic.

---

## 🚀 Summary

### Objectives
- **High-Performance SFU Server**
    - Maximized server resource efficiency by adopting the **SFU (Selective Forwarding Unit)** architecture.
    - Supported **200 concurrent users** per session and **49 simultaneous video streams** (7x7 Grid).
- **Rich Feature Set**
    - Screen sharing, Audio level meter, User-defined custom layouts.
    - Automatic active speaker view switching based on **VAD (Voice Activity Detection)**.
- **Optimization**
    - Performance optimization for both media server and client.
    - Bandwidth reduction and **Adaptive Streaming** based on network conditions.
- **Platformization**
    - Provided **PaaS-style API & SDK** structures to enable external sales beyond internal service use.
- **Add-ons**
    - Video recording and RTMP re-streaming capabilities.

### Core Technologies
- **Media Processing:** RTP/RTCP packet-level control and analysis.
- **Signaling:** Custom negotiation logic based on SDP (Session Description Protocol).
- **Codec Control:** Handling of VP8/H.264 video codecs and Opus audio codec.

---

## 📌 System Architecture

![architecture](./assets/conference_media_server_architecture.png)

---

## 🔧 Key Responsibilities

### 1) Core Engine Architecture & Implementation
- Designed a scalable, high-performance media server guaranteeing 200 concurrent users and 49 video streams.
- **Proprietary Transceiver-based Implementation:** Developed all core functions of the media server independently utilizing **Pion** (Go WebRTC Library).
- Adopted a modern **Transceiver-based SFU** structure to secure both performance and flexibility.

### 2) Custom Communication Protocol & Signaling
- Built optimized negotiation processes and security protocols tailored to the service environment, surpassing standard WebSocket WebRTC signaling.
- **Custom WebRTC Negotiation:** Deeply researched the WebRTC negotiation process to implement a proprietary method that reduces overhead and maximizes communication efficiency.
- Designed and developed a flexible **Authentication Scheme** for the PaaS platform to ensure system stability.

### 3) Advanced Audio/Video Processing & UX
- Implemented support for per-participant **Custom Video Layouts**.
- **Audio Slot-based Rendering:** Developed algorithms for audio channel processing and priority-based video switching, maximizing UX even in complex meeting environments.
- **Audio Prioritization:** Developed logic to automatically prioritize and display the active speaker's video using **VAD (Voice Activity Detection)**.

### 4) Media Quality Optimization
- Implemented adaptive processing for media quality based on client-server bandwidth changes to ensure operational efficiency.
- **Simulcast & Layering:** Applied multi-quality stream processing technology to reduce client bandwidth usage.
- **WebRTC Network Quality Handling:** Solved network quality issues specific to SFU routing (as opposed to P2P) through custom logic implementation.

### 5) Infrastructure & DevOps
- **Concurrency Control:** deeply utilized **Redis Cluster** to prevent race conditions and duplicate creation issues when opening multiple meeting rooms.
- **Observability System:** Integrated **TimescaleDB** and **Grafana** to collect real-time media quality metrics (Packet Loss, RTT, Jitter) and built a debugging environment using **OpenSearch**.
- **Kubernetes Deployment:** Designed infrastructure architecture on **AWS EKS** for auto-scaling and resource management (led initial PoC and handover to the Infra team).

### 6) Recording & Streaming System Implementation
- **Independent Recording Process:** Designed a system where a virtual user joins the room to capture audio/video and re-stream it (Recording/RTMP) without affecting the main server.
- **Headless Client Architecture:** Developed a virtual web client using **CEF (Chromium Embedded Framework)** deployed server-side to handle recording.
- Built a **Creative Architecture** that guarantees high-quality composite recording identical to the client screen without compromising media server stability.

### 7) Technical Leadership
- **Full-stack PoC Development:** Developed a Vue.js web client PoC during the planning phase to provide development guidelines for the Frontend team.
- **Mobile Optimization Guide:** Led issue resolution for the mobile team by analyzing the Android WebRTC library at the source level and providing modification guides.
- **PaaS API Design:** Designed intuitive Platform API and SDK structures to facilitate easy integration for external developers.

---

## 🧱 Tech Stack
- **Core:** Go (Golang), C++, WebRTC (Pion)
- **Infra & DevOps:** AWS EKS, Kubernetes, Helm, ArgoCD, EC2 API/Batch
- **Data & State:** Redis Cluster, MySQL
- **Observability:** OpenSearch, TimescaleDB, Grafana
- **Client (PoC):** Vue.js, JavaScript, CEF (Chromium Embedded Framework)
- **CEF (Chromium Embedded Framework)**

---

## 🏆 Achievements
- **Secured Global Competitiveness**
    - The platform was adopted as the standard corporate video conferencing system for a major domestic enterprise.
    - Rated superior to global commercial solutions in terms of video quality and connection speed during internal benchmark tests.
- **PaaS Business Expansion**
    - Expanded the scope from a single service to a platform business offering APIs and SDKs, significantly increasing the technical asset value.
