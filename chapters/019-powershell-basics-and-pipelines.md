# 19. PowerShell Basics and Pipelines

## Learning goals

Use variables, cmdlets, objects, and pipelines to inspect information and produce readable results.

## Cmdlet names and help

PowerShell commands are usually Verb-Noun names. For example, Get-Location displays the current folder and Get-ChildItem lists its contents. Ask for help before using an unfamiliar command:

~~~powershell
Get-Help Get-ChildItem
Get-Help Get-ChildItem -Examples
~~~

Help may offer to download updated help files. You can use the web-based Microsoft documentation if local help is not installed.

## Variables and strings

A variable begins with a dollar sign:

~~~powershell
$name = "Mina"
"Hello, $name"
~~~

A string in double quotes expands variables; single quotes treat most text literally. A variable can hold a number, text, or a collection of objects.

## The pipeline passes objects

The pipe symbol sends objects from one command to another. For example:

~~~powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 5 ProcessName, CPU
~~~

This reads process information, sorts by CPU, and selects five properties. It does not stop any process. PowerShell objects have named properties, so you can filter by a property rather than trying to parse screen text.

Find running processes whose name contains “code”:

~~~powershell
Get-Process | Where-Object ProcessName -Like "*code*"
~~~

If no matching process is running, the result may be empty. That is expected.

## Work with files safely

List only Markdown files in the current folder:

~~~powershell
Get-ChildItem -Filter "*.md"
~~~

Display selected properties:

~~~powershell
Get-ChildItem -Filter "*.md" | Select-Object Name, Length, LastWriteTime
~~~

These examples are read-only. Commands such as Remove-Item, Set-Content, and Move-Item change data. Check the path and inspect the command before running them. Test on a temporary folder first.

## Errors and command discovery

PowerShell errors provide a message and often a line or parameter hint. Read the full message, check spelling, and confirm your current folder with Get-Location. Use Get-Command to find available commands:

~~~powershell
Get-Command *Process*
~~~

## Exercises

1. What does the pipeline operator do?
2. Which command lists processes?
3. Does Select-Object in the example above terminate processes?

**Answers:** 1. It passes output objects to another command. 2. Get-Process. 3. No. It selects and displays properties only.

## Challenges

1. List the five largest files in your current folder by size without changing them.
2. Show process names that begin with a letter you choose.

**Sample answers:**

~~~powershell
Get-ChildItem -File | Sort-Object Length -Descending | Select-Object -First 5 Name, Length
Get-Process | Where-Object ProcessName -Like "s*"
~~~

The exact results depend on your folder and running processes.

## Key takeaways

- PowerShell pipelines pass objects, not merely displayed text.
- Use help and inspect command behavior.
- Filter and select data before formatting or saving it.
- Treat file-changing commands with care.

## References

- [PowerShell objects](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_objects)
- [PowerShell pipelines](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_pipelines)
- [Where-Object reference](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/where-object)
- [Select-Object reference](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/select-object)
