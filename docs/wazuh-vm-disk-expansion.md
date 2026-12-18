# Expanding the Wazuh VM Disk (Ubuntu on ESXi)

How I fixed a nearly full Wazuh server (94% used) by cleaning old alert logs and growing the virtual disk from about 50 GB to 120 GB, without shutting the VM down.

**Date:** 2026-12-18
**VM:** `Wazuh-S1`, Ubuntu 22.04, Wazuh all-in-one (Manager + Indexer + Dashboard)
**Platform:** VMware ESXi 8.0 U3, managed by vCenter
**Result:** root filesystem went from 49 GB (94% used) to 118 GB (39% used)

---

## 1. The problem

`df -h /` showed the root filesystem almost full:

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda2        49G   43G  3.0G  94% /
```

Why this matters for Wazuh: the Indexer stores every alert. When the disk fills up, the Indexer can stop accepting data, and the Dashboard stops showing new alerts. 49 GB is also small for an all-in-one Wazuh server.

Two facts from the output shaped the fix:

- The root filesystem is `/dev/sda2`, a plain partition. It is **not LVM**, so `pvresize` and `lvextend` are not needed.
- The disk had room to grow. The ESXi datastore had about 527 GiB free after the earlier storage upgrade.

## 2. Plan

| Step | What | Where |
|------|------|-------|
| 1 | Find what is using the space | Ubuntu shell |
| 2 | Free a little space so the tools can run | Ubuntu shell |
| 3 | Grow the virtual disk | vSphere (vCenter) |
| 4 | Grow the partition and filesystem | Ubuntu shell |
| 5 | Verify Wazuh still works | Ubuntu shell and Dashboard |
| 6 | Stop the logs from filling the disk again | Cron job |

---

## 3. Step 1: Find what is using the space

### The `du` command

`du` means *disk usage*. It measures how much space files and folders use.

```bash
du -xh /var/log /var/ossec/logs/ --max-depth=2 2>/dev/null | sort -h | tail -15
```

| Part | What it does |
|------|--------------|
| `du` | Measures disk space used |
| `-x` | Stays on one filesystem |
| `-h` | Human-readable sizes (K, M, G) |
| `--max-depth=2` | Only shows folders up to 2 levels deep |
| `2>/dev/null` | Hides error messages |
| `\|` | Pipes the output into the next command |
| `sort -h` | Sorts by size (needs `-h`, or the sizes sort as text and the order is wrong) |
| `tail -15` | Shows the last 15 lines, the biggest items |

Two other forms I use often:

- `du -sh <folder>` prints one total for a folder.
- `du -sh <folder>/*` prints a total for each item inside it.

`df -h` tells you a disk is full. `du -h` tells you what filled it.

### What I found

```text
4.0G   /var/ossec/logs/alerts
4.0G   /var/ossec/logs/alerts/2026
```

Per month:

| Month | Size |
|-------|------|
| Jun | 1.9 GB |
| Jul | 1.4 GB |
| Aug to Dec | about 90 to 160 MB each |

Wazuh rotates alert logs daily but never deletes the old ones. June and July were far bigger than the other months, which points to a noisy rule firing during that time.

> My first attempt used `sort` without `-h`, so the biggest folders did not show up in `tail`. Always use `sort -h` with `du -h`.

---

## 4. Step 2: Free space so the tools can run

At 94% full, even `apt install` and `growpart` can fail because they need a little working space.

Safe cleanup:

```bash
apt clean
journalctl --vacuum-size=100M
```

| Command | What it does |
|---------|--------------|
| `apt clean` | Deletes the downloaded package cache |
| `journalctl --vacuum-size=100M` | Shrinks the systemd journal to 100 MB |

Old Wazuh alert logs (the Dashboard reads alerts from the Indexer, not from these files, so old rotated files are safe to remove):

```bash
rm -rf /var/ossec/logs/alerts/2026/Jun /var/ossec/logs/alerts/2026/Jul
```

Or everything older than 3 days:

```bash
find /var/ossec/logs/alerts/2026 -type f -mtime +3 -delete
```

If the disk is full enough that Wazuh keeps writing, stop the services first so the space stays free:

```bash
systemctl stop wazuh-dashboard wazuh-manager wazuh-indexer
```

### What not to delete

| Path | Why |
|------|-----|
| `/var/lib/wazuh-indexer` | The alert database. Deleting files by hand can corrupt it. Remove old indices through the Dashboard or API instead |
| `/var/ossec/etc` | Config and agent keys |
| `/var/ossec/queue` | Agent queues and state |
| `/usr/share/wazuh-*` | Program files |
| Today's files in `alerts` and `archives` | Still in use |

> If a log file is huge and a running service has it open, `rm` does not free the space until the service restarts. Use `truncate -s 0 <file>` to empty it instead.

---

## 5. Step 3: Grow the virtual disk (vSphere)

1. Delete any snapshots on the VM (right-click the VM, Snapshots, Manage Snapshots). **A VM with snapshots cannot have its disk resized.**
2. Right-click the VM and choose **Edit Settings**.
3. Change **Hard disk 1** from 50 GB to **120 GB** and click OK.

The VM can stay powered on. A virtual disk can grow but never shrink, so pick a size you are comfortable with.

---

## 6. Step 4: Grow the partition and filesystem

### Make Ubuntu see the new size

```bash
echo 1 | tee /sys/class/block/sda/device/rescan
lsblk
```

`lsblk` showed what I needed:

```text
sda      8:0    0   120G  0 disk
├─sda1   8:1    0   512M  0 part /boot/efi
└─sda2   8:2    0  49.5G  0 part /
```

- `sda` is 120G, so Ubuntu sees the bigger disk.
- `sda2` is the **last** partition, so it can grow into the new space. If a swap or other partition sat after it, I would have had to deal with that first.

### Grow the partition, then the filesystem

```bash
apt install -y cloud-guest-utils
growpart /dev/sda 2
resize2fs /dev/sda2
df -h /
```

| Command | What it does |
|---------|--------------|
| `apt install cloud-guest-utils` | Installs `growpart` |
| `growpart /dev/sda 2` | Stretches partition 2 to the end of the disk |
| `resize2fs /dev/sda2` | Grows the ext4 filesystem to fill the partition. Works while mounted ("on-line resizing") |

If the filesystem were XFS instead of ext4, use `xfs_growfs /` in place of `resize2fs`. Check with `lsblk -f`.

If `growpart` fails with a "no space left" error, give it a small temporary workspace and retry:

```bash
mount -t tmpfs -o size=10M tmpfs /tmp
growpart /dev/sda 2
```

### Result

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda2       118G   44G   69G  39% /
```

---

## 7. Step 5: Verify Wazuh

```bash
systemctl status wazuh-indexer wazuh-manager wazuh-dashboard
```

If I had stopped the services, I start them in this order. The Indexer must be up first:

```bash
systemctl start wazuh-indexer
systemctl start wazuh-manager
systemctl start wazuh-dashboard
```

Then open the Dashboard and check:

- New alerts are arriving.
- All agents show as **Active**.

---

## 8. Step 6: Stop the logs from filling the disk again

Wazuh keeps rotated alert and archive logs forever. A weekly cron job removes anything older than 30 days:

```bash
echo '0 3 * * 0 root find /var/ossec/logs/alerts /var/ossec/logs/archives -type f -mtime +30 -delete' > /etc/cron.d/wazuh-log-cleanup
```

| Part | Meaning |
|------|---------|
| `0 3 * * 0` | Every Sunday at 03:00 |
| `root` | Run as root |
| `find ... -mtime +30 -delete` | Delete files older than 30 days in the alerts and archives folders |

This only removes the raw log files. The alerts in the Indexer are not touched.

---

## 9. Problems I hit

| Symptom | Cause | Fix |
|---------|-------|-----|
| `du` output did not show the big folders | `sort` without `-h` sorts sizes as text | Use `sort -h` |
| `du: cannot access '/var/ossec/logs/2026/*'` | Typo: the folder is `/var/ossec/logs/alerts/2026` | Fix the path |
| Not enough space to run `apt` or `growpart` | Disk was 94% full | Clean up first (section 4) |
| Size field greyed out in vSphere Edit Settings | Snapshot exists on the VM | Delete the snapshots |

## 10. What I learned

- Check the filesystem layout before choosing commands. This disk had no LVM, so the LVM steps did not apply.
- `df -h` shows that a disk is full. `du -h | sort -h` shows what filled it.
- Wazuh does not delete old alert logs on its own. Set up cleanup, or the disk fills again.
- You can grow a VM disk and its ext4 filesystem with no downtime, but snapshots block it.
- A noisy rule can cost gigabytes. June and July were 10 times bigger than the other months, which is worth investigating in the Dashboard.

## Quick reference

```bash
# Find what is using space
df -h /
du -xh / --max-depth=3 2>/dev/null | sort -h | tail -15

# Free a little space
apt clean
journalctl --vacuum-size=100M

# After growing the virtual disk in vSphere (no snapshots)
echo 1 | tee /sys/class/block/sda/device/rescan
lsblk
apt install -y cloud-guest-utils
growpart /dev/sda 2
resize2fs /dev/sda2
df -h /

# Verify Wazuh
systemctl status wazuh-indexer wazuh-manager wazuh-dashboard
```
