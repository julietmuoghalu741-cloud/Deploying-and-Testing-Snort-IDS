# Deploying-and-Testing-Snort-IDS
This lab focused on deploying Snort IDS in an Ubuntu (WSL) environment and analyzing live network alerts.
Environment

Windows Host

Ubuntu via WSL

Snort IDS

Community rule set

Interface monitored: eth0

Key Activities

Installed and configured Snort

Verified network interface using ip a

Launched Snort in console mode

Observed UPnP multicast alerts

Analyzed internal vs external traffic

Phase 1 – Installation & Configuration

Installed Snort successfully

Verified network interface using:

ip a
![IMG_1152](https://github.com/user-attachments/assets/b93e7161-7e01-44c4-afa0-2c0bbe2de170)

Started Snort in console alert mode:

sudo snort -i eth0 -A console -c /etc/snort/snort.conf
![IMG_1157 (1)](https://github.com/user-attachments/assets/afe5df6c-8b80-49b8-8c76-ed5cdafd10d0)
![IMG_1153 (1)](https://github.com/user-attachments/assets/c98319f8-693a-492b-810c-7555e27d31e3)


sudo snort -i eth0 -A console -c /etc/snort/snort.conf
Phase 2 – Alert Observation
Observed repeated alerts:
SCAN UPnP service discover attempt
UDP 172.25.64.1 -> 239.255.255.250:1900
Priority: 3

Analysis

Source IP 172.25.x.x is private (internal network)

Destination 239.255.255.250 falls within multicast range (224–239)

Port 1900 indicates SSDP (Simple Service Discovery Protocol)

Likely normal UPnP device discovery traffic from Windows services

Conclusion:
Benign internal multicast traffic. No escalation required.
Phase 3 – Custom Rule Creation

Created local detection rule:

alert icmp any any -> any any (msg:"Julie SOC Lab - ICMP Ping Detected"; sid:1000001; rev:1;)
![IMG_1160](https://github.com/user-attachments/assets/19833afe-2463-4118-abe9-f8ef81541819)


Purpose:
Detect ICMP (ping) traffic.
![IMG_1154 (1)](https://github.com/user-attachments/assets/09e5a63f-c29e-442a-94f1-d50f5a3a646a)

Triggered rule using:ping -c 4 8.8.8.8
Verified custom alert fired successfully.
Skills Practiced

IDS deployment

Rule interpretation

Private vs public IP identification

Multicast vs unicast classification

False positive evaluation

Custom rule creation

Alert validation testing

Key Takeaway
Detection does not equal compromise.

Understanding network behavior is critical before escalation.





































Created custom ICMP detection rule

Triggered detection using controlled ping test
