# Jev-CLP-2B-v1.0: Vision submission

Submit this as a separate 2B model, keeping the prior 0.8B submission separate.

After review, upload the complete model, this inference code and the untouched
exported results to their separate repositories. Private repositories require
maintainer access. Record immutable model/results revisions and code commit.

Include: display name Jev-CLP-2B-v1.0; engine jev_clp.engine:VisionEngine; official kit
commit 25c6ec7b6b5f44a216c63c3a700de3a9c6d6699d; all 11 public benchmarks and
12,210 rows; actual original and release self-test scores; exact settings and
environment; declared input limits and access instructions.
Results must include results.jsonl.gz, vision-scores.json, run-config.json,
environment.json and verify.json under runs/Jev-CLP-2B-v1.0/.
Do not upload the benchmark images, gold/shard rows or training data.

Fusion is 0.25 v8.31 + 0.25 v8.5 + 0.50 v8.9 with all weights already assembled.
Only the final checkpoint is required to run. See README.md for source-training,
public-suite coefficient selection and incomplete overlap-audit disclosure.
Report the actual packaged-code score from metrics/release-comparison.json.
Private/Full evaluation and serial RTX PRO 6000 latency remain for maintainers.
No external submission is performed by this preparation.
