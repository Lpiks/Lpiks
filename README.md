# Abdelhadi Hammaz

**Senior Full-Stack & Systems Engineer | Process Engineering Systems Architect**  
Algiers, Algeria • Open to Global Remote Engineering & Systems Architecture Roles  

[![LinkedIn](https://img.shields.io/badge/LinkedIn-161b22?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/abdelhadi-hammaz)
[![Portfolio](https://img.shields.io/badge/Portfolio-161b22?style=flat-square&logo=googlechrome&logoColor=white)](https://abdelhadi-hammaz.netlify.app)
[![GitHub](https://img.shields.io/badge/GitHub-161b22?style=flat-square&logo=github&logoColor=white)](https://github.com/Lpiks)
[![Email](https://img.shields.io/badge/Email-161b22?style=flat-square&logo=microsoftoutlook&logoColor=white)](mailto:elhadihammaz@outlook.com)

---

### Engineering Pedigree & Scientific Discipline

A disciplined intersection of **Chemical Process Engineering** (*USTHB Master 2 — Mention Très Bien*) and **Full-Stack Systems Architecture**. I build digital architectures with the deterministic rigor of industrial petrochemical refineries (Sonatrach / Saidal standards): mathematical mass conservation, strict state boundaries, offline-first resilience, and zero tolerance for unhandled failure modes.

* **M.Sc. in Sustainable Development Process Engineering (IDDD)** — USTHB (*Mention Très Bien, June 2026*)
  * *Thesis:* Environmental Management Plan & Digital Telemetry System for Hydrocarbon Storage, Algiers Refinery (*Sonatrach*).
* **B.Sc. in Chemical Process Engineering (Génie des Procédés)** — USTHB (*June 2024*)
* **Industrial Experience:** Operational diagnostics at Sonatrach (*Sidi Rzine Refinery*) and pharmaceutical QA/QC at Groupe Saidal.

---

### Core Technical Arsenal

```
Front-End & 3D       :: React 19, Next.js 15, TypeScript Strict, Tailwind CSS v4, Three.js / WebGL, Zustand 5, GSAP
Mobile & Multimedia  :: React Native, Expo SDK 57, WebRTC (Mesh P2P), Expo Audio, Native Sensors, React Native TVOS
Desktop & Systems    :: Rust, Tauri 2, Electron 44, Python, Local Embedded SQLite (rusqlite / vector RAG)
Backend & Data       :: Node.js, Express 5, PostgreSQL / Supabase (RLS, GIN), MongoDB Atlas, Redis, Docker, Zod
Stealth & Scrapers   :: Playwright Stealth, Puppeteer Extra, Ghost-Cursor (Bézier physics), Twilio Voice SDK
```

---

### Production Systems & Architectural Case Studies

#### 01 // ATHAR — High-Precision Mobile Engine & Celestial Computation
* **Repository:** [Lpiks/Athar](https://github.com/Lpiks/Athar)
* **Stack:** `React 19.2.3` • `React Native 0.86.3` • `Expo SDK 57` • `adhan` • `expo-sensors` • `expo-sqlite` • `nativewind`
* **Celestial Mathematical Engine:** Implements exact solar zenith angle and astronomical calculation routines (`adhan`) to project high-precision Islamic prayer and fasting timelines without external network latency.
* **Hardware Sensor Fusion:** Directly interfaces with the physical device magnetometer (`expo-sensors`) to compute real-time directional Qibla vector orientation relative to true geographic north.
* **Embedded Local Persistence:** Offline-first architecture powered by embedded `expo-sqlite`, ensuring sub-millisecond local reads and zero cloud reliance.
* **Background Recitation Pipeline:** Low-power audio service via `expo-audio` paired with local push notification queues (`expo-notifications`).

#### 02 // STONELINK — Hybrid AI Sales Cockpit & Outreach Platform
* **Repository:** [Lpiks/StoneLink](https://github.com/Lpiks/StoneLink)
* **Stack:** `Next.js 15.1.0 (Turbopack)` • `React 19.0.0` • `Rust / Tauri 2` • `Playwright Stealth` • `Twilio Voice` • `Tailwind v4`
* **Hybrid Architecture:** Built as an enterprise hybrid system operating simultaneously as a modern Next.js 15 web platform and a low-latency native desktop application powered by **Rust / Tauri 2**.
* **Stealth Crawler Fleet:** Automated multi-source extraction pipeline (`bot:maps`, `bot:instagram`, `bot:ouedkniss`) running under `playwright-extra` and `puppeteer-extra-plugin-stealth` with randomized user-agent rotation.
* **Integrated Telephony & Softphone:** Direct browser/desktop dialing engine powered by `@twilio/voice-sdk` and Twilio Voice infrastructure.
* **Multi-LLM Orchestration:** Automated pitch generation and website weakness audits powered by coordinated Anthropic Claude, Google Gemini, and OpenAI API runners.

#### 03 // CINEDZ (CHILL_APP) — Distributed WebRTC Streaming & Smart TV Suite
* **Repository:** [Lpiks/Chill_App](https://github.com/Lpiks/Chill_App)
* **Stack:** `React 19` • `React Native` • `Expo SDK 57` • `react-native-webrtc` • `peerjs` • `expo-video` • `react-native-tvos`
* **Mesh WebRTC Architecture:** Peer-to-peer real-time video/audio streaming via `react-native-webrtc` and `peerjs` for synchronized remote watch parties.
* **Hardware-Accelerated Video:** Seamless playback of `.m3u8` HLS and MP4 streams via `expo-video` with zero third-party ads or iframe hijackings.
* **Android TV & Apple TV (TVOS) Monorepo:** Dedicated smart TV client built on `react-native-tvos` featuring hardware D-Pad focus traversal (`hasTVPreferredFocus`) and instant QR-code mobile authentication bridge.
* **High-Density Virtualization:** 60fps feed rendering powered by `@shopify/flash-list 2.0.2` and biometric security (`expo-local-authentication`).

#### 04 // EL-MOUHAMI PRO V3.0 — Judicial Desktop ERP & Local Rust RAG
* **Stack:** `Electron 44` • `React 19` • `TypeScript Strict` • `Rust` • `Tauri 2` • `PowerShell CIM` • `Supabase`
* **Algorithmic Litigation Deadlines:** Exact statutory calculations under the Algerian CPCA (Arts. 304, 327, 336, 354) with automatic Article 405 weekend and official holiday prorogation.
* **Direct Scanner Hardware Bridge:** Real-time hardware peripheral enumeration via PowerShell CIM queries and automated ADF duplex document capture (`naps2.console.exe`) directly into an encrypted GED vault.
* **100% In-Memory PII Anonymization:** Client-side regex stripping of national IDs, judicial docket numbers, and telephone identities prior to external LLM processing, re-hydrating structured answers locally.
* **Rust + Tauri 2 Voice Agent:** Companion desktop engine (`lib.rs` 604 lines) executing Groq Whisper Large-V3 STT, Llama 3.2 Vision OCR, and local embedded SQLite vector similarity search over national legal codes.

#### 05 // KOUINI CARAVANE 3D — Procedural Parametric Simulator & Factory BOM
* **Repository:** [Lpiks/Caravane](https://github.com/Lpiks/Caravane)
* **Stack:** `Next.js (React 19)` • `Three.js` • `React Three Fiber (R3F)` • `React Three Drei` • `Zustand` • `jsPDF`
* **100% Procedural 3D Modeling:** Generates vehicle bodies, interior chassis structures, and modular furniture systems entirely from mathematical parametric code without external `.glb` dependencies.
* **Physics & Mass Distribution Engine:** Calculates live vehicle axle weight distribution, center of gravity shift, solar power capacity, and water storage in real time.
* **Automated Factory BOM Generation:** One-click compiler exporting industrial Bill-of-Materials (BOM) PDFs with precise costing for manufacturing assembly lines.

#### 06 // PERFECT METAL ERP — Industrial CPQ, Slat Fabrication & Powder Coating OS
* **Repository:** [Lpiks/perfect-metal](https://github.com/Lpiks/perfect-metal)
* **Stack:** `Electron Native` • `React 19 Strict` • `TypeScript` • `Zustand 5` • `Tailwind CSS v4` • `100% Offline-First`
* **Deterministic Industrial CPQ:** Configures commercial rolling shutters in millimeters with automated curtain mass ($kg$), motor torque sizing ($Nm$), axle diameter selection ($arnothing 60-133\text{ mm}$), and compensatory spring boxes.
* **Vector CAD & Real-Time Coating:** Interactive 2D SVG vector shutter preview with real-time RAL powder colorimetry (surface area $m^2$ and powder consumption per 200°C oven cycle).
* **Workshop Cutting Slips (Fiche de Débit):** Automatically generates A4 cutting sheets ($L - 20\text{ mm}$) and coordinates a 6-stage factory Kanban from quotation to installation.

#### 07 // SMAE — Chemical Process Emissions & API 2517 Hydrocarbon Modeling
* **Domain:** Environmental Engineering & Petrochemical Refining (*Sonatrach Sidi Rzine Refinery*)
* **Stack:** `Node.js` • `Express` • `React` • `Chart.js` • `Petrochemical Mass Balances`
* **Atmospheric Emission Modeling:** Real-time compliance monitoring tracking $\text{SO}_x, \text{NO}_x, \text{CO}$, suspended particulates, and total volatile organic compounds (VOCs).
* **Storage Tank Vapor Loss:** Algorithmic calculation of standing and working evaporative losses from hydrocarbon storage vessels according to API 2517 standards. Evaluated at ~88% production readiness during university-refinery engineering defense.

#### 08 // LPIKS-BLOOM (MUSIC-STREAM) — Headless Audio Extraction Pipeline
* **Repository:** [Lpiks/Lpiks-Bloom](https://github.com/Lpiks/Lpiks-Bloom)
* **Stack:** `Expo SDK 54` • `React 19` • `expo-audio` • `Node.js / Express 5` • `@distube/ytdl-core` • `play-dl`
* **Clean Stream Extraction:** Resolves high-bitrate audio streams directly from YouTube and SoundCloud without third-party advertisements.
* **Native Audio Lifecycle:** Continuous background playback utilizing `expo-audio` with lock screen playback controls, track progress scrubbing, and local file caching.


#### 09 // RAHTI STORE — Multilingual E-Commerce & Rapid Order Routing Engine
* **Repository:** [Lpiks/rahti-store](https://github.com/Lpiks/rahti-store)
* **Stack:** `React 18` • `Vite 6` • `Tailwind CSS v4` • `i18next` • `WhatsApp Business API`
* **Trilingual Dynamic RTL Engine:** Instant seamless bi-directional switching between Arabic (`dir="rtl"`), French, and English with zero layout shift.
* **Frictionless Conversion Pipeline:** Eliminates mandatory checkout accounts by routing dynamic localized carts directly to WhatsApp business APIs and serverless Google Sheets operations.

---

### Engineering Philosophy

```
1. Determinism Over Guesswork  :: Systems must behave predictably under load. State machines over loose booleans.
2. Zero Unverified Inputs      :: Validate every external payload at the boundary with strict schemas (Zod).
3. Industrial Fault Tolerance  :: Offline-first architectures with FIFO replay queues. Software built like refinery piping.
4. Minimalist Interface Craft   :: Fast 150ms interaction curves, accessible contrast, and zero unstyled default controls.
```
