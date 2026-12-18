
# Network Topology

This is the basic layout of my Juniper and Palo Alto network project. I used a physical switch and firewall with VMware virtual machines to test how traffic moves between separate VLANs.

![Juniper and Palo Alto network topology](network-topology.png)

## How everything connects

- **Juniper EX2300-48P:** The switch handles VLANs 100 (management), 110 (clients), and 120 (servers).
- **Palo Alto PA-820:** The firewall is connected to the Juniper switch over a VLAN trunk (`ge-0/0/0` on Juniper to `ethernet1/2` on Palo Alto). It provides the VLAN gateways and controls traffic between networks.
- **ASIX USB Ethernet adapter:** Connects the Windows host to the Juniper switch through `ge-0/0/1`, a trunk port carrying all three VLANs with native VLAN 100.
- **VMware Workstation:** Uses VMnet5 bridged to the ASIX adapter, allowing the virtual machines to communicate with the physical network.
- **Kali Linux:** `10.100.110.20` on VLAN 110, using the persistent VLAN interface `eth2.110`.
- **Ubuntu Server:** `10.100.120.20` on VLAN 120, using the persistent VLAN interface `ens38.120`.

Both virtual machines retain their existing VMware NAT connections while routing inter-VLAN traffic through their respective Palo Alto gateways.

## Connection tests

On **November 9, 2026**, I successfully pinged Ubuntu from Kali across the VLANs, with **0% packet loss**. The Palo Alto policy used for that test was named `ALLOW-KALI-TO-UBUNTU-ICMP`.

On **December 17, 2026**, I also established an SSH session between the two virtual machines using a separate firewall rule named `ALLOW-KALI-TO-UBUNTU-SSH`.

After resolving a packet-size limitation affecting the shared network path, I confirmed that 1500-byte IPv4 packets and SSH traffic could pass between the VLANs successfully.

This diagram shows the **logical network**, not a complete cable-by-cable port map. The physical topology remained unchanged during the SSH and MTU troubleshooting.

[Back to the project overview](README.md) · [Configuration notes](CONFIGURATION_NOTES.md) · [Testing and troubleshooting](TESTING_AND_TROUBLESHOOTING.md)
