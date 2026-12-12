# 4. File Explorer, Files, Folders, Paths, and Search

## Goals
- Navigate folders and understand file paths.
- Show file extensions and hidden files.
- Search and sort files effectively.
- Copy, move, and delete files with a safety check.

## 1. Navigate File Explorer

Open File Explorer with Windows key+E. The left pane provides locations such as Home, This PC, and drives. The address bar shows the current folder path and can accept a path typed directly.

A path identifies a location. For example:

~~~text
C:\Users\Sam\Documents\Notes
~~~

C: is a drive, backslashes separate folders, and Notes is the final folder. Your Windows user folder may have a different name. Avoid assuming all users have the same path.

## 2. File extensions and hidden files

An extension helps identify a file type: report.txt, image.png, or script.ps1. Windows may hide extensions for familiar file types. Showing extensions helps avoid mistakes such as creating report.txt.txt or confusing a document with an executable.

In File Explorer, open View > Show and enable File name extensions. Hidden files can also be displayed from the same area when needed. Some hidden/system files are essential; do not edit or delete them merely because they are visible.

## 3. Search and sort

Use the search box in the current folder to find a file. Search can include part of a name. Sort by name, date modified, type, or size to locate recent or large files.

Example: if you remember a document name contains budget, search for budget in Documents. If you know it was edited yesterday, sort by Date modified.

Windows Search indexing and available filters vary. A search may take longer if a drive is not indexed.

## 4. Copy, move, rename, delete

Copy makes another version; move changes the location; rename changes the name. Dragging between folders can copy or move depending on the source and destination drive, so use explicit copy/paste if you are unsure.

Deleted files may go to Recycle Bin, but deletion from removable drives or very large files can behave differently. Confirm the path and contents before deleting. Important work should have a separate backup.

## 5. PowerShell path examples

These read-only commands list files in a folder:

~~~powershell
Get-ChildItem -LiteralPath 'C:\Users\Sam\Documents'
Get-ChildItem -LiteralPath 'C:\Users\Sam\Documents' -File
~~~

LiteralPath treats characters such as brackets as part of the path rather than wildcard syntax. Replace Sam with your actual user folder. These commands only list; they do not change files.

## Exercises

### Exercise 1: Identify a path
In C:\Users\Sam\Pictures\Trip, what is the folder directly above Trip?

**Answer:** Pictures.

### Exercise 2: Why show extensions?
Why should a beginner enable file name extensions before renaming scripts?

**Answer:** It reveals the actual file type and helps avoid accidental double extensions or mistaking a script for a plain text file.

### Exercise 3: Copy or move?
You want to keep the original and send a copy to a USB drive. Which action do you need?

**Answer:** Copy, then paste to the USB drive.

## Challenges

### Challenge 1: Organize a practice folder
Create Documents\WindowsPractice with subfolders Notes and Images. Place one text file in Notes and one image copy in Images.

**Sample answer:** Use File Explorer New Folder, then copy a non-sensitive image into Images. Confirm both files appear in the expected locations.

### Challenge 2: Find a recently changed file
Find a file you edited recently without using its exact name.

**Sample answer:** Search within the likely parent folder, then sort by Date modified. Check that the result's path and file type are correct before opening it.

## Key takeaways
- A path is an address made of a drive and folder names.
- Showing extensions makes file types easier to verify.
- Search within the most likely parent folder and use sorting to narrow results.
- Copy, move, and delete have different consequences.
- Verify paths and back up important work before destructive changes.

## References
- [Microsoft Support: File Explorer in Windows](https://support.microsoft.com/en-us/windows/experience/fileexplorer/file-explorer-in-windows)
- [Microsoft Support: Find your files in Windows](https://support.microsoft.com/en-gb/windows/experience/storage-filemanagement/find-your-files-and-apps-in-windows)
- [Microsoft Learn: Get-ChildItem](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/get-childitem)
