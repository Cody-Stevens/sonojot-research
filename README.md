# SonoJot Open ASR Research

Public speech recognition results and lab notebook for [SonoJot](https://sonojot.com). The December 11 snapshot includes Micro, Mobile, Desktop, Pro and Ultra. Experimental configurations appear alongside released models.

- **Live Research Page:** https://cody-stevens.github.io/sonojot-research/
- **SonoJot App:** https://sonojot.com ([source](https://github.com/Cody-Stevens/sonojot))
- **Hugging Face Organization:** https://huggingface.co/SonoJot
- **Discussions & Feedback:** https://github.com/Cody-Stevens/sonojot/discussions

## Reading the current results

The portal and desktop app read [research-data.json](./research-data.json). Current English rows carry `series: test10` and the run and decoder in `src`. OpenASR-7 is our mean of seven public sets. Upstream models may have seen parts of those datasets during pretraining. The Fast-5 archive keeps the earlier protocol and vendor figures separate.

FieldBench v2 uses fixed subsets of [Google SVQ](https://huggingface.co/datasets/google/svq) and [Monsoon](https://huggingface.co/datasets/VoiceArena/MonsoonASR-Open-ASR-leaderboard-en-IN). Each row specifies the preset used for all four measurements. The FLEURS language pack table compares beam-4 runs against the Wave 13 baseline. Thai and Hindi use character error rates.

## English v1 archive

| Tier | Model | License | Size | OpenASR-7 | Fast-5 | AMI-SDM | EDACC | FLEURS-EN | Speed |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| Tier 1 | SonoJot Micro EN v1 (`b128+PE` / `b64`) | CC-BY-4.0 | 68.5 / 74.8 MB | 7.42% / 7.37% | 7.89% / 7.81% | 35.26% / 35.11% | 16.63% / 16.47% | 7.84% / 7.73% | 79–86× 4T CPU |
| Tier 2 | SonoJot Mobile EN v1 (+KenLM v2) | Apache-2.0 | 136.3 MB (629 MB RAM) | 7.12% | 7.06% | 25.22% | 18.29% | 9.50% | 96–138× 4T CPU |
| Tier 3 | SonoJot Desktop Live EN v1 (+KenLM v1) | Apache-2.0 | 263.5 MB (1,057 MB RAM) | **5.54%** | **5.33%** | **21.99%** | 14.71% | 6.34% | 68–86× 4T CPU |
| Tier 4 | SonoJot Ultra EN v1 (+CTC-Rescore) | Apache-2.0 | 1.37 GB (1.63 GB paired) | 5.65% | 5.70% | 26.65% | **12.14%** | **4.99%** | 25–40× GPU |

## Clean-Room Multi-Tier Format Head v1 (`SonoJot-FormatBench-v1`)

Trained exclusively on 481.5 hours of strictly permissive English speech (VoxPopuli CC0, Common Voice 17 CC0, People's Speech CC-BY, Loquacious, LibriSpeech, AMI) plus 25k clean-room synthetic 13-type ITN sentences and Apache-2.0 teachers (zero copyleft/CC-BY-SA, zero eval overlap, 0% private audio):

- **Footprint & Speed:** `6.12–6.25 MB` INT8 ONNX (`99.95–100.0%` INT8/FP32 parity), **`0.491–0.499 ms`** median at 20 words on 4-thread desktop CPU (`+23 MB` RSS), **`763/763 (100.0%)`** on the clean-room 13-type ITN challenge, `0.000 pp` raw CTC ID drift.
- **Public `FormatBench-v1` (5,229 utterances: FLEURS-EN, Earnings-22 test, VoxPopuli test):**
  - Desktop Live + FormatHead Mode B (`+6.25 MB`): **`15.88%` PC-WER** (`-0.25 pp` vs raw `16.13%`), `Case 0.890`, `Real ITN 76.0%`.
  - Mobile v2 + FormatHead Mode B (`+6.25 MB`): **`18.80%` PC-WER** (`-0.48 pp` vs raw `19.28%`), `Case 0.884`, `Real ITN 68.8%`.
  - Micro + FormatHead Mode B (`+6.12 MB`): **`18.99%` PC-WER** (`-1.96 pp` vs raw `20.95%`), `Real ITN 0.0% → 55.4%`.

## Public `VoiceCodeBench` (`besimple-ai/voice-code-bench@8edfa39`)

300 technical speech clips (5.59h, 1,482 code/technical entities) scored with the official `compute_format_invariant_wer` and a deterministic canonical-value CTEM verifier validated at 96.04% agreement across 34,086 official judgments:

- **SonoJot Ultra + CTC-Rescore (1.63 GB local):** **`7.32%` WER · `82.19%` det. CTEM** (beating Deepgram Nova-3's `8.16%` WER, Parakeet-TDT-0.6B-v3's `9.32%` / `77.19%`, and 4.13 GB Cohere Transcribe 03-2026's `79.22%` det. CTEM).
- **SonoJot Ultra g2 (1.37 GB local):** **`7.61%` WER · `80.57%` det. CTEM**.
- **SonoJot Desktop Live + FormatHead (269.7 MB local):** **`9.56%` WER · `60.66%` det. CTEM**.

## Repository Contents

- `index.html` & `research-data.json` — Public research site and structured benchmark dataset.
- `results/` — Strictly public benchmark result JSONs (`formatbench_v1_phase10.json`, `voicecodebench_2026_12_01.json`, `format_head_inference_profiles.json`).
- `docs/roadmap-and-sponsorship.md` — Time-gated & funding-gated open research roadmap and sponsorship tiers.
- `docs/sota-asr-2026-dossier.md` — 2025–2026 open-weights ASR technical literature & architecture survey.

## License

Code, documentation, and benchmark data in this repository are released under the [Apache-2.0 License](LICENSE).
