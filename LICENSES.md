# Licensing and provenance

## Project code and derivative weights

The project-owned inference code in this repository and the `jevora-27b-v1`
derivative checkpoint are licensed under Apache License 2.0.
The complete license text is in [LICENSE](LICENSE). This grant applies only to
project-owned code and derivative weights, not to components listed below.

## Upstream base model, tokenizer and configuration

The base model is [`Qwen/Qwen3.5-27B` at revision
`fc05daec18b0a78c049392ed2e771dde82bdf654`](https://huggingface.co/Qwen/Qwen3.5-27B/tree/fc05daec18b0a78c049392ed2e771dde82bdf654).
The tokenizer is [`Qwen/Qwen3.5-9B` at revision
`ef3d031a90d340a92d71f83ec17d054e100ce713`](https://huggingface.co/Qwen/Qwen3.5-9B/tree/ef3d031a90d340a92d71f83ec17d054e100ce713).
Both upstream model cards declare Apache-2.0, and both exact revisions include
an upstream LICENSE. The backbone configuration in the package comes from the
27B revision and the tokenizer files from the 9B revision. Their license and
notices remain those supplied by Qwen; this repository does not relicense
upstream materials.

## Runtime dependencies

Python packages installed through the locked environment, including PyTorch and
Transformers, are not bundled as project code and retain their respective
licenses. Consult each dependency's distributed license before redistributing
it.

## Non-published research materials

The full training corpus, raw source records, evaluation
records, predictions and private training and evaluation implementation are not
published. Apache-2.0 does not grant redistribution rights for them.
