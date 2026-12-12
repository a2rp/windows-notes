# 5. Drives, Storage, and File Systems

## Goals
- Read drive letters and understand volumes.
- Compare NTFS and exFAT at a beginner level.
- Check free space without changing a disk.
- Understand why formatting and partition changes need extra care.

## 1. Drive, disk, and volume

A physical disk is hardware. A partition divides a disk into regions. A volume is a formatted storage area that Windows can mount and assign a drive letter such as C: or D:. External USB drives can receive a different letter on another PC.

Do not confuse a drive letter with a physical device. One physical disk may contain multiple partitions, and a volume may be mounted in a folder.

## 2. Common file systems

- NTFS is the common Windows file system for internal drives and supports Windows permissions and other features.
- exFAT is commonly used for removable storage shared across operating systems and supports large files.
- FAT32 has broad device compatibility but has a maximum file size limit that can make it unsuitable for large modern files.

The best format depends on the devices and systems that must read the drive. Formatting changes the file system and can erase data. Copy important files elsewhere before formatting.

## 3. Check storage safely

Open Settings > System > Storage to see categories and cleanup suggestions. Review items before selecting cleanup; Downloads and Recycle Bin can contain files you still need.

PowerShell can list volumes:

~~~powershell
Get-Volume | Select-Object DriveLetter, FileSystem, FileSystemLabel, Size, SizeRemaining
~~~

This command reads information. It does not format or modify a drive.

## 4. Free space

Start with low-risk steps:
1. inspect large files and apps;
2. move personal archives to a verified backup location;
3. uninstall apps you recognize and no longer use;
4. use Windows Storage settings and read each cleanup category;
5. empty the Recycle Bin only after reviewing its contents.

Avoid deleting folders inside Windows or Program Files to save space. Windows Update, apps, and recovery may need free space to work.

## 5. Disk changes and recovery

Partitioning, formatting, and disk conversion can make data inaccessible. Before changing a disk, identify the correct device by size, model, and label, create a verified backup, and understand how to restore it.

Never follow a command that formats a disk unless you can explain the target and have a recovery plan. For practice, use a disposable USB drive with no needed data or a virtual disk.

## Exercises

### Exercise 1: Drive letter
Does D: always mean the same physical disk on every computer?

**Answer:** No. Drive letters are assigned by Windows and can differ between devices or sessions.

### Exercise 2: File system
Which common file system is often useful for a removable drive shared between Windows and other platforms?

**Answer:** exFAT is commonly used, but confirm the devices support it and consider their requirements.

### Exercise 3: Safe inspection
Does Get-Volume format a disk?

**Answer:** No. The example only lists volume information.

## Challenges

### Challenge 1: Storage report
Use Settings > System > Storage and make a short report of the largest categories. Do not delete anything during the first inspection.

**Sample answer:** Record apps, temporary files, documents, and other large categories, then decide which items are safe to review or move.

### Challenge 2: Choose a USB format
A USB drive will store files larger than 4 GB and must be read by current Windows and macOS devices. Which format might fit?

**Answer:** exFAT is often appropriate for cross-platform removable storage and large files. Verify target device compatibility and back up the USB before formatting.

## Key takeaways
- Physical disks, partitions, and mounted volumes are related but different.
- File system choice depends on compatibility and feature needs.
- Use storage settings and read-only commands before cleanup.
- Formatting and partition work can erase data; back up first.
- Never delete system folders manually to free space.

## References
- [Microsoft Support: Free up drive space in Windows](https://support.microsoft.com/en-us/windows/experience/storage-filemanagement/free-up-drive-space-in-windows)
- [Microsoft Learn: Get-Volume](https://learn.microsoft.com/powershell/module/storage/get-volume)
- [Microsoft Learn: File systems](https://learn.microsoft.com/windows/win32/fileio/file-systems)
