# HP-Pro-Tablet-608-G1-Coreboot-
HP Pro Tablet 608 G1 — Coreboot / EDK2 Hybrid Firmware Port

# HP Pro Tablet 608 G1 — Coreboot / EDK2 Hybrid Firmware Port (`test_54`)

A custom **Coreboot / EDK2 (`UefiPayloadPkg`)** hybrid firmware port for the fanless **HP Pro Tablet 608 G1** (Quanta W0C Rev 1A, Intel Atom x5-Z8500 C0). It replaces HP's locked-down stock DXE environment with an open 64-bit EDK2 payload while preserving TXE hardware-verified boot, unlocking **Intel VT-x (`VMX`)**, restoring **200 MHz HS200 eMMC**, enabling **6.0 W sustained PL1**, and baking a hardware-validated **16-state undervolted ACPI `_PSS` curve** directly into firmware to eliminate Cherryview's thermal wall.

## Target Hardware

| Component | Specification |
| --- | --- |
| **Platform** | HP Pro Tablet 608 G1 (Quanta W0C Rev 1A) |
| **SoC** | Intel Atom x5-Z8500 (Cherryview C0, 14 nm, 4C/4T, 80 MHz BCLK, 90 °C TjMax) |
| **Memory** | 8 GB Dual-Channel LPDDR3-1600 (`8123 MB` usable) |
| **Storage** | 64 GB SK Hynix `HCG8e` eMMC 5.0 (`8086:2294`) + microSD (`8086:2296`) |
| **Display & GPU** | 7.9" Sharp `LQ079L1` (`1536×2048`) / Intel HD Graphics Gen 8-LP (`8086:22B0`) |
| **Power & EC** | Crystal Cove+ PMIC (`INT33FD` on I2C7 `0x6E`/`0x5E`) + ITE EC (`W0C T3D11` on I2C1 `0x76`) |
| **Peripherals** | Intel Dual Band Wireless-AC 7265 + BT, Conexant `CX20724` I2S Audio, `OV8858` + `OV2722` ISP3 Cameras, Intel ISH Sensor Hub |
| **SPI Flash** | 8 MB Winbond `W25Q64.W` (`FREG1` BIOS region)

 |

---

## Boot Architecture

Because Cherryview enforces Intel TXE Verified Boot over the Initial Boot Block (IBB), this port preserves the stock low-level silicon init and pivots cleanly out of PEI into 64-bit EDK2:

* **Preserved Factory Trust Chain:** Keeps `0x000000..0x3AFFFF` (IFD, TXE, NVRAM, microcode `Rev 0x368`), Stage-2 PEI Files `#0..#30` (`0x710000..0x785BFF`), and the 127 KB TXE hardware-signed IBB (`0x7E0400..0x7FFFFF`) 100% bit-for-bit identical to the stock dump.
* **Custom Stage-2 PEIM (`File #31`):** Injects a 3,360-byte position-independent IA-32 PEIM (`test34_loader.efi`, zero `R_386_32` relocations) at `0x785C40` (`VMA 0xFFF85C40`), dispatched via `gEfiPeiMemoryDiscoveredPpiGuid`.
* **LZ4 EDK2 Payload & Relocated ACPI:** Decompresses the 64-bit `UefiPayloadPkg` image (`e_entry = 0x008041D5`, 4.91× LZ4 ratio, >1 MB free headroom in `FVMAIN`) and stages a clean 14-table relocated ACPI bundle (`0x7B000000`) plus a 4 KB dynamic CPU SSDT block (`0x7B01C000`).
* **Live SPI Flight Recorder:** Mirrors the 160 KB `cbmem_console` and boot breadcrumbs (`0x790000..0x7B80FF`) directly to pre-erased SPI flash via hardware sequencing for zero-UART debugging.



---

## Key Engineering Highlights

### 1. Firmware-Native 4-Core Undervolting (`SSDT_Cpu0Ist` `_PSS`)

Probing Cherryview's fused V/F MSRs (`0x66A`–`0x66D`) exposed why the fanless chassis hit 85 °C under light video loads: while `1440 MHz` (`18×`) runs at `0.590 V` (`0x3B`), every ratio from `1520 MHz` to `2240 MHz` jumps straight to `0.960 V` (`0x60`)—a **+37 VID tick / +1.07 W (+49.5%) cliff** for just +160 MHz. Although `MSR 0x66C` is hardware-locked (`#GP`), live probing proved the Cherryview PUnit honors arbitrary SVID voltage requests written to `MSR 0x199[7:0]`.

After resolving a Linux `intel_pstate` Module 0 (`cpu0,1`) `0x1460` latch and sweeping all four cores in lockstep against 6-bank MCE checks (`IA32_MCG_CAP = 0x806`) and SHA-256/FP integrity workers, `SSDT_Cpu0Ist` (`SPSS`/`NPSS`) was expanded from 14 to **16 entries (`995` bytes)** with intermediate undervolted Turbo states (using +2 ticks of extra single-shot transition margin over the 30 s safe-margin validation):

| P-State | Frequency | Stock `0x199` | Final `_PSS` Word | Validated Power (Stock → Safe) | Validated Temp (Stock → Safe) |
| --- | --- | --- | --- | --- | --- |
| **P0** | `2240 MHz` (`28×`) | `0x1C60` (`0.960 V`) | **`0x1C55` (`0.850 V`)** | `5.424 W → 4.303 W` (**−20.7%**) | `84 °C → 78 °C` |
| **P1** | `1920 MHz` (`24×`) | `0x1860` (`0.960 V`) | **`0x1846` (`0.700 V`)** | `4.756 W → 2.967 W` (**−37.6%**) | `79 °C → 67 °C` |
| **P2** | `1760 MHz` (`22×`) | `0x1660` (`0.960 V`) | **`0x1641` (`0.650 V`)** | `4.433 W → 2.648 W` (**−40.3%**) | `76 °C → 66 °C` |
| **P3** | `1440 MHz` (`18×`) | `0x123B` (`0.590 V`) | **`0x123B` (`0.590 V`)** | `2.231 W` (stock HFM) | `58 °C`

 |

*Stability proof:* Single-shot direct transitions across `0x062D`, `0x123B`, `0x1641`, `0x1846`, and `0x1C55` (pairwise matrix, 60 s rapid random churn, and 15 s asymmetric Module 0/1 stress) passed **117,440 verified integrity chunks** and 5,200+ transitions with **0 MCEs** and **0 calculation errors**, peaking at **74 °C fanless**. In Windows 10, HWiNFO64 confirms native boot at `2240.0 MHz @ 0.8500 V` without third-party utilities.

### 2. Intel VT-x (`VMX`) Enabled & Locked

Stock HP firmware leaves `IA32_FEATURE_CONTROL` (`MSR 0x3A`) disabled. `BlSupportDxe` checks `CPUID(1).ECX[5]` and executes a `BIT0`-guarded `MSR 0x3A |= 0x05` across BSP and all 3 APs via `StartupAllAPs`:

```text
BlSupportDxe: Post-Sync BSP IA32_FEATURE_CONTROL(0x3A)=0x0000000000000005 (VMX=ENABLED+LOCKED)

```

Verified live in Windows 10 (`Virtual Machine Extensions (VMX): Present`) and Linux KVM.

### 3. 200 MHz HS200 eMMC Tuning & Storage Benchmarks

`SdMmcPciHcDxe` gates strictly on `8086:2294`, issues JEDEC Pre-Idle `CMD0 (0xF0F0F0F0)` + 5 ms stall, transitions through 8-bit 52 MHz High-Speed to **200 MHz HS200**, and executes a 32-tap delay sweep on `0xFED98624[24:20]` with `CMD21` (selecting tap `16` across the full `0xFFFFFFFF` `[0..31]` passing window, with automatic fallback to `0x00003A94` / 52 MHz). The microSD controller (`8086:2296`) is clamped cleanly to HighSpeed SDR 50 MHz (4-bit).

**CrystalDiskMark 9.0.3 (Windows 10 Pro 22H2, `C:` 84% full, 1 GiB × 3):**

| Benchmark | Read | Write |
| --- | --- | --- |
| **SEQ1M Q8T1** | `131.56 MB/s` | `45.41 MB/s` |
| **SEQ1M Q1T1** | `127.22 MB/s` | `42.76 MB/s` |
| **RND4K Q32T1** | `15.01 MB/s` | `6.47 MB/s` |
| **RND4K Q1T1** | `8.57 MB/s` | `6.41 MB/s`

 |

### 4. Full Windows 10 & Linux Hardware Parity

* **Full 8 GB Write-Back MTRRs & Turbo Unlock:** Clean 4-slot WB MTRR map (`0–2 GB WB`, `1984–2048 MB UC`, `4–8 GB WB`, `8–10 GB WB`) synchronized across all 4 cores (`ApCount=3`), clearing `MSR 0x1A0` Bit 38 while keeping reserved Bit 13 zeroed.
* **Graphics & Backlight (`PlatformGopPolicyDxe`):** Embeds the stock Cherryview GOP driver and 7,168-byte VBT with verified IGD OpRegion 2.0 mailbox offsets (`MBOX +0x58`, `DRDY +0x100`, `BCLP +0x310`, `CBLV +0x318`, 11-point `BCLM` LUT) and SWSCI handoff (`00:02.0 + 0xE0`).
* **Thermal & Power Budget:** `CFGD = 0x73B90083` (4-core `_PSD` Domain 0 Turbo + safe C1) with `DSDT` and `SSDT1` `PPCC` PL1 raised to **6.0 W (`0x1770`)** (`5.84 W` unlocked in HWiNFO64) instead of artificial 4 W throttling.
* **Subsystems & ACPI Hygiene:** USB 3.0 SuperSpeed (`00:14.0` xHCI routing + lock), LPE Audio (`00:15.0` 2 MB reserved FW buffer + Sideband Port `0x58`), ISP3 Dual Cameras (`OV8858`/`OV2722` pads programmed strictly before `0xFED9810C/00` CFIO lock), native ISH rotation/motion sensors, Factory HP SSID `0x8042103C`, S5 power-off charging (`1.3 A` verified via inline USB power meter), and exclusion of problematic `TPM2`, `TCPA`, `SSDT7`, and `SSDT8` (`WMITable HPQC0006`) tables.



---

## Automated Pre-Flight Verification

Every build runs `build_and_verify_test54.py` and aborts on any single failure across 21+ programmatic assertions:

1. **Disassembly Proof (`objdump`):** Verifies `PlatformGopPolicyDxe.dll` OpRegion offsets, `BlSupportDxe.dll` (`MSR 0x3A |= 0x05`, safe `MSR 0x1A0`, 4-slot MTRRs, Port `0x58` only, zero `0xFED03038` writes, camera pad ordering), and `SdMmcPciHcDxe.dll` (`0x2294` gating, `CMD0 0xF0F0F0F0`, 32-tap sweep + `0x3A94` fallback).
2. **ACPI Round-Trip (`iasl -d` + `diff -u`):** Confirms 14/14 active table checksums equal `0x00`, exact `PPCC` (`0x1770`) and `CpuPm` (`0x73B90083` + dynamic `CPU0IST` length `0x3E3`) patches, and zero unintended `DSDT` drift.
3. **Container & Boot Chain Integrity:** Runs a host C LZ4 round-trip CRC32 verification, `CbParseLib` / `ParseCbMemTable` simulation, Stage-2 PEI FFS walk (31 files), zero `R_386_32` relocations, and bit-for-bit verification of the stock IFD, TXE, NVRAM, microcode, PEI `#0..#30`, and 127 KB IBB.



---

## Recommended OS Tuning

### Windows 10 (Sub-3 W Fanless Video Profile)

Cap the active Windows power plan to the firmware's `1920 MHz` (`0x1846`, `0.700 V`, `~2.97 W`) or `1760 MHz` (`0x1641`, `0.650 V`, `~2.65 W`) `_PSS` state using Administrator PowerShell (no background tools needed):

```powershell
powercfg -attributes SUB_PROCESSOR PROCFREQMAX -ATTRIB_HIDE
powercfg /setacvalueindex SCHEME_CURRENT SUB_PROCESSOR PROCFREQMAX 1920
powercfg /setdcvalueindex SCHEME_CURRENT SUB_PROCESSOR PROCFREQMAX 1920
powercfg /setacvalueindex SCHEME_CURRENT SUB_PROCESSOR PROCTHROTTLEMAX 85
powercfg /setdcvalueindex SCHEME_CURRENT SUB_PROCESSOR PROCTHROTTLEMAX 85
powercfg /setactive SCHEME_CURRENT

```

For YouTube playback, install **enhanced-h264ify** (block AV1/VP9/VP8) and enable `#ignore-gpu-blocklist` in Edge/Chrome so Cherryview's Gen 8-LP GPU handles H.264 (`avc1`) decode in hardware rather than burning all 4 CPU cores on software AV1 decode.

### Linux (Kali / Debian)

Linux's `intel_pstate` (`intel_cpufreq`) bypasses ACPI `_PSS` by default. Add `intel_pstate=disable` to `GRUB_CMDLINE_LINUX_DEFAULT` in `/etc/default/grub` and run `sudo update-grub` to switch to `acpi-cpufreq` and automatically inherit the firmware's undervolted `_PSS` table.

---

## Safety Notes & Disclaimer

* **Never flash another tablet's raw ROM directly:** Always build against your own unit's stock 8 MB SPI dump so your device-specific TXE, NVRAM, and 127 KB IBB remain intact.
* **External Programmer Recommended:** Keep a verified full 8 MB backup and a CH341A 1.8 V SPI programmer + clip on hand before modifying SPI flash. Always connect the direct 5.2 V 3 A wall charger (no USB-C hub) when flashing internally via `flashrom --ifd -i bios`.
* **Silicon Variance:** The `0x1C55 / 0x1846 / 0x1641` VIDs were stress-validated on this specific SR27N Atom x5-Z8500 sample. Validate your own unit's minimum stable VID curve with MCE monitoring before flashing custom `_PSS` control words.
