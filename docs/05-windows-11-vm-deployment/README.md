# Chapter 05 — Windows 11 Endpoint Deployment and Wazuh Monitoring

## Overview

In this chapter, I deployed a Windows 11 virtual machine on Proxmox VE and integrated it with my existing Wazuh SIEM environment.

After installing Windows 11, I deployed the Wazuh Agent and verified that the endpoint successfully enrolled with the Wazuh Manager and appeared as an active agent.

I then installed Sysmon to collect detailed Windows system activity and verified that Sysmon events were being generated. I reviewed Windows telemetry in Wazuh and performed a safe test event to observe how security events appeared in the dashboard.

## 1. Windows 11 Virtual Machine

I created a Windows 11 virtual machine on my Proxmox VE host for use as a monitored endpoint in my home lab.

I downloaded the Windows 11 installation ISO from Microsoft's official website to use for the virtual machine installation.

<p align="center">
<img src="../../assets/images/windows-11-deployment/01-windows-11-download.png" width="55%">
</p>

### Configuring the Virtual Machine

<table style="width:100%; border-collapse:collapse;">
<tr>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/windows-11-deployment/03-windows-vm-configuration.png" width="100%" alt="VM general configuration">
</td>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/windows-11-deployment/04-windows-vm-general-configuration.png" width="100%" alt="VM general configuration">
</td>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/windows-11-deployment/05-windows-vm-OS-configuration.png" width="100%" alt="VM operating system configuration">
</td>

</tr>
<tr>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/windows-11-deployment/06-windows-vm-system-configuration.png" width="100%" alt="VM system configuration">
</td>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/windows-11-deployment/07-windows-vm-disk-configuration.png" width="100%" alt="VM disk configuration">
</td>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/windows-11-deployment/08-windows-vm-CPU-configuration.png" width="100%" alt="VM CPU configuration">
</td>

</tr>
<tr>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/windows-11-deployment/09-windows-vm-memory-configuration.png" width="100%" alt="VM memory configuration">
</td>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/windows-11-deployment/10-windows-vm-network-configuration.png" width="100%" alt="VM network configuration">
</td>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/windows-11-deployment/13-windows-vm.png" width="100%" alt="Windows virtual machine">
</td>

</tr>
<tr>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/windows-11-deployment/14-windows-vm-hardware.png" width="100%" alt="Windows VM hardware">
</td>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/windows-11-deployment/15-windows-vm-productkey.png" width="100%" alt="Windows product key setup">
</td>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/windows-11-deployment/16-windows-vm-Red-Hat-VirtIO.png" width="100%" alt="Red Hat VirtIO SCSI controller">
</td>

</tr>
<tr>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/windows-11-deployment/17-windows-vm-Disk0.png" width="100%" alt="Windows VM disk">
</td>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/windows-11-deployment/18-windows-vm-install-netowrk-driver.png" width="100%" alt="Windows network driver installation">
</td>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/windows-11-deployment/19-windows-vm-Microsoft bypass.png" width="100%" alt="Windows installation bypass configuration">
</td>
</tr>
</table>

The virtual machine was configured with the following resources:

| Component        | Configuration      |
| ---------------- | ------------------ |
| VM ID            | 101                |
| VM Name          | Windows-Lab        |
| Operating System | Windows 11 Pro     |
| CPU              | QEMU Virtual CPU   |
| Memory           | 6 GB RAM           |
| Storage          | 80 GB virtual disk |

After completing the Windows installation, I checked the system information to confirm that the operating system was running correctly inside the virtual machine.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="../../assets/images/windows-11-deployment/20-windows-vm-loaded.png" width="100%"><br><br>
    </td>
    <td align="center" width="50%">
      <img src="../../assets/images/windows-11-deployment/21-windows-vm-System Information.png" width="100%"><br><br>
    </td>
  </tr>
</table>

## 2. Deploying the Wazuh Agent

With Windows 11 running, I opened the Wazuh Dashboard from the Windows VM and navigated to the agent deployment section.

I selected the Windows MSI package and configured the agent to communicate with my Wazuh Manager.

The agent was assigned the name `Windows-Lab` and placed in the default agent group.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="../../assets/images/windows-11-deployment/22-wazuh-agent-deployment.png" width="100%"><br><br>
    </td>
    <td align="center" width="50%">
      <img src="../../assets/images/windows-11-deployment/23-wazuh-agent-deployment.png" width="100%"><br><br>
    </td>
</tr>
</table>

I downloaded the Wazuh Agent MSI package using PowerShell and verified that the downloaded installer was present.

I then installed the agent using the Windows Installer command and configured it to communicate with the Wazuh Manager.

After installation, I checked the Wazuh service status using PowerShell.

The service was initially stopped, so I started it manually and verified that it was running.

<table style="width:100%; border-collapse:collapse;">
<tr>
<td width="50%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/windows-11-deployment/24-wazuh-agent-deployment.png" width="100%" alt="Wazuh Agent installation">
</td>
<td width="50%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/windows-11-deployment/25-wazuh-agent-deployment.png" width="100%" alt="Wazuh Agent service verification">
</td>
</tr>
</table>

After starting the Wazuh Agent service, I returned to the Wazuh Dashboard and checked the agent status.

The Windows endpoint appeared in the agent summary with an active connection.

I also checked the agent listing to verify that the Windows endpoint was enrolled and reporting its operating system and agent version.

<table>
<tr>
<td width="50%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/windows-11-deployment/26-wazuh-agent-dashboard.png" width="100%" alt="VM general configuration">
</td>
<td width="50%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/windows-11-deployment/27-wazuh-agent-dashboard.png" width="100%" alt="VM operating system configuration">
</td>
</tr>
</table>

## 3. Installing Sysmon

To collect more detailed Windows system activity, I installed Sysmon from the Microsoft Sysinternals website.

I downloaded the Sysmon package, extracted the files, and installed Sysmon using an elevated PowerShell session.

<p align="center">
<img src="../../assets/images/windows-11-deployment/28-sysmon-installation.png" width="55%">
</p>

<p align="center">
<img src="../../assets/images/windows-11-deployment/29-sysmon-installation.png" width="55%">
</p>

The installation completed successfully, and the Sysmon service and driver started.

After installation, I checked the Sysmon service status using PowerShell.

I then queried the `Microsoft-Windows-Sysmon/Operational` event log to verify that Sysmon was generating system activity events.

The service was running, and the event log contained Sysmon entries.

<p align="center">
<img src="../../assets/images/windows-11-deployment/30-sysmon-installation.png" width="55%">
</p>

After configuring the Wazuh Agent and Sysmon, I opened the Wazuh Threat Hunting dashboard to review the collected telemetry. The dashboard displayed Windows-related events and security information from the monitored environment. This confirmed that I could begin reviewing Windows endpoint activity through the Wazuh interface.

<p align="center">
<img src="../../assets/images/windows-11-deployment/31-windows-telemetry-in-wazuh.png" width="55%">
</p>

## 4. Generating a Safe Test Event

To test the monitoring workflow, I attempted to launch a command under another local Windows account using the `runas` utility.

The attempt failed because the supplied credentials were incorrect.

I then reviewed the Wazuh dashboard using a short time range and observed an authentication failure event.

This provided an initial demonstration of how a Windows authentication-related event could appear in the SIEM.

<table style="width:100%; border-collapse:collapse;">
<tr>
<td width="50%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/windows-11-deployment/32-safe-test-event.png" width="100%" alt="Wazuh Agent installation">
</td>
<td width="50%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/windows-11-deployment/33-safe-test-event.png" width="100%" alt="Wazuh Agent service verification">
</td>
</tr>
</table>

## Deployment Result

The Windows endpoint was deployed and integrated into my home lab monitoring environment. Wazuh Agent installed and running. Sysmon installed and running

## Next Step

The next stage of the project will focus on generating and analyzing additional Windows security events, exploring Wazuh detection capabilities, and building a more complete SOC monitoring workflow.

**Next Chapter:** [06 - Linux Endpoint Deployment and Wazuh Integration](../06-linux-endpoint-deployment/README.md)
