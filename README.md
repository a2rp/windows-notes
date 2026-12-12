# Windows Notes

A detailed beginner-friendly course for learning Windows desktop use, system administration, security, troubleshooting, and development workflows. The main path focuses on Windows 11 client editions; Windows Server administration is outside this course. UI steps and feature availability can vary by Windows release and edition, so each version-sensitive topic points to current Microsoft documentation.

> **Progress:** 25 of 30 chapters completed. Completed chapters include explanations, practical examples, exercises, challenge solutions, and references.

## Who this is for

These notes are for people who want to use, maintain, secure, and troubleshoot a Windows PC, including learners setting up a development machine. No administrator experience is required. The course explains when a task needs elevated privileges and marks risky operations clearly.

## Scope and version notes

The course focuses on Windows 11 client editions. Windows 10 material is labeled as legacy because Microsoft support ended on October 14, 2025; check Microsoft lifecycle information for any edition-specific exceptions. Windows Server, domain-controller deployment, enterprise imaging, and organization-wide endpoint management are separate subjects. Settings layouts and feature availability depend on release, edition, device hardware, region, and administrator policy.

## What you will learn

- Navigate Windows, manage files, storage, apps, accounts, devices, and settings.
- Understand permissions, updates, networking, Windows Security, backup, and recovery.
- Use Task Manager, Event Viewer, Terminal, Command Prompt, and PowerShell.
- Set up WSL and a developer workflow, automate routine tasks safely, and diagnose common problems.

## How to study safely

1. Follow chapters in order and try examples in a standard user account first.
2. Read a command before running it; examples that change system settings are labeled and should be tried only when you understand the effect.
3. Back up important files before disk, recovery, registry, or reinstall exercises. Never share a BitLocker recovery key or account password.
4. Use a disposable test folder or virtual machine for scripts and administrative experiments.
5. Check Settings and Microsoft documentation on your own Windows version because menus and capabilities change.

## Course contents

| Chapter | Topic | Status |
| --- | --- | --- |
| [Windows Overview, Editions, and Versioning](./chapters/001-windows-overview-editions-and-versioning.md) | Windows Overview, Editions, and Versioning | Complete |
| [Desktop, Start, Taskbar, and Virtual Desktops](./chapters/002-desktop-start-taskbar-and-virtual-desktops.md) | Desktop, Start, Taskbar, and Virtual Desktops | Complete |
| [Settings, Display, Sound, and Accessibility](./chapters/003-settings-display-sound-and-accessibility.md) | Settings, Display, Sound, and Accessibility | Complete |
| [File Explorer, Files, Folders, Paths, and Search](./chapters/004-file-explorer-files-folders-and-search.md) | File Explorer, Files, Folders, Paths, and Search | Complete |
| [Drives, Storage, and File Systems](./chapters/005-drives-storage-and-file-systems.md) | Drives, Storage, and File Systems | Complete |
| [Installing and Managing Applications](./chapters/006-installing-and-managing-applications.md) | Installing and Managing Applications | Complete |
| [User Accounts and Profiles](./chapters/007-user-accounts-and-profiles.md) | User Accounts and Profiles | Complete |
| [Permissions, Administrator Accounts, and UAC](./chapters/008-permissions-administrator-and-uac.md) | Permissions, Administrator Accounts, and UAC | Complete |
| [Windows Update, Drivers, and Device Manager](./chapters/009-windows-update-drivers-and-device-manager.md) | Windows Update, Drivers, and Device Manager | Complete |
| [Windows Security: Defender, Firewall, SmartScreen, and BitLocker](./chapters/010-windows-security-defender-firewall-and-bitlocker.md) | Windows Security: Defender, Firewall, SmartScreen, and BitLocker | Complete |
| [Privacy Settings and App Permissions](./chapters/011-privacy-settings-and-app-permissions.md) | Privacy Settings and App Permissions | Complete |
| [Networking: Wi-Fi, IP, DNS, and Troubleshooting](./chapters/012-networking-wifi-ip-dns-and-troubleshooting.md) | Networking: Wi-Fi, IP, DNS, and Troubleshooting | Complete |
| [Printers, Bluetooth, USB, and File Sharing](./chapters/013-printers-bluetooth-usb-and-file-sharing.md) | Printers, Bluetooth, USB, and File Sharing | Complete |
| [Backup, OneDrive, and File History](./chapters/014-backup-onedrive-and-file-history.md) | Backup, OneDrive, and File History | Complete |
| [Recovery, Safe Mode, Reset, and Reinstall](./chapters/015-recovery-safe-mode-reset-and-reinstall.md) | Recovery, Safe Mode, Reset, and Reinstall | Complete |
| [Task Manager, Startup Apps, and Performance](./chapters/016-task-manager-startup-and-performance.md) | Task Manager, Startup Apps, and Performance | Complete |
| [Event Viewer, Reliability Monitor, and Diagnostics](./chapters/017-event-viewer-reliability-monitor-and-diagnostics.md) | Event Viewer, Reliability Monitor, and Diagnostics | Complete |
| [Windows Terminal, Command Prompt, and PowerShell](./chapters/018-windows-terminal-command-prompt-and-powershell.md) | Windows Terminal, Command Prompt, and PowerShell | Complete |
| [PowerShell Basics and Pipelines](./chapters/019-powershell-basics-and-pipelines.md) | PowerShell Basics and Pipelines | Complete |
| [Scripting, Automation, and Scheduled Tasks](./chapters/020-scripting-automation-and-scheduled-tasks.md) | Scripting, Automation, and Scheduled Tasks | Complete |
| [Registry and System Configuration Safely](./chapters/021-registry-and-system-configuration-safely.md) | Registry and System Configuration Safely | Complete |
| [Services, Users, Groups, and Administration](./chapters/022-services-users-groups-and-administration.md) | Services, Users, Groups, and Administration | Complete |
| [WSL: Linux Environment and Files](./chapters/023-wsl-linux-environment-and-files.md) | WSL: Linux Environment and Files | Complete |
| [Virtualization, Hyper-V, and Windows Sandbox](./chapters/024-virtualization-hyper-v-and-sandbox.md) | Virtualization, Hyper-V, and Windows Sandbox | Complete |
| [Developer Environment: Git, VS Code, and PATH](./chapters/025-developer-environment-git-vscode-and-path.md) | Developer Environment: Git, VS Code, and PATH | Complete |
| [remote access quick assist and remote desktop](./chapters/026-remote-access-quick-assist-and-remote-desktop.md) | remote access quick assist and remote desktop | Planned |
| [accessibility tools and keyboard workflows](./chapters/027-accessibility-tools-and-keyboard-workflows.md) | accessibility tools and keyboard workflows | Planned |
| [common windows problems and diagnosis](./chapters/028-common-windows-problems-and-diagnosis.md) | common windows problems and diagnosis | Planned |
| [security backup and maintenance checklist](./chapters/029-security-backup-and-maintenance-checklist.md) | security backup and maintenance checklist | Planned |
| [windows pc setup and maintenance capstone](./chapters/030-windows-pc-setup-and-maintenance-capstone.md) | windows pc setup and maintenance capstone | Planned |

## Core references

- [Microsoft Support: Windows help](https://support.microsoft.com/windows)
- [Microsoft Learn: Windows client documentation](https://learn.microsoft.com/windows/)
- [Microsoft Learn: PowerShell documentation](https://learn.microsoft.com/powershell/)
- [Microsoft Learn: Windows Subsystem for Linux](https://learn.microsoft.com/windows/wsl/)
- [Microsoft Lifecycle: Windows 10](https://learn.microsoft.com/lifecycle/products/windows-10-home-and-pro)
