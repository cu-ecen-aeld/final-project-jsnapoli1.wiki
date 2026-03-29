# Overview

PageSpeak is a portable, embedded OCR-to-speech device designed to assist visually impaired users. A USB camera connected to a Raspberry Pi 4 captures images of printed text on demand via a physical GPIO button press, processes them through an OCR pipeline, and reads the detected text aloud through audio output.

The system is built as a self-contained Yocto Linux image demonstrating the full embedded Linux stack: a custom kernel module for camera frame capture, userspace image processing and OCR, and text-to-speech audio output — all integrated into a single bootable image.

### System Block Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Raspberry Pi 4 — Yocto Image                     │
│                                                                     │
│  ┌──────────────────── Kernel Space ──────────────────────┐         │
│  │                                                        │         │
│  │  ┌──────────────────┐    ┌───────────────────┐         │         │
│  │  │ V4L2 char driver │    │ GPIO input driver │         │         │
│  │  │  (custom module) │    │  (button IRQ)     │         │         │
│  │  └────────┬─────────┘    └────────┬──────────┘         │         │
│  └───────────┼───────────────────────┼────────────────────┘         │
│              │                       │                              │
│  ┌───────────┼───────────────────────┼──── User Space ────────┐     │
│  │           ▼                       ▼                        │     │
│  │  ┌──────────────────────────────────────┐                  │     │
│  │  │          OCR Daemon                  │                  │     │
│  │  │  (OpenCV preprocess + Tesseract OCR) │                  │     │
│  │  └──────────────────┬───────────────────┘                  │     │
│  │                     ▼                                      │     │
│  │  ┌──────────────────────────────────────┐                  │     │
│  │  │        TTS Engine (espeak-ng)        │──► ALSA audio    │     │
│  │  └──────────────────────────────────────┘                  │     │
│  └────────────────────────────────────────────────────────────┘     │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
         ▲                    ▲                         │
         │                    │                         ▼
  ┌──────────────┐   ┌───────────────┐         ┌──────────────┐
  │  USB Webcam  │   │  GPIO Button  │         │ Audio Output │
  │  (UVC compat)│   │  (capture     │         │ (3.5mm jack /│
  │              │   │   trigger)    │         │  USB speaker)│
  └──────────────┘   └───────────────┘         └──────────────┘
```

**Data flow:** Button press → GPIO IRQ → OCR daemon triggered → V4L2 driver captures frame → OpenCV preprocesses image → Tesseract extracts text → espeak-ng speaks text → ALSA audio output.

# Target Build System

**Yocto** (Kirkstone or later LTS release).

Yocto is selected over Buildroot because the layer system cleanly supports adding OpenCV and Tesseract as custom recipes with complex dependency chains, and it is consistent with the course assignment build infrastructure.

# Hardware Platform

**Raspberry Pi 4 Model B** — a supported Yocto platform via the [meta-raspberrypi](https://github.com/agherzan/meta-raspberrypi) BSP layer.

Additional hardware components:

- **USB Webcam** — Any UVC-compatible USB camera (e.g., Logitech C270). UVC compliance ensures the V4L2 kernel subsystem can interface without proprietary drivers.
- **Momentary push button** — Connected to a GPIO pin for triggering the capture/read action.
- **3.5mm audio output or USB speaker** — For TTS playback via ALSA.

All hardware will be sourced by the team. No department hardware is requested.

# Open Source Projects Used

The following open source projects will be integrated into the Yocto image. These are **not** part of the base Yocto/Buildroot packages used in course assignments.

| Project | Purpose | License | Link |
|---------|---------|---------|------|
| OpenCV | Frame preprocessing (grayscale, adaptive thresholding, deskew) to improve OCR accuracy | Apache 2.0 | opencv.org |
| Tesseract OCR | Optical character recognition engine | Apache 2.0 | github.com/tesseract-ocr/tesseract |
| espeak-ng | Text-to-speech synthesis engine | GPL-3.0 | github.com/espeak-ng/espeak-ng |
| v4l-utils | V4L2 userspace utilities for camera configuration and debugging | LGPL-2.1 | git.linuxtv.org/v4l-utils.git |
| Leptonica | Image processing library required by Tesseract | BSD-2-Clause | github.com/DanBloomberg/leptonica |

# Schedule Page

See the [PageSpeak Schedule Page](https://github.com/PageSpeak/pagespeak-source/wiki/PageSpeak-%E2%80%90-Schedule) for the full sprint breakdown, issue tracking, and GitHub Projects board.

# Previously Discussed Content

The following content covered in previous assignments and lectures will be reused and extended:

- **`aesdchar` kernel character driver (Assignment 8)** — The custom V4L2 camera driver reuses the same patterns: `cdev` registration, `file_operations` struct (`open`, `read`, `release`, `ioctl`), `copy_to_user` for transferring frame data to userspace, mutex locking for concurrent access, and `kmalloc`/`kfree` memory management.
- **`aesdsocket` socket daemon (Assignments 5–6)** — The OCR daemon follows the same daemon patterns: signal handling (`SIGTERM`, `SIGINT`), syslog logging, and robust file I/O. IPC between the capture trigger and the OCR pipeline may use Unix domain sockets following these patterns.
- **Yocto build system integration (Assignment 4+)** — Custom recipe creation, layer configuration, cross-compilation setup, and systemd service integration.
- **Kernel module development** — Writing, compiling, and loading custom kernel modules, character device driver `file_operations`, `/dev` node creation.
- **Cross-compilation** — Building kernel modules and userspace applications for the ARM target via the Yocto SDK.
- **Shared libraries** — Linking against cross-compiled shared libraries on the target.
- **System initialization** — systemd service files for auto-starting daemons at boot.
- **Debugging** — `printk`/`dmesg` for kernel debugging, `syslog` for userspace daemon logging.

# New Content

**Content discussed in class but not included in previous assignments:**

- GPIO interrupt handling — kernel-space GPIO IRQ registration and debouncing for the physical trigger button.

**Content not yet discussed in class:**

- **V4L2 (Video4Linux2) subsystem** — The Linux kernel's camera/video capture framework. The custom driver interfaces with V4L2 to capture frames and expose them through a character device.
- **Image processing pipelines** — Using OpenCV for frame preprocessing (grayscale conversion, adaptive thresholding, deskew/rotation correction) to improve OCR accuracy.
- **OCR integration** — Tesseract OCR engine configuration, language model selection, confidence thresholding, and handling of partial/noisy text detection.
- **Text-to-speech integration** — espeak-ng API usage, ALSA audio output configuration, speech rate and voice selection.
- **udev rules** — Automatic device node creation and permission configuration for camera hotplug events.

# Shared Material

This project is **not** shared with another course. No components from previous semesters or other coursework are being leveraged. All work is original and specific to this course.

# Source Code Organization

| Repository | Contents | Link |
|------------|----------|------|
| **PageSpeak Yocto Build** | Yocto image config, `meta-pagespeak` custom layer, kernel module source, systemd services, udev rules, build scripts. **This repo hosts the Project Overview wiki.** | [TODO: insert org repo link] |
| **PageSpeak Application** | Userspace OCR daemon source code, OpenCV preprocessing pipeline, Tesseract integration, espeak-ng TTS integration | [TODO: insert org repo link] |
| **Jack's Submission Repo** | Individual `README.md` linking to this Project Overview | [TODO: insert coursera repo link] |
| **Muthuu's Submission Repo** | Individual `README.md` linking to this Project Overview | [TODO: insert coursera repo link] |
| **PageSpeak Schedule** | Public repo hosting the GitHub Projects board for sprint tracking | [TODO: insert projects repo link] |

### Yocto Build Repo Layout

```
pagespeak-yocto/
├── meta-pagespeak/                      # Custom Yocto layer
│   ├── conf/
│   │   └── layer.conf
│   ├── recipes-kernel/
│   │   └── pagespeak-cam-driver/        # V4L2 character device kernel module
│   │       ├── pagespeak-cam-driver.bb
│   │       └── files/
│   │           ├── pagespeak-cam-driver.c
│   │           ├── pagespeak-cam-driver.h
│   │           └── Makefile
│   ├── recipes-app/
│   │   └── pagespeak-daemon/            # Pulls and builds the app repo
│   │       └── pagespeak-daemon.bb
│   ├── recipes-config/
│   │   ├── udev-rules/                  # Camera hotplug udev rules
│   │   └── systemd-services/            # Boot-time service files
│   └── recipes-support/
│       └── tesseract-lang/              # Tesseract English language data
├── conf/
│   └── local.conf
└── README.md
```

### Application Repo Layout

```
pagespeak-app/
├── src/
│   ├── main.c                           # Daemon entry point, signal handling
│   ├── capture.c / capture.h            # V4L2 frame capture interface
│   ├── preprocess.c / preprocess.h      # OpenCV image preprocessing
│   ├── ocr.c / ocr.h                   # Tesseract OCR integration
│   └── tts.c / tts.h                   # espeak-ng TTS output
├── include/
│   └── common.h                         # Shared definitions, logging macros
├── tests/                               # Unit and integration tests
├── Makefile
└── README.md
```

# Group Overview

## Team project members:

| Member | Role | Primary Responsibilities |
|--------|------|------------------------|
| **Jack Napoli** | System Architecture & Platform Lead | Yocto image build/config, custom V4L2 kernel module, GPIO button driver, udev rules, systemd boot integration, system block diagrams, overall integration testing |
| **Muthuu Svs** | Application & User Experience Lead | OCR processing pipeline (OpenCV + Tesseract), TTS integration (espeak-ng), userspace daemon design/implementation, detection accuracy tuning, user interaction flow, audio output config |