# Parrot OS on ESXi: Screen Resize and Copy/Paste Fix

Lab: KingSecure homelab (`10.10.10.0/24`)
Date: 2026-12-19

## Environment

- Guest: Parrot OS 7.x Security Edition (AMD64 ISO), KDE Plasma 6
- Host: ESXi Host 2 (Dell T620, `10.10.10.9`)
- Console: VMware Workstation connected to the ESXi host
- Guest tools: `open-vm-tools` and `open-vm-tools-desktop` (installed with the OS)

## Problem 1: Screen stays small and does not resize

### Symptoms

- The guest desktop sat in the middle of the console window with black borders.
- `open-vm-tools` was running (`systemctl status open-vm-tools` showed `active (running)`).
- View > Autosize > Autofit Guest and Fit Guest Now did nothing.

### Cause

Parrot 7 uses KDE Plasma on **Wayland** by default. Auto-resize in VMware guests is a known problem with Plasma on Wayland. The same reports show it working on X11.

### Fix that worked: log in with the Plasma (X11) session

1. Log out of Parrot.
2. On the login screen, open the session menu.
3. Choose **Plasma (X11)**.
4. Log in. The screen now resizes with the console window.

**Plasma (X11) was the fix for the resize problem.**

### Other things tried or changed

- Total video memory set to 128 MB (Edit Settings > Video card).
- Guest OS type: Debian GNU/Linux 13 (64-bit) is the correct choice for Parrot 7, which is based on Debian 13. "Other Linux (64-bit)" is only a fallback.
- Do not run the installer from the "Install VMware Tools" disc on Linux. It conflicts with `open-vm-tools`. Eject the disc instead:

```bash
sudo umount "/media/orion/VMware Tools"
sudo eject /dev/sr0
```

## Problem 2: Copy and paste does not work

### Cause

ESXi disables clipboard sharing between a VM and the console by default, for security.

### Fix

1. Shut the VM down.
2. Open Edit Settings > VM Options > Advanced > Edit Configuration.
3. Add these three parameters:

| Name | Value |
|---|---|
| `isolation.tools.copy.disable` | `FALSE` |
| `isolation.tools.paste.disable` | `FALSE` |
| `isolation.tools.setGUIOptions.enable` | `TRUE` |

4. Save and power the VM on.
5. Log in with the **Plasma (X11)** session.
6. Check that the clipboard helper is running:

```bash
pgrep -a vmtoolsd
```

You should see two processes. One of them runs with `-n vmusr`. If it is missing, run `sudo systemctl restart open-vm-tools` and log in again.

7. Test. Use `Ctrl+Shift+V` to paste into a terminal.

Result: copy and paste works.

## Windows VMs

- The same three parameters apply, set per VM.
- Windows needs the official VMware Tools (not `open-vm-tools`). In vSphere use Actions > Guest OS > Install VMware Tools, then run `setup64.exe` and choose Typical.
- Clipboard sharing links each VM to the PC clipboard. Text can move VM to VM through the PC clipboard when both VMs have it enabled.
- Leave clipboard sharing off on `Win10-C2` (intentionally unpatched) and on the domain controller `WinServer25-01`. Use RDP where a clipboard is needed.

## Quick checklist for a new Parrot VM

1. Create the VM with the Debian 13 (64-bit) guest OS type, EFI firmware with Secure Boot off, and the VMXNET3 NIC.
2. Install from the AMD64 ISO.
3. Run `sudo parrot-upgrade` and reboot.
4. Confirm `open-vm-tools` and `open-vm-tools-desktop` are installed and running.
5. Add the three clipboard parameters (VM powered off).
6. Log in with **Plasma (X11)**.
7. Set a static IP in the lab range.
8. Take a clean snapshot.

## Notes

- Do not use the "Tuned" Parrot image on this cluster. It targets a newer CPU baseline, and the cluster uses Sandy Bridge EVC.
- Turn SSH off on the ESXi hosts when it is not in use.
