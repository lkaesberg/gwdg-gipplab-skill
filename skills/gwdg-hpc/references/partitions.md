# Compute partitions (CPU & GPU)

Every partition has its own queue, walltime limits, and hardware. **Which
partitions you may submit to depends on your account type** — see the master
table in `SKILL.md`. Always confirm live availability with `sinfo` and a
partition's limits with `scontrol show partition <name>`; the tables below
reflect the documentation as captured and the cluster does change.

Core-hour accounting note: the default time limit for most partitions is 12 h,
and a job that fails after running past 12 h is only refunded for 12 h. See
`slurm.md` (Walltime and QoS).

---

## CPU partitions

NHR CPU partitions follow the scheme `sizeCORES[suffix]`, where `size` is the
RAM class (`medium`, `standard`, `large`, `huge`), `CORES` is the core count,
and a suffix disambiguates otherwise-identical names. SCC/KISSKI/REACT
partitions do **not** follow this scheme. A `:test` variant trades a short
walltime for faster scheduling; a `:shared` variant lets jobs share a node.

### CPU islands

| Island | CPUs | Fabric |
| --- | --- | --- |
| Emmy Phase 1 | Intel Skylake | Omni-Path (100 Gb/s) |
| Emmy Phase 2 | Intel Cascade Lake | Omni-Path (100 Gb/s) |
| Emmy Phase 3 | Intel Sapphire Rapids | Omni-Path (100 Gb/s) |
| SCC Legacy | Intel Cascade Lake | Omni-Path (100 Gb/s) |
| CIDBN | AMD Zen2 | Infiniband (100 Gb/s) |
| FG | AMD Zen3 | RoCE (25 Gb/s) |
| SOE | AMD Zen2 | RoCE (25 Gb/s) |

### CPU partitions by account type

| Account | Island | Partition | Shared | Default/Max walltime | Max nodes/job | Core-h per core |
| --- | --- | --- | --- | --- | --- | --- |
| NHR | Emmy P3 | `medium96s` |  | 12/48 h | 256 | 0.75 |
| | | `medium96s:test` |  | 1/1 h | 64 | 0.75 |
| | | `standard96s` |  | 12/48 h | 256 | 1 |
| | | `standard96s:shared` | yes | 12/48 h | 1 | 1 |
| | | `standard96s:test` |  | 1/1 h | 64 | 1 |
| | | `large96s` | yes | 12/48 h | 2 | 2 |
| | | `large96s:test` |  | 1/1 h | 2 | 1.5 |
| | Emmy P2 | `standard96` |  | 12/48 h | 256 | 1 |
| | | `standard96:shared` | yes | 12/48 h | 64 | 1 |
| | | `standard96:test` |  | 1/1 h | 64 | 1 |
| | | `large96` | yes | 12/48 h | 2 | 2 |
| | | `large96:test` |  | 1/1 h | 2 | 1.5 |
| SCC | Emmy P3 | `scc-cpu` | yes | 12/48 h | ∞ | 1 |
| | SCC Legacy | `medium` | yes | 12/48 h | ∞ | 1 |
| all | Emmy P2 / P1 | `jupyter` | yes | 12/48 h | 1 | 1 |
| CIDBN | CIDBN | `cidbn` | yes | 12 h / 14 d | ∞ | — |
| FG | FG | `fg` | yes | 12 h / 30 d | ∞ | — |
| SOEDING | SOE | `soeding` | yes | 12 h / 14 d | ∞ | — |

### CPU node hardware (selected)

| Partition | Nodes | CPU | RAM/node | Cores | SSD |
| --- | --- | --- | --- | --- | --- |
| `medium96s` | 380 | 2× Sapphire Rapids 8468 | 256 000 MB | 96 | yes |
| `standard96` | 853 (+148 w/ SSD) | 2× Cascadelake 9242 | 364 000 MB | 96 | some |
| `standard96s` | 220 | 2× Sapphire Rapids 8468 | 514 000 MB | 96 | yes |
| `large96` | 14 (+2) | 2× Cascadelake 9242 | 747 000 / 1 522 000 MB | 96 | yes |
| `large96s` | 30 (+3) | 2× Sapphire Rapids 8468 | 1 030 000 / 2 062 000 MB | 96 | yes |
| `medium` | 94 | 2× Cascadelake 9242 | 364 000 MB | 96 | yes |
| `scc-cpu` | ≤49 each tier | 2× Sapphire Rapids 8468 | 256 000 / 514 000 / 1 030 000 / 2 062 000 MB | 96 | yes |
| `jupyter` | 16 + 8 | 2× Skylake 6148 / Cascadelake 9242 | 763 000 / 364 000 MB | 40 / 96 | mixed |
| `cidbn` | 30 | 2× Zen3 EPYC 7763 | 496 000 MB | 128 | yes |
| `fg` | 8 | 2× Zen3 EPYC 7413 | 512 000 MB | 48 | yes |
| `soeding` | 7 | 2× Zen2 EPYC 7742 | 1 000 000 MB | 128 | yes |

### CPU `--constraint` flags

For heterogeneous partitions, pin a CPU type (or a local SSD) with `-C`:

| CPU | Cores | `-C` option | Arch |
| --- | --- | --- | --- |
| AMD Zen3 EPYC 7763 / 7413 | 64 / 24 | `milan` or `zen3` | `zen3` |
| AMD Zen2 EPYC 7742 | 64 | `rome` or `zen2` | `zen2` |
| Intel Sapphire Rapids Xeon Platinum 8468 | 48 | `sapphirerapids` | `sapphirerapids` |
| Intel Cascadelake Xeon Platinum 9242 | 48 | `cascadelake` | `cascadelake` |
| Intel Skylake Xeon Gold 6148 / 6130 | 20 / 16 | `skylake` | `skylake_avx512` |

Request a node with a local SSD with `-C ssd`. For very large memory, use
`--mem` rather than relying on a partition name.

---

## GPU partitions

Use the `glogin-gpu` login node for all GPU work (matching hardware; many GPU
modules are invisible elsewhere).

### GPU islands

| Island | GPUs | CPUs | Fabric |
| --- | --- | --- | --- |
| Grete Phase 1 | Nvidia V100 | Intel Skylake | Infiniband (100 Gb/s) |
| Grete Phase 2 | Nvidia A100 | AMD Zen3 / Zen2 | Infiniband (2×200 Gb/s) |
| Grete Phase 3 | Nvidia H100 | Intel Sapphire Rapids | Infiniband (2×200 Gb/s) |
| SCC Legacy | Nvidia V100 / Quadro RTX 5000 | Intel Cascade Lake | Omni-Path |

### GPU partitions by account type

| Account | Island | Partition | Shared | Default/Max walltime | Max nodes/job | Core-h per GPU |
| --- | --- | --- | --- | --- | --- | --- |
| NHR | Grete P3 | `grete-h100` |  | 12/48 h | 16 | 262.5 |
| | | `grete-h100:shared` | yes | 12/48 h | 16 | 262.5 |
| | Grete P2 | `grete` |  | 12/48 h | 16 | 150 |
| | | `grete:shared` | yes | 12/48 h | 1 | 150 |
| | | `grete:preemptible` | yes | 12/48 h | 1 | 47 / slice |
| NHR, KISSKI, REACT | Grete P2 | `grete:interactive` | yes | 12/48 h | 1 | 47 / slice |
| KISSKI | Grete P3 | `kisski-h100` |  | 12/48 h | 16 | 262.5 |
| | Grete P2 | `kisski` |  | 12/48 h | 16 | 150 |
| REACT | Grete P2 | `react` | yes | 12/48 h | 16 | 150 |
| SCC | Grete P2 & P3 | `scc-gpu` | yes | 12/48 h | 4 | 24 |
| all | Grete P1 / SCC Legacy | `jupyter` | yes | 12/48 h | 1 | 37 + 1/core |

### GPU node hardware (selected)

| Partition | Nodes | GPUs (+ MIG slices) | VRAM each | CPU | RAM/node | Cores |
| --- | --- | --- | --- | --- | --- | --- |
| `grete` | 35 / 14 / 2 | 4× A100 | 40 / 80 / 80 GiB | 2× Zen3 EPYC 7513 | 512 GiB / 1 TiB | 64 |
| `grete:shared` | +2 | 8× A100 | 80 GiB | 2× Zen2 EPYC 7662 | 1 TiB | 128 |
| `grete:interactive` | 3 | 4× A100 (`1g.10gb`, `1g.20gb`, `2g.10gb`) | 10/20 GiB | 2× Zen3 EPYC 7513 | 512 GiB | 64 |
| `grete-h100` / `:shared` | 5 | 4× H100 | 94 GiB | 2× Xeon Platinum 8468 | 1 TiB | 96 |
| `kisski` | 24 | 4× A100 | 80 GiB | 2× Zen3 EPYC 7513 | 512 GiB | 64 |
| `kisski-h100` | 8 | 4× H100 | 94 GiB | 2× Xeon Platinum 8468 | 1 TiB | 96 |
| `react` | 22 | 4× A100 | 80 GiB | 2× Zen3 EPYC 7513 | 512 GiB | 64 |
| `scc-gpu` | 1 / 23 / 6 / 2 | 4× H100 or A100 | 94 / 80 / 40 GiB | Xeon 8468 / Zen3 7513 | 512 GiB–1 TiB | 96 / 64 |
| `jupyter` | 2 / 3 / 5 | 8×V100 / 4×V100 / 4×RTX5000 | 32 / 32 / 16 GiB | Cascadelake / Skylake | 384 / 768 / 192 GiB | 48 / 40 / 32 |

### Requesting specific GPUs / CPUs

Request GPUs with `-G <type>:<count>` and refine with `-C/--constraint`:

| GPU | VRAM | `-G` value | `-C` (VRAM) options | `-C` (compute cap.) | Cap. |
| --- | --- | --- | --- | --- | --- |
| Nvidia H100 | 94 GiB | `H100` | `94gb_vram` … `10gb_vram` | `70/75/80/90cuda_arch` | 90 |
| Nvidia A100 (40 GiB) | 40 GiB | `A100` | `40gb_vram` … `10gb_vram` | `70/75/80cuda_arch` | 80 |
| Nvidia A100 (80 GiB) | 80 GiB | `A100` | `80gb_vram` … `10gb_vram` | `70/75/80cuda_arch` | 80 |
| A100 MIG `1g.10gb` | 10 GiB | `1g.10gb` | `10gb_vram` | `70/75/80cuda_arch` | 80 |
| A100 MIG `1g.20gb` | 20 GiB | `1g.20gb` | `20gb_vram`, `10gb_vram` | `70/75/80cuda_arch` | 80 |
| A100 MIG `2g.10gb` | 10 GiB | `2g.10gb` | `10gb_vram` | `70/75/80cuda_arch` | 80 |
| Nvidia V100 | 32 GiB | `V100` | `30/20/10gb_vram` | `70cuda_arch` | 70 |
| Quadro RTX 5000 | 16 GiB | `RTX5000` | — | — | 75 |

Example: `-G A100:1 --constraint=80gb_vram` for one 80 GiB A100.

### MIG slices on `grete:interactive`

`grete:interactive` splits A100s into MIG slices for development/debugging.
Request a slice like a GPU type: `-G 1g.10gb` (the `:count` is optional; one is
the current max here). The slice layout can change with cluster load — check
what a node currently offers with `scontrol show node <nodename>`. MIG slices
can't be reconfigured from a job; pick one of the offered sizes. (Note: in
PyTorch, `torch.cuda.is_available()` works on MIG slices but
`torch.cuda.get_device_name()` errors.)

---

## How to choose a partition

1. **Filter by account** — only the rows for your account type are usable.
2. **CPU vs GPU** — GPU jobs go to a `grete*` / `kisski*` / `react` / `scc-gpu`
   partition; pure-CPU jobs to `scc-cpu` / `medium` / the NHR `*96*` partitions.
3. **Whole node vs share** — need <4 GPUs, or only part of a CPU node? Use a
   `:shared` partition and request a fair slice. Need many full nodes / all GPUs?
   Use the exclusive partition (and remember it bills for whole nodes — multiples
   of 4 GPUs).
4. **Just testing / interactive tuning?** Use a `:test` CPU partition (short
   walltime, quick to start) or `grete:interactive` for a GPU/MIG slice.
5. **Match the hardware** — pick by RAM class and GPU type; use `-C` to pin a
   CPU microarchitecture, VRAM size, or compute capability when a partition is
   heterogeneous.

Source: <https://docs.hpc.gwdg.de/how_to_use/compute_partitions/>.
