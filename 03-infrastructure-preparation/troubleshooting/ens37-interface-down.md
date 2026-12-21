# Proxmox Network Interface ens37 Down



## 1. Problem Description



During the Proxmox network configuration, I noticed that the network interface `ens37` was showing a DOWN state when I executed the `ip a` command.



## 2. Symptoms



The interface appeared with the following status:



- Interface: ens37

- State: DOWN

- MTU: 1500

- Qdisc: noop



## 3. Root Cause



The network interface was not administratively activated in Proxmox.



## 4. Troubleshooting



I checked the network interface status using:



```bash

ip -br link

```

<img width="727" height="93" alt="image" src="https://github.com/user-attachments/assets/32e71376-de3b-4284-b34b-7ede50763ee5" />



Then, I checked the detailed interface information:



```bash

ip link show ens37

```

<img width="880" height="82" alt="image" src="https://github.com/user-attachments/assets/5e5c2212-9982-4636-89fe-58bf322bc9ab" />



## 5. Solution



I activated the interface using:



```bash

ip link set ens37 up

```



## 6. Verification



I checked the interface status again:



```bash

ip -br link show ens37

```

<img width="978" height="198" alt="image" src="https://github.com/user-attachments/assets/103f67af-c775-4b6f-a3ce-c794507f0a14" />


The interface status changed to UP.



## 7. Lessons Learned



- Learned how to identify network interface states in Linux.

- Learned how to activate a network interface using the `ip link` command.

- Understood the difference between an administratively DOWN interface and an UP interface.



## 8. Important Note



The command `ip link set ens37 up` activates the interface temporarily. Persistent activation requires the appropriate network configuration in Proxmox.

