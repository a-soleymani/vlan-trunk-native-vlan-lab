# VLAN & Trunk Configuration Lab

A Cisco Packet Tracer lab demonstrating Layer 2 network segmentation using VLANs, trunk link configuration, and Native VLAN modification.

## Overview

This project focuses on Layer 2 switching concepts and VLAN management using Cisco networking devices in Packet Tracer.

## Technologies Used

- Cisco Packet Tracer
- Cisco IOS
- VLAN
- IEEE 802.1Q Trunking
- Native VLAN
- Layer 2 Switching

## Lab Objectives

- Create and configure multiple VLANs
- Assign switch ports to their respective VLANs
- Configure trunk links between switches
- Enable VLAN traffic transmission across trunk links
- Modify the Native VLAN configuration
- Verify VLAN and trunk configurations

## Key Configurations

- VLAN creation and management
- Access port configuration
- Inter-switch trunk configuration
- Native VLAN modification
- Layer 2 network segmentation

## Verification

The following Cisco IOS commands can be used to inspect the configuration:

```cisco
show vlan brief
show interfaces trunk
show interfaces switchport
show running-config
```

## Project File

`V-T.pkt` — Cisco Packet Tracer simulation containing the VLAN and trunk network configuration.

## How to Run

1. Download or clone this repository.
2. Open `V-T.pkt` in Cisco Packet Tracer.
3. Explore the VLAN and trunk configurations.
4. Verify the switch configurations using Cisco IOS commands.

## Purpose

This lab was created to practice fundamental Cisco switching concepts, including VLAN segmentation, trunking, and Native VLAN management.

---

**Tools:** Cisco Packet Tracer  
**Topics:** VLAN, Trunking, Native VLAN, Layer 2 Switching
