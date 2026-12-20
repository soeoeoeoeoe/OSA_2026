# Ticket 3 — Linux Diagnostic Transcript

| Command | Expected | Got | Concluded |
| :--- | :--- | :--- | :--- |
| Baseline diagnostics ([`evidence.sudo/linux-diagnostics-before.txt`](evidence.sudo/linux-diagnostics-before.txt)) | `enp0s8` UP with static `192.168.56.10/24`; active services/ports | Full diagnostic dump captured; `22` and `53` listening, no Samba/SMB (`445`) | Baseline captured; SMB/445 absent on `lab01-ubuntu` (out of scope) |
| Initial ping check ([`evidence.sudo/linux-ping-before.txt`](evidence.sudo/linux-ping-before.txt)) | Reachability to peer on `192.168.56.0/24` | Initial ping results logged in evidence | Pre-recovery L3 baseline recorded |
| `sudo cp /etc/netplan/50-cloud-init.yaml ...` ([`evidence.sudo/linux-netplan-original-note.txt`](evidence.sudo/linux-netplan-original-note.txt)) | Backup created before editing netplan | Root-owned `.bak` referenced in note (139 B originally) | Rollback reference preserved without exposing root-locked file |
| Edit `/etc/netplan/50-cloud-init.yaml` + `netplan try` / reboot ([`evidence.sudo/linux-netplan-after.txt`](evidence.sudo/linux-netplan-after.txt)) | `enp0s3` DHCP, `enp0s8` `dhcp4: false` with `192.168.56.10/24` | Static `192.168.56.10/24` applied and persisted across reboot | Netplan config is clean and reboot-safe |
| `ip addr show enp0s8` ([`evidence.sudo/linux-ip-after-reboot.txt`](evidence.sudo/linux-ip-after-reboot.txt)) | `UP,LOWER_UP`, `inet 192.168.56.10/24` only | `3: enp0s8` UP with `192.168.56.10/24` (no extra DHCP lease) | Layer 1/2/3 addressing on `enp0s8` is healthy |
| `ip route` ([`evidence.sudo/linux-route-after-reboot.txt`](evidence.sudo/linux-route-after-reboot.txt)) | `192.168.56.0/24 dev enp0s8` + default route via `enp0s3` | `192.168.56.0/24` on `enp0s8`; default via `10.0.2.2` on `enp0s3` | Routing table is intact after reboot |
