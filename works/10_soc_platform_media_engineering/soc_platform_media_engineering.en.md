# 💻 SoC & Platform Media Engineering

**Role:** Tech Lead / Developer

Participated in a DMB middleware solution supply project, specifically **dedicating myself to porting and optimizing a proprietary C-based media engine** to match target systems.

Going beyond simple source code porting, I **thoroughly analyzed the BSP (Board Support Package) and hardware specifications** provided by each manufacturer and customized the media engine accordingly. This led to the successful commercialization and stable operation of the engine across diverse platforms (Windows, WinCE, Android) and SoC environments with distinct architectures.

Furthermore, to address requests for new media features on Android devices, I led **system-level development by directly modifying and extending the Android Framework source code**, rather than relying on standard application-level approaches.

To fully embed these requirements into the system, I performed the following in-depth development tasks:

- **Android Framework Development:** Executed modifications across the entire stack, ranging from the Hardware Driver and Kernel level, through the Native C++ library layer, up to the Java Application Framework layer.
- **IPC & Service Binder Design:** Defined new system services for organic data communication and control between layers, and **designed and added custom Service Binders** to establish a robust media processing pipeline.
- **Hardware Integration:** Directly integrated manufacturer-specific hardware acceleration blocks (Image Buffer, Image Processing, Image Mixing, Encoder/Decoder, etc.) to maximize system performance and resource efficiency.

---

## 🚀 Summary

### Core Competencies
- **System Level Development:** Structural analysis and source code modification of Vendor Android Frameworks (Native C++) for system functionality expansion and customization.
- **Hardware Interfacing:** Direct control of hardware acceleration IPs provided by SoC vendors, including H/W SoC-specific Video Processors, Graphic Accelerators, Encoders/Decoders, and OpenMAX IL.
- **Embedded Optimization:** Performance tuning in resource-constrained WinCE and early Android environments via Memory Pool management, Ring Buffer optimization, and Thread synchronization.
- **Network Media Streaming:** Implementation of low-latency media transmission technologies in wired/wireless network environments, ranging from UDP/TCP socket protocol design to standard protocols like MPEG-2 TS over RTP.

---

## 📌 Architecture

#### TDMB Media Engine Architecture (Android)
![tdmb_media_engine_android](assets/tdmb_media_engine_android.png)

#### Custom Stream Playback Architecture
![custom_stream_playback](assets/custom_stream_playback.png)

#### Real-Time Screen Casting S/W Architecture
![screen_casting_software](assets/screen_casting_software.png)

---

## 🔥 Responsibilities

### 1. TDMB Broadcast Reception & Playback Solution (Cross-Platform)
Optimized the proprietary media engine source for stable broadcast reception and playback across various OS and chipset environments; supplied it as an SDK and achieved commercialization.

#### Windows-based PC Player Development
- **Decoding Engine Porting:** Ported the decoding engine to the x86/Windows environment to process MPEG-2 TS (Transport Stream) signals from USB receiver dongles in real-time.
- **UI/UX Development:** Developed a dedicated player with channel scanning, broadcast viewing, and recording features using the Windows MFC framework.

#### WinCE Embedded Media Engine Optimization
- **Media BSP Integration:** Integrated the engine with Media BSPs provided by chipset vendors (Alchemy, Samsung) to reduce CPU usage by utilizing hardware accelerators.
- **Memory & Buffer Optimization:** Minimized data copy overhead using Ring Buffer structures and Zero-Copy techniques, considering the characteristics of memory-constrained embedded environments.

#### Commercialization of Android Embedded TDMB Solution
- **Proprietary Engine-Based Optimization:** Optimized video output and performance by embedding the proprietary media engine instead of using OpenCore (the standard Android media framework at the time).
- **Direct OpenMAX IL Control:** Directly called OpenMAX IL interfaces at the Native (C++) level to minimize overhead and maximize decoding performance, as APIs for H/W decoder integration did not exist at the Android upper level.
- **Advanced Feature Implementation:** Implemented Time-Shift, real-time stream recording, and background audio playback.

### 2. Screen Mirroring & Real-Time Streaming Engine (Android Framework)
Developed a **TV Mirroring feature** (TV screen to mobile device) upon manufacturer request, and researched/developed a **Screen Casting feature** (Mobile screen/audio to external devices). Both projects involved direct modification and expansion of the entire Android Framework source code.

#### TV Mirroring Service & Playback Technology
- **Framework Modification:** Implemented the entire pipeline within the framework to receive video/audio streams from the TV, demux, decrypt, decode, and output to the screen; designed System Services (Binder) and interfaces to control this process.
- **Security Compliance (HDCP):** Integrated HDCP (High-bandwidth Digital Content Protection) compatible modules at the framework level to enable encrypted transmission for copyright-protected content.
- **Technology Internalization & Expansion:**
    - Collaborated with the manufacturer to modify system services and stabilize the feature for deployment as a common function across all devices.
    - **Custom Stream Support:** Expanded the Android Framework to support Custom Audio/Video Stream Playback for general-purpose use beyond TV streams. To handle new source types, I added entries to the **Android Media Service Binder** and reflected related elements in the Framework, including **modifying the Stagefright Player**.

#### Real-Time Screen Casting Technology (R&D)
- **Proprietary Transmission Technology:** Designed and implemented/optimized a low-latency protocol based on **UDP/TCP socket communication** to transmit Android device screens to PCs or Dongles prior to Miracast standardization.
- **Audio Capture Implementation:** Modified **AudioFlinger** in the Android Framework to implement functionality for capturing audio being played on the device.
- **Hardware Acceleration:**
    - Directly controlled the Mobile AP's **FIMC (Video Processor)** for Color Space Conversion (YUV↔RGB) and resizing.
    - Utilized **FIMG (3D Graphics Accelerator)** to accelerate UI composition performance.
- **Miracast Commercialization Participation:** Participated in the development of the official **Miracast** feature for manufacturer devices, leveraging know-how from the preliminary screen transmission technology development.

---

## 🧱 Tech Stack
- **Languages:** C, C++, Java
- **Hardware (SoC):** Au1250 (Alchemy), Samsung S5PC100, S5PV210
- **System Internals:**
    - Android Media Framework (Stagefright)
    - AudioFlinger, Binder IPC
    - **HW IPs:** FIMC, FIMG, MFC (Multi-Format Codec), OpenMAX IL, Media BSP
- **Networking & Protocols:** TCP/UDP Socket Programming, MPEG-4 TS, RTP, HDCP

---

## 🏆 Achievements
- **Multi-Platform Commercialization Success:** Achieved commercial product launches by embedding a single media engine source code into systems with distinct architectures (Windows, WinCE, Android).
- **Contribution to Technology Internalization:** Contributed to strengthening product competitiveness by adopting the screen mirroring engine (developed as advanced technology) as a Native Feature in the manufacturer's flagship models.
- **Maximized Embedded Performance:** Secured high-quality playback performance in resource-limited SoC environments by fully utilizing 100% of hardware acceleration.