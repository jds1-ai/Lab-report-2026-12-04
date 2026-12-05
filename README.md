# Lab-report-2026-12-04 — Public Shared Lab Notes

Public shared lab notes and reproducible daily benchmark drops (naming convention: `Lab-report-YYYY-MM-DD`) covering multi-engine LLM inference, quantization behavior, hardware bring-up, and upstream bug receipts across consumer and workstation GPUs.

- **Repository:** <https://github.com/jds1-ai/Lab-report-2026-12-04>
- **Published Site:** <https://jds1-ai.github.io/Lab-report-2026-12-04/>

## Reproducibility & Evidence Contract

Every benchmark row and technical claim published in this repository adheres to the following minimum bar:

1. **Pinned Provenance**: Exact inference engine repository, commit SHA or release tag, compile/runtime flags, and Hugging Face weight repository revision SHA + file `sha256` checksums.
2. **Cold vs. Warm Separation**: First-run cold loads and warm steady-state medians are reported separately; discarded warm-up passes are documented explicitly.
3. **Distribution Over Single Samples**: Single-stream (`c=1`) decode numbers report median and min–max range or spread across `n` repetitions (`n >= 3`). Elastic/offloaded runs with `>20%` spread are flagged as non-seat figures (`NON_SEAT_ELASTIC`).
4. **Explicit Units**: Memory footprints specify `GiB` (base-2) vs. `GB` (base-10) unambiguously.
5. **Paired Quality & Retrieval Gates**: Throughput numbers are never detached from correctness. Every candidate serving configuration is paired with tool-calling/chat-template golden suites (`N/M applicable`, naming any unmeasured sandbox cases) and 32K needle retrieval checks, separated into `gate_status` and `verdict`.
6. **First-Class Gotchas & Retractions**: Broken flags, governor parking, kernel spills, failed installs, and invalidated priors are logged alongside passing runs.

## Sanitized Hardware Testbed Matrix

| Hardware ID | Platform / OS | Accelerators | CPU Family / Host Memory | Notes |
|---|---|---|---|---|
| `linux-nv-2x5060ti` | Linux `x86_64` | `2× RTX 5060 Ti 16 GB` (`sm_120`) | Skylake-SP, 93 GB RAM | PCIe Gen3 x8; driver `595.112.07` logged in same-day `Strata` window |
| `linux-nv-2x3060` | Linux `x86_64` | `2× RTX 3060 12 GB` (`sm_86`) | Host system RAM | PCIe Gen3 x16; driver `595.112.07` logged in same-day `Strata` window |
| `linux-arc-2xb70` | Linux `x86_64` | `2× Intel Arc Pro B70 32 GB` (`bmg_g31`) | Host system RAM | compute-runtime `26.40.40196.15` |
| `linux-arc-2xb60` | Linux `x86_64` | `2× Intel Arc Pro B60 24 GB` (`bmg_g21`) | Skylake-SP | compute-runtime `26.40.40196.15` |
| `win11-nv-4070tis` | Windows 11 Pro `26300` | `1× RTX 4070 Ti SUPER 16 GB` (`sm_89`) | Raptor Lake (`i9-14900KF`), 32 GB DDR5 | Driver `610.88`, CUDA `13.3` |
| `win11-nv-5060ti` | Windows 11 | `1× RTX 5060 Ti 16 GB` (`sm_120`) | Coffee Lake (`i9-9900K`), 32 GB RAM | Telemetry & broker bring-up testbed |
| `linux-nv-3070` | Linux `x86_64` | `1× RTX 3070 8 GiB` (`GA104`) | Host system RAM | PCIe x16, driver `595.112.07` |

## Portfolio Index

| Date | Artifact | Description |
|---|---|---|
| 2026-12-04 | [Daily Rollup Article](posts/2026-12-04-qwen4-35b-a3b-multi-engine-sweep/index.qmd) | Multi-engine `Qwen4-35B-A3B` sweep (NVIDIA CUDA, Intel Arc Vulkan/SYCL/Xe, Windows 11 Ollama/TensorFold/PAIR), RTX 3070 bring-up, external MoE modification audit, and 4 issues filed + 2 comments on existing upstream issues (plus 2 open TensorFold PRs) |
| 2026-12-04 | [Summary CSV](data/2026-12-04/qwen4_35b_a3b_summary.csv) | Tabular benchmark metrics across all scored configurations |
| 2026-12-04 | [Machine-Readable Receipts](data/2026-12-04/receipts.json) | Structured JSON receipts validated against `templates/RECEIPT_SCHEMA.json` |
| 2026-12-04 | [X Thread Draft](social/2026-12-04-x-thread-draft.md) | Companion social summary and thread links |
| — | [Daily Rollup Template](templates/DAILY_ROLLUP_TEMPLATE.qmd) | Reusable Quarto template for future daily research rollups |
| — | [Receipt Schema](templates/RECEIPT_SCHEMA.json) | JSON Schema (draft 2020-12) for machine-readable run receipts |

## Quickstart & Two-Tier Sanitization Gate

Sanitization runs in two tiers so internal hostnames are never committed to the public repository:

1. **CI Gate (`.github/workflows/leak-guard.yml`)**: Runs `python3 scripts/leak_guard.py --self-test` (positive-control red test) and `python3 scripts/leak_guard.py .` (built-in regex checks for IPs/paths/UUIDs/keys/emails + `jsonschema` validation against `templates/RECEIPT_SCHEMA.json`).
2. **Local Pre-Push Gate (Maintainer)**: Run with `LEAK_GUARD_DENYLIST` populated from a private local file before pushing:

```bash
python3 scripts/leak_guard.py --self-test
LEAK_GUARD_DENYLIST="<private-terms-from-local-file>" python3 scripts/leak_guard.py .
```

Render the Quarto site locally (requires [Quarto](https://quarto.org/)):

```bash
quarto render
```

## Lab & Attribution

Published by **`jds1-ai`** (owner/orchestrator) as open shared notes from a multi-agent inference lab powered by **Claude agents** (benchmark execution, pre-registered scoring, and verification), **Google Antigravity (AGY) agents** (research synthesis, planning, drafting, and independent auditing), and **Hermes agents** (autonomous host operations and Windows testing). All published numbers and upstream receipts are reviewed by the account owner before publication.
