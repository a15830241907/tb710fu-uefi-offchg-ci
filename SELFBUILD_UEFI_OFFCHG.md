# Self-Build Provenance: A/B-slot UEFI off-mode charging (backport to d4a545c)

## Goal
Add off-mode charging ("charger power-on stays in UEFI charging UI instead of auto-booting macOS via menu countdown") to the A/B dual-slot UEFI (`legacy/ab-slot-main`, commit `d4a545c` / `4c8a60c` which is code-identical to `d4a545c`).

## Why not flash upstream `main` directly
Upstream `main` added off-mode charging in `65ce106` (2026-12-27), but `0b309aa` also switched UEFI to single-slot `boot_a` + ESP `\EFI\TB710FU\MENU.EFI` architecture and removed A/B slot switching (`ACTION_RETIRED`). Flashing `main` would break the user's current A/B dual-boot layout.

## Exact source formula
- Base: `legacy/ab-slot-main` commit `4c8a60c2c5081a5affcebe65f77ba26af3585f72`
  (`git diff d4a545c 4c8a60c --stat` touches only `.github/workflows/build-uefi.yml` action SHAs; all C code identical to `d4a545c`).
- Preserved 100% unchanged: `FILE_GUID` in `Tb710fuMenu.inf` (`EE5BC2DC-...`), `Tb710fuMenu.inf` itself, A/B slot switching and menu countdown logic, 48-row 12 GiB memory profile (`Platform/Lenovo/tb710fuPkg/Tools/ram_profile.py` untouched, `TB710FU_RAM_GIB=12`).

## Changes (pure additive on source files, 0 existing lines deleted)
1. PMIC PON cycle-boundary charger verdict (`PonChgIsCharger`):
   - Backported from `main` `Tb710fuMenuLauncher.c` `MenuPonIsCharger` (PMK8550 SDAM_5/SDAM_6 PPID 0x074/0x075 via SPMI MMIO read-only, last `RESET_TRIGGER` cycle boundary, charger PON trigger codes `{0x71C2, 0x31C2, 0x0202, 0x18A0, 0x2763, 0x8732}` from Linux `tb-ponlog.c` §5384).
   - Runs in `UefiMain` after graphics/battery/key protocol init, before the auto-boot countdown. Volume key held at entry (`ForceMenu`) bypasses charger mode and opens normal menu.
2. Off-mode charging UI (`UiRenderCharger` + SDF font `Tb710fuFontSdf.h` + `OffChgRunChargerUi`):
   - Ported verbatim from `main` `UiRenderCharger` and `Tb710fuFontSdf.h` (`ISqrt64`, `BlitRect`, `FillRectSolid`, `BlendPixel` already exist on `ab`).
   - Short press power: wake or turn screen off. Long press >=2s (when screen on): `PSCI SYSTEM_RESET` cold reset into normal dual-boot menu (the reset logs `RESET_TRIGGER` in SDAM so next boot verdict is normal menu, preventing charger loop).
   - Auto screen-off after 15s (backlight 1/4080 dim, matching main's XBL splash avoidance).
3. Battery / USB input power reporting (`PowerMw`):
   - Added `UINT32 PowerMw` **at the end** of `TB710FU_BATTERY_INFO` (all pre-existing field offsets unchanged).
   - Backported `ReadChargerPowerMw` from `main` `Tb710fuBatteryDxe.c` (ADC5 `IIN_SMB` 0x19 + `USB_SNS_V_16` 0x11).
4. Two logic bugs in `main`'s `RunUefiChargerUi` **fixed** in this backport:
   - **Unplug power self-lock**: `main` had `if (NewPwr < 100U) { NewPwr = PowerMw; }` which overwrote low post-unplug readings with the old high power value, preventing `PowerMw` from ever dropping below 100 mW and blocking unplug auto-shutdown. Here display power follows real readings and unplug gate uses `mOffChgPresent`.
   - **Full-battery unplug exemption**: `main` had `&& !BatteryFull` in its unplug condition, so unplugging at 100% battery never powered off. Removed here.
   - Unplug requires `mOffChgPresent == FALSE` continuously for 6s (4 polls x 1.5s) to prevent transient single-sample power-off, then calls `EfiResetShutdown` + PSCI `SYSTEM_OFF` (`0x84000008`).
   - Zero-current (`RawIin == 0`) is treated as valid 0 mW measurement, not ADC error (only `0xFFFF` / status failure retains last reading), so USB input current drop is reflected truthfully.

## Safety boundary
- No GPT changes, no `userdata` writes, no `vendor_boot` / FAT changes, no `misc` / slot writes, no SDAM writes.
- All SPMI, ADC, battery and key reads are read-only. Only power-control SMCs used are PSCI `SYSTEM_OFF` (`0x84000008`, on unplug shutdown) and PSCI `SYSTEM_RESET` (`0x84000009`, on long-press return to menu).
- UEFI FD is 3 MiB (`0x300000`), flashed only to the UEFI slot partition (`boot_b` on this A/B setup), rollback is restoring the backed-up original FD. Does not affect the macOS kernel or Wi-Fi files in `vendor_boot_b`.
