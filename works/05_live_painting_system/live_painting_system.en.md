# 💻 Real-Time Live Painting System for Tutoring

**Role:** Technical Lead, Main Architect, Core Developer

This project involved commercializing a stable painting tool based on the core rendering functions of an existing prototype. I successfully architected and built a robust system capable of supporting individual drawing as well as real-time 1:1 and 1:N remote tutoring sessions over the internet.

**[System Architecture Features]**
I designed the painting system as an independent module decoupled from the service logic. External 'Service Systems' (responsible for user management and scheduling) invoke the painting system as needed. This architecture allows multiple service systems with varying access permissions to utilize a single, shared painting engine.

I led the end-to-end system construction, ranging from developing a complex 'Painter Web Application' capable of handling high complexity, to designing a proprietary real-time communication protocol, building high-performance event server architecture, and structuring content management and storage systems.

---

## 🚀 Summary

### Objectives

- Refactor and re-architect the prototype Painter to a **commercial service level**
- Enhance core Painter features (Brush engine, tools, layer system)
- Establish a management system for presets and auxiliary teaching images for educational use
- Implement user data management (Save/Load) and ensure data persistence
- Build a **High-Performance Event Server** to support online real-time tutoring
- Implement business logic and synchronization for **1:1 and 1:N tutoring scenarios**
- Design data formats and structures considering version compatibility and migration

### Key Technical Elements

- **Web Application:** Development of a high-performance, browser-based web application
- **Graphics:** Rendering optimization using HTML5 Canvas and WebGL
- **Network:** Real-time data communication and multi-user synchronization technology
- **Data Structure:** Design and processing of optimized binary data formats
- **Infrastructure:** Infrastructure setup based on AWS EKS, S3, Fluentbit, and OpenSearch
---

## 📌 System Architecture

![live_painting_system_architecture](./assets/live_painting_system_architecture.png)

---

## 🔥 Responsibilities

### Technical Planning & Leadership

- **Led Technology-Driven Service Planning:** Balanced conflicting requirements—browser technical limitations, artistic texture expression, and real-time communication—to establish optimal implementation scenarios.
- **Analyzed Requirements & Commercialization Strategy:** Designed UX/UI flows and enhanced tools/brushes to evolve a simple drawing tool into a comprehensive educational platform.
- **Designed Tutoring Scenarios:** Directly architected optimal synchronization logic and scenarios for 1:1 and 1:N classes, considering network environments and browser performance.

### Painter Engine Refactoring & Enhancement

- **Legacy Code Refactoring:** Decoupled the monolithic JavaScript prototype code into **UI (Svelte) and Rendering Core (Vanilla JS)** to ensure maintainability and scalability.
- **Data Optimization:** Developed and applied a **proprietary binary format** to minimize overhead when saving drawing data and history.
- **Core Logic Improvement:** Optimized core logic to enhance drawing response speed and rendering quality.
- **Feature Expansion:** Implemented layer systems, various tools (scissors, eyedropper, etc.), image export, and content handling features.

### Real-Time Event Server Development

- **Event Server Construction:** Developed a server to manage and relay massive amounts of drawing packets generated during classes.
- **Implemented Tutoring Logic:**
  - **1:1:** Implemented processes focused on data consistency.
  - **1:N:** Implemented processes focused on connection switching per student and rapid synchronization.
- **Protocol Optimization:** Designed a lightweight communication protocol considering network bandwidth and server CPU load.

### Content & Configuration Management

- **Preset System:** Implemented **Preset features** allowing users to pre-define and easily apply brush attributes (On/Off status, detailed settings).
- **Auxiliary Material System:** Developed features to register and overlay reference images during classes.
- **Integrated Content Management:** Defined presets and materials as a unified **'Content'** object, assigning unique **Content IDs** for systematic management and retrieval.

### Backend System & Infrastructure

- **Content Management System:** Developed CMS APIs for managing class materials (images, presets) and drawing settings.
- **Large Data Handling:** Implemented efficient storage and loading structures for massive drawing history data.
- **Data Migration:** Designed version management and migration logic for data formats to support service upgrades.
- **Infrastructure:** Built AWS EKS (Kubernetes) environments, automated CI/CD pipelines using ArgoCD, and established integrated monitoring (Fluentbit, OpenSearch).

---

## 🧱 Tech Stack

- **Languages:** Go, TypeScript, JavaScript
- **Web Application:** Svelte
- **Backend:** Go, Websocket
- **Database:** MySQL, Redis
- **Infra/DevOps:** AWS EKS, EC2, Kubernetes, ArgoCD, Helm
- **Logging:** Fluentbit, OpenSearch

---

## 🏆 Achievements

- **Successful Commercialization:** Evolved prototype-level technology into a stable, paid real-time tutoring service launch.
- **Ensured System Stability:** Maximized **Service Availability** and minimized connection drops during sessions through protocol optimization and architectural improvements.
- **Increased Maintenance Efficiency:** Strict separation of UI and Business Logic (Rendering/Communication) allowed for rapid responses to frequent design/UI changes without affecting core logic.
- **Overcame Web Application Limitations:** Achieved native-app level performance and drawing responsiveness within a web environment.