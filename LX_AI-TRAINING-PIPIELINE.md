# LX-AI PostgreSQL training pipeline

**Preflight checklist & onboarding guide**

> Scope: production prerequisites for PostgreSQL-backed image multilabel training. Example IDs must be replaced with actual production database IDs.

## Quick start checklist

- [ ] Compatible repository versions and dependencies installed.
- [ ] PostgreSQL connection and migrations verified.
- [ ] Dataset membership, labelset and annotation relationships verified.
- [ ] Processed media, approval, content hash and canonical PTS verified.
- [ ] YAML, checkpoint, output paths and split feasibility checked.
- [ ] Training launched and output artifacts verified.

## Contents

1. [Runtime and dependencies](#1-runtime-and-dependency-checks)
2. [Database contract](#2-database-contract-and-relationships)
3. [Media and timeline](#3-media-timeline-and-data-preflight)
4. [Training YAML and environment](#4-training-yaml-and-environment)
5. [Execution and troubleshooting](#5-execution-map-and-failure-checklist)

Purpose: verify the PostgreSQL-to-model workflow before launching training. Scope: LX-AI refactor, integrated Endoreg DB, image multilabel classification. Use actual production IDs and paths.

## 1. Runtime and dependency checks

Run diagnostics in the authorized production service environment. Dependency installation and migrations belong to the approved deployment process, not routine training startup.

| Check | Required condition |
| --- | --- |
| Repository | LX-AI refactor (0.1.4); compatible Endoreg DB integration branch, observed commit b4d6bf0b0. Confirm nested checkout and lockfile agree. |
| Python / packages | Python 3.12; uv sync in active devenv environment. Integrated dependency contract: lx-dtypes==0.7.1, lx-ai-core[torch]==0.0.4. Avoid shadowing with obsolete local lx-dtypes workspace. PostgreSQL driver and `libpq/binary` support must work. |
| Django / DB | Production: `lx_ai.settings.settings_prod`. Actual Django connection vendor must match `DB_BACKEND`. PostgreSQL reachable; correct role, database and credential. |
| Storage | `LX_RUNTIME_ROOT` and protected storage resolve correctly. Provision runtime directories through the approved deployment configuration; `validate_runtime_storage_contract`(). Required terminology directory must exist and be writable. |
| Tools / compute | ffmpeg, ffprobe, PyTorch, compatible `CUDA` if requested; adequate disk for generated images, model outputs and registry. CPU supported via device: cpu. |

### Environment setup and diagnostic checks

```bash
git status --short
git -C libs/endoreg-db rev-parse HEAD
uv sync --locked
pg_isready -h "$PGHOST" -p "$PGPORT"  # Set from deployment configuration
python manage.py check
python manage.py migrate --check
python manage.py makemigrations --check --dry-run
python manage.py shell -c "from django.db import connection; print(connection.vendor, connection.settings_dict['NAME'])"
ffmpeg -version; ffprobe -version
```

uv sync --locked changes the environment; Django checks are diagnostic. Back up the target database before applying pending migrations with migrate --noinput. Never fake migrations to conceal schema drift. Do not print credentials.

## 2. Database contract and relationships

Endoreg DB owns the schema. Names below use the `endoreg_db_` prefix for default Django tables; verify actual names using `Model._meta.db_table` and M2M `through._meta.db_table.`

| Model / table suffix | Fields and relationship required for this workflow |
| --- | --- |
| AIDataSet / aidataset | id, name, `dataset_type`=image, `ai_model_type`=`image_multilabel_classification`, `is_active`. Select by `dataset_ids`. `import_identity` is not the `YAML` `dataset_uuid`. |
| `aidataset_image_annotations` | `aidataset_id` → `AIDataSet.id`; `imageclassificationannotation_id` → `ImageClassificationAnnotation.id.` Essential membership; unique pair. |
| ImageClassificationAnnotation / imageclassificationannotation | id, `frame_id` → Frame, `label_id` → Label, value (`True/False`), annotator; `information_source_id` and `model_meta_id` where applicable. Missing row is unknown unless configured otherwise. |
| Frame / frame | id, `video_id` → VideoFile, `frame_number`, `relative_path`, timestamp, `presentation_timestamp`, `is_extracted`. Unique `video/frame_number.` Native PTS must match canonical ordinal. |
| VideoFile / videofile | id, uuid, `center_id`, `joined_dataset_id`, `state_id`, `processed_file`, `processed_video_hash`, `raw_video_hash`, `storage_mode`, streamable paths, fps, `frame_count`, `frame_dir`, meta. Processed artifact must resolve through storage. |
| VideoState / videostate | `anonymization_validated`=True after genuine review; `processing_error`=False. `processed_file_sha256` must agree if populated. Local study server additionally requires `outside_segments_removed`, `ready_for_export` and readiness hash. |
| LabelSet / labelset; Label / label | `LabelSet.id` and version must match `YAML`. `labelset_labels` joins `labelset_id` to `label_id`. `Label.id/name`; repository orders by label ID. Ensure annotated classes overlap. |
| Supporting relations | Center, InformationSource, LabelType; `aidataset_videos` links videos; `aidataset_video_annotations` links LabelVideoSegment. Segment `video_file_id`, `label_id`, `source_id`, `start/end_frame_number` (half-open). Segment state is supporting, not direct training input. |

### Critical join path

```text
AIDataSet
  └── image_annotations (M2M)
      └── ImageClassificationAnnotation
          ├── Frame → VideoFile → processed artifact
          └── Label ← LabelSet.labels (M2M)
```

A `joined_dataset` FK or video membership alone does not populate image annotations.

Select a dataset with explicit image annotation membership and a labelset whose classes match the intended training task.

## 3. Media, timeline and data preflight

### Artifact integrity and exact coordinates

Store the processed video as a storage-relative reference in `VideoFile.processed_file`; the physical artifact must be accessible on the execution host. Its actual SHA-256 must equal `processed_video_hash`. Reject lost media, unreviewed anonymization and inconsistent approval hashes. Production uses its configured encrypted storage and authorized key files; never bypass the export policy.

`VideoFile.meta` must contain `source_timeline` (VideoSourceTimelineEvidence: `pts_v1`, processed artifact identity, source `probe/time` base, `ffprobe_pts`, `persisted_at`, `first/end` seconds) and an unambiguous canonical sequence in `canonical_timeline_history` or supported verified provenance. `Frame.presentation_timestamp` is an integer native tick; timestamp = tick × `time_base_num` / `time_base_den`. Full logical frame coverage is required by reconciliation; physical JPEGs need not exist before materialization.

### Read-only ORM preflight (replace example IDs)

```bash
python manage.py shell <<'PY'
from endoreg_db.models import AIDataSet, LabelSet
from endoreg_db.schemas.persisted_json import VideoFileMetaPayload
from endoreg_db.services.video_files.timestamp_backfill import (
    has_reconciled_video_timeline)
d = AIDataSet.objects.get(pk=2)
ls = LabelSet.objects.get(pk=2, version=2)
a = d.get_image_annotations_queryset()
assert a.exists() and ls.labels.exists()
assert a.filter(label_id__in=ls.labels.values("pk"), value=True).exists()
print("Annotations", a.count(), "labels", list(ls.labels.values_list("name", flat=True)))
from endoreg_db.models import VideoFile
for v in VideoFile.objects.filter(pk__in=a.values("frame__video_id")):
    assert v.processed_file and v.processed_video_hash
    assert v.state and v.state.anonymization_validated
    assert not v.state.processing_error
    payload = VideoFileMetaPayload.model_validate(v.meta or {})
    assert has_reconciled_video_timeline(v, payload)
    print(v.pk, v.frames.count(), v.processed_file.name)
print("Distinct videos", a.values("frame__video_id").distinct().count())
PY
```

This is a structural check, not a full content or coordinate audit. Also run `assert_video_media_export_ready` and `artifact_frame_timeline` with the authorized storage path, then `validate_frame_timeline_coordinate` for each requested frame. Do not mark approvals merely to pass preflight.

## 4. Training YAML and environment

File: `lx_ai/ai_model_config/train_sandbox_postgres.yaml.` `TRAINING_CONFIG_PATH` can override it. The example illustrates configuration syntax. Replace the dataset and labelset IDs with verified production values and ensure sufficient independent videos for all required splits.

```yaml
dataset_uuid: production_training_run
data_source: postgres
dataset_ids: [2]
labelset_id: 2
labelset_version_to_train: 2
treat_unlabeled_as_negative: false
base_dir: $DATA_DIR
training_root: $TRAINING_ROOT
checkpoints_dir: $CHECKPOINTS_DIR
runs_dir: $RUNS_DIR
backbone_name: gastro_rn50
backbone_checkpoint: $BACKBONE_CHECKPOINT
freeze_backbone: true
num_epochs: 30
batch_size: 8
lr_head: 0.001
lr_backbone: 0.0001
gamma_focal: 2.0
alpha_focal: 0.25
use_scheduler: true
warmup_epochs: 3
min_lr: 1.0e-6
device: auto
random_seed: 42
bucket_policy:
  num_buckets: 5
  validation_buckets: [3]
  test_buckets: [4]
save_bucket_snapshot: true
temporal_sampling:
  enabled: true
  max_frames_per_sequence: 10
  min_distance_frames: 50
  sequence_gap_frames: 250
  split_on_label_change: true
  rare_label_aware: true
frame_materialization:
  enabled: true
  output_root: $FRAME_MATERIALIZATION_OUTPUT_ROOT
  fps: 50.0
  ext: jpg
  overwrite: false
```

### Configuration semantics

`dataset_uuid` is a run identifier in the PostgreSQL path; `dataset_ids` selects database PKs. False masks unknown labels; positive-only data cannot support meaningful negative-class metrics. Sampling distances are frame counts, not seconds. Materialization fps is a legacy parameter; native PTS extraction must not resample the video. Set overwrite=true only when deliberately regenerating outputs.

### Environment variables and checkpoint

Set `DATA_DIR`, `TRAINING_ROOT`, `CHECKPOINTS_DIR`, `RUNS_DIR`, `BUCKET_SNAPSHOT_DIR`, `FRAME_MATERIALIZATION_OUTPUT_ROOT` and `BACKBONE_CHECKPOINT` to valid paths. GastroNet requires the `RN50_GastroNet-1M_DINOv1.pth` checkpoint. Set `DB_BACKEND=postgresql` and `DJANGO_SETTINGS_MODULE=lx_ai.settings.settings_prod` through the service environment. Configure the production database host, port, name, user and credential source through the deployment configuration. Use the authorized `DJANGO_DB_PASSWORD_FILE` and encryption key configuration where required. Never commit secrets.

## 5. Execution map and failure checklist

| Stage / source path (under `lx_ai`/) | Function / preflight gate |
| --- | --- |
| `run_training.py`; `ai_model_config/config.py` | `main()`; `TrainingConfig.from_yaml_file`(); `utils/path_diagnostics.py`: `validate_runtime_paths_for_training`(). |
| `integrations/endoreg_db/database`/ | `repository_factory.get_database_repository`(); `django_repository.get_annotations`(), `get_labelset`(). ORM schema and memberships valid. |
| `utils/data_loader_for_model_input.py` | `build_dataset_for_training`(); `utils/temporal_frame_sampler.py`: `sample_annotations_temporally`(); materialization occurs before labelset filtering. |
| `utils/frame_materializer.py`; `integrations/endoreg_db/media/legacy_bridge.py` | `ensure_training_frames_available`(); `materialize_frames_for_lxai_annotations`(). Endoreg DB `export_policy.assert_video_media_export_ready`(); `export_frames_with_labels._extract_and_move_transcoded_frames`(); `frame_coordinates.artifact_frame_timeline`(), `validate_frame_timeline_coordinate`(). |
| `ai_model_split`/; `ai_model_training/trainer_gastronet_multilabel.py` | `assign_buckets_with_persistent_video_registry`(); `verify_bucket_integrity`(), `verify_split_disjointness`(); `train_gastronet_multilabel`(). Model .pth and `_meta.json` in `runs_dir`. |

### Known failures and actions

| Observed / anticipated failure | Action before rerun |
| --- | --- |
| Missing `lx_ai_core` / `reference_metadata`; old `video_hash` | Align dependency versions and migrations; do not patch database columns ad hoc. |
| Missing terminology; DB backend mismatch; authentication | Initialize approved runtime directories; align settings and backend; use correct existing credential. |
| Labelset missing / no annotations | Check actual `ID/version` and M2M membership, not `dataset_uuid`. |
| Private readiness import; missing `processed_file` / approval | Use public `assert_video_media_export_ready`; register real artifact; obtain genuine review. |
| Master key / invalid key permissions | Verify the configured encrypted storage and authorized key file ownership, permissions and service access. Never bypass key or export policy checks. |
| No `pts_v1` evidence / conflicting ticks | Use canonical metadata and native coordinates. Production conflicts require proper provenance reconciliation; never overwrite existing coordinates merely to pass validation. |
| Empty splits / positive-only data | Use sufficient independent videos and label support in each role. One video cannot populate three disjoint video roles. Preserve registry at `TRAINING_ROOT/bucket_registry/video_bucket_registry.json`; do not silently reset it. |

### Launch and monitor

```bash
python -u lx_ai/run_training.py 2>&1 | tee training_postgres.log
# Separate terminal:
tail -n 100 -F training_postgres.log
```

Acceptance: generated JPEGs resolve for all sampled annotations; disjoint nonempty required splits; training completes and model + metadata exist. End-to-end completion not yet reported. Celery broker warning affects asynchronous workflows, not demonstrated as a blocker for this synchronous entry point.

### Verification scope

Source scope: supplied `refactor/prototype` and integrated Endoreg DB archives, current-changes diff, four timeline source files and conversation execution logs. Latest local edits after the archive were not independently inspected; production end-to-end execution has not been verified.
