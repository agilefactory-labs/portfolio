# 💻 VoIP Media Engine (Component-Based Real-Time Media Engine)

**Role:** Main Architect & Core Developer (Overall Architecture, Core Framework & Component Development)

The VoIP Media Engine is a **Component-based Native Real-time Media Processing Engine** designed to overcome the scalability limitations of legacy monolithic structures limited by fixed functional layers.

By modularizing each stage of media processing—Source, Filter, Codec, and Sink—into independent components, the engine was developed as a versatile solution. It is flexible enough to be reused not only for voice/video calls but also for various services such as PTT (Push-to-Talk), video sharing, and real-time streaming.

It has secured commercial-grade quality across multi-platform environments (Android, iOS, Windows, Linux) and its stability has been proven through deployment in products by major domestic telecom carriers and global manufacturers.

---

## 🚀 Summary

### Requirements
- **Essential VoIP Quality:** Secured Low Latency, precise A/V Sync, and internalized essential pre/post-processing technologies (AEC, NS, DTX, FEC, PLC, AGC).
- **Architectural Flexibility:** An architecture capable of resolving monolithic complexity and accommodating diverse codecs, platforms, and service requirements (e.g., alternative image/video transmission, Rate Adaptation).
- **High Performance:** Optimized Memory/CPU resources and actively utilized Hardware Codecs.
- **Multi-Platform:** Identical operation across 4 OS environments (Android, iOS, Linux, Windows).
- **Versatility:** Enabled reuse of the engine core for real-time media services beyond standard VoIP calls.

### Solutions
- **Component-based Architecture:** Maximized code reusability by modularizing media processing units and allowing dynamic configuration of the Component Graph based on business logic.
- **Performance-Driven Development:**
    * **Direct Integration Strategy (Zero Overhead):** Avoided heavy integration frameworks (like FFmpeg) in favor of **Direct Binding** of only necessary core logic and open-source codecs, eliminating performance leaks.
- **Platform Abstraction:** Improved maintenance efficiency by isolating OS-dependent elements (Threads, Sockets) into a PAL (Platform Abstraction Layer) and separating UI/Media components that vary significantly by porting.
- **Robust Network Logic:** Researched and developed a **proprietary Jitter Buffer algorithm** to defend against packet bursts and jitter in unstable WiFi environments.
- **Custom Engine:** Developed proprietary Bitrate Adaptation logic and alternative video processing components to guarantee quality even under fluctuating network conditions.

---

### 📌 System Architecture

![VoIP Media Engine Architecture](assets/voip_media_engine_architecture.png)

---

### 🔥 Responsibilities

#### Core Architecture & Pipeline Design
- **Component Design:** Developed the **Engine Core Framework**, including the base design of components with input/output nodes and the management of connections and states between components.
- **Pipeline Design:** Designed the data flow (Source → Filter → Codec → Sink) as a node-based graph and developed the control logic.
- **Zero-copy System:** Designed a Reference Counting-based **MediaBuffer structure** to minimize data movement costs and prevent performance degradation caused by memory copying during large-scale media processing.
- **Base Components:** Developed essential pipeline control components, such as Tee (branching flows), Select (choosing input), and Queue (asynchronous processing).

#### Audio Processing
- **Codec Components:** Developed multiple codec components including AMR-NB/WB, G.711, Opus, SILK, AAC, and PCM.
- **Audio DSP Pipeline:** Integrated DSP modules directly linked to call quality (AEC, NS, AGC, VAD) into components and tuned them for optimal sound across various device environments.
- **High-Performance Proprietary Algorithms:** Reduced reliance on open-source solutions by researching and implementing **Audio Normalization** logic, high-performance **Jitter Buffers**, and **PLC (Packet Loss Concealment)** algorithms to mitigate network jitter and packet loss.

#### Video Processing
- **Codec Components:** Developed video codec components such as H.263, H.264, MJPEG, and VP8.
- **Direct Codec Integration:** Directly linked open-source Software Codec libraries without framework overhead.
- **H/W Acceleration:** Implemented high-performance/low-power processing by directly binding platform-specific **Hardware Codec (Encoder/Decoder) Native APIs** to the engine.
- **Video Processing Logic:** Developed logic for Color Space Conversion, Rescaling, and other image processing tasks.

#### Real-time Transmission & Adaptation
- **RTP/RTCP Stack:** Implemented RFC standard Packetize/Depacketize, DTMF transmission, and A/V Sync logic.
- **Bitrate Adaptation Engine:** Applied proprietary bandwidth estimation algorithms using RTCP APP packets and implemented dynamic control of real-time resolution/bitrate.

#### Session Forwarding
- **Efficient Media Routing:** Designed a structure to bypass or cross-connect media streams at the packet level in multi-session environments, avoiding unnecessary decoding/encoding steps.
- **Alternative Video:** Developed functionality to transmit alternative images or videos instead of the camera feed.

#### Cross-Platform Engineering
- **API Abstraction:** Unified disparate native environments (JNI for Android, Objective-C++ for iOS, Win32 API) into a single C++ interface.
- **Build System:** Configured a Make-based multi-platform integrated build environment.

---

### 🧱 Tech Stack

- **Language:** C, C++, Java
- **Media Protocol:** RTP, RTCP, RTSP
- **Codec & Format:** H.264, VP8/VP9, G.711, AMR-NB/WB, Opus, SILK, PCM, YUV, MJPEG
- **Signal Processing:** AEC, AGC, NS, VAD, PLC, FEC, Jitter Buffer
- **Platform API:** Android NDK (MediaCodec), iOS, Windows (DShow/MF)
- **Architecture:** Component-based Pipeline, Platform Abstraction Layer
- **ETC:** JNI, Objective-C++, Native Library, Real-time Media Processing

---

### 🏆 Achievements

- **Commercialization & Stability:** Proven stability in large-scale real-world service environments through deployment as a core communication module for domestic wireline/wireless telecom carriers and global handset manufacturers.
- **Business Flexibility:** Although initially developed as a VoIP engine, its flexible architecture allowed for rapid derivative development into **PTT (Walkie-Talkie) solutions** and **Real-time Video Sharing solutions**, leading to successful sales.
- **Quality Enhancement:** Demonstrated superior packet processing and quality even in poor WiFi environments through proprietary Jitter Buffer and QoS algorithms.
- **Development Efficiency:** Reduced platform-specific development costs by covering multiple OSs (Android, iOS, Windows, Linux) with a single engine code base.