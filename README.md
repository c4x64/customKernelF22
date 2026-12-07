# customKernelF22 — Samsung Galaxy F22 (SM-E225F)

Working kernel for `f22` / `SM-E225F` (MediaTek MT6768, arm64), based on the
**F22 vendor** Lineage kernel:

- Upstream: `samsung-mt6768-aosp/android_kernel_samsung_mt6768`, branch `lineage-24.0`
- Linux **4.14.357-openela**
- Device config: `arch/arm64/configs/mt6768-unifiedk414_lineage_defconfig`
  plus `arch/arm64/configs/f22.config`
- `TARGET_DEVICE=f22`, `BOARD_HAVE_MTK_FM`, MTK vendor hooks intact

The base snapshot was imported through a GitHub Actions job because the local
network cannot complete large `git push` uploads (git and release-asset uploads
both abort). The source tree is complete; only the upstream commit graph is not
carried over (the import is one snapshot commit).

## Applying device config

Lineage merges the device fragment after the defconfig:

```sh
make O=out ARCH=arm64 mt6768-unifiedk414_lineage_defconfig
ARCH=arm64 scripts/kconfig/merge_config.sh -m -O out out/.config arch/arm64/configs/f22.config
make O=out ARCH=arm64 olddefconfig
```

CI (`build-kernel.yml`) does this and builds `Image` with ZyC clang 14
(`r416183b` equivalent) on `ubuntu-22.04`.

## Changes in this tree

Each change is an isolated commit; revert with `git revert <sha>`.

### 1. BPF 5.15 backport — `f7d28f0`

Full eBPF subsystem port from the reference branch
`yuksk-cyber/android_kernel_samsung_mt6768` → `bpf-5.15-legion`
(commit `3921bf8`, applied over its 5.10 parent `65d547b`).

53 files: `kernel/bpf/*`, `include/linux/bpf*`, `include/uapi/linux/bpf*`,
`kernel/trace/bpf_trace.c`, `net/core/filter.c`, arm64 JIT, BTF core, and the
support headers the subsystem needs. `scripts/kconfig/*` churn from the
reference commit was intentionally not carried over.

The base already had the 5.10-level backport (`bpf_iter`, ringbuf,
local storage); this commit brings it to the 5.15 helper/map set used by
Android's `bpfloader`.

### 2. SukiSU-Ultra root — `2357fd7`

- `drivers/kernelsu/`: SukiSU-Ultra **builtin** branch @ `4bec532`
  (non-GKI, manual hooks; not the GKI main branch)
- `drivers/Makefile`, `drivers/Kconfig`: wire `CONFIG_KSU`
- `fs/read_write.c`: `ksu_handle_vfs_read()` hook (init.rc proxy) — new block
- defconfig: `CONFIG_KSU=y`, `CONFIG_KSU_FEATURE_ADBROOT=y`, `CONFIG_KPROBES=y`

The base kernel already carried the other manual-hook call sites with matching
SukiSU signatures and they were left untouched:

- `fs/exec.c` — `ksu_handle_execveat()` (execve, compat execve)
- `fs/open.c` — `ksu_handle_faccessat()`
- `fs/stat.c` — `ksu_handle_stat()` (newfstatat, fstatat64)
- `drivers/input/input.c` — `ksu_handle_input_handle_event()`
- `kernel/reboot.c` — `ksu_handle_sys_reboot()`

### 3. Samsung security flags

The Lineage base is already stripped:

- `CONFIG_SECURITY_DEFEX` has no Kconfig definition; existing
  `# CONFIG_SECURITY_DEFEX is not set` lines are inert.
- `CONFIG_SEC_RKP` and `CONFIG_KNOX_NVM` do not exist anywhere in this tree.
- `fs/crypto/fscrypt_knox_private.h` is the only KNOX-named source and is not
  a configurable security module.
- `security/samsung/dsms` exists but was not modified.

No code was added to disable something that is not built. This is deliberate:
the stock 4.14.186 tree has these features; this vendor/Lineage tree does not.

## Status

- Source pushed; CI build configured.
- **Not yet built or boot-tested.** No working/stable claims until a build log
  and on-device boot/logcat exist.
- KernelSU userspace app version must match SukiSU-Ultra; root is not tested.
- BPF port is source-level only until built and checked against Android's
  `bpfloader` logs.

## Reference

`c4x64/Kernel-E225F` — stock Samsung SM-E225F SWA13 source / dictionary.
`yuksk-cyber/android_kernel_samsung_mt6768` — BPF 5.15 reference (A32/A22
variant, not flashed here).
