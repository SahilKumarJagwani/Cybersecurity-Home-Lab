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
| 04      | [Ubuntu Server and Wazuh Deployment](docs/04-ubuntu-wazuh-deployment/README.md)             | Completed |
| 05      | [Windows 11 VM Deployment](docs/05-windows-11-vm-deployment/README.md)                      | Completed |
| 06      | SOC Monitoring and Event Analysis                                                           | Pending   |

Additional chapters will be added as the home lab develops.

## Project Status

## Project Status

**Current stage:** Proxmox VE 9.3 is installed and configured. Ubuntu Server 24.04.5 LTS is deployed in a virtual machine, and Wazuh 4.14.11 has been installed. A Windows 11 virtual machine has also been deployed and integrated with Wazuh using the Wazuh Agent and Sysmon.

**Next:** Continue developing the SOC monitoring environment by generating and analyzing Windows security events and exploring Wazuh detection capabilities.

More updates will be added as the lab develops.
