# Upgrading an ESXi Host Disk with Clonezilla (500 GB to 1 TB SSD)

How I replaced the boot and datastore disk of a standalone ESXi 8.0 U3 host with a larger SSD, kept every VM, and grew the VMFS datastore to use the new space.

**Date:** 2026-12-18
**Host:** Dell OptiPlex 7040, VMware ESXi 8.0 Update 3
**Result:** datastore grew from about 349 GiB to about 826 GiB, all 3 VMs preserved

---

## 1. The problem

The 500 GB disk in the OptiPlex was almost full: 348.75 GiB datastore, 50.73 GiB free. The host has no spare drive bay, so I could not just add a second disk.

I had an unused 1 TB SATA SSD. The plan was to clone the old disk onto the SSD, boot from the SSD, and then grow the datastore into the extra space.

## 2. Plan

| Step | What | Tool |
|------|------|------|
| 1 | Clone old disk to the new SSD | Clonezilla Live (USB) |
| 2 | Boot from the SSD and mount the datastore | `esxcli` |
| 3 | Grow the partition to the end of the disk | `partedUtil` |
| 4 | Grow the VMFS filesystem into the partition | `vmkfstools` |
| 5 | Bring the VMs back | Host Client / vCenter |

## 3. Before you start

- Back up the important VMs (DC, vCenter if it runs here) to another disk or host.
- Shut down all VMs and put the host in maintenance mode.
- Connect the new SSD to the host. I used a USB-to-SATA adapter because there was no free internal slot.
- Boot the host from the Clonezilla Live USB.
- **Keep the old disk untouched.** It is the rollback plan.

> Warning: Clonezilla erases the target disk. Always check the disk names and sizes on the confirmation screen before you press `y`.

---

## 4. Step 1: Clone the disk with Clonezilla

### Menu choices

| Screen | Choice | Why |
|--------|--------|-----|
| Mode | `device-device` (disk to local disk) | Copies one whole disk straight onto another |
| Setup | Expert mode | Needed to see the partition table options |
| Partition table option | **`-k0` Use the partition table from the source disk** | Keeps ESXi's system partitions at the same size and position, so the host still boots |
| Copy logs to USB | `-plu` (Yes) | Keeps the Clonezilla log on the USB stick for troubleshooting |
| When finished | `-p poweroff` | I had to swap the drives anyway |

### Why `-k0` and not `-k1`

- **`-k0`** copies the exact layout of the old disk. The extra space at the end of the new disk stays empty until I grow into it later.
- **`-k1`** stretches every partition by the size ratio, including ESXi's system partitions. That changes a layout ESXi expects, and it still would not grow the VMFS filesystem inside the datastore partition.

### The command Clonezilla built

```bash
/sbin/ocs-onthefly -g auto -e1 auto -e2 -r -j2 -sfsck -k0 -plu -p poweroff -f sda -d sdc
```

What each part means (from Clonezilla's expert-mode descriptions):

| Option | Meaning |
|--------|---------|
| `-g auto` | Reinstall the boot loader on the target if needed (auto-detect) |
| `-e1 auto` | Adjust the disk geometry automatically |
| `-e2` | Use the disk's own geometry when restoring the partition table |
| `-r` | Resize the filesystem to fit the target partition (does not apply to VMFS) |
| `-j2` | Also copy the hidden data between the partition table and the first partition |
| `-sfsck` | Skip the filesystem check on the source |
| `-k0` | Use the partition table from the source disk |
| `-plu` | Copy the log files to the Clonezilla USB drive |
| `-p poweroff` | Power off when the clone finishes |
| `-f sda` | Source disk (old 500 GB drive) |
| `-d sdc` | Destination disk (new 1 TB SSD) |

### Check before pressing `y`

Clonezilla shows a warning: *"The existing data on this hard disk/partition(s) will be overwritten"*. Read the destination line. It must show the **1 TB SSD**, not the old disk.

In my case `sdc` was the 1 TB SSD (953.9 GiB). The `sdc1` line under it was only the old NTFS partition that covered the whole SSD. It is a partition of `sdc`, not a different disk.

### After the clone

1. Wait for the power off.
2. Remove the Clonezilla USB.
3. Remove the old disk and store it safely.
4. Install the SSD where the old disk was and boot.

---

## 5. Step 2: ESXi boots, but no datastore (expected)

ESXi booted from the SSD with its configuration intact (hostname, IPs, vCenter link). But the Host Client showed:

- "No datastores have been configured on the host"
- Storage: 0
- All 3 VMs: **Invalid**

The VMs were fine. The datastore just was not mounted.

### Why

The VMFS volume remembers the ID of the disk it was created on. After cloning, it sits on a different disk, so ESXi treats it as an **unresolved snapshot volume** and does not mount it automatically.

### Fix: mount it (keeps the same UUID)

Enable SSH on the host first (Host, Actions, Services, Enable Secure Shell).

```bash
# Show volumes ESXi found but did not mount
esxcli storage vmfs snapshot list

# Mount by label WITHOUT resignaturing (keeps VM paths valid)
esxcli storage vmfs snapshot mount -l "ESXI-01"

# Confirm it is mounted
esxcli storage filesystem list
```

| Command | What it does |
|---------|--------------|
| `esxcli storage vmfs snapshot list` | Lists VMFS volumes that look like snapshots/copies. "Can mount: true" means it is safe to mount |
| `esxcli storage vmfs snapshot mount -l <label>` | Mounts the volume and keeps its original UUID |
| `esxcli storage filesystem list` | Lists all mounted filesystems with size and free space |

At this point the datastore was still **about 374 GB** (the old size). The extra space was not used yet.

---

## 6. Step 3: Grow the partition

The disk layout showed 476.93 GiB of free space after partition 8 (the VMFS partition).

### Find the disk

The device name is long and full of underscores, so I let the shell fill it in:

```bash
DISK=$(ls /vmfs/devices/disks/ | grep PNY | grep -v ':')
echo $DISK
```

### Read the partition table

```bash
partedUtil getptbl /vmfs/devices/disks/$DISK
partedUtil getUsableSectors /vmfs/devices/disks/$DISK
```

Example output from my disk (yours will differ):

```text
gpt
124519 255 63 2000409264
1 64 204863 C12A7328F81F11D2BA4B00A0C93EC93B systemPartition 128
5 208896 8595455 EBD0A0A2B9E5443387C068B6B72699C7 linuxNative 0
6 8597504 16984063 EBD0A0A2B9E5443387C068B6B72699C7 linuxNative 0
7 16986112 268435455 4EB2EA3978554790A79EFAE495E21F8D vmfsl 0
8 268437504 1000215182 AA31E02A400F11DB9590000C2911D1B8 vmfs 0

34 2000409230        <- first and last usable sector
```

- Partition 8 (`vmfs`) is the datastore partition.
- Its **start sector** is `268437504`. This number must not change.
- The **last usable sector** is `2000409230`.

### Resize partition 8 to the end of the disk

```bash
partedUtil resize /vmfs/devices/disks/$DISK 8 268437504 2000409230
```

Format: `partedUtil resize <disk> <partition number> <start sector> <end sector>`

> Warning: if you type a wrong start sector, you can damage the partition table. Copy the start sector from your own `getptbl` output. Do not reuse my numbers.

Check the result:

```bash
partedUtil getptbl /vmfs/devices/disks/$DISK
```

Partition 8 should now end at the last usable sector.

---

## 7. Step 4: Grow the VMFS filesystem

```bash
vmkfstools --growfs "/vmfs/devices/disks/$DISK:8" "/vmfs/devices/disks/$DISK:8"
```

`--growfs` expands the VMFS filesystem to fill its (now larger) partition. No output means success.

### What went wrong for me

The command failed with:

```text
Not found
Error: No such file or directory
```

Things I checked that were fine: the device path existed, the partition was the right size (`ls -l` showed ~826 GiB), `esxcli storage vmfs extent list` showed the volume on partition 8, and a rescan (`esxcli storage core adapter rescan --all`, `vmkfstools -V`) changed nothing.

The Host Client "Increase capacity" wizard also failed. It kept sending me to the "New datastore" wizard, and after the partition resize that wizard showed *"No devices with free space"* (the free space was already inside partition 8).

**My best explanation** (not confirmed): the volume was still mounted as an unresolved snapshot volume, so the grow command could not match it to the new disk.

### Fix: resignature the volume

> Trade-off: resignaturing gives the datastore a **new UUID**. The VMs must be registered again. Only use it when the mount-only route does not work.

1. Unregister the 3 Invalid VMs in the Host Client (files stay on disk).
2. Unmount and resignature:

```bash
esxcli storage filesystem unmount -l ESXI-01
esxcli storage vmfs snapshot resignature -l ESXI-01
esxcli storage filesystem list
```

The datastore came back as `snap-14c02ab2-ESXI-01`, mounted, same 374 GB.

3. Run the grow command again:

```bash
vmkfstools --growfs "/vmfs/devices/disks/$DISK:8" "/vmfs/devices/disks/$DISK:8"
esxcli storage filesystem list
```

This time it worked:

| | Size | Free |
|---|------|------|
| Before | 374,467,461,120 bytes | 54,467,231,744 bytes |
| After | 886,642,311,168 bytes | 566,633,693,184 bytes |

The Host Client displays GiB: **825.75 GiB capacity, 527.72 GiB free**.

---

## 8. Step 5: Bring the VMs back

1. In the Host Client, open **Storage**, then **Datastore browser**.
2. Open each VM folder, right-click the `.vmx` file, and choose **Register VM**.
3. Exit maintenance mode on the host.
4. Power on the domain controller first, then the other VMs.
5. When asked *"Did you move or copy this VM?"*, answer **I moved it**.

### Why "I moved it"

| Answer | What happens |
|--------|--------------|
| **I moved it** | Keeps the VM's UUID and MAC addresses. DHCP, DNS records and Windows licensing stay the same |
| I copied it | Creates a new UUID and new MAC addresses. This can break DHCP/DNS and Windows may treat the DC as a new machine |

I knew the VM was moved (the old disk was out of the host), so **I moved it** was correct.

### vCenter

My host is managed by vCenter. For a short time vCenter showed the VMs as `(inaccessible)` because it still remembered the old datastore ID. After the host refreshed, they showed as **Normal** again without any manual cleanup. Do not use "Delete from Disk" while cleaning up the inventory. "Remove from Inventory" keeps the files.

The `vCLS-...` VM shown in the inventory is vCenter's own cluster helper VM. Leave it alone.

---

## 9. Problems I hit

| Symptom | Cause | Fix |
|---------|-------|-----|
| No datastore, VMs "Invalid" after boot | Cloned VMFS looks like an unresolved snapshot | `esxcli storage vmfs snapshot mount -l <label>` |
| Datastore still the old size after mount | Mounting does not grow anything | `partedUtil resize`, then `vmkfstools --growfs` |
| "Increase capacity" opens the New datastore wizard | Host Client wizard did not treat the volume as expandable | Grow from the shell instead |
| New datastore wizard says "No devices with free space" | Partition 8 already took all the free space | Expected after the partition resize. Cancel the wizard |
| `vmkfstools --growfs` says "Not found" | Volume was mounted as an unresolved snapshot | Resignature the volume, then run it again |
| VMs "inaccessible" in vCenter | vCenter kept the old datastore ID | Wait for refresh, or remove from inventory and re-register |
| Cannot rename the datastore | Possibly a name conflict with a stale entry in vCenter | Optional. Rename in vCenter or use `vim-cmd hostsvc/datastore/rename <old> <new>` |

---

## 10. After the upgrade

- Check the DC and Wazuh work, not just that they power on.
- **Disable SSH** on the host when finished (Host, Manage, Services, Disable Secure Shell). The warning triangle on the host in vCenter can be the "SSH is enabled" alert.
- Keep the old 500 GB disk for a week or two as a backup before wiping it.

## 11. What I learned

- Clonezilla can clone an ESXi disk, but the datastore will not mount by itself on the new disk.
- `-k0` is the safe option for ESXi. It keeps the system partition layout the same.
- Cloning does not grow a datastore. That takes a partition resize and a `--growfs`.
- Mounting without resignaturing keeps VM paths valid. Resignature is the fallback and means re-registering the VMs.
- Always check the source and target disk before pressing `y`.
- Keep the original disk untouched until the new one is proven.

## Quick reference

```bash
# 1. Mount the unresolved datastore
esxcli storage vmfs snapshot list
esxcli storage vmfs snapshot mount -l "<label>"

# 2. Find the disk and read its layout
DISK=$(ls /vmfs/devices/disks/ | grep PNY | grep -v ':')
partedUtil getptbl /vmfs/devices/disks/$DISK
partedUtil getUsableSectors /vmfs/devices/disks/$DISK

# 3. Grow the VMFS partition to the end of the disk
partedUtil resize /vmfs/devices/disks/$DISK <partnum> <start sector> <last usable sector>

# 4. Grow the filesystem (resignature first if this fails with "Not found")
vmkfstools --growfs "/vmfs/devices/disks/$DISK:<partnum>" "/vmfs/devices/disks/$DISK:<partnum>"

# 5. Verify
esxcli storage filesystem list
```
