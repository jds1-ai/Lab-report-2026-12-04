# X Thread Draft — 2026-12-04 Qwen4-35B-A3B Multi-Engine Sweep

Verified handles: `@Alibaba_Qwen`, `@ggml_org`, `@SergiiioBS`, `@coldniko`, `@UnslothAI`, `@ollama`, `@ashxhart`, `@NVIDIAAI`, `@IntelAI` (plus `@IntelGraphics`). `Basalt` (`jesdga95`) has no X handle listed.

---

## Option 1 — Single Post with GitHub Link & Handles (<=280 X-weighted chars)

### Main Post
```text
7 GPU rigs, 6 engines, 1 @Alibaba_Qwen Qwen4-35B-A3B, zero vibes: every t/s ships with a commit SHA, 32K needle & tool-call gate. Receipts & gotchas: https://github.com/jds1-ai/Lab-report-2026-12-04 @ggml_org @SergiiioBS @coldniko @UnslothAI @ollama @ashxhart @NVIDIAAI @IntelAI
```

### Optional Reply 1 (Rendered Pages Report + Lab Attribution)
```text
Rendered report & JSON/CSV receipts: https://jds1-ai.github.io/Lab-report-2026-12-04/posts/2026-12-04-qwen4-35b-a3b-multi-engine-sweep/
Shared lab notes by jds1-ai with Claude, Google Antigravity (AGY) & Hermes agents.
```

---

## Option 2 — Reach-Optimized 2-Post Drop (<=280 chars, link in Reply 1)

### Post 1 (Attach chart/table screenshot)
```text
@Alibaba_Qwen Qwen4-35B-A3B (@NVIDIAAI & @IntelAI):
- Basalt 1x 5060Ti: 111.1 t/s (1.2x 2x @ggml_org llama.cpp)
- @SergiiioBS xe-serve v0.3.4: 145.9-228.6 t/s B60/B70
- Win11 @ollama: MTP d=2 +27% code vs off (d=4 -32% 1st-seen)
- @coldniko Strata B70: 81.8 t/s
```

### Reply 1 (Links + Remaining Handles + Attribution)
```text
Sanitized notes, pinned SHAs, JSON/CSV receipts & @ashxhart @UnslothAI findings:
Report: https://jds1-ai.github.io/Lab-report-2026-12-04/posts/2026-12-04-qwen4-35b-a3b-multi-engine-sweep/
Repo: https://github.com/jds1-ai/Lab-report-2026-12-04
By jds1-ai with Claude, Google Antigravity (AGY) & Hermes agents.
```

---

## Option 3 — X Premium Single Long-Form Post

```text
Shared lab report: we swept @Alibaba_Qwen Qwen4-35B-A3B across 6 inference engines and 7 Linux/Windows @NVIDIAAI & @IntelAI GPU testbeds, gated on 32K needle retrieval + 13/14 tool/quality checks:

- Basalt (jesdga95) NVFP4 on 1x RTX 5060 Ti 16GB: 111.1 t/s plain (1.20x faster than 2x 5060 Ti @ggml_org llama.cpp at 92.9 t/s, freeing a full GPU) & 164.8 t/s with MTP
- xe-serve v0.3.4 (@SergiiioBS) on Intel Arc Pro B70/B60: 228.6 t/s (2x B70 TP2, k=2) / 158.9 plain, and 166.1 t/s (2x B60 TP2) — tool calling & 32K retrieval verified
- Strata v0.2.27 (@coldniko) + @UnslothAI quants on Arc SYCL: 81.8 t/s (1x B70 UD-Q4_K_XL) & 63.3 t/s (1x B60 UD-IQ4_XS), both 13/14 PASS with thinking off
- Win11 RTX 4070 Ti SUPER 16GB (@ollama v0.40.21 partial RAM offload): draft_num_predict=2 beats off by +27% code / +13% chat, while packaged depth=4 drops -17% repeated / -32% 1st-seen chat vs off
- @ashxhart TensorFold: NVFP4 unpack receipt (+9.38% A100, +20.38% RTX 3060) + Win11 sm_89 build/WDDM field notes

Full sanitized lab notes, build pins, discarded/invalidated arms, and JSON/CSV receipts (orchestrated by jds1-ai with Claude, Google Antigravity, and Hermes agents):
Article: https://jds1-ai.github.io/Lab-report-2026-12-04/posts/2026-12-04-qwen4-35b-a3b-multi-engine-sweep/
Repo: https://github.com/jds1-ai/Lab-report-2026-12-04
```
