# Archgen IBM17 Xplace Runtime RCA

This repository contains the public RCA bundle for the Archgen IBM17 invalid/overlap evaluation issue observed during the PartCl Macro Placement Challenge evaluation.

## Summary

The judge-side IBM17 Docker run reported one final overlap. After reviewing the provided judge log and reproducing the run across multiple environments, our conclusion is:

The overlap is a downstream symptom. The first divergence happens earlier, inside Xplace candidate generation. In the judge log, Xplace returns a zero/NaN wirelength state at iteration 0:

```text
masked_hpwl: 0.00E+00
obj: NAN
density_weight: NAN
ZeroDivisionError: float division by zero
```

That failure prevents the intended Xplace candidate path from producing a valid seed. The submission then falls back to the EVO seed, and that fallback result is the one that later reports one overlap on IBM17.

In our reproductions, the Xplace path does not fail. Xplace produces finite candidates, the flow selects `xra_conservative`, and IBM17 finishes `VALID` with zero overlap.

## Reproduction Environments

| Environment | Exact GPU / Config | IBM17 Result |
|---|---|---|
| Prime Intellect / Massed Compute | NVIDIA RTX 6000 Ada Generation, 48GB class; driver `580.126.09`; host CUDA `13.0`; container CUDA `12.4`; Docker `29.1.5`; PyTorch `2.5.1+cu124` | Could not reproduce. IBM17 finished `VALID`, overlap `0`, proxy `1.157333` |
| GCP | NVIDIA L4; Docker repro on GCP L4 VM; container CUDA `12.4`; same submitted Docker path | Could not reproduce. IBM17 finished `VALID`, overlap `0`, proxy `1.177464` |
| Vast.ai | RTX 6000 Ada-class offer checked: RTX 6000Ada, 46GB/48GB class, compute capability `8.9`, driver shown in offer `560.35.03`, CUDA max good `12.6`, Ubuntu `22.04` offer | No evidence that the judge-side Xplace iteration-0 failure reproduced in the RCA notes |
| Local workstation | Windows local machine; NVIDIA GeForce RTX 4050 Laptop GPU; driver `591.91`; CUDA shown by `nvidia-smi` `13.1` | Used for code review, Dockerfile/path inspection, log comparison, and source/package validation. Not judge-equivalent evidence |

## Commands Used For The Prime / RTX 6000 Ada Reproduction

```bash
git clone -b <latest-submitted-branch> https://github.com/naveenvenk17/macro-place-challenge-2026-submission.git
cd macro-place-challenge-2026-submission
docker build --no-cache --pull -t archgen-submission-8-fresh -f Dockerfile .
docker run --rm --network none --gpus all archgen-submission-8-fresh submissions/submission_8.py -b ibm17 2>&1 | tee archgen_sub8_ibm17.log
```

The successful RTX 6000 Ada reproduction produced:

```text
selected_seed=xra_conservative
proxy=1.157333
wl=0.072701
density=0.504303
congestion=1.664961
overlap=0
VALID [3290.39s]
```

## Judge-Side Failure Pattern

The judge log shows the Xplace candidate generator starting correctly and parsing IBM17 input, but then failing at the first global-placement iteration:

```text
PlaceData(... hyperedge_index=[2, 133186], net_names=[45825], ...)
iter: 0 | masked_hpwl: 0.00E+00 overflow: 0.0000 obj: NAN density_weight: NAN
ZeroDivisionError: float division by zero
```

This pattern appears for all three Xplace candidate attempts. Since no Xplace seed survives, the flow falls back:

```text
[EVO108-HYBRID] selected_seed=evo108
proxy=... INVALID (1 overlaps)
```

## Expected Healthy Pattern

In the successful RTX 6000 Ada and GCP L4 reproductions, the early Xplace markers are finite:

```text
[EVO108-XRA] done ... proxy=1.551982 ... overlap=0
[EVO108-XRA] done ... proxy=1.395723 ... overlap=0
[EVO108-HYBRID] selected_seed=xra_conservative
```

Final result is valid:

```text
proxy=1.1573  (wl=0.073 den=0.504 cong=1.665)  VALID  [3290.39s]
```

## RCA

What we believe happened:

1. The judge Docker build completed and Xplace was found at `/opt/Xplace`.
2. Xplace parsed IBM17 input successfully.
3. The Xplace CUDA HPWL / wirelength path returned `masked_hpwl=0.00E+00` and NaN objective state at iteration 0.
4. Xplace raised `ZeroDivisionError` inside its divergence check because `best_metric["hpwl"]` was zero.
5. The submission caught the Xplace exception and fell back to the EVO seed.
6. The fallback seed later produced one IBM17 overlap.

What this is not:

- Not the earlier non-Docker path/import issue.
- Not an intended algorithm choice to select an overlapping Xplace seed.
- Not reproduced on the RTX 6000 Ada Docker repro.
- Not reproduced on the GCP L4 Docker repro.

Most likely technical cause:

The failure appears to be in the Xplace CUDA runtime/build path on the judge machine. Docker reproduces the Python/filesystem environment, but it does not virtualize the NVIDIA kernel driver or every host-side CUDA runtime behavior. Xplace uses compiled custom CUDA extensions for HPWL/wirelength. The first bad value occurs in that dependency before the main placement optimization path can proceed.

## Evidence Files

- [Judge IBM17 Docker failure log](logs/judge_ibm17_docker_failure.log)
- [Prime RTX 6000 Ada valid IBM17 log](logs/prime_rtx6000ada_ibm17_valid.log)
- [Prime RTX 6000 Ada full reproduction report](logs/prime_rtx6000ada_full_repro_report.txt)
- [GCP L4 valid IBM17 log](logs/gcp_l4_ibm17_valid.log)
- [GCP L4 valid IBM17 dump](logs/gcp_l4_ibm17_valid_dump.txt)
- [Vast.ai RTX 6000 Ada-class environment summary](evidence/vast_rtx6000ada_environment_summary.json)

## Suggested Follow-Up Checks

On the judge machine or any alternate reproduction machine:

```bash
nvidia-smi
git -C /opt/Xplace rev-parse HEAD
git -C /challenge/external/MacroPlacement rev-parse HEAD
sha256sum /opt/Xplace/cpp_to_py/cpybin/*hpwl*.so
sha256sum /opt/Xplace/cpp_to_py/cpybin/*wirelength*.so
```

The key question is whether a different RTX 6000 Ada host or driver reproduces the Xplace `masked_hpwl=0 / NaN / ZeroDivisionError` behavior. If it does not, the evidence points strongly to a judge-host-specific Xplace CUDA runtime issue.
