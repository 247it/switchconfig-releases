# Switch Config App

**Manage Aruba, HPE, Cisco, Dell, Ruckus, UniFi, Netgear, TP-Link, Zyxel and other switches from one Windows PC.**
Find devices, change VLANs, ports and users, back up configurations, spot problems. Local, no cloud account, no server.

[**Download for Windows**](https://github.com/247it/switchconfig-releases/releases/latest/download/SwitchConfigApp-Setup.exe) · [Website](https://switchconfig.app/en/) · [Pricing](https://switchconfig.app/en/pricing) · [Guides](https://switchconfig.app/en/guides/) · [Release notes](https://github.com/247it/switchconfig-releases/releases) · [Deutsch](#deutsch)

[![Dashboard of Switch Config App with switches, alerts and firmware status](https://switchconfig.app/assets/img/dashboard-full.webp)](https://switchconfig.app/en/)

## What it does

- **Discovery:** scans IP ranges and recognises switches via REST, SNMP and SSH.
- **Ports and VLANs:** port view per switch with status, speed, PoE and VLAN membership; changes from the interface.
- **VLANs across many switches:** create a VLAN on several devices at once and check whether it is missing anywhere.
- **Find a device:** search by IP, MAC or name and get the switch, port and VLAN.
- **Topology:** network map from LLDP, including access points.
- **Backups:** save configurations manually or on a schedule and compare every version with the previous one.
- **Mass changes and command library:** apply the same change or command package to several switches.
- **Firmware overview and audit log:** which version runs where, and who changed what.

Write access exists only where the vendor interface allows it reliably. Everything else stays read-only or is marked experimental.

| Ports of a switch | Topology from LLDP |
|---|---|
| [![Port view of a switch with status, VLAN and PoE](https://switchconfig.app/assets/img/device-ports-full.webp)](https://switchconfig.app/en/#ports) | [![Network topology built from LLDP neighbours](https://switchconfig.app/assets/img/topology-full.webp)](https://switchconfig.app/en/#topologie) |
| **VLAN overview across switches** | **Configuration backup with diff** |
| [![VLAN overview across all switches](https://switchconfig.app/assets/img/vlan-overview-full.webp)](https://switchconfig.app/en/#vlans) | [![Two configuration versions compared line by line](https://switchconfig.app/assets/img/backup-diff-full.webp)](https://switchconfig.app/en/#backup) |

Screenshots show the app in demo mode with fictional data.

## Supported switches

| Family | Access | Read | Write |
|---|---|---|---|
| Aruba AOS-CX | REST over HTTPS, SSH | full | full |
| ArubaOS-Switch (ProCurve) | REST, SSH; legacy devices Telnet, otherwise SNMP | full | full |
| Aruba Instant On 1930/1960 | SNMP, web interface | full | experimental: port and VLANs, locally managed only |
| HPE OfficeConnect | SNMP | full | read-only |
| 2400/2500 Series | SNMP, SSH (best effort) | full | limited |
| Dell OS9, OS10 and N-Series | SSH, Telnet | full | ports, VLANs, PoE (N-Series), routes, users, switch management |
| Cisco Small Business (SG250/SG350, CBS, 200E) | SNMP, SSH | full, experimental | experimental: ports, PoE, VLANs, users, switch management, routes |
| Ruckus ICX (FastIron) | SNMP, SSH | full, experimental | experimental: ports, PoE, VLANs, users, switch management, routes |
| Ubiquiti EdgeSwitch | SNMP, SSH | full | ports, PoE, VLANs, users, switch management, routes |
| Ubiquiti UniFi | SNMP, SSH | full | experimental: ports, PoE, VLANs; a controller or reboot reverts them |
| Netgear (M series, smart switches) | SNMP, SSH | full, experimental | experimental: ports, PoE, VLANs, users, switch management |
| TP-Link Omada / JetStream | SNMP, SSH | full, experimental | experimental: ports, PoE, VLANs, users, switch management |
| Linksys LGS | SNMP; LGS310C/328C/352C also SSH | full, experimental | experimental on LGS310C/328C/352C; otherwise read-only |
| LANCOM LCOS SX | SNMP, SSH | full, experimental | experimental: port and VLANs |
| D-Link DGS | SNMP | full, experimental | experimental: port and VLANs via SNMP with a write community |
| Zyxel ZyNOS | SNMP, SSH | full, experimental | experimental; not yet verified on a device |

Details per family: [switchconfig.app/en/#familien](https://switchconfig.app/en/#familien)

## Install

1. Download [SwitchConfigApp-Setup.exe](https://github.com/247it/switchconfig-releases/releases/latest/download/SwitchConfigApp-Setup.exe) and run it.
2. Start the app and scan your network, or add a switch by IP address.
3. Without a license key the app runs as the **Free edition**: up to 5 switches, all features, no time limit, no sign-up.

Requirements: Windows 10 (version 1809 or later) or Windows 11, 64-bit.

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

- [Managing Aruba switches without Central](https://switchconfig.app/en/guides/manage-aruba-switches-without-central)
- [Create a VLAN on multiple Aruba switches](https://switchconfig.app/en/guides/create-vlan-on-multiple-aruba-switches)
- [Find a MAC address: which switch port is a device on?](https://switchconfig.app/en/guides/find-mac-address-port-aruba-switch)
- [Back up and compare switch configurations](https://switchconfig.app/en/guides/back-up-and-compare-aruba-configuration)
- [Managing a mixed-vendor switch network](https://switchconfig.app/en/guides/manage-mixed-vendor-switch-network)
- [All guides](https://switchconfig.app/en/guides/)

## About this repository

This repository contains the installer and the release notes only; the source code is not public.
Questions and bug reports: [contact form](https://switchconfig.app/en/#kontakt). Security issues: [switchconfig.app/en/security](https://switchconfig.app/en/security).
License terms: [switchconfig.app/en/terms](https://switchconfig.app/en/terms)

---

## Deutsch

**Switches von Aruba, HPE, Cisco, Dell, Ruckus, UniFi, Netgear, TP-Link, Zyxel und anderen von einem Windows-PC aus verwalten.**
Geräte finden, VLANs, Ports und Benutzer ändern, Konfigurationen sichern, Probleme erkennen. Lokal, ohne Cloud-Konto, ohne Server.

[**Download für Windows**](https://github.com/247it/switchconfig-releases/releases/latest/download/SwitchConfigApp-Setup.exe) · [Website](https://switchconfig.app/) · [Preise](https://switchconfig.app/preise) · [Ratgeber](https://switchconfig.app/ratgeber/) · [Neuerungen je Version](https://github.com/247it/switchconfig-releases/releases)

- **Voraussetzungen:** Windows 10 (ab Version 1809) oder Windows 11, 64 Bit.
- **Ohne Lizenzschlüssel:** Free-Edition mit bis zu 5 Switches, vollem Funktionsumfang, ohne Zeitlimit und ohne Anmeldung.
- **Editionen:** Small (bis 25 Switches, 249 € einmalig), Business (bis 100, 599 €), Unlimited (1.290 €), MSP für IT-Dienstleister (1.490 € pro Jahr).
- **Unterstützte Switches:** 16 Gerätefamilien, siehe Tabelle oben und [switchconfig.app/#familien](https://switchconfig.app/#familien).
- **Schreibzugriff** gibt es nur dort, wo die Schnittstelle des Herstellers ihn verlässlich erlaubt. Alles andere bleibt lesend oder ist als experimentell markiert.

Dieses Repository enthält nur die Installationsdatei und die Versionshinweise; der Quelltext ist nicht öffentlich.
Kontakt: [Kontaktformular](https://switchconfig.app/#kontakt) · Lizenzbedingungen: [switchconfig.app/agb](https://switchconfig.app/agb)

© 247-IT · Dirk Rothkögel · [www.247-it.com](https://www.247-it.com)
