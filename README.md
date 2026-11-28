<div align="center">

# ⚡ G-SKU Studio

### **Decode Every Google One & Gemini Subscription SKU — Simulate, Audit & Verify Across iOS StoreKit 2 and Android Play Billing in One Offline Windows Workbench.**

[![Download v1.0.1](https://img.shields.io/badge/Download-v1.0.1_(.exe)-1f6feb?style=for-the-badge&logo=windows)](https://github.com/muhammadalwansyah/gsku_studio/releases/tag/v1.0.1)
[![Platform](https://img.shields.io/badge/Platform-Windows_10%2F11_x64-0078D6?style=for-the-badge&logo=windows)](#download--installation)
[![Zero Install](https://img.shields.io/badge/Runtime-Standalone_Zero_Dependencies-2ea44f?style=for-the-badge)](#download--installation)
[![Catalog](https://img.shields.io/badge/Catalog-208_Verified_SKUs-8957e5?style=for-the-badge)](#2-empirical-sku-catalog-digest--208-cross-repository-verified-skus)
[![Bilingual](https://img.shields.io/badge/UI-English_%2F_Bahasa_Indonesia-f97316?style=for-the-badge)](#-key-capabilities-at-a-glance)

**Standalone Windows `.exe` · Zero Cloud Telemetry · Zero Raw Token Leaks · 100% Bilingual (`EN` / `ID`) · Strictly Analytical & Defensive**

[⬇️ Download `G-SKU-Studio.exe` (v1.0.1)](https://github.com/muhammadalwansyah/gsku_studio/releases/tag/v1.0.1) · [Feature Showcase](#-feature-showcase) · [Epistemic Model](#-epistemic-architecture--boundaries) · [Shadowrocket Wi-Fi Auto-Sync](#-shadowrocket-custom-rules-auto-sync) · [SHA-256 Checksum](#-verify-binary-integrity)

</div>

---

## 🔥 Why G-SKU Studio?

Google One and Google Gemini subscription ecosystems operate across two strictly separated storefronts: **iOS StoreKit 2** (`g1.ios.*`, `com.google.gemini.*`) and **Android Google Play Billing Library** (`g1.*`, `com.google.one.*`). Each platform uses different identifier grammars, promotional phase rules, replacement policies, and diagnostic telemetry formats.

**G-SKU Studio** brings every diagnostic, simulation, and auditing workflow into a single **portable, offline-first Windows desktop executable** — no Python installation, no terminal setup, and zero cloud tracking:

- **Eliminate Codename Drift Traps:** Automatically catches 2026 naming shifts (`2tb.ai` → **5 TB** Google AI Pro, `helium` → **400 GB** AI Plus) instead of misreading raw product strings.
- **Enforce Storefront Isolation:** Prevents mixing Android Play Billing identifiers into iOS Shadowrocket local payload rules (or vice versa).
- **Recover Masked iOS Hits:** Detects `WEB_OVERWROTE_IOS_HIT` inside `g1-sku-report.json` when a later browser visit overwrites Shadowrocket's single-slot `test` summary, recovering real iOS WebView hits from `debugLogs`.
- **Sync Custom Shadowrocket Rules in 1 Click:** Generates dynamic `.sgmodule` manifests, transparent `g1-rules-sync.js` `$persistentStore` sync hooks, 3-file Sync Bundles, and an on-demand **LAN Wi-Fi Sync Server**.
- **Catch Security & Compatibility Regressions Instantly:** Audits local `.js`, `.sgmodule`, `.py`, and `requirements.txt` files for `GET`-based CSRF mutations, floating branch pins, HTML `maxlength=175` truncation (breaking valid 178-char `com.google.gemini.*` SKUs), untrusted Base64 DEX loaders, and Frida 17 ABI drift.

---

## ⬇️ Download & Installation

**System Requirements:** Windows 10 / Windows 11 (64-bit). No Python or external runtime required.

1. Download **`G-SKU-Studio.exe`** from [**GitHub Releases → `v1.0.1`**](https://github.com/muhammadalwansyah/gsku_studio/releases/tag/v1.0.1).
2. Double-click **`G-SKU-Studio.exe`** to launch G-SKU Studio immediately.
3. Switch between **English (`EN`)** and **Bahasa Indonesia (`ID`)** anytime from the top bar, or toggle **Dark / Light / System** mode from the sidebar.

### 🔒 Verify Binary Integrity

| Release | File | Size | SHA-256 |
| :--- | :--- | :--- | :--- |
| **`v1.0.1`** *(Latest)* | [`G-SKU-Studio.exe`](https://github.com/muhammadalwansyah/gsku_studio/releases/download/v1.0.1/G-SKU-Studio.exe) | `18.10 MB` (`18,974,629` bytes) | `A540B5EDB63986E580C421C77BFA093CD0AEFBD4B70DEC2727F92D6C6761BB36` |
| `v1.0.0` | [`G-SKU-Studio.exe`](https://github.com/muhammadalwansyah/gsku_studio/releases/download/v1.0.0/G-SKU-Studio.exe) | `18.10 MB` (`18,974,079` bytes) | `D1D1207AD041B6E6A051B2FCEFABD3891C4D38A24339F63FA79FD713F015922D` |

Verify locally with PowerShell:

```powershell
Get-FileHash .\G-SKU-Studio.exe -Algorithm SHA256
```

> [!NOTE]
> Because `G-SKU-Studio.exe` is an unsigned standalone Windows binary, Windows Defender SmartScreen may display an initial warning on first launch. Always verify the SHA-256 hash above before running.

---

## ✨ Key Capabilities at a Glance

| Module | What It Does | Highlights |
| :--- | :--- | :--- |
| **⚡ Auto Interactive Mode** | Step-by-step copilot across 5 end-to-end engineering missions | Smart Input Auto-Detector (paste any SKU, JSON log, `.sgmodule`, `.js`/`.py`, or ISO-8601 duration) + cross-tab Copilot Bar |
| **📚 Empirical SKU Catalog** | Search, filter, sort & export **208 sanitized SKUs** (`53 iOS` / `155 Play`) | Synchronized across 4 upstream/atlas sources (`Verified 2026-11-28`), tracks `Reported Failing` status, sort by **Highest Discount** or **Lowest/Highest Price**, CSV & JSON export |
| **🔀 Shadowrocket Simulator** | Deterministic offline rewrite engine mirroring `g1-acq.js` precedence | `exact` > longest `prefix` > single-pass non-cascading, `WIZ_global_data` escaped JSON, `/plans` vs `batchexecute`, **1-Click Wi-Fi Sync & `g1-rules-sync.js`** |
| **🧬 SKU Grammar & Taxonomy** | Strict regex, length boundary & 2026 codename drift analyzer | Enforces 160-char suffix & 178-char form limits, detects inverted `_ip_*` / `_eft` promo phases, decodes Play ISO-8601 periods (`P13W1D`, `P26W2D`) |
| **💳 Play Billing Lifecycle** | Subscription replacement & proration calculator (`PBL 5.2.1` → `8.1+`) | All 6 official Google Play `ReplacementMode` behaviors + live Java/Kotlin `SubscriptionProductReplacementParams` code generator |
| **🔬 Epistemic Diagnostics** | 3-Layer Truth Verifier + `g1-sku-report.json` parser & PII sanitizer | Recovers `WEB_OVERWROTE_IOS_HIT` from `debugLogs`, auto-redacts `offerToken`, `purchaseToken`, cookies, emails, and raw `snippet` fields |
| **🛡️ Security & Invariants** | Static auditor for `.js`, `.sgmodule`, `.py`, and `requirements.txt` | Flags `GET` CSRF (`CRIT-01`), floating branch pins, HTML `maxlength=175` (`MED-08`), opaque Base64 DEX loaders, and Frida 17 pin mismatches |
| **🌐 Bilingual & HiDPI UI** | Instant `EN` ↔ `ID` language switch + Dark/Light/System themes | Responsive HiDPI layout across all 8 views + built-in interactive Guide & Environment Checker |

---

## 📸 Feature Showcase

### 1. Auto Interactive Mode — Paste Anything, Launch the Right Mission
Drop a raw SKU string, a `g1-sku-report.json` export, an ISO-8601 billing duration (`P26W2D`), or a `.sgmodule`/`.js` file into the **Smart Input Auto-Detector**. G-SKU Studio detects the artifact type, selects the right mission, pre-fills every input, and runs live validation gates with 1-click fixes.

![Auto Interactive Mode](./docs/screenshots/01-auto-interactive-mode.png)

---

### 2. Empirical SKU Catalog Digest — 208 Cross-Repository Verified SKUs
Filter across **Platform** (`iOS StoreKit 2` vs `Android Play Billing`), **Validity** (`1M`, `3M`, `6M`, `1Y`, `15–18M`, `Multi-Phase`), **Promotional Tier** (`75%–99% Off`, `$0 Introductory`), **Namespace**, **Status** (including live **`Reported Failing`** alerts), and **Source Repository**. Sort directly by **Discount (High → Low)** or **Price (Low → High)** and jump straight into Grammar Analysis, the Shadowrocket Simulator, or Auto Deep-Check.

![Empirical SKU Catalog Digest](./docs/screenshots/02-empirical-sku-catalog.png)

---

### 3. iOS Shadowrocket Engine, Resolution Simulator & Custom Rules Auto-Sync
Test **15 built-in presets** or import account-exact iOS SKUs from `g1-sku-report.json` (automatically excluding non-iOS/web identifiers and discarding raw snippets). Simulate escaped `WIZ_global_data` payloads against `/plans` and `batchexecute` passthrough rules, then export your custom rules dynamically via **immutable tag pins (`@v7.13.0`)**, **`g1-rules-sync.js`**, **3-File Sync Bundle**, or the built-in **on-demand LAN Wi-Fi Sync Server**.

![Shadowrocket Simulator and Auto-Sync](./docs/screenshots/03-shadowrocket-simulator.png)

---

### 4. SKU Grammar, Taxonomy & Boundary Analyzer
Deconstruct any `g1.*`, `com.google.one.*`, or `com.google.gemini.*` identifier down to its namespace, platform qualifier, actual 2026 entitled storage tier (`2tb.ai` → 5 TB, `helium` → 400 GB), billing cadence, promotional discount math, character bounds (`<= 178`), and ISO-8601 Play Billing durations.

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

## 📲 Shadowrocket Custom Rules Auto-Sync

Because upstream `g1-acq.js` loads active mapping rules from Shadowrocket's `$persistentStore` key `g1.sku.mappings.v1` rather than `.sgmodule` arguments, G-SKU Studio ships two transparent methods to push your custom rules directly into Shadowrocket on iOS:

1. **Same-Wi-Fi 1-Click Sync (`Start Wi-Fi Sync`):**
   - Click **Start Wi-Fi Sync** inside the **Shadowrocket Simulator** tab to launch an ephemeral, read-only local HTTP server on your LAN serving your live `.sgmodule`, `g1-rules-sync.js`, and `mappings.json` (`schemaVersion: 1`).
   - Copy the generated Module URL into Shadowrocket → *Modules* → *Install from URL*.
   - Visit `https://one.google.com/g1-sku-sync` on iOS (or reconnect VPN): the embedded `g1-rules-sync.js` hook imports your exact custom rules into `$persistentStore['g1.sku.mappings.v1']` and automatically redirects `302` to `/g1-sku-report` with all custom rules loaded.
2. **Offline 3-File Sync Bundle (`Export Sync Bundle...`):**
   - Exports `g1-acq-custom.sgmodule`, `g1-rules-sync.js`, and `g1-mappings.v1.json` together so you can inspect every line and transfer them via `iCloud Drive → Shadowrocket/Scripts`.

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
2. **Catalog Presence ≠ Account Eligibility:** A SKU marked `Active` or `Catalog Verified` in the empirical catalog reflects historical observation (`Verified 2026-11-28`) and never guarantees live availability for a given storefront, region, or Google account.
3. **Strict Storefront Isolation:** iOS StoreKit 2 identifiers (`g1.ios.*`, `com.google.gemini.*`) and Android Play Billing identifiers (`g1.*`, `com.google.one.*`) are validated independently and never cross-mapped.

---

## 🛡️ Safety, Privacy & Distribution Notice

- **Analytical & Defensive Research Only:** G-SKU Studio is strictly an offline analysis, simulation, diagnostic triage, and security-auditing workbench. It does **not** perform automated checkout actions, credential handling, account farming, or unauthorized network actions against third-party services.
- **Zero Secrets Policy:** Never share Google credentials, session cookies, live `offerToken`s, or `purchaseToken`s. Always run **Sanitize Tokens** before exporting diagnostic JSON reports.
- **Binary-Only Distribution:** This repository hosts official compiled Windows releases, documentation, and sanitized showcase screenshots.

---

## 📄 License

See [`LICENSE`](./LICENSE) for distribution terms.
