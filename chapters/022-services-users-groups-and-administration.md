# 22. Services, Users, Groups, and Administration

## Learning goals

Understand Windows services and accounts, inspect service status safely, and recognize when administrator access is required.

## Services

A Windows service is a background component that can start automatically or when requested. Examples include networking, printing, and update components. Open Start and search for Services to view the management console. You can inspect a serviceâ€™s name, status, startup type, and description.

PowerShell can list services without changing them:

~~~powershell
Get-Service
Get-Service | Where-Object Status -eq "Running"
~~~

Do not stop or disable an unfamiliar service to â€œspeed upâ€ Windows. A service can be required by hardware, security software, or another app. If a known app has a service problem, use the vendorâ€™s support steps.

## Accounts and groups

A Windows account represents a person or service. A standard user can use everyday apps; an administrator can make system-wide changes. Local groups assign sets of permissions. Use standard accounts for routine work and approve elevation only for changes you understand.

On some editions, Settings provides a Family & other users area to add accounts. Local Users and Groups management tools may not be present on Home editions. Organization policies can also control account creation. Do not create an admin account for someone unless authorized.

## User Account Control (UAC)

UAC asks for confirmation when an app requests elevated permissions. Read the publisher and requested change before approving. A familiar app should not automatically receive administrator access just because it asks.

## Exercises

1. What is a Windows service?
2. Does Get-Service change a service?
3. Why use a standard account for everyday work?

**Answers:** 1. A background component that can run automatically or on request. 2. No, it displays service information. 3. It limits the impact of mistakes or malicious software.

## Challenges

1. Run Get-Service and find one running service. Read its display name; do not stop it.
2. Find the account type shown for your sign-in and record whether it is standard or administrator. Do not change it.

**Sample answers:** 1. â€œA running service appears with Status Running; I left it unchanged.â€ 2. â€œSettings indicates my account type.â€ Exact wording depends on edition and organization.

## Key takeaways

- Inspect services before considering any change.
- Use a standard account for routine work.
- Approve UAC prompts only when you understand the requested action.
- Account tools vary by edition and organization policy.

## References

- [Get-Service PowerShell reference](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-service)
- [User Account Control settings](https://support.microsoft.com/en-us/windows/security/user-account-control-settings)
- [Manage user accounts in Windows](https://support.microsoft.com/en-us/windows/security/identity-signin/manage-user-accounts-in-windows)
