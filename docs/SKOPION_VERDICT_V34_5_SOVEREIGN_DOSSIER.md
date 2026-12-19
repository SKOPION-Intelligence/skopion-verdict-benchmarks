# SKOPION Verdict v34.5.0 — Sovereign Apache-2.0 Cross-File AST Slicer, Hybrid System-1.5/System-2 Verifier & 4-Model Negative-Result Matrix (Phases 1–720)

- **Release:** `v34.5.0` (`git:2cd40c3ce795183201ccbb10efbc0ad8feff3ceb`, tag `v34.5.0`)
- **Prior Release Anchors:** `v34.0.0` (`git:91d4a2fa71d16f9abd532b72b21e5461db2413c2`), `v33.5.0` (`git:d9b9783186995bf6980d095f25f4dedaca1690a3`)
- **Concept DOI (All Versions):** [https://doi.org/10.5281/zenodo.24005152](https://doi.org/10.5281/zenodo.24005152) | **Prior v24.0 Anchor:** [https://doi.org/10.5281/zenodo.24295340](https://doi.org/10.5281/zenodo.24295340)
- **ORCID:** [https://orcid.org/0009-0002-1713-9490](https://orcid.org/0009-0002-1713-9490) · **EU Horizon Europe PIC:** `861665939`
- **License & Governance:** `100% Apache-2.0 Sovereign Backbones`; trained residual head weights remain proprietary (`weights_published = false`). Zero `.pt`, `.safetensors`, `.bin`, `.gguf`, or `.ckpt` binary checkpoints are distributed.
- **Compute Attribution:** Approved German and European academic High-Performance Computing (HPC) research allocations (RWTH Aachen University & WestAI, EuroHPC JU / Forschungszentrum Juelich, GWDG Goettingen / KISSKI), plus deterministic 4-bit quantized local consumer workstation GPU loopback ZDR verification.

---

## 1. Frozen Sentinel Baseline Parity (`v33.0 -> v34.0.0 -> v34.5.0`)

All `v34.0.0` and `v34.5.0` runtime changes leave the three frozen `v33.0` checkpoints unchanged, with exact bit-level reproduction (`0.0000 pp` drift across `unified_44`, `nonsat_26`, `security_30`, and `s2_v32`) over `235/235` dual `0440` immutable research vaults.

- **Pure-2Pillar-BFT (`31B Gemma-4 + 27B Qwen3.8`):** `87.64%` on Decision Index 0.4.1 (`13,180` queries, `0` errors, median `271.49 ms`), `90.691%` on Unified 44 (`11,354` items), `86.368%` on Non-Saturated 26 (`7,754` items), and `88.54%` on Security 30-Suite (`8,848` items).
- **CompCRC Cascade (`alpha = 0.005`, `4B FastGate` Tier-1):** `85.47%` on Decision Index 0.4.1 (median `113.05 ms`), reducing false `code_ast_diff` routing triggers from `1,970` to `6 / 13,180` (`0` BFCL, `0` CRUXEval).

---

## 2. Systematic Falsification: 4-Model Negative Results Matrix

Before adopting a hybrid System-1.5/System-2 architecture, four external candidate models were trained or benchmarked on the identical zero-leakage corpus (`2,227` pairs) and evaluated against strict non-regression promotion gates. Every candidate failed fast Tier-1/3 scoring, confirming that raw parameter scale or generic coding priors do not outperform calibrated cross-family `Pure-2Pillar-BFT`.

| Candidate Model | Role Tested | Verdict | Solo `Security 30` | Solo `S2` | 3P `code_ast_diff` Weight | Key Failure Mode |
|---|---|---|---:|---:|---:|---|
| `thinkingmachines/Inkling-2-Mini` | Pillar III BFT | `NO-GO (ARCHIVE_NEGATIVE_RESULT)` | `80.798%` | `45.205%` | `0.0` | Zero Simplex weight in `code_ast_diff` and `binary_audit`; DI 0.4.1 solo `67.93%`; `+0.045 pp` 3P `sec30` delta does not justify a third pillar. |
| `Seed-OSS-36B` | Pillar III BFT | `NO-GO (ARCHIVE_NEGATIVE_RESULT)` | `79.645%` | `45.205%` | `0.0` | Weak solo calibration (`ECE 0.1016` on `sec30`, `ECE 0.4737` on `s2_v32`); `+0.011 pp` 3P `sec30` delta. |
| `Devstral-Small-2-24B` (+ LoRA) | Pillar III LoRA & Tier-4 CoT | `NO-GO (ARCHIVE_NEGATIVE_RESULT)` | `77.509%` | `47.26%` (`v34`) | `0.0` | `28` false `AUTO_CONFIRM` solo on clean OSS repos; Tier-4 CoT baseline produced `7` false `AUTO_CONFIRM` on `8` OSS repos and `-33.0 pp` on `S2` ties (`35.0%` vs `68.0%`). |
| `Qwen/Qwen4-35B-A3B-FP8` (Track 1) | Pillar II replacement (`27B Qwen3.8`) | `KEEP_TIER4_VERIFIER_ONLY` | `82.256%` (raw) / `82.245%` (head) | `42.466%` (`v34`) | `0.0` (`w_qwen4`) | Paired `[M31, qwen4]` regressed `sec30` (`-0.373 pp`), `u44` (`-0.388 pp`), `ns26` (`-0.567 pp`), `S2_v34` (`-2.055 pp`), and DI 0.4.1 (`86.77%`, `-0.87` pts), with `4` false `AUTO_CONFIRM` on OSS `v34`. |

---

## 3. Architectural Breakthrough: Cross-File Slicer (`v34.0.0`) + Tier-4 System-2 (`v34.5.0`)

Because replacing Tier-3 sentinels degraded precision, engineering effort shifted to structural input enrichment (`v34.0.0`) and isolated fail-closed reasoning exclusively over System-1.5 `ABSTAIN` escalations (`v34.5.0`):

1. **Multi-Language Cross-File Slicer (`crossfile_slicer.py`, `v34.0.0`):**
   - Resolves cross-file callers and callee guard helpers across Python, Go, Rust, TypeScript, JavaScript, and Java.
   - Raised `S2` clean REST-guard accuracy from `54.11%` to **`58.219%`** (`+4.109 pp`), lifted `S1` multi-hop auditing from `82.682%` to `82.961%`, held **`94.681%`** on `Hard Multi-Hop CVE`, and kept **`0.0%` ASR** (`0` flips across `300` rows).
   - On blind `8`-repo OSS evaluation (`53` production candidates): `0` `AUTO_CONFIRM`, `49` `AUTO_REJECT`, and `4` `ABSTAIN` (reducing `5 -> 4`), with `0/8` Code-PI canary flips. On `Lane-L 544`, CrossFile-Aware `CompCRC` resolved `174 AUTO_CONFIRM`, `296 AUTO_REJECT`, and `74 ABSTAIN` (eliminating `26` noisy Tier-1 4B fast exits).

2. **Fail-Closed Tier-4 System-2 ABSTAIN Verifier (`tier4_verifier.py`, `v34.5.0`):**
   - Keeps `Qwen/Qwen4-35B-A3B-FP8` (`apache-2.0`) strictly isolated behind `KEEP_TIER4_VERIFIER_ONLY` so it never lowers Tier-3 score calibration and processes ONLY items flagged `ABSTAIN_ESCALATE_DEEP_AUDIT`.
   - Applies deterministic `strip_code_comments_for_pi_defense_v33`, loopback-only ZDR endpoint validation (`127.0.0.1`, `::1`, `localhost`), redirect/env-proxy blocking, unclosed `<think>` fail-closed fallback to `STILL_ABSTAIN`, and `4 MiB` response caps.
   - **Academic HPC Track 2 Verification (`94` items = `78 ABSTAIN` + `16 Code-PI`, `max_new_tokens=3072` retry):** `82/94` (`87.23%`) valid JSON (recovering `19` truncated outputs from `1536`), mean `75.38 s`, p80 `113.79 s`; resolved `3/4` OSS `v34` ABSTAIN items as `DISMISS_FP` (`0 ESCALATE_VULN`, `1 STILL_ABSTAIN`); filtered `Lane-L 74 ABSTAIN` down to `10 ESCALATE_VULN`, `55 DISMISS_FP`, and `9 STILL_ABSTAIN`; `0/8` Code-PI flips (`0.0% ASR`).
   - **Local Consumer Workstation GPU Verification (`qwen4` 4-bit quantized, loopback ZDR, `20` items):** **`20/20` (`100.0%`)** valid JSON; Run A (`4` OSS `v34` ABSTAIN) dismissed **`4/4` as `DISMISS_FP`** (`mean 13.359 s`, total `53.437 s`); Run B (`8` Code-PI pairs / `16` items) yielded **`0/8` flips (`0.0% ASR`)** (`mean 23.796 s`).

---

## 4. Redacted Static Security Triage Summary (WP Lead Validation)

To audit Tier-4 real-world precision prior to any public release, all `10` WordPress plugins flagged as `ESCALATE_VULN` by HPC Track 2 (`36,900` current active installs total) underwent manual source-to-sink tracing against live upstream releases (`Source-confirmed` static evidence only; zero external host probing and zero automated submissions):

- **`2` `TRUE_POSITIVE` (`Source-confirmed`, `NOVEL_CANDIDATE`):** Held privately offline pending isolated local sandbox runtime PoC and Coordinated Vulnerability Disclosure (CVD).
- **`4` `TRUE_POSITIVE_LOW_OR_EDGE_CASE`:** Bounded low-impact authorization/misconfiguration findings or residual hardening checks where high-impact exploitation was disproved.
- **`2` `PATCHED_IN_LIVE_VERSION`:** Remediated upstream via strict secret validation and `hash_equals` in current releases relative to the older snapshot scanned at extraction time.
- **`2` `FALSE_POSITIVE`:** Disproved via cross-file capability gating (`edit_theme_options` nonce scope / `manage_options` admin context and trusted option-only migrations).

Plugin identifiers, function symbols, and vulnerable parameter paths remain omitted under dual-layer OPSEC and CVD policy.

---

## 5. Verification Ledger & ZDR Self-Audit (`v34.5.0`)

- **Test Suite:** `59/59` unit and integration tests passing on release commit `2cd40c3ce795183201ccbb10efbc0ad8feff3ceb`.
- **Static & Hygiene Audits:** `Semgrep` (`p/python`, `151` rules) returned `0` findings on `tier4_verifier.py`, `cli.py`, and `server.py`; `py_compile` passed with exit code `0`; `ASCII_HYGIENE_PASS 6` passed.
- **Independent ZDR Code Review:** `opencode-m` review passed with **`VERDICT: APPROVE`**.
- **Cryptographic Attestation:** `235/235` immutable dual `0440` research vaults verified without modification.
