# 10. Windows Security: Defender, Firewall, SmartScreen, and BitLocker

## Learning goals

Learn what the built-in security tools do, where to review them, and how to make safe checks without weakening protection.

## Security in layers

Microsoft Defender Antivirus checks for malware. Microsoft Defender Firewall controls network traffic. SmartScreen warns about some untrusted downloads and sites. Device encryption or BitLocker protects stored data if a device is lost. Sign-in protection helps keep other people out. No single feature replaces updates, backups, and careful downloads.

## Check Windows Security

Open Start, search for Windows Security, then open it. Review Virus & threat protection, Firewall & network protection, App & browser control, and Device security. Sections and names vary by Windows edition, version, installed security software, and organization policy. A green status is useful, but it cannot prove every file or website is safe.

## Antivirus and firewall

Real-time protection checks files as they are opened or downloaded. You can run a quick scan or a longer full scan from Virus & threat protection. Keep security intelligence up to date. Do not download a supposed cleaner from a pop-up.

The firewall filters network connections. Windows uses Domain, Private, and Public network profiles. A trusted home network may be Private; a cafÃ© hotspot should normally be Public. Do not turn off the firewall to make an app work. Verify the app and investigate a narrow, authorized rule instead. Work-managed devices may be controlled by IT.

## SmartScreen

SmartScreen can warn about suspicious downloads, apps, or sites. Read the warning and verify the publisher and download source. If you believe a warning is mistaken, visit the software makerâ€™s official website and check the signed publisher. Do not disable protection just because a random tutorial says so.

## Encryption and recovery keys

Encryption makes stored files harder to read without the correct credentials or recovery information. Availability and labels depend on hardware, Windows edition, and organization policy. Before changing encryption, ensure the recovery key is saved somewhere secure and separate from the PC. Never post it in a repository, chat, or screenshot. Ask IT before changing encryption on a managed device.

Safe review checklist:
1. Confirm that you own or administer the device.
2. Check whether encryption is already enabled.
3. Confirm that you can access the recovery key backup.
4. Follow Windowsâ€™ on-screen instructions and keep the device powered.
5. Verify the resulting status.

This is a review workflow; it does not start encryption automatically.

## Exercises

1. Which section has antivirus scan controls?
2. A trusted app is blocked on cafÃ© Wi-Fi. Should you disable the firewall?
3. What should you do with an encryption recovery key?

**Answers:** 1. Virus & threat protection. 2. No: keep the firewall enabled and investigate a narrow, authorized rule. 3. Keep it secure and separate from the PC; never share it publicly.

## Challenges

1. Review the sections available in Windows Security without changing anything.
2. Write your rule for responding to a SmartScreen warning.

**Sample answers:** 1. Your edition may show Virus & threat protection, Firewall & network protection, and App & browser control; the exact list varies. 2. â€œI will verify the source and publisher before deciding whether to trust a download.â€

## Key takeaways

- Treat Windows Security as a dashboard for several protections.
- Keep antivirus and firewall enabled; investigate warnings before dismissing them.
- Check edition and device support before relying on encryption.
- Keep recovery keys private and retrievable.

## References

- [Windows Security app](https://support.microsoft.com/en-us/windows/security/windows-security/stay-protected-with-the-windows-security-app)
- [Microsoft Defender Antivirus](https://learn.microsoft.com/defender-endpoint/microsoft-defender-antivirus-windows)
- [Microsoft Defender Firewall](https://support.microsoft.com/en-us/windows/security/windows-security/firewall-and-network-protection-in-the-windows-security-app)
- [BitLocker overview](https://support.microsoft.com/en-us/windows/security/encryption/bitlocker-overview)
