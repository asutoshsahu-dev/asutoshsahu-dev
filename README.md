<div align="center">

# Asutosh Sahu

### **Systems, Embedded IoT & Full-Stack Software Developer**
**📍 Angul, Odisha, India 🇮🇳**

*AI-native Gen-Z builder shipping offline-resilient **C++17**, **Flutter / Android**, **Python**, and **ESP32** systems—combining high-velocity prototyping with strict compiler gates, security threat models, and automated CI.*

![Location](https://img.shields.io/badge/Angul%2C%20Odisha-India-0F766E?style=for-the-badge&logo=googlemaps&logoColor=white)
[![Email](https://img.shields.io/badge/Email-asutoshsahuofficial%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:asutoshsahuofficial@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-asutoshsahu--dev-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/asutoshsahu-dev)

<br/>

![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-3%2F3%20Passing-15803D?style=flat-square&logo=githubactions&logoColor=white)
![Automated Tests](https://img.shields.io/badge/Tests-287%20Cases%20%2B%206%20C%2B%2B%20Suites-1D4ED8?style=flat-square)
![Strict Compiler](https://img.shields.io/badge/Strict%20C%2B%2B17-Zero%20Warnings%20CI-00599C?style=flat-square&logo=cplusplus&logoColor=white)

</div>

---

## Featured Systems

#### 1. [Drishti Smart Navigation](https://github.com/asutoshsahu-dev/drishti-smart-navigation) &nbsp; [![CI](https://github.com/asutoshsahu-dev/drishti-smart-navigation/actions/workflows/ci.yml/badge.svg)](https://github.com/asutoshsahu-dev/drishti-smart-navigation/actions/workflows/ci.yml)
- **Architecture:** Dual-core **ESP32 FreeRTOS** smart-cane firmware (`70ms` obstacle loop, `12-slot` offline FIFO queue, warm TLS) paired with an Android **Flutter + Riverpod 3** caregiver & assistive-vision app and **Firebase Cloud Functions v2** backend.
- **Security & Reliability:** On-device **MediaPipe TFLite** + **ARCore** Kotlin channels, Groq VLM with circuit breaker, **HMAC-SHA256** telemetry ingestion with replay TTL, fail-closed **Firestore RBAC**, and geofence hysteresis (`+30m`).
- **Verification:** `256` Flutter unit/widget/regression tests + `13` Node.js security/geofence tests + Ubuntu Android Debug APK CI.

#### 2. [C++17 Hybrid RAG Chatbot](https://github.com/asutoshsahu-dev/cpp-chatbot) &nbsp; [![CI](https://github.com/asutoshsahu-dev/cpp-chatbot/actions/workflows/ci.yml/badge.svg)](https://github.com/asutoshsahu-dev/cpp-chatbot/actions/workflows/ci.yml)
- **Architecture:** Multithreaded **C++17** HTTP server (`cpp-httplib` `ThreadPool(64)`, `libcurl`) with a pure decoupled retrieval and security core ([`chatbot_core.hpp`](https://github.com/asutoshsahu-dev/cpp-chatbot/blob/main/Source/chatbot_core.hpp)) and zero-framework SPA frontend.
- **Security & Reliability:** Token-overlap FAQ retrieval with synonym/qualifier scoring, pre-routing **DNS-rebinding (`Host`)**, **Origin/Referer CSRF**, `TRACE`/`TRACK` blocking, strict CSP (`script-src 'self'`), `timingSafeCompare`, memory-bounded rate limits, and atomic `.tmp` writes (`MoveFileExA` / `std::rename`).
- **Verification:** `6` CMake/CTest C++17 unit test suites executing in Release (`-O3 -DNDEBUG`) + Ubuntu strict `-Wall -Wextra -Werror` syntax CI.

#### 3. [Layered Raster Drawing App](https://github.com/asutoshsahu-dev/drawingapp-py) &nbsp; [![CI](https://github.com/asutoshsahu-dev/drawingapp-py/actions/workflows/ci.yml/badge.svg)](https://github.com/asutoshsahu-dev/drawingapp-py/actions/workflows/ci.yml)
- **Architecture:** Layered **Python 3.11+ / Tkinter / Pillow** raster editor decoupling a headless image and geometry engine ([`canvas_engine.py`](https://github.com/asutoshsahu-dev/drawingapp-py/blob/main/Source/canvas_engine.py)) from GUI event bindings.
- **Security & Reliability:** Dual-surface Canvas + transparent `RGBA` compositing, `500`-item periodic raster baking, O(1) bounded `deque(maxlen=30)` undo/redo, and crash-safe atomic export (`tempfile.mkstemp` + `os.replace`).
- **Verification:** `18` automated tests (`4` zero-display headless engine tests + `14` Tkinter layout, shortcut, and export tests under Ubuntu `Xvfb`).

---

## Code-Backed Tech Stack

<div align="center">

**Languages**  
![C++17](https://img.shields.io/badge/C%2B%2B17-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=flat-square&logo=javascript&logoColor=F7DF1E)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

**Mobile, Desktop & Embedded**  
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=black)
![ESP32](https://img.shields.io/badge/ESP32%20FreeRTOS-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Tkinter & Pillow](https://img.shields.io/badge/Tkinter%20%2B%20Pillow-3776AB?style=flat-square&logo=python&logoColor=white)

**Systems, Cloud & CI**  
![CMake](https://img.shields.io/badge/CMake%20%2B%20CTest-064F8C?style=flat-square&logo=cmake&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase%20%2B%20Firestore-DD2C00?style=flat-square&logo=firebase&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05033?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

</div>

---

## Engineering Workflow (`AI-Native Speed × Production Discipline`)

- **Rapid Iteration, Strict Gates:** Use AI-assisted development for high-velocity prototyping, then enforce zero-warning builds (`-Wall -Wextra -Werror`, `flutter analyze`), automated regression tests, and reproducible toolchains before merging.
- **Testable Module Boundaries:** Isolate pure retrieval, cryptography, geometry, and persistence state from UI and OS glue so business logic verifies deterministically offline and in headless CI.
- **Explicit Trade-offs & Threat Models:** Document system architecture (`Mermaid`), design trade-offs, security assumptions (`SECURITY.md`), and honest known limitations in every repository.
