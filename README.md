# Keenetic Entware Flash

**Prepare a USB flash drive for Entware on Keenetic routers — with a single command.**

[Русский](README.ru.md) | [中文](README.zh.md)

## Quick Start

Insert a USB flash drive and run:

```bash
git clone https://github.com/MaxXxaM/keenetic-entware-flash.git
cd keenetic-entware-flash
sudo ./run.sh
```

The script will show available USB devices:

```
============================================
 Select USB device
============================================

  1) /dev/disk4 — USB DISK 2.0 (15.5 GB)
  2) /dev/disk6 — MassStorageClass (64.9 GB)

  0) Cancel

Select device [1-2]:
```

The Docker image is pulled automatically. If the registry is unavailable, it builds locally.

## Requirements

What you need depends on which script you run:

| Script | macOS | Linux |
|--------|-------|-------|
| `run.sh` (flash a drive) | Docker Desktop | Docker |
| `clone.sh backup` | built-in (`dd`, `diskutil`) | built-in (`dd`, `lsblk`) |
| `clone.sh restore` (with auto-expand) | Docker Desktop | `parted`, `e2fsprogs`, `util-linux`, `kpartx`, `gdisk` |
| `clone.sh restore --no-expand` | built-in | built-in |
| `check.sh` (quick / full / write) | built-in | built-in |
| `check.sh entware` (deep verify) | `e2fsprogs` (+ Docker not needed) | `e2fsprogs` |

### macOS

```bash
# Docker Desktop — needed for run.sh and for clone.sh restore with ext4 expansion.
# macOS cannot resize ext4 natively, so a Linux helper container does it.
brew install --cask docker
# then launch Docker Desktop once so the daemon is running

# e2fsprogs — needed for check.sh entware and ext4 integrity checks.
# Provides e2fsck and debugfs. Homebrew installs it keg-only (not on PATH);
# check.sh finds it automatically in the keg.
brew install e2fsprogs

# ddrescue — only needed to rescue a failing/dying drive (see "Recovering a dying drive").
brew install ddrescue
```

> Docker Desktop file sharing must allow `/Users` (the default). `clone.sh`
> places its temporary images under `~/.cache/keenetic-flash` so the helper
> container can mount them.

### Linux

```bash
# Debian / Ubuntu (and most router hosts)
sudo apt install docker.io parted e2fsprogs util-linux kpartx gdisk gddrescue

# Docker is optional on Linux: clone.sh expands ext4 natively when parted,
# e2fsprogs, util-linux and kpartx are present. Docker is only used as a
# fallback / for run.sh.
```

## Supported Models

| Architecture | Models | `ARCH` |
|---|---|---|
| **MIPSEL** (default) | Keenetic Ultra, Giga, Viva, Extra, Air, City, Omni, Lite, Start, KN-1010–KN-2310 | `mipsel` |
| **MIPS** | KN-2410, KN-2510, KN-2010, KN-3610 | `mips` |
| **AARCH64** | Keenetic Peak, Titan, Hopper, KN-2710, KN-2810, KN-2910, KN-3510 | `aarch64` |

## Parameters

| Variable | Description | Default |
|---|---|---|
| `ARCH` | Architecture: `mipsel`, `mips`, `aarch64` | `mipsel` |
| `SWAP_SIZE` | Swap partition size in MB | `1024` |
| `PARTITION_TABLE` | Partition table: `mbr` or `gpt` | `mbr` |
| `SKIP_ENTWARE` | Skip Entware installer (`1` to skip) | `0` |

## Examples

```bash
# Interactive — pick your USB from a list
sudo ./run.sh

# Specify device directly
sudo ./run.sh /dev/disk4          # macOS
sudo ./run.sh /dev/sdb            # Linux

# AArch64 (Peak, Titan, Hopper) with GPT and 512MB swap
sudo ARCH=aarch64 SWAP_SIZE=512 PARTITION_TABLE=gpt ./run.sh

# Partition only, no Entware
sudo SKIP_ENTWARE=1 ./run.sh
```

## Direct Docker Usage (Linux)

```bash
docker run --rm -it --privileged \
  -v /dev/sdb:/dev/target \
  ghcr.io/maxxxam/keenetic-entware-flash:main
```

## macOS: Manual Preparation (without Docker)

If you prefer not to install Docker, you can prepare the USB drive directly on macOS.

### Prerequisites

```bash
brew install e2fsprogs
```

### Steps

1. Insert a USB flash drive and find its disk identifier:

```bash
diskutil list external physical
```

Look for your drive (e.g., `/dev/disk4`). **Double-check the disk number** — selecting the wrong disk will destroy data.

2. Create an MBR partition table with two partitions (replace `disk4` with your disk):

```bash
sudo diskutil partitionDisk /dev/disk4 MBRFormat \
  "MS-DOS FAT32" "SWAP" 1024M \
  "MS-DOS FAT32" "OPKG" R
```

This creates:
- **Partition 1** — 1 GB for SWAP
- **Partition 2** — remaining space for Entware data

3. Reformat partition 2 as ext4:

```bash
diskutil unmountDisk /dev/disk4
sudo $(brew --prefix e2fsprogs)/sbin/mkfs.ext4 -O ^metadata_csum -L OPKG -F /dev/disk4s2
```

4. Eject the drive:

```bash
diskutil eject /dev/disk4
```

5. Insert the USB drive into your Keenetic router and follow the [After Flashing](#after-flashing) steps.

> **Note:** The SWAP partition will be initialized automatically by the router's init script (`mkswap` + `swapon`). The router will download Entware when the OPKG component is enabled — an internet connection is required.

### Customization

- **Swap size**: change `1024M` to your preferred size (e.g., `512M`, `2048M`)
- **GPT instead of MBR**: replace `MBRFormat` with `GPTFormat`

## How It Works

1. `run.sh` lists USB devices and prompts you to select one
2. Pulls the pre-built Docker image (or builds locally if unavailable)
3. On macOS — creates a temporary disk image; on Linux — passes the device directly
4. The container creates an MBR/GPT partition table:
   - **Partition 1** — SWAP
   - **Partition 2** — EXT4 (label: OPKG) with Entware installer
5. On macOS — writes the image to USB (skipping empty blocks for speed)
6. Done — insert the drive into your router

## After Flashing

### Step 1: Install OPKG

1. Insert the USB drive into the Keenetic router
2. Open the router web UI (usually http://192.168.1.1)
3. Go to **Management** → **General Settings** → **Updates and Component Options**
4. Find and install **OPKG Package Manager**:
   > Allows installing OpenWRT packages to extend the router's functionality.
   > Community support is available at [forum.keenetic.ru](https://forum.keenetic.ru). Keenetic technical support does not cover these topics.
5. The router will reboot and start installing Entware automatically

You can monitor the installation progress in the router log:
**Diagnostics** → **General** → **Log** (`/diagnostics/general/log`)

When finished, you will see:
```
[5/5] Installation of "Entware" package system is complete!
Don't forget to change the password and port number!
```

### Step 2: Change Password and Configure SSH

After installation, Entware provides its own SSH access (Dropbear):
- **Login:** `root`
- **Password:** `keenetic`
- **Port:** `222`

Connect and change the default password immediately:

```bash
ssh root@192.168.1.1 -p 222

passwd root
# Changing password for root
# New password:
# Retype password:
# passwd: password for root changed by root
```

Update the package list and installed packages:

```bash
opkg update
opkg upgrade
```

#### Configure SSH Ports

After installing Entware, you will have two SSH services. It's recommended to move the built-in Keenetic SSH to a different port to avoid conflicts:

**Option A: Via web UI**
1. Open router web UI → **Management** → **General Settings**
2. Find **Command Line** or **Remote Access** section
3. Change SSH port from `22` to `2222`

**Option B: Via Keenetic CLI**
```bash
ssh admin@192.168.1.1 -p 22

(config)> ip ssh
(config-ssh)> port 2222
(config-ssh)> exit
(config)> system configuration save
```

After configuration, you will have two separate SSH connections:

```bash
# Keenetic CLI (router management)
ssh admin@192.168.1.1 -p 2222

# Entware shell (full Linux environment)
ssh root@192.168.1.1 -p 22
```

> Entware SSH port can be changed in `/opt/etc/config/dropbear.conf` if needed.

### Step 3: Enable SWAP (Recommended)

Swap significantly improves stability when running multiple Entware packages. SWAP **does not activate automatically** without an init script — after each router reboot `free -m` will show `Swap: 0`.

The auto-start script is already saved to the USB drive during flashing. It auto-detects the SWAP partition (by finding the OPKG label on the adjacent partition) and runs `mkswap` + `swapon`.

Connect to Entware via SSH and run:

Copy the script to auto-start:

```bash
cp /opt/scripts/S01swap /opt/etc/init.d/S01swap && chmod +x /opt/etc/init.d/S01swap
```

Run it — the script will find the partition, initialize and activate SWAP:

```bash
/opt/etc/init.d/S01swap start
```

Verify:

```bash
/opt/etc/init.d/S01swap status
```

```bash
free -m
```

The `Swap` line should show values (e.g., `Swap: 1023 MB`).

---

<details>
<summary>If the script is missing from /opt/scripts/ — create it manually</summary>

Copy and paste this entire command (it creates the script file):

```bash
cat > /opt/etc/init.d/S01swap <<'SWAP'
#!/bin/sh
find_swap() {
    if command -v blkid >/dev/null 2>&1; then
        OPKG=$(blkid -L OPKG 2>/dev/null)
        [ -n "$OPKG" ] && DEV=$(echo "$OPKG" | sed 's/2$/1/') && [ -b "$DEV" ] && echo "$DEV" && return
    fi
    for d in /dev/sda1 /dev/sdb1 /dev/sdc1; do [ -b "$d" ] && echo "$d" && return; done
    return 1
}
case "$1" in
  start)
    DEV=$(find_swap) || { echo "SWAP not found"; exit 1; }
    swapon "$DEV" 2>/dev/null || { mkswap -L SWAP "$DEV" >/dev/null 2>&1; swapon "$DEV"; }
    echo "SWAP started on $DEV"
    ;;
  stop) swapoff -a 2>/dev/null ;;
  restart) "$0" stop; sleep 1; "$0" start ;;
  status) cat /proc/swaps; free -m | grep -i swap ;;
  *) echo "Usage: $0 {start|stop|restart|status}" ;;
esac
SWAP
```

Make the script executable:

```bash
chmod +x /opt/etc/init.d/S01swap
```

</details>

---

After rebooting the router, SWAP will activate automatically. Verify:

```bash
free -m
```

```bash
cat /proc/swaps
```

### Step 4: Verify

```bash
# Check Entware is working
opkg update
opkg list-installed

# Check swap is active
free -m
```

More info: [help.keenetic.com](https://help.keenetic.com/hc/en/articles/360021888880)

## Local Build

```bash
# Standard build
docker build --platform linux/amd64 -t keenetic-entware-flash .

# Build in Russia (with accessible mirrors)
docker build --platform linux/amd64 \
  --build-arg BASE_IMAGE=cr.yandex/mirror/ubuntu:22.04 \
  --build-arg APT_MIRROR=http://mirror.yandex.ru \
  -t keenetic-entware-flash .
```

## USB Clone (Backup / Restore)

USB drives in routers run 24/7 and can wear out. Use `clone.sh` to create a full byte-for-byte backup of your USB drive and restore it to a new one.

### Backup (USB → file)

```bash
# Interactive USB selection
sudo ./clone.sh backup

# Specify device directly
sudo ./clone.sh backup /dev/disk4          # macOS
sudo ./clone.sh backup /dev/sdb            # Linux

# Custom output path
sudo ./clone.sh backup /dev/disk4 ~/backup.img

# Compressed backup (gzip)
sudo ./clone.sh backup --compress
sudo ./clone.sh backup /dev/disk4 --compress
```

Default output: `~/keenetic-backup-YYYY-MM-DD.img`

### Restore (file → USB)

```bash
# Interactive USB selection
sudo ./clone.sh restore backup.img

# Specify device directly
sudo ./clone.sh restore backup.img /dev/disk4

# Restore exact original layout without expanding partition 2
sudo ./clone.sh restore backup.img /dev/disk4 --no-expand
```

- Compressed images (`.img.gz`) are detected automatically
- Backup and restore progress is shown inline with done, total, remaining size, and speed
- Raw images are written exactly, including zero-filled blocks
- When the target drive is larger than the image, partition 2 (ext4 / OPKG) is expanded automatically
- On macOS, automatic ext4 expansion uses Docker because macOS cannot resize ext4 filesystems natively
- The script checks that the image fits on the target disk
- Confirmation is required before writing

## USB Health Check

USB drives in routers run 24/7 and eventually fail. `check.sh` diagnoses a drive's
health and verifies a cloned Entware layout, so you can tell a dying drive from a
good one before trusting it with data.

```bash
# List all disks (no sudo needed) — find your device node
./check.sh list

# Quick check: info, read probes (start/middle/end), speed, read-only fsck
sudo ./check.sh quick /dev/disk4        # macOS
sudo ./check.sh quick /dev/sdb          # Linux

# Full read scan of the whole device (slow, catches bad blocks anywhere)
sudo ./check.sh full /dev/disk4

# Verify a cloned Entware drive: partitions, ext4 fsck, swap, Entware markers
sudo ./check.sh entware /dev/disk4

# Destructive write/verify test — WIPES ALL DATA, only for confirming a suspect drive
sudo ./check.sh write /dev/disk4
```

### Modes

| Mode | What it does |
|------|--------------|
| `list` | Lists every disk (internal + USB). No sudo required. |
| `quick` (default) | Device info, read probes at start/middle/end, sequential read speed, read-only filesystem check. Samples ~12 MiB. |
| `full` | Everything in `quick` plus a full sequential read of the entire device with live progress (percent, avg/instant speed, ETA). Reveals bad blocks anywhere on the drive. |
| `entware` | Verifies a restored Keenetic Entware drive: partition layout, ext4 magic, `e2fsck` integrity, swap partition (recognized by the `SWAP` volume label), and Entware markers (`/opt`, `/bin/opkg`, `/etc/opkg.conf`, `/etc/init.d`). |
| `write` | **Destructive.** Overwrites the first 256 MiB with a random pattern and verifies the read-back. Requires typing `YES`. Use only to confirm a drive is dying. |

### Deep verification (recommended for `entware` and `quick`)

The `entware` and filesystem-check stages need the `e2fsprogs` tools (`e2fsck`,
`debugfs`). On macOS they are not bundled and Homebrew installs them keg-only —
`check.sh` resolves them automatically from the Homebrew keg, but you must install
them first:

```bash
brew install e2fsprogs            # macOS
sudo apt install e2fsprogs        # Debian / Ubuntu / Linux router host
```

Without `e2fsprogs`, `check.sh` still detects partition types via on-disk magic
signatures, but cannot run integrity checks or list filesystem contents.

### Recovering a dying drive

If `full` or a backup aborts with `Input/output error` or
`OSError: [Errno 6] Device not configured`, the drive's controller is failing —
plain `dd` stops at the first bad sector. Use `ddrescue`, which skips errors,
retries, and keeps a map so you can resume after replugging:

```bash
brew install ddrescue                                            # macOS
sudo ddrescue -d -r0 -b 4096 /dev/rdisk4 rescue.img rescue.map   # fast first pass
sudo ddrescue -d -r3 -R      /dev/rdisk4 rescue.img rescue.map   # retry bad zones
```

Then repair and restore the rescued image:

```bash
brew install e2fsprogs
sudo ./clone.sh restore rescue.img /dev/diskN
sudo ./check.sh entware /dev/diskN
```

## Troubleshooting

**"No external USB devices found"** — insert a USB flash drive and try again.

**"Permission denied"** — run with `sudo`:
```bash
sudo ./run.sh
```

**macOS: "Resource busy"** — the script unmounts automatically, but if it fails:
```bash
diskutil unmountDisk /dev/diskN
```

**Docker Hub / GHCR unavailable** — the script will automatically build the image locally using accessible mirrors.

**Entware installer failed to download** — the drive is still ready. The installer is embedded in the Docker image as a fallback. If that also fails, the router will download Entware itself when OPKG is enabled.

### Entware SSH returns `Connection refused` after a reboot

If the Keenetic web interface responds and the boot log shows `/opt` mounted and `rc.unslung` started, check the Dropbear PID file. On affected Entware versions, `S51dropbear` treats any process with the PID in `/opt/var/run/dropbear.pid` as Dropbear. After a reboot, another service such as `tsmb-server` can reuse that PID, leaving port `222` closed. [Entware issue #1260](https://github.com/Entware/entware/issues/1260)

Open the authenticated Keenetic Web CLI at `/a` and run the command below in the **Parse** tab. It shows the PID from the file and the executable currently using that PID.

```text
exec sh -c "read -r pid </opt/var/run/dropbear.pid && echo pid=$pid && /opt/bin/busybox readlink /proc/$pid/exe"
```

If the executable belongs to another service, run the command below. It checks the PID again, saves the old file as `dropbear.pid.stale-<PID>`, and starts Dropbear. Use `start` only. `stop` and `restart` can terminate the other service.

```text
exec sh -c "src=/opt/var/run/dropbear.pid; read -r pid <$src || exit 1; case $pid in ''|*[!0-9]*) exit 1;; esac; exe=$(/opt/bin/busybox readlink /proc/$pid/exe) || exit 1; case $exe in ''|*dropbear*) exit 1;; esac; dst=$src.stale-$pid; [ ! -e $dst ] && [ ! -L $dst ] && /opt/bin/busybox mv $src $dst && /opt/etc/init.d/S51dropbear start"
```

From your computer, use the router's LAN address and confirm that the SSH command returns `0`. If SSH reaches authentication and returns `Permission denied`, try the private key that corresponds to a public key already authorized for `root`.

```bash
ssh -p 222 root@192.168.1.1 'id -u'
```

## License

MIT — see [LICENSE](LICENSE).
