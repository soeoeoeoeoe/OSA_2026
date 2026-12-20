# Ticket 3
### Pair: Vitalina Shemetova + Jazylbekova Inzhu 6th group

## 1. What was asked

From: Madina S. (Accounts) · Subject: internet not working on the new machines

>“The intern cannot open the shared folder and says the internet is broken. I checked on my machine and everything is fine. Both new computers have the problem. It was working on Friday. Please fix today, we have reporting.”

## 2. What was actually needed

The report frames the issue as a missing shared folder and possibly broken internet, which led me to look at the wrong symptoms at first. In reality, the internet/external path was not the core blocker, and the real issue was unstable Host-Only Layer 3 connectivity between lab01-ubuntu (`192.168.56.10/24` on `enp0s8`) and lab02-windows (`192.168.56.103` on `Ethernet 2`). I assumed both VMs belonged to the same VirtualBox Host-Only segment (`192.168.56.0/24`) and that restoring clean, repeatable ICMP/ARP/routing on that link was the required deliverable.

## 3. What I did

On `lab01-ubuntu`, I backed up `/etc/netplan/50-cloud-init.yaml`, pinned a static `192.168.56.10/24` address (`dhcp4: false`) on `enp0s8` while keeping `enp0s3` on DHCP, applied it with `netplan try`, and rebooted to verify persistence. On `lab02-windows`, I adjusted interface metrics (`Ethernet 2` to `5`, `Ethernet` to `50`), flushed the ARP cache (`arp -d *`), bounced `Ethernet 2` (`admin=disabled` / `admin=enabled`), and confirmed `192.168.56.0/24` routing via interface `8` (`192.168.56.103`) with `0%` packet loss (`TTL=64`, RTT `0–1 ms`) on `ping -n 6 192.168.56.10`. Full transcripts are in [Linux transcript](Linux-Diagnostic-Transcript.md) and [Windows transcript](Windows-Diagnostic-Transcript.md)

* **Root causes & fixes:**

  * Linux (`lab01-ubuntu`): Host-Only addressing needed static persistence via Netplan; fixed by setting `enp0s8` to `192.168.56.10/24` and verifying after reboot.

  * Windows (`lab02-windows`): Stale ARP/neighbor state and link/metric contention caused initial `Destination host unreachable` and intermittent loss; fixed by metric updates, `arp -d *`, and toggling `Ethernet 2`.

* **Shell that made the fault easier to find:** Linux (`bash`) made the fault easier to pinpoint because `ip addr`, `ip route`, and `netplan` outputs are concise, deterministic, and separate NAT (`enp0s3`) from Host-Only (`enp0s8`) without Windows's mixed adapter/metric display quirks.

## 4. Evidence

* [`evidence.sudo/linux-diagnostics-before.txt`](evidence.sudo/linux-diagnostics-before.txt) — Proves baseline Linux interface, routing, and listening-port state.
* [`evidence.sudo/linux-ping-before.txt`](evidence.sudo/linux-ping-before.txt) — Proves pre-recovery ICMP baseline from Linux.
* [`evidence.sudo/linux-netplan-original-note.txt`](evidence.sudo/linux-netplan-original-note.txt) — Documents the pre-edit `/etc/netplan/50-cloud-init.yaml.bak` reference and post-reboot YAML layout.
* [`evidence.sudo/linux-netplan-after.txt`](evidence.sudo/linux-netplan-after.txt) — Proves Netplan configuration after static `192.168.56.10/24` assignment.
* [`evidence.sudo/linux-ip-after-reboot.txt`](evidence.sudo/linux-ip-after-reboot.txt) — Proves `enp0s8` stays UP with `192.168.56.10/24` after reboot.
* [`evidence.sudo/linux-route-after-reboot.txt`](evidence.sudo/linux-route-after-reboot.txt) — Proves Linux Host-Only and default routes survive reboot.
* [`evidence.sudo/win-firewall-before.txt`](evidence.sudo/win-firewall-before.txt) — Proves initial Windows firewall profile state before remediation.
* [`evidence.sudo/win-ipconfig-before.txt`](evidence.sudo/win-ipconfig-before.txt) — Proves pre-fix IPv4 configuration across Windows adapters.
* [`evidence.sudo/win-ipconfig-after.txt`](evidence.sudo/win-ipconfig-after.txt) — Proves `Ethernet 2` holds `192.168.56.103` (DHCP server `192.168.56.100`) after recovery.
* [`evidence.sudo/win-netsh-interface-before.txt`](evidence.sudo/win-netsh-interface-before.txt) — Proves initial admin/link state of Windows interfaces.
* [`evidence.sudo/win-netsh-interface-after.txt`](evidence.sudo/win-netsh-interface-after.txt) — Proves both `Ethernet` and `Ethernet 2` are `Enabled` and `Connected`.
* [`evidence.sudo/win-nslookup-before.txt`](evidence.sudo/win-nslookup-before.txt) — Proves DNS (192.168.0.1) resolves google.com, so DNS is not the cause.
* [`evidence.sudo/win-ping-arp-tracert-before.txt`](evidence.sudo/win-ping-arp-tracert-before.txt) — Proves initial ARP, ping, and path anomalies on Windows.
* [`evidence.sudo/win-ping-google-before.txt`](evidence.sudo/win-ping-google-before.txt) — Proves baseline external reachability check before Host-Only fixes.
* [`evidence.sudo/win-route-print-before.txt`](evidence.sudo/win-route-print-before.txt) — Proves pre-fix Windows IPv4 routing table.
* [`evidence.sudo/win-route-after.txt`](evidence.sudo/win-route-after.txt) — Proves `192.168.56.0/24` is `On-link` via interface `8` (`192.168.56.103`).
* [`evidence.sudo/win-arp-after.txt`](evidence.sudo/win-arp-after.txt) — Proves ARP resolves `192.168.56.10` to `08-00-27-74-b8-a3` on interface `0x8`.
* [`evidence.sudo/win-ping-after.txt`](evidence.sudo/win-ping-after.txt) — Proves `ping -n 6 192.168.56.10` succeeds with `0% loss` and `TTL=64`.
* [`evidence.sudo/win-smb-check.txt`](evidence.sudo/win-smb-check.txt) — Historical pre-fix connectivity check file kept in the evidence set (port 445 checks are not part of the fix).
* [`evidence.sudo/win-smb-check-after.txt`](evidence.sudo/win-smb-check-after.txt) — Historical post-run check file kept in the evidence set (port 445 checks are not part of the fix).
  
## 5. What I would do differently

* **What I initially searched for wrongly:** Following the "internet is broken" and "shared folder" framing, I spent early attention on external reachability (`win-ping-google-before.txt`), firewall profiles (`win-firewall-before.txt`), and port `445` checks instead of isolating the Host-Only adapter first.
* **What I initially left half-fixed:** Changing the metric alone (`netsh interface ipv4 set interface "Ethernet 2" metric=5`) and running an immediate ping left the Host-Only link half-recovered: `192.168.56.10` resolved in ARP and routed to interface `8`, yet runs still hit `Destination host unreachable` or `25–75%` packet loss until I flushed ARP (`arp -d *`) and cleanly bounced `Ethernet 2` (`admin=disabled` / `admin=enabled`).
* **Extra/unneeded commands & missteps:** Running `ipconfig /renew "Ethernet 2"` immediately after `admin=enabled` (before link-up) caused `media disconnected`; concatenating `route print 192.168.56.*` and `ping` on one line printed `route` help; and redirecting logs from `C:\Windows\System32` into relative `evidence\` paths failed until switching to the ticket folder. Next time, I will start in the ticket folder, check `arp -a`, `route print`, and `ping` on the Host-Only IP first, and wait for link-up before renewing or testing.

## Rejected alternatives & trade-offs:
- I did not restore the before-ticket3 snapshot or disable the Windows firewall because both would hide the fault instead of repairing it, and I did not stop at a one-off netsh metric tweak because it needed ARP/link cleanup and config-level persistence to stay reliable.
