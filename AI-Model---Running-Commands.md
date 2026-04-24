## REPOSITORY - GIT BRANCH

### Lx-ai - gs02_sandbox_db

```bash
# Fetching data from gs-02
# run on separate terminal and keep it open
❯ ssh -N -L 15432:127.0.0.1:5432 admin@gs-02 (on terminal: 1)   

❯ psql "host=127.0.0.1 port=15432 dbname=endoreg_sandbox user=endoreg_sandbox_user" (on terminal: 2) 
# Enter the password when prompted (the secret text from the file)

# In VSC, run  -- (must have .env.sandbox file)
❯ uv sync
❯ direnv allow
❯ source /home/admin/dev/lx-ai/.devenv/state/venv/bin/activate
❯ uv pip install -e libs/lx-data-models iff having lx-data-models in lib/
❯ set -a; source .env.sandbox; set +a
❯ unset DEV_DB_PASSWORD
# alternatively
# clean any wrong leftovers
❯ unset DJANGO_SETTINGS_MODULE
❯ unset DEV_DB_ENGINE DEV_DB_HOST DEV_DB_PORT DEV_DB_NAME DEV_DB_USER DEV_DB_PASSWORD DEV_DB_PASSWORD_FILE
# load sandbox env
❯ set -a
❯ source .env.sandbox
❯ set +a
# safety: ensure file-based password is used
❯ unset DEV_DB_PASSWORD

# Running AI model entire pipeline
❯ python -m lx_ai.run_training
```

### Lx-ai - dev

```bash
# Fetching data from local database
❯ python -m lx_ai.run_training
```

### Endoreg-DB - gs02_sandbox_db

```bash
# Fetching data from gs-02
❯ python manage.py model_input \
  --dataset-id 1 \
  --backbone-name gastro_rn50 \
  --backbone-checkpoint data/model_training/checkpoints/RN50_GastroNet-1M_DINOv1.pth \
  --epochs 5

```

### Endoreg-DB - infrastructure

```bash
# Fetching data from local database
❯ python manage.py model_input \
  --dataset-id 1 \
  --backbone-name gastro_rn50 \
  --backbone-checkpoint data/model_training/checkpoints/RN50_GastroNet-1M_DINOv1.pth \
  --epochs 5

```

```bash
# Importing data from Yamls
❯ python manage.py load_base_db_data    
```

```bash
# Importing that from jsonl to Local Database
❯ python manage.py load_legacy_data --video-id 1 

```


connecting with postgresql

```sql
sudo -u postgres psql endoregDbLocal
```

 Test comands

```python
pytest --cov=lx_ai --cov-report=html

# then open
firefox htmlcov/index.html 
```


