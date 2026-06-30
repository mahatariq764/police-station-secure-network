# Police Station Secure Network

A secure enterprise network design for a multi-department police station, built using Cisco Packet Tracer as a Computer Networking course project.

## Overview

This project simulates a segmented, secure network infrastructure for a police station with multiple departments, focusing on traffic isolation, automated IP assignment, and proper routing between segments.

## Key Concepts Implemented

- **VLAN Segmentation** — separate VLANs configured for different departments to isolate broadcast domains and improve security
- **Inter-VLAN Routing** — routing configured to allow controlled communication between VLANs/departments
- **DHCP** — automated IP address assignment across the network, removing the need for manual host configuration
- **DNS** — domain name resolution configured within the network
- **Subnetting** — IP address space divided and allocated efficiently across departments/VLANs

## File

- `CN-Project.pkt` — the complete Packet Tracer project file, including device topology, VLAN configuration, routing, and DHCP/DNS setup

## How to Open

1. Download and install [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) (free with a Cisco Networking Academy account).
2. Open `CN-Project.pkt` directly in Packet Tracer to view the full topology and device configurations.

## Tech Stack

- Cisco Packet Tracer
- Networking concepts: VLANs, DHCP, DNS, Subnetting, Inter-VLAN Routing
