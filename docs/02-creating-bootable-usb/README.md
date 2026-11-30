# 02 - Creating a Bootable Proxmox USB

## Overview

Before installing Proxmox VE on the Dell OptiPlex 3070, I needed to create a bootable USB installer.

For this, I downloaded the Proxmox VE ISO image and used Rufus to write it to a 32 GB SanDisk USB drive.

This USB drive would later be used to boot the Dell OptiPlex and install Proxmox VE directly onto its internal NVMe SSD.

## Download Proxmox VE ISO

Official download page: https://www.proxmox.com/en/downloads

![Proxmox ISO Download](../../assets/images/usb-preparation/01-proxmox-iso-download.png)

*Proxmox VE 9.3 ISO download page.*

## Download Rufus

Open-source utility for creating bootable USB drives from ISO images.

- File: `rufus-4.16p.exe`
- Type: Portable
- Platform: Windows x64

Official website: https://rufus.ie/

![Rufus Download](../../assets/images/usb-preparation/02-rufus-download.png)

*Rufus download page showing the available versions.*

## Configure Rufus

Launched Rufus and selected the downloaded Proxmox VE ISO image. The USB drive was selected as the target device, and the Proxmox ISO was selected under Boot selection. Rufus was configured to write the installation image to the USB drive.

<table>
  <tr>
    <td align="center" valign="top" width="33%">
      <img src="../../assets/images/usb-preparation/04-rufus-initial-configuration.jpeg" width="100%" alt="Rufus initial configuration">
      <br>
      <sub>01. USB drive detected</sub>
    </td>
    <td align="center" valign="top" width="33%">
      <img src="../../assets/images/usb-preparation/05-rufus-writing-process.jpeg" width="100%" alt="Rufus writing process">
      <br>
      <sub>02. Writing Proxmox ISO</sub>
    </td>
    <td align="center" valign="top" width="33%">
      <img src="../../assets/images/usb-preparation/06-rufus-completed.jpeg" width="100%" alt="Rufus completed">
      <br>
      <sub>03. USB creation completed</sub>
    </td>
  </tr>
</table>

Select DD Image Mode, DD mode writes the image to the USB drive as a raw image rather than treating the ISO as a collection of files.

Start the process of writing the Proxmox ISO to the USB drive. Rufus began preparing the USB drive and writing the installation image.

## USB Partitions

After creating the bootable USB, I noticed that Windows File Explorer displayed two separate USB drive letters. This happens because the Proxmox installation image creates its own partition layout. Windows may not be able to read all the partitions because some use Linux-compatible filesystems.

![USB Partitions](../../assets/images/usb-preparation/08-usb-partitions.png)

*Windows File Explorer displaying the partitions created on the USB drive.*

## Next Step

With the bootable USB prepared, the next step is to connect it to the Dell OptiPlex, access the one time boot menu, and begin the Proxmox VE installation.

**Next Chapter:** [03 - Proxmox VE Installation](../03-proxmox-installation/README.md)
