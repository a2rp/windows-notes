# 7. User Accounts and Profiles

## Goals
- Distinguish a Windows user account from a Microsoft account.
- Understand local, personal Microsoft, and work/school sign-in.
- Find the current user and profile folder.
- Protect account recovery details.

## 1. What an account represents

A Windows account identifies a person or service using the device. It controls sign-in, profile settings, files, and permissions. An account can be standard or administrator; Chapter 008 explains the difference.

A user profile stores personal settings and folders such as Desktop, Documents, Downloads, and AppData. The profile path is commonly under C:\Users, but the actual name and location can vary.

## 2. Account types

- A local account is managed on the device and does not require a Microsoft account sign-in.
- A personal Microsoft account can connect Windows with Microsoft services and optional settings sync.
- A work or school account is provided or managed by an organization and may apply policies.

The exact sign-in choices depend on Windows edition, setup flow, organization settings, and current release. Read the screen carefully; do not enter a work account into a personal device unless you understand the management relationship.

## 3. Identify the signed-in user

These commands display the current user identity:

~~~powershell
whoami
$env:USERPROFILE
~~~

The first prints the account name in the current session. The second prints the profile path for the current process. Avoid sharing screenshots that reveal account names, organization names, or device identifiers publicly.

## 4. Sign-in methods

Windows may support password, PIN, fingerprint, face recognition, security key, or other methods depending on the device. A Windows Hello PIN is associated with the device sign-in experience and is not simply the same thing as your Microsoft account password.

Use a strong sign-in method, enable recovery options, and keep recovery codes or keys private. Never send a password or one-time sign-in code to someone who contacts you unexpectedly.

## 5. Add or remove accounts carefully

Settings > Accounts provides account and sign-in options. On managed devices, ask the administrator before adding or removing work accounts. Removing an account can affect access to its files, apps, and organization resources.

Before changing accounts, make sure files stored only in that user's profile are backed up and that another authorized administrator can still manage the PC.

## Exercises

### Exercise 1: Account versus profile
What is the difference between a user account and a profile folder?

**Answer:** The account identifies and authenticates a user; the profile folder stores that user's settings and files.

### Exercise 2: Identify the current session
Which command prints the current account identity?

**Answer:** whoami.

### Exercise 3: Personal or work account
Who should you ask before removing a work account from a company PC?

**Answer:** The organization's IT administrator, because policy and access may be managed centrally.

## Challenges

### Challenge 1: Map your profile
Use the USERPROFILE environment variable and File Explorer to locate your own Documents folder. Do not inspect another person's files.

**Sample answer:** If USERPROFILE is C:\Users\Sam, Documents is usually C:\Users\Sam\Documents, unless it has been redirected or synced.

### Challenge 2: Account recovery plan
Write down which sign-in methods and recovery channels are configured, without writing down passwords or recovery codes in a public note.

**Sample completion:** Record that a PIN and trusted recovery email are available; keep actual secrets in an approved secure password manager or account recovery system.

## Key takeaways
- Accounts provide identity and access; profiles store personal settings and files.
- Local, personal Microsoft, and organization accounts have different management relationships.
- A device PIN and account password are distinct sign-in concepts.
- Back up a profile before removing its account.
- Keep credentials and recovery information private.

## References
- [Microsoft Support: Manage user accounts in Windows](https://support.microsoft.com/en-us/windows/security/identity-signin/manage-user-accounts-in-windows)
- [Microsoft Support: Windows Hello](https://support.microsoft.com/en-gb/windows/security/configure-windows-hello)
- [Microsoft Learn: Environment variables](https://learn.microsoft.com/windows/deployment/usmt/usmt-recognized-environment-variables)
