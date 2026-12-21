\# Proxmox Network Interface ens37 Down



\## 1. Problem Description



During the Proxmox network configuration, I noticed that the network interface `ens37` was showing a DOWN state when I executed the `ip a` command.



\## 2. Symptoms



The interface appeared with the following status:



\- Interface: ens37

\- State: DOWN

\- MTU: 1500

\- Qdisc: noop



\## 3. Root Cause



The network interface was not administratively activated in Proxmox.



\## 4. Troubleshooting



I checked the network interface status using:



```bash

ip -br link

```



Then, I checked the detailed interface information:



```bash

ip link show ens37

```



\## 5. Solution



I activated the interface using:



```bash

ip link set ens37 up

```



\## 6. Verification



I checked the interface status again:



```bash

ip -br link show ens37

```



The interface status changed to UP.



\## 7. Lessons Learned



\- Learned how to identify network interface states in Linux.

\- Learned how to activate a network interface using the `ip link` command.

\- Understood the difference between an administratively DOWN interface and an UP interface.



\## 8. Important Note



The command `ip link set ens37 up` activates the interface temporarily. Persistent activation requires the appropriate network configuration in Proxmox.

