# Storage systems

A cluster deliberately exposes several filesystems with different performance
and persistence, instead of one unified disk. Putting data in the right place is
what makes I/O fast and keeps you within quota. The single most useful command:

```bash
show-quota          # lists the data stores for the current user, with quotas
```

(Each `uXXXXX` project account is separate and by default can't see another's
files. `$HOME`, `$WORK`, and the `.project` symlink in your home directory point
to locations the *current* user may use.)

## The data stores at a glance

| Store | Sharing | Typical limit | Purpose | Persistence |
| --- | --- | --- | --- | --- |
| `$HOME` | private | 60 GiB, 7 M files | configs, scripts, small installs | persistent, backed up |
| Job-specific (`$TMPDIR`, …) | private | — | fastest I/O *within* one job | **deleted when the job ends** |
| Workspace (`$WORK`) | private or project | 10–40 TiB, 2 M files | active data across a job series | **no backup**, expires |
| `$PROJECT` | project | 3 TiB, 7 M files | shared project data, larger installs/conda envs | persistent |
| `$COLD` | project | 12 TiB, 1 M files | data not actively used by jobs | NHR only |
| Tape | project | 8 TiB, 8000 files | archive | NHR only; not a 10-yr archive |

By default a user gets only `$HOME`. `$HOME` is small and meant for
configuration, scripts, and modest software installs — **don't run jobs out of
it**. Request a workspace (below) for job data.

## Environment variables

The login shell sets these based on your account/island (exact targets vary):

- `$HOME` — your home directory.
- `$WORK` — your scratch / workspace area (e.g. `/scratch/usr/u12345`).
- `$TMPDIR` — per-job temporary directory (e.g. `/scratch/tmp/u12345`), cleaned
  up after the job. On nodes with a local SSD this fast job-local scratch may
  also be exposed as **`$LOCAL`** — confirm with `echo $LOCAL` in the job.
- `$PROJECT` (and the `.project` symlink in `$HOME`) — project data store; the
  doc/banner sometimes calls this `$PROJECT_DIR`.
- `$COLD` — cold project store (NHR).

When unsure what is set, `echo $WORK`, `echo $PROJECT`, etc., on a login node,
or run `show-quota`.

## Job-specific (temporary) storage

Every job gets high-performance scratch directories for use *during* the job.
Use them for heavy intermediate I/O — but they are wiped when the job finishes,
so **copy results to `$HOME` or `$PROJECT` before the job ends**. Details:
<https://docs.hpc.gwdg.de/how_to_use/storage_systems/temporary_storage/>.

## Workspaces

Workspaces are additional, high-performance, *temporary* data stores you request
yourself — ideal for a series of dependent jobs that share files. They have an
expiration date and **no backups and no snapshots**; release them when done, or
they're cleaned up automatically at expiry. Move anything worth keeping to a
permanent location first. (GWDG uses the well-known
[hpc-workspace](https://github.com/holgerBerger/hpc-workspace) tooling.)

### The commands

```bash
ws_allocate -F <store> <name> <days>   # create a workspace (prints its path to stdout)
ws_list                                # your workspaces visible on this node
ws_list -l                             # which data stores are available here  ← run this first
ws_list -g                             # also show workspaces shared with you
ws_extend  -F <store> <name> <days>    # push back the expiry (limited number of times)
ws_release -F <store> <name>           # release early (add --delete-data to wipe now)
ws_restore -l                          # list restorable (released/expired) workspaces
ws_register <dir>                      # make a tree of symlinks to all your workspaces
```

### The `-F` gotcha (this trips everyone)

`ws_list` reports a special **`DONT_USE`** data store as the *default* — even
when a real one is available — so a bare `ws_allocate name 30` often fails or
lands nowhere useful. **Almost always pass `-F <store>` explicitly.** Run
`ws_list -l` first to see what the current node offers, then pick a store:

| Store | Available on | Good for | Max life (with extensions) |
| --- | --- | --- | --- |
| `ceph-ssd` | all islands | all-rounder; fast access **from every island** | 30 d → 90 d |
| `ceph-hdd` | all islands | large data; NHR test accounts | 60 d → 360 d |
| `lustre-rzg` | Grete, Emmy P3 | max performance on those islands | 30 d → 90 d |
| `lustre-mdc` | Emmy P2/P1 | max performance on those islands | 30 d → 90 d |
| `beegfs-cidbn-{hdd,ssd}` | CIDBN | CIDBN users | 30 d → 90 d |

So for GPU work on Grete, `-F lustre-rzg` is the fast choice; for something
reachable from any island, `-F ceph-ssd`. The default duration if you omit the
days is **1 day**.

```bash
# capture the path as you create it
WS=$(ws_allocate -F lustre-rzg my_run 30)   # 30-day workspace on Grete's Lustre
echo "$WS"                                  # /mnt/lustre-grete/.../u12345-my_run
```

### Tips

- **Email reminders / defaults:** `ws_allocate -F ceph-ssd -r 7 -m you@uni.de run 30`
  emails 7 days before expiry. Set defaults (duration, reminder, mail,
  groupname) in `~/.ws_user.conf` (YAML).
- **Sharing within a project:** `--group --groupname "HPC_${PROJECT_NAME}"`
  makes a workspace group-accessible — but only to members of the *same
  project*; a shared POSIX group across projects is not enough.
- **Containers:** only `ws_list` and `ws_register` work inside Apptainer /
  JupyterHPC / user namespaces — allocate from a normal shell.
- The fastest parallel filesystems (Lustre, BeeGFS) are mounted on a single
  island; for fast access from *multiple* islands at once, use `ceph-ssd`. NHR
  *test* accounts (no project stores) can use the longer-lived `ceph-hdd`.

Details: <https://docs.hpc.gwdg.de/how_to_use/storage_systems/workspaces/>.

## Project-specific stores

Most permanent storage is project-wide and shared with collaborators — agree on
a layout (per-work-package or per-user subdirectories, etc.). All files
ultimately belong to the project's PIs and their delegates, who can request
ownership/permission changes via support.

- **Software / larger installs** → `$PROJECT` (good for sizeable conda envs).
- **Cold data** (not used by running jobs) → `ceph-hdd`; for SCC that's
  `$PROJECT`, for NHR it's `$COLD`. **Not available for KISSKI.**
- **AI / ML data** → the **VAST** filesystem, which is tuned for ML workloads;
  the `$PROJECT` stores for NHR and KISSKI live here.

Per-account home/scratch filesystems (from the master table in `SKILL.md`):
NHR → home `vast-nhr`, scratch `lustre-mdc`/`lustre-grete`; SCC → home
`vast-standard`, scratch `scratch-scc`; KISSKI → `vast-kisski`; REACT →
`vast-react`.

## Quotas

`show-quota` reports usage and limits per store. Watch *both* capacity and the
**file-count** limit (e.g. 7 M files on `$HOME`) — many small files can hit the
inode limit long before the byte limit. More:
<https://docs.hpc.gwdg.de/how_to_use/storage_systems/quota/>.

## Moving data to/from non-HPC GWDG storage

GWDG also runs storage that isn't part of the cluster (GWDG Unix home / Stornext,
the Tape Archive / AHOME). These aren't mounted on regular HPC nodes. Use the
dedicated **storage transfer nodes** (`gwdg-storage.hpc.gwdg.de`, i.e.
`gwdu107-108`) to move data between HPC and non-HPC filesystems, and between
legacy/AcademicCloud usernames and HPC `uXXXXX` usernames. They mount as many
filesystems as possible (including island-specific ones, handy for cross-island
copies), need no VPN or jumphost, and run no compute jobs — only transfers and
(de)compression. Give the username explicitly when connecting
(`ssh u12345@gwdg-storage`). See:
<https://docs.hpc.gwdg.de/how_to_use/storage_systems/gwdg_storage/>.

For ordinary uploads/downloads from your own machine, use `scp`/`rsync`/`sftp`
over your SSH config (see `connecting.md`), e.g.
`rsync -av ./data/ Grete:$WORK/data/` (expand `$WORK` locally only if it's
defined there; otherwise use the explicit path).

## More

- Cluster storage map (what's mounted where, relative performance):
  <https://docs.hpc.gwdg.de/how_to_use/storage_systems/data_store_map/>
- Optimizing I/O performance:
  <https://docs.hpc.gwdg.de/how_to_use/storage_systems/optimizing_performance/>
- Data retention policy:
  <https://docs.hpc.gwdg.de/project_management/data_retention_policy/>
