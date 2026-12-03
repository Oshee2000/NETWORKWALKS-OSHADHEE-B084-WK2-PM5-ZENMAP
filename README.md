# NETWORKWALKSOSHADHEE-B084-WK2-PM5-ZENMAP
Zenmap Scanning
# NETWORK SCANNING REPORT
## W2-PM5 | Network Scanning with Zenmap

**Cybersecurity & Ethical Hacking — Networkwalks**

| Field | Details |
|---|---|
| Project Module | W2-PM5 |
| Project Name | Network Scanning with Zenmap |
| Student Name | Oshadhee Anupama Thalagoda |
| Student ID / Batch | NW-084-252 / B084 |
| Date | 02/12/2026 |
| Operating System | Windows |
| Tools Used | Zenmap, Nmap, Windows CMD |

---

## 1. Liability Disclaimer

This project was conducted for educational and research purposes as part of cybersecurity training.

All network scanning activities were performed within an authorized environment. The purpose of this exercise was to identify live hosts within the local network and understand basic network scanning techniques.

Network scanning must only be performed on networks and devices that are owned by the tester or for which appropriate authorization has been obtained.

---

## 2. Introduction

Zenmap is the official graphical user interface for Nmap. It is a free and open-source network scanning application that makes Nmap easier to use while providing advanced features for experienced users.

Network scanning is an important activity in cybersecurity. It helps identify active devices within a network and provides information about the network's structure.

This project focuses on using Zenmap to identify live hosts within a local network.

The activities include identifying the local IP address and LAN subnet, discovering live hosts, recording their IP and MAC addresses, and generating a network topology diagram.

---

## 3. Objectives

The objectives of this project were:

- To download and install Zenmap on a Windows computer.
- To identify the local IP address and LAN subnet.
- To discover live hosts within the local subnet.
- To determine the number of live hosts.
- To identify the IP addresses of live hosts.
- To identify the MAC addresses of live hosts.
- To generate and save the network topology in PDF format.
- To understand basic network scanning and host discovery techniques.

---

## 4. Tools and Environment

### 4.1 Zenmap

Zenmap was used as the graphical interface for performing network scans and viewing scan results.

### 4.2 Nmap

Nmap is the network scanning engine used by Zenmap to discover hosts and collect network information.

### 4.3 Windows Command Prompt

Windows CMD was used to identify the local IP address, subnet mask, and MAC address.

### 4.4 Testing Environment

| Field | Details |
|---|---|
| Operating System | Windows |
| Local IP Address | [Your Local IP Address] |
| Subnet Mask | [Your Subnet Mask] |
| LAN Subnet | [Your LAN Subnet] |
| Scan Profile | Ping Scan |
| Scan Target | [Your LAN Subnet] |

---

## 5. Activities Performed

### 5.1 Task 1 — Download and Install Zenmap

**Objective:** Download and install Zenmap on the Windows computer.

Zenmap was downloaded from the official Nmap website.

Official download page:

https://nmap.org/download.html

The installation file was executed, and the installation process was completed by following the setup instructions.

After installation, Zenmap was opened to confirm that it was functioning correctly.

**Result:**
The installation was successful.<img width="1920" height="1080" alt="Installed" src="https://github.com/user-attachments/assets/71a7e46f-7b7f-439f-9e2a-53294edfad93" />

---

### 5.2 Task 2 — Identify the Local IP Address and LAN Subnet

**Objective:** Find the local IP address and LAN subnet of the Windows computer.

Windows Command Prompt was opened, and the following command was executed:

```cmd
ipconfig
```

The network configuration information was examined to identify the IPv4 address and subnet mask.

**Results:**

| Field | Value |
|---|---|
| Local IPv4 Address | 192.168.1.2 |
| Subnet Mask | 255.255.255.0 |
| LAN Subnet | 192.168.1.0 |

**Evidence:**

<img width="1021" height="645" alt="Local IP Configure" src="https://github.com/user-attachments/assets/d8c9a049-4ec4-4674-83dd-cfcfaf128e66" />

---

### 5.3 Task 3 — Identify Live Hosts in the Local Subnet

**Objective:** Discover live hosts within the local network.

The identified LAN subnet was entered into the Zenmap Target field.

The Ping Scan profile was selected, and the scan was initiated.

**Target:** [Your LAN Subnet]

**Scan Profile:** Ping Scan

**Results:**

| No. | IP Address |
|---|---|
| 1 | [IP Address] |
| 2 | [IP Address] |
| 3 | [IP Address] |

**Evidence:**

![Zenmap Live Host Discovery](screenshots/task3-live-hosts.png)

---

### 5.4 Task 4 — Determine the Number of Live Hosts

**Objective:** Determine how many hosts were live in the local subnet.

The number of live hosts was identified from the Zenmap scan results.

**Total Live Hosts Discovered:** [Number of Hosts]

This count includes the computer used to perform the scan, if it was detected.

**Evidence:**

![Number of Live Hosts](screenshots/task4-host-count.png)

---

### 5.5 Task 5 — Identify the IP Addresses of Live Hosts

**Objective:** Identify the IP addresses of all live hosts discovered during the scan.

The IP addresses were obtained from the Zenmap Hosts list and scan output.

**Results:**

| No. | IP Address |
|---|---|
| 1 | [IP Address] |
| 2 | [IP Address] |
| 3 | [IP Address] |

**Evidence:**

![Live Host IP Addresses](screenshots/task5-ip-addresses.png)

---

### 5.6 Task 6 — Identify the MAC Addresses of Live Hosts

**Objective:** Identify the MAC addresses of the discovered hosts.

The MAC addresses displayed in the Zenmap scan output were recorded.

The local computer's MAC address was verified using the following command:

```cmd
ipconfig /all
```

**Results:**

| No. | IP Address | MAC Address |
|---|---|---|
| 1 | [IP Address] | [MAC Address] |
| 2 | [IP Address] | [MAC Address] |
| 3 | [IP Address] | [MAC Address] |

**Evidence:**

![MAC Addresses](screenshots/task6-mac-addresses.png)

---

### 5.7 Task 7 — Generate and Save the Network Topology

**Objective:** Display and save the network topology in PDF format.

The Topology tab in Zenmap was opened after the scan was completed.

The topology view was examined, and the legend was enabled to understand the symbols used in the diagram.

The Save Graphic option was selected, and PDF was chosen as the output format.

The topology diagram was saved as a PDF file.

**Output File:** `network-topology.pdf`

**Network Topology:**

![Network Topology](screenshots/task7-topology.png)

[View Network Topology PDF](network-topology.pdf)

---

## 6. Analysis of Findings

The results of the network scan were reviewed to understand the devices identified within the local subnet.

### 6.1 Summary of Discovered Hosts

| Field | Result |
|---|---|
| LAN Subnet | [Your LAN Subnet] |
| Total Live Hosts | [Number of Hosts] |
| IP Addresses Identified | [Number of IP Addresses] |
| MAC Addresses Identified | [Number of MAC Addresses] |
| Network Topology Generated | [Yes / No] |

### 6.2 Network Observations

The scan provided information about the devices that were active within the local subnet during the assessment.

The discovered IP addresses were used to identify individual hosts, while MAC addresses provided additional information about network interfaces.

The topology diagram provided a graphical representation of the discovered network hosts and their relationships as displayed by Zenmap.

The results represent the network environment at the time of scanning. Devices that were offline or did not respond to the scan may not have appeared in the results.

---

## 7. Recommendations

Based on the purpose of this network discovery exercise, the following recommendations are relevant:

1. Maintain an inventory of devices connected to the local network.
2. Periodically review the network to identify unfamiliar or unauthorized devices.
3. Keep network devices and operating systems updated.
4. Apply appropriate network access controls.
5. Monitor network activity for unexpected or suspicious devices.
6. Perform network scanning only within an authorized scope.
7. Review network topology periodically to maintain an accurate understanding of the network environment.

---

## 8. Conclusion

This project demonstrated the use of Zenmap for basic network scanning and host discovery.

The activities included identifying the local IP address and LAN subnet, discovering live hosts, recording their IP and MAC addresses, and generating a network topology diagram.

The exercise provided practical experience in using a graphical network scanning tool and interpreting the results of a local network scan.

It also highlighted the importance of maintaining an accurate network inventory and understanding the devices connected to a network.

---

## 9. Evidence Collected

The following evidence was collected during the project:

| Evidence | Description |
|---|---|
| Task 1 Screenshot | Zenmap installation and interface |
| Task 2 Screenshot | Local IP address and subnet information |
| Task 3 Screenshot | Ping Scan results |
| Task 4 Screenshot | Number of live hosts |
| Task 5 Screenshot | IP addresses of live hosts |
| Task 6 Screenshot | MAC addresses of live hosts |
| Task 7 Screenshot | Network topology view |
| Network Topology PDF | Exported Zenmap topology diagram |

### Repository Structure

```text
W2-PM5-Zenmap-Network-Scanning/
│
├── README.md
│
├── screenshots/
│   ├── task1-installation.png
│   ├── task2-ip-configuration.png
│   ├── task3-live-hosts.png
│   ├── task4-host-count.png
│   ├── task5-ip-addresses.png
│   ├── task6-mac-addresses.png
│   └── task7-topology.png
│
└── network-topology.pdf
```

---

## 10. References

- Networkwalks — Week 2, Project Module 5: Network Scanning with Zenmap.
- Nmap — [Official Website](https://nmap.org/).
- Nmap — [Official Download Page](https://nmap.org/download.html).
- Networkwalks — [Zenmap Network Scanning Practice Lab](https://networkwalks.com/zenmap-network-scanning-practice-lab/).
