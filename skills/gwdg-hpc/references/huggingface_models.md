# Hugging Face models & datasets on GWDG (incl. shared group weights)

Two recurring problems on this cluster: (1) compute nodes have no internet by
default, so downloads must happen ahead of time, and (2) the 60 GiB `$HOME`
quota fills instantly with HF checkpoints. This file covers caching, offline
use, fast downloads, and the **AG GIPP group's shared model directory** on the
SCC — plus how to wire paths so models resolve automatically.

## The two rules that prevent most pain

1. **Never let the HF cache live in `$HOME`.** Point `HF_HOME` at a personal
   location on `$PROJECT` or a workspace (lots of space, no 60 GiB / 7 M-file
   ceiling). HF stores everything (hub cache, datasets, etc.) under `HF_HOME`.
2. **Compute nodes are offline by default.** Download on a *login node* first
   (or with `-C inet` inside a job — see `slurm.md`), then run the job
   **offline** so a missing token or transient network error can't crash a
   started job:
   ```bash
   export HF_HUB_OFFLINE=1
   export TRANSFORMERS_OFFLINE=1
   ```
   Set these in the *job script* (not globally) if you also use login nodes to
   download.

## Recommended environment

Put this in your cluster shell profile (env vars in `~/.bashrc` are fine —
unlike `module load`, which we discourage there):

```bash
# Personal HF cache — NOT $HOME (too small), NOT the shared dir (keep it clean)
export HF_HOME="$PROJECT/hf"               # or a workspace path with space
export HF_HUB_ENABLE_HF_TRANSFER=1         # faster downloads (needs the hf_transfer pkg)

# Group's curated, read-only shared models (see below)
export SHARED_MODELS=/projects/scc/UGOE/UXEI/UMIN/ag_gipp/dir.project/shared/shared_model_weights
```

Then in a job add the offline switches above.

## Fast downloads (login node / transfer node)

```bash
pip install -U huggingface_hub hf_transfer
export HF_HUB_ENABLE_HF_TRANSFER=1
hf download <org>/<model>          # downloads into $HF_HOME's hub cache
# (older syntax: python -m hf download <org>/<model>)
```

Do this where there is internet: a login node, or the `gwdg-storage` transfer
node for very large pulls. To make a **self-contained** copy (the form the group
dir wants), use `snapshot_download` with an explicit `local_dir`:

```python
from huggingface_hub import snapshot_download
snapshot_download(
    repo_id="deepseek-ai/DeepSeek-V3.1-Terminus",
    local_dir=f"{SHARED_MODELS}/models--deepseek-ai--DeepSeek-V3.1-Terminus",
    local_dir_use_symlinks=False,   # real files, not links into a private cache
)
```

(`local_dir_use_symlinks` may warn as deprecated on very new `huggingface_hub`;
the intent — a flat, self-contained folder — is what matters.)

---

## The AG GIPP shared model directory (SCC)

Curated model weights shared across the group, to avoid re-downloading and
duplicating large models:

```
/projects/scc/UGOE/UXEI/UMIN/ag_gipp/dir.project/shared/shared_model_weights
```

This is for **reusable** weights only — not temporary downloads, one-off
experiments, incomplete folders, or undocumented cache dumps.

**Conventions** (follow these when adding a model):
- One directory per snapshot, named `models--<org>--<model-name>` (mirrors HF's
  cache naming), e.g. `models--meta-llama--Llama-3.1-8B-Instruct`,
  `models--Qwen--Qwen2.5-7B-Instruct`. Make variants explicit
  (`...-70B-Instruct`, `models--our-group--llama3-medical-ft-v1`, quantization, etc.).
- Each folder must be **self-contained** (no silent dependence on a private
  cache) and contain a **README** (what it is, where it came from, how to load).
- Record the exact revision/commit. Add the model to the group's model list page.
- If you add it, you're the contact person for it; don't casually modify/delete
  shared models others may depend on.

### Using a shared model (the safe way)

Load by **explicit local path with `local_files_only=True`** — this never hits
the network and never writes into the shared dir:

```python
from transformers import AutoTokenizer, AutoModelForCausalLM
import os

model_path = f"{os.environ['SHARED_MODELS']}/models--deepseek-ai--DeepSeek-V3.1-Terminus"
tok = AutoTokenizer.from_pretrained(model_path, local_files_only=True)
mdl = AutoModelForCausalLM.from_pretrained(model_path, local_files_only=True)
# some repos also need: trust_remote_code=True
```

If config/tokenizer files are missing, coordinate with whoever added the model.

---

## Wiring it up: how to make models "just resolve"

You asked whether to point `HF_HOME` at the shared dir or use the model path.
The honest tradeoff, given how the group dir is stored:

**Recommended — explicit path via `$SHARED_MODELS` (works today, stays clean).**
The shared snapshots are flat `local_dir` folders, *not* the layered HF cache
structure (`blobs/` + `snapshots/<rev>/` + `refs/`). HF only auto-resolves
`from_pretrained("org/model")` against a real **cache**, so a flat folder must be
loaded **by path**. Reference `$SHARED_MODELS/models--<org>--<model>` with
`local_files_only=True`. To remove the boilerplate, use a tiny helper:

```python
import os
def shared(repo_id: str) -> str:
    return os.path.join(os.environ["SHARED_MODELS"],
                        "models--" + repo_id.replace("/", "--"))
# AutoModelForCausalLM.from_pretrained(shared("Qwen/Qwen2.5-7B-Instruct"),
#                                      local_files_only=True)
```

**Alternative — repo-id auto-resolution via `HF_HUB_CACHE` (only if curated
read-only).** If you want bare `from_pretrained("org/model")` to find the local
copy with no path, the shared models must be stored in **HF cache layout** (i.e.
downloaded *into a cache*, not via `local_dir`). Then:

```bash
export HF_HUB_CACHE=$SHARED_MODELS   # or HF_HOME, if that whole tree is the cache
export HF_HUB_OFFLINE=1              # read-only: don't fetch/write on a cache miss
```

The catch: pointing a writable `HF_HOME`/`HF_HUB_CACHE` at the shared dir lets
any cache-miss **write junk into the curated space**, which violates the group's
"keep it self-contained / don't use it as a personal cache" rule. Only do this
if the shared dir is laid out as a cache and is read-only for most members
(maintainers curate it). Otherwise prefer the explicit-path approach.

**For your own new downloads:** keep `HF_HOME` on a *personal* `$PROJECT`/
workspace path (as in "Recommended environment" above). Download there, verify
the copy is complete and self-contained, and only then promote it into
`$SHARED_MODELS` under the naming + README conventions.

### Datasets

The same logic applies to `datasets`: its cache also lives under `HF_HOME`
(`$HF_HOME/datasets`), so keep it off `$HOME`, pre-download where there's
internet, and set `HF_DATASETS_OFFLINE=1` (alongside the offline vars) in jobs.
A shared, curated dataset directory can be referenced by explicit path the same
way as models. Mind environment conflicts — e.g. one project pinned
`datasets==4.x` while a vendored trainer pinned `datasets==2.x`; keep such
incompatible stacks in separate conda/miniforge environments.
