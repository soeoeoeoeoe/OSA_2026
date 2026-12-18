# Ticket 3 — Linux Transcript (`lab01-ubuntu`)

## Initial State
- NAT / DNS (`enp0s3`, 10.0.2.15/24, gateway `10.0.2.2`): operational; external reachability and DNS resolution verified.
- hosts: clean/default.
- Firewall (`ufw`): inactive.
- SMB / Samba (`smbd` / `nmbd`): not installed; ports 139/445 not listening locally.
- Host-only interface (`enp0s8`): duplicate addressing observed (`192.168.56.10/24` static + 192.168.56.102/24 DHCP).

## Root Cause
- /etc/netplan/50-cloud-init.yaml configured enp0s8 with both dhcp4: true and static 192.168.56.10/24.

## Actions Taken
1. Captured baseline evidence in evidence/:
   - linux-ip-before.txt
   - linux-route-before.txt
   - linux-netplan-before.txt
2. Backed up /etc/netplan/50-cloud-init.yaml to evidence/50-cloud-init.yaml.bak.
3. Disabled dhcp4 on enp0s8 in /etc/netplan/50-cloud-init.yaml, applied via sudo netplan try, and rebooted (`sudo reboot`).
4. Captured post-reboot evidence:
   - linux-ip-after-reboot.txt
   - linux-route-after-reboot.txt
   - linux-netplan-after.txt (140 bytes; note: - 192.168.56.10/24 indentation sits at the addresses: level, though applied cleanly)

## Post-Reboot Verification
- enp0s8: UP, single address 192.168.56.10/24 (DHCP .102 gone).
- Routing: 192.168.56.0/24 dev enp0s8 active; default route via 10.0.2.2 dev enp0s3 intact.
- Neighbor reachability: ping -c 3 192.168.56.100 -> 0% packet loss (avg ~0.55 ms).

## Open Blocker
- SMB/445 reachability to 192.168.56.100 and 192.168.56.10 was not confirmed open (see `transcript-windows.md`).

  # Ticket 3 — Windows Transcript (`lab02-windows`)

## Initial State
- Primary adapter (`Ethernet`, NAT, `10.0.2.15/24`): operational; DNS and hosts clean.
- Windows Firewall: enabled across profiles (`BlockInbound,AllowOutbound`); File and Printer Sharing rules present.
- Secondary adapter (`Ethernet 2`, Intel PRO/1000 MT Desktop Adapter #2, MAC `08-00-27-0D-34-58`): initially disabled, then Media State: Media disconnected.

## Root Cause
- Ethernet 2 lacked an active link/cable attachment in VirtualBox and had not renewed its lease on the 192.168.56.0/24 host-only segment.

## Actions Taken
1. Enabled interface: netsh interface set interface name="Ethernet 2" admin=enabled.
2. Attached virtual cable / verified Adapter 2 network binding in VirtualBox.
3. Renewed lease: ipconfig /renew "Ethernet 2" -> obtained 192.168.56.103/24.

## Verification
- ping 192.168.56.10 (`lab01-ubuntu`): 0% loss (<= 1 ms).
- ping 192.168.56.100: ICMP succeeded (`PingSucceeded: True`, RTT `0 ms`).
- SMB port check (`Test-NetConnection -Port 445`):
  - 192.168.56.100: TcpTestSucceeded: False
  - 192.168.56.10: TcpTestSucceeded: False

## Open Blocker
- Host-only L3 connectivity between VMs is restored, but SMB TCP/445 is not accepting connections on either 192.168.56.100 or 192.168.56.10.

  # Ticket 3 Summary

- Status: Network layer restored; shared-folder SMB access (TCP/445) blocked/unconfirmed.
- Fixed on `lab01-ubuntu`: Removed duplicate dhcp4: true on enp0s8 in /etc/netplan/50-cloud-init.yaml; persists after reboot (`192.168.56.10/24`).
- Fixed on `lab02-windows`: Enabled Ethernet 2, reconnected VirtualBox cable, renewed lease (`192.168.56.103/24`); ping to .10 is 0% loss.
- Not a bug (as scoped): NAT/DNS/hosts work on both VMs; Samba is not installed on lab01-ubuntu (not required unless Ubuntu is the file server).
- Remaining blocker: 192.168.56.100:445 and 192.168.56.10:445 both return False on Test-NetConnection. Confirm target share IP, port, or protocol in the lab spec.
- Artifacts: transcript-linux.md, transcript-windows.md, and evidence/ (`linux-ip-before.txt`, linux-ip-after-reboot.txt, linux-route-before.txt, linux-route-after-reboot.txt, linux-netplan-before.txt, linux-netplan-after.txt, `50-cloud-init.yaml.bak`).
