
# Switch and Firewall Configuration Notes

Here's how I set up the Juniper switch, Palo Alto firewall, and VMware networking for this project. These are the settings I recorded and tested, **not a complete backup of either device's configuration**.

## Keeping the networks separate

I divided the network into three VLANs so I could manage the equipment separately and control traffic between client and server machines.

| VLAN | Name | Network | Gateway |
| --- | --- | --- | --- |
| 100 | `LAB-MGMT` | `10.100.100.0/24` | `10.100.100.1` |
| 110 | `LAB-CLIENTS` | `10.100.110.0/24` | `10.100.110.1` |
| 120 | `LAB-SERVERS` | `10.100.120.0/24` | `10.100.120.1` |

The **Juniper EX2300-48P** handles the VLANs. Its `ge-0/0/0` trunk connects to `ethernet1/2` on the **Palo Alto PA-820** and carries all three VLANs. The firewall uses tagged subinterfaces (`ethernet1/2.100`, `.110`, and `.120`) as their gateways.

For testing, I used these VMware virtual machines:

- **Kali Linux:** `10.100.110.20` on VLAN 110
- **Ubuntu Server:** `10.100.120.20` on VLAN 120

## Juniper switch configuration

I verified these Juniper switch ports without changing their configurations during the December 17 troubleshooting session:

| Port | Mode | VLANs / use |
| --- | --- | --- |
| `ge-0/0/0` | Trunk | VLANs 100, 110, 120 — Palo Alto connection |
| `ge-0/0/1` | Trunk | VLANs 100, 110, 120 — native VLAN 100 |
| `ge-0/0/2` | Access | VLAN 110 — clients |
| `ge-0/0/3` | Access | VLAN 120 — servers |

The `ge-0/0/1` trunk connects to the Windows host through an ASIX USB Ethernet adapter, allowing VMware to carry tagged traffic from both virtual machines.

## The firewall rules I tested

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

I rebooted both VMs and confirmed that their VLAN interfaces and routes remained active.

## Physical network adapter configuration

During SSH troubleshooting, I identified a packet-size limitation along the shared VLAN-tagged network path.

I changed the ASIX USB Ethernet adapter's JumboPacket setting from Disabled to 4KB using Windows PowerShell:

```powershell
Set-NetAdapterAdvancedProperty -Name "Ethernet 2" `
    -DisplayName "JumboPacket" -DisplayValue "4KB"
```

| Setting | Before | After |
| --- | --- | --- |
| JumboPacket | Disabled | 4KB |
| Windows IP MTU | 1500 | Unchanged |
| Linux interface MTU | 1500 | 1500 |
| VMware bridge | VMnet5 | Unchanged |

This resolved the observed packet-size limitation without requiring MTU changes on the virtual machines or physical networking equipment.

## What I confirmed

On **November 9, 2026**, Kali successfully pinged Ubuntu across VLANs 110 and 120 with **0% packet loss**. I repeated the test on **November 18, 2026**, with another 4 of 4 replies and 0% loss. The Palo Alto ICMP rule had **265 cumulative hits** when I checked it on November 18.

On **December 17, 2026**, I confirmed:

- Persistent Linux VLAN interfaces and routes after rebooting both VMs.
- Successful commit of the application-based SSH security rule.
- Successful transmission of 1500-byte IPv4 packets after the adapter configuration change.
- Successful SSH authentication and an interactive remote session using the default key exchange algorithm.
- SSH traffic passing through the intended Palo Alto security rule.

The earlier SSH and packet-size issues were resolved. The cause of the previously observed reverse-direction packet drops remains unconfirmed.

Full lab cold-start validation is pending while I investigate a Juniper startup issue.

## Evidence already added

- [Juniper VLAN and trunk configuration](juniper-vlans-trunk-configuration.png)
- [Palo Alto VLAN interfaces](paloalto-vlan-interfaces.png)
- [ICMP security rule](paloalto-icmp-security-rule.png)
- [Firewall rule usage](paloalto-security-rule-usage.png)
- [Successful Kali-to-Ubuntu ping](kali-to-ubuntu-inter-vlan-ping.png)
- [SSH policy commit and traffic validation](11-palo-alto-ssh-commit-and-traffic-validation.png)
- [ASIX JumboPacket configuration change](12-asix-jumbo-packet-remediation.png)
- [MTU testing before and after remediation](13-mtu-before-and-after-remediation.png)
- [Successful SSH session after remediation](14-native-ssh-post-remediation-success.png)

I'll continue adding configuration details as I expand the network and investigate the remaining issues.

[Back to the project overview](README.md) · [View the network diagram](NETWORK_TOPOLOGY.md) · [Testing and troubleshooting](TESTING_AND_TROUBLESHOOTING.md)
