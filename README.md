# SemiSL_Det_SemiDETR

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.detection` |
| Learning paradigm (method) | semi_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI object images 128 x 416, 10 % labelled |
| Verdict | **pass** - converged, above the 10 % supervised reference |
| Metric | val mAP at IoU 0.5 (3 classes) = **0.3169** (reference: chance / trivial baseline = 0.2758) |
| Training loss, first 10 % → last 10 % | 2.3548 → 0.13826 |
| Compute | 0.618 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

Semi-DETR (Zhang et al. 2023): one-to-many matching on pseudo labels first and one-to-one later, consistency of queries built from the teacher boxes in both views, pseudo boxes mined with a two-component score model per class; class AP [0.564, 0.284, 0.103], reference [0.526, 0.195, 0.106]; 300 labelled / 2700 unlabelled images, 15000 steps, 683587 pseudo boxes, last thresholds [0.2, 0.2, 0.2]; peak VRAM 1.1 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/semidetr4.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/semidetr4.py --model semi_detr
python - <<'EOF'
import json; print(json.load(open("runs/sdet4_semi_detr/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
