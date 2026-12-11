# Chapter 06 — Linux Endpoint Deployment and Wazuh Integration

## 1. Creating a Linux Endpoint VM

After deploying the Windows endpoint and integrating it with Wazuh, I moved on to adding a Linux endpoint to the lab.

I created a new Ubuntu Linux virtual machine in Proxmox VE with the name `Ubuntu-LinuxLab` and VM ID `102`.

The goal was to enroll this Linux endpoint in my existing Wazuh server and expand the lab to monitor both Windows and Linux systems.

<table style="width:100%; border-collapse:collapse;">
<tr>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/linux-endpoint-deployment/01-linux-vm-general-configuration.png" width="100%" alt="Linux VM general configuration">
</td>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/linux-endpoint-deployment/02-linux-vm-os-configuration.png" width="100%" alt="Linux VM operating system configuration">
</td>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/linux-endpoint-deployment/03-linux-vm-system-configuration.png" width="100%" alt="Linux VM system configuration">
</td>
</tr>
<tr>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/linux-endpoint-deployment/04-linux-vm-disk-configuration.png" width="100%" alt="Linux VM disk configuration">
</td>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/linux-endpoint-deployment/05-linux-vm-cpu-configuration.png" width="100%" alt="Linux VM CPU configuration">
</td>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/linux-endpoint-deployment/06-linux-vm-memory-configuration.png" width="100%" alt="Linux VM memory configuration">
</td>
</tr>
<tr>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/linux-endpoint-deployment/07-linux-vm-network-configuration.png" width="100%" alt="Linux VM network configuration">
</td>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/linux-endpoint-deployment/08-linux-vm-confirmation.png" width="100%" alt="Linux VM configuration confirmation">
</td>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/linux-endpoint-deployment/09-ubuntu-server-installer-boot-menu.png" width="100%" alt="Ubuntu Server installer boot menu">
</td>
</tr>
<tr>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/linux-endpoint-deployment/10-ubuntu-server-installation-start.png" width="100%" alt="Ubuntu Server installation start">
</td>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/linux-endpoint-deployment/11-ubuntu-server-installation-options.png" width="100%" alt="Ubuntu Server installation options">
</td>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/linux-endpoint-deployment/12-ubuntu-server-installation-network-setup.png" width="100%" alt="Ubuntu Server network setup">
</td>
</tr>
<tr>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/linux-endpoint-deployment/13-ubuntu-server-installation-mirror-configuration-setup.png" width="100%" alt="Ubuntu Server mirror configuration">
</td>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/linux-endpoint-deployment/14-linux-Guided-storage-configuration.png" width="100%" alt="Linux guided storage configuration">
</td>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/linux-endpoint-deployment/15-linux-storage-configuration.png" width="100%" alt="Linux storage configuration">
</td>
</tr>
<tr>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/linux-endpoint-deployment/16-linux-profile-configuration.png" width="100%" alt="Linux user profile configuration">
</td>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/linux-endpoint-deployment/17-linux-ssh-configuration.png" width="100%" alt="Linux SSH configuration">
</td>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/linux-endpoint-deployment/18-linux-endpoint-screen.png" width="100%" alt="Linux endpoint screen">
</td>
</tr>
</table>

## 2. Installing and Starting the Wazuh Agent

I added the official Wazuh repository to Ubuntu, installed the Wazuh Agent package, and configured it to connect to my existing Wazuh Manager.

### Install Required Packages

```bash
sudo apt update && sudo apt install -y gnupg apt-transport-https curl
```

<p align="center">
  <img src="../../assets/images/linux-endpoint-deployment/19-linux-wazuh-agent-prerequisite-packages.png"
       width="75%"
</p>

### Import the Wazuh repository signing key

```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import
```

```bash
sudo chmod 644 /usr/share/keyrings/wazuh.gpg
```

<p align="center">
  <img src="../../assets/images/linux-endpoint-deployment/20-linux-wazuh-agent-repository-key.png"
       width="75%"
</p>

### Add the Wazuh repository

```bash
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" | sudo tee /etc/apt/sources.list.d/wazuh.list
```

<p align="center">
  <img src="../../assets/images/linux-endpoint-deployment/21-linux-wazuh-agent-repository-setup.png"
       width="75%"
</p>

### Install the Wazuh Agent

```bash
sudo WAZUH_MANAGER="ip_address" apt install wazuh-agent
```

<p align="center">
  <img src="../../assets/images/linux-endpoint-deployment/22-linux-wazuh-agent-installation.png"
       width="75%"
</p>

After installation, I enabled and started the Wazuh Agent service.

### Enable and start the Wazuh Agent

```bash
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
sudo systemctl status wazuh-agent
```

<p align="center">
  <img src="../../assets/images/linux-endpoint-deployment/23-linux-wazuh-agent-service-setup.png"
       width="75%"
</p>

<p align="center">
  <img src="../../assets/images/linux-endpoint-deployment/24-linux-wazuh-agent-service-verification.png"
       width="75%"
</p>

## 3. Verifying Linux Endpoint Enrollment

I checked the Wazuh Dashboard to confirm that the Linux endpoint was connected and reporting.

At this stage, the SOC lab was monitoring two endpoint types:

- Windows 11 with Sysmon and Wazuh Agent
- Ubuntu Linux with Wazuh Agent

<p align="center">
  <img src="../../assets/images/linux-endpoint-deployment/25-linux-wazuh-dashboard-agent-status (2).png"
       width="75%"
</p>

## 4. Linux Event Monitoring and Controlled Failed-Login Test

To test Linux event monitoring, I created a temporary test account and generated a controlled failed-login event.

### Create a Test User

```bash
sudo adduser soc-test
```

### Generate a Failed Login Event

```bash
su -wronguser
```

<table style="width:100%; border-collapse:collapse;">
<tr>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/linux-endpoint-deployment/26-linux-create-test-user.png" width="100%" alt="Linux VM general configuration">
</td>
<td width="33%" align="center" style="border:1px solid #888;">
<img src="../../assets/images/linux-endpoint-deployment/27-linux-controlled-failed-login.png" width="100%" alt="Linux VM operating system configuration">
</td>
</table>

I then reviewed the event in the Wazuh Dashboard.

The observed event was:

- **Agent:** `ubuntu-linuxlab`
- **Event:** PAM — User login failed
- **Rule ID:** `5503`
- **Severity Level:** `5`

<p align="center">
  <img src="../../assets/images/linux-endpoint-deployment/28-wazuh-linux-failed-login-event.png"
       width="75%"
</p>

This confirmed that the Linux endpoint was sending authentication-related telemetry to Wazuh and that the failed-login event was visible for investigation.

## Deployment Result

The Linux endpoint was added to the existing Wazuh monitoring environment. The lab now includes Windows and Linux endpoints, allowing me to compare their security events and continue practicing SOC monitoring and investigation.
