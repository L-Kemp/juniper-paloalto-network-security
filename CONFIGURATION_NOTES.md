# Switch and Firewall Configuration Notes

Here's how I set up the Juniper switch, Palo Alto firewall, Windows management workstation, and VMware networking for this project. These are the settings I recorded and tested, **not a complete backup of either device's configuration**.

## Keeping the networks separate

I divided the network into three VLANs so I could manage the equipment separately and control traffic between client and server machines.

| VLAN | Name | Network | Gateway |
| --- | --- | --- | --- |
| 100 | `LAB-MGMT` | `10.100.100.0/24` | `10.100.100.1` |
| 110 | `LAB-CLIENTS` | `10.100.110.0/24` | `10.100.110.1` |
| 120 | `LAB-SERVERS` | `10.100.120.0/24` | `10.100.120.1` |

The **Juniper EX2300-48P** handles the VLANs. Its `ge-0/0/0` trunk connects to `ethernet1/2` on the **Palo Alto PA-820** and carries all three VLANs.

The firewall uses tagged subinterfaces (`ethernet1/2.100`, `.110`, and `.120`) as their gateways.

## Device addressing

| Device | Interface | IP address |
| --- | --- | --- |
| Windows management workstation | `Ethernet 2` | `10.100.100.10/24` |
| Juniper switch | `irb.100` | `10.100.100.2/24` |
| Palo Alto management VLAN | `ethernet1/2.100` | `10.100.100.1/24` |
| Palo Alto client gateway | `ethernet1/2.110` | `10.100.110.1/24` |
| Palo Alto server gateway | `ethernet1/2.120` | `10.100.120.1/24` |
| Kali Linux | `eth2.110` | `10.100.110.20/24` |
| Ubuntu Server | `ens38.120` | `10.100.120.20/24` |

The physical devices also have dedicated management interfaces configured on a separate subnet:

| Device | Interface | IP address |
| --- | --- | --- |
| Juniper EX2300-48P | `me0` | `192.168.99.3/24` |
| Palo Alto PA-820 | MGT | `192.168.99.4/24` |

Serial console access is available for device administration and recovery independently of the Ethernet management path.

## Juniper switch configuration

- **Model:** EX2300-48P
- **Operating system:** Junos 24.4R1.9
- **Management VLAN:** 100
- **Time zone:** America/Los_Angeles

I verified these switch ports without changing their configurations during the December 17 troubleshooting and cold-start validation session:

| Port | Mode | VLANs / use |
| --- | --- | --- |
| `ge-0/0/0` | Trunk | VLANs 100, 110, 120 — Palo Alto connection |
| `ge-0/0/1` | Trunk | VLANs 100, 110, 120 — native VLAN 100 |
| `ge-0/0/2` | Access | VLAN 110 — clients |
| `ge-0/0/3` | Access | VLAN 120 — servers |

The `ge-0/0/1` trunk connects to the Windows host through an ASIX USB Ethernet adapter, allowing VMware to carry tagged traffic from both virtual machines.

### VLAN configuration

The following configuration was verified from the Juniper operational CLI:

```text
set vlans LAB-CLIENTS vlan-id 110
set vlans LAB-MGMT vlan-id 100
set vlans LAB-MGMT l3-interface irb.100
set vlans LAB-SERVERS vlan-id 120
```

### Management interfaces

```text
set interfaces irb unit 100 family inet address 10.100.100.2/24
set interfaces me0 unit 0 family inet address 192.168.99.3/24
```

### Configuration verification

```text
show vlans
show configuration interfaces | display set
show configuration vlans | display set
show ethernet-switching table
```

The VLAN assignments, trunk configurations, access ports, and management interface settings remained intact after the cold start.

### System time configuration

During the December 17 health assessment, I discovered that the switch had an incorrect system date and no configured time zone.

I configured the local time zone:

```text
configure
set system time-zone America/Los_Angeles
commit
exit
```

I manually corrected the system clock and verified it using:

```text
show system uptime
```

The switch currently uses its local clock. NTP synchronization has not yet been configured.

### Rescue configuration

I saved the active configuration as a Juniper rescue configuration:

```text
request system configuration rescue save
file list /config/rescue.conf.gz detail
```

After correcting the system clock, I saved the rescue configuration again.

| Setting | Value |
| --- | --- |
| Rescue configuration | `/config/rescue.conf.gz` |
| File size | 3233 bytes |
| Last verified | December 17, 2026 |
| Status | Saved and verified |

This provides a locally stored configuration recovery point.

## Palo Alto firewall configuration

- **Model:** PA-820
- **Operating system:** PAN-OS 11.1.5
- **Physical trunk interface:** `ethernet1/2`
- **Interface mode:** Layer 3
- **Verified link speed:** 1000 Mbps, full duplex

### VLAN subinterfaces

| Subinterface | VLAN tag | IP address | Security zone |
| --- | --- | --- | --- |
| `ethernet1/2.100` | 100 | `10.100.100.1/24` | Management VLAN |
| `ethernet1/2.110` | 110 | `10.100.110.1/24` | `LAB-CLIENTS` |
| `ethernet1/2.120` | 120 | `10.100.120.1/24` | `LAB-SERVERS` |

### Application-specific security rules

I created separate Palo Alto security rules to allow specific types of traffic between the two virtual machines rather than opening up all traffic between the VLANs.

| Setting | ICMP rule | SSH rule |
| --- | --- | --- |
| Rule name | `ALLOW-KALI-TO-UBUNTU-ICMP` | `ALLOW-KALI-TO-UBUNTU-SSH` |
| From | `LAB-CLIENTS` | `LAB-CLIENTS` |
| To | `LAB-SERVERS` | `LAB-SERVERS` |
| Source | `10.100.110.20` | `10.100.110.20` |
| Destination | `10.100.120.20` | `10.100.120.20` |
| Application | `ping` | `ssh` |
| Service | `application-default` | `application-default` |
| Action | Allow | Allow |
| Logging | At session end | At session end |

The SSH rule was added and successfully committed on **December 17, 2026**. Both rules are positioned above the default interzone deny rule.

### Operational verification

```text
show interface ethernet1/2
show system software status
show log traffic rule equal ALLOW-KALI-TO-UBUNTU-SSH
```

Following the cold start, the physical trunk interface was operational, software services were running, and SSH traffic logs confirmed that sessions matched the intended security policy.

## VMware and Linux network configuration

For the VMware side, I used **VMnet5 bridged to the ASIX USB Ethernet adapter**, with separate VLAN interfaces on Kali and Ubuntu.

| Setting | Kali Linux | Ubuntu Server |
| --- | --- | --- |
| Parent interface | `eth2` | `ens38` |
| VLAN interface | `eth2.110` | `ens38.120` |
| VLAN ID | 110 | 120 |
| IP address | `10.100.110.20/24` | `10.100.120.20/24` |
| VLAN gateway | `10.100.110.1` | `10.100.120.1` |
| Remote network | `10.100.120.0/24` | `10.100.110.0/24` |
| MTU | 1500 | 1500 |
| Autoconnect | Enabled | Enabled |

The original VLAN interfaces and routes were temporary and did not survive a reboot. I replaced them with persistent NetworkManager connection profiles.

### Kali Linux

```bash
sudo nmcli connection add type vlan \
    con-name LAB-CLIENTS \
    ifname eth2.110 dev eth2 id 110 \
    ipv4.method manual \
    ipv4.addresses 10.100.110.20/24 \
    ipv4.never-default yes \
    ipv4.routes "10.100.120.0/24 10.100.110.1" \
    ipv6.method disabled \
    connection.autoconnect yes

sudo nmcli connection up LAB-CLIENTS
```

### Ubuntu Server

```bash
sudo nmcli connection add type vlan \
    con-name LAB-SERVERS \
    ifname ens38.120 dev ens38 id 120 \
    ipv4.method manual \
    ipv4.addresses 10.100.120.20/24 \
    ipv4.never-default yes \
    ipv4.routes "10.100.110.0/24 10.100.120.1" \
    ipv6.method disabled \
    connection.autoconnect yes

sudo nmcli connection up LAB-SERVERS
```

These profiles route traffic between the client and server VLANs through the Palo Alto firewall while keeping the existing VMware NAT connections and default routes.

### Persistent configuration verification

Kali Linux:

```bash
ip -br addr show eth2.110
ip route
ping -c 4 10.100.110.1
```

Ubuntu Server:

```bash
ip -br addr show ens38.120
ip route
ping -c 4 10.100.120.1
```

Both VMs retained their VLAN interfaces, IP addresses, and static routes following individual reboots and a complete lab cold start.

No manual recreation of the VLAN interfaces was required.

## Windows management workstation configuration

The Windows host uses a dedicated ASIX USB Ethernet adapter for lab connectivity.

| Setting | Value |
| --- | --- |
| Interface alias | `Ethernet 2` |
| Adapter | ASIX USB Ethernet |
| Management IP | `10.100.100.10/24` |
| Default gateway | None |
| Network profile | Public |
| VMware bridge | VMnet5 |

The lab adapter operates separately from the Windows host's primary network connection.

### Physical network adapter remediation

During SSH troubleshooting, I identified a packet-size limitation along the shared VLAN-tagged network path.

I changed the ASIX USB Ethernet adapter's JumboPacket setting from Disabled to 4KB using Windows PowerShell:

```powershell
Set-NetAdapterAdvancedProperty -Name "Ethernet 2" -DisplayName "JumboPacket" -DisplayValue "4KB"
```

Verification:

```powershell
Get-NetAdapterAdvancedProperty -Name "Ethernet 2" -DisplayName "JumboPacket"
```

| Setting | Before | After |
| --- | --- | --- |
| JumboPacket | Disabled | 4KB |
| Windows IP MTU | 1500 | Unchanged |
| Linux interface MTU | 1500 | 1500 |
| VMware bridge | VMnet5 | Unchanged |

This resolved the observed packet-size limitation without requiring MTU changes on the virtual machines or physical networking equipment.

Successful transmission of 1500-byte IPv4 packets was subsequently verified again after the lab cold start.

### Windows Firewall configuration

During management connectivity testing, Windows could ping the Juniper switch, but the switch could not ping Windows.

The existing inbound ICMP echo-request rules were disabled, and the ASIX adapter was assigned to the Public network profile.

I created a narrowly scoped inbound firewall rule rather than disabling Windows Firewall or broadly permitting ICMP traffic.

```powershell
New-NetFirewallRule -DisplayName "LAB - Allow ICMP from Juniper" -Direction Inbound -Protocol ICMPv4 -IcmpType 8 -Action Allow -InterfaceAlias "Ethernet 2" -LocalAddress 10.100.100.10 -RemoteAddress 10.100.100.2 -Profile Public
```

| Setting | Value |
| --- | --- |
| Rule name | `LAB - Allow ICMP from Juniper` |
| Enabled | Yes |
| Direction | Inbound |
| Protocol | ICMPv4 |
| ICMP type | 8 — Echo Request |
| Action | Allow |
| Interface | `Ethernet 2` |
| Local address | `10.100.100.10` |
| Remote address | `10.100.100.2` |
| Profile | Public |
| Policy store | PersistentStore |
| Edge traversal | Block |

This restored bidirectional management connectivity while preserving the existing Windows Firewall protections and Public network profile.

## Configuration validation

On **November 9, 2026**, Kali successfully pinged Ubuntu across VLANs 110 and 120 with 0% packet loss.

I repeated the test on **November 18, 2026**, with another four successful replies and 0% packet loss. The Palo Alto ICMP rule had 265 cumulative hits when checked that day.

On **December 17, 2026**, I completed additional configuration and cold-start validation.

| Configuration or service | Result |
| --- | --- |
| Juniper VLAN configuration | Verified |
| Juniper trunk and access-port configuration | Verified |
| Juniper management interface | Operational |
| Juniper time-zone configuration | Committed |
| Juniper rescue configuration | Saved and verified |
| Palo Alto physical trunk | Operational |
| Application-specific ICMP rule | Verified |
| Application-specific SSH rule | Committed and verified |
| Windows scoped inbound ICMP rule | Verified |
| Bidirectional management connectivity | Passed |
| Persistent Kali VLAN and static route | Passed |
| Persistent Ubuntu VLAN and static route | Passed |
| 1500-byte IPv4 packet transmission | Passed |
| Default SSH key exchange | Passed |
| SSH authentication and interactive session | Passed |
| Firewall traffic log correlation | Passed |
| Full lab cold-start connectivity validation | Passed |

The final SSH session was correlated between the Ubuntu endpoint and Palo Alto traffic logs using matching connection addresses and source port `48198`. The firewall recorded an allowed SSH session with a normal `tcp-fin` termination.

## Evidence captured

### Network configuration and initial connectivity

- [Juniper VLAN and trunk configuration](juniper-vlans-trunk-configuration.png)
- [Palo Alto VLAN interfaces](paloalto-vlan-interfaces.png)
- [ICMP security rule](paloalto-icmp-security-rule.png)
- [Firewall rule usage](paloalto-security-rule-usage.png)
- [Successful Kali-to-Ubuntu ping](kali-to-ubuntu-inter-vlan-ping.png)

### SSH and physical adapter configuration

- [SSH policy commit and traffic validation](11-palo-alto-ssh-commit-and-traffic-validation.png)
- [ASIX JumboPacket configuration change](12-asix-jumbo-packet-remediation.png)
- [MTU testing before and after remediation](13-mtu-before-and-after-remediation.png)
- [Successful SSH session after remediation](14-native-ssh-post-remediation-success.png)

### Cold-start configuration validation

- [Juniper management connectivity restored](15-juniper-management-connectivity-restored.png)
- [Juniper rescue configuration saved](16-juniper-rescue-configuration-saved.png)
- [Juniper system clock correction](17-juniper-system-clock-correction.png)
- [Kali persistent VLAN validation](18-kali-persistent-vlan-cold-start-validation.png)
- [Ubuntu persistent VLAN validation](19-ubuntu-persistent-vlan-cold-start-validation.png)
- [Inter-VLAN MTU cold-start validation](20-inter-vlan-mtu-cold-start-validation.png)
- [SSH session endpoint validation](21-ssh-session-endpoint-validation.png)
- [Palo Alto SSH cold-start log validation](22-palo-alto-ssh-cold-start-log-validation.png)

## Current configuration status

**Operational — Full lab cold-start connectivity validation completed on December 17, 2026.**

The tested network configuration supports segmented VLAN communication, application-specific firewall policies, persistent Linux networking, bidirectional management connectivity, full-size IPv4 packet transmission, and authenticated SSH sessions.

The earlier SSH and packet-size issues were resolved. Certain Juniper startup log messages and previously observed reverse-direction packet drops remain documented without a confirmed cause.

Future configuration improvements may include NTP synchronization, external configuration backups, and additional security policy testing.

[Back to the project overview](README.md) · [View the network diagram](NETWORK_TOPOLOGY.md) · [Testing and troubleshooting](TESTING_AND_TROUBLESHOOTING.md)
