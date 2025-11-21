# 🟦 Wireshark Packet Analysis – Suspicious Traffic Investigation

## 🔹 Overview
This project analyzes suspicious network traffic using Wireshark to identify potential command-and-control (C2) behavior, DNS anomalies, and indicators of compromise. The workflow mirrors real SOC triage: filter → investigate → document → conclude.

## 🛠 Tools Used
- Wireshark  
- PCAP samples  
- DNS/HTTP/TCP protocol analysis  
- MITRE ATT&CK  

## 🔍 Investigation Steps
### **1️⃣ Initial Filters**
```
dns.flags.response == 0
http.request
tcp.flags.syn == 1
```

### **2️⃣ Key Findings**
- Beacon-like traffic with repeating intervals  
- Unusual DNS queries to suspicious domains  
- Small POST payloads consistent with C2  

## 🧭 MITRE Mapping
| Behavior | Technique |
|---------|-----------|
| Beaconing | T1071.001 |
| DNS C2 | T1071.004 |

## 📌 Screenshot Placeholders
/assets/wireshark-filter.png  
/assets/wireshark-dns.png

## 📝 Summary
Demonstrates packet triage, anomaly detection, and structured SOC investigation.
