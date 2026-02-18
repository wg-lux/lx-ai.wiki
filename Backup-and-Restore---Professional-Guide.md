# Backup and Restore — Professional Guide

This document describes a safe, production-grade workflow for PostgreSQL backups and restores. Follow these steps exactly to avoid data loss and enable reliable recovery.

---

## 1. Prepare a Safe Backup Directory

Never store backups inside the PostgreSQL data directory.

Commands:
```bash
sudo mkdir -p /var/backups/postgres
sudo chown postgres:postgres /var/backups/postgres
sudo chmod 750 /var/backups/postgres
```

Notes:
- Directory must be owned by the postgres user.
- Restrict access (chmod 750 or tighter).

---

## 2. Create a Production-Grade Backup

Use the custom format (-Fc). It is compressed and supports selective/parallel restore.

Example:
```bash
sudo -u postgres pg_dump \
  -Fc \
  -f /var/backups/postgres/endoreg_sandbox_$(date +%Y%m%d_%H%M%S).dump \
  endoreg_sandbox
```

Why -Fc?
- Compressed (reduces storage)
- Supports parallel restore with `pg_restore -j`
- Allows selective restore of specific tables/schemas
- Industry standard for production

Considerations:
- If very large, use `--jobs` with pg_dump / parallel tools or split logical exports.
- Ensure sufficient disk space for at least one full backup and temporary restore copies.

---

## 3. Verify the Backup (Very Important)

Always verify the dump file before trusting it.

List contents:
```bash
sudo -u postgres pg_restore -l /var/backups/postgres/endoreg_sandbox_YYYYMMDD_HHMMSS.dump
```

A successful listing indicates the file is a valid dump. Optionally run a quick dry-restore into a temporary DB to confirm.

---

## 4. Best Practice Restore — Blue/Green Strategy (Recommended)

Restore into a new database and test before switching production.

Steps:
```bash
# create new DB
sudo -u postgres createdb endoreg_sandbox_new

# restore (avoid changing ownerships; test first)
sudo -u postgres pg_restore \
  --no-owner \
  -d endoreg_sandbox_new \
  /var/backups/postgres/endoreg_sandbox_YYYYMMDD_HHMMSS.dump

# for large dumps, restore with parallel workers:
sudo -u postgres pg_restore -j 4 --no-owner -d endoreg_sandbox_new /path/to/dump
```

Verify counts and integrity:
```sql
-- run in psql connected to endoreg_sandbox_new
SELECT COUNT(*) FROM endoreg_db_frame;
SELECT COUNT(*) FROM endoreg_db_imageclassificationannotation;
-- other spot checks / application smoke tests
```

Switch application config to `endoreg_sandbox_new` after validation. This yields minimal risk and easy rollback.

---

## 5. Alternate: Drop-and-Restore (Use with Caution)

Only use in development or when downtime + rollback risk is acceptable.

Commands:
```bash
sudo -u postgres dropdb endoreg_sandbox
sudo -u postgres createdb endoreg_sandbox
sudo -u postgres pg_restore -d endoreg_sandbox /var/backups/postgres/endoreg_sandbox_YYYYMMDD_HHMMSS.dump
```

Risks:
- If restore fails, original data is gone.
- No easy rollback.

---

## 6. Additional Recommendations

- Automate backups and retention (e.g., rotate daily files, keep 7-30 days).
- Store at least one copy off-host or in an object store.
- Encrypt backups at rest if they contain sensitive data.
- Test restores regularly (weekly/monthly) and validate application-level integrity.
- Track restore procedures and credentials in an operations runbook.

---

Follow this process for safe, auditable backups and restores.