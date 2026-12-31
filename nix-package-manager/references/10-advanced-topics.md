# Nix 2.36 — Advanced Topics: build tuning, hooks, distributed builds, eval profiler

Distilled from `/tmp/nix-manual/bundles/07-advanced-topics.md`
(chapters: cores-vs-jobs, diff-hook, distributed-builds, eval-profiler,
post-build-hook). The build/post-build/pre-build hook config entries are
documented in `nix.conf` (bundle `06-config-env.md`), and daemon
socket-activation notes come from `nix daemon` / `nix store roots-daemon`
(bundle `05a/05b-new-cli`). All exact env var names are preserved.

---

## 1. Tuning `cores` vs `max-jobs`

Two settings control CPU utilization on a builder:

- **`max-jobs`** — how many *separate derivations* build at the same time.
  `max-jobs = 0` ⇒ local machine does **no builds**, but still substitutes
  from binary caches and forwards to remote builders.
- **`cores`** — how many cores *each derivation* is suggested to use
  (analogous to `make -j`). Sets the value of **`NIX_BUILD_CORES`**:
  `NIX_BUILD_CORES = cores`, except `cores = 0` ⇒ `NIX_BUILD_CORES` = all
  cores of the machine.

Maximum consumed cores = `max-jobs × NIX_BUILD_CORES`.

Examples on a 24-core machine:

| `max-jobs` | `cores` | `NIX_BUILD_CORES` | Max processes | Result |
|---|---|---|---|---|
| 1 | 24 | 24 | 24 | One build at a time, full machine per build; undersold if a job can't use 24 cores |
| 4 | 6 | 6 | 24 | Four parallel builds, 6 cores each |
| 12 | 6 | 6 | 72 | **Oversold**: context-switch degradation if all 12 use 6 cores |
| 24 | 1 | 1 | 24 | Never oversold; multi-core builds very slow |
| 24 | 0 | 24 | 576 | Very likely oversold / heavy context switching |

Balance is workload/hardware specific. It is up to each derivation's build
script to *respect* `NIX_BUILD_CORES`; Nix only suggests.

---

## 2. `diff-hook` — verifying build reproducibility

`nix.conf`:

```
diff-hook = /etc/nix/my-diff-hook
run-diff-hook = true
```

`/etc/nix/my-diff-hook` (executable):

```sh
#!/bin/sh
exec >&2
echo "For derivation $3:"
/run/current-system/sw/bin/diff -r "$1" "$2"
```

Hook arguments: `$1` = first (previously built) store path, `$2` = the
newly built / check copy, `$3` = the derivation (`.drv`) being compared.

Key semantics:
- The hook is executed **only when results differ**; it is not used to
  determine equality.
- Runs as the same user and group who ran the build, but has **no write
  access** to the store path just built.

Test fixture (`deterministic.nix`): two `runCommand`s, `stable`
(`touch $out`) and `unstable` (`echo $RANDOM > $out`).

## 3. Spot-checking determinism with `--check`

`--check` re-runs a build for a derivation **already built on this system**
and compares outputs:

- Deterministic ⇒ exit code **0** (`checking outputs of '…drv'…`).
- Non-deterministic ⇒ exit code **1**, error:
  `derivation '…' may not be deterministic: output '…' differs`
  (the diff itself lands in the nix-daemon log via the diff-hook).
- `--check --keep-failed` keeps the second build's output at a special
  **`<store-path>.check`** path, and the error message shows
  `output '/nix/store/…-unstable' differs from '/nix/store/…-unstable.check'`.
- **GC caveat:** `.check` paths are *not* protected against garbage
  collection; deleted on next GC; only guaranteed alive for the duration of
  the `diff-hook` execution. Automated tooling must handle a missing check
  path (or use the diff-hook).
- If the derivation was not built yet:
  `error: some outputs of '…drv' are not valid, so checking is not possible`
  ⇒ build once without `--check`, then retry with it.

---

## 4. Remote (distributed) builds over SSH

A local Nix can forward builds to remote machines (parallelism +
cross-platform, e.g. `aarch64-darwin` builds from an `i686-linux` host are
auto-forwarded to a matching machine if available).

Remote machine requirements:
- Nix installed.
- SSH server running (`sshd`), reachable from the local machine.
- Local machine's **public SSH key** in `/etc/ssh/authorized_keys.d/` on the remote.
- The SSH user is in `trusted-users` in the remote's `nix.conf`.

Connectivity test:

```console
$ nix store info --store ssh://username@mac
$ nix store info --store ssh://username@mac?ssh-key=/home/alice/my-key
```

- The key must have **no passphrase** (builds are non-interactive).
  Alternative: pre-load identities into `ssh-agent` / `gpg-agent`.
- Multi-user installs: builds run by the **Nix daemon** (usually root); the
  daemon cannot prompt for passphrases, and the daemon's user must itself
  have SSH access to the builder — verify with `sudo su` then `ssh mac`.
  Root identity files: `/root/.ssh/` (Linux), `/var/root/.ssh` (macOS).
- Error `bash: nix: command not found` / `cannot connect to 'mac'` ⇒ Nix is
  missing from the `PATH` of non-interactive login shells on the remote.
- `NIX_SSHOPTS` env var: extra options passed to `ssh` on the command line
  (e.g. `-o ProxyCommand="ssh -W %h:%p …"`; parsing is shell-consistent since 2.26).

Specifying builders (`;` or newline separates machines; each entry names the
store URI and its supported system):

```console
$ nix build --impure \
    --expr '(with import <nixpkgs> { system = "aarch64-darwin"; }; runCommand "foo" {} "uname > $out")' \
    --builders 'ssh://mac aarch64-darwin'
[1/0/1 built, 0.0 MiB DL] building foo on ssh://mac
```

```
# command line or nix.conf
builders = ssh://mac aarch64-darwin ; ssh://beastie x86_64-freebsd
builders = @/etc/nix/machines      # include list from file (this is the default)
```

Restart the `nix-daemon` after `nix.conf` changes.

## 5. Build hook program (`build-hook` setting)

From `nix.conf`:

- **`build-hook`** — path to the helper program that executes remote builds.
  Nix communicates with the build hook **over `stdio` using a custom
  protocol** to request builds the daemon cannot perform directly.
  Default: **`nix __build-remote`** (the internal binary implementing the
  SSH-based remote builds). Manual warns: *change this only if you really
  know what you're doing.* The stdio protocol itself is not publicly
  documented in 2.36 — the `ssh://` URI machinery is the reference
  implementation.
- **`build-hook-kill-timeout`** — milliseconds to wait for build hooks to
  exit on interrupt before `SIGKILL` (default `500`).

Unlike the post-build hook, the build hook is **not** passed store paths via
environment variables; its interface is the stdio protocol (plus
`NIX_SSHOPTS` influencing the built-in remote builder's ssh invocations).

## 6. `pre-build-hook`

Path to a program that can set extra derivation-specific settings for the
system — things not captured by the derivation model and too
host-variable to hard-code. It is passed the **derivation path** as
argument and, if sandboxes are enabled, the **sandbox directory**. It can
modify the sandbox and emit commands on stdout. Recognized commands:

- `extra-sandbox-paths` — list of files/dirs to add to the sandbox for this
  build; one entry per line, terminated by an empty line; same entry format
  as `sandbox-paths`.

## 7. `post-build-hook` — signing & uploading every build

### 7.1 Semantics (from `nix.conf`)

Setting: `post-build-hook = <program>`.
- Only settable in the **global `nix.conf`**, or on the command line by
  trusted users.
- With `nix-daemon` (multi-user): daemon executes the hook **as root**;
  without the daemon it runs as the user executing nix-build.
- Runs **after each executed build** (including evaluation-time builds);
  **does not run for substituted paths**.
- Hook output always goes to the user's terminal.
- Executes **synchronously**: blocks other builds while it runs; if the hook
  fails, the build itself succeeds but **no further builds execute** (build
  loop exits).

### 7.2 Environment variables the hook receives

The program is executed with **no arguments**; it receives (only) these env
vars:

| Variable | Meaning | Example |
|---|---|---|
| `DRV_PATH` | The derivation of the built paths | `/nix/store/5nihn1a7…-bash-4.4-p23.drv` |
| `OUT_PATHS` | Output paths of the built derivation, **space-separated** | `/nix/store/l88brggg…-bash-4.4-p23-dev /nix/store/vch71bhy…-bash-4.4-p23-doc …` |

Notes: store paths are guaranteed by Nix **not to contain spaces**, but may
contain glob characters ⇒ disable globbing (`set -f`) and rely on word
splitting for `$OUT_PATHS`.

### 7.3 Tutorial: auto-upload to an S3 binary cache

Prerequisites: an S3-compatible binary cache configured as substituter;
`root`'s default AWS profile can upload to the bucket.

**Signing key setup:**

```console
# nix-store --generate-binary-cache-key example-nix-cache-1 /etc/nix/key.private /etc/nix/key.public
# cat /etc/nix/key.public
example-nix-cache-1:1/cKDz3QCCOmwcztD2eV6Coggp6rqc9DGjWv7C0G+rM=
```

`nix.conf` on every machine accessing the cache:

```
substituters = https://cache.nixos.org/ s3://example-nix-cache
trusted-public-keys = cache.nixos.org-1:6NCHdD59X431o0gWypbMrAURkbJ16ZPMQFGspcDShjY= example-nix-cache-1:1/cKDz3QCCOmwcztD2eV6Coggp6rqc9DGjWv7C0G+rM=
```

On building machines (paths must be signed with the private key):

```
secret-key-files = /etc/nix/key.private
```

(restart `nix-daemon` afterwards).

**Hook script** `/etc/nix/upload-to-cache.sh`:

```sh
#!/bin/sh

set -eu
set -f # disable globbing
export IFS=' '

echo "Uploading paths" $OUT_PATHS
exec nix copy --to "s3://example-nix-cache" $OUT_PATHS
```

Make executable: `chmod +x /etc/nix/upload-to-cache.sh`. To also upload the
`.drv`, `$DRV_PATH` is defined and works like `$OUT_PATHS`.

**Update config** `/etc/nix/nix.conf`:

```
post-build-hook = /etc/nix/upload-to-cache.sh
```

then restart `nix-daemon`.

**Testing:**

```console
$ nix-build --expr '(import <nixpkgs> {}).writeText "example" (builtins.toString builtins.currentTime)'
… running post-build-hook '…/post-hook.sh'…
post-build-hook: Signing paths /nix/store/ibcyipq5…-example
post-build-hook: Uploading paths /nix/store/ibcyipq5…-example
$ rm ./result
$ nix-store --delete /nix/store/ibcyipq5…-example
$ nix-store --realise /nix/store/ibcyipq5…-example   # substitutes from s3://example-nix-cache
```

(Signing of the build result happens automatically because of
`secret-key-files`; the hook only uploads.)

**Implementation caveats:** the hook blocks the build loop and the loop
exits when the hook fails ⇒ slow/unreliable internet makes Nix slow or
unusable. More advanced setups pass `$OUT_PATHS`/`$DRV_PATH` to a user
daemon or queue and process them outside the build loop.

---

## 8. Eval profiler

Nix's evaluator supports stack-sampling profiling compatible with
`flamegraph.pl`; enable via the `eval-profiler` setting (mode
`flamegraph` — folded format, one line per stack):

```console
$ nix-instantiate "<nixpkgs>" -A hello --eval-profiler flamegraph
```

Related settings:
- `eval-profile-file` — where the profile is saved (default `nix.profile`
  in the current working directory).
- `eval-profiler-frequency` — sampling rate in Hz (default `99`; `0` =
  sample after *every* function call).
- `eval-profiler` — default `disabled`.

Consume directly with flamegraph:

```console
$ flamegraph.pl nix.profile > flamegraph.svg
```

Profile line info = call-site position + called function name (when
available), e.g.:

```
/nix/store/2q71fdvr…-source/pkgs/top-level/default.nix:167:5:primop import
```

means the `import` primop was called at `…/default.nix:167:5`.

---

## 9. Nix daemon, socket path & systemd socket activation

From `nix daemon` (and `nix store roots-daemon`):

- The daemon is required for multi-user Nix; runs builds/store operations on
  behalf of unprivileged users. Normally managed by **systemd** (Linux) or
  **launchctl** (macOS); `nix daemon` does **not** fork into the background.
- Unless `--stdio` is used, it listens on a Unix domain socket resolved in
  this order:
  1. `--socket-path` flag;
  2. `NIX_DAEMON_SOCKET_PATH` env var (default: `daemon-socket/socket`
     within the state directory, e.g. `/nix/var/nix/daemon-socket/socket`);
  3. `daemon-socket/socket` in the *per-store* state directory (Local Store,
     Local Daemon Store, Experimental SSH Store with mounted filesystem each
     have one; other store types use global `NIX_STATE_DIR`).
- **systemd socket-based activation** via the `nix-daemon.socket` unit
  shipped with Nix; supports multiple listen addresses, e.g.:

  ```ini
  [Socket]
  ListenStream=/nix/var/nix/daemon-socket/socket
  ListenStream=/nix/var/nix/daemon-socket/socket-2
  ```

  If the unit is named differently (e.g. `nix-daemon-ci.socket`), set
  `FileDescriptorName=nix-daemon.socket` so Nix identifies which fds to use.
- `nix store roots-daemon` supports systemd socket activation the same way.
- Trust flags for running the daemon manually: `--default-trust`,
  `--force-trusted`, `--force-untrusted`.
