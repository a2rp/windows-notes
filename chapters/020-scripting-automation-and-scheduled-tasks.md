# 20. Scripting, Automation, and Scheduled Tasks

## Learning goals

Understand a PowerShell script, test automation safely, and know what a scheduled task can do.

## What is a script?

A PowerShell script is a text file ending in .ps1. It contains commands that PowerShell runs in order. Scripts can save repetitive work, but they can also change or delete data. Read a script completely and understand its source before running it.

A harmless example that prints a message:

~~~powershell
$name = "Mina"
"Good morning, $name"
~~~

Save it as greeting.ps1 in a practice folder. Run the individual commands interactively first. Then, if the policy on your computer permits it, run the script from that folder. Do not change execution policy just to run an unknown download.

## Safer script habits

- Use clear variable names and comments.
- Start with read-only operations.
- Test against sample files in a temporary folder.
- Add a preview step before any operation that changes files.
- Log what the script does, without storing passwords or secrets.
- Keep a backup and use the least privilege needed.

PowerShell execution policy is a safety feature, not a security boundary. It helps prevent accidental execution, but it cannot determine whether a script is trustworthy. Source review and account permissions still matter.

## Scheduled Tasks

Task Scheduler can run a program at a time, at sign-in, or after an event. Search Start for Task Scheduler to inspect it. Before creating a task, write down its trigger, action, account, and required permissions. Begin with a harmless action such as opening a text file or showing a reminder.

A task running with highest privileges can affect the whole PC. Do not enable that option without a clear need. Avoid hidden tasks and unknown downloaded task definitions.

## Exercises

1. What file extension is commonly used for a PowerShell script?
2. Is execution policy proof that a script is safe?
3. What four parts should you review before scheduling a task?

**Answers:** 1. .ps1. 2. No; it is not a security boundary. 3. Trigger, action, account, and permissions.

## Challenges

1. Save the greeting example as a script and run its commands in a practice folder.
2. Plan a harmless weekly reminder task on paper without creating it. State the trigger, action, account, and permissions.

**Sample answers:** 1. The script prints “Good morning, Mina.” 2. “Trigger: Monday at 9 AM; action: display a reminder; account: my user; permissions: standard user.”

## Key takeaways

- Scripts automate commands, so they deserve careful review.
- Test with sample data before using real files.
- Execution policy is not a malware detector.
- Scheduled tasks should be visible, purposeful, and minimally privileged.

## References

- [PowerShell execution policies](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies)
- [PowerShell scripting overview](https://learn.microsoft.com/en-us/powershell/scripting/overview)
- [Task Scheduler for developers](https://learn.microsoft.com/en-us/windows/win32/taskschd/task-scheduler-start-page)
