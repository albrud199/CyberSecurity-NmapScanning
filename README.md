# CyberSecurity-NmapScanning

## Task 1: Basic Network Scanning with Nmap

## Oasis Infobyte Cybersecurity Internship

**Project:** Basic Network Scanning with Nmap  
**Task:** Task 1  
**Tool:** Nmap 7.991  
**Operating Environment:** Kali Linux  
**Target Machine:** Metasploitable 2  
**Scan Date:** October 30, 2026  
**Target IP Address:** 192.168.56.102  
**Scanner IP Address:** 192.168.56.103  

---

## 1. Project Overview

This project demonstrates basic network scanning and service identification using Nmap (Network Mapper).

The primary objective is to identify an active host, discover open TCP ports, detect running network services, determine their software versions, and attempt operating system detection.

The assessment was conducted in a controlled and isolated virtual network using Kali Linux as the scanning machine and Metasploitable 2 as the target machine.

The scan results provide an overview of the target's network attack surface and help identify potentially insecure, outdated, or unnecessarily exposed services.

---

## 2. Objectives

The main objectives of this task are:

- Understand the fundamentals of network scanning.
- Identify active devices on a network.
- Discover open TCP ports on a target machine.
- Identify services running on discovered ports.
- Detect service software versions using Nmap.
- Perform operating system fingerprinting.
- Analyze potential security risks associated with exposed services.
- Document findings in a structured technical report.
- Practice responsible and authorized security testing.

---

## 3. What is Nmap?

Nmap (Network Mapper) is an open-source network discovery and security auditing tool.

It is widely used by cybersecurity professionals and network administrators to:

- Discover hosts on a network.
- Identify open, closed, and filtered ports.
- Detect running network services.
- Identify service software versions.
- Perform operating system detection.
- Understand the network attack surface.

Nmap supports different scanning techniques and provides output formats suitable for analysis and documentation.

Official website: https://nmap.org/

---

## 4. Lab Environment

The project was performed using Oracle VirtualBox with two virtual machines connected through an isolated Host-only network.

### Lab Configuration

| Component | Configuration |
|---|---|
| Virtualization Platform | Oracle VirtualBox |
| Scanner | Kali Linux |
| Target | Metasploitable 2 |
| Scanning Tool | Nmap 7.991 |
| Network Configuration | Host-only Adapter |
| Network Range | 192.168.56.0/24 |
| Kali IP Address | 192.168.56.103 |
| Target IP Address | 192.168.56.102 |

### Network Architecture

```text
             Isolated Host-only Network
                  192.168.56.0/24

        +---------------------------+
        |                           |
        |       Kali Linux          |
        |       Scanner             |
        |                           |
        |    192.168.56.103         |
        +-------------+-------------+
                      |
                      |
                Nmap Scanning
                      |
                      |
        +-------------+-------------+
        |                           |
        |       Metasploitable 2    |
        |       Target Machine      |
        |                           |
        |    192.168.56.102         |
        +---------------------------+
```

Both virtual machines were connected to the same Host-only network to allow controlled communication without exposing the vulnerable target to an external network.

### Connectivity Verification

The connection between Kali Linux and Metasploitable 2 was tested using:

```bash
ping -c 3 192.168.56.102
```

Result:

- 3 packets transmitted.
- 3 packets received.
- 0% packet loss.

This confirmed that the scanner could communicate with the target.

---

## 5. Nmap Installation and Verification

Nmap was already available in the Kali Linux environment.

The installed version was checked using:

```bash
nmap --version
```

Detected version:

```text
Nmap version 7.991
```

No additional installation was required.

---

## 6. Project Directory Structure

The project files are organized as follows:

```text
CyberSecurity-Task1-NmapScanning/
│
├── README.md
│
├── basic_scan.txt
├── service_version_scan.txt
├── os_detection_scan.txt
├── nmap_scan_results_raw.txt
├── nmap_scan_results.txt
│
└── screenshots/
    ├── 01_nmap_version.png
    ├── 02_basic_scan.png
    ├── 03_service_scan.png
    ├── 04_os_detection.png
    └── 05_combined.png
```

The text files contain the scan outputs. The screenshots directory contains visual evidence of the scanning process.

---

## 7. Scanning Methodology

The assessment was performed in multiple stages.

### Scan 1: Basic Network Scan

**Command:**

```bash
nmap 192.168.56.102 -oN basic_scan.txt
```

**Purpose:**

The basic scan was used to determine whether the target host was active and identify commonly used open TCP ports.

**Results:**

- Target host was active.
- 23 open TCP ports were discovered.
- 977 closed TCP ports were reported.
- The default scan covered 1,000 commonly used TCP ports.
- Scan duration: approximately 0.34 seconds.

**Output file:** `basic_scan.txt`

### Scan 2: Service and Version Detection

**Command:**

```bash
sudo nmap -sV -n 192.168.56.102 -oN service_version_scan.txt
```

**Purpose:**

The `-sV` option enables service and version detection.

It helps identify the software running behind open ports instead of relying only on the default service names associated with port numbers.

The `-n` option disables DNS resolution.

**Results:**

The scan identified several services and software versions, including:

- vsftpd 2.3.4
- OpenSSH 4.7p1
- Apache HTTP Server 2.2.8
- ISC BIND 9.4.2
- MySQL 5.0.51a
- PostgreSQL 8.3
- ProFTPD 1.3.1
- UnrealIRCd

**Output file:** `service_version_scan.txt`

### Scan 3: Operating System Detection

**Command:**

```bash
sudo nmap -O -n 192.168.56.102 -oN os_detection_scan.txt
```

**Purpose:**

The `-O` option enables operating system detection using TCP/IP fingerprinting.

**Results:**

Nmap returned:

```text
No exact OS matches for host
Service Info: OSs: Unix, Linux
CPE: cpe:/o:linux:linux_kernel
```

Nmap could not identify an exact operating system match.

However, service information suggested that the target was running a Unix/Linux-based operating system.

This result is recorded as an unsuccessful exact OS fingerprint match, not as a confirmed operating system version.

**Output file:** `os_detection_scan.txt`

### Scan 4: Combined Service and OS Detection

**Command:**

```bash
sudo nmap -sV -O -n 192.168.56.102 -oN nmap_scan_results_raw.txt
```

**Purpose:**

This scan combines service/version detection and operating system fingerprinting.

It provides a consolidated view of open ports, detected services, software versions, and OS detection information.

**Results:**

- 23 open TCP ports identified.
- Service and version information collected.
- Unix/Linux operating system family suggested.
- No exact OS match identified.
- Network distance reported as one hop.

**Output file:** `nmap_scan_results_raw.txt`

---

## 8. Scan Results Summary

The basic scan and subsequent service detection identified the following open TCP ports.

| Port | Service | Detected Version |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 |
| 23 | Telnet | Linux telnetd |
| 25 | SMTP | Postfix smtpd |
| 53 | DNS | ISC BIND 9.4.2 |
| 80 | HTTP | Apache httpd 2.2.8 |
| 111 | RPCbind | Version 2 |
| 139 | NetBIOS/SMB | Samba 3.X–4.X |
| 445 | SMB | Samba 3.X–4.X |
| 512 | rexec | Netkit rexecd |
| 513 | rlogin | Login service |
| 514 | rsh | Netkit rshd |
| 1099 | Java RMI | GNU Classpath grmiregistry |
| 1524 | Bindshell | Metasploitable root shell |
| 2049 | NFS | Versions 2–4 |
| 2121 | FTP | ProFTPD 1.3.1 |
| 3306 | MySQL | 5.0.51a-3ubuntu5 |
| 5432 | PostgreSQL | 8.3.0–8.3.7 |
| 5900 | VNC | Protocol 3.3 |
| 6000 | X11 | Access denied |
| 6667 | IRC | UnrealIRCd |
| 8009 | AJP13 | Apache Jserv Protocol v1.3 |
| 8180 | HTTP | Apache Tomcat/Coyote JSP engine 1.1 |

### Statistical Summary

| Metric | Result |
|---|---:|
| Target hosts scanned | 1 |
| Active hosts | 1 |
| Common TCP ports scanned | 1,000 |
| Open TCP ports | 23 |
| Closed TCP ports | 977 |
| Exact OS match | Not identified |
| Network distance | 1 hop |

---

## 9. Security Analysis of Discovered Services

The following table describes the purpose of the detected services, potential security concerns, and recommended defensive measures.

These are preliminary risk observations based on service identification. They are not proof that a vulnerability was successfully exploited.

| Port | Service | Potential Security Risk | Recommendation |
|---|---|---|---|
| 21 | FTP | Traditional FTP may transmit credentials and data without encryption. The detected vsftpd version is historically associated with a known backdoor issue. | Disable unnecessary FTP, use SFTP, and verify and upgrade the software. |
| 22 | SSH | Weak passwords, outdated software, or insecure authentication settings may expose remote access. | Upgrade SSH, use key-based authentication, and restrict access. |
| 23 | Telnet | Telnet does not encrypt login credentials or session traffic. | Disable Telnet and use SSH. |
| 25 | SMTP | Misconfiguration may allow unauthorized email relay or abuse. | Configure relay restrictions and secure SMTP. |
| 53 | DNS | Outdated DNS software or incorrect configuration may expose information or allow DNS abuse. | Upgrade BIND and restrict unnecessary DNS functions. |
| 80 | HTTP | Unencrypted HTTP and outdated web server software may expose applications and users to risk. | Upgrade Apache and enforce HTTPS. |
| 111 | RPCbind | RPC service discovery may expose information about available network services. | Restrict RPCbind access and disable it if unnecessary. |
| 139 | NetBIOS/SMB | Weak file-sharing permissions or outdated Samba software may expose shared resources. | Restrict SMB access and upgrade Samba. |
| 445 | SMB | Misconfigured SMB shares or vulnerable implementations may expose files and systems. | Apply security updates and restrict network access. |
| 512 | rexec | Legacy remote execution services may use weak or unencrypted authentication. | Disable the service. |
| 513 | rlogin | Legacy remote login may transmit sensitive information insecurely. | Disable rlogin and use SSH. |
| 514 | rsh | Remote shell communication may lack adequate authentication and encryption. | Disable rsh. |
| 1099 | Java RMI | Exposed remote method invocation services may permit unauthorized access if improperly configured. | Restrict access and secure the RMI service. |
| 1524 | Bindshell | A root shell exposed over the network represents a critical security concern. | Disable the service immediately and isolate the host. |
| 2049 | NFS | Incorrect export permissions may expose files or sensitive data. | Restrict NFS exports and allow only authorized clients. |
| 2121 | FTP | FTP service may expose credentials and files, depending on configuration. | Disable unnecessary FTP or use secure file transfer. |
| 3306 | MySQL | Exposed database access may permit unauthorized connections or data disclosure. | Restrict database access and use strong authentication. |
| 5432 | PostgreSQL | Exposed database services may be targeted through weak credentials or insecure configurations. | Restrict access and apply updates. |
| 5900 | VNC | Weak authentication or unencrypted remote desktop traffic may expose the desktop session. | Restrict VNC access and use secure tunneling. |
| 6000 | X11 | Exposed X11 services may present risks to graphical sessions if access controls are weak. | Restrict access and configure X11 securely. |
| 6667 | IRC | The detected UnrealIRCd version warrants investigation because historical versions have had serious security issues. | Verify the exact build, upgrade, and restrict access. |
| 8009 | AJP13 | Misconfigured or exposed AJP connectors may disclose application information or create security risks. | Restrict AJP access and disable it if unnecessary. |
| 8180 | HTTP/Tomcat | Outdated application server software or insecure management configuration may expose applications. | Upgrade Tomcat and restrict administrative interfaces. |

### Important Security Observations

**1. Legacy remote access services**

Telnet, rexec, rlogin, and rsh provide remote access capabilities but are generally unsuitable for modern secure environments.

**2. Exposed databases**

MySQL and PostgreSQL are accessible through their network ports. Database services should generally be restricted to trusted application hosts or administrative networks.

**3. Potentially dangerous bindshell**

Port 1524 was identified as a Metasploitable root shell. This is a particularly serious exposure in a real environment.

**4. Outdated software**

Several detected software versions are old and should be checked against vendor security advisories and vulnerability databases.

**5. Multiple exposed services**

The presence of many open services increases the target's potential attack surface.

---

## 10. Key Findings

Based on the Nmap results, the following findings were recorded:

1. The target machine was active and reachable from Kali Linux.
2. A total of 23 open TCP ports were discovered among the default 1,000 commonly scanned ports.
3. Multiple network services were identified, including FTP, SSH, Telnet, HTTP, SMB, databases, VNC, and IRC.
4. Service/version detection identified several legacy software versions.
5. A root bindshell was detected on TCP port 1524.
6. The OS detection process suggested a Unix/Linux environment but did not produce an exact OS match.
7. The number and variety of exposed services demonstrate the importance of network scanning and service inventory.

---

## 11. Recommendations

Based on the preliminary findings, the following security improvements are recommended:

- Disable unnecessary network services.
- Replace Telnet and other insecure remote access protocols with SSH.
- Use secure file transfer protocols instead of traditional FTP.
- Upgrade outdated software and operating system components.
- Restrict database access to authorized systems.
- Secure SMB and NFS file-sharing configurations.
- Disable exposed shells and unnecessary remote administration interfaces.
- Restrict access to VNC, Java RMI, and other remote services.
- Apply firewall rules to limit access to required ports.
- Perform regular network scans and security assessments.
- Verify suspected vulnerabilities using authorized and controlled testing.

---

## 12. Screenshots and Evidence

Screenshots are intended to document the scanning process and provide visual evidence of the results.

| Screenshot | Description |
|---|---|
| 01_nmap_version.png | Nmap installation and version verification |
| 02_basic_scan.png | Basic TCP port scan |
| 03_service_scan.png | Service and version detection |
| 04_os_detection.png | Operating system detection |
| 05_combined.png | Combined service and OS detection |

Screenshots will be stored in the `screenshots/` directory.

---

## 13. Tools and Technologies Used

| Tool / Technology | Purpose |
|---|---|
| Kali Linux | Security testing environment |
| Oracle VirtualBox | Virtual machine management |
| Metasploitable 2 | Intentionally vulnerable target |
| Nmap 7.991 | Network discovery and port scanning |
| Host-only Networking | Isolated virtual network |
| Linux Terminal | Executing scanning commands |

---

## 14. Ethical Considerations

This project was performed in a controlled virtual lab environment using systems configured for educational security testing.

All scanning activities were restricted to the Metasploitable 2 virtual machine owned and operated for this exercise.

Ethical security testing principles followed:

- Scan only systems you own or have explicit permission to assess.
- Do not scan external or production networks without authorization.
- Keep intentionally vulnerable systems isolated.
- Do not access, modify, or disclose unauthorized information.
- Use security findings to improve system protection.

Unauthorized network scanning and security testing may violate applicable laws and policies.

---

## 15. Conclusion

This project provided practical experience with basic network scanning and service identification using Nmap.

The assessment successfully identified an active target, discovered 23 open TCP ports, detected multiple network services and their software versions, and attempted operating system fingerprinting.

The results demonstrated how network scanning can help administrators understand exposed services and identify areas requiring security improvements.

The project also provided hands-on experience with Kali Linux, Metasploitable 2, VirtualBox networking, Nmap command-line options, and technical security documentation.

**Task 1 demonstrates the importance of network visibility, service inventory, and responsible security assessment.**

---

## 16. References

- Nmap Official Website: https://nmap.org/
- Nmap Reference Guide: https://nmap.org/book/man.html
- Nmap Service and Version Detection: https://nmap.org/book/man-version-detection.html
- Nmap OS Detection: https://nmap.org/book/man-os-detection.html
- National Vulnerability Database: https://nvd.nist.gov/
- Metasploitable 2: https://docs.rapid7.com/metasploit/metasploitable-2/

---

**Project:** Oasis Infobyte Cybersecurity Internship — Task 1  
**Topic:** Basic Network Scanning with Nmap  
**Environment:** Kali Linux and Metasploitable 2  
**Status:** Scanning and preliminary analysis completed
