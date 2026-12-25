# WSL_PU_ElkanNoto

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.observed_attribute` |
| Learning paradigm (method) | weakly_supervised |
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
| Data | Crop36 (derived weak labels) |
| Verdict | **pass** - converged, F1 above the biased PN classifier |
| Metric | test F1 (positive class) = **0.052** (reference: chance / trivial baseline = 0.0) |
| Training loss, first 10 % → last 10 % | 0.13 → 0.01085 |
| Compute | 0.025 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

Elkan & Noto (2008): classifier g labelled-vs-unlabelled (BCE), c = mean g on 10 % held-out labelled positives, positive if g(x) / c > 0.5; c = 0.102; positive class G, prior 0.015, 4000 steps; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/wsl_b.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/wsl_b.py --model elkan_noto
python - <<'EOF'
import json; print(json.load(open("runs/wslb_elkan_noto/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
