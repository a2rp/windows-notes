# 18. Windows Terminal, Command Prompt, and PowerShell

## Learning goals

Know the difference between a terminal and a shell, open the right command environment, and run harmless commands with confidence.

## Terminal versus shell

Windows Terminal is an app that hosts command-line programs in tabs and panes. A shell is the program that reads and runs commands. Common Windows shells are PowerShell and Command Prompt (cmd.exe). Windows Terminal can host either one; it is not itself PowerShell.

Open Start and search for Windows Terminal. Use the tab menu to choose a profile such as PowerShell or Command Prompt. If you are following instructions, check which shell the commands target. Commands are not always interchangeable.

## First commands

In PowerShell, display your current folder:

~~~powershell
Get-Location
~~~

List files in the current folder:

~~~powershell
Get-ChildItem
~~~

In Command Prompt, the corresponding basics are:

~~~text
cd
dir
~~~

These commands inspect the current location and contents. They do not modify files.

## Paths and quoting

A path with spaces should be quoted. Example in PowerShell:

~~~powershell
Set-Location "C:\Users\Sam\My Documents"
~~~

The username and folder may be different on your computer. Use Tab completion to help fill a path. Be careful when pasting commands from websites; read each part before pressing Enter, especially commands containing delete, format, reset, or administrator options.

## Administrator terminal

Some maintenance tasks require an elevated terminal. Elevation gives commands more power over the computer. Open it only when the task genuinely needs administrator rights, and close it afterward. Do not run a copied command as administrator unless you understand what it does and trust its source.

## Exercises

1. Is Windows Terminal the same thing as PowerShell?
2. Which PowerShell command lists items in the current folder?
3. Why quote a path containing spaces?

**Answers:** 1. No. Terminal hosts shells such as PowerShell and Command Prompt. 2. Get-ChildItem. 3. Quotes keep the path together as one argument.

## Challenges

1. Open PowerShell in Windows Terminal and run Get-Location and Get-ChildItem.
2. Switch to a Command Prompt tab and run cd and dir. Compare the output.

**Sample answers:** 1. PowerShell prints the current path and its directory contents. 2. Both shells can show the location and items, though command syntax and output differ.

## Key takeaways

- Terminal is the host app; PowerShell and Command Prompt are shells.
- Check which shell a set of instructions uses.
- Start with read-only commands and inspect copied commands before running them.
- Use administrator access only when necessary.

## References

- [An overview of Windows Terminal](https://learn.microsoft.com/en-us/windows/terminal/)
- [Windows Terminal FAQ: terminal versus shell](https://learn.microsoft.com/en-us/windows/terminal/faq)
- [Windows commands reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands)
