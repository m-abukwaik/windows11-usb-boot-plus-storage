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
Find your USB by its **size**, then select it (replace `2` with your USB's disk number):
```
select disk 2
detail disk
```
> Check that `detail disk` shows your **USB** (model / size). If not, stop and select the right disk.

```
clean
convert mbr
create partition primary size=10240
format fs=fat32 quick label=BOOT
assign letter=E
create partition primary
format fs=exfat quick label=DATA
assign letter=F
exit
```

**Typing notes**
- Commands are **not case sensitive** in diskpart, but type them as shown.
- **One space** between words (`create partition primary`); **no spaces** around `=` (`size=10240`, `fs=fat32`, `label=BOOT`).
- If `E` or `F` is already used on your PC, pick any free letter.

## Step 4: Copy the Windows files
In Command Prompt (one space between each part):
```
robocopy G:\ E:\ /E
```
- `G:` = the mounted ISO · `E:` = the BOOT partition
- `/E` copies all folders, including empty ones

Wait until it finishes, then **eject** the mounted ISO.

---

## Use it
| Task | How |
|---|---|
| **Boot from the USB** | Restart → boot menu key (Lenovo `F12`, Dell `F12`, HP `F9`) → choose the USB (UEFI) |
| **Install Windows** | Follow the setup |
| **Repair / command line** | At the language screen press `Shift + F10` (diskpart, bcdboot, bootrec, robocopy…) |
| **Store files** | Use the **DATA** drive like any USB, on Windows or Mac |

---

## Keep the BOOT partition fresh (without losing your files)
An old installer can't repair a PC with newer boot files. Refresh the BOOT partition **every few months**, and your **DATA stays untouched**:
1. Download and mount a **new** ISO (Steps 1–2)
2. Format **only** BOOT (Command Prompt as Administrator; replace `E` with the BOOT letter):
```
format E: /FS:FAT32 /Q /V:BOOT
```
3. Copy again:
```
robocopy G:\ E:\ /E
```

> Lesson from the field: after an interrupted Windows update, an **outdated** recovery USB couldn't repair the newer boot files, which cost hours. Keep it fresh.

---

## Return the USB to normal (one partition)
```
diskpart
list disk
select disk 2
clean
create partition primary
format fs=exfat quick
assign
exit
```

---

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| "File too large" during copy | Wrong ISO (contains `install.wim` > 4 GB) | Use the **Media Creation Tool** ISO (Step 1) |
| USB not in the boot menu | PC in legacy mode / USB not detected | Use the **UEFI** entry; try another port; check that USB boot is enabled in BIOS |
| Secure Boot error when booting | Very old ISO | Refresh BOOT with a current ISO |
| Only the BOOT partition visible on an old PC | Old Windows versions show one partition on removable drives | Use Windows 10 (1703+) / Windows 11 |
| `assign` fails | Letter already used | Use another free letter, or plain `assign` |

---

## ✅ Result
- One USB to install and repair Windows 11
- The rest of the space for files of any size
- BOOT refreshable anytime without touching your files

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
