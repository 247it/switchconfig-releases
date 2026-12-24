# Switch Config App

**Manage Aruba, HPE, Cisco, Dell, Ruckus, UniFi, Netgear, TP-Link, Zyxel and other switches from one Windows PC.**
Find devices, change VLANs, ports and users, back up configurations, spot problems. Local, no cloud account, no server.

[**Download for Windows**](https://github.com/247it/switchconfig-releases/releases/latest/download/SwitchConfigApp-Setup.exe) · [Website](https://switchconfig.app/en/) · [Pricing](https://switchconfig.app/en/pricing) · [Guides](https://switchconfig.app/en/guides/) · [Release notes](https://github.com/247it/switchconfig-releases/releases) · [Deutsch](#deutsch)

[![Dashboard of Switch Config App with switches, alerts and firmware status](https://switchconfig.app/assets/img/en/dashboard-full.webp)](https://switchconfig.app/en/)

## What it does

- **Discovery:** scans IP ranges and recognises switches via REST, SNMP and SSH.
- **Ports and VLANs:** port view per switch with status, speed, PoE and VLAN membership; changes from the interface.
- **Trunks, MTU and jumbo frames:** create trunks, change their members and dissolve them on ArubaOS-Switch, AOS-CX, Dell, EdgeSwitch and Instant On 1930/1960; MTU per port on AOS-CX and Dell OS9/OS10, jumbo frames per VLAN on ArubaOS-Switch.
- **VLANs across many switches:** create a VLAN on several devices at once and check whether it is missing anywhere.
- **Find a device:** search by IP, MAC or name and get the switch, port and VLAN.
- **Topology:** network map from LLDP, including access points.
- **Documentation:** network documentation of all switches as HTML (PDF) or CSV, and one document per switch with system data, all ports with name or description, VLANs, PoE and LLDP neighbor.
- **Backups:** save configurations manually or on a schedule and compare any version with the running configuration, the previous backup or any other backup.
- **NTP and DNS servers:** set time and name servers on one switch or on several at once, with a preview of the commands per family (families with a command line; TP-Link NTP only).
- **Mass changes and command library:** apply the same change or command package to several switches.
- **Port templates:** a target state of access VLAN, tagged VLANs, description and PoE, applied to several ports with a preview.
- **Access lists and access control:** edit IPv4 access lists on most families with an SSH command line and on Instant On 1930/1960; RADIUS, 802.1X and MAC authentication per port on AOS-CX, ArubaOS-Switch, Dell, EdgeSwitch and Instant On (display only on some other families).
- **Spanning tree, storm control and loop protection:** per port on Instant On, Dell, EdgeSwitch and Cisco Small Business, as far as the family offers it.
- **Syslog receiver:** collects switch messages in the app or, optionally, as a Windows service without administrator rights.
- **Firmware update:** ArubaOS-Switch (SFTP) and AOS-CX (HTTPS) receive the image from the PC; Dell, EdgeSwitch, Cisco Business, Ruckus ICX, TP-Link, Instant On 1930/1960 and some Netgear M series fetch it via TFTP. Several switches are updated from the edge to the core.
- **Firmware overview and audit log:** which version runs where, and who changed what.
- **App password (optional):** prompt at start, lock after idle time, additional encryption of credentials and backups.

Access lists, access control and the firmware update of most families are implemented from the vendors' documentation; what has been verified on real devices is stated on the [website](https://switchconfig.app/en/) and on the page of each device family.

Write access exists only where the vendor interface allows it reliably. Everything else stays read-only or is marked with an asterisk (\*).

| Ports of a switch | Topology from LLDP |
|---|---|
| [![Port view of a switch with status, VLAN and PoE](https://switchconfig.app/assets/img/en/device-ports-full.webp)](https://switchconfig.app/en/#ports) | [![Network topology built from LLDP neighbours](https://switchconfig.app/assets/img/en/topology-full.webp)](https://switchconfig.app/en/#topologie) |
| **VLAN overview across switches** | **Configuration backup with diff** |
| [![VLAN overview across all switches](https://switchconfig.app/assets/img/en/vlan-overview-full.webp)](https://switchconfig.app/en/#vlans) | [![Two configuration versions compared line by line](https://switchconfig.app/assets/img/en/backup-diff-full.webp)](https://switchconfig.app/en/#backup) |

Screenshots show the app in demo mode with fictional data.

## Supported switches

| Family | Access | Read | Write |
|---|---|---|---|
| [Aruba AOS-CX](https://switchconfig.app/en/switches/aruba-aos-cx) | REST over HTTPS, SSH | full | full |
| [ArubaOS-Switch (ProCurve)](https://switchconfig.app/en/switches/arubaos-switch-procurve) | REST, SSH; legacy devices Telnet, otherwise SNMP | full | full |
| [Aruba Instant On 1930/1960](https://switchconfig.app/en/switches/aruba-instant-on) | SNMP, web interface | full | ports, PoE\*, VLANs, trunks, routes, access lists, access control\*, users; locally managed only |
| [HPE OfficeConnect](https://switchconfig.app/en/switches/hpe-officeconnect) | SNMP | full | read-only |
| [2400/2500 Series](https://switchconfig.app/en/switches/procurve-2400-2500) | SNMP, SSH (best effort) | full | limited |
| [Dell OS9, OS10 and N-Series](https://switchconfig.app/en/switches/dell-os9-os10-n-series) | SSH, Telnet | full | ports, VLANs, PoE (N-Series), trunks\*, routes, access lists\*, access control\*, spanning tree\*, users, switch management |
| [Cisco Small Business (SG250/SG350, CBS, 200E)](https://switchconfig.app/en/switches/cisco-small-business) | SNMP, SSH | full\* | ports, PoE, VLANs, users, switch management, routes with safety net\* |
| [Ruckus ICX (FastIron)](https://switchconfig.app/en/switches/ruckus-icx) | SNMP, SSH | full\* | ports, PoE, VLANs, users, switch management, routes\* |
| [Ubiquiti EdgeSwitch](https://switchconfig.app/en/switches/ubiquiti-edgeswitch) | SNMP, SSH | full | ports, PoE, VLANs, trunks\*, routes, access lists\*, access control\*, spanning tree\*, storm control, users, switch management |
| [Ubiquiti UniFi](https://switchconfig.app/en/switches/ubiquiti-unifi) | SNMP, SSH | full | ports, PoE, VLANs\*; a controller or reboot reverts them |
| [Netgear (M series, smart switches)](https://switchconfig.app/en/switches/netgear) | SNMP, SSH | full\* | ports, PoE, VLANs, users, switch management\*; models outside the manuals read-only |
| [TP-Link Omada / JetStream](https://switchconfig.app/en/switches/tp-link-omada-jetstream) | SNMP, SSH | full\* | ports, PoE, VLANs, users, switch management\* |
| [Linksys LGS](https://switchconfig.app/en/switches/linksys-lgs) | SNMP; LGS310C/328C/352C also SSH | full\* | on LGS310C/328C/352C: ports, PoE, VLANs, users\*; otherwise read-only |
| [LANCOM LCOS SX](https://switchconfig.app/en/switches/lancom-lcos-sx) | SNMP, SSH | full\* | port and VLANs\* |
| [D-Link DGS](https://switchconfig.app/en/switches/d-link-dgs) | SNMP | full\* | port and VLANs via SNMP with a write community\* |
| [Zyxel ZyNOS](https://switchconfig.app/en/switches/zyxel-zynos) | SNMP, SSH | full\* | ports, PoE, VLANs, users, switch management, routes\*; not yet verified on a device |

\* Implemented from the vendor's documentation or from device output of individual models; not verified on every model and firmware version.

Details per family: [switchconfig.app/en/switches/](https://switchconfig.app/en/switches/)

## Install

1. Download [SwitchConfigApp-Setup.exe](https://github.com/247it/switchconfig-releases/releases/latest/download/SwitchConfigApp-Setup.exe) and run it.
2. Start the app and scan your network, or add a switch by IP address.
3. Without a license key the app runs as the **Free edition**: up to 5 switches, all features, no time limit, no sign-up. A free 30-day trial with any number of switches can be started in the app.

Requirements: Windows 10 (version 1809 or later), Windows 11 or Windows Server 2016 or later, 64-bit.

## Editions

| Edition | Switches | Price |
|---|---|---|
| Free | up to 5 | free |
| Small | up to 25 | EUR 249 once |
| Business | up to 100 | EUR 599 once |
| Unlimited | unlimited | EUR 1,290 once |
| MSP (IT service providers) | per year | EUR 1,490 per year |

Details and ordering: [switchconfig.app/en/pricing](https://switchconfig.app/en/pricing)

## Guides

- [Managing a mixed-vendor switch network centrally: Aruba, Cisco, Dell, Ruckus and Ubiquiti in one tool](https://switchconfig.app/en/guides/manage-mixed-vendor-switch-network)
- [Find a client or access point: from the IP address to the switch port](https://switchconfig.app/en/guides/find-device-by-ip-or-mac-switch-port)
- [Check VLAN consistency: is a VLAN missing on a switch or uplink?](https://switchconfig.app/en/guides/check-vlan-consistency)
- [Detect uplink utilization and port errors before the network slows down](https://switchconfig.app/en/guides/uplink-utilization-and-port-errors)
- [PoE budget and PoE problems: when access points, cameras or phones get no power](https://switchconfig.app/en/guides/poe-budget-and-poe-problems)
- [All guides](https://switchconfig.app/en/guides/)

## Free tools

- [PoE calculator: work out a switch's PoE budget](https://switchconfig.app/en/tools/poe-calculator)
- [CLI translator: switch commands for Aruba, Cisco, Dell and Ruckus](https://switchconfig.app/en/tools/cli-translator)

## Comparisons

- [Alternative to Aruba Central: managing switches locally](https://switchconfig.app/en/compare/aruba-central-alternative)
- [Alternative to HPE Switch Multi-Edit (NetEdit)](https://switchconfig.app/en/compare/hpe-switch-multi-edit-alternative)
- [Alternative to ManageEngine NCM for small and mid-sized networks](https://switchconfig.app/en/compare/manageengine-ncm-alternative)
- [Alternative to Unimus: operating switches, not just backing them up](https://switchconfig.app/en/compare/unimus-alternative)
- [All comparisons](https://switchconfig.app/en/compare/)

## About this repository

This repository contains the installer and the release notes only; the source code is not public.
Questions and bug reports: [contact form](https://switchconfig.app/en/#kontakt). Security issues: [switchconfig.app/en/security](https://switchconfig.app/en/security).
License terms: [switchconfig.app/en/terms](https://switchconfig.app/en/terms)

---

## Deutsch

**Switches von Aruba, HPE, Cisco, Dell, Ruckus, UniFi, Netgear, TP-Link, Zyxel und anderen von einem Windows-PC aus verwalten.**
Geräte finden, VLANs, Ports und Benutzer ändern, Konfigurationen sichern, Probleme erkennen. Lokal, ohne Cloud-Konto, ohne Server.

[**Download für Windows**](https://github.com/247it/switchconfig-releases/releases/latest/download/SwitchConfigApp-Setup.exe) · [Website](https://switchconfig.app/) · [Preise](https://switchconfig.app/preise) · [Ratgeber](https://switchconfig.app/ratgeber/) · [Vergleiche](https://switchconfig.app/vergleich/) · [Neuerungen je Version](https://github.com/247it/switchconfig-releases/releases)

- **Voraussetzungen:** Windows 10 (ab Version 1809), Windows 11 oder Windows Server ab 2016, 64 Bit.
- **Ohne Lizenzschlüssel:** Free-Edition mit bis zu 5 Switches, vollem Funktionsumfang, ohne Zeitlimit und ohne Anmeldung. In der App lässt sich ein kostenloser 30-Tage-Test mit beliebig vielen Switches starten.
- **Editionen:** Small (bis 25 Switches, 249 € einmalig), Business (bis 100 Switches, 599 € einmalig), Unlimited (unbegrenzt, 1.290 € einmalig), MSP für IT-Dienstleister (1.490 € pro Jahr).
- **Unterstützte Switches:** 16 Gerätefamilien, siehe Tabelle oben und [switchconfig.app/switches/](https://switchconfig.app/switches/).
- **Schreibzugriff** gibt es nur dort, wo die Schnittstelle des Herstellers ihn verlässlich erlaubt. Alles andere bleibt lesend oder ist mit einem Sternchen (\*) markiert.

Dieses Repository enthält nur die Installationsdatei und die Versionshinweise; der Quelltext ist nicht öffentlich.
Kontakt: [Kontaktformular](https://switchconfig.app/#kontakt) · Lizenzbedingungen: [switchconfig.app/agb](https://switchconfig.app/agb)

© 247-IT · Dirk Rothkögel · [www.247-it.com](https://www.247-it.com)
