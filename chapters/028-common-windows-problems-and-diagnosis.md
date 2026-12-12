# 28. Common Windows Problems and Diagnosis

## Learning goals

Use a calm, repeatable process for app failures, slow performance, network issues, update errors, and startup problems.

## Start by describing the symptom

Write down what happened, what you expected, when it started, and whether anything changed shortly before it began. Note the exact error text. Try to reproduce the issue once, if safe. Avoid making several changes at once; that makes it difficult to learn which change mattered.

## App will not open or keeps crashing

1. Restart the app and Windows.
2. Check whether the app has an update.
3. Search Settings for Installed apps and look for Repair if available.
4. Check the app maker’s official help.
5. Reinstall only after confirming that important app data is backed up.

Repair and reset options vary. Reset may clear an app’s local settings or data, so read the prompt first.

## Slow performance

Open Task Manager while the slowdown occurs. Observe CPU, memory, and disk for a minute. Check free space and startup apps. Install updates from Windows Update, scan with Windows Security, and restart. Avoid cleanup utilities that promise dramatic speed improvements.

## Network problem

Check Wi-Fi, airplane mode, signal, and whether other devices can connect. Compare a DNS lookup with a browser test. Record any Windows troubleshooter message. Contact your network administrator before changing work VPN, proxy, or DNS configuration.

## Update or driver problem

Write down the update name or error code and check Microsoft’s troubleshooting guidance. Back up important files before advanced repair steps. Obtain device drivers from Windows Update or the device manufacturer. Do not download a driver from an unknown site. If the issue began immediately after an update or new device, note that timing.

## Blue screen or repeated restart

Record the stop code and any recent hardware, driver, or software changes. Disconnect newly added peripheral devices if safe, then follow Microsoft’s official restart and recovery guidance. If the same failure repeats or the PC contains important data, stop experimenting and contact qualified support.

## When to get help

Seek help when the device is managed by work or school, data is at risk, hardware may be failing, encryption recovery is requested, or you do not understand a proposed command. Give support the symptom, timing, exact message, and steps already tried. Do not send passwords, recovery keys, or full logs publicly.

## Exercises

1. Why change one troubleshooting item at a time?
2. Where should you obtain drivers?
3. What details make a support report useful?

**Answers:** 1. It shows which change affected the result. 2. Windows Update or the device maker’s official support. 3. Expected versus actual result, exact message, time, reproduction steps, and recent changes.

## Challenges

1. Pick a harmless app issue you have seen and write a three-step diagnostic plan.
2. Create a reusable incident note template.

**Sample answers:** 1. “App fails to open: restart it, check updates, inspect Repair option and official support.” 2. “Date/time; device; expected; actual; exact error; recent changes; steps tried; result.”

## Key takeaways

- Observe and record before changing settings.
- Start with low-risk, reversible checks.
- Prefer official support and drivers.
- Protect credentials, recovery keys, and private logs.

## References

- [Repair apps and programs in Windows](https://support.microsoft.com/en-us/windows/apps/repair-apps-and-programs-in-windows)
- [Troubleshoot problems updating Windows](https://support.microsoft.com/en-us/windows/deployment/updates-lifecycle/troubleshoot-problems-updating-windows)
- [Troubleshooting unexpected restarts and stop codes](https://support.microsoft.com/en-us/windows/experience/performance-optimization/troubleshooting-windows-unexpected-restarts-and-stop-code-errors)
