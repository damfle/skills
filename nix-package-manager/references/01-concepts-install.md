# Nix 2.36 — Concepts & Installation

## Core model
Purely functional package manager: packages built by side-effect-free functions, immutable after build, stored at `/nix/store/<hash>-<name>-<version>`; hash = 160-bit truncation of SHA-256 over all build inputs, Nix32-encoded. Different versions coexist (no DLL hell); operations never overwrite shared files → atomic upgrades, rollbacks, no breakage; dependency specs are effectively complete (compilers don't search store subdirs; runtime deps recovered by scanning binaries for store-path hashes). Nixpkgs: >140k packages. NixOS: distro managing whole system config via Nix. LGPLv2.1+.

## Platforms & modes
- Supported: Linux (i686, x86_64, aarch64), macOS (x86_64, aarch64); FreeBSD also runs Nix.
- **Multi-user** (recommended): needs Linux+systemd+SELinux-disabled, or macOS. Creates build users + nix-daemon service.
- **Single-user**: for Linux without systemd or with SELinux; NOT supported on Mac; weaker sharing/isolation/security.
- macOS 15 Sequoia: `error: the user '_nixbld1' in the group 'nixbld' does not exist` → fix per NixOS/nix#10892 (no reinstall).

## Install methods
```bash
curl -L https://nixos.org/nix/install | sh                    # platform default, uses sudo
curl -L https://nixos.org/nix/install | sh -s -- --daemon     # force multi-user
curl -L https://nixos.org/nix/install | sh -s -- --no-daemon  # force single-user (also: no systemd/SELinux default)
curl -L https://nixos.org/nix/install | sh -s -- --help       # installer flags
export VERSION=2.19.2                                         # pinned: releases.nixos.org, all versions since 1.11.16, each dir has SHA-256
curl -L https://releases.nixos.org/nix/nix-$VERSION/install | sh
```
Root gives `warning: installing Nix as root is not supported by this script!`. Customization: edit downloaded script; tarball installer vars declared in `install-multi-user`. Native distro packages: nix-community/nix-installers.
Binary tarball:
```bash
pushd $(mktemp -d); export VERSION=2.19.2; export SYSTEM=x86_64-linux
curl -LO https://releases.nixos.org/nix/nix-$VERSION/nix-$VERSION-$SYSTEM.tar.xz
tar xfj nix-$VERSION-$SYSTEM.tar.xz; cd nix-$VERSION-$SYSTEM; ./install; popd
```
Single-user: `/nix` owned by invoking user; sudo creates it; without sudo: `su root; mkdir /nix; chown alice /nix`.
macOS install internals: new APFS volume for store; `/etc/synthetic.conf` line `nix`; `/etc/fstab` mount opts `rw,noauto,nobrowse` (LaunchDaemon mounts early; avoids desktop/Spotlight); FileVault → generated password stored in Keychain.

## Docker
```bash
docker run -ti docker.io/nixos/nix       # latest stable; pre-releases: ghcr.io/nixos/nix
curl -L https://hydra.nixos.org/job/nix/master/dockerImage.x86_64-linux/latest/download/1 | docker load
nix build ./\#hydraJobs.dockerImage.x86_64-linux && docker load -i ./result/image.tar.gz
nix build --file docker.nix --arg uid 1000 --arg gid 1000 --argstr uname user --argstr gname user --argstr name nix-user --out-link nix-user.tar.gz
docker load -i nix-user.tar.gz && docker run -ti nix-user    # non-root single-user image
```
Official image: `pkgs.dockerTools.buildLayeredImage` (no Dockerfile), base-less, minimal runtime deps; still usable as FROM base.

## Build from source (Meson; no mandatory extra steps)
```bash
git clone https://github.com/NixOS/nix; cd nix; meson setup build; cd build; ninja; (sudo) ninja install
```
Options: `-Dprefix=path` (default `/usr/local`, needs write perms); `-Dlibstore:store-dir=path` (default `/nix/store` — changing forfeits prebuilt Nixpkgs binaries); `-Dlocalstatedir=path` (state, default `/nix/var`).
Prereqs (best-effort; source of truth = meson.build): Meson, Ninja, GCC/Clang with C++23 (≈Clang 19/GCC 14+), pkg-config, OpenSSL, libbrotlienc+libbrotlidec, cURL, SQLite ≥3.6.19, boost ≥1.87.0, editline ≥1.14.0, libsodium, recent Bison+Flex (C++ templates/reentrancy). Optional: Boehm GC (`-Dlibexpr:gc=enabled`); libseccomp, Linux syscall filtering (`-Dlibstore:seccomp-sandboxing=disabled` to drop, not recommended); libcpuid, x86-64 microarch detection (`-Dlibutil:cpuid=disabled`). GTest+RapidCheck required unless `-Dunit-tests=false`.

## Environment variables
- `PATH` must include `prefix/bin` (Nix tools) and `~/.nix-profile/bin` (`~/.nix-profile` = symlink to current user environment). Simplest: `source prefix/etc/profile.d/nix.sh` in `~/.profile`.
- `NIX_SSL_CERT_FILE`: custom CA bundle for HTTPS-intercepting MITM proxies. Set BEFORE install (`export NIX_SSL_CERT_FILE=/etc/ssl/my-certificate-bundle.crt`, then curl|sh) and in shell profiles/rc (`/etc/bashrc`, `/etc/zshrc`). Never add export to profile first then install — installer detects existing Nix config and aborts. Unset → Nix installs its own bundle. With daemon, also `ssl-cert-file = /etc/ssl/my-certificate-bundle.crt` in `/etc/nix/nix.conf`.
- Proxy vars handled specially by installer: `http_proxy https_proxy ftp_proxy all_proxy no_proxy` (+uppercase); if set, installer creates `/etc/systemd/system/nix-daemon.service.d/override.conf` so nix-daemon inherits them.
- `NIX_REMOTE=daemon`: unprivileged users export in login scripts to route store ops to the daemon.

## Security models / multi-user mode
Two models. Single-user: one user (typically root) performs all package ops; others only use packages. Multi-user: all users may install without root; a user cannot Trojan-horse a package another uses. Mechanism: store+DB owned by privileged user (usually root); builders run under dedicated accounts `nixbld1`, `nixbld2`, …; unprivileged Nix commands forward store actions to the nix-daemon. Limitation: only root and `trusted-users` (nix.conf) can specify arbitrary binary caches — untrusted users may not get prebuilt binaries.
```bash
groupadd -r nixbld    # group nixbld: build users only, no other members; users in no other groups
for n in $(seq 1 10); do useradd -c "Nix build user $n" -d /var/empty -g nixbld -G nixbld -M -N -r -s "$(which nologin)" nixbld$n; done
# 10 users here; #build users caps concurrent builds — increase if needed. Boot scripts run: nix-daemon (as root)
chgrp nix-users /nix/var/nix/daemon-socket      # restrict Nix to group nix-users:
chmod ug=rwx,o= /nix/var/nix/daemon-socket      # blocks socket-connect to /nix/var/nix/daemon-socket/socket
```
Single-user detail: ops touching `prefix/var/nix/db` or `prefix/store` must run as their owner (root default, e.g. RPMs); personal machines: `chown` to normal user to avoid su.

## Upgrading (installs done via installer script)
Check incoming: `nix-shell -p nix -I nixpkgs=channel:nixpkgs-unstable --run "nix --version"`.
Warning: newer Nix writing the local store (nix-build / nix-store --realise) may change the DB schema; reverting may require purging the store DB.
```bash
# Linux multi-user (as root via sudo su):
nix-env --install --file '' --attr nix cacert -I nixpkgs=channel:nixpkgs-unstable   # --file URL stripped in source bundle; give nixpkgs tarball
systemctl daemon-reload; systemctl restart nix-daemon
# macOS multi-user (prefixed sudo): same nix-env command, then
sudo launchctl remove org.nixos.nix-daemon
sudo launchctl load /Library/LaunchDaemons/org.nixos.nix-daemon.plist
# Single-user, all platforms: same nix-env command, no sudo
```

## Uninstalling
```bash
# Linux multi-user:
sudo systemctl stop nix-daemon.service
sudo systemctl disable nix-daemon.socket nix-daemon.service
sudo systemctl daemon-reload
sudo rm -rf /etc/nix /etc/profile.d/nix.sh /etc/tmpfiles.d/nix-daemon.conf /nix ~/.local/share/nix ~/.local/state/nix ~/.cache/nix ~/.nix-defexpr ~/.nix-profile ~/.nix-channels ~root/.nix-channels ~root/.nix-defexpr ~root/.nix-profile ~root/.cache/nix
for i in $(seq 1 32); do sudo userdel nixbld$i; done; sudo groupdel nixbld
# leftovers to hand-edit: /etc/bash.bashrc /etc/bashrc /etc/profile /etc/zsh/zshrc /etc/zshrc
# FreeBSD:
sudo service nix-daemon stop; sudo rm -f /usr/local/etc/rc.d/nix-daemon; sudo sysrc -x nix_daemon_enable
sudo rm -rf /etc/nix /usr/local/etc/profile.d/nix.sh /nix ~/.local/share/nix ~/.local/state/nix ~/.cache/nix ~/.nix-defexpr ~/.nix-profile ~/.nix-channels ~root/.nix-channels ~root/.nix-defexpr ~root/.nix-profile ~root/.cache/nix
for i in $(seq 1 32); do sudo pw userdel nixbld$i; done; sudo pw groupdel nixbld
# (also check /usr/local/etc/bashrc, /usr/local/etc/zshrc, user dotfiles)
# macOS multi-user:
sudo mv /etc/zshrc.backup-before-nix /etc/zshrc; sudo mv /etc/bashrc.backup-before-nix /etc/bashrc; sudo mv /etc/bash.bashrc.backup-before-nix /etc/bash.bashrc
# (else edit files to drop block sourcing /nix/var/nix/profiles/default/etc/profile.d/nix-daemon.sh)
sudo launchctl unload /Library/LaunchDaemons/org.nixos.nix-daemon.plist && sudo rm /Library/LaunchDaemons/org.nixos.nix-daemon.plist
sudo launchctl unload /Library/LaunchDaemons/org.nixos.darwin-store.plist && sudo rm /Library/LaunchDaemons/org.nixos.darwin-store.plist
sudo dscl . -delete /Groups/nixbld
for u in $(sudo dscl . -list /Users | grep _nixbld); do sudo dscl . -delete /Users/$u; done
# sudo vifs: delete fstab line `UUID= /nix apfs rw,noauto,nobrowse,suid,owners` (or `LABEL=Nix\040Store /nix apfs rw,nobrowse`)
# remove `nix` line from /etc/synthetic.conf; if sole line: sudo rm /etc/synthetic.conf
sudo rm -rf /etc/nix /var/root/.nix-profile /var/root/.nix-defexpr /var/root/.nix-channels ~/.nix-profile ~/.nix-defexpr ~/.nix-channels ~/.local/share/nix ~/.local/state/nix ~/.cache/nix
sudo diskutil apfs deleteVolume /nix   # fails if unmounted dup: `diskutil list` → deleteVolume diskXsY; "in use by kernel" → reboot, delete first
# empty /nix persisting until reboot is expected (Catalina+ read-only root prevents deleting mountpoint)
# Single-user:
rm -rf /nix ~/.nix-channels ~/.nix-defexpr ~/.nix-profile ~/.local/share/nix ~/.local/state/nix ~/.cache/nix
```

## Profiles, generations, user environments
User environment = auto-generated store object (by `nix-env`) of symlinks to activated packages. Every `nix-env` op creates a new generation (`default-42-link`, `default-43-link` → user-envs); profile = symlink (`default`) to current generation; final symlink repoint is atomic on Unix → atomic upgrade/rollback (`nix-env --rollback` repoints to previous). `~/.nix-profile` → current profile; init script `/nix/etc/profile.d/nix.sh` adds `~/.nix-profile/bin` to PATH. Keep profiles under `/nix/var/nix/profiles` or they may not be GC roots; nonexistent profile auto-created on switch.
```bash
nix-env --upgrade --attr nixpkgs.some-package
nix-env --rollback
nix-env --switch-generation 43
nix-env --list-generations
nix-env --switch-profile /nix/var/nix/profiles/my-profile
nix-env --profile /nix/var/nix/profiles/other-profile --install --attr nixpkgs.subversion  # -p: per-op profile; leaves ~/.nix-profile untouched
```

## Garbage collection
`nix-env -u/-e` delete nothing — new user env just omits symlinks (rollback preserved). GC removes store paths unused by any generation of any profile. Old generations pin packages; delete them first.
```bash
nix-env --delete-generations old          # or list: 10 11 14 ; or age: 14d (current kept)
nix-store --gc                            # --print-dead / --print-live to preview
nix-collect-garbage                       # deletes packages not in use by any profile / running program
nix-collect-garbage -d                    # -d/--delete-old: old generations of ALL profiles in /nix/var/nix/profiles, then GC
```
Config: `keep-derivations` (default true), `keep-outputs` (default false) — keep-outputs=true during development for fast rebuilds.
GC roots = store paths symlinked under `/nix/var/nix/gcroots` (recursive subdirs; symlink to non-store path ignored unless that path links to a store path): `ln -s /nix/store/d718ef...-foo /nix/var/nix/gcroots/bar` → path+deps never collected.

## Binary caches & substituters
Substituter = extra store Nix draws store objects from instead of building (realisation without derivation). Binary cache = Nix store exported with `.narinfo` metadata/signature files — easy to serve over network (HTTP/S3/NixOS cache), but cannot host builds. Resolution order (e.g. `--substituters`): named caches → default caches (cache.nixos.org) → build from source.
```bash
nix-env --install --attr nixpkgs.nix-serve    # nix-serve not in Nix distro; from Nixpkgs
nix-serve -p 8080                             # serve local store over HTTP
curl http://avalon:8080/nix-cache-info        # → StoreDir: /nix/store / WantMassQuery: 1 / Priority: 30
nix-env --install --attr nixpkgs.firefox --substituters http://avalon:8080/
# permanent: nix.conf → substituters = http://avalon:8080/ https://cache.nixos.org/  (additive to defaults)
# nix copy creates nix-cache-info automatically when writing to a cache
```
SSH substituter (fetch closure from remote store; per-path: remote store → binary cache → source build):
```bash
nix-env --install --attr nixpkgs.firefox --substituters ssh://alice@avalon
nix-store --realise /nix/store/m85bxg…-firefox-34.0.5 --substituters ssh://alice@avalon  # ≈ nix-copy-closure --from alice@avalon <path>
```
No interactive passphrase: `ssh-add` key into ssh-agent. Read-only restricted account via sshd forced command:
```
Match User nix-ssh
  AllowAgentForwarding no
  AllowTcpForwarding no
  PermitTTY no
  PermitTunnel no
  X11Forwarding no
  ForceCommand nix-store --serve
Match All
```
NixOS: `nix.sshServe.enable = true; nix.sshServe.keys = [ "ssh-dss AAAAB3NzaC1k... bob@example.org" ];`

## Glossary (key terms)
- **closure**: store paths reachable from a path under *references*; `nix-store --query --requisites`. Derivation closure ≈ build deps, output closure ≈ runtime deps; deploy whole closures. **reference** = edge between store objects; **referrer** = reverse; **requisite** = reachable via chain; references form a **DAG**.
- **derivation**: pure function from store objects to store objects; runs as sandboxed OS process (reads only declared inputs, writes only declared outputs). Written as a **derivation expression** (Nix language), **instantiated** (`nix-instantiate`) into a **store derivation**. **deriver** = derivation that produced an output (`nix-store --query --deriver`). **derivation path** identifies a store derivation; **deriving path** refers to possibly-unrealised outputs — don't conflate.
- **realise/realisation**: make a path valid — substitute from a substituter, build, or delegate to remote machine (`nix-store --realise`, `nix-build`, `nix build`). **installable**: anything realisable.
- **store object**: file-system object + references + metadata; **store path** = its location (immediate child of `/nix/store`). **validity**: path exists, listed valid in **Nix database** (SQLite, `/nix/var/nix/db`), closure valid.
- **Nix Archive (NAR)**: serialisation of a store path; `nix-store --dump` / `--restore`.
- **fixed-output derivation (FOD)**: output hash fixed in advance (`outputHash`); builder may use network. **content-addressing derivation**: `__contentAddressed = true`; its outputs (and FOD outputs, derivations) are **content-addressed store objects** (path determined by contents; tamper-proof); vs **input-addressed**. Nix uses **SRI** hash format (algorithm embedded, self-describing).
- **purity**: equal derivations should yield equal outputs (assumed model; not guaranteed). **hermetic**: all inputs mechanically identifiable — sandboxing at build, pure evaluation + transitive locking/pinning at eval. **IFD** = Import From Derivation.
- **locking**: lock file maps every mutable evaluation input to an immutable ref (top-down, total); **pinning**: fixes one input (bottom-up, per-need).
- **profile**: symlink to a user environment, e.g. `/nix/var/nix/profiles/default`. **user environment**: generated store object of symlinks to active apps (by `nix-env`). **substitute**: DB-recorded command that produces a store object bypassing derivations. **experimental feature**: flag-gated via `experimental-features`. **base directory**: for a file expression = its directory; for `--expr` = cwd. `∅` = package absent in a profile generation; `ε` = derivation without version attribute.
