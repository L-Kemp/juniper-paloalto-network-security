# Connectivity Testing and Troubleshooting

Once the Juniper switch, Palo Alto firewall, and VMware virtual machines were connected, I tested whether traffic could move between the client and server VLANs. I also used unsuccessful tests to isolate connectivity problems, identify their causes, and validate corrective actions.

## The test setup

- **Kali Linux:** `10.100.110.20` on VLAN 110 (`LAB-CLIENTS`)
- **Ubuntu Server:** `10.100.120.20` on VLAN 120 (`LAB-SERVERS`)
- **Firewall:** Palo Alto PA-820
- **Switch:** Juniper EX2300-48P running Junos 24.4R1.9
- **Windows management interface:** `10.100.100.10` on VLAN 100
- **Juniper management interface:** `10.100.100.2`
- **ICMP rule:** `ALLOW-KALI-TO-UBUNTU-ICMP`
- **SSH rule:** `ALLOW-KALI-TO-UBUNTU-SSH`
- **Physical network adapter:** ASIX USB Ethernet adapter bridged to VMware through VMnet5

The objective was to allow specific types of traffic through the firewall, maintain network segmentation, and verify that the environment remained functional after a complete shutdown and restart.

## Initial connectivity testing

On **November 9, 2026**, I sent four ping requests from Kali to Ubuntu. All four received replies with **0% packet loss**.

I repeated the test on **November 18, 2026**, with another four successful replies and 0% packet loss. Before testing, I confirmed that both virtual machines could reach their respective Palo Alto VLAN gateways and that inter-VLAN traffic was routed through the firewall instead of VMware's NAT gateway.

The Palo Alto ICMP security rule showed **265 cumulative hits** when checked on November 18. This counter includes traffic beyond the individual four-packet tests.

On **December 17, 2026**, I configured persistent VLAN interfaces and static routes using NetworkManager on both VMs. After rebooting them, I confirmed that the configurations remained active and inter-VLAN connectivity was restored.

## Troubleshooting summary

| Issue | Observation | Status |
| --- | --- | --- |
| Inter-VLAN ICMP | Successful communication between Kali and Ubuntu | Verified |
| Intermittent packet loss | Occasional packet loss during earlier tests | Not reproduced during final validation |
| SSH connection timeout | Ubuntu listening on TCP port 22, but no dedicated SSH policy | Resolved |
| SSH key exchange | TCP connection established, but key exchange stalled | Resolved |
| VLAN packet-size limitation | IPv4 packets larger than 1496 bytes failed during testing | Resolved |
| VLAN configuration persistence | Temporary VLAN settings were lost after reboot | Resolved |
| Juniper-to-Windows ICMP | Windows received no successful inbound ping requests from Juniper | Resolved |
| Juniper system clock | Incorrect date, time, and missing time-zone configuration | Corrected |
| Juniper startup errors | Startup log entries related to PFE initialization and other services | Observed; exact cause unconfirmed |
| Reverse-direction packet capture | Four packets appeared at both receive and drop stages | Cause not confirmed |
| Full lab cold start | Management, VLAN, MTU, and SSH connectivity retested | Passed |

## Investigation methodology

I worked through the environment systematically rather than immediately changing multiple settings.

1. Checked the physical connections and VLAN configuration.
2. Reviewed Palo Alto security policies, addresses, zones, and rule activity.
3. Repeated connectivity tests to establish consistent results.
4. Verified that Ubuntu's SSH service was running.
5. Examined Palo Alto packet captures and traffic logs.
6. Verified VMware bridge configuration and Linux VLAN interfaces.
7. Investigated SSH key exchange and packet-size limitations.
8. Reviewed and adjusted the physical network adapter settings.
9. Performed device health checks and management connectivity testing.
10. Validated the environment following a complete cold start.

## SSH firewall policy

Ubuntu's SSH service was running and listening on TCP port 22, but the existing inter-VLAN security rule only allowed ping.

I created a separate Palo Alto security rule:

| Setting | Value |
| --- | --- |
| Rule name | `ALLOW-KALI-TO-UBUNTU-SSH` |
| Source zone | `LAB-CLIENTS` |
| Source address | `10.100.110.20` |
| Destination zone | `LAB-SERVERS` |
| Destination address | `10.100.120.20` |
| Application | `ssh` |
| Service | `application-default` |
| Action | Allow |
| Logging | Log at Session End |

After committing the rule, Kali established a TCP connection to Ubuntu, but the SSH session stalled during key exchange.

## SSH key exchange troubleshooting

I used verbose SSH output to identify where the connection was stopping:

```bash
ssh -v -o ConnectTimeout=15 lab-user@10.100.120.20
```

The TCP connection and SSH version exchange succeeded, but the session stalled while waiting for the key exchange reply.

I tested an alternative key exchange algorithm:

```bash
ssh -v -o KexAlgorithms=curve25519-sha256 \
    -o ConnectTimeout=15 lab-user@10.100.120.20
```

This allowed authentication and an interactive SSH session.

I verified the remote username, hostname, and connection addresses:

```bash
whoami
hostname
echo "$SSH_CONNECTION"
```

The Palo Alto traffic logs confirmed that SSH sessions were passing through the new security rule.

The alternative algorithm was useful for troubleshooting but was treated as a temporary workaround rather than a permanent solution.

## MTU and VLAN packet-size testing

I tested different ICMP payload sizes with the Don't Fragment flag enabled to determine whether packet size contributed to the SSH failure.

```bash
ping -c 4 -M do -s 1472 10.100.120.20
ping -c 4 -M do -s 1469 10.100.120.20
ping -c 4 -M do -s 1468 10.100.120.20
```

| ICMP payload | Total IPv4 packet size | Packet loss |
| --- | --- | --- |
| 1472 bytes | 1500 bytes | 100% |
| 1469 bytes | 1497 bytes | 100% |
| 1468 bytes | 1496 bytes | 0% |
| 1400 bytes | 1428 bytes | 0% |
| 1300 bytes | 1328 bytes | 0% |

The total IPv4 packet size includes 20 bytes for the IPv4 header and 8 bytes for the ICMP header.

I repeated the tests from both VMs to their respective Palo Alto gateways and observed the same limitation.

Both Linux VLAN interfaces were configured with an MTU of 1500 bytes. The four-byte difference suggested a frame-size limitation related to the additional overhead of 802.1Q VLAN tagging.

Because the problem also occurred when reaching the local VLAN gateways, I focused on the shared physical network path rather than inter-VLAN routing alone.

## Physical adapter remediation

I checked the ASIX USB Ethernet adapter settings from Windows PowerShell:

```powershell
Get-NetAdapterAdvancedProperty -Name "Ethernet 2"
Get-NetIPInterface -InterfaceAlias "Ethernet 2"
```

The adapter's JumboPacket setting was disabled, and its IP MTU was 1500 bytes.

I enabled the adapter's supported 4KB JumboPacket setting:

```powershell
Set-NetAdapterAdvancedProperty -Name "Ethernet 2" -DisplayName "JumboPacket" -DisplayValue "4KB"
```

I verified the change:

```powershell
Get-NetAdapterAdvancedProperty -Name "Ethernet 2" -DisplayName "JumboPacket"
```

No MTU changes were made to the Linux VMs, Juniper switch, or Palo Alto firewall.

## Post-remediation validation

After changing the adapter setting, I repeated the 1500-byte IPv4 packet tests from Kali:

```bash
ping -c 4 -M do -s 1472 10.100.110.1
ping -c 4 -M do -s 1472 10.100.120.20
```

Both tests returned **4 of 4 replies with 0% packet loss**.

I then repeated the SSH test without specifying an alternative key exchange algorithm:

```bash
ssh -v -o ConnectTimeout=15 lab-user@10.100.120.20
```

The default key exchange completed successfully, authentication succeeded, and an interactive SSH session was established.

**Verified result:** Changing the ASIX adapter's JumboPacket setting resolved the observed packet-size limitation and SSH key exchange failure.

The results are consistent with a frame-size limitation affecting VLAN-tagged traffic, although the exact internal behavior of the adapter driver was not independently verified.

## Cold-start recovery and device health checks

Following a complete lab shutdown, I restarted the physical network equipment and performed additional validation on December 17, 2026.

### Juniper switch health assessment

I used the serial console to access the Juniper EX2300-48P and performed operational health checks:

```text
show chassis alarms
show system alarms
show chassis environment
show system storage
show system core-dumps
show system uptime
show chassis fpc
show chassis fpc pic-status
show ethernet-switching table
```

| Component | Result |
| --- | --- |
| Chassis alarms | None active |
| System alarms | None active |
| Power supply | OK |
| CPU temperature | 33–34°C |
| Power supply temperature | 31°C |
| Cooling fans | Normal operating speed |
| System storage utilization | 42% |
| Core dumps | None found |
| FPC | Online |
| Physical interface cards | Online |

The system logs contained startup errors related to PFE initialization, dynamic PTP rules, and an L2TP-related process.

Although these entries warrant monitoring, the subsequent operational checks and connectivity tests succeeded. I did not establish a definitive cause for the startup messages or perform an unnecessary factory reset.

I also verified that the existing VLAN, trunk, access-port, and management interface configurations remained intact.

### Windows Firewall troubleshooting

The Windows management workstation could successfully ping the Juniper switch, but the switch could not ping the workstation.

| Direction | Initial result |
| --- | --- |
| Windows → Juniper | 10 of 10 replies |
| Juniper → Windows | 0 of 10 replies |

The Juniper ARP table contained the correct Windows management IP and associated MAC address, indicating that Layer 2 address resolution was working.

```text
show arp no-resolve | match 10.100.100.10
```

I checked the Windows network profile and inbound ICMP firewall rules:

```powershell
Get-NetConnectionProfile

Get-NetFirewallRule -Name "*ICMP4-ERQ*" |
    Format-Table Name, Enabled, Profile, Direction, Action -AutoSize
```

The ASIX adapter was assigned to the Public network profile, and the existing inbound ICMP echo-request rules were disabled.

Rather than disabling Windows Firewall or broadly allowing inbound ICMP traffic, I created a narrowly scoped rule:

```powershell
New-NetFirewallRule -DisplayName "LAB - Allow ICMP from Juniper" -Direction Inbound -Protocol ICMPv4 -IcmpType 8 -Action Allow -InterfaceAlias "Ethernet 2" -LocalAddress 10.100.100.10 -RemoteAddress 10.100.100.2 -Profile Public
```

This rule permits inbound IPv4 echo requests specifically from the Juniper management address through the designated lab adapter.

I repeated the test from Juniper:

```text
ping 10.100.100.10 count 10
```

**Result: 10 of 10 replies, 0% packet loss.**

Bidirectional management connectivity was restored without disabling the host firewall or changing the network profile.

### Juniper system clock correction

During the health assessment, I discovered that the switch was using an incorrect system date and had no configured time zone.

I configured the appropriate time zone:

```text
configure
set system time-zone America/Los_Angeles
commit
exit
```

I manually corrected the system date and time and verified the result:

```text
show system uptime
```

Accurate timestamps are important for troubleshooting, log correlation, and incident investigation.

The switch was still using its local clock. NTP synchronization remains a potential future improvement.

### Rescue configuration

I saved the active Juniper configuration as a rescue configuration:

```text
request system configuration rescue save
file list /config/rescue.conf.gz detail
```

After correcting the system clock, I saved the rescue configuration again.

The resulting file was verified:

```text
/config/rescue.conf.gz
```

The rescue configuration provides a locally stored recovery point for the switch's working configuration.

### Palo Alto startup validation

During startup, the Juniper-to-Palo Alto trunk initially showed an administrative state of up but an operational link state of down.

After the firewall completed initialization, I checked its physical interface and software services:

```text
show interface ethernet1/2
show system software status
```

The firewall reported:

- Link speed: 1000 Mbps
- Duplex: Full
- Link state: Up
- Receive errors: 0
- Software processes: Running

I then repeated the Windows management connectivity tests.

| Destination | Replies | Packet loss |
| --- | --- | --- |
| Palo Alto — `10.100.100.1` | 10/10 | 0% |
| Juniper — `10.100.100.2` | 10/10 | 0% |

The physical network and management connectivity were operational before proceeding with virtual machine testing.

## Persistent VLAN validation after cold start

After restarting Kali and Ubuntu, I verified their VLAN interfaces, static routes, and gateway connectivity.

### Kali Linux — VLAN 110

```bash
ip -br addr show eth2.110
ip route
ping -c 4 10.100.110.1
```

Verified configuration:

- VLAN interface: `eth2.110`
- IP address: `10.100.110.20/24`
- Server network route: `10.100.120.0/24` via `10.100.110.1`
- Gateway connectivity: 4 of 4 replies, 0% packet loss

### Ubuntu Server — VLAN 120

```bash
ip -br addr show ens38.120
ip route
ping -c 4 10.100.120.1
```

Verified configuration:

- VLAN interface: `ens38.120`
- IP address: `10.100.120.20/24`
- Client network route: `10.100.110.0/24` via `10.100.120.1`
- Gateway connectivity: 4 of 4 replies, 0% packet loss

Both virtual machines retained their NetworkManager VLAN configurations and static routes without requiring manual reconfiguration.

Their existing VMware NAT default routes also remained intact.

## Cold-start MTU and inter-VLAN validation

I repeated the standard ICMP and full-size IPv4 packet tests from Kali:

```bash
ping -c 10 10.100.120.20
ping -c 4 -M do -s 1472 10.100.110.1
ping -c 4 -M do -s 1472 10.100.120.20
```

| Test | Replies | Packet loss | Average RTT |
| --- | --- | --- | --- |
| Standard inter-VLAN ICMP | 10/10 | 0% | 1.180 ms |
| 1500-byte IPv4 packet to gateway | 4/4 | 0% | 1.059 ms |
| 1500-byte IPv4 packet across VLANs | 4/4 | 0% | 1.338 ms |

All tests passed following the lab cold start, confirming that the previously observed packet-size limitation did not recur.

## Cold-start SSH and firewall log correlation

I repeated the SSH connection using the default key exchange algorithm.

```bash
ssh -v -o ConnectTimeout=15 lab-user@10.100.120.20
```

The connection successfully negotiated:

```text
sntrup761x25519-sha512@openssh.com
```

The key exchange reply was received, password authentication succeeded, and an interactive Ubuntu session was established.

I verified the session from the remote endpoint:

```bash
whoami
hostname
echo "$SSH_CONNECTION"
```

Output:

```text
lab-user
lab-server
10.100.110.20 48198 10.100.120.20 22
```
*Usernames and hostnames have been anonymized for privacy. Lab addresses and test results remain unchanged.*

After closing the SSH session, I checked the Palo Alto traffic logs:

```text
show log traffic rule equal ALLOW-KALI-TO-UBUNTU-SSH
```

The firewall recorded the corresponding session:

| Field | Value |
| --- | --- |
| Application | `ssh` |
| Source zone | `LAB-CLIENTS` |
| Destination zone | `LAB-SERVERS` |
| Source IP | `10.100.110.20` |
| Source port | `48198` |
| Destination IP | `10.100.120.20` |
| Destination port | `22` |
| Action | Allow |
| Session end reason | `tcp-fin` |

Matching the source port and connection addresses between the Linux endpoint and firewall logs confirmed that the session traversed the intended security policy and terminated normally.

## Final validation results

| Validation | Result |
| --- | --- |
| Juniper hardware health checks | Passed |
| Juniper VLAN and trunk configuration persistence | Passed |
| Juniper rescue configuration | Saved and verified |
| Juniper system clock correction | Completed |
| Windows-to-Juniper management connectivity | Passed |
| Juniper-to-Windows management connectivity | Passed |
| Windows-to-Palo Alto management connectivity | Passed |
| Palo Alto physical trunk connectivity | Passed |
| Kali persistent VLAN configuration | Passed |
| Ubuntu persistent VLAN configuration | Passed |
| Inter-VLAN static route persistence | Passed |
| Standard inter-VLAN ICMP | Passed |
| 1500-byte IPv4 packet validation | Passed |
| Default SSH key exchange | Passed |
| SSH authentication | Passed |
| Interactive remote session | Passed |
| Firewall and endpoint log correlation | Passed |
| Full lab cold-start connectivity validation | Passed |

## Evidence captured

### Initial configuration and connectivity

- [Successful inter-VLAN ping](kali-to-ubuntu-inter-vlan-ping.png)
- [Juniper VLAN and trunk configuration](juniper-vlans-trunk-configuration.png)
- [Palo Alto VLAN interfaces](paloalto-vlan-interfaces.png)
- [ICMP security rule](paloalto-icmp-security-rule.png)
- [Firewall rule usage](paloalto-security-rule-usage.png)

### SSH and MTU troubleshooting

- [08 — Successful ICMP test and initial SSH failure](08-icmp-success-ssh-connection-failure.png)
- [09 — Inter-VLAN SSH session validation](09-inter-vlan-ssh-session-validation.png)
- [10 — Alternative SSH key exchange test](10-ssh-key-exchange-success.png)
- [11 — Palo Alto SSH policy commit and traffic validation](11-palo-alto-ssh-commit-and-traffic-validation.png)
- [12 — ASIX JumboPacket remediation](12-asix-jumbo-packet-remediation.png)
- [13 — MTU testing before and after remediation](13-mtu-before-and-after-remediation.png)
- [14 — Successful SSH session using default key exchange](14-native-ssh-post-remediation-success.png)

### Cold-start recovery and validation

- [15 — Juniper management connectivity restored](15-juniper-management-connectivity-restored.png)
- [16 — Juniper rescue configuration saved](16-juniper-rescue-configuration-saved.png)
- [17 — Juniper system clock correction](17-juniper-system-clock-correction.png)
- [18 — Kali persistent VLAN cold-start validation](18-kali-persistent-vlan-cold-start-validation.png)
- [19 — Ubuntu persistent VLAN cold-start validation](19-ubuntu-persistent-vlan-cold-start-validation.png)
- [20 — Inter-VLAN MTU cold-start validation](20-inter-vlan-mtu-cold-start-validation.png)
- [21 — SSH session endpoint validation](21-ssh-session-endpoint-validation.png)
- [22 — Palo Alto SSH cold-start log validation](22-palo-alto-ssh-cold-start-log-validation.png)

## Current status

**Operational — Cold-start connectivity validation completed on December 17, 2026.**

The environment successfully demonstrated persistent VLAN configurations, inter-VLAN routing, application-specific firewall policies, full-size IPv4 packet transmission, SSH connectivity, and endpoint-to-firewall log correlation following a complete shutdown and restart.

The Windows management connectivity issue was resolved using a narrowly scoped inbound firewall rule.

The Juniper rescue configuration was saved, and the system clock was corrected.

The earlier reverse-direction packet drops and certain Juniper startup log messages have not been independently explained. These observations remain documented rather than being presented as resolved issues.

Potential future improvements include NTP synchronization, continued monitoring of Juniper startup logs, and additional security policy testing.

[Back to the project overview](README.md) · [Configuration notes](CONFIGURATION_NOTES.md) · [Network diagram](NETWORK_TOPOLOGY.md)
