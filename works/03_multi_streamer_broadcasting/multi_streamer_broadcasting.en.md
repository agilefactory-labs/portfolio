# 💻 Multi-Streamer Broadcasting (Multi-Streamer Real-Time Broadcasting Platform)

**Role:** Technical Lead (Native / WebRTC / SFU / Control Plane)

The Multi-Streamer Broadcasting System is a **real-time broadcasting platform** that captures audio/video streams from multiple streamers, composes them into a single output screen, and delivers the final broadcast to a large viewer base.  
Unlike typical video conferencing—where `interactive communication between participants` is the primary goal—multi-party broadcasting emphasizes **production quality, compositing accuracy, and consistent output** for viewers.

I designed and implemented the **end-to-end architecture across the entire technology stack**, including WebRTC Native engine development, Windows-based broadcasting program integration, Janus SFU clustering, and a Control Plane for orchestration, ensuring commercial-grade quality and scalability.

---

## 🚀 Summary

- **Designed a complete E2E multi-streamer broadcasting architecture** integrating SFU Cluster, Control Plane, and WebRTC Native modules  
- **Developed a WebRTC Native media engine** with Virtual Source/Sink for reliable A/V integration with the broadcasting program  
- **Integrated and extended the Windows broadcasting application**, implementing rendering, compositing, layout control, and real-time track management directly within the program  
- **Achieved high scalability and reliability** with multi-SFU scheduling, failover logic, and metadata management  
- **Validated in commercial high-traffic environments** through long-duration, real-time operational testing  

---

## 📌 System Architecture

![Multi-Streamer Broadcasting Architecture](assets/multi_streamer_broadcasting_architecture.png)

---

## 🔥 Responsibilities

### 1) Technical Planning & Architecture Design
- Defined multi-streamer broadcasting requirements (layout, compositing, latency, quality)  
- Designed the E2E architecture integrating WebRTC Native, SFU, and Control Plane  
- Led the full lifecycle from PoC → architecture finalization → production readiness validation  

### 2) WebRTC Native Media Engine Development
- Rebuilt WebRTC Native as a **lightweight, Win32-optimized build**  
  (module pruning, build flag tuning, dependency minimization)  
- Implemented Virtual Source/Sink modules for real-time publishing and receiving  
- Optimized track restore/decode/forwarding paths  
- Packaged the full engine as a C/C++ DLL and integrated it with the broadcasting program  

### 3) Windows Broadcasting Program Integration & Feature Development
- Integrated the WebRTC engine with the existing broadcasting application  
- Implemented Win32/MFC-based rendering, compositing, and layout engine features  
- Added real-time track rendering and control capabilities  

### 4) SFU-Based Backend & Media Architecture
- Designed Janus SFU Cluster with traffic distribution  
- Optimized routing logic for dynamic streamer changes and layout updates  
- Enhanced room lifecycle management with custom event patches  


### 5) Control Plane – Multi-Janus Manager
- Centralized management by mapping streamer states to Janus states
- Developed a Control Plane that operates multiple Janus nodes as a single cluster
- Implemented real-time load-based SFU scheduling
- Enabled immediate room cleanup using Janus Patch events

### 6) Service Data & Monitoring Architecture
- Designed metadata storage for Room/Session/Stream entities (MySQL/Redis)  
- Built monitoring for both SFU and Control Plane  
- Established metrics pipelines for real-time broadcast quality analysis  

---

## 🧱 Tech Stack

- **Native**: C/C++ (WebRTC Native), Win32/MFC  
- **Media Server**: Janus SFU (Custom Patch), Coturn  
- **Control Plane**: Multi-Janus Manager (Go)  
- **Backend**: Go, MySQL, Redis  

---

## 🏆 Achievements

- **Lowered the barrier for collaborative multi-streamer broadcasting:**  
  Enabled multiple streamers to broadcast together without physical, equipment, or cost constraints, significantly improving accessibility to joint production.
- **Introduced a new paradigm of broadcast production:**  
  Real-time layout/compositing/control features enabled creation of theme-based multi-streamer shows (quiz, fortune-telling, storytelling, etc.), differentiating the service from traditional single-streamer broadcasting.
- **Proven scalability and reliability in production:**  
  Multi-SFU routing, load balancing, and failover mechanisms ensured stable, long-duration operation under commercial high-traffic environments and provided a solid foundation for future expansion.

