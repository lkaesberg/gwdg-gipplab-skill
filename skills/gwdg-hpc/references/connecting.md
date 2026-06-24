# Connecting to GWDG HPC over SSH

This covers SSH config, login-node names, host keys, jumphosts, the storage
transfer nodes, and common clients (rsync, VS Code). For *which* login node a
given account should use, see the master table in `SKILL.md` and the partition
mapping in `partitions.md`.

## Login nodes: DNS names and aliases

Use the login node for the island you'll actually compute on. Other login nodes
often work (if you have access) but may mount different filesystems and match
your target hardware less well — which hurts compilation in particular.

| Island | Login node(s) | Aliases |
| --- | --- | --- |
| Emmy Phase 2 | `glogin[4-8].hpc.gwdg.de` | `glogin-p2.hpc.gwdg.de`, `glogin.hpc.gwdg.de`, (`glogin.hlrn.de`, `glogin[4-8].hlrn.de` — **deprecated**) |
| Emmy Phase 3 | `glogin[11-13].hpc.gwdg.de` | `glogin-p3.hpc.gwdg.de` |
| Grete (all GPU phases) | `glogin[9-10].hpc.gwdg.de` | `glogin-gpu.hpc.gwdg.de` |
| SCC Legacy | `gwdu[101-102].hpc.gwdg.de` | `login-mdc.hpc.gwdg.de`, `login-mdc[1-2].hpc.gwdg.de` |
| Storage / transfer | `gwdu[107-108].hpc.gwdg.de` | `gwdg-storage.hpc.gwdg.de` |
| CIDBN (restricted) | `login-dbn[01-02].hpc.gwdg.de` | `login-dbn.hpc.gwdg.de` |
| FG / SOE (restricted) | `ngs01.hpc.gwdg.de` | — |

Quick guidance:
- **SCC CPU jobs →** `glogin-p3` (the `scc-cpu` partition is on Emmy Phase 3).
- **Any GPU work (NHR/KISSKI/REACT/SCC) →** `glogin-gpu`. GPU software modules
  are frequently invisible elsewhere.
- **Storage/transfer nodes** (`gwdg-storage`) are for moving data only — no
  Slurm jobs, no compute beyond (de)compression. They mount as many filesystems
  as possible, including island-specific ones, which makes them ideal for
  cross-island and cross-username transfers. No VPN or jumphost needed.

## SSH key fingerprints (verify on first connect)

All login nodes and jumphosts (`gwdu101-102`, `gwdu107-108`, `login-dbn01-02`,
`glogin1-13`, `ngs01`) share these host-key fingerprints:

- ed25519: `SHA256:PPK0aO2QZ/k4duUx18Pp5AOKG/gFEBHgw/bl8vg9oJk`
- rsa: `SHA256:EJyZLROEobVuCm2hSeEhcAIEB80PbZ85U4u4XNnvM4k`

These are checksums, not the keys themselves — never paste them into
`known_hosts`. If a host key *changes* and SSH refuses to connect, remove the
stale entry: `ssh-keygen -R glogin.hpc.gwdg.de` (repeat for any aliases you've
used, e.g. `glogin9.hpc.gwdg.de`).

## Config file location

- Linux: `~/.ssh/config`
- macOS: `~/.ssh/config`
- Windows: `%USERPROFILE%\.ssh\config` (e.g. `C:\Users\<you>\.ssh\config`)

SSH parses the config top-down, first-match-wins per option: for a given `Host`,
the *first* time an option appears is the value used; options not yet set can
still be filled in by later matching blocks. If `Hostname` is omitted, the
`Host` value (`%h`) is used.

## Simple config (copy, then set your username and key path)

```sshconfig
# ── NHR + SCC: Emmy (CPU) and Grete (GPU) ──
Host Emmy
	Hostname glogin.hpc.gwdg.de
	User u12345
	IdentityFile ~/.ssh/id_ed25519

Host Emmy-p2
	Hostname glogin-p2.hpc.gwdg.de
	User u12345
	IdentityFile ~/.ssh/id_ed25519

Host Emmy-p3
	Hostname glogin-p3.hpc.gwdg.de
	User u12345
	IdentityFile ~/.ssh/id_ed25519

Host Grete
	Hostname glogin-gpu.hpc.gwdg.de
	User u12345
	IdentityFile ~/.ssh/id_ed25519
```

```sshconfig
# ── KISSKI (GPU login only) ──
Host KISSKI
	Hostname glogin-gpu.hpc.gwdg.de
	User u56789
	IdentityFile ~/.ssh/id_ed25519
```

```sshconfig
# ── Legacy SCC (needs a jumphost from outside GÖNET) ──
Host jumphost
	Hostname glogin.hpc.gwdg.de
	User jdoe1
	IdentityFile ~/.ssh/id_ed25519

Host SCC-legacy
	Hostname login-mdc.hpc.gwdg.de
	User jdoe1
	IdentityFile ~/.ssh/id_ed25519
	ProxyJump jumphost
```

You can drop the `jumphost` block and the `ProxyJump` line if you always connect
from inside GÖNET (the Göttingen campus network) or over VPN.

```sshconfig
# ── Storage / transfer nodes (give the username on the command line) ──
Host gwdg-storage
	Hostname gwdg-storage.hpc.gwdg.de
	IdentityFile ~/.ssh/id_ed25519
```

No username is set above on purpose: a common use is moving data *between*
usernames, so specify it per connection, e.g. `ssh jdoe1@gwdg-storage` or
`ssh u56789@gwdg-storage`.

## Advanced config (wildcards + jumphosts for restricted islands)

```sshconfig
# NHR, SCC Project-Portal, and KISSKI users
Host glogin*
	Hostname %h.hpc.gwdg.de
	User u12345
	IdentityFile ~/.ssh/id_ed25519

# Storage nodes (remember to give your username when connecting)
Host gwdg-storage gwdu107 gwdu108
	Hostname %h.hpc.gwdg.de
	IdentityFile ~/.ssh/id_ed25519

# Main login nodes as jumphosts into restricted islands
Host jumphost
	Hostname glogin.hpc.gwdg.de
	User u12345
	IdentityFile ~/.ssh/id_ed25519

# Legacy SCC login nodes
Host gwdu101 gwdu102 login-mdc*
	Hostname %h.hpc.gwdg.de
	User u12345
	IdentityFile ~/.ssh/id_ed25519
	ProxyJump jumphost

# CIDBN (restricted)
Host login-dbn*
	Hostname %h.hpc.gwdg.de
	User u23456
	IdentityFile ~/.ssh/id_ed25519
	ProxyJump jumphost

# FG / Söding (restricted)
Host ngs01
	Hostname ngs01.hpc.gwdg.de
	User u34567
	IdentityFile ~/.ssh/id_ed25519
	ProxyJump jumphost
```

A trick for users with **multiple project accounts** on the same host: define
per-project aliases that only set `User`, then a shared block for the hostname
and key.

```sshconfig
Host myNHRproject1
	User u10123
Host myNHRproject2
	User u10456
Host NHR myNHRproject1 myNHRproject2
	Hostname glogin.hpc.gwdg.de
	IdentityFile ~/.ssh/id_ed25519
```

`ssh myNHRproject1` and `ssh myNHRproject2` now log in as different users on the
same Emmy login node.

## Logging in (manual forms, useful for troubleshooting)

```bash
# With a config entry:
ssh Emmy-p3
ssh Grete

# Without one:
ssh u12345@glogin-p3.hpc.gwdg.de -i ~/.ssh/id_ed25519
ssh u12345@glogin-gpu.hpc.gwdg.de -i ~/.ssh/id_ed25519

# Legacy SCC via jumphost, no config entry:
ssh u12345@login-mdc.hpc.gwdg.de -i ~/.ssh/id_ed25519 -J u12345@glogin.hpc.gwdg.de
# Older clients that lack -J:
ssh u12345@login-mdc.hpc.gwdg.de -i ~/.ssh/id_ed25519 \
    -o ProxyCommand="ssh -i ~/.ssh/id_rsa -W %h:%p u12345@glogin.hpc.gwdg.de"
```

When a jumphost is involved you may be prompted for your key passphrase twice
(once for the jumphost, once for the target).

On a successful login the banner shows the current node, the partitions you can
use with live busy/idle counts, and the support address. The shell also sets
helpful variables — e.g. `$PROJECT_DIR`, `$WORK`, `$TMPDIR` — depending on the
node and account.

## Logging in to a *specific* node

Reconnecting to a `tmux`/`screen` session, an IDE's remote session, a
group-dedicated login node, or particular hardware requires hitting the same
node again. With per-node aliases configured, `ssh glogin11` (etc.) targets that
exact node rather than a round-robin alias.

## Clients beyond the terminal

The same `~/.ssh/config` is read by `scp`, `sftp`, `rsync`, and editors like VS
Code (Remote-SSH), so a host alias such as `Grete` works everywhere. Examples:

```bash
rsync -av --progress ./data/ Grete:/scratch/usr/u12345/data/
scp results.tar.gz Emmy-p3:~/
```

For VS Code Remote-SSH, point it at an alias (e.g. `Grete`). Note that a remote
IDE session pins to one login node — reconnect to that same node to resume.

## Troubleshooting pointers

- Host-key mismatch → `ssh-keygen -R <hostname>` then reconnect and re-verify
  against the fingerprints above.
- Permission denied → confirm you're using the **project-specific `uXXXXX`
  username** (not your AcademicID), that the correct public key is uploaded in
  the Project Portal, and that the matching private key is offered (`-i`).
- Can't reach `login-mdc` / `gwdu101-102` from off-campus → you need the
  jumphost or VPN (see above).
- More detail and Windows GUI clients: <https://docs.hpc.gwdg.de/start_here/connecting/>
  (see "SSH Troubleshooting" and "GUI clients for MS Windows").
