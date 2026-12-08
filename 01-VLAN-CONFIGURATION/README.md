
# Practical 01: VLAN Configuration Using Cisco Packet Tracer

## Project Overview

This project demonstrates how to create and configure
Virtual Local Area Networks (VLANs) using a Cisco
Catalyst 2960 Layer 2 switch.

The objective is to separate three departments into
different logical networks.

## Objectives

- Understand VLAN technology.
- Create VLANs on a Cisco switch.
- Assign switch ports to VLANs.
- Configure end-device IP addresses.
- Test communication between different VLANs.
- Understand VLAN network isolation.

## Tools and Technologies

- Cisco Packet Tracer
- Cisco Catalyst 2960 Switch
- Ethernet networking
- IPv4 addressing
- Cisco IOS CLI

## Network Design

| Department | VLAN ID | Network |
|---|---:|---|
| Administration | 10 | 192.168.10.0/24 |
| ICT | 20 | 192.168.20.0/24 |
| Students | 30 | 192.168.30.0/24 |

## Port Assignments

| Switch Port | VLAN |
|---|---:|
| Fa0/1 | 10 |
| Fa0/2 | 20 |
| Fa0/3 | 30 |

## Testing

Cross-VLAN connectivity was tested using
the ping command.

The PCs in different VLANs could not
communicate directly through the Layer 2 switch.

This demonstrated logical network separation.

## Results

- Three VLANs successfully created.
- Switch ports successfully assigned.
- VLAN configuration verified.
- Cross-VLAN isolation demonstrated.

## Conclusion

The practical demonstrated how VLANs divide
a physical network into separate logical
broadcast domains.

Inter-VLAN routing is necessary for communication
between the different VLANs.

## Repository Contents

- vlan-lab.pkt
- commands.txt
- test-results.md
- screenshots/

## Author

Aminieli Benedict Mrindoko

Cybersecurity student