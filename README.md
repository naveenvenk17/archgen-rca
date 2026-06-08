# Archgen IBM17 Xplace Runtime Reproduction Notes

This repository contains the public reproduction notes and evidence bundle for the Archgen IBM17 invalid/overlap result observed during the PartCl Macro Placement Challenge evaluation.

The goal of this document is not to assign blame. It is to document what we observed, what we tried, and where our reproduction runs differ from the provided evaluation log so that the runtime mismatch can be understood together.

## Summary

The provided IBM17 Docker evaluation log reported one final overlap. After reviewing that log and attempting to reproduce the run across multiple environments, we could not reproduce the same failure on our side.

The first observable difference in the provided log appears earlier than the final overlap, inside Xplace candidate generation. In that log, Xplace returns a zero/NaN wirelength state at iteration 0:

```text
masked_hpwl: 0.00E+00
obj: NAN
density_weight: NAN
ZeroDivisionError: float division by zero
```

After that Xplace exception, the flow falls back to the EVO seed, and that fallback result is the one that later reports one overlap on IBM17 in the provided log.

In our reproduction runs, the Xplace path does not fail. Xplace produces finite candidates, the flow selects `xra_conservative`, and IBM17 finishes `VALID` with zero overlap. This suggests there is an environment/runtime difference that we have not yet isolated.

## Reproduction Environments

| Environment | Exact GPU / Config | IBM17 Result |
|---|---|---|
| Prime Intellect / Massed Compute | NVIDIA RTX 6000 Ada Generation, 48GB class; driver `580.126.09`; host CUDA `13.0`; container CUDA `12.4`; Docker `29.1.5`; PyTorch `2.5.1+cu124` | Could not reproduce. IBM17 finished `VALID`, overlap `0`, proxy `1.157333` |
| GCP | NVIDIA L4; Docker repro on GCP L4 VM; container CUDA `12.4`; same submitted Docker path | Could not reproduce. IBM17 finished `VALID`, overlap `0`, proxy `1.177464` |
| Vast.ai | RTX 6000 Ada-class offer checked: RTX 6000Ada, 46GB/48GB class, compute capability `8.9`, driver shown in offer `560.35.03`, CUDA max good `12.6`, Ubuntu `22.04` offer | No evidence that the Xplace iteration-0 failure reproduced in the RCA notes |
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

## Provided Evaluation Log Pattern

The provided evaluation log shows the Xplace candidate generator starting correctly and parsing IBM17 input, but then failing at the first global-placement iteration:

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

## Reproduction Analysis

What we can infer from the provided log:

1. The Docker build completed and Xplace was found at `/opt/Xplace`.
2. Xplace parsed IBM17 input successfully.
3. The Xplace CUDA HPWL / wirelength path returned `masked_hpwl=0.00E+00` and NaN objective state at iteration 0.
4. Xplace raised `ZeroDivisionError` inside its divergence check because `best_metric["hpwl"]` was zero.
5. The submission caught the Xplace exception and fell back to the EVO seed.
6. The fallback seed later produced one IBM17 overlap.

What our reproductions indicate:

- We could not reproduce the Xplace `masked_hpwl=0 / NaN / ZeroDivisionError` behavior on our RTX 6000 Ada Docker repro.
- We could not reproduce it on our GCP L4 Docker repro.
- In our runs, Xplace candidate generation succeeds and the final IBM17 result is valid with zero overlap.
- The earlier non-Docker path/import issue is a separate issue; the provided Docker log gets past that point and reaches `/opt/Xplace`.

Current working hypothesis:

The difference appears to be in the Xplace CUDA runtime/build path or surrounding GPU runtime environment. Docker reproduces the Python/filesystem environment, but it does not virtualize the NVIDIA kernel driver or every host-side CUDA runtime behavior. Xplace uses compiled custom CUDA extensions for HPWL/wirelength, and the first differing value appears there before the main placement optimization path can proceed.

We would like to compare runtime fingerprints and, if possible, test the same Docker image on one additional machine to understand why the provided evaluation environment sees the zero/NaN Xplace state while our systems do not.

## Evidence Files

- [Provided IBM17 Docker evaluation log](logs/judge_ibm17_docker_failure.log)
- [Prime RTX 6000 Ada valid IBM17 log](logs/prime_rtx6000ada_ibm17_valid.log)
- [Prime RTX 6000 Ada full reproduction report](logs/prime_rtx6000ada_full_repro_report.txt)
- [GCP L4 valid IBM17 log](logs/gcp_l4_ibm17_valid.log)
- [GCP L4 valid IBM17 dump](logs/gcp_l4_ibm17_valid_dump.txt)
- [Vast.ai RTX 6000 Ada-class environment summary](evidence/vast_rtx6000ada_environment_summary.json)

## Suggested Follow-Up Checks

On any machine where the issue is observed, or on any alternate reproduction machine:

```bash
nvidia-smi
git -C /opt/Xplace rev-parse HEAD
git -C /challenge/external/MacroPlacement rev-parse HEAD
sha256sum /opt/Xplace/cpp_to_py/cpybin/*hpwl*.so
sha256sum /opt/Xplace/cpp_to_py/cpybin/*wirelength*.so
```

The key question is whether another RTX 6000 Ada host or driver reproduces the Xplace `masked_hpwl=0 / NaN / ZeroDivisionError` behavior. If it does not, then comparing the runtime fingerprints above should help isolate the environment difference.
