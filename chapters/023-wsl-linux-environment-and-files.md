# 23. WSL: Linux Environment and Files

## Learning goals

Understand what Windows Subsystem for Linux (WSL) provides, inspect installed distributions, and learn safe file-location practices.

## What WSL is

WSL lets you run a Linux distribution and Linux command-line tools alongside Windows. It is useful for programming, learning Linux, and using development tools. It does not replace Windows; it adds a Linux environment integrated with it.

## Check whether WSL is installed

From PowerShell or Command Prompt, list installed distributions:

~~~powershell
wsl --list --verbose
~~~

If WSL is not installed and your Windows build supports it, Microsoft’s one-command installation is:

~~~powershell
wsl --install
~~~

This installation may require administrator permission, virtualization support, downloading a distribution, and a restart. It changes Windows optional components. Read Microsoft’s requirements first and avoid running it on a managed PC without authorization. Windows version and distribution availability matter.

## Linux users and files

The first launch of a new distribution asks you to create a Linux username and password. This account is separate from your Windows sign-in. When typing the Linux password, characters may not appear; that is normal.

Store Linux project files in the Linux filesystem for Linux tools. Store Windows project files on Windows drives when Windows tools are the main editors. WSL can access Windows drives under paths such as /mnt/c, but mixing file systems can affect performance and permissions.

Example Linux commands after opening a distribution:

~~~bash
pwd
ls
mkdir practice
cd practice
~~~

These display the current folder, list files, and create and enter a practice directory. They affect only the Linux environment.

## Shutdown and updates

Use wsl --shutdown from PowerShell to stop running WSL instances when needed. Use wsl --update according to Microsoft’s current documentation. Do not unregister a distribution unless you have backed up its files; unregistering removes that distribution’s data.

## Exercises

1. Is a Linux user account the same as your Windows account?
2. Which command lists WSL distributions and their versions?
3. What is the risk of unregistering a distribution?

**Answers:** 1. No, the Linux distribution maintains its own account. 2. wsl --list --verbose. 3. It removes that distribution and its stored files.

## Challenges

1. Run wsl --list --verbose. If none are installed, simply note that; do not install unless you intend to use WSL.
2. If you already have a distribution, open it and run pwd and ls.

**Sample answers:** 1. “No distributions are installed yet” or a list of installed distributions. 2. pwd shows the Linux path; ls shows directory entries.

## Key takeaways

- WSL adds Linux tools alongside Windows.
- Installation may require admin rights, virtualization, and a restart.
- Keep track of whether a file belongs to Windows or Linux.
- Back up a distribution before removing it.

## References

- [Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install)
- [Basic WSL commands](https://learn.microsoft.com/en-us/windows/wsl/basic-commands)
- [Set up a WSL development environment](https://learn.microsoft.com/en-us/windows/wsl/setup/environment)
