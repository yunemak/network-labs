# Huawei eNSP – VLAN Configuration Lab

![Topology](./topology.png)

## Overview

This lab focuses on VLAN configuration and different VLAN assignment methods using Huawei devices in eNSP.

The main objective is to understand how VLANs separate network traffic and how switches handle traffic between different VLANs.

## Topics Covered

- VLAN Creation and Configuration
- Access, Trunk, and Hybrid Interfaces
- Interface-based VLAN Assignment
- MAC Address-based VLAN Assignment
- VLANIF Interfaces
- Layer 2 and Layer 3 Interface Configuration
- Network Connectivity Testing

## Lab Implementation

### 1. VLAN Configuration

Created VLANs 2, 3, and 10 on S1 and S2.

### 2. Access Interfaces

Configured access interfaces to assign devices to specific VLANs.

### 3. Trunk Interfaces

Configured trunk links between S1 and S2 to carry traffic from multiple VLANs.

Allowed VLANs:

- VLAN 2
- VLAN 3
- VLAN 10

### 4. Hybrid Interfaces

Configured hybrid interfaces on S2 to allow untagged traffic from VLAN 10.

### 5. MAC Address-based VLAN Assignment

Associated a specific MAC address with VLAN 10.

This allows a device to be assigned to a VLAN based on its MAC address rather than its physical switch port.

### 6. VLANIF Configuration

Configured VLANIF 3 interfaces on S3 and S4 to provide Layer 3 connectivity.

Used VLANIF as an alternative to physical Layer 3 interfaces when the switch does not support Layer 2 to Layer 3 interface mode switching.

## Verification

The following commands were used to verify the configuration:

| Command                       | Purpose                                 |
| ----------------------------- | --------------------------------------- |
| `display vlan`                | Display VLAN information                |
| `display mac-vlan vlan 10`    | Check MAC-based VLAN assignments        |
| `display mac-address verbose` | Inspect MAC address tables              |
| `display ip interface brief`  | Check IP addresses and interface status |
| `ping`                        | Test network connectivity               |

## Expected Results

- S3 and S4 should be able to communicate through VLANIF 3.
- R1 should not be able to communicate with any other devices.

## Environment

**App**: Huawei eNSP

### Devices

- AR2220 Routers
- S5700 Switches

## How to run lab

1. Download `lab` directory and open it with eNSP.
2. Start all devices.
3. Ping S3 to S4, R1 to any other decices etc. Check that the lab works as intended.
