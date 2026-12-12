# Qwen4-27B Forecast

> Tracking the latest public clues and expected performance of Qwen4-27B · switching to benchmarks once weights drop
> Stage: **watching** · Updated 2026-12-12 · [中文版](./README.md) · [Previous-gen archive](./archive/docs/qwen3.8-benchmark-archive.en.md)

---

## 🔴 Latest news (newest first)

![News grid light](./archive/assets/qwen4-news-grid.svg#gh-light-mode-only)
![News grid dark](./archive/assets/qwen4-news-grid-dark.svg#gh-dark-mode-only)

**Current assessment (Dec 4)**: code support is fully in place (transformers v5.26.0); **only the weights are missing**. Today's open release was 35B-A3B (MoE), not 27B — whether 27B stays dense or changes architecture remains unconfirmed.

<details><summary>Full news list with source links (click to expand)</summary>

| Time | News | Grade | Source |
|---|---|:---:|---|
| **Dec 4, 13:30** | 35B-A3B specs: 256 experts / index 25 / 1/6 cost / 18GB runnable; first open model was 35B, not 27B | 🟢 | [Zhidongxi](https://news.qq.com/rain/a/20261204A0925T00) |
| **Dec 4** | HF blog "Welcome Qwen 4" on-device; no 27B / params / license / dates | 🟢 | [HF Blog](https://huggingface.co/blog/qwen4) |
| **Dec 4** | Transformers v5.26.0, Qwen4 stable, example `Qwen/Qwen4-27B` | 🟢 | [Releases](https://github.com/huggingface/transformers/releases) |
| **Dec 3** | PR #51678 merged, +6977 lines, two new model classes | 🟢 | [PR](https://github.com/huggingface/transformers/pull/51678) |
| **Dec 1** | Three variants in OpenVINO/SGLang/ROCm; 27B INT4 tested on Arc Pro B70 | 🟡 | [AlexTech](https://www.alextech.ai/en/news/qwen4-spotted-in-three-variants-across-openvino-sglang-and-rocm) |
| **Nov 29** | X claim "Loop Transformer" — fact-check rejected | 🔴 | [BestHub](https://besthub.dev/articles/qwen4-27b-loop-transformer-claim-fact-checking-the-viral-tweet-against-inkling-2-mini-7774071e017e) |
| **Nov 26** | HF Rickroll page, 52 squat repos, zero real weights | 🔴 | [Toutiao](https://www.toutiao.com/article/7712380299459494410) |
| **Nov 16** | Qwen4-Max, 2.4T/71B, API-only | 🟢 | Official |
| **Oct 26** | Intel kernel PR #22 leaked arch clues, deleted | 🟡 | [Huxiu](https://www.huxiu.com/article/4900440.html) |
| **Sep 22** | Apsara Conference, 27B listed as open-weight | 🟢 | Official |

</details>

---

## 📊 Expected specs: previous vs Qwen4-27B

![Specs light](./archive/assets/qwen4-spec-compare.svg#gh-light-mode-only)
![Specs dark](./archive/assets/qwen4-spec-compare-dark.svg#gh-dark-mode-only)

🟢 multimodal from official transformers docs; 🟡 arch clues from Intel PR #22 (which states no QSA weights, no end-to-end validation); 🔴 context and license are extrapolations.

---

## 📈 Release progress

![Progress light](./archive/assets/qwen4-timeline-bar.svg#gh-light-mode-only)
![Progress dark](./archive/assets/qwen4-timeline-bar-dark.svg#gh-dark-mode-only)

---

## 💾 VRAM estimate

![VRAM light](./archive/assets/qwen4-vram-bars.svg#gh-light-mode-only)
![VRAM dark](./archive/assets/qwen4-vram-bars-dark.svg#gh-dark-mode-only)

**Kernel clue** (Intel PR #22, 8×B70, 32K input): TP2 FP8 first-token latency 37.41s → 21.84s (-42%). Kernel optimization data, **not model quality**.

---

## 🎯 Watch sources (real weights only appear here)

| Priority | Source | Where | Watch for |
|:---:|---|---|---|
| 1️⃣ | Hugging Face @Qwen | `huggingface.co/Qwen` | model card, weights, license |
| 2️⃣ | ModelScope | `modelscope.cn/organization/Qwen` | CN mirror, first drop |
| 3️⃣ | GitHub transformers | `github.com/huggingface/transformers` | new PRs, releases |
| 4️⃣ | Qwen blog | `qwenlm.github.io/blog` | official announcements |
| 5️⃣ | r/LocalLLaMA | — | community leads (verify) |

⚠️ **Avoid**: 52 squat repos on HF, zero real weights; "Qwen4-27B-Preview" is a Rickroll (all scores 99.9).

---

## 📚 Docs

- [Evidence log](./archive/docs/qwen4-evidence-log.md) · [Spec derivation](./archive/docs/qwen4-spec-expectations.md)
- [Qwen3.8-27B benchmark archive](./archive/docs/qwen3.8-benchmark-archive.en.md) (338 lines) · [中文](./archive/docs/qwen3.8-benchmark-archive.md)

---

> **Disclaimer**: aggregates public information; no certainty claimed about an unreleased model. All expectations carry evidence grades — do not make procurement decisions before official weights.
