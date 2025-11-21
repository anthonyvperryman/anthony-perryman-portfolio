# 🟦 SOC Alert Triage Simulation – Malware Event

## 🔹 Overview
Simulated triage of an endpoint alert involving suspicious PowerShell execution.

## ⚠️ Alert Details
Triggered by encoded PowerShell payload with outbound network activity.

## 🧪 Investigation
### **1️⃣ Process Tree**
```
powershell.exe -nop -w hidden -enc <BASE64>
```

### **2️⃣ Sysmon Events**
- Event ID 1 – Process Create  
- Event ID 3 – Network Connection  

### **3️⃣ Findings**
- Decoded script downloads payload  
- Persistence via registry  

## 🧭 MITRE Mapping
- T1059.001 – PowerShell  
- T1071 – C2 Traffic  

## 📝 Summary
Demonstrates SOC logic, escalation decisions, and documentation quality.
