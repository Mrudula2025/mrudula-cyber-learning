# 🚨 SOC Lab 3: Brute Force Login Attack Detection

## 🎯 Objective
Identify patterns of failed login attempts that indicate a possible brute-force attack.

## 🧰 Tools Used
- Windows Event Viewer (Security Logs)
- Event ID Reference:
  - **4625** → Failed Logon Attempt
  - **4624** → Successful Logon

## 📝 Steps Performed
1. Opened **Event Viewer → Windows Logs → Security**
2. Filtered logs by **Event ID: 4625** to view failed login attempts.
3. Checked timestamps for repeated failures.
4. Grouped logs by **username** and **source IP address**.
5. Verified if login eventually succeeded (Event ID **4624**).

## 🔍 Indicators Observed
| Indicator | Meaning |
|---------|---------|
| Many login failures in short time | Possible brute-force attempt |
| Same source IP hitting multiple accounts | Attack scanning user accounts |
| Sudden successful login after failures | Password guessed or compromised |

## ✅ Conclusion
Repeated failed login attempts from the same IP indicate a **brute-force login attack**.  
In a real SOC environment, this would trigger:
- Account Lockout
- Firewall IP Block
- SIEM Alert to Incident Response Team

---

*This lab demonstrates analyst ability to identify suspicious authentication behavior in event logs.*
