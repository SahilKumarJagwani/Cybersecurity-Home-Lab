# 03 - Proxmox VE Installation and Initial Configuration

## Overview

After preparing the bootable USB drive, the next step was installing Proxmox Virtual Environment (VE) on the Dell OptiPlex 3070.

Proxmox VE is the hypervisor that will host the virtual machines used in this cybersecurity home lab.

This chapter documents the installation process, initial configuration, first access to the Proxmox web interface, repository configuration, system updates, and kernel verification.

## 1. Booting from the USB Drive

I connected the bootable SanDisk USB drive and restarted the system.

Opened the Dell One-Time Boot Menu: Selected the USB boot option.

<p align="center">
  <img src="../../assets/images/proxmox-installation/01-dell-boot-menu.png"
       width="75%"
       alt="Dell One-Time Boot Menu">
</p>

_Dell One-Time Boot Menu showing the SanDisk USB drive selected under UEFI boot options._

## 2. Starting the Proxmox Installer

After booting from the USB drive, the Proxmox installer menu appeared.

I selected **Install Proxmox VE (Graphical)** to begin the installation.

<p align="center">
  <img src="../../assets/images/proxmox-installation/02-proxmox-installer-menu.png"
       width="75%"
       alt="Proxmox VE Installer Menu">
</p>

_Proxmox VE 9.3 installer menu._

## 3. Installation Configuration

<table>
  <tr>
    <td align="center" width="50%">
      <b>Installation Target Disk</b><br><br>
      <img src="../../assets/images/proxmox-installation/03-installation-target-disk.png" width="100%" alt="Installation Target Disk"><br><br>
      <i>Selected NVMe drive as the Proxmox installation target.</i>
    </td>
    <td align="center" width="50%">
      <b>Location and Time Zone</b><br><br>
      <img src="../../assets/images/proxmox-installation/04-location-timezone.png" width="100%" alt="Location and Time Zone"><br><br>
      <i>Configured country, time zone, and keyboard layout.</i>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <b>Administration Credentials</b><br><br>
      <img src="../../assets/images/proxmox-installation/05-administration-credentials.png" width="100%" alt="Administration Credentials"><br><br>
      <i>Administration password and email configuration screen.</i>
    </td>
    <td align="center" width="50%">
      <b>Management Network</b><br><br>
      <img src="../../assets/images/proxmox-installation/06-management-network.png" width="100%" alt="Management Network Configuration"><br><br>
      <i>Configured the Proxmox management network settings.</i>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <b>Installation Summary</b><br><br>
      <img src="../../assets/images/proxmox-installation/07-installation-summary.png" width="75%" alt="Installation Summary"><br><br>
      <i>Reviewed the installation settings before proceeding.</i>
    </td>
  </tr>
</table>

## 4. Installation and Reboot

Once the installation completed, the Dell OptiPlex restarted. I removed the USB installer so that the system would boot from the internal NVMe SSD.

<p align="center">
  <img src="../../assets/images/proxmox-installation/09-installation-successful.png"
       width="75%"
       alt="Proxmox VE Installation Successful">
</p>

_Proxmox VE installation completed successfully._

## 5. Accessing the Proxmox Web Interface

After the server restarted, I used my laptop to access the Proxmox management interface. I connected the laptop to the same network and opened the Proxmox web interface using the server's management address and port `8006`.

I logged in using the `root` account and the password configured during installation.

## 6. Initial Package Repository Configuration

After logging in, I opened the Shell under the `pve` node and ran:

```bash
apt-get update
```

The command returned a `401 Unauthorized` error from the Proxmox Enterprise repository.

This occurred because the Enterprise repository requires a valid subscription.

<table>
  <tr>
    <td align="center" width="50%">
      <b>Initial Update Error</b><br><br>
      <img src="../../assets/images/proxmox-installation/12-initial-update-error.png" width="100%" alt="Initial Update Error"><br><br>
      <i>Initial package database update failed.</i>
    </td>
    <td align="center" width="50%">
      <b>Proxmox Shell</b><br><br>
      <img src="../../assets/images/proxmox-installation/13-proxmox-shell.png" width="100%" alt="Proxmox Shell"><br><br>
      <i>Accessing the Proxmox shell to investigate the repository issue.</i>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <b>Enterprise Repository Error</b><br><br>
      <img src="../../assets/images/proxmox-installation/14-enterprise-repository-error.png" width="85%" alt="Enterprise Repository Error"><br><br>
      <i>APT output showing 401 Unauthorized errors from the Enterprise repositories.</i>
    </td>
  </tr>
</table>

### Disabling the Enterprise Repositories

I opened **pve → Updates → Repositories** and disabled the Enterprise repositories that required a subscription.

### Adding the No-Subscription Repository

<table>
  <tr>
    <td align="center" width="50%">
      <b>Add No-Subscription Repository</b><br><br>
      <img src="../../assets/images/proxmox-installation/15-add-no-subscription-repository.png" width="100%" alt="Add No-Subscription Repository"><br><br>
      <i>Adding the No-Subscription repository through the Proxmox web interface.</i>
    </td>
    <td align="center" width="50%">
      <b>No-Subscription Repository Enabled</b><br><br>
      <img src="../../assets/images/proxmox-installation/16-no-subscription-repository-enabled.png" width="100%" alt="No-Subscription Repository Enabled"><br><br>
      <i>No-Subscription repository successfully enabled.</i>
    </td>
  </tr>
</table>

### Updating and Upgrading Packages

After configuring the repositories, I refreshed the package database:

```bash
apt-get update
```

![Package Update Complete](../../assets/images/proxmox-installation/17-package-update-complete.png)

_Package update and kernel installation completed successfully._

## 7. Rebooting and Verifying the Kernel

After the package update, Proxmox indicated that a reboot was required to activate the updated kernel.

I entered:

```bash
reboot
```

After the server restarted, verify the installed kernel version.

<p align="center">
  <img src="../../assets/images/proxmox-installation/18-proxmox-kernel-verification.png"
       width="75%"
       alt="Proxmox Kernel Verification">
</p>

_Proxmox Summary showing the updated kernel version after reboot._

## Result

Proxmox VE was successfully installed and configured on the Dell OptiPlex 3070.

The initial setup was completed, the package repositories were configured, system packages were updated, and the server was rebooted.

The Dell OptiPlex was now ready to serve as the virtualization host for the cybersecurity home lab.

## Next Step

The next phase is to plan and configure the virtual machines and network environment required for the SOC lab.

**Next Chapter:** [04 - Ubuntu-Wazuh Deployment](../04-ubuntu-wazuh-deployment/README.md)
