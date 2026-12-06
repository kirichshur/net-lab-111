# Subnet Addressing Plan

## 1. Project Overview

**Project:** Recon Toolkit

**Environment:** Fictional educational network

**Address space:** 10.10.0.0/23

## 2. Network Segments
| Segment | Subnet | Broadcast | Usable Host Range |
|---|---|---|---|
| Office | 10.10.0.0/24 | 10.10.0.255 | 10.10.0.1 – 10.10.0.254 |
| Server | 10.10.1.0/27 | 10.10.1.31 | 10.10.1.1 – 10.10.1.30 |
| DMZ | 10.10.1.32/28 | 10.10.1.47 | 10.10.1.33 – 10.10.1.46 |
| Management | 10.10.1.48/28 | 10.10.1.63 | 10.10.1.49 – 10.10.1.62 |

## 3. Subnet Sizing

A 25% address reserve is included for each segment.

| Segment | Devices | Required with Reserve | Prefix | Available Hosts | Spare Hosts |
|---|---:|---:|---|---:|---:|
| Office | 120 | 150 | /24 | 254 | 104 |
| Server | 20 | 25 | /27 | 30 | 5 |
| DMZ | 10 | 13 | /28 | 14 | 1 |
| Management | 8 | 10 | /28 | 14 | 4 |

## 4. Address Space Utilization

Total address space: 512 addresses (/23).

Allocated:
- Office: 256 addresses
- Server: 32 addresses
- DMZ: 16 addresses
- Management: 16 addresses

Total allocated: 320 addresses.
Remaining unallocated: 192 addresses.
