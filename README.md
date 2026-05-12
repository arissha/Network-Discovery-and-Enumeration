Network Discovery (Establishing Connectivity) <br>
We began by identifying the target’s IP address within the virtual network.
Running ifconfig on the victim machine confirmed the target IP as 192.168.56.102.
This ensured that our Kali Linux machine could communicate with the target via the Host-Only adapter. <br>
<img width="754" height="548" alt="image" src="https://github.com/user-attachments/assets/0caa270f-e003-4b8b-a8eb-b61fcb221d5b" />
<br>

Initial Reconnaissance (Host Discovery) <br>
We used the ping command to verify the host’s availability and to collect TTL (Time to Live) data for basic OS fingerprinting.
A TTL of 64 indicated that the target was likely a Linux-based system, providing our first clue about the operating environment.
<img width="536" height="198" alt="image" src="https://github.com/user-attachments/assets/15339602-7217-4c61-b0e4-78db2e6a3074" />
<br>
Fast Port Scanning (Surface Mapping) <br>
We executed: <br>
nmap -F 192.168.56.102 <br>
The -F flag performs a fast scan of the top 100 most common ports.
This provided a quick snapshot of the attack surface and revealed several open services such as FTP, SSH, and HTTP
<img width="975" height="514" alt="image" src="https://github.com/user-attachments/assets/1983f4e6-9f70-4baa-8ba7-73bbb1e07bf1" />
<br>
Service Version Detection (Deep Inspection) <br>
We then ran: <br>
nmap -sV 192.168.56.102
The -sV option identifies the version of the software behind each open port.
For example, discovering vsFTPd 2.3.4 allowed us to look up known vulnerabilities (CVEs) and related exploits.
<img width="975" height="566" alt="image" src="https://github.com/user-attachments/assets/47234368-d0d8-4e12-abaf-235167de4179" />
<br>
OS Fingerprinting (Kernel Identification) <br>
To gather OS-level insights, we ran:
sudo nmap -O 192.168.56.102
Nmap’s OS detection analyzed TCP/IP behavior and produced a likely guess of a Linux 2.6.9 kernel.
This information helps identify potential local privilege escalation attack vectors.
<img width="975" height="705" alt="image" src="https://github.com/user-attachments/assets/28bfe7ca-918c-4977-a048-8b8c9f97ffb9" />
<br>
Banner Grabbing (Direct Service Verification) <br>
To confirm Nmap’s findings, we manually extracted the banner using Netcat:
nc -vn 192.168.56.102 21
The returned banner:
220 vsFTPd 2.3.4
validated the FTP service and version directly. <br>
<img width="384" height="76" alt="image" src="https://github.com/user-attachments/assets/c15740ce-246d-40e1-a4e2-4c72850aaa41" />
<br>
Probing for Misconfigurations (Anonymous Access) <br>
We attempted an unauthenticated login via FTP:
ftp 192.168.56.102
Name: anonymous
Password: <blank>
Access was granted, confirming a major misconfiguration — anonymous browsing of the file system was possible.
<img width="630" height="477" alt="image" src="https://github.com/user-attachments/assets/9b95e615-891c-40e6-b22a-6e7baf87aa46" />
<br>
SMB and User Enumeration <br>
We used enum4linux to enumerate Samba shares and users:
enum4linux -a 192.168.56.102
This revealed:
Workgroup name: WORKGROUP
Exposed shares
List of local system users
Such information is valuable for credential harvesting and lateral movement.
<img width="975" height="624" alt="image" src="https://github.com/user-attachments/assets/009b2d51-055f-407d-831c-11173a4f3b3a" />
<br>
Information Leakage Check (NFS Shares) <br>
We checked for NFS exports using:
showmount -e 192.168.56.102
This verified if any world-writable shares existed, which could allow file injection or data theft from the host system.
<img width="975" height="131" alt="image" src="https://github.com/user-attachments/assets/39c57ddc-11dc-44f7-ad0b-86d01126edfb" />
<br>
Service-Specific Scripting (SMTP Probe) <br>
Finally, we probed the SMTP service for user enumeration: 
nmap --script smtp-enum-users 192.168.56.102 <br>
Although the script returned an unhandled status code, it confirmed that the SMTP service was active and might support manual enumeration via alternative methods
<img width="959" height="810" alt="image" src="https://github.com/user-attachments/assets/ce52d92c-7eb4-4806-b8ad-c71bc804bb80" />


