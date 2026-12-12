# 9. Windows Update, Drivers, and Device Manager

## Goals
- Check Windows Update status.
- Understand the role of device drivers.
- Use Device Manager to inspect hardware state.
- Prepare before optional driver or firmware changes.

## 1. Windows Update

Open Settings > Windows Update to check available updates and restart status. Updates may include security fixes, quality improvements, and feature changes. Organization-managed PCs may have a schedule set by IT.

Save work before restarting. If an update is offered, read its description and follow the supported process. Avoid repeatedly interrupting an update while it is installing.

Windows versions have different support lifecycles. Windows 10 standard support ended October 14, 2025; verify edition and special support arrangements with official lifecycle documentation.

## 2. Drivers

A driver lets Windows communicate with a hardware device. Windows Update supplies many drivers, while a device manufacturer may provide a model-specific package. Install drivers only for the exact hardware model and supported Windows version.

Before a major driver or firmware change:
- identify the exact device model;
- read the manufacturer's release notes;
- save work and back up important data;
- use power connected for laptop firmware updates;
- avoid interrupting firmware installation.

Do not use unknown third-party driver-updater apps.

## 3. Device Manager

Device Manager lists hardware categories and device status. Open it from Start search or the Windows tools menu. A warning icon can indicate a device or driver issue, but note the device name and error before changing anything.

Device Manager may allow updating, disabling, uninstalling, or rolling back a driver. These actions can break input, display, network, or audio. Use them only when following a model-specific troubleshooting plan.

## 4. Update history and rollback

Windows Update history helps identify recently installed updates when a problem begins after an update. Some updates can be removed, but security updates should not be uninstalled casually. First check for a newer fix and consult official recovery guidance.

For a driver problem, Device Manager's Roll Back Driver may be available if a previous version is stored. Record the current version and reason before rolling back.

## Exercises

### Exercise 1: What is a driver?
Explain a driver in one sentence.

**Answer:** A driver is software that lets Windows communicate with a hardware device.

### Exercise 2: Safe source
Where should you get a model-specific firmware update?

**Answer:** From the PC or device manufacturer's official support page for the exact model.

### Exercise 3: Update problem
A problem started immediately after an update. What information should you collect?

**Answer:** Update date/name, Windows build, symptoms, device/app affected, and relevant error details before choosing rollback or recovery.

## Challenges

### Challenge 1: Build a device record
In Device Manager, inspect a non-critical device and note its name, status, and driver provider/version without changing it.

**Sample answer:** Record the exact category and model, whether Windows reports normal operation, and the driver provider/version shown in device properties.

### Challenge 2: Plan a safe update
Create a checklist for a firmware update on a laptop.

**Sample completion:** Confirm exact model and official package, read release notes, back up data, connect AC power, close apps, and do not power off during installation.

## Key takeaways
- Use Windows Update and manufacturer sources for supported updates.
- Drivers connect Windows to hardware; wrong drivers can impair a device.
- Inspect Device Manager status before changing drivers.
- Firmware changes need exact model matching, power, and preparation.
- Check support lifecycle and update history when diagnosing problems.

## References
- [Microsoft Support: Windows Update](https://support.microsoft.com/en-us/windows/deployment/updates-lifecycle/windows-update-faq)
- [Microsoft Support: Update drivers through Device Manager](https://support.microsoft.com/en-gb/windows/update-drivers-through-device-manager-in-windows-ec62f46c-ff14-c91d-eead-d7126dc1f7b6)
- [Microsoft Lifecycle: Windows 10 Home and Pro](https://learn.microsoft.com/lifecycle/products/windows-10-home-and-pro)
- [Microsoft Support: Recovery options in Windows](https://support.microsoft.com/en-us/windows/experience/backup-recovery/recovery-options-in-windows)
