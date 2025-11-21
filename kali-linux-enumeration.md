# 🟦 Kali Linux Enumeration & Attack Surface Mapping

## 🔹 Overview
Used Kali Linux tools to enumerate a target host, identify exposed services, and build an attack surface profile.

## 🛠 Tools Used
- Nmap  
- Enum4Linux  
- Nikto  
- cURL  

## 🧪 Steps
### **1️⃣ Nmap Scan**
```
nmap -sV -sC -O -p- <target>
```
Findings:
- SMB open  
- Outdated Apache  
- Anonymous FTP  

### **2️⃣ Enum4Linux**
- Enumerated users  
- Open shares  

### **3️⃣ Nikto**
- Directory indexing  
- Deprecated modules  

## 📌 Screenshot Placeholders
/assets/nmap-output.png  
/assets/enum4linux.png

## 📝 Summary
Shows practical enumeration workflow and vulnerability identification.
