# Software: modules, CUDA, conda, containers

Software is exposed through the **Lmod** module system — "loading a module" just
makes a program (and its libraries/man pages) visible by editing environment
variables, fully reversibly. Multiple versions coexist; you pick what you need
per shell or per job.

## Module commands

```bash
module avail               # everything loadable right now
module avail STRING        # filter names by STRING
module spider STRING       # search ALL modules, including ones hidden behind deps
module spider NAME/VERSION # what must be loaded first to expose this version
module load NAME           # load the default version
module load NAME/VERSION   # load a specific version
module unload NAME
module switch A/1 B/2       # swap one module for another
module list                # currently loaded
module purge               # unload everything
module help NAME           # module's help text
module whatis NAME         # one-line description
module show NAME           # exactly which env vars it changes
```

Omitting `/VERSION` uses the default — but note the **default can shift** once
other modules are loaded (loading a particular compiler or MPI narrows the
visible/default versions of dependent modules).

**Don't put `module load` lines in `~/.bashrc`.** A module available on one
island may be absent or load differently on another, which produces confusing,
node-dependent failures. Load modules interactively, or inside job scripts.

## The hierarchical module system

The module tree is hierarchical: some modules appear only after a prerequisite
(a compiler, an MPI, a CUDA) is loaded. So `module avail` right after login does
*not* show everything — load the toolchain first, then look again, or use
`module spider` to search across the whole tree. Example: Intel-OneAPI-compiled
modules in `gwdg-lmod`/`nhr-lmod` are hidden until `intel-oneapi-compilers` is loaded.

## Software stacks

Different islands default to different stacks; the cluster-wide default is
`gwdg-lmod`.

| Stack | Module system | Notes |
| --- | --- | --- |
| `gwdg-lmod` | Lmod (lua) | the current default stack |
| `nhr-lmod` | Lmod (lua) | NHR stack |
| `scc-lmod` | Lmod (lua) | SCC stack |
| `hlrn-tmod` | Environment Modules (Tcl) | legacy HLRN stack |

Lists of what's in each stack:
<https://docs.hpc.gwdg.de/software_stacks/list_of_modules/>.

## CUDA and GPU libraries

CUDA is hierarchical — load a compiler first:

```bash
module load gcc cuda          # gcc BEFORE cuda; default cuda is 12.6.2
module load gcc/<v> cuda/<v>  # specific versions
module spider cuda            # list cuda versions
module spider cuda/<version>  # which gcc that cuda needs
```

Other GPU software:
- **Nvidia HPC SDK 23.3** (Nvidia compiler + HPC-X OpenMPI + libs):
  `nvhpc/23.3`, `nvhpc-byo-compiler/23.3`, `nvhpc-hpcx/23.3`, `nvhpc-nompi/23.3`.
- **CUDA-enabled MPI**: HPC-X OpenMPI via `nvhpc-hpcx/23.3`; OpenMPI 3.1.5 via
  `nvhpc/23.3`; Mellanox-OFED OpenMPI via `openmpi-mofed/4.1.5a1`. NCCL, NVSHMEM,
  and OpenMPI 4.0.5 ship inside the HPC SDK.
- **Monitoring**: `module load py-nvitop && nvitop` (run it on the node your job
  is on — find it with `squeue --me`, then `ssh` there).

## Conda / Mamba (miniforge3)

Conda/Mamba are provided as **miniforge3**. Typical pattern in a GPU job:

```bash
module load miniforge3 gcc cuda
source activate my-env        # activate your environment
python -u train.py
```

Put larger environments on `$PROJECT` rather than `$HOME` (the 60 GiB home quota
and its 7 M-file limit fill quickly with conda envs). Setup details:
<https://docs.hpc.gwdg.de/software_stacks/compilers_interpreters/python/>. For
running Hugging Face models/datasets (cache placement, offline use on compute
nodes, fast downloads, shared group weights), see `huggingface_models.md`.

## Apptainer / Singularity containers

Apptainer can inject the Nvidia driver + libraries into a container with the
`--nv` flag:

```bash
#!/bin/bash
#SBATCH -p grete:shared
#SBATCH -G A100:1
#SBATCH -c 4

module load apptainer/<v> gcc/<gccv> cuda/<cudav>
apptainer exec --nv --bind /scratch FOO.sif python run.py
```

Bind the filesystems your job needs (e.g. `--bind /scratch`). Docs:
<https://docs.hpc.gwdg.de/software_stacks/list_of_modules/apptainer/> and
<https://apptainer.org/docs/user/1.3/gpu.html>.

## Compiling and linking against module-provided libraries

Loading a module sets variables like `PATH`, `LIBRARY_PATH`, `LD_LIBRARY_PATH`,
`PKG_CONFIG_PATH`, `LD_RUNPATH`. Inspect them with `module show NAME/VERSION`.
Gotchas:
- **CMake** searches for libraries its own way and doesn't always honour these
  variables — you may need to pass paths explicitly (check the package's build docs).
- Some libraries provide config tools (e.g. NetCDF's `nc-config`/`nf-config`);
  good build systems use them, and the module just needs to put them on `PATH`.
- A library that linked fine but isn't found at *runtime* usually means
  overlinking — burn the library path into the executable (RPATH) rather than
  re-loading the module, since many modules have no runtime effect. See the
  NetCDF/HDF5 linking notes:
  <https://docs.hpc.gwdg.de/software_stacks/applications/netcdf/linking_with_the_netcdf_library/>.

Compile on a login node that matches your target island, or compile inside a job
on the compute node itself. Compilers default either to the host's exact CPU
(can crash on a different compute node) or to a generic baseline (slow) — so
match the architecture or set it explicitly (see the `-C` arch flags in
`partitions.md`).

## Spack and your own modules

For building software not in the stacks, Spack is available:
<https://docs.hpc.gwdg.de/software_stacks/spack/>. To expose your own
modulefiles, add their directory to the search path:

```bash
module use   DIRECTORY     # prepend to MODULEPATH
module use -a DIRECTORY    # append instead
module unuse DIRECTORY     # remove it
```

`MODULEPATH` order matters: earlier directories print first in `module avail`
and win default-version ties. Writing modulefiles is easiest by copying an
existing one as a template (Lua for the Lmod stacks, Tcl for `hlrn-tmod`). See:
<https://docs.hpc.gwdg.de/software_stacks/module_basics/>.
