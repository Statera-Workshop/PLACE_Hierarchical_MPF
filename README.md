# PLACE_Hierarchical_MPF

**PAI-SG Phase 11 `Hierarchical Multi-Process Fusion` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

> Tested on KITTI Object (CC BY-NC-SA 3.0): **the released weights are for non-commercial use only**; the data are not included.

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| Hierarchical Multi-Process Fusion | `representation.feature_embedding` | non_learning | not_applicable | pass | 0.994 | 1 / 1 |

## Method

Parallel techniques in every tier hand their best candidates to the next tier, a sequence search closes. Only handcrafted techniques are used here (HOG, Gist-like filters, patch-normalised and grey pixels), no CNN features. Reference: grey 32x32 pixels of the single frame; minimum = reference + 0.05 (above 0.90: half of its remaining error must go).

Paper: Hausler & Milford, Hierarchical multi-process fusion for visual place recognition, ICRA 2020

## Results

Data: KITTI Object images (frame id mod 5 = 0 for testing) joined to a synthetic route; a 96x160 window moves along it. Database traverse with 40 px per frame, query traverse with another speed, darker, blurred, noisy and slightly warped.

Value: recall@1 (a match within 2 database frames is correct).

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `cpu_ps_mpf` | 0.994 | 0.644 | 0.694 | - | pass |

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| database | 1196 |
| queries | 1207 |
| simple_reference_recall1 | 0.6444 |
| peak_vram_gb | 0.0 |

</details>

KITTI Object has no second drive through a place, so the route and the change of conditions are synthetic. This says nothing about seasons, day and night or viewpoint changes of real routes.

S rule: completed, finite output, the repeated run gives the same result, value >= minimum (fixed before the run). Nothing is trained.

## Weights

No weights are released: the algorithm has none.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_seq.py --model mpf --name cpu_ps_mpf
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
