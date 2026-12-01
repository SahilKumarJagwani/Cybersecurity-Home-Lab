# Cybersecurity-Home-Lab

Building and documenting a practical cybersecurity home lab and SOC environment.

## Hardware

| Component  | Specification              |
| ---------- | -------------------------- |
| System     | Dell OptiPlex 3070         |
| Processor  | Intel Core i5-9500         |
| CPU cores  | 6 cores / 6 threads        |
| Memory     | 32 GB RAM                  |
| Storage    | 512 GB NVMe SSD            |
| Hypervisor | Proxmox VE 9.3 (installed) |

## Planned Lab Architecture

The Dell OptiPlex will act as the dedicated virtualization server. A separate laptop will be used to access and manage Proxmox through a web browser.

Planned virtual machines and services:

- Ubuntu Server — Wazuh SIEM
- Windows — monitored endpoint with Sysmon and Wazuh agent
- Linux — monitored endpoint with Wazuh agent
- Kali Linux — controlled security testing

The architecture will evolve as the project progresses.

## Project Documentation

| Chapter | Description                                                                                 | Status    |
| ------- | ------------------------------------------------------------------------------------------- | --------- |
| 02      | [Creating a Bootable Proxmox USB](docs/02-creating-bootable-usb/README.md)                  | Completed |
| 03      | [Proxmox VE Installation and Initial Configuration](docs/03-proxmox-installation/README.md) | Completed |
| 04      | Network Architecture                                                                        | Planned   |
| 05      | Wazuh Deployment                                                                            | Planned   |

Additional chapters will be added as the home lab develops.

## Project Status

**Current stage:** Proxmox VE 9.3 installation and initial configuration completed. The virtualization server is installed and accessible through its web interface.

**Next:** Building the SOC network - configuring virtual networking to safely isolate security testing virtual machines.

More updates will be added as the lab is built.
