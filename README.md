# Scan-your-local-network-for-open-ports

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
This project uses nmap to scan a local network for open TCP ports and helps identify potential security risks based on discovered services.


**Project Objective**
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
To scan all active devices on the local network, detect open TCP ports, identify common services, and evaluate possible security vulnerabilities.


**Tools Used**
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
1. Nmap — powerful network discovery and security auditing tool
2. Windows Terminal 
3. Local network access
4. Wireshark


**📸 Screenshots**
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
**1. Download Nmap from the official site:🔗 https://nmap.org/download**

<img width="1429" alt="Screenshot 2025-05-26 at 13 32 51" src="https://github.com/user-attachments/assets/bdbe34d3-8c08-4359-8e84-35151d371d59" />

**2. Scanning Local Network with TCP SYN Scan**

<img width="547" height="469" alt="Screenshot 2025-09-22 104745" src="https://github.com/user-attachments/assets/fc7e6fc3-03c6-40bc-8676-e59d51999ac7" />

**3. Wireshark scan result**

<img width="960" height="540" alt="Screenshot 2025-09-22 105226" src="https://github.com/user-attachments/assets/64157e6c-adce-46ca-8119-ac46e970377d" />


This command scans all devices on your subnet and checks for open TCP ports using a SYN scan.


**Step-by-Step Usage**
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
**Step 1: Install Nmap**
Go to nmap.org/download and install the correct version for Windows.

**Step 2: Identify Your Local IP Range**
Run: ipconfig
Look for your IP (e.g., 192.168.0.X) and infer the subnet, usually /24. Example: 192.168.0.0/24

**Step 3: Perform a TCP SYN Scan**
nmap -sS 192.168.0.0/24
This scans all hosts in the network and detects which TCP ports are open.

**Step 4: Record IPs and Open Ports**
Note devices that are up and which ports are open.

**Step 5: Identify Services Running on Ports**
Use nmap -sV to detect service versions:
nmap -sV 192.168.0.X
Then research the services on common ports.

**Step 6: Analyze Potential Security Risks**
| **Port** | **Service**  | **Description**              | **Potential Security Risk**                                             | **Mitigation**                                                                               |
| -------- | ------------ | ---------------------------- | ----------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| 135/tcp  | MSRPC        | Microsoft RPC service        | Targeted in **RPC-based exploits** like **WannaCry**                    | Block externally using firewall; apply latest Windows security patches                       |
| 139/tcp  | NetBIOS-SSN  | Windows file/printer sharing | **SMB relay attacks**, NetBIOS info leakage, **Lateral Movement**       | Disable NetBIOS if not needed; use internal-only access; segment network                     |
| 445/tcp  | Microsoft-DS | SMB over TCP (file sharing)  | Used in **EternalBlue**, SMBv1 vulnerabilities, **WannaCry ransomware** | Disable SMBv1; block port at perimeter; apply critical security updates                      |
| 1801/tcp | MSMQ         | Microsoft Message Queuing    | Internal misuse; can be used for **pivoting**                           | Restrict MSMQ to internal traffic; use least privilege; monitor message queue access         |
| 2103/tcp | Zephyr-clt   | Zephyr Client (rarely used)  | May be vulnerable to **unpatched service exploits**                     | Disable if not required; limit access to trusted IPs; monitor for unusual activity           |
| 2105/tcp | Eklogin      | Kerberos-encrypted login     | Risk of **spoofing** or **authentication bypass**                       | Ensure proper Kerberos configuration; enforce strong auth policies; restrict external access |
| 2107/tcp | MSMQ-Mgmt    | MSMQ Management              | Same risks as 1801 – **internal abuse or unauthorized access**          | Apply same controls as MSMQ (1801); log and audit management actions                         |
| 3306/tcp | MySQL        | MySQL Database               | **SQL injection**, **credential brute force**, **data breach**          | Never expose to internet; use strong DB credentials; enable SSL; restrict IP access          |





**License**
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
This project is licensed under the MIT License.

