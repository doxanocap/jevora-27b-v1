---
license: apache-2.0
language:
- en
base_model: Qwen/Qwen3.5-27B
base_model_relation: finetune
pipeline_tag: zero-shot-classification
thumbnail: https://huggingface.co/kadirbekovvv/jevora-27b-v1/resolve/main/assets/brand/social-preview.png
tags:
- decision-model
- multiple-choice
- choice-probabilities
- custom-loader
- lora
- bf16
model-index:
- name: jevora-27b-v1
  results:
  - task:
      type: zero-shot-classification
      name: Decision among supplied options
    dataset:
      name: Decision Index public 0.3
      type: decision-index-public-0.3
    metrics:
    - type: decision-index-public-skill
      name: Public balanced skill (chance-corrected, coverage-adjusted, 0-100)
      value: 59.52
    source:
      name: Own run with the official runner, revision 25c6ec7
      url: https://github.com/apolinario/decision-index/tree/25c6ec7b6b5f44a216c63c3a700de3a9c6d6699d
---

<p align="center"><img alt="jevora. N options in. One choice and a probability for every option. One forward pass." src="assets/brand/banner-dark.svg" width="100%"></p>

# Jevora 27B · V1.7

A decision model. It reads a request and 2 to 255 ordered options and returns the index of one choice plus a probability for every option, in a single forward pass and without generating text.

| | |
| --- | --- |
| Decision Index public 0.3 | **59.52** skill points (0 to 100; not accuracy) |
| Base model | [`Qwen/Qwen3.5-27B`](https://huggingface.co/Qwen/Qwen3.5-27B/tree/fc05daec18b0a78c049392ed2e771dde82bdf654), revision `fc05daec` |
| Adaptation | LoRA rank 64 plus a trainable decision head, BF16 |
| Parameters | 27,364,215,296 total, 468,216,832 trainable |
| Probabilities | temperature 1, **uncalibrated** |
| License | Apache-2.0 (third-party terms: [LICENSES.md](https://github.com/doxanocap/jevora-27b-v1/blob/main/LICENSES.md)) |

[Hugging Face](https://huggingface.co/kadirbekovvv/jevora-27b-v1) · [GitHub](https://github.com/doxanocap/jevora-27b-v1) · [Model card](https://github.com/doxanocap/jevora-27b-v1/blob/main/docs/MODEL_CARD.md) · [Benchmarks](https://github.com/doxanocap/jevora-27b-v1/blob/main/docs/BENCHMARKS.md) · [Licenses](https://github.com/doxanocap/jevora-27b-v1/blob/main/LICENSES.md)

## Model details

- **Readout.** Hidden state at the last non-padding prompt token, then a bias-free 5120 x 255 decision
  head, the first K logits for K options, then `softmax(logits / T)`. The head is initialized from the
  pretrained LM-head rows of the answer tokens.
- **LoRA.** Rank 64, alpha 128, dropout 0, on attention, Gated DeltaNet and MLP projections. Base weights
  are frozen. 466,911,232 of the trainable parameters are adapters.
- **Prompt.** `jevora-v0.2-lm-head-codes`: state plus ordered letter-coded options ending in `Answer:`.
  All task text, including the question, belongs in `context`. All K options share one prompt; there is no
  autoregressive answer decoding.
- **Limits.** 2 to 255 non-empty options; at most 8192 rendered tokens. Oversized input is rejected, never truncated.
- **Not provided.** No free-text answer, rationale or tool call, no vision, no hosted endpoint, no standard
  Transformers pipeline. It is a custom loader; its source is in [`src/jevora`](https://github.com/doxanocap/jevora-27b-v1/tree/main/src/jevora).

## Quick start

Code is in the [GitHub repository](https://github.com/doxanocap/jevora-27b-v1) (Python 3.13, [uv](https://docs.astral.sh/uv/)). The model package
is the `jevora-27b-v1/` folder of this repository, downloaded at a pinned revision and verified before loading.

```bash
git clone https://github.com/doxanocap/jevora-27b-v1.git && cd jevora-27b-v1 && uv sync --locked

REVISION=34e7d4c6aad0abc83c1a48908ce74f10b7b79122
uv run --no-sync hf download kadirbekovvv/jevora-27b-v1 --revision "$REVISION" --local-dir ./models/jevora-v17
PACKAGE=./models/jevora-v17/jevora-27b-v1

make verify-package PACKAGE="$PACKAGE"
make serve PACKAGE="$PACKAGE" DEVICE=cuda      # http://127.0.0.1:8080/decision
```

```bash
curl -sS http://127.0.0.1:8080/decision -H 'content-type: application/json' \
  -d '{"context":"The parcel arrived on Tuesday.","options":["Monday","Tuesday","Wednesday"]}'
```

Use a fresh `--local-dir` for each revision and keep earlier downloads for rollback. The BF16 weights are about
51 GiB; leave disk space for the package and GPU memory beyond the raw weight size. This project does not claim a
universal minimum. The [Makefile](https://github.com/doxanocap/jevora-27b-v1/blob/main/Makefile) targets: `make example` runs one decision on the
package, `make api-check` exercises the HTTP contract on a real loaded package. The local server has no authentication.

## Results

Decision Index **public 0.3**, official runner
[`25c6ec7`](https://github.com/apolinario/decision-index/tree/25c6ec7b6b5f44a216c63c3a700de3a9c6d6699d), temperature 1.

| Measurement | Result | Scope |
| --- | ---: | --- |
| Public balanced skill | **59.52** | Chance-corrected, coverage-adjusted index, 0 to 100 |
| Balanced raw | 69.41 | Weighted native scores; not ordinary case accuracy |
| Breadth skill | 58.62 | Index points, 0 to 100 |
| Request coverage | 99.77% | 140,299 answered of 140,620; 321 unsupported, 0 errors |
| Scoreable outcomes | 140,172 OK, 6 unsupported | 140,178 completed scoreable requests; 442 requests are excluded by the suite's scoring contract |
| Request latency | median 89.9 ms; mean 326.6 ms; p95 1,047 ms | One H100, device-synchronized, per decision |

The headline comes from the official scorer: 37 benchmarks in five areas with fixed weights, chance correction and
coverage adjustment. Summary coverage and scoreable coverage use different denominators; do not substitute one for the other.

<p align="center"><img alt="Decision Index public 0.3, skill points: Jevora 27B V1.7 59.52, Jevora 9B V1.6 49.83" src="assets/charts/di-comparison.svg" width="760"></p>

Both rows are Jevora models run with the same official runner revision on the same public 0.3 panel. They differ in
base model and training run, so the gap is not a controlled scaling measurement. Jevora 9B V1.6:
[`jevora-9b-v1`](https://huggingface.co/kadirbekovvv/jevora-9b-v1). Sources:
[BENCHMARKS](https://github.com/doxanocap/jevora-27b-v1/blob/main/docs/BENCHMARKS.md), [`assets/di-public-0.3-peers.json`](assets/di-public-0.3-peers.json).

<p align="center"><img alt="Jevora 27B V1.7 by area, skill points: Tools and automation 77.7, Language understanding 63.6, Retrieval and classification 61.4, Knowledge and reasoning 46.4, Arts and human taste 46.1" src="assets/charts/di-areas.svg" width="760"></p>

| Area | Skill (points, 0 to 100) |
| --- | ---: |
| Knowledge & Reasoning | 46.40 |
| Language Understanding | 63.56 |
| Retrieval & Classification | 61.38 |
| Tools & Automation | 77.67 |
| Arts & Human Taste | 46.07 |

The benchmark run used the research loader on these weights. The public loader was checked against it on 101 fixed
requests: same choices, same token counts, probability difference 0.0 when both use the same PyTorch kernels. That check
does not replace a benchmark run with the public package.

The benchmark environment also had the optional CUDA kernels `flash-linear-attention` and `causal-conv1d`, which
accelerate Qwen3.5's Gated DeltaNet layers. The public environment omits them, so Transformers uses its PyTorch
implementation. In BF16 this changes probabilities slightly: on the same 101 requests the median difference was 0.0003 and
the maximum 0.028, with every choice identical. Install those kernels if you need the benchmark's exact numerical path.

Development set Dev6, primary tasks: 1,028/1,500 (68.53%) over 15 tasks; it is a development measurement, not an
independent test. No private Full score, JevBench result, final-set result or leaderboard rank is claimed. Aggregate
values: [`assets/decision-index-v0.3.json`](assets/decision-index-v0.3.json). Per-request answers and probabilities are in the [public results dataset](https://huggingface.co/datasets/kadirbekovvv/jevora-decision-index/tree/8b6de05e2a4dadfe158e00fb994ec8bac0af590d/runs/jevora-27b-v1); task texts are not included.

## Training

| Property | Value |
| --- | --- |
| Training records | 380,411 |
| Presentations | 570,616 |
| Updates | 35,664 |
| Global batch | 16 (microbatch 1 x accumulation 16), one GPU |
| Optimizer, peak LR | AdamW, 2e-5 |
| Schedule | 1,783 warmup updates (5%), cosine to 0.1 x peak LR; gradient clipping 1.0 |
| Hardware | One H100 |

K-way supervised decision loss; no generated chain-of-thought. The base is the post-trained
[`Qwen/Qwen3.5-27B`](https://huggingface.co/Qwen/Qwen3.5-27B/tree/fc05daec18b0a78c049392ed2e771dde82bdf654); the backbone
is frozen and new adapters and a decision head are trained, all in BF16. Training data and tooling are not part of this release.

## Calibration and limitations

V1.7 uses **temperature 1 with no fitted calibration**. Do not treat the probabilities as calibrated confidence: a high
probability can be wrong and is not a safety or correctness certificate.

The weakest measured areas are knowledge and reasoning and arts and human taste. Accuracy depends on option count, order,
wording and domain. Validate on your own domain and option construction before consequential use. Full model card:
[`docs/MODEL_CARD.md`](https://github.com/doxanocap/jevora-27b-v1/blob/main/docs/MODEL_CARD.md). Benchmark contract and reproduction:
[`docs/BENCHMARKS.md`](https://github.com/doxanocap/jevora-27b-v1/blob/main/docs/BENCHMARKS.md).

## Inference scope

Text only. At most 8192 tokens after rendering the request and all options. The public interface is `POST /decision` with
`context` and ordered `options`; the response has a zero-based `choice` and `probabilities` in the same order. Option order
is semantic. The loader rejects missing, modified or incomplete packages before any weights are loaded.

## Repository layout

```text
README.md                 # this card
LICENSE  NOTICE  LICENSES.md
assets/                   # aggregate figures, brand images and evidence JSON only
jevora-27b-v1/            # verified package root (manifest-covered)
  checkpoint/
  calibration.json
  inference-config.json
  manifest.json
  MODEL_CARD.md
```

Do not edit manifest-covered files inside an assembled package: that invalidates its `manifest.json`.

## Package identity

Pinned Hugging Face revision: [`34e7d4c6aad0abc83c1a48908ce74f10b7b79122`](https://huggingface.co/kadirbekovvv/jevora-27b-v1/tree/34e7d4c6aad0abc83c1a48908ce74f10b7b79122). 

Package `manifest.json` SHA256: `68e44f1d66273dcdf4e94b4da3b84144fcd977f74b0fd346cbf99eabf563d97f`.

Matching inference code:
[GitHub commit `23acbff`](https://github.com/doxanocap/jevora-27b-v1/commit/23acbff053b9ffefd0aa404d8d8d9f8f18126ecb). Before publication the package weights
matched the research checkpoint exactly (1,844 tensors). There is no implicit download or default model selection.

## License

[LICENSE](LICENSE) covers project code and derivative weights under Apache-2.0. [LICENSES.md](https://github.com/doxanocap/jevora-27b-v1/blob/main/LICENSES.md) and
[NOTICE](https://github.com/doxanocap/jevora-27b-v1/blob/main/NOTICE) preserve upstream attribution. The release includes no training data, private machine paths or full research reports.
