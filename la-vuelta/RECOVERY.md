# La Vuelta — v23 recovery checkpoint

Recorded 2026-12-16. This is a historical work log and reconstruction plan, not a recovered source tree or a fresh build verification.

## Preserve the existing baseline
- Keep main, v18 and v22 artifacts unchanged.
- Original vendor archive on Apollo's source index: `GPL_TL-WR1502Xv1.tar.gz` (1,695,264,866 bytes); recorded SHA-256 `9efe1123e8f92a00398c7170691daff59355abf06cfe145de58900b74947d4a3`. Verify the actual archive locally before use.
- The existing repository contains a Linux 4.4.176 configuration and v22 build artifacts, not the full source tree.
- Target Linux 6.18.36, little-endian MIPS32 Release 2, Realtek RTL8197F; existing OpenWrt GCC 8.4.0 cross compiler was used in prior builds.

## Historical v23 results (Vercel, not freshly reproduced)
- Native clock, CP0 timer, PROM, board setup and interrupt objects compiled. All six initial platform link symbols resolved. Stage-zero vmlinux SHA-256: `95f8e56ac6a0b4f9cbaa2d3605832caf90ff5041eb515489b72dfac595f2479c`. No physical boot validation.
- Reused prior Malta Linux 6.18.36 networking configuration (488 fragment entries), retaining native board selection and excluding PCnet32. Network-enabled rebuild was interrupted before linkage.
- Copied original Realtek Ethernet source, excluding old objects. `rtl819x_swNic.o` and `rtl865xc_swNic.o` compiled with limited probe flags. Main `rtl_nic.c` diagnostics decreased from 138 to 54 after restoring vendor configuration flags and adapting MAC comparison; not a clean compile or fully linked driver.
- Remaining tasks include vendor packet metadata ownership/lifetime, timer callbacks, transmission timestamp and Ethernet address APIs, native dependency resolution, complete feature configuration, linking and testing. Hardware NAT and wireless remain later integration tasks.

## Recovery sequence
1. Locate and hash original archive and any existing local working tree/checkpoints. Do not duplicate large trees unnecessarily.
2. Establish Linux 6.18.36 upstream and a reproducible MIPS little-endian cross compiler in an existing Linux environment. Keep original vendor source read-only. Recover the previous platform patch where available; otherwise reconstruct the native board support changes from the prior build record.
3. Store source patches and configuration fragments in this branch before compiling. Reproduce each compile gate; historical passes do not substitute for new results.
4. Use Apollo for local compilation and optionally GitHub Actions after checking quotas and permissions. Commit small source changes and logs; do not upload the entire vendor SDK, proprietary binaries or secrets. No hardware writes in this recovery stage.

## Current blocker
Vercel sandbox stopped; resume/copy denied HTTP 402. Latest working snapshot not exported. This branch is a new recovery workspace only; it is not a claim that the missing v23 files have been recovered.
