# 25. Developer Environment: Git, VS Code, and PATH

## Learning goals

Prepare a simple Windows development setup, recognize what PATH does, and verify tools from a terminal.

## Install tools from trusted sources

Git tracks changes to files and supports collaboration. Visual Studio Code is a source-code editor with extensions and an integrated terminal. Download them from their official project sites or an organization-approved package manager. Check publisher and installer details before proceeding. Avoid “download portals” that wrap installers with extra offers.

Git setup asks for options such as a default editor and PATH integration. Defaults are suitable for many beginners; read each choice and use your preferred editor. You can inspect Git availability with:

~~~powershell
git --version
~~~

VS Code can open a folder from its File menu or by selecting Open Folder from the command line after its command-line launcher is installed. Do not open an untrusted project and run its tasks or extensions without reviewing them.

## PATH in plain language

PATH is a list of folders Windows checks when you type a program name in a terminal. If a command is not found, the program may not be installed or its folder may not be on PATH.

Inspect the current process PATH:

~~~powershell
$env:Path -split ";"
~~~

Find the executable Windows will resolve:

~~~powershell
where.exe git
~~~

These are read-only checks. Avoid replacing the entire PATH with text copied from a tutorial. A wrong PATH edit can make tools or Windows commands difficult to locate. Prefer an installer’s “Add to PATH” option or edit only a clearly understood entry.

## Project folder habits

Keep source code in a folder you can back up, use descriptive project names, and avoid storing secrets such as API keys in source files. Use a version-control repository for history, but remember that deleting a secret in a later commit does not erase it from the earlier history. Rotate exposed credentials.

## Exercises

1. What does PATH help Windows find?
2. Which command checks whether Git is available?
3. Is it safe to replace the whole PATH with a string from a forum?

**Answers:** 1. Executable programs invoked by name. 2. git --version. 3. No. A bad PATH can break command lookup.

## Challenges

1. Run git --version and where.exe git. Record the version and resolved path.
2. Open a practice project folder in VS Code and inspect its files without running unknown tasks.

**Sample answers:** 1. “Git reports a version and where.exe returns its installed executable.” 2. “I reviewed the folder contents and did not run tasks or scripts.”

## Key takeaways

- Install developer tools from official sources.
- PATH is a search list; inspect it before making changes.
- Avoid opening secrets into public repositories.
- Review project files before running tasks or extensions.

## References

- [Git for Windows installation](https://git-scm.com/install/win)
- [Visual Studio Code setup on Windows](https://code.visualstudio.com/docs/setup/windows)
- [First-time Git setup](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)
