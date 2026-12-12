# 24. Virtualization, Hyper-V, and Windows Sandbox

## Learning goals

Learn what virtualization does, distinguish a full virtual machine from Windows Sandbox, and check prerequisites before enabling optional features.

## Virtualization explained

Virtualization lets one physical PC run isolated computer environments. A virtual machine has its own operating system and virtual hardware; it is useful for testing or running another OS. A sandbox provides a temporary isolated Windows environment for testing. Both require hardware and Windows support, and both use memory, storage, and CPU resources.

## Hyper-V

Hyper-V is Microsoft’s virtualization platform. Windows edition, processor features, firmware settings, and memory determine whether it is available. The desktop Hyper-V role is not available on Windows Home editions. Check the current Microsoft requirements and your device maker’s firmware instructions before enabling it.

Enabling virtualization features can require administrator rights and a restart. If the feature is unavailable or a work device is managed, do not try to bypass the restriction.

## Windows Sandbox

Windows Sandbox provides a temporary isolated environment on supported Windows editions. Availability depends on edition and hardware prerequisites, including CPU virtualization and sufficient memory. Changes inside the sandbox are normally discarded when it closes, but this does not make every activity risk-free. Avoid signing in to personal accounts or copying sensitive files into a test environment.

Use it for a trusted test scenario and follow Microsoft’s setup steps. Do not assume Sandbox is available on Home editions.

## Plan a virtual machine

Before creating a VM, decide its purpose, operating system, storage size, network access, and backup plan. Allocate only the resources your PC can spare. Use legitimate installation media and licenses. Keep VM networking isolated when testing unknown code, and never store sensitive credentials in a disposable test environment.

## Exercises

1. What is the difference between a VM and a temporary sandbox?
2. Can every Windows edition use Hyper-V?
3. Why check edition and firmware support first?

**Answers:** 1. A VM is a configured virtual computer that can retain its disk; a sandbox is designed as a temporary isolated environment. 2. No; Hyper-V availability depends on edition and system requirements. 3. The feature may be unavailable or require firmware/admin changes and a restart.

## Challenges

1. Find your Windows edition in Settings > System > About without enabling any features.
2. Write down a safe VM test plan including purpose, storage, network access, and how you will dispose of it.

**Sample answers:** 1. “Settings lists Windows 11 Home; I did not try to install Hyper-V.” 2. “Use a disposable VM with no personal accounts, limited network access, and delete it after the lab.”

## Key takeaways

- Virtualization consumes real system resources.
- Hyper-V and Sandbox have edition and hardware requirements.
- Use official instructions and authorized admin access.
- Keep personal credentials out of test environments.

## References

- [Install Hyper-V](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/get-started/Install-Hyper-V)
- [Hyper-V system requirements](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/system-requirements-for-hyper-v-on-windows)
- [Install Windows Sandbox](https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-install/)
- [Windows Sandbox overview](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-sandbox/windows-sandbox-overview)
