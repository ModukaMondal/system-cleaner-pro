[![Discord](https://img.shields.io/badge/Discord-Join%20Server-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/x8NHWen6gy)
[![PayPal](https://img.shields.io/badge/PayPal-Donate%20Me-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/paypalme/ModukaMondal)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20WSL2-0A66C2?style=for-the-badge)](#)
[![Version](https://img.shields.io/badge/Version-5.2.2-2EA44F?style=for-the-badge)](#)

# System Cleaner Pro v5.2.2 🚀

**System Cleaner Pro** is a powerful, cross-platform system maintenance, cleaning, optimization, and diagnostic application built for ready-to-use desktop operation with Python and CustomTkinter.

Designed for Windows 10, Windows 11, and Linux environments, System Cleaner Pro combines advanced system cleaning, disk management, hardware monitoring, privacy tools, application management, and system diagnostics in one modern desktop application.

Featuring a professional dark navy interface, independent scrollable sidebar, customizable themes, multilingual support, and modular workspace architecture, System Cleaner Pro provides an integrated, direct-to-use solution for maintaining and monitoring your computer.

**Version:** 5.2.2  
**Platform:** Windows & Linux  
**Technology:** Python, CustomTkinter  
**Application Type:** Desktop System Utility

---

## 🌟 What's New in v5.2.2 & Upcoming v5.2.3

System Cleaner Pro v5.2.2 brings together all recent changes, new capabilities, cross-platform binary packaging, signed Windows verification, and unified release manifests—while all current and upcoming non-cloud updates remain in **v5.2.2** until **v5.2.3** transitions to a lightweight, **fully cloud-based** architecture.

### What Changed & What's New Since Previous Releases (v5.2.2)

- **🆕 New v5.2.2 Fixes, Hardening & Feature Updates:** Hardened command lookup and path fallbacks in restricted environments, eliminated `WinError 2` and `NoneType` / `.replace()` crashes during maintenance checks, and expanded cleanup, diagnostic, and UI stability across Explorer & Search History cleanup (TypedPaths, Jump Lists, Explorer cache, clean Explorer restart), Select All / Clear All bulk toggles, compact Developer/Coder/AI tool cache box, About page vertical scroll with Build & Integrity Info, and cross-platform audit while preserving zero-persistence portable behavior.
- **🔄 Unified Cross-Platform Manifests (`version.json` & `SHA256SUMS.json`):** Consolidated platform metadata and SHA-256 verification entries for both Windows (`SystemCleanerPro.exe`) and Linux (`SystemCleanerPro`) into synchronized manifest files so GitLab and fallback update checks stay aligned across operating systems.
- **✍️ Signed Windows Binary & Trusted Timestamping:** Packaged and verified standalone `SystemCleanerPro.exe` with Authenticode signing (`CN=System Cleaner Pro, O=ModukaMondal, C=IN`) and DigiCert timestamping (`http://timestamp.digicert.com`).
- **🐧 Native Linux Binary & Live Verification:** Built standalone Linux x86_64 ELF binary (`SystemCleanerPro`) in Ubuntu / WSL2 (passing 754 regression tests and building with `python3.12-dev` / `libpython3.12-dev`) and verified live desktop execution.
- **📂 Staged Release Artifacts in `C:\dist` & GitLab Sync:** Organized `SystemCleanerPro.exe`, `SystemCleanerPro`, `SHA256SUMS.json`, and `version.json` alongside repository files (`.gitattributes`, `.gitignore`, `CHANGELOG`, `LICENSE`, `README.md`) and pushed updates to GitLab (`main` branch with Git LFS).
- **📌 Current Release Scope (`v5.2.2`):** Until the cloud-based architecture is live, all ongoing updates and new additions stay inside **v5.2.2**.

### Upcoming in v5.2.3 — Fully Cloud-Based Architecture (Planned Roadmap)

- **☁️ Fully Cloud-Based v5.2.3 Transition:** When **v5.2.3** arrives, it will be **fully cloud-based** and deliver a **very small download/footprint size**.
- **🔄 Automatic Cloud Updates Without Re-Downloading the App:** Because v5.2.3 will be fully cloud-based, changes can update automatically from the cloud without requiring users to manually download a new full application every time.
- **🛠️ Cloud Management & Flexibility:** The cloud layer will support direct management of cloud-hosted logic, configurations, and updates—including the ability to add or adjust code components, rules, and even emojis directly on the cloud side—while keeping future updates lightweight and fast.
- **⏳ Until v5.2.3 Rolls Out:** All current updates and improvements remain in **v5.2.2** until the fully cloud-based **v5.2.3** release is ready.

### Key Features & Improvements

- **✍️ Signed Windows Release & Trusted Timestamping:** Windows standalone binary (`SystemCleanerPro.exe`) digitally signed with Authenticode (`CN=System Cleaner Pro`, `O=ModukaMondal`, `C=IN`, thumbprint `58A0865B8D84A317847EE0A29A5F0D69DD2D3B96`) and timestamped via DigiCert (`http://timestamp.digicert.com` / `CN=DigiCert Trusted G4 TimeStamping RSA4096 SHA256 2025 CA1`, valid through `05/11/2037 05:29:59`) for long-term signature date/time verification.
- **🐧 Native Linux Build, Verified Execution & SHA-256 Checksums:** Built standalone Linux binary (`SystemCleanerPro`) natively in Ubuntu / WSL2 and synchronized SHA-256 checksums across `SHA256SUMS.json` and `version.json`:
  - **Windows (`SystemCleanerPro.exe`):** `922bf940f1e1a8b12e6e8308aff828f6bf8a800cad9b88745343a44ed0a52486`
  - **Linux (`SystemCleanerPro`):** `54ff27bd86be21b7755f41ac76cbf6d8b5714c4f839d024a7c986b8a80c96c72`
- **🗑️ Resilient Trash / Recycle Bin Fallback:** Safely skips unsupported platform Recycle Bin / Trash operations (such as on Linux/WSL2 environments where `gio: trash` is unsupported) with clear status reporting while allowing the rest of the cleanup run to complete smoothly.
- **🩺 Advanced Disk Health & SMART Diagnostics:** Physical storage health monitoring using available Windows Storage Health, SMART, and Linux storage diagnostic interfaces. Displays available drive health information and diagnostic results.
- **🛠️ System Health & Repair:** Integrated system diagnostic and repair utilities, including Windows SFC, DISM, CHKDSK and Linux filesystem checking tools where supported.
- **📊 Hardware & Network Monitoring:** Hardware telemetry covering CPU information, processor cores, memory usage, GPU information where supported, storage information, and network monitoring.
- **⚡ Built-in Internet Speed Test:** Network speed testing with Cloudflare public endpoints and optional Ookla speedtest-cli integration.
- **🧹 Advanced Smart Cleaner:** Cleans temporary files, application caches, browser caches, Windows web caches, Explorer & Search History items, Developer/Coder/AI tool caches, supported creative application caches, gaming caches, and other selected maintenance categories.
- **💾 Advanced Storage Management:** Duplicate File Finder, Large File Analyzer, disk space analysis, storage visualization, and safe redundant-file removal.
- **🔐 Privacy & Security Tools:** Browser extension management, clipboard management, privacy-related maintenance, and secure drive-wiping utilities.
- **📦 Advanced Application Management:** Installed application inventory, App Cleaner, residual-file detection, and bulk software uninstallation.
- **🚀 Startup Manager:** Manage supported Windows startup registry entries, Linux desktop startup entries, and user systemd services.
- **⚙️ Advanced System Tools:** Software update management through Windows Package Manager (`winget`), CPU/RAM optimization utilities, storage optimization, and SSD TRIM support where available.
- **📋 Execution Logs & Reports:** Monitor maintenance activity and review diagnostic and execution information. Supported reporting features provide exportable maintenance records.
- **🎨 Modern Dark/Light Interface:** Professional CustomTkinter interface with instant theme switching and custom application branding.
- **🌐 Multilingual Interface:** Localization support through JSON translation catalogs in the `locales/` directory.
- **🖥️ Cross-Platform Architecture:** Platform-specific Windows and Linux implementations with operating-system-aware commands and diagnostic fallbacks.
- **📦 Standalone Application Packaging:** Ready-to-run standalone executables for Windows and Linux with clean artifact verification.

---

## 🛠️ Core Workspace & Features

System Cleaner Pro provides an independently scrollable sidebar and modular workspace architecture with lazy-loaded application pages.

### 1. Dashboard & Hardware Monitoring

- System information overview
- CPU model and processor information
- RAM usage and memory statistics
- GPU information where supported
- Storage and mounted-volume information
- Network monitoring
- Hardware diagnostic information

### 2. Speed Test

- Internet download speed measurement
- Internet upload speed measurement
- Network latency and connection testing
- Cloudflare speed test integration
- Optional Ookla speedtest-cli support

### 3. System Cleaner & Storage Management

- Temporary file cleaner
- Browser cache cleaner
- Windows web cache cleaner
- Explorer & Search History cleanup (TypedPaths, Jump Lists, Explorer cache, clean Explorer restart)
- Developer/Coder/AI tool cache cleanup
- Creative application cache cleaner
- Gaming application cache cleaner
- Recycle Bin cleanup (with safe fallback/skip on unsupported platforms)
- DNS cache flushing on supported Windows systems
- Duplicate File Finder
- Large File Analyzer
- Disk Space Visualizer
- Safe redundant-file removal
- Storage analysis and management

### 4. Privacy & Security

- Browser Extensions Manager
- Secure Drive Wiper
- Clipboard Manager
- Privacy-related cleanup utilities
- Safe cleanup controls
- Supported file and folder exclusion management

### 5. Application & Software Management

- App Cleaner
- Installed application inventory
- Application residual-file detection
- Bulk Software Uninstaller
- Deep uninstall scanning
- Startup Manager
- Software update management

### 6. System Health & Repair

- Disk Health diagnostics
- SMART and storage-health information where exposed by the hardware
- Windows SFC integration
- Windows DISM integration
- Windows CHKDSK integration
- Linux filesystem diagnostic integration
- System health information and diagnostic reporting

### 7. Advanced Tools & Utilities

- CPU and RAM optimization utilities
- Clipboard Manager
- Execution Logs
- Windows software update management using `winget`
- Disk optimization
- SSD TRIM support
- Advanced system maintenance tools

### 8. Tools, Settings & Application Information

- Dark/Light appearance switching
- Language selection
- Localization management
- Maintenance reminders
- Automatic maintenance settings
- Exclusions and whitelist management
- Application configuration
- About and application information (including Build & Integrity Info and update checks with GitLab primary and itch.io fallback)

---

## 🧹 Advanced Cleaning & Maintenance

System Cleaner Pro is designed to provide granular control over supported cleaning operations.

### Cleaning Categories

| Category | Description |
|---|---|
| Temporary Files | Removes selected temporary files |
| Browser Caches | Cleans supported browser cache locations |
| Windows Web Cache | Cleans supported Windows web cache data |
| Explorer & Search History | Cleans TypedPaths, Jump Lists, and Explorer cache with clean Explorer restart |
| Developer / Coder / AI Caches | Cleans supported developer, coding, and AI tool cache locations |
| Creative App Caches | Removes selected creative application cache files |
| Gaming Caches | Cleans supported gaming application caches |
| Recycle Bin | Performs supported Recycle Bin cleanup or safely skips when unsupported |
| DNS Cache | Flushes the Windows DNS resolver cache |
| Application Residues | Identifies supported leftover application files |

### Safety & Maintenance Controls

- User-configurable cleanup exclusions
- Path and extension whitelist support
- Safe path validation
- Protected system-location handling
- Background maintenance operations
- Progress indicators and live status updates
- Maintenance summaries
- HTML and TXT report support where available

---

## 💽 Advanced Storage & File Management

System Cleaner Pro includes additional storage tools for identifying unnecessary files and understanding disk usage.

### Duplicate File Finder

- File comparison using SHA-256 hashing
- Duplicate identification
- Redundant-copy management
- Safe removal through the system Recycle Bin where supported

### Large File Analyzer

- Configurable large-file size thresholds
- Identification of large files
- Storage usage inspection
- Safe file removal through supported Recycle Bin integration

### Disk Space Visualizer

- Storage usage inspection
- Directory and file size analysis
- Identification of storage-consuming locations
- Improved visibility into available disk space

---

## 🩺 Disk Health & System Diagnostics

The Disk Health module provides diagnostic information from the storage-health interfaces exposed by the operating system and hardware.

### Windows

- Windows Storage Health information
- Physical drive health queries
- SMART failure-prediction information where exposed
- PowerShell-based diagnostic integration

### Linux

- Linux storage information
- Supported block-device inspection
- SMART information when compatible tools and hardware interfaces are available
- Filesystem diagnostic integration

**Important:** SMART information depends on hardware, storage controllers, USB enclosures, drivers, and operating-system support. Not every device exposes all diagnostic attributes.

---

## 🚀 Startup & Application Management

### Startup Manager

Manage supported startup configurations.

**Windows:**

- Startup registry entries
- Run and RunOnce entries
- Supported startup backup and restoration operations

**Linux:**

- XDG autostart desktop entries
- User-level systemd services
- Supported startup configuration management

### Application Cleaner & Uninstaller

- Installed application inventory
- Application search and filtering
- Residual AppData and configuration scanning where supported
- Official application uninstaller integration
- Optional deep-scan functionality
- Reviewable removal selections
- Safe cleanup using supported file-removal mechanisms

---

## 🎨 Modern User Interface & Customization

System Cleaner Pro uses CustomTkinter to provide a professional desktop interface.

### Interface Features

- Dark navy sidebar design
- Independent sidebar scrolling
- Modular workspace navigation
- Lazy-loaded application pages
- Dark Mode
- Light Mode
- Live status messages
- Progress indicators
- Responsive layouts
- Application branding

### Branding & Assets

The application uses custom branding resources:

- `assets/logo.ico` — Windows application icon
- `assets/logo.png` — Cross-platform application logo

The branding assets are included in the project and are used by supported application and packaging components.

---

## 🌐 Multi-Language Localization

System Cleaner Pro uses JSON-based localization catalogs stored in `locales/`.

The existing localization catalog includes support for:

- English
- Hindi
- Sanskrit
- Bengali
- Urdu
- Arabic
- Japanese
- Chinese
- South Korean
- North Korean

The shared localization system supports translated interface strings and language-dependent application text.

---

## 🛡️ Privacy, Safety & User Control

System Cleaner Pro is designed around local system maintenance and user-controlled operations.

### Privacy-Focused Design

- No advertising modules
- No forced subscription requirements
- Local processing for supported cleaning and diagnostic operations
- User-controlled maintenance operations
- No intentional collection or sale of personal system data

### Network-Dependent Features

Some optional features require internet access:

- Cloudflare speed testing
- Optional Ookla speed testing
- Online software update checks
- Verified update downloads

Core local cleaning and diagnostic functionality does not require an internet connection when its required local tools and dependencies are available.

### Safe Operation

- Validated cleanup paths
- Configurable exclusions
- Safe removal mechanisms where supported
- Diagnostic fallbacks
- Operating-system-specific command handling

### Positive Highlights

- **✅ Clean Signed Windows Binary:** Standalone `SystemCleanerPro.exe` built cleanly, signed with `CN=System Cleaner Pro` (`O=ModukaMondal`, `C=IN`), and timestamped via DigiCert (`http://timestamp.digicert.com`).
- **✅ Resilient Command & Path Execution:** Hardened Windows command lookup (including `powershell.exe` fallback via `System32` / `Sysnative` / `SystemRoot`) when `PATH` is empty or restricted, eliminating `WinError 2` and `NoneType` / `.replace()` crashes.
- **✅ Verified Release Manifests & GitLab Sync:** Clean `dist` artifact layout (`SystemCleanerPro.exe`, `SystemCleanerPro`, `version.json`, `SHA256SUMS.json`) with synchronized SHA-256 hashes pushed to GitLab (`main`).

---

## 🖥️ System Requirements

### Windows

- Windows 10 or Windows 11
- 64-bit operating system
- Ready-to-run standalone executable (`SystemCleanerPro.exe`)
- Administrator privileges for operations that require elevation
- Internet connection for optional online features

### Linux

- Supported modern Linux distribution
- Ubuntu and compatible distributions
- Ready-to-run standalone executable (`SystemCleanerPro`)
- Appropriate permissions for selected maintenance operations
- `sudo` or supported privilege escalation when required

Some advanced features depend on operating-system utilities, installed packages, drivers, and hardware capabilities.

---

## 🚀 Direct Usage

System Cleaner Pro is ready to use directly as a standalone application without manual Python, pip, or dependency setup.

### Windows 10 / Windows 11

- Launch `SystemCleanerPro.exe` directly
- Run as Administrator when system-level repair, registry, or elevated maintenance actions are needed
- Verify file integrity anytime using `SHA256SUMS.json` and `version.json`

### Linux (Ubuntu / WSL2 / Desktop)

- Place `SystemCleanerPro` in your target folder
- Enable execute permission once if needed (`chmod +x SystemCleanerPro`) and run `./SystemCleanerPro` directly
- Verify file integrity anytime using `SHA256SUMS.json` and `version.json`

---

## 📦 Standalone Binaries & Release Verification

Official pre-built standalone executables are published with SHA-256 verification manifests (`SHA256SUMS.json` and `version.json`):

- **Windows (`SystemCleanerPro.exe`):** Authenticode signed with DigiCert timestamp — SHA-256: `922bf940f1e1a8b12e6e8308aff828f6bf8a800cad9b88745343a44ed0a52486`
- **Linux (`SystemCleanerPro`):** Native x86_64 ELF standalone executable; ready to run directly — SHA-256: `54ff27bd86be21b7755f41ac76cbf6d8b5714c4f839d024a7c986b8a80c96c72`