# 04 - Ubuntu Server and Wazuh Deployment

## Overview

After completing the Proxmox VE installation, I moved on to deploying Ubuntu Server and Wazuh in a virtual machine.

I used Ubuntu Server 24.04.5 LTS and deployed Wazuh as an all-in-one installation, combining the Wazuh Manager, Indexer, and Dashboard on a single VM.

## 1. Preparing Ubuntu Server

I downloaded Ubuntu Server 24.04.5 LTS from the official Ubuntu
website for deployment as a virtual machine in Proxmox.

<p align="center">
  <img src="../../assets/images/ubuntu-wazuh/01-ubuntu-server-download.png"
       width="85%"
       alt="Ubuntu Server 24.04.5 LTS download page">
</p>

_Ubuntu Server 24.04.5 LTS download page._

## 2. Uploading the Ubuntu ISO

In the Proxmox web interface, I uploaded the Ubuntu Server ISO through:

**pve → local (pve) → ISO Images → Upload**

<p align="center">
  <img src="../../assets/images/ubuntu-wazuh/02-ubuntu-iso-upload.png"
       width="85%"
       alt="Uploading Ubuntu Server ISO to Proxmox">
</p>

_Uploading the Ubuntu Server ISO to Proxmox local storage._

## 3. Creating the Ubuntu Server VM

I created a new virtual machine in Proxmox with the following configuration:

| Setting          | Value                          |
| ---------------- | ------------------------------ |
| VM ID            | 100                            |
| VM Name          | Ubuntu-Wazuh                   |
| Operating System | Ubuntu Server 24.04.5 LTS      |
| CPU              | 4 cores                        |
| Memory           | 8 GB                           |
| Disk             | 80 GB                          |
| Network          | Proxmox Virtual Bridge (vmbr0) |

The `vmbr0` bridge connects the virtual machine to the server's network.

<table>
<tr>
<td width="33%" align="center">
<img src="../../assets/images/ubuntu-wazuh/03-vm-general-configuration.png" width="100%" alt="VM general configuration">
</td>
<td width="33%" align="center">
<img src="../../assets/images/ubuntu-wazuh/04-vm-os-configuration.png" width="100%" alt="VM operating system configuration">
</td>
<td width="33%" align="center">
<img src="../../assets/images/ubuntu-wazuh/05-vm-disk-configuration.png" width="100%" alt="VM disk configuration">
</td>
</tr>
<tr>
<td width="33%" align="center">
<img src="../../assets/images/ubuntu-wazuh/06-vm-cpu-configuration.png" width="100%" alt="VM CPU configuration">
</td>
<td width="33%" align="center">
<img src="../../assets/images/ubuntu-wazuh/07-vm-memory-configuration.png" width="100%" alt="VM memory configuration">
</td>
<td width="33%" align="center">
<img src="../../assets/images/ubuntu-wazuh/08-vm-network-configuration.png" width="100%" alt="VM network configuration">
</td>
</tr>
<tr>
<td width="33%" align="center">
<img src="../../assets/images/ubuntu-wazuh/09-vm-configuration-summary.png" width="100%" alt="VM configuration summary">
</td>
<td width="33%" align="center">
<img src="../../assets/images/ubuntu-wazuh/10-vm-created.png" width="100%" alt="Ubuntu Wazuh VM created">
</td>
<td width="33%" align="center"></td>
</tr>
</table>

_Ubuntu-Wazuh VM configuration and successful creation in Proxmox._

## 4. Installing Ubuntu Server

After creating the VM, I started it and selected the Ubuntu Server installer.

I proceeded through the installation configuration, including network, proxy, archive mirror, and storage settings.

I also configured the user profile and enabled **OpenSSH Server** during installation so I could remotely manage the Ubuntu VM from my laptop.

After the installation completed, I rebooted the VM and detached the installation ISO.

<table>
<tr>
<td width="33%">
<img src="../../assets/images/ubuntu-wazuh/11-ubuntu-server-selection.png" width="100%" alt="Ubuntu Server installation selection">
<p align="center">Ubuntu Server selection</p>
</td>
<td width="33%">
<img src="../../assets/images/ubuntu-wazuh/12-ubuntu-network-configuration.png" width="100%" alt="Ubuntu network configuration">
<p align="center">Network configuration</p>
</td>
<td width="33%">
<img src="../../assets/images/ubuntu-wazuh/15-ubuntu-storage-configuration.png" width="100%" alt="Ubuntu guided storage configuration">
<p align="center">Guided storage configuration</p>
</td>
</tr>
<tr>
<td width="33%">
<img src="../../assets/images/ubuntu-wazuh/16-ubuntu-storage-summary.png" width="100%" alt="Ubuntu storage configuration summary">
<p align="center">Storage layout summary</p>
</td>
<td width="33%">
<img src="../../assets/images/ubuntu-wazuh/17-ubuntu-profile-configuration.png" width="100%" alt="Ubuntu server profile configuration">
<p align="center">Profile configuration</p>
</td>
<td width="33%">
<img src="../../assets/images/ubuntu-wazuh/18-ubuntu-ssh-configuration.png" width="100%" alt="OpenSSH server configuration">
<p align="center">OpenSSH configuration</p>
</td>
</tr>
<tr>
<td width="33%">
<img src="../../assets/images/ubuntu-wazuh/19-ubuntu-installation-complete.png" width="100%" alt="Ubuntu Server installation complete">
<p align="center">Installation completed</p>
</td>
<td width="33%"></td>
<td width="33%"></td>
</tr>
</table>

## 5. Connecting Through SSH

After Ubuntu restarted, I connected to the VM from my laptop using SSH through PowerShell.

SSH allows me to manage the Ubuntu server remotely without relying on the Proxmox console.

<p align="center">
  <img src="../../assets/images/ubuntu-wazuh/20-ssh-connection.png"
       width="55%"
       alt="Successful SSH connection to Ubuntu Server from Windows PowerShell">
</p>

_Successful SSH connection to the Ubuntu-Wazuh virtual machine from Windows PowerShell._

## 6. Expanding the Ubuntu Root Filesystem

After connecting to the Ubuntu Server through SSH, I checked the available disk space using:

```bash
df -h /
```

The root filesystem initially showed approximately 39 GB of space. Since the virtual disk was configured with 80 GB during VM creation, I extended the root logical volume to use the remaining available space.

I used the following command:

```bash
sudo lvextend -l +100%FREE -r /dev/ubuntu-vg/ubuntu-lv
```

The `-r` option also resizes the filesystem along with the logical volume.

**Disk space before expansion:**

<p align="center">
  <img src="../../assets/images/ubuntu-wazuh/21-ubuntu-disk-space-before.png"
       width="85%"
       alt="Ubuntu root filesystem disk space before expansion">
</p>

_Root filesystem showing approximately 39 GB before expansion._

**Expanding the root filesystem:**

<p align="center">
  <img src="../../assets/images/ubuntu-wazuh/22-ubuntu-root-filesystem-expanded.png"
       width="85%"
       alt="Ubuntu root logical volume successfully extended">
</p>

After the operation completed, I ran `df -h /` again to verify the change.

The root filesystem now showed approximately 78 GB, with around 67 GB available.

This provided additional storage capacity for the Wazuh installation and subsequent lab activities.

## 7. Preparing and Installing Wazuh

For this lab, I chose an all-in-one Wazuh deployment.

The installation includes three main components:

- **Wazuh Manager** — analyzes security events and generates alerts.
- **Wazuh Indexer** — stores and indexes security data.
- **Wazuh Dashboard** — provides the web interface for monitoring and investigating alerts.

I downloaded the Wazuh installation assistant using:

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
```

I started the all-in-one installation using the following command:

```bash
sudo bash ./wazuh-install.sh -a
```

<p align="center">
  <img src="../../assets/images/ubuntu-wazuh/23-wazuh-installation-complete.png"
       width="55%"
       alt="Wazuh all-in-one installation completed successfully">
</p>

This installation deploys the Wazuh Manager, Indexer, and Dashboard on the same Ubuntu server.

After the installation, I proceeded to access the Wazuh Dashboard through a web browser.

## Deployment Result

Ubuntu Server 24.04.5 LTS was deployed as VM ID 100 (`Ubuntu-Wazuh`) on Proxmox VE.

The Wazuh all-in-one installation was performed on this virtual machine, providing the foundation for the upcoming Windows endpoint onboarding and SOC monitoring stages.

## Next Step

Deploying the Windows 11 virtual machine and preparing it for monitoring with Sysmon and the Wazuh Agent.

**Next Chapter:** [05 - Windows 11 VM Deployment](../05-windows-11-vm-deployment/README.md)
