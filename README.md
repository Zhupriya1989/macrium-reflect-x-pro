<h1 align="center">Macrium Reflect X Pro - Disk Imaging and Bare-Metal Recovery on Windows 10/11</h1>

<p align="center"><i>Macrium Reflect X Pro is a workstation backup suite used by sysadmins, IT contractors, and power users to capture full, differential, and incremental images, clone live disks to SSDs, and boot WinPE recovery media to restore dead systems. This page documents requirements, configuration paths, imaging modes, keyboard shortcuts, CLI flags, and fixes for common Windows 10/11 failures.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-ffa500?style=flat" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Macrium Reflect X Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://zhupriya1989.github.io/macrium-reflect-x-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#mode-comparison">Mode Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Macrium Reflect X Pro combines a block-level imaging engine, a VSS-aware scheduler, and a WinPE-based rescue environment in one Windows application. The build ships the main GUI, a resident scheduler service, a CBT (Changed Block Tracker) filter driver, and a media builder for USB or ISO recovery.

### What It Does

Captures sector-level images of entire disks, individual partitions, or selected folders; writes them to local, network, or cloud targets; and restores them to the same or dissimilar hardware through injected drivers. Disk cloning covers HDD-to-SSD migration with automatic 4K alignment.

### Who It Is For

Windows administrators maintaining fleets of workstations, technicians performing hardware migrations, and advanced home users who need a verified, bootable rollback point. The Pro tier adds incremental forever, ransomware protection, and MBR2GPT conversion.

### What Ships in the Build

The installer bundles ReflectBin.exe (CLI), the ReflectService scheduler, the CBT driver, Macrium Reflect Boot Menu integration, and the Reflect Rescue Media Builder. Rescue media can be generated for WinPE 11, WinPE 10, or Windows RE.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 1809 (x64) | Windows 11 23H2 or later |
| CPU | 1.0 GHz dual-core | 2.5 GHz quad-core or higher |
| RAM | 2 GB | 8 GB |
| Display | 1024x768 | 1920x1080 |
| Storage | 1 GB for app, target 1.5x image size | SSD target with 2.5x image size free |
| Rescue Media | 1 GB USB 2.0 stick or ISO burned to DVD | 4 GB USB 3.0 stick, WinPE 11 |

## Key Features

* **Full and Incremental Images** , captures a base full image then subsequent deltas using the CBT driver to read only changed blocks.
* **Live Disk Clone** , duplicates a running system disk to a target SSD while the OS stays online.
* **WinPE Rescue Media** , builds a bootable USB or ISO that restores images to bare metal.
* **Dissimilar Hardware Restore** , injects storage and chipset drivers into the restored image for new motherboards.
* **Ransomware Protection** , signs image files and blocks modification by unauthorized processes.
* **Verified Backups** , hashes each image on completion and logs SHA-256 for integrity checks.
* **MBR2GPT Migration** , converts legacy MBR system disks to GPT/UEFI during restore or clone.
* **Retention Policies** , keeps N full plus M incremental backups and prunes the oldest sets automatically.

## Configuration

### Configuration files and folders

| Path | Purpose |
|------|---------|
| `%PROGRAMDATA%\Macrium\Reflect` | Master store for schedules, XML job definitions, and default settings |
| `%PROGRAMDATA%\Macrium\Reflect\Logs` | Per-job operation logs, VSS logs, and verify results |
| `%PROGRAMDATA%\Macrium\Reflect\Scripts` | Pre and post backup PowerShell or batch hooks |
| `%APPDATA%\Macrium\Reflect` | Per-user UI state, recent destinations, column layouts |
| `%LOCALAPPDATA%\Macrium\Reflect` | Cached manifest data and temporary mount points for image browsing |
| `%PROGRAMDATA%\Macrium\Reflect\RescueMedia` | Rescue media build profiles and injected driver store |

### Key settings

| Setting | Default | Notes |
|---------|---------|-------|
| Background scheduler | Enabled | Service name ReflectService, runs as LocalSystem |
| Update channel | Stable | Switch to Beta for early 10.x point releases |
| Ransomware protection | Off | Enable after initial full image; requires signature store |
| VSS snapshot mode | Automatic | Force software VSS if hardware provider stalls |
| Log verbosity | Normal | Raise to Verbose per job for driver-level diagnosis |
| Telemetry | Minimal crash reporting | Disable in Settings > Privacy for air-gapped hosts |
| Default compression | Medium | High cuts size ~15 percent at ~40 percent longer runtime |

## Mode Comparison

| Imaging Mode | Typical CPU | Image Size vs Full | Runtime Impact | Best For |
|--------------|-------------|--------------------|----------------|----------|
| Full | 15-25 percent | 100 percent | Baseline | Monthly cold backups, archival sets |
| Differential | 12-20 percent | 20-40 percent | Fast | Weekly rotations where restore speed matters |
| Incremental | 8-15 percent | 3-8 percent | Fastest | Daily scheduled backups to NAS or cloud |
| Incremental Forever | 8-15 percent | 3-8 percent | Fastest | Long chains with automated retention pruning |
| Clone (live) | 25-45 percent | N/A (raw copy) | Heavy | SSD migration, hardware refresh |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Create a new backup job | Ctrl+N |
| Open existing XML definition | Ctrl+O |
| Save current job | Ctrl+S |
| Start the selected backup now | F5 |
| Cancel running operation | Esc |
| Mount image as virtual drive | Ctrl+M |
| Dismount selected virtual drive | Ctrl+Shift+M |
| Open log viewer | Ctrl+L |
| Refresh disk inventory | F5 (focus in disk pane) |
| Open Rescue Media Builder | Ctrl+R |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `-e` | XML file path | Execute the backup or restore definition in the specified XML |
| `-full` | none | Force a full image regardless of existing chain |
| `-diff` | none | Run a differential against the last full |
| `-inc` | none | Run an incremental against the last chain point |
| `-v` | none | Verify the resulting image after write |
| `-w` | none | Wait for completion and return exit code to parent process |
| `-r` | Image file path | Restore the specified image to the target disk |
| `-log` | Log file path | Redirect operation output to a custom log file |

```bash
"C:\Program Files\Macrium\Reflect\ReflectBin.exe" -e "D:\Jobs\workstation-full.xml" -v -w -log "D:\Logs\run.log"
```

| Exit Code | Meaning |
|-----------|---------|
| 0 | Operation completed successfully |
| 1 | Backup completed with warnings (verification skipped or partial) |
| 2 | Backup failed due to VSS or I/O error |
| 3 | XML definition invalid or missing target |
| 4 | Operation cancelled by user or service shutdown |

## Troubleshooting

### VSS snapshot fails with 0x80042306

The shadow copy provider times out or reports insufficient storage, usually on volumes with heavy write activity or too-small shadow storage.

1. Open an elevated command prompt and run `vssadmin list writers` to confirm no writer is in failed state.
2. Increase shadow storage with `vssadmin resize shadowstorage /for=C: /on=C: /maxsize=15%`.
3. Restart the Volume Shadow Copy service and the ReflectService service.
4. Rerun the job; if it persists, switch the job's VSS mode to software in the backup definition.

### Rescue media does not see the internal NVMe disk

WinPE boots but the disk list is empty, indicating a missing storage driver in the rescue environment.

1. Boot the affected host from the USB and confirm the disk is absent in the rescue disk list.
2. Rebuild rescue media on a working host, choosing WinPE 11 with "Include storage drivers" checked.
3. Add the vendor NVMe driver manually via Rescue Media Builder > Drivers > Add.
4. Boot the rebuilt media and recheck; then restore the image to the visible target.

### Incremental backup reports an invalid chain

The CBT filter driver was bypassed or the previous delta was deleted, breaking the reference chain.

1. Open the job log under `%PROGRAMDATA%\Macrium\Reflect\Logs` and locate the last valid entry.
2. Confirm the required parent file exists at the configured destination.
3. Run a full image to re-establish the base, then resume incremental scheduling.
4. Enable ransomware protection to prevent accidental chain deletion by third-party tools.

### Restore to dissimilar hardware blue-screens on boot

The restored Windows image lacks the storage or chipset driver the new motherboard needs.

1. During restore, select "Restore with ReDeploy" and confirm the target hardware profile.
2. Supply the new platform's storage and chipset driver INF files when prompted.
3. Complete the restore and boot into safe mode to allow driver installation.
4. Reboot normally; if BSOD persists, redo ReDeploy and inject additional network drivers.

## FAQ

### Can I restore an image made on an MBR disk to a UEFI-only board?

Yes. The MBR2GPT conversion step runs during restore or clone, converting the system partition table and writing the EFI boot entries required by UEFI firmware. Do not enable it when restoring to a legacy BIOS board.

### How does the CBT driver affect restore accuracy?

CBT records changed blocks at the sector level, so incrementals capture only deltas since the last image. If the driver was unloaded or a third-party snapshot tool interfered, the next incremental expands to a differential automatically to preserve consistency.

### Does Reflect X Pro write to network shares and cloud targets simultaneously?

A single job definition can fan out to multiple destinations, including SMB shares and supported cloud providers, with each target verified independently. Per-destination retention is configured in the same XML job.

## Notes

Macrium Reflect and Reflect X are trademarks of Paramount Software UK Ltd. Windows, WinPE, and VSS are trademarks of Microsoft Corporation. Documentation here reflects the Reflect X Pro build for Windows 10/11; feature availability may vary by licensed edition and point release.