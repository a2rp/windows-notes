# 6. Installing and Managing Applications

## Goals
- Install apps from trusted sources.
- Use Microsoft Store and winget at a beginner level.
- Understand app updates and uninstall choices.
- Recognize common installer and compatibility problems.

## 1. Prefer trusted sources

Install apps from Microsoft Store, the software publisher's official website, or a trusted organization-managed catalog. Verify the publisher and exact application name. Avoid download buttons from ad-heavy pages and bundled installers that add unrelated software.

For work or school PCs, organization policy may limit installation. Do not bypass that policy; ask the administrator.

## 2. Microsoft Store

The Store provides app discovery, installation, and updates for supported packages. Availability can depend on region, device, account, and app publisher. Read the publisher and permissions before installing.

## 3. winget command-line package manager

Windows Package Manager provides the winget command on supported systems. Check that it is available:

~~~powershell
winget --version
winget search 7zip
winget show --id 7zip.7zip -e
~~~

Search and show inspect package information. For a real install, confirm the exact package ID and publisher first:

~~~powershell
winget install --id 7zip.7zip -e
~~~

Package IDs in examples can change or be unavailable in a particular source. Verify the result with winget show rather than blindly installing a name from a guide. Installing software changes the computer and may request administrator approval.

List installed packages with winget list. To uninstall, confirm the exact ID first and use the uninstall command only when you intend to remove the package.

## 4. Updates and repair

Apps can update through the Store, winget, or their own updater. Keep software updated, but review what is being installed. A work device may use managed update policies.

If an app fails:
- restart it and the PC if appropriate;
- check for app updates;
- use Settings > Apps > Installed apps to find repair/reset options;
- check the publisher's support instructions;
- uninstall and reinstall only after confirming data is backed up.

Resetting an app can remove local settings or data. Read the prompt before confirming.

## 5. App types and compatibility

Classic desktop apps, Store apps, packaged apps, and portable apps can install differently. Some applications need administrator privileges or specific runtime components. Install only from a trusted publisher and understand why an elevated prompt appears.

## Exercises

### Exercise 1: Trust check
What should you verify before installing a download?

**Answer:** The source, publisher, exact app name, required permissions, and whether the device policy allows it.

### Exercise 2: Inspect before install
Which winget commands can show a matching package before installation?

**Answer:** winget search to find candidates and winget show with an exact package ID to inspect details.

### Exercise 3: Reset warning
Why read the confirmation dialog before resetting an app?

**Answer:** Reset may remove local settings or data, depending on the application.

## Challenges

### Challenge 1: Research an app
Use Store or the publisher's official site to verify a chosen app's publisher, supported Windows version, and update path. Do not install it if you cannot verify the source.

**Sample answer:** Record the publisher, official download page, version requirements, and whether updates come through Store, winget, or the vendor updater.

### Challenge 2: Practice package inspection
Use winget search and winget show for a known utility. Stop before installation and explain how you verified the package ID.

**Sample answer:** Compare the ID and publisher shown by winget with the vendor's official documentation.

## Key takeaways
- Download apps from trusted sources and verify the publisher.
- Use search/show commands to inspect a package before installing.
- Installation and uninstall actions can change the computer.
- App repair/reset may affect local app data.
- Respect organization policies on managed devices.

## References
- [Microsoft Learn: Use the winget tool](https://learn.microsoft.com/windows/package-manager/winget/)
- [Microsoft Support: Add or remove apps](https://support.microsoft.com/en-us/windows/apps/uninstall-or-remove-apps-and-programs-in-windows)
- [Microsoft Store Support](https://support.microsoft.com/en-gb/accounts-billing/fix-problems-with-apps-from-microsoft-store)
