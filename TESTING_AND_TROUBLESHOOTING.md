
# Connectivity Testing and Troubleshooting

Once the Juniper switch, Palo Alto firewall, and VMware virtual machines were connected, I tested whether traffic could move between the client and server VLANs. I also used the tests that didn't work to narrow down where the problem might be.

## The test setup

- **Kali Linux:** `10.100.110.20` on VLAN 110 (`LAB-CLIENTS`)
- **Ubuntu Server:** `10.100.120.20` on VLAN 120 (`LAB-SERVERS`)
- **Firewall:** Palo Alto PA-820, connected to the Juniper EX2300-48P through a VLAN trunk
- **ICMP rule:** `ALLOW-KALI-TO-UBUNTU-ICMP`
- **SSH rule:** `ALLOW-KALI-TO-UBUNTU-SSH`
- **Physical network adapter:** ASIX USB Ethernet adapter bridged to VMware through VMnet5

The idea was to allow specific types of traffic through the firewall and confirm that two separate VLANs could communicate as intended.

## What worked

On **November 9, 2026**, I sent four ping requests from Kali to Ubuntu. All four received replies: **0% packet loss**.

I repeated the test on **November 18, 2026**, and again received **4 of 4 replies with 0% packet loss**. Before testing, I confirmed Kali and Ubuntu could each reach their respective Palo Alto VLAN gateways. I also checked the routes to make sure traffic between the two VLANs went through the firewall instead of VMware's NAT gateway.

The Palo Alto ICMP security rule showed **265 cumulative hits** when checked on November 18, with its last hit recorded that day. The counter includes traffic beyond the individual four-packet tests.

On **December 17, 2026**, I configured persistent VLAN interfaces and static routes using NetworkManager on both VMs. After rebooting them, I confirmed that the VLAN configurations remained active and that Kali could still reach Ubuntu with 0% packet loss.

## What needed troubleshooting

Not every connection worked consistently in later tests:

| Check | What I observed | Status |
| --- | --- | --- |
| Kali → Ubuntu ping, November 9 | 4 of 4 replies; 0% packet loss | Successful |
| Kali → Ubuntu ping, November 18 | 4 of 4 replies; 0% packet loss | Successful retest |
| Follow-up ping tests | Some runs returned 4 of 4 replies; another returned 3 of 4 | Intermittent loss observed |
| SSH from Kali to Ubuntu | Connection timed out despite Ubuntu listening on port 22 | Resolved |
| SSH key exchange | TCP connection established, but key exchange stalled | Resolved |
| VLAN packet-size testing | Packets larger than 1496 bytes failed | Resolved |
| Reverse-direction packet capture | Four packets appeared at both the receive and drop stages | Cause not confirmed |

A successful ping doesn't mean every service or traffic direction is working. The SSH connection required additional checks at both the firewall and network adapter levels.

## How I investigated

I worked through the setup instead of immediately changing firewall rules:

1. Checked the VLAN setup and switch-to-firewall connection.
2. Reviewed the Palo Alto security rules, addresses, zones, and policy hit activity.
3. Repeated ping tests to compare successful and unsuccessful results.
4. Checked that the SSH service was running on Ubuntu.
5. Used Palo Alto packet-capture diagnostics to examine the traffic.
6. Verified VMware's bridge configuration and the Linux VLAN interfaces.
7. Tested SSH key exchange behavior and packet-size limitations.
8. Reviewed the physical network adapter settings.

## SSH firewall policy

Ubuntu's SSH service was running and listening on TCP port 22, but the existing inter-VLAN firewall rule only allowed ping.

I created a separate Palo Alto security rule with the following settings:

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
ssh -v -o ConnectTimeout=15 eryops@10.100.120.20
```

The TCP connection and SSH version exchange succeeded, but the session stalled while waiting for the key exchange reply.

I tested an alternative key exchange algorithm:

```bash
ssh -v -o KexAlgorithms=curve25519-sha256 \
    -o ConnectTimeout=15 eryops@10.100.120.20
```

This allowed authentication and an interactive SSH session. I verified the remote username, hostname, and connection addresses using:

```bash
whoami
hostname
echo "$SSH_CONNECTION"
```

The Palo Alto traffic logs also confirmed that the SSH sessions were passing through the new security rule.

The alternative algorithm was useful for troubleshooting, but it was a temporary workaround rather than a permanent solution.

## MTU and VLAN packet-size testing

I tested different ICMP payload sizes with the Don't Fragment flag enabled to see whether packet size was contributing to the SSH failure.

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
Set-NetAdapterAdvancedProperty -Name "Ethernet 2" `
    -DisplayName "JumboPacket" -DisplayValue "4KB"
```

I then verified the change:

```powershell
Get-NetAdapterAdvancedProperty -Name "Ethernet 2" `
    -DisplayName "JumboPacket"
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
ssh -v -o ConnectTimeout=15 eryops@10.100.120.20
```

The default key exchange completed successfully, authentication succeeded, and I was able to establish an interactive SSH session.

| Validation | Result |
| --- | --- |
| 1500-byte IPv4 packet to firewall gateway | Passed |
| 1500-byte IPv4 packet across VLANs | Passed |
| Default SSH key exchange | Passed |
| SSH authentication | Passed |
| Interactive remote session | Passed |
| Palo Alto SSH traffic log validation | Passed |
| Full lab cold-start validation | Pending |

**Verified result:** Changing the ASIX adapter's JumboPacket setting resolved the observed packet-size limitation and SSH key exchange failure.

The results are consistent with a frame-size limitation affecting VLAN-tagged traffic, although the exact internal behavior of the adapter driver was not independently verified.

## Evidence captured

### Initial configuration and connectivity

- [Successful inter-VLAN ping](kali-to-ubuntu-inter-vlan-ping.png)
- [Juniper VLAN and trunk configuration](juniper-vlans-trunk-configuration.png)
- [Palo Alto VLAN interfaces](paloalto-vlan-interfaces.png)
- [ICMP security rule](paloalto-icmp-security-rule.png)
- [Firewall rule usage](paloalto-security-rule-usage.png)

### SSH and MTU troubleshooting

- [Successful ICMP test and initial SSH failure](08-icmp-success-ssh-connection-failure.png)
- [Inter-VLAN SSH session validation](09-inter-vlan-ssh-session-validation.png)
- [Alternative SSH key exchange test](10-ssh-key-exchange-success.png)
- [Palo Alto SSH policy commit and traffic validation](11-palo-alto-ssh-commit-and-traffic-validation.png)
- [ASIX JumboPacket remediation](12-asix-jumbo-packet-remediation.png)
- [MTU testing before and after remediation](13-mtu-before-and-after-remediation.png)
- [Successful SSH session using default key exchange](14-native-ssh-post-remediation-success.png)

## Current status

The SSH connectivity and packet-size issues were resolved and validated on December 17, 2026.

The earlier reverse-direction packet drops have not been independently explained. Full cold-start validation also remains pending due to a Juniper startup issue encountered after shutting down the lab.

[Back to the project overview](README.md) · [Configuration notes](CONFIGURATION_NOTES.md) · [Network diagram](NETWORK_TOPOLOGY.md)
