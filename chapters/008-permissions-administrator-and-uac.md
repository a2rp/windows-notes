# 8. Permissions, Administrator Accounts, and UAC

## Goals
- Explain standard and administrator accounts.
- Understand file permissions and groups at a high level.
- Recognize User Account Control prompts.
- Inspect access without changing it.

## 1. Standard user and administrator

A standard account can use apps and change many personal settings. Administrative privileges allow changes that affect the whole device, such as installing some software or changing system configuration.

For daily use, standard accounts reduce the chance that an accidental action changes the system. Use administrator approval only for a task you understand and trust.

## 2. User Account Control

User Account Control (UAC) asks for consent or administrator credentials before certain system changes. A prompt is not a safety guarantee: malware or an untrusted installer can also request elevation. Verify the publisher and purpose before approving.

If a prompt appears unexpectedly, cancel and investigate. Do not disable UAC just to avoid prompts.

## 3. File and folder permissions

Windows uses access control entries to describe what users and groups can do with files and folders. Permissions can be inherited from a parent folder. Sharing over a network adds another layer of access control.

A user can be denied access even when the file exists. Ask the owner or administrator rather than taking ownership or changing permissions blindly. Broadly granting Full Control can expose data or break application security.

## 4. Inspect permissions

PowerShell can display a file's access control information:

~~~powershell
Get-Acl -LiteralPath 'C:\Users\Sam\Documents\notes.txt'
~~~

This inspects permissions; it does not grant or remove them. Replace the path with a file you own. Avoid inspecting another user's private data without authorization.

whoami /groups can list group memberships for the current session. Group membership does not mean every resource is automatically accessible; the resource's ACL still matters.

## 5. Least privilege

Grant only the access needed:
- Read to view;
- Write or Modify to change;
- Full Control only when management of permissions is required.

For shared folders, define the intended users and test access with a non-admin account. Do not send sensitive files by making a broad share.

## Exercises

### Exercise 1: UAC prompt
An installer from an unknown website asks for administrator permission. What should you do?

**Answer:** Cancel, verify the publisher and source, and install only if the software is trusted and needed.

### Exercise 2: Least privilege
A teammate only needs to read a shared report. Should they receive Full Control?

**Answer:** No. Read access is sufficient for that need.

### Exercise 3: Inspect versus change
Does Get-Acl modify permissions?

**Answer:** No. It displays the access control information.

## Challenges

### Challenge 1: Inspect a practice file
Create a text file in your own WindowsPractice folder and inspect it with Get-Acl. Record the owner and common entries without changing them.

**Sample answer:** Output commonly shows the current user and system-related principals. Exact entries vary by device and folder inheritance.

### Challenge 2: Review an elevation request
Before approving a legitimate installer, write down its publisher, why administrator access is needed, and how you verified the download source.

**Sample completion:** The publisher matches the official vendor, the download came from its official site, and the install is a task you intentionally started.

## Key takeaways
- Standard accounts limit system-wide changes.
- UAC is a prompt, not proof that software is safe.
- File permissions combine users, groups, and inherited access rules.
- Grant only the access required.
- Use inspection commands before changing permissions.

## References
- [Microsoft Support: User Account Control](https://support.microsoft.com/en-us/windows/security/user-account-control-settings)
- [Microsoft Learn: Get-Acl](https://learn.microsoft.com/powershell/module/microsoft.powershell.security/get-acl)
- [Microsoft Learn: Access Control](https://learn.microsoft.com/windows/security/identity-protection/access-control/access-control)
