# 12. Networking: Wi-Fi, IP, DNS, and Troubleshooting

## Learning goals

Understand how a Windows PC joins a network, what IP addresses and DNS do, and how to collect basic diagnostic information safely.

## Wi-Fi basics

A wireless network name is its SSID. Its password lets an approved device join. In Settings, open Network & internet to view Wi-Fi status and known networks. On public Wi-Fi, use the Public profile where appropriate; this limits discovery and sharing compared with a trusted private home network. Do not post your home Wi-Fi password. A router guest network is useful for visitors.

## IP address, gateway, and DNS

An IP address identifies a device on a network. The default gateway is usually the router that forwards traffic to other networks. DNS translates a name such as example.com into an IP address.

This PowerShell command only displays network configuration:

~~~powershell
ipconfig /all
~~~

Find the active Wi-Fi or Ethernet adapter. An address beginning with 169.254 can indicate that the device did not obtain a normal address from the network. Do not post full output publicly because it may expose device and network details.

Check DNS resolution with:

~~~powershell
Resolve-DnsName example.com
~~~

Test whether a host responds to ICMP with:

~~~powershell
ping example.com
~~~

A failed ping alone does not prove the internet is down: some networks block ping. Compare with a browser and another known service.

## A safe troubleshooting order

1. Check airplane mode, Wi-Fi switch, cable, and signal.
2. Confirm that you joined the intended network and entered the correct password.
3. Test another website or another device.
4. Restart the app, then disconnect and reconnect to the network.
5. Restart a router only if you control it and other users are ready for a brief interruption.
6. Use Windowsâ€™ network troubleshooter and record its exact message.
7. On a managed network, contact IT before changing IP, proxy, VPN, or DNS settings.

Avoid network-reset instructions as a first step. A reset can remove saved networks, VPN settings, or custom configuration.

## VPN and proxy

A VPN creates an encrypted connection to another network; organizations commonly require one for remote access. A proxy forwards some web traffic. Use the instructions from your organization. Random public VPNs or proxy settings can expose traffic or break access.

## Exercises

1. What does DNS do?
2. Why does ping failing not always mean the internet is unavailable?
3. Which command displays adapter configuration?

**Answers:** 1. It resolves names into network addresses. 2. A network may block ICMP while allowing web traffic. 3. ipconfig /all.

## Challenges

1. Run ipconfig /all locally and identify the active adapter, gateway, and DNS servers. Keep the output private.
2. Compare Resolve-DnsName example.com with opening the site in a browser.

**Sample answers:** 1. â€œWi-Fi is active, a gateway is present, and DNS servers are listed.â€ Values vary. 2. If DNS works but browsing does not, investigate the browser, proxy, firewall, or website rather than assuming DNS is broken.

## Key takeaways

- IP addresses identify devices; gateways route traffic; DNS resolves names.
- Gather facts before changing network settings.
- Public profiles limit sharing.
- Keep diagnostic output private and avoid resets until simpler checks are done.

## References

- [Fix Wi-Fi connection issues in Windows](https://support.microsoft.com/en-us/windows/experience/connectivity-networking/fix-wi-fi-connection-issues-in-windows)
- [Windows command reference](https://learn.microsoft.com/windows-server/administration/windows-commands/windows-commands)
- [Resolve-DnsName PowerShell reference](https://learn.microsoft.com/powershell/module/dnsclient/resolve-dnsname)
