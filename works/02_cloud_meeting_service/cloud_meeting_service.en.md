# 💻 Cloud Meeting Service (Cloud-based Video Conferencing SaaS)

**Role:** Project Lead (PL)

Cloud Meeting Service is a real-time video conferencing SaaS designed to operate reliably across both commercial and highly regulated public-sector environments. The service incorporates a Jitsi-based media server, WebRTC signaling/transport pipeline, meeting state management, and CSAP-compliant security/operations processes.

As the Project Lead, I was responsible for overall service stability, quality improvements, regulatory compliance, operational process refinement, and cross-functional coordination across Backend, Media, Infra, QA, and Operations teams.

> **CSAP** is Korea’s government cloud certification program—often described as the **“Korean equivalent of FedRAMP.”**

---

## 🚀 Summary

- **End-to-end operations leadership** for a real-time video conferencing SaaS based on Jitsi.  
- **Established real-time quality monitoring**, analyzing ICE behavior, network factors, and packet-level media KPIs.  
- **Led security & compliance initiatives**, including CSAP requirement analysis and operational hardening.  
- **Strengthened deployment & operational workflows**, improving stability in long-term service environments.  
- **Coordinated cross-functional teams**, aligning priorities and policies across multiple technical domains.  

---

## 📌 System Architecture

![Cloud Meeting Service Architecture](assets/cloud_meeting_service_architecture.png)

---

## 🔧 Responsibilities

### 1) Operational Stability Improvements
- Prioritized and led backend logic improvements  
- Strengthened consistency of meeting lifecycle flows (create/join/end)  
- Performed RCA and applied corrective actions for service incidents  

### 2) Real-Time Media Quality Optimization
- Identified and improved network bottlenecks  
- Analyzed ICE failures (firewall, NAT traversal, relay, routing issues)  
- Investigated latency, jitter, and packet loss using WebRTC metrics  

### 3) Security & Regulatory Compliance (incl. CSAP)
- Analyzed CSAP requirements and planned compliance roadmap  
- Strengthened authentication, access control, and logging policies  
- Authored technical compliance documentation and handled audits  
- Improved VM-based deployment environment and operational processes  

### 4) Deployment & Operations Improvement
- Refined deployment workflows and operational procedures  
- Enhanced log/monitoring schemas for faster anomaly detection  
- Worked with Ops teams to mature incident response processes  
- Improved architecture for long-term operational reliability  

### 5) Leadership – Cross-Functional Coordination
- Coordinated policies and priorities across Backend, Media, Infra, QA, and Ops  
- Resolved conflicts between product, policy, and technical requirements  
- Managed sprint planning, risk assessment, and execution  
- Led critical technical decisions to maintain service quality and reliability  

---

## 🧱 Tech Stack

- **Backend:** Java (Spring)  
- **Media Server:** Jitsi (Jicofo, Videobridge), WebRTC  
- **Protocols:** XMPP signaling, ICE/STUN/TURN  
- **Infrastructure:** HAProxy, GSLB, multi-IDC setup with Active-Standby DR  
- **Database:** MySQL  

---

## 🏆 Achievements

- **Strengthened operational reliability:**  
  Built a real-time monitoring and KPI collection pipeline enabling early detection of media quality issues and significantly improving incident response accuracy and speed.

- **Proved production-grade stability for public-sector messenger integration:**  
  Established a metric-driven analysis framework that evaluates media, ICE, and network behaviors, demonstrating reliability suitable for government-level communication platforms.

- **Improved cost efficiency:**  
  Defined operational KPIs based on traffic and concurrency, establishing scalable criteria that allow efficient expansion of high-cost media server infrastructure.


