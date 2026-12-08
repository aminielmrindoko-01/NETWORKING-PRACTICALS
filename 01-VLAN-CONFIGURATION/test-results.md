
# VLAN Connectivity Test Results

## Objective
To test communication between computers
assigned to different VLANs.

## Test Environment

- Cisco Packet Tracer
- Cisco Catalyst 2960 Switch
- Three PCs
- VLAN 10: Administration
- VLAN 20: ICT
- VLAN 30: Students

## IP Addressing

| Device | IP Address | VLAN |
|---|---|---|
| PC0 | 192.168.10.2 | 10 |
| PC1 | 192.168.20.2 | 20 |
| PC2 | 192.168.30.2 | 30 |

## Connectivity Tests

| Source | Destination | Expected Result |
|---|---|---|
| PC0 | PC1 | Failed |
| PC0 | PC2 | Failed |
| PC1 | PC2 | Failed |

## Technical Explanation

The PCs belong to different VLANs.

A Layer 2 switch separates VLANs into
different broadcast domains.

Communication between different VLANs
requires inter-VLAN routing through a
router or Layer 3 switch.

## Conclusion

The connectivity tests demonstrate that
VLANs provide logical network separation.

Inter-VLAN routing is required to enable
communication between these networks.