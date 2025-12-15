# 💻 UCC Media System Refactoring

**Role:** Main Architect & Core Developer

The **UCC Media System** refers to the infrastructure supporting the creation, management, and sharing of User Created Content (UCC). Serving as a subsystem for platforms such as blogs and social media, it standardizes various formats of user-uploaded images and videos to ensure seamless viewing for other users.

This project involved the sequential and complete redesign of an aging media system, originally built during the service's early stages, into a modern architecture. The legacy system suffered from functional fragmentation, outdated protocols, and hardware obsolescence, resulting in frequent failures, functional deficits, and **limitations in scalability**.

To address these issues, we transitioned to a **distributed microservices architecture** to ensure system flexibility. We internalized core media functionalities—including video transcoding, real-time thumbnail generation, and audio streaming—using in-house technology to achieve **performance optimization and cost reduction**.

---

## 🚀 Summary

- **Legacy Retirement & Modernization**: Migrated the aging Java-based monolithic system to a Go-based microservices architecture, improving processing speed and establishing a fault isolation structure.
- **Standardization & Security Enhancement**: Consolidated fragmented media protocols into industry standards (HLS/CMAF) and implemented a centralized authentication system based on URL Signing to eliminate security vulnerabilities.
- **Distributed Processing System Setup**: Built a high-availability distributed transcoding system utilizing ZeroMQ and an Active-Standby scheduler to secure capacity for handling massive traffic.
- **Zero-Downtime Migration Strategy**: Designed a hybrid routing architecture to prevent service interruption during the deployment of the new system.

---

## 📌 System Architecture

![Architecture](assets/integrated_media_system.png)

---

## 🔧 Responsibilities

### 1) High-Performance Real-time Thumbnail Generation System
- **On-the-fly Image Processing Pipeline Development**
    - Directly implemented a high-performance server in **Go** to convert source images and animations (GIF, APNG) stored in storage based on real-time client requests (resolution, crop ratio).
    - Applied tuning to high-performance image processing libraries to optimize CPU usage and significantly reduce response time compared to the previous solution.
- **Caching System**
    - Established a hierarchical caching strategy to prevent redundant operations for identical conversion requests, reducing latency.

### 2) Comprehensive Audio Streaming System Rebuild (Audio Streaming Modernization)
- **Protocol Standardization & Fragmentation Resolution**
    - Discarded outdated protocols (AAC, MP3, etc.) that varied by device, unifying the delivery method to **HLS (HTTP Live Streaming)** to achieve full playback compatibility across mobile and web environments.
- **Security & Access Control Enhancement**
    - Moved away from simple file access, placing a **URL Signing mechanism** in front of the media server to validate tokens issued via internal APIs, effectively blocking unauthorized link sharing and illegal downloads.
- **Storage & Delivery Optimization**
    - Switched from real-time transcoding at the time of transmission to **pre-segmenting** audio files into HLS segments upon upload, eliminating runtime server load and ensuring uninterrupted streaming.

### 3) Distributed Video Transcoder System Development
- **Modern Architecture Adoption**
    - Improved the previous structure where transcoders competed for tasks by introducing a **Scheduler** and a **Worker Pool** (asynchronous distributed processing structure), reducing infrastructure costs.
- **Fault Tolerance Assurance**
    - Ensured system robustness by implementing a **ZeroMQ**-based asynchronous communication layer and setting up the **scheduler** in an Active-Standby configuration, eliminating previous data loss/duplication errors.
- **Priority Preemption Handling**
    - Implemented logic allowing a Worker to suspend ongoing jobs to immediately process **high-priority tasks** (previously handled by separate server groups), thereby optimizing server resource efficiency within a single cluster.

### 4) Integrated Media Content System Design
- **Integration of Fragmented Legacy Assets**
    - Designed a centralized management system to integrate media assets scattered across servers fragmented by service and era.
    - Established a migration strategy to convert obsolete formats like SWF and FLV into modern formats.
- **Zero-Downtime Migration Architecture Design**
    - To prevent impact on live services, designed a **Failover Proxy structure** where the new API processes requests first and routes missing data to the legacy server, minimizing risk. (Design and PoC Completed)

---

## 🧱 Tech Stack
- **Languages:** Go, C++, Java (Legacy)
- **Networking & Messaging:** ZeroMQ, ActiveMQ, Nginx
- **Coordination & Storage:** ETCD, Object Storage
- **Media Protocols:** HLS, CMAF

---

## 🏆 Achievements

- **System Stability & Reliability**: Sequentially migrated core services from a failure-prone legacy system to a robust **High-Availability (HA) distributed architecture**, securing fault tolerance and eliminating data loss errors.
- **Performance Optimization**: Drastically reduced **latency** and enhanced user experience by implementing an integrated caching layer for image rendering and through **custom engine optimization**.
- **Cost Efficiency**: Reduced infrastructure costs by replacing underutilized dedicated servers with an **asynchronous distributed transcoding system** utilizing general-purpose hardware resources.
- **Security & Standardization**: Enhanced content security through measures like **URL Signing**, and maximized cross-platform compatibility by standardizing fragmented media delivery into a **single protocol**.
- **Architectural Foundation**: Established a solid foundation for future development by successfully completing a **Zero-Downtime migration** design using the **Failover pattern** and a scalable architecture PoC.