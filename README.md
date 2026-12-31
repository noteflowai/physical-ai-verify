# Physical AI verify

Two checks from the PAI Design Workbench, published as runnable source.

| Check | Script | Write-up | Article |
| --- | --- | --- | --- |
| Mount an accepted CAD part on a robot arm: mass check, MuJoCo trials, MJCF and OpenUSD export | `native/robot_sim.py` | [docs/PHYSICS.md](docs/PHYSICS.md) | [中文](https://lab.oneai.host/projects-workbench-cad-robot-evidence/) · [EN](https://lab.oneai.host/en/projects-workbench-cad-robot-evidence-en/) · [日本語](https://lab.oneai.host/ja/projects-workbench-cad-robot-evidence-ja/) |
| Run a pinned OpenFOAM case on two grids and apply four checks, locally or on AWS Batch (the Batch path also re-hashes what comes back) | `native/cfd_review.py` | [docs/AERO.md](docs/AERO.md) | [中文](https://lab.oneai.host/projects-workbench-batch-cfd-review/) · [EN](https://lab.oneai.host/en/projects-workbench-batch-cfd-review-en/) · [日本語](https://lab.oneai.host/ja/projects-workbench-batch-cfd-review-ja/) |

## What this repository is

An extract. The workbench itself is not public. Apart from the licence holder line, the source files are copied unchanged from its commit `70330e2` (physics)
and `f225835` (aerodynamics), the commits the articles cite; history starts fresh. The two documents under `docs/`
are the originals, so they also mention parts that are not here, and some of their links to records lead nowhere. Records under `docs/evidence/` are the project's
own saved runs on its hosted site; they are not independent measurements.

## Physics check

Python 3.12 on Linux x86-64.

```sh
python3.12 -m venv .venv && .venv/bin/pip install --require-hashes -r native/physics-requirements.txt
.venv/bin/python native/robot_sim.py --input examples/physics-input.json --output out/physics
```

The example runs the arm without a CAD tool. To mount your own part, add a `tool` object to the input
(`stl`, `sha256`, `payloadKg`, `motorAxisMm`, `brepMassG`); the script refuses a file whose digest differs.
The CAD review that produces those values is not part of this extract.

## Aerodynamics check

Needs Docker. The example uses levels 3 and 4; `docs/AERO.md` records 94 minutes on 8 cores for such a review.

```sh
python3.12 -m venv .venv-cad && .venv-cad/bin/pip install --require-hashes --no-deps -r native/cadquery-runtime-requirements.txt
python3 native/cfd_review.py --input examples/aero-input.json --output out/aero
```

The AWS Batch runner needs your own job definition and bucket, and bills your account.

## Scope

Simulation only. Nothing here is a wind-tunnel, road, machine-safety or vendor-controller result.

MIT licence.
