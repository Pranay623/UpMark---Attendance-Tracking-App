<div align="center">
  <img src="erp/Assets.xcassets/AppIcon.appiconset/UpMark_icon_no_watermark_1024x1024.png" width="96" height="96" alt="UpMark app icon" />
  <h1>UpMark</h1>
  <p><strong>Attendance, training, and student ID for AKGEC.</strong></p>
  <p>
    <a href="https://developer.apple.com/ios/"><img src="https://img.shields.io/badge/iOS-26.2%2B-171A21?logo=apple" alt="iOS 26.2 and later" /></a>
    <a href="https://developer.apple.com/xcode/swiftui/"><img src="https://img.shields.io/badge/SwiftUI-Native-168863?logo=swift&amp;logoColor=white" alt="Native SwiftUI" /></a>
  </p>
  <p>
    <a href="#screenshots">Screenshots</a> ·
    <a href="#features">Features</a> ·
    <a href="#getting-started">Getting started</a>
  </p>
</div>

## Screenshots

Pranay’s dashboard, attendance history, and student ID.

<div align="center">
  <table>
    <tr>
      <th scope="col">Light dashboard</th>
      <th scope="col">Dark dashboard</th>
    </tr>
    <tr>
      <td align="center"><a href="docs/screenshots/dashboard-light.jpg"><img src="docs/screenshots/dashboard-light.jpg" width="230" alt="Light dashboard greeting Pranay, with overall attendance and a semester picker" /></a></td>
      <td align="center"><a href="docs/screenshots/dashboard-dark.jpg"><img src="docs/screenshots/dashboard-dark.jpg" width="230" alt="Dark dashboard greeting Pranay, with overall attendance and allowed absences" /></a></td>
    </tr>
  </table>
  <table>
    <tr>
      <th scope="col">Subject attendance</th>
      <th scope="col">Digital student ID</th>
      <th scope="col">Technical training</th>
    </tr>
    <tr>
      <td align="center"><a href="docs/screenshots/subject-attendance-detail.jpg"><img src="docs/screenshots/subject-attendance-detail.jpg" width="150" alt="Expanded subject showing lecture attendance by date" /></a></td>
      <td align="center"><a href="docs/screenshots/digital-id.jpg"><img src="docs/screenshots/digital-id.jpg" width="150" alt="Pranay’s digital student ID with a barcode" /></a></td>
      <td align="center"><a href="docs/screenshots/technical-training.jpg"><img src="docs/screenshots/technical-training.jpg" width="150" alt="Technical training attendance percentage and daily log" /></a></td>
    </tr>
  </table>
</div>

## Features

| Feature | What you can do |
| --- | --- |
| Attendance dashboard | See your overall percentage, present and absent lecture counts, and how many lectures you can miss while staying at or above 75%. |
| Subject attendance | Switch semesters and expand a subject to review attendance by lecture date. |
| Digital student ID | Open your student card and its Code 128 barcode. |
| Technical training | Check your training attendance percentage and daily present or absent history. |
| Themes | Switch between Light, Dark, and Tint from the dashboard. |

## Getting started

Use a Mac with Xcode 26.2 or later and an iPhone simulator or device running iOS 26.2 or later.

```bash
git clone https://github.com/Pranay623/UpMark---Attendance-Tracking-App.git
cd UpMark---Attendance-Tracking-App
open erp.xcodeproj
```

Select the `erp` scheme and an iPhone destination, then press `⌘R`. Sign in with your AKGEC ERP credentials.

## Architecture

UpMark uses SwiftUI and MVVM. View models handle screen state and attendance calculations. Repositories communicate with the AKGEC ERP over HTTPS using an async `URLSession` client. The app stores sign-in credentials and session tokens in the iOS Keychain.

```mermaid
flowchart LR
    Views[SwiftUI views] --> ViewModels[View models]
    ViewModels --> Repositories[Repositories]
    Repositories --> Network[NetworkManager]
    Network --> ERP[AKGEC ERP]
```

| Path | Contents |
| --- | --- |
| [`erp/Features/`](erp/Features/) | Authentication, dashboard, identity, training, profile, and launch flows |
| [`erp/Core/`](erp/Core/) | Networking, Keychain storage, themes, and shared components |
| [`erp/Shell/`](erp/Shell/) | App navigation and the floating tab bar |
