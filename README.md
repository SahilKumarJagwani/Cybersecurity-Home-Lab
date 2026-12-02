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
| 04      | [Ubuntu Server and Wazuh Deployment](docs/04-ubuntu-wazuh/README.md)                        | Completed |
| 05      | Windows 11 VM Deployment                                                                    | Planned   |

Additional chapters will be added as the home lab develops.

## Project Status

**Current stage:** Proxmox VE 9.3 is installed and configured. Ubuntu Server 24.04.5 LTS is deployed in a virtual machine, and Wazuh 4.14.11 has been installed

**Next:** Deploying a Windows 11 virtual machine and preparing it for endpoint monitoring using Sysmon and the Wazuh Agent.

More updates will be added as the lab is built.
