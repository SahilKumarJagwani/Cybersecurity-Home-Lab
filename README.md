# Cybersecurity-Home-Lab

Building and documenting a practical cybersecurity home lab and SOC environment.

## Hardware

| Component | Specification |
|---|---|
| System | Dell OptiPlex 3070 |
| Processor | Intel Core i5-9500 |
| CPU cores | 6 cores / 6 threads |
| Memory | 32 GB RAM |
| Storage | 512 GB NVMe SSD |
| Hypervisor | Proxmox VE (planned) |

## Planned Lab Architecture

The Dell OptiPlex will act as the dedicated virtualization server. A separate personal laptop will be used to access and manage Proxmox through a web browser.

Planned virtual machines and services:

- Ubuntu Server — Wazuh SIEM
- Windows — monitored endpoint with Sysmon and Wazuh agent
- Linux — monitored endpoint with Wazuh agent
- Kali Linux — controlled security testing

The architecture will evolve as the project progresses.

## Project Status

**Current stage:** Preparing for Proxmox installation.

More updates will be added as the lab is built.
