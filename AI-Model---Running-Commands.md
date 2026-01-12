### Lx-ai - gs02_sandbox_db

```bash
# Fetching data from gs-02
 python -m lx_ai.run_training
```

### Lx-ai - dev

```bash
# Fetching data from gs-02
 python -m lx_ai.run_training
```

### Endoreg-DB - gs02_sandbox_db

```bash
# Fetching data from gs-02
python manage.py model_input \
  --dataset-id 1 \
  --backbone-name gastro_rn50 \
  --backbone-checkpoint data/model_training/checkpoints/RN50_GastroNet-1M_DINOv1.pth \
  --epochs 5

```