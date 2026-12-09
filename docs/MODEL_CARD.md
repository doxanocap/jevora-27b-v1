# Model card: Jevora 27B V1.7

## Model identity and use

Jevora 27B V1.7 selects among supplied answers in one forward pass. It reads
text and 2–255 ordered options, returning a zero-based choice and one softmax
probability per option. It does not generate a free-text answer, rationale or
tool call. Applications provide the candidate actions or answers themselves.

This card describes the selected weights at update 22,290. It is the fixed model description embedded in the inference
package. Package verification, availability and exact download revisions are
recorded separately in the release README. A research checkpoint measurement
alone does not establish public-package parity.

Public inference repository:
[doxanocap/jevora-27b-v1](https://github.com/doxanocap/jevora-27b-v1).
Project-owned inference code and derivative weights: Apache-2.0. Upstream
components and source data retain their own terms; see `LICENSES.md`.

## Architecture

- Base: [Qwen/Qwen3.5-27B](https://huggingface.co/Qwen/Qwen3.5-27B/tree/fc05daec18b0a78c049392ed2e771dde82bdf654),
  revision `fc05daec18b0a78c049392ed2e771dde82bdf654`, the post-trained variant.
- Tokenizer: [Qwen/Qwen3.5-9B](https://huggingface.co/Qwen/Qwen3.5-9B/tree/ef3d031a90d340a92d71f83ec17d054e100ce713),
  revision `ef3d031a90d340a92d71f83ec17d054e100ce713`, shared with Jevora 9B
  V1.6. Its tokenizer configuration, vocabulary and chat template match those
  of the 27B base. The package ships the exact tokenizer files used.
- Readout: hidden state at the last non-padding prompt token → trainable
  bias-free 5120 × 255 decision head → first K logits → softmax(logits / T).
  Head initialization uses pretrained LM-head answer tokens.
- LoRA: rank 64, alpha 128, dropout 0; attention, Gated DeltaNet and MLP
  projections of the text backbone. Frozen base weights, BF16 trainable
  adapters and head. 468,216,832 trainable parameters, including 466,911,232
  adapter parameters; 27,364,215,296 total in the text model.
- Prompt: `jevora-v0.2-lm-head-codes`, state plus ordered letter-coded options
  ending in `Answer:`. All task text belongs in `context`.
- 2–255 non-empty options; zero-based `choice` and one probability per option.
  All K candidates share one prompt; there is no autoregressive answer decoding.
- Maximum rendered input: 8192 tokens. No silent truncation.
- As-is probability policy: temperature 1, **uncalibrated**. No held-out
  temperature fit or associated calibrated-confidence claim.

## Training

| Property | Value |
| --- | --- |
| Training records | 380,411 |
| Presentations | 570,616 |
| Updates / selected step | 35,664 / 22,290 |
| Global batch | 16 = microbatch 1 × accumulation 16, one GPU |
| Optimizer / peak LR | AdamW / 2e-5 |
| Schedule | 1,783 warmup updates (5%); cosine to 0.1 × peak LR |
| Gradient clipping | 1.0 |
| Device | One H100 |

Training uses K-way supervised decision loss, not generated chain-of-thought.
The run started from the pinned base with new adapters and head. After an
interruption it continued from its own saved update-2,229 weights with a fresh
AdamW state, keeping the original presentation order and learning-rate
schedule; the weights therefore follow the full plan once.
Raw records and
training tooling are outside the inference release. Their redistribution terms
remain separate from the model's Apache-2.0 license.

## Evaluation

Decision Index **public 0.3**: 59.52 balanced skill, 69.41 balanced raw,
58.62 breadth skill. Official runner revision
`25c6ec7b6b5f44a216c63c3a700de3a9c6d6699d`. Out of 140,620 requests,
140,299 were answered, 321 declared unsupported and none failed technically.
The public index is a fixed weighted aggregate across 37 benchmarks and five
areas, with chance correction and coverage adjustment. It is not accuracy.
No organizers' private Full score, JevBench result or leaderboard rank is
part of this evidence. The runner's recorded median request latency is
89.9 ms (mean 326.6 ms, p95 1,047 ms) on one H100; this is not hosted API
latency or the organizers' latency test.

| Area | Chance-corrected, coverage-adjusted skill (points, 0–100) |
| --- | ---: |
| Knowledge & Reasoning | 46.40 |
| Language Understanding | 63.56 |
| Retrieval & Classification | 61.38 |
| Tools & Automation | 77.67 |
| Arts & Human Taste | 46.07 |

The 140,620-request summary counts all submitted requests. The official
scorer separately reports 140,178 completed scoreable outcomes: 140,172 OK
and 6 unsupported; 442 requests are excluded by the suite's scoring contract.
These denominators must not be substituted for one another. The benchmark run
used the research loader on the same selected weights.

Dev6 has 1,500 primary requests across 15 tasks: 1,028/1,500 (68.53%) at
update 22,290. For reference, the untrained
base model through the same decision interface scored 828/1,500 (55.20%). There is no independent
final-set result for V1.7 in this evidence.

## Limitations

The model depends on the quality, wording and ordering of the supplied
options and cannot select an answer absent from them. Knowledge & Reasoning
and Arts & Human Taste are its weakest public-benchmark areas. A strong
aggregate Tools score does not establish reliable execution of action
sequences. High softmax confidence can be wrong. The model is intended for
decision research and applications with their own validation; it does not
supply unconstrained generation, vision or a calibrated guarantee. Validate
the model on the intended domain and option construction before consequential
use.

## Identity and provenance

- Selected update: 22,290.
- Research checkpoint identity SHA256:
  `386d96ce5b08d4c53e5dceb62b830485d886f0d349398430aa00862620424d7b`.
- Official scores SHA256:
  `0a354bf9ce84e32b25e6555632a2edab3bd2ecbf79b842e909062707b1950229`.

The release exporter verifies weight identity, strips machine-specific metadata
and creates new package hashes. Source checkpoint hashes do not substitute for
a package manifest or an immutable publication revision.

## Local inference contract

The public repository supplies the custom loader and environment lock. Given
a verified local package, `make example PACKAGE=... DEVICE=cuda` performs one
decision; `make serve PACKAGE=... DEVICE=cuda` exposes a local `POST /decision`.
All task text, including the question, goes in `context`; `options` is an
ordered list of non-empty strings. The response contains `choice` and
`probabilities` in that same order. The 8192-token limit includes all rendered
text and options. Over-capacity input is rejected, not truncated.

The service is local and has no authentication. No hosted endpoint or standard
Transformers text-generation pipeline is supplied. Download instructions and
immutable package revisions belong to the release README, outside this fixed
card.
