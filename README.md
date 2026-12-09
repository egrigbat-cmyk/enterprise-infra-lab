# Enterprise Network Infrastructure & Linux Security

## Overview

A hands-on infrastructure project covering network design, network segmentation, Linux administration, and system security.

The project consists of two separate implementations: a Cisco network simulation and Linux administration on Ubuntu.

Tools Used

* Cisco Packet Tracer
* Cisco 1941 Router and 2960 Switch
* Ubuntu 24.04 LTS
* OpenSSH
* UFW Firewall
* Git and GitHub

## Cisco Network Design

Designed a small-office network with three VLANs:

VLAN	Department	Subnet
10	Employees	192.168.10.0/24
20	IT	192.168.20.0/24
30	Guest	192.168.30.0/24

Implemented:

* VLAN segmentation and trunking.
* Router-on-a-stick inter-VLAN routing.
* DHCP configuration.
* Extended ACLs for Guest network isolation.

Testing: Verified inter-VLAN connectivity and confirmed that Guest traffic was blocked from Employee and IT networks.

## Linux Administration & SSH Hardening

Administered an Ubuntu 24.04 environment.

Implemented:

* Linux user and permission management.
* File ownership and access controls.
* OpenSSH server installation and configuration.
* Ed25519 SSH key authentication.
* Disabled root and password-based SSH login.
* UFW firewall configuration.

Testing: Verified SSH service status, public-key authentication, and firewall configuration.

## Skills Demonstrated

* Network engineering and troubleshooting.
* Cisco device configuration.
* VLANs, DHCP, routing and ACLs.
* Linux system administration.
* SSH security and authentication.
* Firewall configuration.

## Repository Contents

* cisco-network/ — Packet Tracer topology, configurations and screenshots.
* linux-server/ — SSH configuration examples and screenshots.

Note: The Cisco network was simulated in Packet Tracer. Linux administration was performed separately on a physical Ubuntu environment; the two were not physically interconnected.
