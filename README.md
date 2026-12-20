# C.III.N.H.C2 — Black Box Testing Suite

- **Author & Architect:** Fejes Istvan (Morphsec88)
- **Target Binary:** `C3NHC2_BlackBox.exe`
- **Binary SHA-256:** `3a0824be27ecb35dd49188ab1744e7cb384d155955bbd8631dce569155b57b84`
- **Timestamp:** 2026-12-20 (CET)

---

## Architecture & Key Design Concept

**C.III.N.H.C2** is designed around a split-channel visual reconstruction model:

- **Pre-Installed Rule Bank Delivery:** When the auxiliary rule system (`adatbank/pyramid_rules.c3key`) is pre-installed or synchronized on the receiver side, the original file can be reconstructed with **100% bit-exact SHA-256 accuracy** by transmitting only the tiny visual peak payload (`kimenet/pyramid_peak.png`).
- **Standalone Hybrid Mode:** Alternatively, both the visual payload and the rule set can be encapsulated into a single self-contained image (`kimenet/hybrid_single.png`).

---

## Output Size & Entropy Behavior

During Black Box evaluation, output container sizes naturally vary depending on the information entropy of the source file and the selected operating mode:

- **Split-Channel Delivery (Mode 2):** When the rule bank is pre-installed on the receiver side, the transmitted visual peak (`pyramid_peak.png`) remains extremely compact (typically a few kilobytes), regardless of the original file's compression state.
- **Uncompressed / Low-Entropy Inputs (Mode 1):** Raw or structured files (e.g., `.bmp`, `.wav`, `.txt`, raw binaries) contain structural redundancy, allowing the standalone hybrid container (`hybrid_single.png`) to achieve significant size reduction.
- **Pre-Compressed / High-Entropy Inputs (Mode 1):** Files that are already heavily compressed (e.g., `.mp4`, `.zip`, `.png`) exhibit near-random byte distribution. Preserving 100% deterministic reversibility across all layers requires storing full structural reconstruction metadata, which may result in a standalone output container larger than the original input.

---

## Black Box Verification Instructions

1. **Input Preparation:** Place a single test file (e.g., `.mp4`, `.avi`, `.png`, `.wav`, `.zip`, or binary) inside the `bemenet/` directory.
2. **Execution:** Launch `C3NHC2_BlackBox.exe`.
3. **Encoding (Modes 1–2):**
   - Select `[1]` for single-file output (`kimenet/hybrid_single.png`) or `[2]` for split-channel output (`kimenet/pyramid_peak.png` and `adatbank/pyramid_rules.c3key`).
   - Optionally enter a secret access key when prompted, or leave blank.
   - Record the displayed **SHA-256** checksum of the original input file.
4. **Reconstruction & Verification (Modes 3–4):**
   - Run `C3NHC2_BlackBox.exe` again and select `[3]` or `[4]` corresponding to the chosen encoding mode.
   - Enter the same access key used during encoding.
   - Verify that `kimenet/rekonstrualt_fajl.<ext>` matches the original file size and **SHA-256** checksum with 100% bit-exact accuracy.

---

## Directory Layout

- `bemenet/` — Input directory for the test file.
- `kimenet/` — Output directory for generated artifacts and reconstructed files.
- `adatbank/` — Auxiliary rule bank directory (`pyramid_rules.c3key`) used in Mode 2 / Mode 4.

---

## Distribution & Public Release Notice

Core engine internals are compiled into a standalone native binary (`C3NHC2_BlackBox.exe`) for closed Black Box evaluation.

**Please note:** The author reserves the full right and sole discretion to transition this system and its architecture into an open, public repository at any time.
