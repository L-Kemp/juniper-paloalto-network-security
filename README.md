
# Juniper + Palo Alto Network Security

This project is about putting real networking equipment to work alongside virtual machines. I connected a **Juniper EX2300-48P switch** and a **Palo Alto PA-820 firewall** to a VMware environment to practice setting up separate networks, controlling traffic between them, and figuring out what happens when a connection doesn't work as expected.

The goal was simple: build a small, segmented network and test communication between VLANs using specific firewall rules.

## What I set up

- **Juniper EX2300-48P:** Configured separate VLANs and the connection to the firewall.
- **Palo Alto PA-820:** Set up the network gateways and firewall rules that control traffic between VLANs.
- **VMware Workstation:** Used Kali Linux and Ubuntu Server virtual machines to test connectivity.
- **Linux networking:** Configured persistent VLAN interfaces and static routes using NetworkManager.

I split the network into three areas:

| VLAN | Purpose | Network |
| --- | --- | --- |
| 100 | Management | `10.100.100.0/24` |
| 110 | Clients (Kali Linux) | `10.100.110.0/24` |
| 120 | Servers (Ubuntu Server) | `10.100.120.0/24` |

The Juniper switch and Palo Alto firewall are connected through a trunk link that carries these VLANs. Kali Linux uses `10.100.110.20`, and Ubuntu Server uses `10.100.120.20`.

## What worked

I created and checked a Palo Alto rule named `ALLOW-KALI-TO-UBUNTU-ICMP` to allow a specific ping test from Kali to Ubuntu.

**On November 9, 2026, Kali successfully pinged Ubuntu across VLANs 110 and 120 with 0% packet loss.** I repeated the test on **November 18, 2026**, and again received 4 of 4 replies (0% loss).

I also checked that both VMs were routing the test traffic through their Palo Alto gateways rather than VMware's NAT gateway. The firewall showed **265 cumulative hits** on the ICMP security rule as of November 18. That confirms the rule was being used, although the counter represents more than just these two tests.

**On December 17, 2026**, I configured persistent VLAN interfaces on both VMs and verified inter-VLAN connectivity after rebooting them.

I also created a separate firewall rule named `ALLOW-KALI-TO-UBUNTU-SSH` to allow SSH traffic from Kali to Ubuntu using Palo Alto's application-default service. Successful SSH sessions were confirmed through the Linux terminal and Palo Alto traffic logs.

## Troubleshooting along the way

Not every test worked the first time. I checked switch ports, VLAN settings, firewall policies, and packet captures to narrow down connection issues.

An SSH attempt initially timed out. After creating the SSH security rule, the connection reached the server but stalled during the key exchange. Using an alternative key exchange algorithm temporarily allowed the connection to succeed.

Further testing with the Don't Fragment flag revealed a packet-size limitation:

| ICMP payload | Total IPv4 packet size | Result |
| --- | --- | --- |
| 1472 bytes | 1500 bytes | Failed |
| 1469 bytes | 1497 bytes | Failed |
| 1468 bytes | 1496 bytes | Passed |

Both VMs showed the same limitation when communicating with their respective firewall gateways, pointing toward a problem along the shared VLAN-tagged network path.

I traced the issue to the ASIX USB Ethernet adapter used by VMware to connect to the physical network. Enabling its **4KB JumboPacket setting** resolved the observed packet-size limitation without changing the 1500-byte MTU on either VM.

After making this change, I successfully tested 1500-byte IPv4 packets with 0% packet loss and established an SSH session using the default key exchange algorithm.

The results were consistent with a frame-size limitation affecting 802.1Q-tagged traffic. The exact internal behavior of the adapter driver was not independently verified.

## Network diagram

[View my network topology and setup notes](NETWORK_TOPOLOGY.md)

## Configuration notes

[View my Juniper and Palo Alto configuration notes](CONFIGURATION_NOTES.md)

## Testing and troubleshooting

[View my connectivity tests and troubleshooting notes](TESTING_AND_TROUBLESHOOTING.md)

## Configuration and test screenshots

- [Juniper VLAN and trunk configuration](juniper-vlans-trunk-configuration.png)
- [Successful Kali-to-Ubuntu connectivity test](kali-to-ubuntu-inter-vlan-ping.png)
- [Palo Alto firewall rule usage](paloalto-security-rule-usage.png)
- [Palo Alto VLAN interfaces and security zones](paloalto-vlan-interfaces.png)
- [Palo Alto ICMP security policy](paloalto-icmp-security-rule.png)
- [Successful ICMP test and initial SSH failure](08-icmp-success-ssh-connection-failure.png)
- [Inter-VLAN SSH session validation](09-inter-vlan-ssh-session-validation.png)
- [SSH key exchange workaround](10-ssh-key-exchange-success.png)
- [Palo Alto SSH policy commit and traffic validation](11-palo-alto-ssh-commit-and-traffic-validation.png)
- [ASIX JumboPacket remediation](12-asix-jumbo-packet-remediation.png)
- [MTU testing before and after remediation](13-mtu-before-and-after-remediation.png)
- [Successful SSH connection using default key exchange](14-native-ssh-post-remediation-success.png)

## What's coming next

I'll continue documenting configuration details, troubleshooting, and additional tests as I expand the network.

Full cold-start validation is pending while I investigate a Juniper startup issue encountered after shutting down the lab.

## What this project shows

Practical experience with **managed switching, VLANs, Palo Alto firewall policies, VMware networking, Linux network configuration, SSH, MTU analysis, and network troubleshooting** using physical equipment.

*This is a personal network-security project, not a production deployment.*
