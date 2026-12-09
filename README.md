<p align="center"><img alt="jevora. N options in. One choice and a probability for every option. One forward pass." src="assets/brand/banner-dark.svg" width="100%"></p>

# Jevora 27B · V1.7

<p align="center">
  <a href="https://huggingface.co/kadirbekovvv/jevora-27b-v1"><img alt="Hugging Face" src="https://img.shields.io/badge/Hugging%20Face-model-0B1220"></a>
  <a href="LICENSE"><img alt="License Apache-2.0" src="https://img.shields.io/badge/license-Apache--2.0-3D5AFE"></a>
  <a href="docs/BENCHMARKS.md"><img alt="Decision Index public 0.3: 59.52" src="https://img.shields.io/badge/DI%20public%200.3-59.52-FFB020"></a>
</p>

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

<p align="center"><a href="#quick-start">Quick start</a> · <a href="#use-cases">Use cases</a> · <a href="#results">Results</a> · <a href="https://huggingface.co/kadirbekovvv/jevora-27b-v1">Details on Hugging Face</a></p>

## What it does

One forward pass, no generated text. The context carries the whole task, the options are the
answers you accept, and the response is the zero-based index of the chosen option plus one
probability per option, in the order you sent them.

```text
POST /decision
{"context": "Route this ticket: I was charged twice for order 8841.",
 "options": ["billing", "shipping", "technical support", "account security"]}

-> {"choice": <index of the chosen option>, "probabilities": [<p0>, <p1>, <p2>, <p3>]}
```

The response shape is the real contract. Values are not shown here until they are measured on
the published package; see [Use cases](#use-cases).

## Results

<p align="center"><img alt="Decision Index public 0.3, skill points: Jevora 27B V1.7 59.52, Jevora 9B V1.6 49.83" src="assets/charts/di-comparison.svg" width="760"></p>

Skill points are chance-corrected and coverage-adjusted, 0 to 100; they are not accuracy.
Both Jevora models were run on the public 0.3 panel with the same official runner revision. The
9B and 27B rows differ in base model and training run, so the gap is not a controlled scaling
measurement. Sources: [BENCHMARKS](docs/BENCHMARKS.md), [`assets/decision-index-v0.3.json`](assets/decision-index-v0.3.json),
[Jevora 9B V1.6](https://huggingface.co/kadirbekovvv/jevora-9b-v1).

<p align="center"><img alt="Jevora 27B V1.7 by area, skill points: Tools and automation 77.7, Language understanding 63.6, Retrieval and classification 61.4, Knowledge and reasoning 46.4, Arts and human taste 46.1" src="assets/charts/di-areas.svg" width="760"></p>

Tools and automation is the strongest area; arts and human taste is the weakest. Probabilities
are not calibrated (temperature 1). Architecture, training and every caveat are on the
[model card on Hugging Face](https://huggingface.co/kadirbekovvv/jevora-27b-v1).

## Use cases

Each case is a short `context` plus the `options` you accept. Replace the text with your own.

| Use case | Context (short) | Options | You get |
| --- | --- | --- | --- |
| Ticket routing | "I was charged twice for order 8841..." | billing, shipping, technical support, account security | index of the team + probability per team |
| Agent tool choice | "What will the weather be in Almaty tomorrow morning?" | `get_weather(city, date)`, `web_search(query)`, `send_email(to, body)`, `calculator(expression)` | index of the next tool + probability per tool |
| Classification | "The battery lasts two days, but the screen scratches very easily." | positive, mixed, negative | index of the label + probability per label |
| Answer ranking | "How do I restart my home router?" | three candidate replies | index of the best reply + probability per reply |
| LLM judge | a source sentence and two summaries | A, B | index of the faithful summary + probability per summary |

Real outputs for these five requests have not been published yet; they will be added after a run
on the released package.

## Quick start

Python 3.13 and [uv](https://docs.astral.sh/uv/). The model package is downloaded from Hugging Face
at a pinned revision and verified before it is loaded.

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

Package `manifest.json` SHA256: `68e44f1d66273dcdf4e94b4da3b84144fcd977f74b0fd346cbf99eabf563d97f`.

Input is limited to 8192 rendered tokens and oversized requests are rejected, not truncated.
The BF16 weights are approximately 51 GiB: plan disk space for the package and GPU memory for the
weights plus activations of your longest input. There is no hosted endpoint and no authentication
in the local server. Full notes are on [Hugging Face](https://huggingface.co/kadirbekovvv/jevora-27b-v1).

## Links

[Model on Hugging Face](https://huggingface.co/kadirbekovvv/jevora-27b-v1) ·
[Model card](docs/MODEL_CARD.md) ·
[Benchmark contract](docs/BENCHMARKS.md) ·
[Licenses](LICENSES.md) ·
[Aggregate evidence](assets/decision-index-v0.3.json)

Code and weights are Apache-2.0 ([LICENSE](LICENSE)); third-party terms are in
[LICENSES.md](LICENSES.md) and [NOTICE](NOTICE). Training data, raw predictions and private research
tooling are not in this repository.
