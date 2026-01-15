# Gastronet Multi-label Training — End-to-end Walkthrough

This document is a beginner-friendly, accurate, and complete walkthrough of the training pipeline and where each step lives in the repository. It describes what each step does, why it's done, and gives the exact commands and files used by the code.

Big picture
- Task: multi-label classification from image frames (each frame can have multiple independent yes/no labels).
- Training is driven by a single config and a trainer; images + .jsonl metadata are the dataset inputs.

Prerequisites
- Linux
- Python environment with required packages (torch, torchvision, pydantic, etc.)
- SSH access to GPU server (if transferring data)
- Repository root: /home/admin/dev/lx-ai

Step 0 — Start training
- Command:
```bash
python -m lx_ai.run_training
```
- File: `lx_ai/run_training.py`
- What happens:
  1. Loads YAML config into a Pydantic `TrainingConfig`.
  2. Calls the trainer `train_gastronet_multilabel(cfg)` which orchestrates data loading, model creation, training loop, evaluation, and saving.

Step 1 — Read & validate config (YAML)
- Config: `lx_ai/ai_model_config/train_sandbox_postgres.yaml`
- Loader/validator: `lx_ai/ai_model_config/config.py` (`TrainingConfig`)
- Behavior: validates required fields, splits, checkpoint paths, and resolves dirs (base_dir, runs_dir, checkpoints_dir).
- Why: fail early on config errors.

Step 2 — Choose data source
- Dispatcher: `lx_ai/utils/data_loader_for_model_input.py`
- Action: `build_dataset_for_training(config)` selects Postgres or JSONL loaders based on config.
- Why: allows same trainer to work with multiple data sources.

Step 3 — Load annotations from PostgreSQL
- File: `lx_ai/utils/db_loader_for_model_input.py`
- Key functions:
  - `load_annotations_from_postgres(dataset_id)` — returns one row per annotation (frame, label, value).
  - `load_labelset_from_postgres(labelset_id, labelset_version)` — loads ordered labels for the label vector.
- Why: produces the (frame, label, value) tuples and label ordering needed to build dataset matrices.

Step 4 — Build training dataset matrices
- File: `lx_ai/utils/data_loader_for_model_training.py`
- Function: `build_image_multilabel_dataset(...)`
- Produces:
  - `image_paths` (absolute paths)
  - `label_vectors` (per-image: 0/1/None)
  - `label_masks` (per-image: 0/1)
  - `labels`, `labelset`, `frame_ids`, `old_examination_ids`
- How image paths are constructed:
  - `full_path = Path(frame_dir) / Path(relative_path)` then `.expanduser().resolve()` and checked with `.is_file()`.
- Why mask + None values: to support partial labels safely.

Label semantics examples
- Labels order: e.g. `[appendix, polyp, blood, outside]`
- If a frame has `polyp=True` and `outside=False` and other labels missing:
  - treat_unlabeled_as_negative=False → vector `[None, 1, None, 0]`, mask `[0,1,0,1]`
  - treat_unlabeled_as_negative=True → vector `[0,1,0,0]`, mask `[1,1,1,1]`

Step 5 — Trainer loads and enforces semantics
- File: `lx_ai/ai_model_training/trainer_gastronet_multilabel.py`
- Actions:
  - Calls `build_dataset_for_training(config)` and filters labels by version.
  - Enforces `treat_unlabeled_as_negative` (None → 0 with mask set to 1 if enabled).
- Why: ensures final tensors match training semantics.

Step 6 — Split train/val/test by examination
- Function: `groupwise_split_indices_by_examination(...)` in trainer
- Behavior: groups frames by `old_examination_id`, shuffles groups, assigns groups to splits by ratios.
- Why: prevent information leakage across frames of the same exam.

Step 7 — Validated dataset spec (Pydantic)
- File: `lx_ai/ai_model_dataset/dataset.py`
- Class: `MultiLabelDatasetSpec(...)`
- Validations:
  - list lengths match
  - values are 0/1/None, masks 0/1
  - value None ⇔ mask 0
- Why: catch data bugs before training.

Step 8 — PyTorch Dataset & transforms
- File: `lx_ai/ai_model_dataset/dataset.py`
- Class: `EndoMultiLabelDataset`
- Per-sample returns:
  - `x`: image tensor `[3, 224, 224]` (RGB, resized, normalized)
  - `y`: label tensor `[C]` (float32)
  - `m`: mask tensor `[C]` (float32)
- Why: prepare inputs acceptable to the backbone (ResNet/efficientnet).

Step 9 — Model: backbone + head
- Files:
  - Backbone factory: `lx_ai/ai_model/model_backbones.py`
  - Wrapper: `lx_ai/ai_model/model_gastronet_resnet.py`
- Model shape:
  - Backbone: feature extractor (ResNet50, EfficientNet-B0, or variants)
  - Head: `nn.Linear(in_features, num_labels)`
  - Output: logits `[B, C]`

Step 10 — Forward pass
- model(x) → logits (real numbers)
- Apply sigmoid for probabilities (per-label independent).

Step 11 — Loss: focal loss with mask + class weights
- File: `lx_ai/ai_model/losses.py`
- Two parts:
  1. `compute_class_weights(labels, masks)` — inverse-frequency weights computed on known labels only.
  2. `focal_loss_with_mask(logits, targets, masks, class_weights, alpha, gamma)` — focal loss computed after sigmoid, multiplied by mask, normalized by sum(mask).
- Why: handle imbalance and ignore unknown labels.

Step 12 — Backprop, optimizer, scheduler
- Optimizer: AdamW
- Scheduler: warmup + cosine annealing (warmup epochs ramp learning rate up; then cosine decay).
- Standard loop: forward → loss → backward → optimizer.step().

Step 13 — Metrics & evaluation
- File: `lx_ai/ai_model_matrics/metrics.py`
- Process:
  - sigmoid → probabilities → threshold 0.5 → predictions
  - Evaluate only where mask == 1
  - Produce TP/FP/TN/FN, precision, recall, F1, and per-label support
- Why: provide correct evaluation under partial labels.

Step 14 — Save model & metadata
- Trainer saves:
  - model weights: `data/model_training/runs/... .pth`
  - metadata: `data/model_training/runs/..._meta.json` (config, labels, training history, metrics)
- Why: reproducibility and audit trail.

Definitions (brief)
- Support: number of actual positives for a label (in the evaluated split and for valid entries).
- Precision: TP / (TP + FP) — of predicted positives, how many are correct.
- Recall: TP / (TP + FN) — of real positives, how many were found.
- F1: harmonic mean of precision and recall.

Example (polyp)
- Support = 100 (100 real polyp frames)
- Model predicts 50 polyp frames; 40 correct (TP=40), 10 wrong (FP=10), misses 60 (FN=60)
- Precision = 40 / (40+10) = 0.80
- Recall = 40 / (40+60) = 0.40
- F1 ≈ 0.53

Optional expansions (available on request)
- Explanation of threshold trade-offs (ROC/PR/operating point)
- Guidance on choosing `treat_unlabeled_as_negative`
- How to improve recall for rare labels
- Automation scripts for dataset transfer (rsync/zstd) and reproducible runs

If you want any of the optional expansions or a short script to automate dataset transfer and verification, ask and it will be added.