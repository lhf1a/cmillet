# cmillet (clean-millet)

Clean-room Linux 6.18 GKI kernel implementation of Xiaomi HyperOS Millet
background process freezer monitoring (`NETLINK_MILLET`, protocol 31).

Repository: <https://github.com/lhf1a/cmillet>

## Architecture

Uses only upstream Android GKI Vendor Hooks (`android_vh_binder_*`,
`android_vh_do_send_sig_info`) and standard Netfilter (`NF_INET_LOCAL_IN`)
without modifying core kernel drivers (`binder.c`, `signal.c`, `net/`):

- `kernel/include/millet.h`: Wire-compatible Netlink ABI for HyperOS 4
  (`libmillet_comm.so`, `millet_monitor`, `GreezeManagerServiceNative`).
- `kernel/millet_core.c`: Netlink protocol 31 socket, loopback handshake,
  lock-safe async TX ring buffer (`system_highpri_wq`), and `/proc/millet_stat`.
- `kernel/millet_binder.c`: Frozen-target Binder transaction/reply reporting
  (`BINDER_TYPE`) and `nQueryBinder` busy-state queries (`BINDER_ST_TYPE`).
- `kernel/millet_sig.c`: Frozen-target wake/termination signal reporting (`SIG_TYPE`).
- `kernel/millet_pkg.c`: Concerned-UID list management and Netfilter incoming
  packet wakeup reporting (`PKG_TYPE`) with per-UID rate limiting.
- `kernel/millet_hs.c`: Handshake / `nLoopOnce` loopback handler (`HANDSHK_TYPE`).

## Kernel Integration

Clone or symlink this repository as `Millet/` at the kernel source root
(with `drivers/millet -> ../Millet/kernel`):

```sh
git clone https://github.com/lhf1a/cmillet.git Millet
```

Disabled by default (`CONFIG_MILLET=n`). Enable via `m2392_millet.config`
(`CONFIG_MILLET=y`) when building HyperOS full images.
