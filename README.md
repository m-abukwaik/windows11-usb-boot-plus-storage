# One USB for Everything: Bootable Windows 11 + Storage

Make a single USB drive that **installs and repairs Windows 11** and **stores your files**, using only built-in Windows tools (`diskpart` + `robocopy`). No third-party software.

## The result
| Partition | Size | Format | Use |
|---|---|---|---|
| **BOOT** | 10 GB | FAT32 | Windows 11 install / repair (UEFI boot) |
| **DATA** | Rest of the USB | exFAT | Your files, any size (over 4 GB OK) |

**Recommended USB:** 64 GB or larger, USB 3.x.

---

## ⚠️ Before you start
- **Back up the USB.** Everything on it will be erased.
- Run Command Prompt **as Administrator**.
- `clean` erases the **selected disk**. Select the USB, **never your internal drive**. Check the size twice.

---

## Step 1: Download the right ISO
1. Go to `microsoft.com/software-download/windows11`
2. Under **Create Windows 11 Installation Media** → **Download Now** → run the tool
3. Choose **ISO file** and save it

> ❌ Don't use the "Download Windows 11 Disk Image (ISO)" option on the same page. That ISO contains a file **over 4 GB** (`install.wim`), which **doesn't fit on FAT32**. The Media Creation Tool ISO uses a smaller `install.esd`.

## Step 2: Mount the ISO
Right-click the ISO → **Mount**. Note the drive letter (example: `G:`).

## Step 3: Prepare the USB
Open **Command Prompt as Administrator**. Type each line and press **Enter** after each one:
```
diskpart
list disk
```
Find your USB
