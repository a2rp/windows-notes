# 16. Task Manager, Startup Apps, and Performance

## Learning goals

Use Task Manager to observe resource usage, understand startup apps, and troubleshoot slowness without closing important system processes.

## Open Task Manager

Press Ctrl+Shift+Esc or right-click Start and choose Task Manager. The interface may differ slightly by Windows version. Processes shows running apps and background processes. Performance summarizes CPU, memory, disks, network, and sometimes GPU. Startup apps shows apps configured to launch when you sign in.

## Read resource usage

CPU is current processing activity. Memory is working data held for active apps. Disk activity shows reads and writes. Network shows traffic. A high number by itself does not always mean there is a problem: a video export, update, or game may use many resources temporarily.

Example: if the computer feels slow, open Task Manager, sort Processes by CPU, wait a minute, and note whether one app remains unusually busy. Repeat for Memory and Disk. Save your observations before making changes.

Do not end an unfamiliar process simply because it has a high number. It may be required by Windows or another app. Close an app through its normal window first. If it is unresponsive and you recognize it, use End task only when you understand that unsaved work may be lost.

## Startup apps

Some apps launch automatically when you sign in. Unneeded startup apps can add delay and background activity. In Settings search for Startup apps, or use Task Manager’s Startup apps section. Disable only apps you recognize and do not need at sign-in. Avoid changing security, backup, input, or hardware utilities unless you understand their purpose.

## A performance troubleshooting routine

1. Restart Windows and test before reopening many apps.
2. Check free storage and install relevant Windows updates.
3. Observe Task Manager while the slowdown happens.
4. Note which app or resource is consistently high.
5. Close known unused apps and test again.
6. Change one startup item at a time and record the result.
7. If the issue continues, use Windows support diagnostics or contact the device maker.

Avoid “RAM optimizer” and registry-cleaner utilities. They can introduce problems without fixing the actual cause.

## Exercises

1. What does the Memory column represent?
2. Is a single moment of high CPU proof of a fault?
3. What should you do before ending an app task?

**Answers:** 1. Memory currently used by processes and Windows. 2. No; it may be a short, expected workload. 3. Save work and confirm you recognize the app; unsaved changes may be lost.

## Challenges

1. Open Task Manager and record the top CPU and memory apps, then repeat after closing one app normally.
2. Review Startup apps and identify one optional app you recognize. Leave it enabled if you are unsure.

**Sample answers:** 1. Values change; the goal is noticing whether a process remains consistently high. 2. “A game launcher is optional; I will disable it only if I no longer want it to start automatically.”

## Key takeaways

- Task Manager is an observation tool as well as a control panel.
- Look for sustained patterns rather than one high reading.
- Disable only startup apps you recognize.
- Avoid ending unfamiliar system processes.

## References

- [Configure startup applications in Windows](https://support.microsoft.com/en-us/windows/experience/startup-boot/configure-startup-applications-in-windows)
- [Tips to improve PC performance in Windows](https://support.microsoft.com/en-us/windows/experience/performance-optimization/tips-to-improve-pc-performance-in-windows)
- [Task Manager support tools](https://support.microsoft.com/en-us/accessibility/windows/use-a-screen-reader-to-navigate-windows-support-tools)
