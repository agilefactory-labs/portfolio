# 💻 Embedded Linux WebRTC SDK

**Role:** Developer

The Embedded Linux WebRTC SDK is a lightweight WebRTC engine and SDK designed to enable reliable real-time audio, video, and data communication on ARM and x86-based Embedded Linux devices.

The SDK optimizes the entire A/V pipeline — Capture → Encode → Transport (WebRTC) → Decode → Render — for resource-constrained embedded environments, allowing WebRTC to run stably even on low-memory, low-CPU hardware.

By encapsulating the complexity of the Native WebRTC Stack and providing high-level APIs based on Peer, Signaling, and Stream, the SDK enables embedded product developers to integrate WebRTC features without dealing with internal engine logic.

---

## 🚀 Summary

- **Lightweight WebRTC Optimization**: Optimized the native WebRTC engine to run reliably on low-spec embedded SoCs.
- **Multi-vendor SoC Porting & Validation**: Ported the WebRTC stack to multiple ARM/x86 chipsets and validated production-level stability through real-world testing.
- **Developer-friendly SDK**: Provided consistent APIs, documentation, samples, and technical support to improve integration efficiency.
- **Demo & Promotion Devices**: Developed demo devices and applications for exhibitions and technical promotion.

---

## 📌 System Architecture
![Embedded WebRTC SDK Architecture](assets/embedded_webrtc_sdk_architecture.png)

---

## 🔥 Responsibilities

### 1) WebRTC Native Stack Porting (ARM · x86)
- Ported WebRTC to more than five SoCs including Raspberry Pi B+, Pi 2, Rockchip 2928/3128, and Intel Edison
- Set up GN/Ninja-based cross-compile environments
- Customized WebRTC build flags and modules
- Adapted Capture/Output mechanisms for V4L2 and ALSA

### 2) Low-spec Device Optimization
- Removed unused modules and optimized packet processing
- Minimized memory usage
- Refactored high-CPU modules and improved adaptive logic

### 3) Embedded WebRTC SDK Development
- Designed high-level APIs for Peer, Connection, Signaling
- Implemented Local/Remote Stream interfaces
- Built Connect/Stream/Data/Error observer architecture
- Added runtime configuration for resolution, framerate, and audio
- Fully encapsulated internal engine logic to improve developer experience

### 4) Real-world Validation & Integration Support
- Verified compatibility between Web and Native endpoints
- Conducted tests under low-bandwidth/high-latency conditions
- Performed 24h+ stress testing and restart-loop recovery validation
- Supported integration with internal product teams

---

## 🧱 Tech Stack

- **Native**: C/C++, Embedded Linux  
- **Media**: WebRTC Stack, V4L2, ALSA  
- **Platform**: ARM, x86  
- **Build**: GN/Ninja, Cross Toolchain  
- **Network**: ICE, SRTP, DTLS, Custom Signaling  

---

## 🏆 Achievements

- **Achieved real-time communication on constrained hardware**: Successfully ported WebRTC to embedded environments with severe resource limitations, delivering production-level stability and latency.
- **Recognized technical excellence**: Received a performance award from the client for solving complex multi-SoC and real-time media processing challenges.
- **Enabled new product and service development**: The SDK became a foundational technology for devices such as emergency alert units, small IoT video devices, and prototype products.
- **Introduced at international exhibitions**: Operated an SDK demo at the Intel Developer Forum (IDF), where the Edison-based WebRTC implementation received positive technical feedback.

