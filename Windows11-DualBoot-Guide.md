# Windows 11 Dual-Boot - Maximum-Safety Guide

## VERIFIED HARDWARE (audited on this machine)

| Role | Disk # | Model | Size | Bus | Notes |
|------|--------|-------|------|-----|-------|
| TARGET (install here) | Disk 0 | P3-128 | 119 GB | SATA | empty, was drive F: |
| PROTECT (never touch) | Disk 1 | HP SSD EX900 500GB | 466 GB | NVMe | existing Windows C:/D:/E: |

CRITICAL: The disk numbers are REVERSED from the common assumption.
- Disk 0 = the EMPTY 119GB SATA SSD  -> install the new Windows here.
- Disk 1 = the 500GB NVMe with your existing Windows -> DO NOT TOUCH.

NEVER pick a target by disk number. Always confirm by MODEL NAME + SIZE.
  KEEP   = "HP SSD EX900 500GB" (~466 GB, NVMe)
  TARGET = "P3-128"             (~119 GB, SATA)

NVMe layout (reference only, do not modify):
  Disk 1 P2  System(EFI) 0.10 GB   <- existing boot files
  Disk 1 P4  C:          212.65 GB <- Windows
  Disk 1 P5  Recovery    0.81 GB
  Disk 1 P6  D:          35.57 GB
  Disk 1 P7  E:          216.00 GB

============================================================
## 0. SAFEST METHOD
RECOMMENDED: physically unplug the 500GB NVMe before installing.
Only a disconnected drive cannot be harmed by Setup, and it forces the
new Windows to build its OWN EFI partition on the SATA SSD (independent).
Fallback: disable the NVMe slot in BIOS. Last resort: both connected +
verify carefully (highest risk).

============================================================
## 1. PRE-INSTALL CHECKLIST
[ ] Back up NVMe (C:/D:/E:) to external/cloud anyway.
[ ] Make a Windows 11 install USB (Media Creation Tool or Rufus), 8GB+.
[ ] Copy autounattend.xml from this folder to the USB ROOT (optional).
[ ] Know BIOS key (Del/F2/F10/Esc) and boot-menu key (F8/F9/F12/Esc).
[ ] Memorize the two drive identities above.

============================================================
## 2. BIOS / UEFI
- Boot mode: UEFI only. Disable CSM / Legacy.
- Secure Boot: ON.   TPM (PTT/fTPM): ON.
- Storage controller mode (AHCI/RST/VMD): DO NOT CHANGE.

============================================================
## 3A. INSTALL - RECOMMENDED (NVMe DISCONNECTED)
1. Power off, unplug AC.
2. Open case / M.2 cover; find NVMe = HP SSD EX900 (M.2 stick).
3. Remove the NVMe (or its SATA cable). Set aside, anti-static.
4. Leave ONLY the P3-128 119GB SATA SSD connected.
5. Insert USB, power on, boot from USB.
6. Custom: Install Windows only (advanced).
7. Verify: Shift+F10 ->  diskpart > list disk  (should show ONE ~119GB) > exit > exit
8. Delete all partitions on the 119GB disk until fully Unallocated.
9. Select Unallocated -> Next. Setup creates fresh EFI + Windows here.
10. With autounattend.xml the "Private" account (pw 124536) is auto-created.
11. Shut down, unplug power, RECONNECT the NVMe, close case.
12. Power on -> Section 4.

============================================================
## 3B. INSTALL - FALLBACK (cannot disconnect)
B1: BIOS -> disable M.2/NVMe slot -> install as 3A step 6 -> re-enable after.
B2 (last resort, both connected):
   Shift+F10 -> diskpart > list disk (466GB=NVMe DO NOT TOUCH; 119GB=target)
   > select disk <119GB#> > detail disk (MUST say P3-128; else STOP)
   > list partition > exit > exit
   Only delete partitions on the confirmed P3-128 disk.

============================================================
## 4. BOOT MANAGER
Recommended: firmware one-time boot menu -> pick
"Windows Boot Manager (HP SSD EX900)" = Main, or "(P3-128)" = Private.
Optional single menu (Admin cmd in Main): see 02-rename-boot-entries.ps1
   bcdedit /enum   then
   bcdedit /set {current} description "Main Windows (NVMe 500GB)"
   bcdedit /set {other-guid} description "Private Windows (SATA 119GB)"
   bcdedit /timeout 10

============================================================
## 5. DRIVE ISOLATION
Run 01-hide-other-drive.ps1 (Admin) inside EACH OS to hide the OTHER
drive volumes (removes drive letters; reversible, no data deleted).

============================================================
## 6. SECURITY
Private account password = 124536.
   net user                 (list)     net user <name> *   (change)
BitLocker (03-enable-bitlocker.ps1, Admin, in each OS):
   manage-bde -on C: -RecoveryPassword   (SAVE the 48-digit key offline!)

============================================================
## 7. RECOVERY
Boot Win11 USB -> Repair -> Troubleshoot -> Command Prompt. Verify: diskpart>list disk.
Rebuild one install boot files (data-safe):
   diskpart>list disk>select disk <#>>list partition>select partition <EFI ~100MB>>assign letter=S>exit
   bcdboot C:\Windows /s S: /f UEFI
Scan/re-add:  bootrec /scanos   then  bootrec /rebuildbcd
Last resort: tap the one-time UEFI boot key and pick a drive directly.
