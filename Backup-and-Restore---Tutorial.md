# Merge Dataset by ID (ID Remapping with Staged ETL Migration)

Purpose: safely merge a dataset (aidataset_id = 1) from one Postgres database into another database with the same schema using ID remapping in a staging schema. Do not run anything on production without the backup and verification steps below.

Prerequisites
- SSH access to the target host.
- psql client access to both source and target DBs.
- Sufficient disk space for dumps and CSVs.
- Work under a dedicated backup folder (example paths below).

Strict rule: Always create and verify a full backup before any import or merge.

---

## 0. Prepare backup directory (Terminal A)
```bash
# create safe backup location (run as root or sudo)
sudo mkdir -p /var/backups/postgres
sudo chown postgres:postgres /var/backups/postgres
sudo chmod 750 /var/backups/postgres

# csv working folder (non-root user can write here)
mkdir -p /home/admin/sandbox/backups/postgres/csv
```

---

## 1. Production-grade DB backup (Terminal A)
```bash
# full compressed dump (custom format)
sudo -u postgres pg_dump -Fc -f /var/backups/postgres/endoreg_sandbox_$(date +%Y%m%d_%H%M%S).dump endoreg_sandbox

# list contents to verify dump file is valid
sudo -u postgres pg_restore -l /var/backups/postgres/endoreg_sandbox_YYYYMMDD_HHMMSS.dump
```

If pg_restore -l succeeds, proceed. If not, stop and fix backups.

---

## 2. Export only dataset-related rows to CSV (Terminal B — psql)
Connect:
```bash
psql "host=127.0.0.1 port=5432 dbname=endoreg_sandbox user=endoreg_sandbox_user"
```

Export using client-side `\copy` (writes to the client filesystem path):

```sql
-- dataset
\copy (
  SELECT * FROM endoreg_db_aidataset WHERE id = 1
) TO '/home/admin/sandbox/backups/postgres/csv/01_aidataset.csv' WITH CSV HEADER;

-- pivot rows linking dataset -> annotations
\copy (
  SELECT * FROM endoreg_db_aidataset_image_annotations WHERE aidataset_id = 1
) TO '/home/admin/sandbox/backups/postgres/csv/02_aidataset_image_annotations.csv' WITH CSV HEADER;

-- annotations referenced by pivot
\copy (
  SELECT * FROM endoreg_db_imageclassificationannotation
  WHERE id IN (
    SELECT imageclassificationannotation_id FROM endoreg_db_aidataset_image_annotations WHERE aidataset_id = 1
  )
) TO '/home/admin/sandbox/backups/postgres/csv/03_imageclassificationannotation.csv' WITH CSV HEADER;

-- frames used by those annotations
\copy (
  SELECT * FROM endoreg_db_frame
  WHERE id IN (
    SELECT DISTINCT frame_id FROM endoreg_db_imageclassificationannotation
    WHERE id IN (
      SELECT imageclassificationannotation_id FROM endoreg_db_aidataset_image_annotations WHERE aidataset_id = 1
    )
  )
) TO '/home/admin/sandbox/backups/postgres/csv/04_frame.csv' WITH CSV HEADER;

-- videofiles for those frames
\copy (
  SELECT * FROM endoreg_db_videofile
  WHERE id IN (
    SELECT DISTINCT video_id FROM endoreg_db_frame
    WHERE id IN (
      SELECT DISTINCT frame_id FROM endoreg_db_imageclassificationannotation
      WHERE id IN (
        SELECT imageclassificationannotation_id FROM endoreg_db_aidataset_image_annotations WHERE aidataset_id = 1
      )
    )
  )
) TO '/home/admin/sandbox/backups/postgres/csv/05_videofile.csv' WITH CSV HEADER;

-- labels used
\copy (
  SELECT * FROM endoreg_db_label
  WHERE id IN (
    SELECT DISTINCT label_id FROM endoreg_db_imageclassificationannotation
    WHERE id IN (
      SELECT imageclassificationannotation_id FROM endoreg_db_aidataset_image_annotations WHERE aidataset_id = 1
    )
  )
) TO '/home/admin/sandbox/backups/postgres/csv/06_label.csv' WITH CSV HEADER;

-- labelset (adjust id/version if needed)
\copy (
  SELECT * FROM endoreg_db_labelset WHERE id = 2 AND version = 2
) TO '/home/admin/sandbox/backups/postgres/csv/07_labelset.csv' WITH CSV HEADER;

-- labelset_labels for that labelset
\copy (
  SELECT * FROM endoreg_db_labelset_labels
  WHERE labelset_id = 2
    AND label_id IN (
      SELECT DISTINCT label_id FROM endoreg_db_imageclassificationannotation
      WHERE id IN (
        SELECT imageclassificationannotation_id FROM endoreg_db_aidataset_image_annotations WHERE aidataset_id = 1
      )
    )
) TO '/home/admin/sandbox/backups/postgres/csv/08_labelset_labels.csv' WITH CSV HEADER;
```

Run the sanity count queries and copy their output to verify expected counts before import.

---

## 3. Create staging schema (Terminal B)
Do not import directly into production tables. Create a staging schema that mirrors structure.

```sql
\set ON_ERROR_STOP on
BEGIN;

-- =====================================================
-- 1️⃣ STAGING
-- =====================================================

DROP SCHEMA IF EXISTS stg_import CASCADE;
CREATE SCHEMA stg_import;

CREATE TABLE stg_import.videofile (LIKE endoreg_db_videofile INCLUDING ALL);
CREATE TABLE stg_import.frame (LIKE endoreg_db_frame INCLUDING ALL);
CREATE TABLE stg_import.ann (LIKE endoreg_db_imageclassificationannotation INCLUDING ALL);
CREATE TABLE stg_import.pivot (LIKE endoreg_db_aidataset_image_annotations INCLUDING ALL);

\copy stg_import.videofile FROM '/home/admin/sandbox/backups/postgres/csv/05_videofile.csv' WITH CSV HEADER
\copy stg_import.frame FROM '/home/admin/sandbox/backups/postgres/csv/04_frame.csv' WITH CSV HEADER
\copy stg_import.ann FROM '/home/admin/sandbox/backups/postgres/csv/03_imageclassificationannotation.csv' WITH CSV HEADER
\copy stg_import.pivot FROM '/home/admin/sandbox/backups/postgres/csv/02_aidataset_image_annotations.csv' WITH CSV HEADER


-- =====================================================
-- 2️⃣ CREATE NEW DATASET
-- =====================================================

CREATE TEMP TABLE tmp_dataset (id bigint);

WITH ins AS (
    INSERT INTO endoreg_db_aidataset
    (name, description, ai_model_type, dataset_type, created_at, updated_at, is_active)
    SELECT
        name || '_csvclone',
        description,
        ai_model_type,
        dataset_type,
        NOW(),
        NOW(),
        is_active
    FROM endoreg_db_aidataset
    WHERE id = 1
    RETURNING id
)
INSERT INTO tmp_dataset
SELECT id FROM ins;


-- =====================================================
-- 3️⃣ MAPPING TABLES
-- =====================================================

CREATE TEMP TABLE map_videofile (old_id bigint PRIMARY KEY, new_id bigint);
CREATE TEMP TABLE map_frame (old_id bigint PRIMARY KEY, new_id bigint);
CREATE TEMP TABLE map_ann (old_id bigint PRIMARY KEY, new_id bigint);


-- =====================================================
-- 4️⃣ INSERT VIDEOFILE
-- =====================================================

WITH inserted AS (
    INSERT INTO endoreg_db_videofile (
        raw_file,
        processed_file,
        video_hash,
        processed_video_hash,
        original_file_name,
        uploaded_at,
        frame_dir,
        fps,
        duration,
        frame_count,
        width,
        height,
        suffix,
        sequences,
        date,
        meta,
        date_created,
        date_modified,
        ai_model_meta_id,
        center_id,
        examination_id,
        patient_id,
        processor_id,
        sensitive_meta_id,
        import_meta_id,
        video_meta_id,
        state_id
    )
    SELECT
        raw_file,
        processed_file,
        left('csvclone_' || md5(random()::text || clock_timestamp()::text),255),
        NULL,
        original_file_name,
        NOW(),
        frame_dir,
        fps,
        duration,
        frame_count,
        width,
        height,
        suffix,
        COALESCE(sequences, '{}'::jsonb),
        date,
        meta,
        NOW(),
        NOW(),
        ai_model_meta_id,
        center_id,
        examination_id,
        patient_id,
        processor_id,
        NULL,
        NULL,
        NULL,
        NULL
    FROM stg_import.videofile
    ORDER BY id
    RETURNING id
)
INSERT INTO map_videofile
SELECT old.id, new.id
FROM (
    SELECT id, row_number() OVER (ORDER BY id) rn
    FROM stg_import.videofile
) old
JOIN (
    SELECT id, row_number() OVER (ORDER BY id) rn
    FROM inserted
) new USING (rn);


-- =====================================================
-- 5️⃣ INSERT FRAMES (WITH SAFE NAMESPACE)
-- =====================================================

WITH inserted_frames AS (
    INSERT INTO endoreg_db_frame (
        frame_number,
        relative_path,
        timestamp,
        is_extracted,
        video_id,
        old_examination_id
    )
    SELECT
        f.frame_number,
        f.relative_path,
        f.timestamp,
        f.is_extracted,
        mv.new_id,
        CASE
            WHEN f.old_examination_id IS NOT NULL
            THEN (
                (SELECT id FROM tmp_dataset LIMIT 1) * 100000000
                + f.old_examination_id
            )
            ELSE NULL
        END
    FROM stg_import.frame f
    JOIN map_videofile mv ON mv.old_id = f.video_id
    ORDER BY f.id
    RETURNING id
)
INSERT INTO map_frame
SELECT old.id, new.id
FROM (
    SELECT id, row_number() OVER (ORDER BY id) rn
    FROM stg_import.frame
) old
JOIN (
    SELECT id, row_number() OVER (ORDER BY id) rn
    FROM inserted_frames
) new USING (rn);


-- =====================================================
-- 6️⃣ INSERT ANNOTATIONS
-- =====================================================

WITH inserted_ann AS (
    INSERT INTO endoreg_db_imageclassificationannotation (
        value,
        float_value,
        annotator,
        date_created,
        date_modified,
        frame_id,
        information_source_id,
        label_id,
        model_meta_id
    )
    SELECT
        a.value,
        a.float_value,
        a.annotator,
        NOW(),
        NOW(),
        mf.new_id,
        a.information_source_id,
        a.label_id,
        a.model_meta_id
    FROM stg_import.ann a
    JOIN map_frame mf ON mf.old_id = a.frame_id
    ORDER BY a.id
    RETURNING id
)
INSERT INTO map_ann
SELECT old.id, new.id
FROM (
    SELECT id, row_number() OVER (ORDER BY id) rn
    FROM stg_import.ann
) old
JOIN (
    SELECT id, row_number() OVER (ORDER BY id) rn
    FROM inserted_ann
) new USING (rn);


-- =====================================================
-- 7️⃣ INSERT PIVOT
-- =====================================================

INSERT INTO endoreg_db_aidataset_image_annotations (aidataset_id, imageclassificationannotation_id)
SELECT
    (SELECT id FROM tmp_dataset LIMIT 1),
    ma.new_id
FROM stg_import.pivot p
JOIN map_ann ma ON ma.old_id = p.imageclassificationannotation_id
WHERE p.aidataset_id = 1;


-- =====================================================
-- VALIDATION
-- =====================================================

SELECT COUNT(*) AS new_annotation_count
FROM endoreg_db_aidataset_image_annotations
WHERE aidataset_id = (SELECT id FROM tmp_dataset LIMIT 1);

--COMMIT; -- do it to save
 ROLLBACK; -- just dryrun
```

Notes:
- The safest implementation is to run the remapping logic in a PL/pgSQL script that loops and inserts while capturing RETURNING values into mapping tables. Client-side scripts (Python/bash) that read staging rows and perform INSERT ... RETURNING are also acceptable.
- This script i saved in gs-02 server ```nano /home/admin/sandbox/backups/postgres/import_ds1_from_csv.sql ``` and can be run
```
ssh gs-02
psql "host=127.0.0.1 port=5432 dbname=endoreg_sandbox user=endoreg_sandbox_user" \
  -f /home/admin/sandbox/backups/postgres/import_ds1_from_csv.sql


```

- Keep staging tables and temp mapping tables; do not modify original rows.

---

## 6. Post-import validation (Terminal B)
Run spot checks:
```sql
-- pivot count for new dataset
SELECT COUNT(*) FROM public.endoreg_db_aidataset_image_annotations WHERE aidataset_id = <new_dataset_id>;

-- distinct frame count for new dataset
SELECT COUNT(DISTINCT a.frame_id)
FROM public.endoreg_db_aidataset_image_annotations dai
JOIN public.endoreg_db_imageclassificationannotation a ON a.id = dai.imageclassificationannotation_id
WHERE dai.aidataset_id = <new_dataset_id>;

-- distinct video count for new dataset
SELECT COUNT(DISTINCT f.video_id)
FROM public.endoreg_db_aidataset_image_annotations dai
JOIN public.endoreg_db_imageclassificationannotation a ON a.id = dai.imageclassificationannotation_id
JOIN public.endoreg_db_frame f ON f.id = a.frame_id
WHERE dai.aidataset_id = <new_dataset_id>;
```

Compare counts to the staging source. If everything matches, COMMIT was correct.

---

## 7. Cleanup
- Open ```psql "host=127.0.0.1 port=5432 dbname=endoreg_sandbox user=endoreg_sandbox_user"
```
- Check any staging schema exists
```
SELECT schema_name
FROM information_schema.schemata
WHERE schema_name = 'stg_import';

```
- See What Tables Are Inside
```SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'stg_import';
```
- Drop staging schema once confident:
```sql
DROP SCHEMA stg_import CASCADE;
```
- Verify It Is Gone
```
SELECT schema_name
FROM information_schema.schemata
WHERE schema_name = 'stg_import';

```
- Remove CSV files from disk if no longer needed.

---

## 8. Tips & pitfalls
- Always test on a restored copy of production (blue-green strategy).
- Use transactions and mapping tables; do not rely on preserving source IDs in the target.
- Ensure unique constraints (e.g., file_hash) are intentionally avoided/conflict-resolved during insert.
- Use RETURNING to capture new IDs reliably.
- Validate every step with counts and spot checks before commit.
- Keep a rollback path: do not drop staging until validated.

---

This file is a concise, prescriptive tutorial. Implement the remapping inserts in a controlled script (PL/pgSQL or a small Python script using psycopg2) to reliably capture old→new ID mappings and to ensure safe, repeatable imports.