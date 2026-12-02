<div align="center">

# ⚡ G-SKU Studio — Google One & Gemini SKU Intelligence Workbench

### **Decode Every Google One & Gemini Subscription SKU — Simulate, Audit & Verify Across iOS StoreKit 2 and Android Play Billing in One Offline Windows Workbench.**

[![Download v1.2.0](https://img.shields.io/badge/Download-v1.2.0_(Portable_ZIP)-1f6feb?style=for-the-badge&logo=windows)](https://github.com/T77GHOIB/gsku_studio/releases/tag/v1.2.0)
[![VirusTotal 0/69](https://img.shields.io/badge/VirusTotal-0_%2F_69_Clean-2ea44f?style=for-the-badge&logo=virustotal)](https://www.virustotal.com/gui/file/b81ce43a2f08295e1d3ebb4ff5a6a01a3230cad6487eb387b4931b7657398ba3)
[![Platform](https://img.shields.io/badge/Platform-Windows_10%2F11_x64-0078D6?style=for-the-badge&logo=windows)](#download--installation)
[![Zero Install](https://img.shields.io/badge/Runtime-Standalone_Zero_Dependencies-2ea44f?style=for-the-badge)](#download--installation)
[![Catalog](https://img.shields.io/badge/Catalog-218_Verified_SKUs-8957e5?style=for-the-badge)](#2-empirical-sku-catalog-digest--218-cross-repository-verified-skus)
[![Bilingual](https://img.shields.io/badge/UI-English_%2F_Bahasa_Indonesia-f97316?style=for-the-badge)](#-key-capabilities-at-a-glance)

**Native Windows Nuitka `--standalone` Portable ZIP (`0 / 69` VirusTotal Clean) · Synced to `g1-acq-plus v9.7.0` (`com.google.GoogleMobile.*` Dual-Channel 30TB) · 100% Offline Anti-Takedown `.sgmodule` Engine · Zero Cloud Telemetry · 100% Bilingual (`EN` / `ID`)**

[⬇️ Download `G-SKU-Studio_Portable_x64.zip` (v1.2.0)](https://github.com/T77GHOIB/gsku_studio/releases/tag/v1.2.0) · [Feature Showcase](#-feature-showcase) · [Epistemic Model](#-epistemic-architecture--boundaries) · [Offline Shadowrocket Engine](#-shadowrocket-offline-bundle--zero-github-wi-fi-sync) · [SHA-256 & VirusTotal](#-verify-binary-integrity)

</div>

---

## 🔥 Why G-SKU Studio?

Google One and Google Gemini subscription ecosystems operate across two strictly separated storefronts: **iOS StoreKit 2** (`g1.ios.*`, `com.google.gemini.*`, `com.google.one.*`, `com.google.GoogleMobile.*`) and **Android Google Play Billing Library** (`g1.*`, `com.google.one.*`). Each platform uses different identifier grammars, promotional phase rules, replacement policies, and diagnostic telemetry formats.

**G-SKU Studio** brings every diagnostic, simulation, and auditing workflow into a single **portable, offline-first Windows desktop application** — compiled natively with MSVC/Nuitka (`0 / 69` VirusTotal Clean on `v1.2.0`), with zero Python installation, zero external GitHub runtime dependencies, and zero cloud tracking:

- **100% Offline & Anti-Takedown Shadowrocket Generator:** Bundles hardened, POST-only CSRF-protected `g1-acq.js` (`g1-acq-local-v1.2`) and `g1-sku-report.js` (`v1.2.0-local`) directly inside G-SKU Studio — including `v9.7.0` adaptive dual-channel Turkey 30TB switching (`com.google.one.30tb.m` ↔ `com.google.GoogleMobile.30tb.m` via `GSA/` client detection) — so generated `.sgmodule` profiles operate completely offline (`script-path=g1-acq.js`) or over **Zero-GitHub LAN Wi-Fi Sync** without breaking if upstream repositories go offline.
- **Eliminate Codename Drift & Pulled SKU Traps:** Automatically catches 2026 naming shifts (`2tb.ai` → **5 TB** Google AI Pro, `helium` → **400 GB** AI Plus) and alerts on de-listed Turkey 30TB legacy identifiers (`g1.ios.30tb.m`, pulled `2026-12-01`) with 1-click preset updates.
- **Enforce Storefront Isolation:** Prevents mixing Android Play Billing identifiers into iOS Shadowrocket local payload rules (or vice versa), covering all 4 valid namespaces (`g1.*`, `com.google.one.*`, `com.google.gemini.*`, case-sensitive `com.google.GoogleMobile.*` up to `184` characters).
- **Recover Masked iOS Hits:** Detects `WEB_OVERWROTE_IOS_HIT` inside `g1-sku-report.json` when a later browser visit overwrites Shadowrocket's single-slot `test` summary, recovering real iOS WebView hits from `debugLogs`.
- **Sync Custom Shadowrocket Rules in 1 Click:** Exports a self-contained **6-file Offline Bundle** or serves live `.sgmodule` + `g1-acq.js` + `g1-sku-report.js` + `g1-rules-sync.js` via the on-demand **LAN Wi-Fi Sync Server**.
- **Catch Security & Compatibility Regressions Instantly:** Audits local `.js`, `.sgmodule`, `.py`, and `requirements.txt` files for `GET`-based CSRF mutations, floating branch pins, unavailable upstream URL dependencies (`EXT-DEP`), HTML `maxlength < 184` truncation (`MED-08`), untrusted Base64 DEX loaders, and Frida 17 ABI drift.

---

## ⬇️ Download & Installation

**System Requirements:** Windows 10 / Windows 11 (64-bit). No Python or external runtime required.

1. Download **`G-SKU-Studio_Portable_x64.zip`** from [**GitHub Releases → `v1.2.0`**](https://github.com/T77GHOIB/gsku_studio/releases/tag/v1.2.0).
2. Extract the archive (contains a single `G-SKU-Studio\` folder) and double-click **`G-SKU-Studio\G-SKU-Studio.exe`** to launch G-SKU Studio immediately.
3. Switch between **English (`EN`)** and **Bahasa Indonesia (`ID`)** anytime from the top bar, or toggle **Dark / Light / System** mode from the sidebar.

### 🔒 Verify Binary Integrity

| Release | File | Size | SHA-256 | VirusTotal |
| :--- | :--- | :--- | :--- | :--- |
| **`v1.2.0`** *(Latest)* | [`G-SKU-Studio_Portable_x64.zip`](https://github.com/T77GHOIB/gsku_studio/releases/download/v1.2.0/G-SKU-Studio_Portable_x64.zip) | `20,472,979` bytes (`19.52 MB`) | `B4FB527157C2FB051B43A48B1D48FB6E380864FD8893F758F278D63D72ADCE25` | — |
| **`v1.2.0`** *(Inner EXE)* | `G-SKU-Studio\G-SKU-Studio.exe` | `16,987,648` bytes (`16.20 MB`) | `B81CE43A2F08295E1D3EBB4FF5A6A01A3230CAD6487EB387B4931B7657398BA3` | [`0 / 69` Clean](https://www.virustotal.com/gui/file/b81ce43a2f08295e1d3ebb4ff5a6a01a3230cad6487eb387b4931b7657398ba3) |
| `v1.1.0` | [`G-SKU-Studio_Portable_x64.zip`](https://github.com/T77GHOIB/gsku_studio/releases/download/v1.1.0/G-SKU-Studio_Portable_x64.zip) | `20,465,007` bytes (`19.52 MB`) | `BEA6DC6FFE3C7FD9E53C836EE24EF45C696A93A89504F0CA2413DE330BD79DDC` | — |
| `v1.1.0` *(Inner EXE)* | `G-SKU-Studio\G-SKU-Studio.exe` | `16,971,776` bytes (`16.19 MB`) | `5B91F77BFD7D450E0FFB51A286B93C4DDBC548D633EA1C094B38B907FE56214E` | [`0 / 68` Clean](https://www.virustotal.com/gui/file/5b91f77bfd7d450e0ffb51a286b93c4ddbc548d633ea1c094b38b907fe56214e) |
| `v1.0.0` | [`G-SKU-Studio.exe`](https://github.com/T77GHOIB/gsku_studio/releases/download/v1.0.0/G-SKU-Studio.exe) | `18,974,079` bytes (`18.10 MB`) | `D1D1207AD041B6E6A051B2FCEFABD3891C4D38A24339F63FA79FD713F015922D` | — |

Verify locally with PowerShell:

```powershell
Get-FileHash .\G-SKU-Studio_Portable_x64.zip -Algorithm SHA256
Get-FileHash .\G-SKU-Studio\G-SKU-Studio.exe -Algorithm SHA256
```

> [!NOTE]
> `v1.2.0` uses a native MSVC **Nuitka `--standalone`** Portable ZIP distribution (`0 / 69` detections on VirusTotal) rather than a self-extracting `--onefile` wrapper. Always verify the SHA-256 hash above before running.

| VirusTotal Scan Proof (`v1.2.0` Standalone `G-SKU-Studio.exe` — `0 / 69` Clean) |
| :---: |
| ![VirusTotal 0/69 Clean Verification](./docs/screenshots/virustotal-windows-v1.2.0.png) |

---

## ✨ Key Capabilities at a Glance

| Module | What It Does | Highlights |
| :--- | :--- | :--- |
| **⚡ Auto Interactive Mode** | Step-by-step copilot across 5 end-to-end engineering missions | Smart Input Auto-Detector (paste any SKU, JSON log, `.sgmodule`, `.js`/`.py`, or ISO-8601 duration) + cross-tab Copilot Bar |
| **📚 Empirical SKU Catalog** | Search, filter, sort & export **218 sanitized SKUs** (`63 iOS` / `155 Play`) | Synchronized through `Dgkncn/g1-acq-plus v9.7.0` (`Verified 2026-12-02`), tracks `Active` / `Pulled` / `Reported Failing` status, filters `com.google.GoogleMobile.*`, CSV & JSON export |
| **🔀 Shadowrocket Simulator** | Deterministic offline rewrite engine + bundled `g1-acq-local-v1.2` JS | `exact` > longest `prefix` > single-pass, adaptive `GSA/` dual-channel switching (`30tb`), `WIZ_global_data` escaped JSON, `/plans` vs `batchexecute`, **Local Offline & LAN Sync** |
| **🧬 SKU Grammar & Taxonomy** | Strict regex, length boundary & 2026 codename drift analyzer | Covers 4 namespaces (`g1.*`, `one.*`, `gemini.*`, `GoogleMobile.*`), enforces 160-char suffix & **184-char** form limits, decodes Play ISO-8601 periods (`P13W1D`, `P26W2D`) |
| **💳 Play Billing Lifecycle** | Subscription replacement & proration calculator (`PBL 5.2.1` → `8.1+`) | All 6 official Google Play `ReplacementMode` behaviors + live Java/Kotlin `SubscriptionProductReplacementParams` code generator |
| **🔬 Epistemic Diagnostics** | 3-Layer Truth Verifier + `g1-sku-report.json` parser & PII sanitizer | Recovers `WEB_OVERWROTE_IOS_HIT` from `debugLogs`, auto-redacts `offerToken`, `purchaseToken`, cookies, emails, and raw `snippet` fields |
| **🛡️ Security & Invariants** | Static auditor for `.js`, `.sgmodule`, `.py`, and `requirements.txt` | Flags `GET` CSRF (`CRIT-01`), floating branch pins, HTML `maxlength < 184` (`MED-08`), opaque Base64 DEX loaders, and Frida 17 pin mismatches |
| **🌐 Bilingual & HiDPI UI** | Instant `EN` ↔ `ID` language switch + Dark/Light/System themes | Responsive HiDPI layout across all 8 views + built-in interactive Guide & Environment Checker |

---

## 📸 Feature Showcase

### 1. Auto Interactive Mode — Paste Anything, Launch the Right Mission
Drop a raw SKU string, a `g1-sku-report.json` export, an ISO-8601 billing duration (`P26W2D`), or a `.sgmodule`/`.js` file into the **Smart Input Auto-Detector**. G-SKU Studio detects the artifact type, selects the right mission, pre-fills every input, and runs live validation gates with 1-click fixes.

![Auto Interactive Mode](./docs/screenshots/01-auto-interactive-mode.png)

---

### 2. Empirical SKU Catalog Digest — 218 Cross-Repository Verified SKUs
Filter across **Platform** (`iOS StoreKit 2` vs `Android Play Billing`), **Validity** (`1M`, `3M`, `6M`, `1Y`, `15–18M`, `Multi-Phase`), **Promotional Tier** (`75%–99% Off`, `$0 Introductory`), **Namespace** (including `com.google.GoogleMobile.*`), **Status** (tracking `Active`, `Pulled / Incomplete` `g1.ios.30tb.m`, and `Reported Failing` alerts), and **Source Repository**. Sort directly by **Discount (High → Low)** or **Price (Low → High)** and jump straight into Grammar Analysis, the Shadowrocket Simulator, or Auto Deep-Check.

![Empirical SKU Catalog Digest](./docs/screenshots/02-empirical-sku-catalog.png)

---

### 3. iOS Shadowrocket Engine, Resolution Simulator & Offline Anti-Takedown Bundle
Test **17 built-in presets** (including `tr-ultra-legacy` default, `tr-ultra-gmobile`, `tr-ultra-dual`, and 4×10 probe batches) or import account-exact iOS SKUs from `g1-sku-report.json` (automatically excluding non-iOS/web identifiers and discarding raw snippets). Simulate adaptive `Google One App` vs `Google App (GSA / GoogleMobile)` rewriting over escaped `WIZ_global_data` payloads against `/plans` and `batchexecute` passthrough rules, then export your custom rules as a **Local Offline 6-File Bundle** (`g1-acq.js`, `g1-sku-report.js`, `g1-rules-sync.js`, `.sgmodule`, `mappings.json`, `README-OFFLINE-IOS.txt`) or serve everything over the **Zero-GitHub LAN Wi-Fi Sync Server**.

![Shadowrocket Simulator and Auto-Sync](./docs/screenshots/03-shadowrocket-simulator.png)

---

### 4. SKU Grammar, Taxonomy & Boundary Analyzer
Deconstruct any `g1.*`, `com.google.one.*`, `com.google.gemini.*`, or case-sensitive `com.google.GoogleMobile.*` identifier down to its namespace, platform qualifier, actual 2026 entitled storage tier (`2tb.ai` → 5 TB, `helium` → 400 GB, `ai.pro` → 30 TB), billing cadence, promotional discount math, character bounds (`<= 184`), and ISO-8601 Play Billing durations.

![SKU Grammar and Taxonomy Analyzer](./docs/screenshots/04-sku-grammar-taxonomy.png)

---

### 5. Android Play Billing Lifecycle & Replacement Mode Calculator
Model subscription transitions across all 6 official Google Play Billing replacement modes (`TIME_PRORATION`, `CHARGE_PRORATED_PRICE`, `WITHOUT_PRORATION`, `DEFERRED`, `CHARGE_FULL_PRICE`, and `KEEP_EXISTING` for PBL 8.1+). Inspect immediate charges, carried-over credits, projected next billing dates, and side-by-side **Modern PBL 8.1+ vs Legacy PBL 5.2.1** API models.

![Play Billing Lifecycle Calculator](./docs/screenshots/05-play-billing-lifecycle.png)

---

### 6. Epistemic Diagnostics, Log Triage & One-Click Token Redaction
Evaluate local proxy telemetry, native store checkout sheets, and final account storage entitlements independently. Parse `g1-sku-report.json` exports, recover iOS WebView hits recorded in `debugLogs`, and redact sensitive tokens (`offerToken`, `purchaseToken`, emails, cookies, raw snippets) in one click before sharing diagnostic files.

![Epistemic Diagnostics and Log Triage](./docs/screenshots/06-epistemic-diagnostics.png)

---

### 7. Security, Compliance & Invariant Auditor
Paste or load local `.js`, `.sgmodule`, `.py`, or `requirements.txt` files to run automated security and invariant checks — flagging `GET`-based CSRF mutations, floating branch pins, HTML form truncation defects, opaque Base64-embedded DEX/APK artifacts, world-readable database staging, and Frida 17 compatibility issues.

![Security and Invariant Auditor](./docs/screenshots/07-security-invariants-auditor.png)

---

## 📲 Shadowrocket Offline Bundle & Zero-GitHub Wi-Fi Sync

Because Shadowrocket modules execute local `.js` scripts and read active mapping rules from `$persistentStore` (`g1.sku.mappings.v1`), **G-SKU Studio v1.2.0** (`APP_VERSION = 1.2.0.0`) bundles hardened local copies of `g1-acq.js` (`g1-acq-local-v1.2`) and `g1-sku-report.js` (`v1.2.0-local`) directly inside the application — featuring `defaults-v9.7-tr30tb`, `detectIosAppClient()` adaptive switching, `POST`-only CSRF checks, `maxlength=184`, and zero raw body snippet capture — so your iOS workflow stays **100% immune to upstream GitHub takedowns**:

1. **Same-Wi-Fi Zero-GitHub Sync (`Start Wi-Fi Sync`):**
   - Click **Start Wi-Fi Sync** inside the **Shadowrocket Simulator** tab to launch an ephemeral, read-only local HTTP server on your LAN serving your live `.sgmodule`, `g1-acq.js`, `g1-sku-report.js`, `g1-rules-sync.js`, and `g1.sku.mappings.v1.json` (`schemaVersion: 1`) with **zero external GitHub URLs**.
   - Copy the generated Module URL into Shadowrocket → *Modules* → *Install from URL* (Shadowrocket caches all scripts locally from your PC).
   - Visit `https://one.google.com/g1-sku-sync` on iOS (or reconnect VPN): `g1-rules-sync.js` imports your custom rules into `$persistentStore['g1.sku.mappings.v1']` and automatically redirects `302` to `/g1-sku-report`.
2. **Offline 6-File Bundle (`Export Offline Bundle (6 Files)...`):**
   - Exports `g1-acq-custom.sgmodule`, `g1-acq.js`, `g1-sku-report.js`, `g1-rules-sync.js`, `g1.sku.mappings.v1.json`, and `README-OFFLINE-IOS.txt` together for direct offline placement into `Files → iCloud Drive / On My iPhone → Shadowrocket`.
   - Optional custom remote base URLs and legacy pins remain selectable in the **Script Source** dropdown if you self-host scripts elsewhere.

---

## 🧠 Epistemic Architecture & Boundaries

```mermaid
flowchart LR
    L1["Layer 1: Local HTTP Signal\n(Rewrite hitCount > 0)"]
    L2["Layer 2: Store Checkout Sheet\n(StoreKit 2 / Play Billing UI)"]
    L3["Layer 3: Account Entitlement\n(Google One Quota Updated)"]
    L1 -. "Does NOT prove" .-> L2
    L2 -. "Does NOT prove" .-> L3
```

1. **Local HTTP Substitution ≠ StoreKit Acceptance:** A Shadowrocket rewrite hit (`hitCount > 0`) proves only that local text substitution occurred in an HTTP response from `one.google.com`. It never proves Apple StoreKit recognizes the product ID, offers a discount, or authorizes a transaction.
2. **Catalog Presence ≠ Account Eligibility:** A SKU marked `Active` or `Catalog Verified` in the empirical catalog reflects historical observation (`Verified 2026-12-02`) and never guarantees live availability for a given storefront, region, or Google account.
3. **Strict Storefront Isolation:** iOS StoreKit 2 identifiers (`g1.ios.*`, `com.google.gemini.*`, `com.google.GoogleMobile.*`) and Android Play Billing identifiers (`g1.*`, `com.google.one.*`) are validated independently and never cross-mapped.

---

## 🛡️ Safety, Privacy & Distribution Notice

- **Analytical & Defensive Research Only:** G-SKU Studio is strictly an offline analysis, simulation, diagnostic triage, and security-auditing workbench. It does **not** perform automated checkout actions, credential handling, account farming, or unauthorized network actions against third-party services.
- **Zero Secrets Policy:** Never share Google credentials, session cookies, live `offerToken`s, or `purchaseToken`s. Always run **Sanitize Tokens** before exporting diagnostic JSON reports.
- **Binary-Only Distribution:** This repository hosts official compiled Windows releases, documentation, and sanitized showcase screenshots.

---

## 📄 License

See [`LICENSE`](./LICENSE) for distribution terms.
