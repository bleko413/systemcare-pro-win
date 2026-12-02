<h1 align="center">Systemcare Pro - Windows Optimization and Maintenance Suite for Windows 10/11</h1>

<p align="center"><i>Systemcare Pro manages startup entries, disk cleanup, defragmentation, driver update checks, and privacy trace removal. It runs on Windows 10 and 11 as a desktop utility with a tray component. Configuration is stored per user and per machine, with scheduled tasks handling recurring maintenance.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-0a7ea4?style=flat&labelColor=1f2328" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Systemcare Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://bleko413.github.io/systemcare-pro-win/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Overview

Systemcare Pro is a system optimization and maintenance utility for Windows 10 and 11. The build installs a desktop application and a background service that together handle startup program management, disk cleanup, defragmentation, driver update checks, and removal of privacy-related traces such as recent file lists, browser cache paths, and run history entries. Home and office machines are handled by the same binary; the difference is which modules the user enables.

The application sits above the Windows shell and filesystem: it reads and writes registry run keys, the Startup folder, Task Scheduler entries, and volume metadata through the standard Win32 APIs, then applies cleanup and defragmentation through the same NTFS interfaces Explorer uses. Users choose which modules run, which volumes are targeted, and whether driver checks report only or also download; the product pre-configures default schedules, a baseline exclusion list for system folders, and the trace categories included in a standard privacy sweep.

## Capabilities

* Enumerates and toggles entries in HKCU and HKLM Run keys, the per-user and all-users Startup folders, and scheduled tasks tagged as logon triggers.
* Scans selected volumes for temporary files, Windows Update cache, thumbnail cache, and browser profile caches, then deletes them on confirmation.
* Runs NTFS defragmentation on hard disks and sends TRIM to solid-state drives through the volume IOCTL path.
* Checks installed driver versions against a vendor catalog and reports available updates per device, with an optional download step.
* Clears recent documents, Run dialog history, Explorer address bar history, and Jump List entries on demand or on a schedule.
* Exposes service control for a small set of Windows services so they can be set to manual or disabled from the same window.
* Provides a tray menu with pause, resume, and last-run status for scheduled maintenance jobs.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 version 1809 (x64) | Windows 11 22H2 or later |
| CPU | 1.6 GHz dual-core | 2.4 GHz quad-core |
| RAM | 2 GB | 8 GB |
| Network | Required for driver checks | Broadband, 10 Mbps or faster |
| Storage | 300 MB free on system volume | 1 GB free, SSD for defrag target |
| Elevation | Standard user for scans | Administrator for cleanup and service changes |

## Edition Comparison

| Edition | Machines covered | Modules included | Scheduled maintenance | Driver catalog updates | Best for |
|---------|------------------|------------------|-----------------------|------------------------|----------|
| Free | 1 | Cleanup, startup manager | Manual only | Weekly, read-only | Single home PC with occasional cleanup |
| Home | 3 | Cleanup, startup, defrag, privacy | Daily, weekly, monthly | Daily, download enabled | Household PCs and laptops |
| Office | 10 | All Home modules plus service control and driver download | Hourly to monthly | Daily, download and staging | Small office fleets without a domain tool |
| Technician | 25 (per seat) | All modules, plus offline scan profiles and exportable run reports | Configurable per profile | Daily, download and staging | Repair benches and IT support staff |

Pick Free or Home when maintenance is occasional and one or a few machines are involved. Office and Technician add scheduled breadth and reporting for environments where several PCs need the same routine applied without a domain controller in the loop.

## Configuration Reference

Systemcare Pro keeps per-user settings and machine-wide job data in the following locations.

| Path | Purpose |
|------|---------|
| `%LOCALAPPDATA%\SystemcarePro\config.json` | Per-user module toggles, exclusion list, and scheduling preferences |
| `%LOCALAPPDATA%\SystemcarePro\cache\` | Driver catalog snapshots and scan result cache |
| `%APPDATA%\SystemcarePro\logs\` | Per-run cleanup and defrag logs, rotated at 20 MB |
| `%PROGRAMDATA%\SystemcarePro\jobs\` | Machine-wide scheduled job definitions and last-run state |
| `%PROGRAMDATA%\SystemcarePro\quarantine\` | Files held before deletion when safe mode is enabled |

## Everyday Usage

* Open the Startup tab and disable unused logon entries by unchecking them; changes apply at the next sign-in.
* Run a cleanup scan on the system volume, review the category totals, then confirm deletion of the listed paths.
* Select a hard disk under the Defrag tab and start a manual pass, or let the weekly job run from the tray menu.
* Check the Drivers tab, review the version column per device, and download only the updates you intend to install.

## FAQ

### Does the defragmentation module run on solid-state drives?

It detects SSD media through the storage query API and sends TRIM instead of a full defrag pass. Hard disks receive the standard defragmentation routine. The two paths are chosen automatically per volume.

### What happens to files flagged by the privacy sweep?

By default they are deleted after confirmation. If safe mode is enabled in `%LOCALAPPDATA%\SystemcarePro\config.json`, files move to the quarantine folder under `%PROGRAMDATA%\SystemcarePro\quarantine\` and can be restored for 14 days.

### Can scheduled maintenance run while the user is signed out?

Yes, if the job is registered under `%PROGRAMDATA%\SystemcarePro\jobs\` and the installing account has the log on as a batch job right. Jobs registered per user only run while that user is signed in.

### How are driver updates selected for download?

The Drivers tab lists each device with its installed version and the catalog version. Downloads are per device and per update, and nothing is installed without a separate confirmation step. Catalog snapshots are cached before download so the check works offline afterward.

## Notes

Systemcare Pro is a product of its respective publisher. Windows, NTFS, and Task Scheduler are trademarks of Microsoft Corporation. Refer to the vendor's documentation for the current feature set and licensing terms of each edition.