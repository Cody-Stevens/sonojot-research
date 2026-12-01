# SonoJot Open-Source ASR Research Roadmap, Website Research Tab & Sponsorship Strategy

**Document Status:** Living strategic plan (v1.0 — November 30, 2026)  
**Scope:** Hugging Face launch, official leaderboard strategy, ongoing R&D cadence, SonoJot website `/research` tab architecture, funding/time-gated roadmap, and open-source corporate sponsorship playbook.

---

## 1. Core Mission & Product Flywheel

SonoJot's thesis is simple: **high-accuracy, ultra-low-latency local speech recognition should be a first-class option for everyone.** Cloud ASR has real utility when privacy is not a concern, but users and developers deserve local models that rival 2B+ cloud systems while running privately at sub-50 ms latency on ordinary CPUs and consumer GPUs.

Our open-research flywheel connects four pillars:
1. **Open-Weights Release & Official Leaderboards (Hugging Face):** Publish our strictly permissively licensed (`Apache-2.0` / `MIT` / `CC-BY-4.0` / `CC0`), zero-leakage, 0%-private-data **4-Tier SonoJot Pareto Ladder** (`Micro` ~68–75 MB · `Mobile` ~136 MB · `Desktop Live` ~263 MB · `Ultra` ~1.37 GB) and submit official reproducible runs to the Hugging Face Open ASR Leaderboard (short-form, VoiceCodeBench CTEM formatted entities, and long-form/CORAAL), plus real-time streaming / CPU RTFx & peak-RSS comparisons.
2. **Human-Authored Launch Essay & Technical Write-Up:** Once official leaderboard numbers land, publish a candid, human-written article explaining *why* ultra-low-latency private local ASR matters, how clean curation + Gram-GPTQ + decoding beat raw parameter bloat, and what honest tradeoffs exist between local and cloud transcription.
3. **SonoJot App as the Flagship Tier Selector:** Drive organic developer and user interest to the SonoJot app — where English users simply pick their ideal SonoJot tier (`Micro` / `Mobile` / `Desktop Live` / `Ultra`) with instant hotwords, zero cloud audio, and baked-in formatting (punctuation, casing, numbers/dates/abbreviations, and clean-read vs verbatim toggle).
4. **Sustainable, Continuous R&D (English Mastery → Multilingual Expansion):** Keep exploring novel, high-leverage ASR breakthroughs at a disciplined, high-EV pace (no blind grinding), then expand the same modular 4-tier architecture into multilingual packs once English reaches diminishing returns.

---

## 2. Website `/research` Tab Blueprint (`sonojot.com/research`)

The SonoJot website will include a dedicated **`/research`** tab presenting our open-source science clearly to users, researchers, and prospective sponsors:

### Proposed Page Sections (Clean, Tabbed — Zero Scroll Fatigue)
1. **The 4-Tier Edge Pareto Explorer (Interactive Chart & Table):**
   - Size (MB) vs. WER (`OpenASR-7`, `EDACC` Accented, `AMI-SDM` Far-Field, `VoiceCodeBench CTEM`) and 4-Thread CPU RTFx / Peak RSS.
   - Clearly tags every cell by provenance: **`Measured (Same Harness)`** vs. **`Official HF Leaderboard`** vs. **`Creator-Reported`**, with reproducible eval scripts and SHA-256 manifests.
2. **What We've Built & Proven (Research Milestones):**
   - Clean-Room Permissive Data & Multi-Teacher Consensus Distillation (`0%` private data, zero benchmark leakage).
   - Lossless All-Layer 4-bit Gram-GPTQ + Vocabulary Surgery (`-39%` to `-62%` footprint with `~0` WER loss).
   - Zero-Training `CTC-Rescore-Ultra` & Cross-Verification (`12.14%` EDACC, beating 4.4 GB multi-model ensembles).
   - `1.7 KB` Typed Custom-Word Hotword Trie (`-39%` to `-48%` rare-word B-WER) & Rolling Session Auto-Trie.
   - Clean-Room Baked-In Acoustic-Prosody Formatting & Deterministic ITN (`~5–8 MB` vs. `181 MB` legacy pipeline).
   - Honest Negative-Results Log (what we tested and killed — e.g., read-aloud 30–60s calibration, verbatim-AMI Qwen3 SFT/GRPO `73%` disfluency forensics, confidence routers) so the wider ASR community doesn't waste GPU hours repeating dead ends.
3. **Active Frontier & SOTA Radar:**
   - Curated summaries of newly published 2025–2026 ASR papers, pre-released models, and promising unplumbed hypotheses we are actively testing.
4. **Gated Public Roadmap (Time-Gated & Funding-Gated):**
   - Transparent view of what ships on the organic self-funded timeline vs. what unlocks **immediately** when compute grants or corporate sponsorships fund dedicated GPU clusters.
5. **Sponsors & Compute Partners:**
   - Dedicated recognition strip (logo, link, and specific research milestone unlocked) on `/research`, the README, and Hugging Face model cards.

---

## 3. Funding-Gated & Time-Gated Research Roadmap

Framing milestones with explicit **Time Gates** (baseline self-funded pace) and **Funding Gates** (accelerated unlock via sponsorships or compute grants) lets sponsors see the exact tangible impact of every dollar or GPU-hour contributed.

| Phase | Milestone | Baseline (Time-Gated / Self-Funded) | Accelerated (Funding-Gated Unlock) |
| --- | --- | --- | --- |
| **Phase 1 — English v1 Launch** | Publish 4-Tier English lineup on Hugging Face (`safetensors` + 4-bit `ONNX` + `sherpa-onnx`), submit official Open ASR Leaderboard + VoiceCodeBench PRs, launch interactive free-CPU HF Space & human-written launch essay. | **Active Now** (local RTX 5070 + banked Colab CU + ~$25 HF Jobs) | — |
| **Phase 2 — Baked-In Formatting v1** | Replace separate `181 MB` CC-BY-SA punctuation model with a **clean-room Apache-2.0 `~5–8 MB` Frozen-Encoder Acoustic-Prosody Format Head + deterministic 13-type ITN renderer** (punctuation, casing, numbers/dates/abbreviations, instant Verbatim ↔ Clean-Read switch, `0.000 pp` raw WER drift). | **Q1–Q2 (self-funded)** — local RTX 5070 pilot → `~40–60 CU` A100 scale-up | **~$1k–$2k / 200 A100-hrs:** Full multi-tier prosody head across Micro, Mobile, Desktop + public ITN/formatting benchmark suite. |
| **Phase 3 — English v2 Frontier Push** | 4-Family Teacher Consensus (`Qwen3` + `Granite-2B` + `Cohere-2B` + `Canary-Qwen-2.5B`) rescuing dropped hard clips; Layer-4 Self-Conditioning `Mobile 8L-SC`; Clean-to-Noisy `AuT` far-field distillation for `Ultra`; extreme 3-bit / CoreML / WebGPU browser runtimes. | **Q2–Q3** — selective local gates + banked Colab CU | **~$5k–$10k / 1,000 H100/A100-hrs:** Full multi-accent corpus curation (`Common Voice` CC0 + acoustic augmentation), sub-5% Desktop & sub-6% Mobile targets. |
| **Phase 4 — Multilingual Wave 1 (Core EU)** | Modular **`~10–15 MB` Language Packs** (`ES`, `DE`, `FR`, `IT`, `PT`) on shared Desktop/Mobile trunks + full-vocab `Ultra` (52 langs), keeping English downloads byte-identical. | **Q3–Q4** — 1–2 languages per quarter | **~$15k–$25k / 2,500+ GPU-hrs:** All 5–6 Wave 1 European languages simultaneously with native per-language `Prosody-Fuse` + WFST ITN grammars. |
| **Phase 5 — Multilingual Wave 2 (Global & CJK/Non-Latin)** | Dedicated Non-Latin Trunk (`ZH`, `JA`, `KO`, `AR`, `HI`, `VI`) + 25-language European coverage + zero-switch Layer-4 automatic Language ID (`<0.5 ms`). | **2027+** | **~$50k+ / Compute Partnership:** Dedicated multi-node training run + open multilingual low-latency edge leaderboard. |

---

## 4. Open-Source Sponsorship & Compute Grant Playbook

Because SonoJot's research models, evaluation harnesses, and technical write-ups are open source and strictly permissively licensed (`Apache-2.0` / `MIT` / `CC-BY-4.0`), we qualify for standard open-source funding rails and hardware-vendor compute programs.

### A. Industry-Standard Donation & Corporate Invoicing Rails
Corporate sponsors (especially larger tech companies) rarely pay personal bank accounts — they require standard vendor onboarding, receipts, or fiscal-host invoicing:
1. **GitHub Sponsors:** Zero-friction monthly/one-time tiers for individual developers and startups; integrates cleanly with org repos.
2. **Direct Compute Grants / GitHub Discussions (via a 501(c)(6) or open-source Fiscal Host like Open Source Collective):** Industry standard for open-source projects accepting corporate sponsorships — handles W-9/W-8BEN, formal corporate invoices, transparent public ledger of GPU/storage spend, and sponsor logo placement.
3. **Direct Corporate Compute/Research Sponsorship Agreement:** Simple 1-page sponsorship prospectus offering website `/research` placement, HF model-card attribution (*"Compute generously supported by [Sponsor]"*), and launch-post acknowledgment in exchange for GPU credits or cash grants — with **strict editorial & licensing independence** (models remain open and permissive).

### B. Target Hardware, Cloud & Ecosystem Compute Grants
1. **NVIDIA (Inception Program / Academic & Open-Source GPU Grants / TensorRT-RTX Showcase):**
   - Pitch: SonoJot builds on permissive NVIDIA/NeMo lineages (`Parakeet`, `Canary` teachers, `NeMo` WFST ITN) and showcases ultra-fast **INT4 TensorRT / RTX consumer GPU** inference (`Ultra` + speculative decoding) alongside edge CPU/mobile tiers.
   - Ask: Cloud GPU credits or developer workstation hardware grant in exchange for official sponsor recognition on `sonojot.com/research`, HF model cards, and published RTX latency benchmarks.
2. **Hugging Face (Community GPU Grants / ZeroGPU Spaces / Open ASR Ecosystem):**
   - Pitch: Publishing a strictly permissive, zero-leakage 4-tier Pareto suite + interactive CPU/ZeroGPU Space + reproducible Open ASR / VoiceCodeBench evaluation recipes.
   - Ask: HF Jobs evaluation credits (`H200`) and featured Space / blog collaboration.
3. **Cloud & Silicon Partners (Google Cloud / TPU Research Cloud, AMD ROCm Developer Cloud, Qualcomm AI Hub / Snapdragon Edge, Apple Silicon MLX/CoreML Ecosystem):**
   - Pitch: Edge-first local ASR (`68 MB`–`263 MB`) running live on laptops, phones, and NPU/GPU silicon is one of the highest-impact showcase workloads for on-device AI hardware.
   - Ask: Compute credits (for training/multilingual expansion) or hardware-specific optimization sponsorship (e.g., `"Optimized for [Vendor] NPU/GPU"` benchmark suite on `/research`).
4. **Public-Interest & Open-Source Infrastructure Funds:**
   - **Sovereign Tech Agency / Mozilla Builders / NLnet:** Strong alignment with privacy-preserving, local-first, permissively licensed voice accessibility infrastructure (especially once multilingual support begins).

### C. Clean Sponsor Tier Structure (Draft for `sonojot.com/research`)
- **Founding Compute Partner ($10k+/yr or equivalent GPU credits):** Hero logo on `/research`, README, HF org & model cards; named milestone credit (e.g., *"Multilingual Wave 1 powered by..."*); dedicated hardware benchmark spotlight.
- **Research Sponsor ($2.5k–$10k/yr or compute credits):** Logo & link on `/research` and release notes; priority evaluation of target hardware runtime (e.g., CoreML, DirectML, TensorRT, WebGPU).
- **Community Backer (GitHub Sponsors / Direct Compute Grants / GitHub Discussions):** Public supporter credit + quarterly open-science progress notes.
