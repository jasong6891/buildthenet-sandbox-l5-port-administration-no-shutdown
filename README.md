# Sandbox lesson 5: Port Administration & No Shutdown

_Level: Beginner — BuildTheNet 3D Sandbox_

**Status: Verified.** Completed on 2026-12-05; every requirement was machine-checked against the network built in BuildTheNet and passed.

Snapshot taken 2026-12-05. Built in a simulation — no physical or production equipment was involved.

## Scenario

Cisco ports can be administratively shut down. Learn to check port status in the 3D panel and bring interfaces UP with "no shutdown".

## Objective

Deploy 1 Switch and 2 PCs. Ensure all connected ports are in "no shutdown" (UP) state and establish a successful ping.

## Checks

| # | Check | Status | Checked by |
|---|---|---|---|
| 1 | Deploy 1 Switch and 2 PCs. Ensure all connected ports are in "no shutdown" (UP) state and establish a successful ping. | Passed | Sandbox check |

## Result

The lesson's check passed on this snapshot:

> All active links are operational.

## What I did

Built from an empty canvas: 3 devices and 2 cables.

- Juniper-EX-1 (SWITCH): [running-config](configs/Juniper-EX-1.txt)
- PC-1 (PC): 192.168.1.40 255.255.255.0, gateway 192.168.1.1
- PC-2 (PC): 192.168.1.30 255.255.255.0, gateway 192.168.1.1

- Cabled Juniper-EX-1 ge-0/0/0 to PC-1 Eth0
- Cabled Juniper-EX-1 ge-0/0/1 to PC-2 Eth0

## Topology

![Topology diagram](topology.svg)

## Addressing

| Device | Interface | Address | Mask | Mode | Gateway |
|---|---|---|---|---|---|
| Juniper-EX-1 | ge-0/0/0 | 192.168.1.10 | 155.255.255.0 | VLAN 1 |  |
| Juniper-EX-1 | ge-0/0/1 | 192.168.1.20/24 | 255.255.255.0 | VLAN 1 |  |
| PC-1 | Eth0 | 192.168.1.40/24 | 255.255.255.0 | VLAN 1 | 192.168.1.1 |
| PC-2 | Eth0 | 192.168.1.30/24 | 255.255.255.0 | VLAN 1 | 192.168.1.1 |

## Device configurations

Running-configs as `show running-config` prints them in the BuildTheNet sandbox. Passwords, secrets, keys and SNMP communities are replaced with `<removed>`.

- [Juniper-EX-1](configs/Juniper-EX-1.txt)

---

Built on [BuildTheNet](https://www.buildthenet.io/sandbox)
