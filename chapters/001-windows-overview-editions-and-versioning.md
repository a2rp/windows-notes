# 1. Windows Overview, Editions, and Versioning

## Goals
- Explain what the Windows operating system manages.
- Find the edition, version, build, and device architecture on a PC.
- Distinguish Windows client from Windows Server.
- Check support and feature availability before following instructions.

## 1. What an operating system does

An operating system coordinates hardware and software. Windows manages processes, memory, storage, devices, networking, sign-in, permissions, and the graphical desktop. Applications ask Windows for these services instead of directly controlling every part of a computer.

A simple model:

~~~text
Person -> desktop and apps -> Windows services and drivers -> hardware
~~~

If sound stops working, the cause might be an app setting, Windows output selection, a device driver, or the physical speaker. Knowing the layers helps you troubleshoot in order instead of changing random settings.

## 2. Windows client and Windows Server

This course focuses on Windows client editions used on personal and work PCs. Windows Server is designed for server workloads and has different administration, licensing, and deployment topics. A command or setting that works on one product may not exist on the other.

Windows 11 editions can differ in features and management policy. Home, Pro, Enterprise, and Education have overlapping desktop functions, but advanced features may be limited by edition, device hardware, account type, or organization policy. Always check the feature's current Microsoft requirements.

## 3. Find your Windows details

You can open Settings and go to System > About to find device and Windows specifications. The winver command opens a small version dialog:

~~~powershell
winver
~~~

For a text summary in PowerShell, this read-only command is useful:

~~~powershell
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsBuildNumber, OsArchitecture
~~~

On some systems, the output can take a few seconds. The older systeminfo command also displays operating system and hardware details. Do not post a full diagnostic report publicly without reviewing it for device names and other private information.

Record:
- edition, such as Home or Pro;
- version or feature release;
- OS build;
- system type, such as 64-bit;
- device model when troubleshooting a driver.

## 4. Version, build, and update channel

A feature release identifies a Windows generation of features; the OS build identifies a more precise servicing level. Windows Update can install quality and security updates without changing every visible feature.

Screenshots and menus can move between releases. A tutorial should say which release it was checked against and link to current documentation. Search Settings for a page name if the menu path has changed.

## 5. Support lifecycle

Support status matters because unsupported operating systems may no longer receive normal security updates. Microsoft lists lifecycle dates by product and sometimes edition. Windows 10 support ended on October 14, 2025 for standard Home and Pro servicing; check the official lifecycle page for exceptions and special programs. A PC can continue to run after support ends, but running it does not mean it remains supported.

Do not assume every PC can upgrade. Check Windows 11 system requirements, device compatibility, available storage, and backup status before planning an upgrade.

## 6. Terms beginners meet

- Desktop: the visible workspace with windows and taskbar.
- Application or app: software that performs a task.
- Process: a running program or service.
- Driver: software that lets Windows communicate with hardware.
- Update: a Microsoft package that may fix security, quality, or feature issues.
- Edition: a product variation with specific capabilities.
- Build: a detailed OS version identifier.

## Exercises

### Exercise 1: Find your edition
Use Settings > System > About or winver. Write down the edition and build.

**Answer:** The exact answer depends on your PC. A valid response names both, for example “Windows 11 Pro, OS build ####.” Do not infer the edition from the laptop brand.

### Exercise 2: Pick the troubleshooting layer
A video plays but there is no sound. Name three layers to check before reinstalling Windows.

**Answer:** Check the app's selected output, Windows sound output and volume, then the speaker/headphone connection and device driver.

### Exercise 3: Client or Server
You want to learn everyday desktop settings and File Explorer. Which scope applies?

**Answer:** Windows client. Server administration is a separate course.

## Challenges

### Challenge 1: Create a system information card
Record Windows edition, version, build, architecture, device model, and where you found each value. Do not publish serial numbers or recovery keys.

**Sample answer:** Edition/version/build from Settings > System > About; architecture from System type; device model from the same page or manufacturer utility.

### Challenge 2: Check support before an upgrade
Find Microsoft's current lifecycle and compatibility information for your edition. Write down what you must back up and what requirement you must check.

**Sample answer:** Check the edition's support status and hardware requirements, back up personal files, verify available disk space and recovery options, then use official upgrade guidance.

## Key takeaways
- Windows coordinates apps and hardware through operating-system services and drivers.
- Edition, version, build, and support status are different details.
- Use winver or Settings to identify a system before troubleshooting.
- Windows client and Windows Server have different scopes.
- Check official lifecycle and device requirements before planning an upgrade.

## References
- [Microsoft Support: Windows help](https://support.microsoft.com/windows)
- [Microsoft Lifecycle: Windows 10 Home and Pro](https://learn.microsoft.com/lifecycle/products/windows-10-home-and-pro)
- [Microsoft: Windows 11 specifications and system requirements](https://www.microsoft.com/windows/windows-11-specifications)
- [Microsoft Learn: Get-ComputerInfo](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/get-computerinfo)
