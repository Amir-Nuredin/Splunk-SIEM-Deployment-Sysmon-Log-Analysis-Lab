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

### Part 3: Verifying Log Ingestion

  Now that both Splunk and its forwarder are installed, I could use splunk to investigate different logs. I wanted to look around Splunk and confirm the logs were forwarding.

  1. **SPLUNK SEARCH AND REPORTING.** To open the logs in Splunk, I went to search and reporting section to open the logs (IM16).
  2. **RUNNING A BASIC SEARCH AND CONFIRMING SYSMON LOGS.** Once I was in the basic log page, I wanted to try a basic search to confirm the logs were forwarding. To do this, I ran the search "index=*." This search generates all logs being forwarded and not anything specific. At first when I ran the search, nothing came up. I tried a couple more times and nothing came up. I now had to troubleshoot this issue. I first restarted the service a couple times, and that didn't work. I then looked into the inputs.conf file again to make sure I typed in the correct input for Sysmon. The file was correct and that didn't change anything. I tried a few more things and none of those worked as well. I thought I wouldn't be able to finish this project because if no logs were forwarded, I couldn't be able to do any analysis. I then went into services to make sure eveything was working there as well. I noticed that the Splunk forwarder was running as NT Authority account instead of a local system account. The NT acccount has limited permissions, thus why it was blocking logs being forwarded into Splunk. I changed it to local System Account (IM17) and restarted the service. When I went back into Splunk and searched, the logs started to forward, thus confirming the logs were being correctly forwarded into Splunk (IM18). To confirm the Sysmon Logs, I searched "sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" To specifically confirm Sysmon logs, and they were there (IM19).
  3. **FILTERING DIFFERENT EVENT CODES.** Now that I knew that the Sysmon logs were being forwarded, I wanted to filter different Event IDs and see if they matched Sysmon. To filter for example ID1 (process creation) I searched "EventCode1" to filter only those events, and they all popped up in Splunk (IM20). I did the same as well for ID3 (Network connections) and the loaded up as well (IM21).

<img width="307" height="416" alt="Screenshot 2026-04-02 154419" src="https://github.com/user-attachments/assets/2b811579-2c11-4798-b829-b1f9204368d5" />

IM16: Splunk Search and Reporting

<img width="800" height="587" alt="Screenshot 2026-04-01 175813" src="https://github.com/user-attachments/assets/ad3cd132-b19a-45d1-958a-949e8d6406b3" />

IM17: Fixing Forwarding Issue by Changing to Local System Account for Splunk Forwarder

<img width="813" height="500" alt="Screenshot 2026-04-02 154800" src="https://github.com/user-attachments/assets/8d57a59e-22b6-4e0c-b9b2-33299d8d80fe" />

IM18: Using Index=* Search to Generate all Logs

<img width="814" height="515" alt="Screenshot 2026-04-02 155236" src="https://github.com/user-attachments/assets/8700ff16-00e8-4809-ae60-9431cf632383" />

IM19: Confirming Sysmon Logs Have Forwarded using "sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" Search


<img width="800" height="500" alt="Screenshot 2026-04-02 155451" src="https://github.com/user-attachments/assets/81f617f4-8766-4bd0-b407-4698e1f25c95" />
<img width="800" height="500" alt="Screenshot 2026-04-02 155619" src="https://github.com/user-attachments/assets/2c091989-85d9-4c56-8427-1a91d004e33e" />

IM20&21: Confirming Event ID 1&3 logs Appear with specific filters 

### Part 4: Generatingg and Analyzing Logs in Splunk

  Now that all the logs were confirmed to be forwarding properly and were popping up, I wanted to generate some log activity and analyze the different properties of the logs. 

  1. **ANALYZING PROCCESS CREATION LOGS (ID1).** I first Sysmon logs I generated activity for were process creation logs. The easiest way to do this was to open different applications and see if any logs pop up for opening those applications. I opened the Command Prompt, Powershell, and notepad. I then filtered only for Event ID1 and put a filter for logs in the last 5 minutes so I could pinpoint the logs easier. Once I searched, I found the log for each of those applications (IM22-24). In the details of the log, we can see different things proprties like the event code, the time of the log, the file name, the user, the directory the application was in, and its image.
  2. **ANALYZING NETWORK CONNECTION LOGS (ID3).** Next I generated activity for network connection sysmon logs. When I was doing my Sysmon Log, I tried many things that I thought were network connections, like pinging google or browsing a website, which are still network connections. I later learned that the to genreate logs for ID3 for Sysmon, they had to TCP/UDP connections. A simple way I did this was to use the command "Test-NetConnection google.com -Port 80" (IM25) in Powershell which tests a connection to a specific server and port. After doing this, I went into Splunk and filtered for ID3 and found the log for this command I ran (IM26). In the log we can see it was run in Powershell, the source IP was my VM, and its destination IP was to google and through port 80 just like the command.
  3. **GENERATING FAILED LOGIN LOGS (ID4625).** Lastly I wanted to generate some failed logins and analyze those logs. Before that, I had to put in the specifc Windows security log information into the inputs.conf Splunk Forwarder file so it would actually forward those security logs into splunk. Once I did that, I purposely failed my logins to my VM a couple of times to genreate those logs. I then filtered for the ID 4625 to only show failed login logs (IM27). Once they popped, I looked into them further to investiage the properties. I could see that the logon type was 2, which meant a local login, as it should. I also saw a simple message saying that an account failed to login (IM28). If this were a real scenario we could assume that this was an attempted brute force attack/password guessing attack.


<img width="750" height="515" alt="Screenshot 2026-04-02 163309" src="https://github.com/user-attachments/assets/5146de5b-7e17-49fc-838b-ba875469443c" />
<img width="750" height="515" alt="Screenshot 2026-04-02 163512" src="https://github.com/user-attachments/assets/fd18589b-6651-49f8-ae54-46b035b30dfe" />
<img width="750" height="515" alt="Screenshot 2026-04-02 163555" src="https://github.com/user-attachments/assets/9bc99bd2-42f1-4749-915e-8cc1673d140e" />

IM22-24: Logs from Generated Process Creation Activity

<img width="408" height="158" alt="Screenshot 2026-04-02 164850" src="https://github.com/user-attachments/assets/c4af10f8-bbaa-40dd-ae4f-7cfd152edb11" />

IM25: Command Used to Generate ID3 Activity

<img width="538" height="511" alt="Screenshot 2026-04-02 164933" src="https://github.com/user-attachments/assets/66898364-686d-4096-9084-1e373195ddfe" />

IM26: Log Analysis of ID3 TCP Connection

<img width="1006" height="592" alt="Screenshot 2026-04-02 174913" src="https://github.com/user-attachments/assets/a4b54694-c308-4e56-9aeb-43e5e61bce5a" />

IM27: ID 4625 Filtered to Narrow Results

<img width="538" height="464" alt="Screenshot 2026-04-02 165606" src="https://github.com/user-attachments/assets/52e4131b-a920-4f35-b576-9f6616844144" />

IM28: Analysis of Failed Login log

### Part 5: Simulating an Attack Scenario

  I wanted to simulate a attack sncnerio where a bunch of logs with different proccess were coming in and correlate them to see what was going on. First I generate acitvity from all the different logs I analyzed during this projet, but this time, all within 30 seconds. Then I searched for each of these different IDs at once by searching "EventCode=1 OR EventCode=3 OR EventCode=4625" to bunch the logs up (IM29). Then I invesitaged these different logs and correlated them to try and simulate a real attack scenario. I first opened the applications, then failed some logins, and then did a TCP connection. If this were a real scenario, I could infer that someone was trying to run some malicious processes and failed the first few times trying to log in to the system. I then wrote an example incident summary to show my findings (IM30). 

<img width="700" height="500" alt="Screenshot 2026-04-02 182718" src="https://github.com/user-attachments/assets/82e355cd-5fe8-4190-bc65-25af674c0b50" />

IM29: Combining all event code filters for more efficient results

<img width="734" height="77" alt="Screenshot 2026-04-02 181054" src="https://github.com/user-attachments/assets/a22f4a56-c838-4b05-99db-ba7126aedb0c" />

IM30: Example Incident Summary report

### Part 6: Extra/miscellaneous practices: 

  The last section of this project is for any other practice/findings I had that didn't exactly fit into any of the previous sections. 

  1. **SEARCHING FOR SPECIFIC PROCESSES.** While I could search for specifc Event IDs, I could also search for specific processes that were logged within those Event IDs. For this example I used ID1 and the Powershell. I used the search "EventCode=1 Image="powershell.exe" to find logs of every use of the Powershell application (IM31).
  2. **CREATING A SPLUNK DASHBOARD.** The last thing I performed in this project was creating a basic Splunk dashboard. Dashboards are useful because you can put muliple different kinds of statistics of logs all in one place and is great for efficency. To create a dashboard, I went to the dashboard section of Splunk and I created a new dashboard. in the dashboard I could add different kinds of statistics to be displayed. to put the data/logs you want, you have to put in a specific search query, like the one in IM32. I wanted to make it simple for demonstration purposes. I made 3 basic log types, a stats table for the different logs, a bar chart with the amount of different EventIDs, and a general log table, all for the last 24 hours (IM33).

<img width="750" height="581" alt="Screenshot 2026-04-02 183443" src="https://github.com/user-attachments/assets/1980508e-77a1-4464-b573-d0f43a1a0c81" />

IM31: Filtering for specific Process Within an EventID

<img width="800" height="74" alt="Screenshot 2026-04-02 190822" src="https://github.com/user-attachments/assets/abfd059e-3259-447a-9eb2-dafacb06f779" />

IM32: Example Search Qurey for Dashboard Logs 

<img width="750" height="515" alt="Screenshot 2026-04-02 193022" src="https://github.com/user-attachments/assets/8bbbf84f-1737-4204-bc9e-e034c26e51af" />

IM33: Simple Example Dashboard for Splunk Logs

## Conclusion

   This lab was successful in the demonstration of deployment and usage of the SIEM solution with the help of Splunk Enterprise and Splunk Universal Forwarder. Thanks to the use of the Windows Event Logs and Sysmon with Splunk, one could gain insights about the process of ingestion and processing of security-related events by a SIEM solution.

  In addition, a number of difficulties associated with the implementation of the lab had to be tackled. They include the setup of the Universal Forwarder for log ingestion, troubleshooting errors associated with missing logs, proper setup of inputs.conf and outputs.conf files, among others.

  The project improved the linkage between cybersecurity basics and their practical implementation in a SOC setting. This is because the focus was on process monitoring, network activity, authentication, and filtering log data for possible security incidents by using SPL searches.

  Some of the possible areas of development for this lab exercise include writing custom SPL searches, creating better dashboards, conducting a more complicated attack scenario, and triggering alerts.
