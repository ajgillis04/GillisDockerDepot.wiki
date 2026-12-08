# Network Layout

How the home network is put together. This page describes device types and roles only. Addresses, names, passwords and firmware details are deliberately left out.

## Home

```
Internet
   │
ISP router (fibre) ── routes to the internet; its own DHCP is off
   │ 10 Gb
Core switch: NETGEAR M4300-24X (24 × 10GBASE-T, managed)
   ├── server1 NAS (10 Gb)
   ├── server2 AI desktop, server8 workstation, other PCs
   ├── Mesh Wi-Fi: eero Pro 6 units in bridge mode (wired backhaul)
   ├── Camera NVR + cameras (incl. the doorbell)
   ├── server3 Raspberry Pi
   └── Switched rack PDU (CyberPower)
```

| Piece | Role |
|---|---|
| ISP router | Internet gateway only. |
| Core switch | One flat network, 10 Gb between the NAS and the internet uplink. Monitored by Home Assistant over SNMPv3 (temperature, fans, power supply, port changes). |
| Mesh Wi-Fi | eero units in bridge mode: Wi-Fi only, no routing. |
| DNS and DHCP | Pi-hole on server1 hands out addresses and blocks ads. Pi-hole on server3 is the second DNS server. |
| Cameras | An NVR records the cameras. [[Frigate NVR Setup Guide]] on server1 reads the streams for detection and alerts. |
| Power | A CyberPower UPS protects the NAS and reports to Home Assistant. A switched PDU in the rack reports load and voltage over SNMP. |
| Remote access | [[Cloudflared Tunnel Setup]] with [[Cloudflare Access: Zero Trust]] for web apps; [[WireGuard Setup Guide]] on server2 for full access. |

## Cottage

| Piece | Role |
|---|---|
| ISP router | Internet; also the guest Wi-Fi. |
| server5 cottage PC | Pi-hole DHCP/DNS for the main network, its own VPN, and a link to the home VPN. See [[Server 5 Cottage PC]]. |
| Older router | A Wi-Fi access point for a separate work network. |
| Camera DVR | Records the cottage cameras; reachable through the cottage's tunnel. |

## Monitoring

Home Assistant watches the containers, the switch, the PDU, the UPS and the remote sites. Only "something is down" alerts go to a phone; everything else goes to Home Assistant's notification list.

[Back to Home](Home)
