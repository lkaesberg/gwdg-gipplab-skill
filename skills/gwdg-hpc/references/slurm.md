# Slurm on GWDG HPC

Batch jobs are submitted with `sbatch`; interactive work uses `srun` or
`salloc`. Resources are requested with command-line flags or `#SBATCH`
directives in a job script. This is the working reference; for partition names
and hardware see `partitions.md`, and for GPU-specific recipes see the GPU
section below plus `software.md`.

## `#SBATCH` / command-line parameters

| Purpose | Flag | Notes |
| --- | --- | --- |
| Nodes | `-N <min[,max]>` | one number = exact node count |
| Tasks | `-n <tasks>` | total tasks; default one task per node |
| Tasks per node | `--ntasks-per-node=<n>` | with `-n`, acts as a per-node max |
| CPUs per task | `-c <n>` | threads per task (OpenMP); default 1 |
| Partition | `-p <name>` | comma-separate to allow several; must be one your account can use |
| Walltime | `-t <time>` | `hh:mm:ss`, `d-hh`, `d-hh:mm:ss`, `mm`, … e.g. `-t 1-12:00:00` = 1 d 12 h |
| Memory / node | `--mem=<size>` | unit `K\|M\|G\|T` (default M); exceeding it kills the job |
| Memory / CPU | `--mem-per-cpu=<size>` | mutually exclusive with `--mem` |
| Memory / GPU | `--mem-per-gpu=<size>` | mutually exclusive with `--mem` |
| GPUs | `-G <type>:<count>` | e.g. `-G A100:2`; on MIG partitions `-G 1g.10gb:1` |
| Constraint | `-C <list>` / `--constraint=<list>` | node features: CPU type, VRAM, `ssd`, `inet`; combine with `&`/`|` |
| Mail | `--mail-type=<types>` | e.g. `ALL`, `BEGIN`, `END`, `FAIL` |
| Output file | `-o <file>` | default `slurm-<jobid>.out`; `%j` = job id, `%x` = job name |
| Job name | `--job-name=<name>` | shows in `squeue`, usable in `-o` as `%x` |

## Job-script rules

```bash
#!/bin/bash
#SBATCH -p medium
#SBATCH -N 16
#SBATCH -t 06:00:00

module load openmpi
srun mybinary
```

- A shebang (`#!/bin/bash`) must be the first line.
- **All `#SBATCH` lines must be at the top**, before any command — Slurm stops
  scanning at the first non-comment, non-blank line (an `echo`, a variable
  assignment, even a `module load`).
- Use `srun` (or `mpirun`) to launch MPI ranks; for a plain serial/threaded
  program, just call it directly.
- Any scripting language works as long as the shebang and `#SBATCH` block are
  correct (bash, sh, Python, R, …).

## Job-control commands

```bash
sbatch job.sh                 # submit a batch job; prints the job id
srun <opts> <cmd>             # run now (interactive / one-off step)
salloc <opts>                 # allocate nodes for an interactive session

squeue --me                   # your queued and running jobs
squeue -j <jobid>             # one job
squeue -p <partition>         # everything in a partition
squeue --start -j <jobid>     # estimated start time
scontrol show job <jobid>     # full job detail (also works after it finishes)

scancel <jobid>               # cancel a job
scancel -i --me               # cancel all your jobs, prompting per job
scancel -9 <jobid>            # send SIGKILL instead of SIGTERM

sinfo                         # cluster/partition state overview
sinfo -p <partition> --format="%25C %A"   # cores (A/I/O/T) and node alloc/idle
```

## Walltime and QoS

Always set `-t`. If you don't, the partition's per-partition default applies.
Check a partition's defaults and ceiling:

```bash
scontrol show partition standard96s
#   ... DefaultTime=12:00:00 ... MaxTime=2-00:00:00 ...
```

Most partitions default to **12 h**, and on systems where your compute time is
limited a job that runs past 12 h and then fails is **only refunded for 12 h**
of core-hours — so request a realistic walltime plus a modest buffer. Shorter
requested runtimes also schedule faster when a partition is busy.

Check your remaining compute-time budget with **`sbalance`**.

### Short jobs — jump the queue with `--qos=2h`

For a job of **2 hours or less**, set the `2h` QoS to get a large priority boost:

```bash
#SBATCH --qos=2h
#SBATCH --time=02:00:00     # REQUIRED: must be ≤ 2:00:00 for this QoS
```

(or `--qos=2h --time=2:00:00` on the command line). Great for debugging,
smoke-tests, and interactive sessions.

But don't over-do tiny jobs: the system is tuned for performance, not
throughput, and a **walltime of at least 1 hour is recommended**. Flooding the
scheduler with many very short jobs creates prolog/epilog overhead and can get
an account temporarily suspended — combine small workloads into one job (a tool
like Jobber helps), or use a job array.

### Jobs longer than 48 h

Most partitions cap at 48 h. Beyond that you can request a per-job extension via
a support ticket (during business hours, with job ID, username, project, and
reason), or — as a last resort — apply for permanent access to a long-running
QoS (up to 96 h, with size restrictions and no refund guarantee). Before asking,
exhaust the alternatives: more parallelism, checkpointing + restartable jobs,
faster nodes, GPU acceleration, and the latest software revision. See
<https://docs.hpc.gwdg.de/how_to_use/slurm/job_runtimes_qos/>.

### Job chains (restart past the wall-time limit)

If your work is checkpoint/restart-capable, chain jobs with dependencies so a
follow-up starts only after the previous one succeeds:

```bash
jobid=$(sbatch --parsable job1.sbatch)
jobid=$(sbatch --parsable --dependency=afterok:$jobid job2.sbatch)
jobid=$(sbatch --parsable --dependency=afterok:$jobid job3.sbatch)
```

Once a follow-up script is submitted its `#SBATCH` lines are fixed; the rest runs
when the dependency is met. Other dependency types exist (see the sbatch man page).

## Shared nodes and being a good neighbour

Many partitions offer a `:shared` variant so several smaller jobs share one
node. When you request part of a node, request a *balanced* slice — grabbing
almost all the memory but few cores (or vice versa) leaves the rest of the node
unusable for everyone else. If you need most of one resource, either take a full
node, an exclusive (non-shared) partition, or request the whole node's worth.
Max walltime on shared partitions is 2 days.

Each partition has a default memory-per-core; see it with
`scontrol show partition <name>` (look at `DefMemPerCPU`). Example: on
`large96:shared`, `DefMemPerCPU=4096`, so a 10-core job is budgeted ~40 GiB
unless you override `--mem`/`--mem-per-cpu`.

```bash
#!/bin/bash
#SBATCH -p large96:shared
#SBATCH -t 1-0          # one day
#SBATCH -n 10
#SBATCH -N 1

module load python
python postprocessing.py   # non-MPI → no srun needed
```

## Interactive jobs

```bash
# A shell on a CPU node:
srun --pty -p standard96s:test -N 1 -c 4 /bin/bash
# A shell with GPUs:
srun --pty -p grete:shared -n 1 -c 32 -G A100:2 bash
# A MIG slice for light/dev GPU work:
srun --pty -p grete:interactive -G 1g.10gb /bin/bash
```

`salloc` reserves nodes and drops you into a session from which you launch steps
with `srun`. More: <https://docs.hpc.gwdg.de/how_to_use/slurm/interactive_jobs/>.

## GPU jobs

See the GPU template in `SKILL.md` and CUDA/conda/Apptainer in `software.md`.
The Slurm-side essentials:

- Request GPUs with `-G <type>:<count>` (`A100`, `H100`, `V100`, `RTX5000`, or
  MIG slices like `1g.10gb`, `1g.20gb`, `2g.10gb`).
- **Shared** GPU partitions let you take fewer than a full node; **exclusive**
  ones (`grete`, `grete-h100`) give you the whole node (4 GPUs) and **bill for
  all 4** — request multiples of 4 there.
- Prefer letting Slurm pick `--mem`/`-c` proportionally to the GPUs requested.
  Usable RAM is ~30 GiB below the nameplate figure (BIOS + ECC + ~20 GiB for the OS).
- Pin a larger A100 with `--constraint=80gb` (or `80gb_vram`), or a CUDA
  compute capability with e.g. `--constraint=80cuda_arch`. The full flag tables
  are in `partitions.md`.
- List GPU nodes: `sinfo -o "%25N  %5c  %10m  %32f  %10G %18P " | grep gpu`.
- Monitor a running job's GPUs: find the node with `squeue --me`, `ssh` to it,
  then `module load py-nvitop && nvitop`.

### Multiple single-GPU programs on one node

```bash
#!/bin/bash
#SBATCH -p grete
#SBATCH -t 12:00:00
#SBATCH -N 1

srun --exact -n1 -c 16 -G1 --mem-per-cpu 19075M ./single-gpu-program &
srun --exact -n1 -c 16 -G1 --mem-per-cpu 19075M ./single-gpu-program &
srun --exact -n1 -c 16 -G1 --mem-per-cpu 19075M ./single-gpu-program &
srun --exact -n1 -c 16 -G1 --mem-per-cpu 19075M ./single-gpu-program &
wait
```

See <https://docs.hpc.gwdg.de/how_to_use/slurm/multiple_programs_multiple_data/>.

## Job arrays (the right tool for many similar runs)

Use an array to run the same program over many inputs or parameter settings.
Slurm sets `$SLURM_ARRAY_TASK_ID` per element so each task can select its share
of the work.

```bash
#!/bin/bash
#SBATCH -p scc-cpu
#SBATCH -t 02:00:00
#SBATCH -a 1-100            # 100 tasks; %10 would cap concurrency at 10
#SBATCH -o logs/job-%A_%a.out   # %A = array job id, %a = task index

input=$(sed -n "${SLURM_ARRAY_TASK_ID}p" inputs.txt)
./process "$input"
```

More: <https://docs.hpc.gwdg.de/how_to_use/slurm/job_array/>.

## Internet access inside a job

Compute nodes have no general internet by default. Enable proxied http/https/ftp
with the `inet` constraint:

```bash
#!/bin/bash
#SBATCH -p standard96s:test
#SBATCH -N 1
#SBATCH -c 1
#SBATCH --constraint=inet

curl https://www.gwdg.de
```

If the proxy variables aren't inherited for some tool, set them yourself:

```bash
export http_proxy=http://www-cache.gwdg.de:3128
export https_proxy=http://www-cache.gwdg.de:3128
export ftp_proxy=http://www-cache.gwdg.de:3128
```

Only http/https/ftp are proxied. License-server access for commercial software
is handled via exceptions — contact support. Where it fits, download inputs on a
login node before the job, or set up an SSH tunnel through a login node.

## Further Slurm topics

Scheduling internals, resource-monitoring reports, self-resubmitting jobs, and
multiple concurrent programs per node each have their own page under
<https://docs.hpc.gwdg.de/how_to_use/slurm/>. For anything not covered here, the
upstream Slurm docs (<https://slurm.schedmd.com/>) and `man sbatch` are authoritative.
