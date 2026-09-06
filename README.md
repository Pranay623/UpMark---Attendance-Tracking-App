# UpMark - Modern College ERP iOS Client

[![Swift](https://img.shields.io/badge/Swift-5.9%2B-orange.svg?style=flat&logo=swift)](https://swift.org)
[![Platform](https://img.shields.io/badge/Platform-iOS%2016.0%2B-lightgrey.svg?style=flat&logo=apple)](https://developer.apple.com/ios/)
[![SwiftUI](https://img.shields.io/badge/UI-SwiftUI-blue.svg?style=flat&logo=swift)](https://developer.apple.com/xcode/swiftui/)
[![Architecture](https://img.shields.io/badge/Architecture-MVVM%20%2B%20Clean%20Architecture-purple.svg?style=flat)]()
[![Security](https://img.shields.io/badge/Security-Keychain%20Secured-success.svg?style=flat&logo=apple)]()

UpMark is a high-performance, native iOS client built with SwiftUI that interfaces with university ERP portals. Designed to transform conventional legacy portal experiences into a fluid, tactile, and modern mobile app, UpMark provides real-time academic insights, attendance metrics, leaves calculation, digital barcode identity cards, and technical training tracking.

---

## Screenshots

<div align="center">
  <table>
    <tr>
      <td align="center"><b>Dashboard (Light)</b></td>
      <td align="center"><b>Dashboard (Dark)</b></td>
      <td align="center"><b>Subject Attendance Detail</b></td>
    </tr>
    <tr>
      <td><img src="docs/screenshots/dashboard-light.jpg" width="240" alt="Dashboard Light Mode" /></td>
      <td><img src="docs/screenshots/dashboard-dark.jpg" width="240" alt="Dashboard Dark Mode" /></td>
      <td><img src="docs/screenshots/subject-attendance-detail.jpg" width="240" alt="Subject Attendance Detail" /></td>
    </tr>
    <tr>
      <td align="center"><b>Digital Student ID</b></td>
      <td align="center"><b>Technical Training Logs</b></td>
      <td align="center"><b>Dynamic Theming & Haptics</b></td>
    </tr>
    <tr>
      <td><img src="docs/screenshots/digital-id.jpg" width="240" alt="Digital Identity Card" /></td>
      <td><img src="docs/screenshots/technical-training.jpg" width="240" alt="Technical Training Attendance" /></td>
      <td align="center">
        <em>Native SwiftUI components with custom floating glassmorphism navigation bar and adaptive theme engine</em>
      </td>
    </tr>
  </table>
</div>

---

## Key Features

- **Real-Time Attendance Analytics**:
  - Live percentage tracking with visual ring indicators.
  - Granular breakdown of present, absent, total lecture count, and target threshold goals (e.g. 75% rule).
  - Safe bunk / leave headroom calculator: Computes how many classes a student can skip without falling below threshold.
- **Subject-by-Subject Drilldown**:
  - Detailed chronological timeline logs with individual lecture presence/absence status markers.
  - Multi-semester picker support with persistent selection storage.
- **Digital Identity & Barcode Pass**:
  - Dynamic student ID card with real-time Code 128 barcode generation via Apple CoreImage filters.
  - Scannable at campus turnstiles, library checkouts, and transport gates.
- **Technical & Transport Attendance**:
  - Dedicated training attendance monitor with attention-required indicators and timestamped historical logs.
- **Multi-Theme Engine**:
  - Full native support for Light, Dark, and custom Tint styling modes with fluid spring transitions.
- **Biometric / Keychain Credential Management**:
  - Persistent, secure session storage (OAuth tokens, session cookies, and user credentials) using iOS Security Keychain Services.
  - Intelligent auto-login pipeline during splash launch.

---

## Architectural Design

UpMark is engineered following **MVVM (Model-View-ViewModel)** with **Clean Architecture Separation of Concerns**.

```mermaid
graph TD
    UI[SwiftUI Views] -->|Binds to @Published State| VM[ViewModels @MainActor]
    VM -->|Dispatches Business Logic / Coroutines| REPO[Repository Layer]
    REPO -->|Data Requests| NET[NetworkManager Singleton]
    REPO -->|Persists Auth & Tokens| SEC[KeychainHelper]
    NET -->|Async/Await URLSession| API[University ERP REST / OAuth API]
    API -->|JSON / Token Responses| NET
    NET -->|Decodes Codable Models| REPO
    REPO -->|Domain Entities| VM
    VM -->|Reactive Updates| UI
```

### Layer Responsibilities

1. **Presentation Layer (`Features/*/View`)**:
   - Declarative SwiftUI views completely decoupled from network logic.
   - Dynamic layouts utilizing glassmorphic surfaces (`.ultraThinMaterial`), custom tactile button styles, and interactive state animations.
   - Global floating tab bar in `MainShellView`.

2. **State & Presentation Logic Layer (`Features/*/ViewModel`)**:
   - Isolated to `@MainActor` to ensure thread-safe UI updates.
   - Leverages Swift Combine & `@Published` properties to expose granular screen states (`initial`, `loading`, `loaded`, `error`).
   - Encapsulates domain calculations (e.g. attendance percentage, allowed bunk calculations, date grouping).

3. **Data & Repository Layer (`Features/*/Repository`)**:
   - Acts as a single source of truth for features.
   - Coordinates caching, parameter formatting (e.g., `x-www-form-urlencoded` payloads for OAuth endpoints), and headers composition (`x-access-token`, `x-session-id`).

4. **Core Infrastructure Layer (`Core/`)**:
   - **`NetworkManager`**: Generic, concurrency-safe wrapper around `URLSession` utilizing async/await, centralized status validation, and error mapping.
   - **`KeychainHelper`**: Direct C-level wrapper over Apple Security framework (`kSecClassGenericPassword`) preventing plain-text token exposure in `UserDefaults`.
   - **`BarcodeGenerator`**: CoreImage-based generator (`CICode128BarcodeGenerator`) transforming student registration IDs into scan-ready vector barcodes.
   - **`Theme`**: Color palettes, tactile button feedback styles, and gradient presets.

---

## Project Structure

```text
erp/
├── Core/
│   ├── Components/          # Reusable UI widgets (BarcodeGenerator, ProgressRingView)
│   ├── Network/             # Generic async/await URLSession HTTP client & errors
│   ├── Storage/             # Apple Keychain wrapper for credential & token storage
│   └── Theme/               # Color tokens, dynamic themes, gradients & styles
├── Features/
│   ├── Auth/                # Authentication views, token models, and repositories
│   ├── Dashboard/           # Subject attendance, analytics, and semester switcher
│   ├── Identity/            # Digital ID card with dynamic barcode rendering
│   ├── TechnicalTraining/   # Lab & transport attendance logs
│   ├── Profile/             # User info, preferences, theme toggler, and logout
│   └── Splash/              # Launch workflow, token validation, and auto-login
├── Shell/
│   └── MainShellView.swift  # Floating bottom navigation bar & view coordinator
└── erpApp.swift             # App lifecycle entry point & scene configuration
```

---

## Getting Started

### Prerequisites

- macOS Sonoma or later
- Xcode 15.0+
- iOS 16.0+ Deployment Target
- Swift 5.9+

### Build & Run

1. Clone the repository:
   ```bash
   git clone https://github.com/dauntlessdaksh/erp_swift.git
   cd erp_swift
   ```

2. Open the Xcode project:
   ```bash
   open erp.xcodeproj
   ```

3. Select your target simulator (e.g. iPhone 15 Pro / iOS 17+) or connected physical device.
4. Press `Cmd + R` to build and run.

---

## Security & Privacy

- **Zero Third-Party Tracking**: UpMark does not include external telemetry or analytics trackers.
- **Encrypted Local Storage**: Session tokens and credentials are encrypted directly using iOS Keychain Services with hardware-backed Secure Enclave support.
- **Strict HTTPS**: All network communications with the university backend require TLS.
