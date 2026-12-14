# TP-Link TL-WR1502X (Roam 6 / RTL8197F) — v22 Hardware Bring-Up Checklist

## 1. Verified Local Artifacts (`~/Downloads/roam6-development-backups/`)
- **Live RAM-Boot Image (Zero Flash Writes):**
  - `v22-fullos-packed-20261214-055319/roam6-v22-FULL-OS-ramboot.bin` (`11,411,474` bytes)
  - SHA-256: `441ea69aa4d0325f9e3b1b07010ffc3142c2fcbed44570ae16b9e8d8be04d141`
  - Unstripped ELF: `v22-fullos-packed-20261214-055319/roam6-openwrt-4.4.176-FULL-OS-v22.elf` (`3007f22ad38c2f02aee010193340d8644ee2c6eafd73bcb76ff1c154317e1eb4`)
- **Permanent SPI-NAND Flash Pair (Burn Only After RAM-Boot & MTD Backup):**
  - Kernel (`< 5 MiB` slot): `v22-flash-pair-20261214-065537/roam6-v22-linux-flash.bin` (`2,120,722` bytes, SHA-256 `750cb523d1fc497e702073eea6a116f7c1126f7173fa41b92be22db9fa279613`)
  - RootFS (`0xE00000` SquashFS): `v22-flash-pair-20261214-065537/roam6-v22-root-flash.bin` (`7,512,082` bytes, SHA-256 `c306146ca4f87cb2caf7e16ed3328930fc7eafc00a541956ab1935f54a8723ff`)

---

## 2. Pre-Flight Setup on Apollo (macOS)
1. **Verify Local Checksums Before Connecting:**
   ```zsh
   shasum -a 256 -c ~/Downloads/roam6-development-backups/v22-fullos-packed-20261214-055319/SHA256SUMS
   shasum -a 256 -c ~/Downloads/roam6-development-backups/v22-flash-pair-20261214-065537/SHA256SUMS
   ```
2. **Start a TFTP Server on Apollo:**
   - Set Apollo's Ethernet interface to static IP `192.168.0.66` (or whatever `serverip` U-Boot prints).
   - Copy `roam6-v22-FULL-OS-ramboot.bin` into `/private/tftpboot/` and start macOS built-in `tftpd`:
     ```zsh
     sudo cp ~/Downloads/roam6-development-backups/v22-fullos-packed-20261214-055319/roam6-v22-FULL-OS-ramboot.bin /private/tftpboot/
     sudo launchctl load -F /System/Library/LaunchDaemons/tftp.plist
     ```
3. **Connect 3.3V USB-to-TTL UART Adapter:**
   - Wire `GND -> GND`, `TX -> RX`, `RX -> TX` (**3.3V logic ONLY — do NOT connect VCC/5V**).
   - Open serial console at **`38400 8N1`** (matches `CONFIG_CMDLINE="console=ttyS0,38400"`):
     ```zsh
     screen /dev/cu.usbserial-* 38400
     ```

---

## 3. Phase 1 — Non-Destructive RAM-Only Boot (`0x82400000`)
1. Power on the Roam 6 and press `Esc` / `Ctrl+C` / `Enter` immediately to stop at the U-Boot prompt.
2. **Record U-Boot Environment & RAM Size First:**
   ```text
   printenv
   bdinfo
   ```
   - Confirm DRAM spans at least `64 MiB` (`0x80000000`–`0x84000000`) so `0x82400000` sits safely inside physical RAM.
   - Note U-Boot's `ipaddr`, `serverip`, and any dual-slot variables (`boot_flag`, `bootcmd`, etc.).
3. **Load & Boot `v22` Full-OS in RAM (Zero Flash Writes):**
   ```text
   tftpboot 0x82400000 roam6-v22-FULL-OS-ramboot.bin
   go 0x82400010
   ```
   - `0x82400010` skips the 16-byte `cs6c` header and jumps straight into `rtkload` (`start.S`).
   - Expected serial output: `decompressing kernel:` -> Linux `4.4.176` boot log -> OpenWrt `init` shell.
   - **Recovery:** If anything hangs or panics, unplug power and plug it back in—NAND is untouched and stock TP-Link firmware boots normally.

---

## 4. Phase 2 — Full Stock SPI-NAND Backup (From Live RAM-Booted OpenWrt)
Once the RAM-booted OpenWrt prompt is active:
1. **Inspect Exact Partition Layout:**
   ```sh
   cat /proc/mtd
   ```
   - Note the exact `mtdX` device names, sizes, and offsets (`0x900000` kernel, `0xE00000` rootfs, bootloader, ART/radio calibration, and Slot B).
2. **Dump Every `/dev/mtdX` Partition to Apollo Before Writing Anything:**
   - On Apollo (in a second terminal tab), listen on TCP port `9000`:
     ```zsh
     nc -l 9000 > mtd0-backup.bin
     ```
   - On the Roam 6 RAM-booted shell:
     ```sh
     cat /dev/mtd0 | nc 192.168.0.66 9000
     ```
   - Repeat for every `mtd0`..`mtdN` partition listed in `/proc/mtd` and verify sizes match `/proc/mtd` byte-for-byte.

---

## 5. Phase 3 — Permanent SPI-NAND Installation (Only After Phase 1 & 2 Pass)
1. **Verify `CONFIG_CMDLINE` Root MTD Block Index:**
   - `roam6-v22-linux-flash.bin` currently specifies `root=/dev/mtdblock2 rootfstype=squashfs`.
   - If `/proc/mtd` shows the `0xE00000` rootfs partition is a different `mtdblock` number (e.g. `mtdblock3` or `mtdblock4`), update `CONFIG_CMDLINE` and rebuild `roam6-v22-linux-flash.bin` before flashing.
2. **Transfer Flash Pair to `/tmp` on the RAM-Booted Router:**
   - Copy `roam6-v22-linux-flash.bin` and `roam6-v22-root-flash.bin` into `/tmp/` on the router and verify their SHA-256 hashes (`750cb523...` and `c306146c...`).
3. **Burn Target Kernel & RootFS Partitions (`mtd write`):**
   ```sh
   mtd write /tmp/roam6-v22-linux-flash.bin <kernel_mtd_name>
   mtd -r write /tmp/roam6-v22-root-flash.bin <rootfs_mtd_name>
   ```
   - Prefer targeting **Slot B** first (and toggling U-Boot's active boot slot) so **Slot A** remains a stock fallback.
