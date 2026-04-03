# Splunk-SIEM-Deployment-Sysmon-Log-Analysis-Lab

## Objective

  This lab aims to learn how to use and set up SIEM systems in relation to Splunk Enterprise and Universal Forwarder. In this particular lab, we have the opportunity to work with the actual events collected from Windows Event Logs and Sysmon tools. Using log analysis skills during the lab, we are able to detect various actions performed by users, including but not limited to the creation of processes, connection to networks, and attempted access to accounts. The final step in this lab is the detection of suspicious behaviors and reconnaissance activities.

### Skills Learned

This project has provided hands-on experience with the following security solutions/skills:

- Splunk Enterprise installation, configuration, and SIEM deployment
- Ingestion and analysis of Windows Event Logs and Sysmon data within Splunk
- Writing and executing Splunk Processing Language (SPL) queries for log analysis
- Log filtering, aggregation, and correlation using SPL commands (stats, sort, head)
- Identification of suspicious activity through log patterns and event correlation
- Basic dashboard creation and data visualization within Splunk

### Tools Used

- Splunk Enterprise
- Splunk Universal Forwarder
- VirtualBox
- VirtualBox VMs (Windows 10, Kali Linux)
- Sysmon
- Windows Event Viewer
- Command-Line tools (cmd, PowerShell, whoami, ipconfig, Test-NetConnection)

## Current lab environment Architecture/Setup

Below is a screenshot of my current lab Architecture (IM1). To quickly summarize, I have three VM's within VirtualBox, a Windows VM, and two Linux VM's, kali Linux and Ubuntu. They are all routed to my pfSense firewall, which has a LAN and WAN interface, in which the WAN interface is used to route my VM's to the internet.

<img width="1136" height="724" alt="image" src="https://github.com/user-attachments/assets/8b862c81-2a79-413b-9bb4-0544b932ba62" />

IM1: Current lab architecture

## Steps/Procedure

### Part 0: Pre-lab Checklist/Setup

Before Starting This Splunk lab/Project, I had to ensure that my lab environment was set up correctly to ensure that everything would operate smoothly. There were a few things I had to set up and check.

1. **WINDOWS VM INSTALLED WITH SYSMON.** I already had my Windows VM functional, and I recently downloaded Sysmon for another project, so that was good to go. (IM2)
2. **VERIFYING SYSMON LOGS ARE IN EVENT VIEWER.** To verify that my Sysmon logs were reporting and working, I went to Event Viewer and went under the sysmon folder and then operational. Inside their were active Sysmon logs, confirming that Sysmon was functioning (IM3).
3. **WINDOWS VM HAS INTERNET ACCESS.** To be able to log into splunk later in this project, I needed to have Internet access so that I could actually use my browser. I already had internet access (my VM's are routed through my pfSense firewall) and to confirm, I hovered over the computer icon in the system tray to verify (IM4).
4. **ABLE TO PERFORM ADMINISTRATIVE TASKS IN WINDOWS.** I would need admin access throughout this project, so to confirm, I attempted to access the command prompt as an administrator and it worked, confirming that I had internet access (IM5).

<img width="755" height="500" alt="Screenshot 2026-03-30 160253" src="https://github.com/user-attachments/assets/4e195102-9ecb-49db-b841-93eca82ebe89" />

IM2: Confirming Sysmon is Installed on Windows VM

<img width="835" height="575" alt="Screenshot 2026-03-30 160544" src="https://github.com/user-attachments/assets/7eca3aac-228a-475a-ab31-5aa4347928ed" />

IM3: Confirming Sysmon Logs Exist and are running in Event Viewer

<img width="154" height="77" alt="Screenshot 2026-03-30 160715" src="https://github.com/user-attachments/assets/c1e61384-5c4e-4b0d-88b7-ad6402e2625d" />

IM4: Confirming Windows VM has Internet Access

<img width="400" height="95" alt="Screenshot 2026-03-30 160813" src="https://github.com/user-attachments/assets/6b2f094d-d5be-4f64-b6b6-e80e11d81c21" />

IM5: Verifying I can perform Administrative Tasks in Windows

### Part 1: Installing Splunk

  The first step in this project was installing Splunk, specifically Splunk Enterprise. Splunk is a SIEM platform that ingests, indexes, and analyzes machine-generated data from any kind of source (Sysmon and Windows Logs for this case). These were the steps to install Splunk. 

1. **DOWNLOAD SPLUNK ENTERPRISE.** The first step was to download the Splunk Installer. I went to the website https://www.splunk.com/en_us/download/splunk-enterprise.html and found the specific Splunk version that supported my Windows VM and downloaded it (IM6).
2. **INSTALL & LAUNCH SPLUNK, CREATE ADMIN ACCOUNT.** After downloading the file, I then went through the installer wizard. Inside the wizard, I had to create an admin account so I could manage everything inside Splunk (IM7). Once that was all completed, I installed Splunk and waited about five minutes before the Installation was complete and ready to launch (IM8).
3. **ACCESS SPLUNK SITE** Once Splunk was launched, I was sent to my browser where Splunk will be used. The URL was http://localhost:8000 (IM9)
4. **CONFIRMING DASHBOARD LOADS.** To confirm that the Splunk Dashboard was working and available, I logged in with the credentials that I created during the installation, and I was in the Splunk Dashboard (IM10). 

<img width="753" height="454" alt="Screenshot 2026-03-31 163446" src="https://github.com/user-attachments/assets/6ba361ae-174a-4457-aaa3-811221b7bb12" />

IM6: Downloading Splunk Enterprise

<img width="490" height="383" alt="Screenshot 2026-03-31 175459" src="https://github.com/user-attachments/assets/8fe02fb1-2543-4e1b-8e67-1206bb36c603" />

IM7: Creating Login Credentials for Splunk

<img width="494" height="384" alt="Screenshot 2026-03-31 181903" src="https://github.com/user-attachments/assets/8673e14a-f4ad-4794-abc7-9d19c520c21a" />

IM8: Successful Splunk Install 

<img width="704" height="309" alt="Screenshot 2026-03-31 182045" src="https://github.com/user-attachments/assets/6de52e25-2c40-42fc-a7aa-650b7b6f64e2" />

IM9: Splunk Admin Login Page at URL with Port 8000

<img width="850" height="544" alt="Screenshot 2026-03-31 182229" src="https://github.com/user-attachments/assets/a6dd505b-acf0-4f34-bb4f-fc98bacc00eb" />

IM10: Main Splunk Dashboard 

### Part 2: Installing Splunk Universal Forwarder

  After installing Splunk, I then had to install the Splunk Universal Forwarder. The Splunk Universal Forwarder is a version of Splunk software installed on host systems to collect, tag, and securely stream data to a central Splunk indexer. Without it, Splunk is basically nothing, as there wouldn't be any logs going into Splunk to work with. Here is how I installed it. 

  1. **DOWNLOADING FORWARDER.** The first thing I did was download the Universal Forwarder from https://www.splunk.com/en_us/download/universal-forwarder.html and download the correct version (IM11).
  2. **INSTALL FORWARDER.** Next, I installed the Forwarder and went through the installer wizard.
  3. **CONFIGURE RECIEVER INDEXER FOR FORWARDER.** This step was very important because without configuring the indexer for the forwarder, the forwarder couldn't connect to Splunk and couldn't forward any logs. I used the local host IP address so it would only index logs on my machine, and used the default port for the indexer of 9997 (IM12).
  4. **STARTING FORWARDER SERVICE.** To actually start the forwarder, I went into the CMD as an administrator and used the commands "net stop splunkforwarder" and "net start splunkforwarder" to restart the service and make sure it was running (IM13).
  5. **ADD SYSMON LOG INTPUT.** Now that the service was running, I had to tell it what kind of logs I wanted it to forward. To do this, I created a config file named "inputs.conf" to tell the forwarder what logs to forward to Splunk. I went to C:\Program Files\SplunkUniversalForwarder\etc\system\local and created the config file. Inside it, I put the input in IM14.
  6. **ENABLING FORWARDING IN SPLUNK.** The last thing I had to set up for the forwarder was enabling receiving in Splunk, because if not, then Splunk wouldn't be able to receive any logs. To do this, I went to settings>Forwarding and receiving>configure receiving>new receiving port and entered the port I chose during installation and enabled it (9997) (IM15).

<img width="939" height="121" alt="Screenshot 2026-04-01 151859" src="https://github.com/user-attachments/assets/e0e039a3-ca03-464e-a375-138f8d697a2e" />

IM11: Downloading Splunk Universal Forwarder 

<img width="495" height="380" alt="Screenshot 2026-04-01 152256" src="https://github.com/user-attachments/assets/f78bed76-ab25-439f-8910-eb94d131313d" />

IM12: Configuring Indexer So logs know where to go

<img width="462" height="218" alt="Screenshot 2026-03-31 185047" src="https://github.com/user-attachments/assets/094c5c04-8b6c-4acd-9434-352abbc7d308" />

IM13: Starting the Splunk Forwarder

<img width="669" height="406" alt="Screenshot 2026-03-31 184807" src="https://github.com/user-attachments/assets/fe12b1d1-a4e2-4d36-9e96-b23b75eaac21" />

IM14: Inputting Sysmon Logs into Forwarder Config File

<img width="1009" height="169" alt="Screenshot 2026-03-31 183308" src="https://github.com/user-attachments/assets/2991f09f-caa2-4f20-b8fb-b36062cf8ae4" />

IM15: Enabling Port 9997 For Forwarding

