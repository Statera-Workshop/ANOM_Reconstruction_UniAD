# ANOM_Reconstruction_UniAD

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `monitoring.anomaly_ood` |
| Learning paradigm (method) | self_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | Crop36: Fashion classes normal, letters anomalous |
| Verdict | **pass** - converged, AUROC above 0.6 |
| Metric | AUROC = **0.9415** (reference: chance / trivial baseline = 0.5) |
| Training loss, first 10 % → last 10 % | 0.0716 → 0.01532 |
| Compute | 0.02 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

UniAD (You et al. 2022) reduced: 8x8 tokens (layer3 + pooled layer2 -> 256), feature jitter, 2 encoder + 2 query-decoder transformer layers with neighbour-masked attention (3x3), reconstruct the tokens; score = max token reconstruction error; normal train 7433, test 6699 (4848 anomalies); steps 3000; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/ind_anom.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/ind_anom.py --model uniad
python - <<'EOF'
import json; print(json.load(open("runs/ua_uniad/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
