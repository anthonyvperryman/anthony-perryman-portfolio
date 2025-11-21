# 🟦 PowerShell Log Parser – Automated Windows Log Analysis

## 🔹 Overview
Developed a PowerShell script to automate Windows Security Log parsing for failed authentications and anomalies.

## 🛠 Tools Used
- PowerShell  
- Windows Event Logs  

## 📜 Script Example
```
Get-WinEvent -LogName Security |
Where-Object {$_.Id -eq 4625} |
Select-Object TimeCreated, Message |
Out-File FailedLogons.txt
```

## 🔍 Findings
- Spike in failed logins  
- Possible brute-force attempt  

## 📝 Summary
Improves SOC investigation efficiency using scripted log parsing.
