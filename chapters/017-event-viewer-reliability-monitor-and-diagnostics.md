# 17. Event Viewer, Reliability Monitor, and Diagnostics

## Learning goals

Find diagnostic records, filter them by time and source, and use evidence without treating every warning as a fault.

## What logs tell you

Windows records events about apps, drivers, updates, and system components. Event Viewer organizes events into logs such as Application and System. Each event has a time, source, level, and often an ID. The level (Information, Warning, or Error) is a clue, not a diagnosis. A warning can be normal and an error may be unrelated to what you noticed.

Open Start, search for Event Viewer, then expand Windows Logs and choose Application or System. Start with the time when the problem occurred. Use Filter Current Log to narrow by time or event level. Read the General details and record the source, ID, and timestamp.

## Reliability Monitor

Reliability Monitor displays a timeline of app failures, Windows failures, and updates. Open Start and search for View reliability history. Select a day with a problem and inspect the event details. Use it to correlate symptoms with changes, not as an automatic repair tool.

## Build a useful report

A helpful report contains:
- What you expected and what happened.
- Exact time and steps to reproduce.
- App or device name and recent changes.
- Relevant event source, ID, and message.
- Windows version and whether the device is managed.

Logs can include usernames, file paths, device names, or network information. Review and redact private details before sharing them online. Do not paste full logs into public posts.

## Avoid random fixes

Searching for an event ID can return unrelated or outdated answers. Prefer official documentation for the named Windows component or contact the app/device vendor. Back up important files before system-level troubleshooting. Do not edit the registry or disable services just because an event is labeled Error.

## Exercises

1. Does every Event Viewer warning indicate a problem?
2. What information should you record when a problem occurs?
3. Why should a full log be reviewed before posting?

**Answers:** 1. No. Many warnings are harmless or unrelated; correlate with symptoms and time. 2. Reproduction steps, time, recent changes, app/device, and relevant event details. 3. Logs may contain personal, device, or network information.

## Challenges

1. Open Reliability Monitor and find the most recent application event. Record its date and app name without sharing personal details.
2. In Event Viewer, filter the Application log to the time of a known app issue.

**Sample answers:** 1. “Reliability history shows an app event on a recent date; I noted the app and inspected details.” Results vary. 2. “I filtered around the crash time and found one application event from the same time; I saved its source and ID.”

## Key takeaways

- Logs are evidence to correlate with a symptom, not automatic instructions.
- Filter by time and source before interpreting events.
- Protect private details when sharing diagnostics.
- Prefer official troubleshooting steps over generic event-ID fixes.

## References

- [Windows startup issues troubleshooting](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/windows-boot-issues-troubleshooting)
- [View CHKDSK logs in Event Viewer](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/chkdsk)
- [Windows performance troubleshooting](https://support.microsoft.com/en-us/windows/experience/performance-optimization/tips-to-improve-pc-performance-in-windows)
