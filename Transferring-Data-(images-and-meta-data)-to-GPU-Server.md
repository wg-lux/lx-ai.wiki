# Transfer dataset from gc-08 to gs-02 (production-grade)

### Purpose
- Move thousands of images including .jsonl metadata from a ```source machine (gc-08) to a GPU server (gs-02) over SSH```.
- Goals: encrypted transit, resumable transfer, low CPU/network overhead, and end-to-end integrity guarantees.

### Target paths and accounts
- Source dir (on gc-08): ```/home/admin/legacy_data```
- Files: ```images/```  and ```legacy_img_dicts.jsonl```
- Remote server: ```admin@gs-02```
- Remote incoming: ```/srv/data/incoming/legacy```
- Remote final dataset: ```/srv/data/datasets/legacy```

### Core principles (why this works)
- Encrypt in transit: SSH
- Reduce file count: tar archive
- Avoid recompression: use pre-compressed .zst
- Guarantee integrity: sha256 checksum
- Resume on failure: rsync
- Verify before use: checksum check
- Train from local disk: performance

### Full step-by-step (run on gc-08 unless noted)

#### 1) Sanity-check counts (on gc-08)
```bash
cd /home/admin/legacy_data
find images -type f | wc -l
wc -l legacy_img_dicts.jsonl
```
**Why**: confirm image count and metadata lines match before snapshot.

#### 2) Normalize permissions (on gc-08)
```bash
chmod -R u+rwX,go+rX images
chmod 644 legacy_img_dicts.jsonl
```
**Why**: readable/traversable by non-root training user on ```gs-02```.

#### 3) Create tar archive (no compression) (on gc-08)
```bash
tar -cvf legacy_images.tar images legacy_img_dicts.jsonl
```
**Why**: consolidates millions of small files into one atomic snapshot.

#### 4) Compress efficiently with zstd (on gc-08)
```bash
# multithreaded, high compression (adjust -19 for CPU/time tradeoff)
zstd -T0 -19 legacy_images.tar
# result -> legacy_images.tar.zst
```
**Why**: faster and better ratio than **gzip**; multi-threaded.

#### 5) Produce cryptographic checksum (on gc-08)
```bash
sha256sum legacy_images.tar.zst > legacy_images.tar.zst.sha256
```
**Why**: enables integrity verification after transfer.

#### 6) Prepare remote landing zone (on gs-02),  run from gc-08 via SSH
```bash
ssh admin@gs-02 'sudo mkdir -p /srv/data/incoming/legacy && sudo chown -R admin:users /srv/data/incoming/legacy'
```
**Why**: controlled writable landing directory; avoid performing transfers as root.

#### 7) Transfer with rsync over SSH (from gc-08)
```bash
rsync -avh --progress --partial --append-verify \
  legacy_images.tar.zst legacy_images.tar.zst.sha256 \
  admin@gs-02:/srv/data/incoming/legacy/
```
**Notes**:
- Do not use rsync -z (compression) - file already compressed.
- --append-verify is useful for very large files; --partial keeps partials for resume.
- Alternatively add --bwlimit= if you must limit bandwidth.

#### 8) Verify checksum on gs-02 (non-negotiable)
```bash
ssh admin@gs-02 'cd /srv/data/incoming/legacy && sha256sum -c legacy_images.tar.zst.sha256'
# Expect: legacy_images.tar.zst: OK
```
**If mismatch:**
- Re-run ```rsync``` (it will resume). If persistent, re-generate archive locally and retry.

#### 9) Extract only after verification (on gs-02)
```bash
ssh admin@gs-02 'mkdir -p /srv/data/datasets/legacy'
ssh admin@gs-02 'tar --use-compress-program=unzstd -xvf /srv/data/incoming/legacy/legacy_images.tar.zst -C /srv/data/datasets/legacy'
```
**Why**: extracts on the server disk (fast local IO), no network dependency afterwards.

#### 10) Final quick validation (on gs-02)
```bash
ssh admin@gs-02 'ls /srv/data/datasets/legacy/images | head -n 20'
ssh admin@gs-02 'wc -l /srv/data/datasets/legacy/legacy_img_dicts.jsonl'
```
**Why**: sanity-check visibility and metadata count.

### Optional enhancements and tips
- Use SSH keys (no interactive password) for automation.
- If transfer stalls: check network MTU/firewall; try --partial-dir=.rsync-partial.
- For automation, wrap steps in a small bash script and log outputs.
- For extremely large datasets, consider chunking with split - reassemble with cat on the server - or upload to object storage if available.
- Keep the .sha256 file with the dataset for future reproducibility.

### Troubleshooting quick commands
- Compare sizes:
```bash
stat -c '%s %n' legacy_images.tar.zst
ssh admin@gs-02 'stat -c "%s %n" /srv/data/incoming/legacy/legacy_images.tar.zst'
```
- Re-run rsync resume:
```bash
rsync -avh --progress --partial --append-verify legacy_images.tar.zst admin@gs-02:/srv/data/incoming/legacy/
```

### Summary (one-liner)
- Verify → set perms → tar → zstd -T0 -19 → sha256sum → rsync (resume) → sha256sum -c → unzstd+tar extract → sanity-check.

If any step fails, save ```rsync/stdout logs``` and checksum outputs for debugging or escalation.