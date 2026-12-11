# Jev-CLP-2B-v1.0

Jev Decision Model with Contrastive Learning and Pretraining.

Complete 2B-class fusion: **25% v8.31 + 25% v8.5 + 50% v8.9**.
The model contains **2,213,241,664 stored tensor elements**, BF16.
The original Qwen3.5-2B download also contains auxiliary MTP tensors; those
tensors are absent from this checkpoint. All inference weights needed by this
contextual candidate/decide engine are included.

## Public self-test

Original author Public Vision Index: **71.02553180761372**.
All 11 benchmarks and 12,210 rows completed successfully.
The index is chance-corrected, not accuracy. Private evaluation, official
acceptance and serial RTX PRO 6000 latency are not claimed.

| Benchmark | Rows | Accuracy (%) | Skill x 100 |
|---|---:|---:|---:|
| CV-Bench | 2038 | 85.6722 | 76.3636 |
| BLINK | 961 | 88.2414 | 81.7962 |
| RealWorldQA | 589 | 73.5144 | 56.7168 |
| CharXiv | 532 | 77.6316 | 70.1754 |
| InfographicVQA | 244 | 92.6230 | 90.1639 |
| Mind2Web | 973 | 90.7503 | 87.6670 |
| Winoground | 800 | 83.8750 | 67.7500 |
| KIE (CORD+FUNSD) | 2465 | 95.8621 | 93.1875 |
| Moderation (Hateful Memes) | 1213 | 73.1245 | 46.2490 |
| R-Bench-M | 665 | 45.2632 | 34.3059 |
| MMMU-Pro vision | 1730 | 31.2139 | 21.1061 |

Original scores are in metrics/original-vision-scores.json.
Packaged-code reproduction evidence will be recorded in metrics/release-comparison.json.

## Installation and model

Use Python 3.10 and compatible CUDA PyTorch. Tested pinned dependencies are in
requirements.txt. Install appropriate CUDA wheels before other dependencies.

    python -m pip install -r requirements.txt
    python -m pip install -e .
    python -m pip install 'decision-index[vision] @ git+https://github.com/apolinario/decision-index.git@25c6ec7b6b5f44a216c63c3a700de3a9c6d6699d'

Download the separately supplied complete model to a local directory, or pass
a Hub repository ID with the revision option. Hub namespace and revision are
deployment inputs; never put credentials in source. The three source models
and a separate base-model download are not required for inference.

## Evaluation

First cd to this code repository and activate your compatible environment.
Rebuild and verify the official suite under its source terms. Do not publish
the suite images, gold rows or training data.

    decision-index suite rebuild --vision --work work
    decision-index vision verify --dir work/vision
    bash run_public.sh "$MODEL_DIR" work/vision runs/Jev-CLP-2B-v1.0

To reproduce the original eight-rank row order and batch grouping:

    NPROC=8 BATCH_SIZE=4 bash run_public_distributed.sh "$MODEL_DIR" work/vision runs/Jev-CLP-2B-v1.0-8gpu

For serial requests use BATCH_SIZE=1 with run_public.sh. Official maintainers
measure serial RTX PRO 6000 latency themselves; multi-GPU throughput is not
that admission measurement.

To export a complete untouched run for the private results dataset:

    python scripts/export_run.py runs/Jev-CLP-2B-v1.0 /path/to/new-results-export

## Fixed inference method

Engine: jev_clp.engine:VisionEngine. BF16, SDPA, right padding, no truncation.
Image min_pixels=784, max_pixels=1638400; the saved training cap is overridden.
All original candidates are encoded in one shared prompt, in order, with the
state/question/option/decide markers. L2-normalized candidate-end and decide
vectors are compared with BF16 dot products. Float32 softmax returns all option
probabilities. No generation, fitted temperature, candidate filtering or
benchmark routing. The instruction is:
Represent the image and question to match the correct answer.

Supported: empty state, one choice question, 2-12 options, at most 8 images,
262,144 input tokens. Unsupported requests are reported without truncation.
The portable collator disables the historical training truncation flag;
the release comparison measures parity on the entire public suite.

## Training and fusion disclosure

The three source checkpoints share an internal contrastively pretrained 2B checkpoint and
were fine-tuned separately for two epochs (LoRA rank 8 / alpha 16, learning rate
2e-4, seed 20261023). The v8.31 data includes the prior training collection and
4,000 COCO-derived counting examples; v8.5 includes ADE20K-derived counting;
v8.9 adds FunKPoint, SPair, VSR and DIW supervision and updates correspondence
question templates. The v8.9 additions total 10,255 examples.

The inherited training collection includes Wild6Dv2 camera-motion labels
(1,384 source videos expanded to 5,536 pairs). Source-video disjointness from
BLINK has not been established. The new VSR data excluded 99 questions on
matched or uncertain BLINK spatial-relation images; this is a partial audit,
not a claim that every training/pretraining source is disjoint from evaluation.
Mixture coefficients were selected using public-suite evaluations; this public
score is a development result, not an independent held-out estimate.
Training data and source checkpoints are not included in this inference package.

FP32 fusion sums v8.31, v8.5, v8.9 in that order with coefficients 0.25, 0.25,
0.50 and casts back to the original tensor dtype. Identical tensors are preserved.
Portable source names, coefficients and weight hashes are in merge-provenance.json.
The coefficients have already been applied: users load one complete checkpoint.

## Authorization and submission

LICENSE retains private company review and authorized evaluation scope.
NOTICE.md describes third-party rights; no wider release is granted here.
Upload model, code and results separately and grant maintainers access.
Pin immutable revisions in a new Vision submission; see SUBMISSION.md.
No upload, Git push or external submission is performed by this preparation.

Official rules: https://github.com/apolinario/decision-index#vision

## Verified release reproduction

Isolated installed package and separately copied checkpoint: Public Vision Index
**71.02553181**, complete=true, 12,210/12,210 successful.
Choices identical: 12210/12,210. Probabilities identical: 12210/12,210.
All benchmark metrics identical: True. Payload/image hashes all match.
Maximum observed input length: 3397 tokens, with truncation disabled.
See metrics/release-comparison.json. Private evaluation and serial admission
latency remain unmeasured.
