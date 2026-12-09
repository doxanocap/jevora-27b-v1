# Benchmark integration

## Recorded V1.7 measurements

Selected weights: update 22,290, temperature 1 (uncalibrated).
Official runner revision:
`25c6ec7b6b5f44a216c63c3a700de3a9c6d6699d`, edition 0.3.

| Measurement | Value | Unit / denominator |
| --- | ---: | --- |
| Public balanced skill | 59.52 | Index points, 0–100; not accuracy |
| Balanced raw | 69.41 | Weighted native scores, scaled to 0–100 |
| Breadth skill | 58.62 | Index points, 0–100 |
| Summary requests | 140,620 | All submitted requests |
| Summary outcomes | 140,299 answered; 321 unsupported; 0 errors | All submitted requests |
| Scoreable outcomes | 140,172 OK; 6 unsupported | 140,178 completed scoreable requests |
| Request latency | median 89.9 ms; mean 326.6 ms; p95 1,047 ms | One H100, device-synchronized, per decision |

The 442-request difference is the official suite's excluded set. Summary
coverage (99.77%) and scoreable coverage have different denominators. The
headline is taken from the official scorer, not reconstructed as a fraction
of correct requests. It combines 37 benchmarks in five areas, with fixed area
weights, benchmark weights, chance correction and coverage adjustment.

| Area | Skill (points, 0–100) |
| --- | ---: |
| Knowledge & Reasoning | 46.40 |
| Language Understanding | 63.56 |
| Retrieval & Classification | 61.38 |
| Tools & Automation | 77.67 |
| Arts & Human Taste | 46.07 |

[The evidence record](../assets/decision-index-v0.3.json) identifies the
checkpoint, runner revision, aggregate values and SHA256 of the official
output files. Raw rows, per-request predictions and private research reports
are not included in this repository.

The benchmark run used the private research loader
(`JevoraResearchCheckpointEngine`) on the selected weights. The public
package loader is checked against that loader on a fixed request set before
publication; the result is stated in the [README](../README.md). That bounded
check does not replace a benchmark evaluation with the public package.

### Dev6 and comparisons

Dev6 primary accuracy: 1,028/1,500 (68.53%) over 15 tasks. No V1.7 final-set or JevBench result is included here.

| Model | DI public 0.3 | Note |
| --- | ---: | --- |
| Jevora 27B V1.7 (update 22,290) | 59.52 | This release |
| [Jevora 9B V1.6](https://github.com/doxanocap/jevora-9b-v1/blob/main/docs/BENCHMARKS.md) | 49.83 | Released |

Same runner revision and panel throughout. No comparison with other
organizations' models is claimed here.

## Request contract

The inference entry point is `jevora.decision_index:JevoraPackageEngine`.
It contains no training or private research imports. It accepts a verified
package path, the exact `manifest.json` SHA256, and `device=cpu|cuda`.
Package files are verified before loading. There is no implicit Hub download.

- `choice`: preserves the supplied criteria order. Each option is rendered as
  `<key>: <value>`; structured values use compact UTF-8 JSON.
- `noul`: scores ordered options `no`, `yes` and returns `P(yes)`.
- The input is `State:\n<state>\n\nQuestion:\n<instructions>` and uses the
  package's recorded Jevora prompt, answer vocabulary and temperature.
- At most 255 options and 8192 rendered input tokens. Exceeding capacity
  returns the runner's `Unsupported`; inputs are never truncated.
- Each question uses one forward pass. No generation, retrieval or tools.

## Official runner

The runner and frozen suite are obtained separately using the
[official instructions](https://github.com/apolinario/decision-index).
The live board's private evaluation is performed by its organizers.

With the runner and this repository available in a compatible environment,
reproduction uses the official CLI:

```bash
export PYTHONPATH="$PUBLIC_REPO/src:$DECISION_INDEX_RUNNER"
python -m decision_index pipeline --edition 0.3 --suite-dir "$SUITE" \
  --engine jevora.decision_index:JevoraPackageEngine \
  --option package="$PACKAGE" \
  --option package_manifest_sha256="$PACKAGE_MANIFEST_SHA256" \
  --option device=cuda --compact --out "$FRESH_OUTPUT"
```

Use the package hash given in the README. Record the public code commit,
immutable Hub revision, runner commit, hardware, environment and full output
directory. A full evaluation is unnecessary for merely checking that the
package loads.

## Other evaluators

The public HTTP contract is documented in the [README](../README.md):
`POST /decision`, with `context` and ordered `options`. `choice` is zero-based;
`probabilities` has the same order as the options. `make api-check` exercises
valid requests, missing options and overlong input on the selected package.

This is a candidate scorer, not a free-text generation endpoint or a claim
of compatibility with another service's API. Organizers can load the package
with `jevora.model.load_release_package` and use `jevora.model.decision`.
