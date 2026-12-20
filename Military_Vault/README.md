# C.III.N.H.C2 — Military Vault Edition (AES-256-GCM Authenticated Black Box)

* **Author & Architect:** Fejes Istvan (Morphsec88)
* **Target Binary:** `C3_Military_Vault.exe`
* **Binary SHA-256:** `076c3363f942581c06a6457015f97f8dc794f1748cbbb953b4f2d4db7da040ce`
* **Timestamp:** 2026-12-20 (CET)

---

## Architecture & Security Design Concept

**C.III.N.H.C2 Military Vault** is the enterprise- and military-grade, layer-aware evolution of the split-channel visual pyramid architecture, engineered for authenticated dual-channel encapsulation of sensitive and high-entropy payloads (such as `.mp4` video streams, archives, and confidential binaries):

* **NIST / FIPS Standard AES-256-GCM (AEAD) + Dual-Seal Authentication:**
  * Derives independent 256-bit Encryption and Authentication keys via **OWASP-compliant `PBKDF2-HMAC-SHA256` (600,000 iterations + 128-bit random salt)**.
  * Encrypts the payload using hardware-accelerated **`AES-256-GCM`** (96-bit random nonce + 128-bit authentication tag) with the original file extension cryptographically bound as Associated Data (`AAD`).
  * Applies a passphrase-dependent visual color-zone shift (`Z_M5`) and seals the entire split-channel package with an outer **`HMAC-SHA256`** signature.
* **Layer-Aware Stream Processing:** Every pyramid tier dynamically adapts to encrypted/high-entropy streams, eliminating data inflation on pre-compressed files while preserving 100% bit-exact reversibility.
* **Dual-Channel Physical Separation:** Splits the sealed payload into two interdependent artifacts:
  * `kimenet/military_peak.png` — Compact visual peak key (~1–175 KB).
  * `adatbank/military_vault.c3key` — Encrypted and authenticated pyramid container.
* **Zero-Trust Tamper Protection:** Any wrong passphrase, extension mismatch, or single-bit modification in either artifact immediately aborts reconstruction prior to decoding.

---

## Black Box Verification Instructions

1. **Input Preparation:** Place a single target file (e.g., `.mp4`, `.zip`, `.pdf`, `.wav`, or binary) inside the `bemenet/` directory.
2. **Execution:** Launch `C3_Military_Vault.exe`.
3. **Sealing (`Mode 1`):**
   * Select **`[1] LEZARAS`** and enter a secret access passphrase (mandatory in Military Vault mode).
   * Record the displayed SHA-256 checksum of the original input file.
   * The engine generates `kimenet/military_peak.png` and `adatbank/military_vault.c3key`.
4. **Unlocking & Verification (`Mode 2`):**
   * Ensure both `kimenet/military_peak.png` and `adatbank/military_vault.c3key` are present in their respective directories.
   * Run `C3_Military_Vault.exe` again and select **`[2] KINYITAS`**.
   * Enter the exact passphrase used during sealing.
   * Verify that `kimenet/military_vissza.<ext>` matches the original file size and SHA-256 checksum with 100% bit-exact accuracy.

---

## Directory Layout

* `bemenet/` — Input directory for the source file (single file per run).
* `kimenet/` — Output directory for the visual peak key (`military_peak.png`) and restored files (`military_vissza.<ext>`).
* `adatbank/` — Encrypted vault container directory (`military_vault.c3key`).

---

## Operational & Distribution Notice

* **Raw File Transmission Only:** Always transmit `military_peak.png` as an uncompressed file/document. Re-compressing the image via chat photo compression alters pixel color coordinates and triggers an `HMAC-SHA256` / `AES-GCM` verification failure.
* **Closed Evaluation Binary:** Core engine internals are compiled into a standalone native binary (`C3_Military_Vault.exe`) for closed Black Box evaluation.
* **Open-Source Transition Rights:** Please note that the author (**Fejes Istvan / Morphsec88**) reserves the full right and sole discretion to transition this system and its architecture into an open, public repository at any time.
