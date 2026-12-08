# Asutosh Sahu

**Software Developer — Systems, Embedded IoT & Full-Stack Applications**  
Angul, Odisha, India

[![Email](https://img.shields.io/badge/Email-asutoshsahuofficial%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:asutoshsahuofficial@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-asutoshsahu--dev-181717?style=flat&logo=github&logoColor=white)](https://github.com/asutoshsahu-dev)

Building deterministic, offline-resilient applications across **C++17**, **Python**, **Dart / Flutter**, and **ESP32 embedded systems**—with emphasis on clean modular boundaries, automated CI verification, defense-in-depth security, and crash-safe persistence.

---

## Featured Engineering Projects

| Project | Stack | Architectural Highlights | Status & Code |
| :--- | :--- | :--- | :--- |
| **[`drishti-smart-navigation`](https://github.com/asutoshsahu-dev/drishti-smart-navigation)** | `Flutter` • `Dart` • `Kotlin` • `ESP32 C++` • `Firebase` | Dual-core ESP32 FreeRTOS smart-cane firmware paired with an Android Flutter caregiver/assistive-vision client (Riverpod 3, on-device MediaPipe TFLite + ARCore depth, Groq VLM with circuit breaker), HMAC-SHA256 Cloud Functions v2, fail-closed Firestore RBAC, `256` Flutter tests & `13` Node.js tests | [Repository](https://github.com/asutoshsahu-dev/drishti-smart-navigation) |
| **[`cpp-chatbot`](https://github.com/asutoshsahu-dev/cpp-chatbot)** | `C++17` • `CMake` • `cpp-httplib` • `libcurl` • `Vanilla JS` | Multithreaded HTTP server (`ThreadPool(64)`), decoupled pure RAG core (`chatbot_core.hpp`), token-overlap retrieval with synonym/qualifier scoring, Host/Origin CSRF & strict CSP middleware, `timingSafeCompare`, atomic `.tmp` swap persistence, and CTest CI | [![CI](https://github.com/asutoshsahu-dev/cpp-chatbot/actions/workflows/ci.yml/badge.svg)](https://github.com/asutoshsahu-dev/cpp-chatbot/actions/workflows/ci.yml) |
| **[`drawingapp-py`](https://github.com/asutoshsahu-dev/drawingapp-py)** | `Python 3.11+` • `Tkinter` • `Pillow` | Dual-surface Canvas + RGBA compositing app with headless domain core (`canvas_engine.py`), O(1) bounded `deque(maxlen=30)` undo/redo, 500-item canvas baking, crash-safe `os.replace` export, and `18` headless + Xvfb GUI tests | [![CI](https://github.com/asutoshsahu-dev/drawingapp-py/actions/workflows/ci.yml/badge.svg)](https://github.com/asutoshsahu-dev/drawingapp-py/actions/workflows/ci.yml) |

---

## Technical Stack

- **Languages:** `C++17`, `C`, `Python`, `Dart`, `JavaScript`, `Kotlin`, `SQL`
- **Systems & Backend:** `CMake` / `CTest`, `cpp-httplib`, `libcurl`, `Node.js` (Firebase Cloud Functions v2), `Cloud Firestore`, atomic file persistence
- **Mobile, Desktop & Embedded:** `Flutter` / `Riverpod`, `Android` native channels (MediaPipe TFLite, ARCore), `Tkinter` / `Pillow`, `ESP32` FreeRTOS firmware
- **Engineering & Tooling:** `Git`, `GitHub Actions CI` (Ubuntu GCC, CTest, Xvfb headless GUI testing), security hardening (HMAC-SHA256, constant-time auth, CSP/CSRF guards)

---

## Engineering Practices

- **Decoupled Testable Cores:** Extract pure business, retrieval, and rendering math out of framework/UI glue (`chatbot_core.hpp`, `canvas_engine.py`) so suites execute cleanly under `-Wall -Wextra -Werror` and headless CI.
- **Offline-Resilient Design:** Deterministic local fallbacks (`knowledge.json`, ESP32 FIFO telemetry queue, transparent RGBA layer compositing) ensure graceful degradation when cloud connectivity or APIs are unavailable.
- **Explicit Trade-offs & Threat Models:** Repositories document architecture diagrams, design trade-offs, known limitations, and security controls upfront.
