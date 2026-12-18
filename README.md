# Juniper + Palo Alto Network Security

This project is about putting real networking equipment to work alongside virtual machines. I connected a **Juniper EX2300-48P switch** and a **Palo Alto PA-820 firewall** to a VMware environment to practice setting up separate networks, controlling traffic between them, and figuring out what happens when a connection doesn't work as expected.

The goal was simple: build a small, segmented network, control communication between VLANs using specific firewall rules, and verify that the network remains functional after a complete shutdown and restart.

**Current status:** Operational — cold-start connectivity validation completed on December 17, 2026.

## What I set up

- **Juniper EX2300-48P:** Configured separate VLANs, trunk connections, access ports, and management interfaces.
- **Palo Alto PA-820:** Set up the network gateways and application-specific firewall rules that control traffic between VLANs.
- **VMware Workstation:** Used Kali Linux and Ubuntu Server virtual machines to test connectivity.
- **Linux networking:** Configured persistent VLAN interfaces and static routes using NetworkManager.
- **Windows networking:** Configured a dedicated physical network adapter and a narrowly scoped inbound firewall rule for lab management.

I split the network into three areas:

| VLAN | Purpose | Network |
| --- | --- | --- |
| 100 | Management | `10.100.100.0/24` |
| 110 | Clients (Kali Linux) | `10.100.110.0/24` |
| 120 | Servers (Ubuntu Server) | `10.100.120.0/24` |

The Juniper switch and Palo Alto firewall are connected through a trunk link that carries these VLANs. Kali Linux uses `10.100.110.20`, and Ubuntu Server uses `10.100.120.20`.

## What worked

I created and checked a Palo Alto rule named `ALLOW-KALI-TO-UBUNTU-ICMP` to allow a specific ping test from Kali to Ubuntu.

**On November 9, 2026, Kali successfully pinged Ubuntu across VLANs 110 and 120 with 0% packet loss.** I repeated the test on **November 18, 2026**, and again received 4 of 4 replies with 0% loss.

I also checked that both VMs were routing the test traffic through their Palo Alto gateways rather than VMware's NAT gateway. The firewall showed **265 cumulative hits** on the ICMP security rule as of November 18. That confirms the rule was being used, although the counter represents more than just these two tests.

**On December 17, 2026**, I configured persistent VLAN interfaces and static routes on both VMs and verified inter-VLAN connectivity after rebooting them.

I also created a separate firewall rule named `ALLOW-KALI-TO-UBUNTU-SSH` to allow SSH traffic from Kali to Ubuntu using Palo Alto's application-default service. Successful SSH sessions were confirmed through the Linux terminal and Palo Alto traffic logs.

## Troubleshooting along the way

Not every test worked the first time. I checked switch ports, VLAN settings, firewall policies, packet captures, and network adapter settings to narrow down connection issues.

### SSH and packet-size limitations

An SSH attempt initially timed out. After creating the SSH security rule, the connection reached the server but stalled during key exchange. Using an alternative key exchange algorithm temporarily allowed the connection to succeed.

Further testing with the Don't Fragment flag revealed a packet-size limitation:

| ICMP payload | Total IPv4 packet size | Result |
| --- | --- | --- |
| 1472 bytes | 1500 bytes | Failed |
| 1469 bytes | 1497 bytes | Failed |
| 1468 bytes | 1496 bytes | Passed |

Both VMs showed the same limitation when communicating with their respective firewall gateways, pointing toward a problem along the shared VLAN-tagged network path.

I focused on the ASIX USB Ethernet adapter used by VMware to connect to the physical network. Enabling its **4KB JumboPacket setting** resolved the observed packet-size limitation without changing the 1500-byte MTU on either VM.

After making this change, I successfully tested 1500-byte IPv4 packets with 0% packet loss and established an SSH session using the default key exchange algorithm.

The results were consistent with a frame-size limitation affecting 802.1Q-tagged traffic. The exact internal behavior of the adapter driver was not independently verified.

### Management connectivity

During cold-start testing, Windows could ping the Juniper switch, but the switch could not ping Windows.

I verified the Juniper ARP table, checked the Windows network profile, and found that the inbound ICMP echo-request rules were disabled.

Rather than disabling Windows Firewall, I created a rule that allows ICMP echo requests only from the Juniper management address through the designated lab network adapter.

The subsequent test returned **10 of 10 replies with 0% packet loss**, restoring bidirectional management connectivity.

### Juniper startup and recovery

After shutting down the lab, I encountered a Juniper startup issue that temporarily prevented normal console access.

Following a later restart, I regained access and checked the switch's hardware status, temperatures, fans, storage, system alarms, VLAN configuration, and startup logs.

I also corrected the system clock, configured the local time zone, and saved a rescue configuration for future recovery.

The switch passed the subsequent operational and connectivity checks. Some startup log errors remain unexplained and are documented in the troubleshooting notes.

## Cold-start validation

On **December 17, 2026**, I completed functional testing after restarting the physical networking equipment and both virtual machines.

| Test | Result |
| --- | --- |
| Juniper hardware and configuration checks | Passed |
| Palo Alto physical trunk connectivity | Passed |
| Windows management connectivity | Passed |
| Persistent Linux VLAN interfaces | Passed |
| Persistent static routes | Passed |
| Individual VLAN gateway connectivity | Passed |
| Kali-to-Ubuntu connectivity | 10/10 replies, 0% loss |
| 1500-byte IPv4 packet transmission | 0% packet loss |
| Default SSH key exchange | Passed |
| SSH authentication and remote session | Passed |
| Palo Alto SSH traffic log correlation | Passed |

Both virtual machines retained their VLAN configurations and static routes without manual reconfiguration.

I also verified that SSH worked using its default key exchange algorithm, without the earlier workaround. By matching the connection addresses and source port between the Ubuntu SSH session and Palo Alto traffic logs, I confirmed that the traffic passed through the intended security rule and terminated normally.

The cold-start tests confirmed that the network configuration and previous connectivity fixes remained effective.

## Network diagram

[View my network topology and setup notes](NETWORK_TOPOLOGY.md)

## Configuration notes

[View my Juniper, Palo Alto, Windows, and Linux configuration notes](CONFIGURATION_NOTES.md)

## Testing and troubleshooting

[View my connectivity tests, troubleshooting methods, and cold-start validation](TESTING_AND_TROUBLESHOOTING.md)

## Configuration and test screenshots

### Initial network configuration

- [Juniper VLAN and trunk configuration](juniper-vlans-trunk-configuration.png)
- [Successful Kali-to-Ubuntu connectivity test](kali-to-ubuntu-inter-vlan-ping.png)
- [Palo Alto firewall rule usage](paloalto-security-rule-usage.png)
- [Palo Alto VLAN interfaces and security zones](paloalto-vlan-interfaces.png)
- [Palo Alto ICMP security policy](paloalto-icmp-security-rule.png)

### SSH and MTU troubleshooting

- [Successful ICMP test and initial SSH failure](08-icmp-success-ssh-connection-failure.png)
- [Inter-VLAN SSH session validation](09-inter-vlan-ssh-session-validation.png)
- [SSH key exchange workaround](10-ssh-key-exchange-success.png)
- [Palo Alto SSH policy commit and traffic validation](11-palo-alto-ssh-commit-and-traffic-validation.png)
- [ASIX JumboPacket remediation](12-asix-jumbo-packet-remediation.png)
- [MTU testing before and after remediation](13-mtu-before-and-after-remediation.png)
- [Successful SSH connection using default key exchange](14-native-ssh-post-remediation-success.png)

### Cold-start recovery and validation

- [Juniper management connectivity restored](15-juniper-management-connectivity-restored.png)
- [Juniper rescue configuration saved](16-juniper-rescue-configuration-saved.png)
- [Juniper system clock correction](17-juniper-system-clock-correction.png)
- [Kali persistent VLAN cold-start validation](18-kali-persistent-vlan-cold-start-validation.png)
- [Ubuntu persistent VLAN cold-start validation](19-ubuntu-persistent-vlan-cold-start-validation.png)
- [Inter-VLAN MTU cold-start validation](20-inter-vlan-mtu-cold-start-validation.png)
- [SSH session endpoint validation](21-ssh-session-endpoint-validation.png)
- [Palo Alto SSH cold-start log validation](22-palo-alto-ssh-cold-start-log-validation.png)

## What's coming next

The network is operational, and the cold-start connectivity tests have been completed.

I'll continue expanding the project with additional configuration and security testing, including:

- Testing firewall deny policies and unauthorized inter-VLAN traffic.
- Configuring NTP synchronization for consistent device timestamps.
- Creating external configuration backups.
- Exploring additional firewall logging and traffic analysis.
- Monitoring the previously observed Juniper startup errors.

The earlier reverse-direction packet drops and certain Juniper startup errors remain documented without a confirmed cause.

## What this project shows

Practical experience with:

- Managed switching, VLAN segmentation, and 802.1Q trunking.
- Inter-VLAN routing and application-specific Palo Alto firewall policies.
- VMware bridged networking and persistent Linux network configuration.
- Windows Firewall administration and management network security.
- SSH troubleshooting, MTU analysis, and physical network adapter remediation.
- Network equipment diagnostics and configuration recovery.
- Traffic log analysis and endpoint-to-firewall session correlation.
- Systematic troubleshooting and post-remediation validation.

This project demonstrates not only how I configured the network, but also how I investigated connectivity failures, implemented targeted fixes, and verified that those fixes remained effective after restarting the environment.

*This is a personal network-security project, not a production deployment.*
