# Windows 11 Dual-Boot - Final Guide

### ASRock B450 Steel Legend - keep both SSDs connected - zero risk to your data

> **Goal:** install a second, private Windows on the **119 GB SATA SSD**
> while keeping the existing Windows on the **500 GB NVMe** 100% untouched.
>
> **Your situation:** no screwdriver (cannot remove the NVMe) and the B450
> BIOS cannot disable it - so we use the **both-connected + verify** method.
> This is safe because **you** confirm the disk and nothing auto-wipes.

---

## Already done for you (software)

| Item | Status |
|---|:---:|
| Verified real disk layout (numbers are reversed!) | Done |
| Backed up the USB's old files to `F:\USB-Backup\` | Done |
| Downloaded official Windows 11 ISO (7.9 GB) | Done |
| Built bootable USB installer **WIN11** (FAT32 / UEFI) | Done |
| Added `autounattend.xml` (account **Private**, no auto-wipe) | Done |
| Wrote guides + helper scripts | Done |

## Your part (3 things only you can do)

1. Boot the USB.
2. **Verify the disk** and install to the 119 GB SSD.
3. Pick which Windows to boot afterward.

---

## Your two drives - know these by heart

| | KEEP - never touch | TARGET - install here |
|---|---|---|
| **Model** | **HP SSD EX900 500GB** | **P3-128** |
| **Size** | ~466 GB | ~119 GB |
| **Type** | NVMe (M.2 slot) | SATA (2.5") |
| **Holds** | your Windows (C:/D:/E:) | empty |

> **Identify by MODEL + SIZE - never by disk number.**
> Your disk numbers are the reverse of what people assume.

---

## ASRock B450 Steel Legend keys

| Key | Action |
|---|---|
| **F11** | One-time **Boot Menu** - pick the USB, or which Windows to boot |
| **F2** / **Del** | Enter UEFI / BIOS setup |
| **F6** | EZ Mode -> Advanced Mode |
| **F10** | Save & Exit |

---

## Step 1 - Check BIOS settings (optional but recommended)

```text
Power on -> tap F2 or Del -> press F6 for Advanced Mode:
   Boot     > CSM             = Disabled        (UEFI only)
   Security > Secure Boot     = Enabled
   Advanced > AMD fTPM switch = Enabled          (needed for Win11 + BitLocker)
   SATA / storage controller mode = LEAVE AS-IS  (do NOT change)
F10 = Save & Exit.
```

## Step 2 - Boot the installer

```text
1. Insert the WIN11 USB.
2. Power on and tap F11 -> choose the USB (often "UEFI: <usb name>").
3. Language screen -> Next -> "Install now".
4. Choose "Custom: Install Windows only (advanced)".
```

## Step 3 - VERIFY THE DISK (the one critical step)

> Nothing is automatic here. Take your time. This is where data is protected.

```text
At the "Where do you want to install Windows?" screen, press Shift+F10:

   diskpart
   list disk
        You will see TWO disks:
          ~465 GB  = the NVMe  ->  DO NOT TOUCH
          ~119 GB  = your target
   select disk <number of the 119 GB disk>
   detail disk
        The model MUST read:  P3-128
        If it reads HP SSD EX900  ->  STOP. Close everything. Wrong disk.
   list partition
   exit
   exit
```

## Step 4 - Install to the 119 GB disk

```text
1. Back on the graphical screen, click each partition that belongs to the
   119 GB P3-128 disk and press Delete, until it shows ONE block of
   "Unallocated Space".

   NEVER click Delete or Format on any ~465 GB / HP SSD EX900 partition.

2. Select the Unallocated Space on the 119 GB disk -> Next.
3. Windows installs and reboots a few times automatically.
4. autounattend.xml creates the account "Private" (password 124536)
   and skips the setup questions.
```

> **Note (both-connected trade-off):** Setup may place the new boot files on
> the existing NVMe boot partition. This is **not data loss** - your files are
> safe - it just links the two installs. The Recovery section fixes this if
> ever needed.

---

## Step 5 - Use & isolate the two systems

1. **Choose OS at startup:** tap **F11** and pick the drive, or set the default
   in **Boot > Boot Option Priorities**.
2. **Hide the other drive from Explorer** (run as Admin inside *each* OS):
   ```powershell
   F:\Win11-DualBoot\01-hide-other-drive.ps1
   ```
3. **Name the boot entries** (optional, in Main Windows):
   ```powershell
   F:\Win11-DualBoot\02-rename-boot-entries.ps1
   ```
4. **Encrypt each OS with BitLocker** (optional, in each OS):
   ```powershell
   F:\Win11-DualBoot\03-enable-bitlocker.ps1
   ```

---

## Credentials & cleanup

- **Private Windows password:** `124536`
- After install, **delete `autounattend.xml` from the USB** (it stores the
  password in plain text). BitLocker (script `03`) protects the drive instead.
- Delete `F:\Win11-DualBoot\Win11.iso` later to free ~8 GB.

---

## Recovery quick reference

```text
Boot the WIN11 USB -> Repair your computer -> Troubleshoot -> Command Prompt.
Always verify first:  diskpart > list disk

Rebuild one install's boot files (data-safe):
   diskpart > list disk > select disk <#> > list partition
   > select partition <EFI ~100 MB> > assign letter=S > exit
   bcdboot C:\Windows /s S: /f UEFI

If the boot menu disappears: tap F11 at power-on and pick a drive directly.
```

---

## Files in this kit (`F:\Win11-DualBoot\`)

| File | Purpose |
|---|---|
| `README.md` | **this final guide** |
| `DURING-INSTALL-CHEATSHEET.txt` | keep visible during install |
| `Windows11-DualBoot-Guide.md` | long reference guide |
| `autounattend.xml` | already on the USB (auto account, no auto-wipe) |
| `01-hide-other-drive.ps1` | hide the other OS's volumes |
| `02-rename-boot-entries.ps1` | clean boot-menu names |
| `03-enable-bitlocker.ps1` | encrypt each OS |

---

### Why this cannot be a "just reboot, it installs itself" process
A fresh install runs in a mini-OS **before** Windows exists on the target disk.
Software inside your current Windows cannot reboot into or operate that
environment. The only way to fully automate it would be auto-wiping a disk by
number with both drives connected - which is exactly how the wrong drive gets
erased. Your data matters more than skipping a few clicks.
