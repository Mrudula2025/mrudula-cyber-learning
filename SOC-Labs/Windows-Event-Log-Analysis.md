# 🛡️ SOC Lab 1: Windows Event Log Analysis

## 🎯 Objective
Learn how to identify unusual login events using Windows Event Viewer.

## 🧰 Tools Used
- Windows Event Viewer
- Security Log (Event ID 4624, 4625)

## 📝 Steps Performed
1. Opened Event Viewer → Windows Logs → Security.
2. Filtered logs by Event ID `4625` to view failed login attempts.
3. Noted repeated attempts from the same username and IP.
4. Investigated potential brute-force behavior.

## 🔍 Findings
- Multiple failed login attempts within a short time.
- Indicates possible password attack attempt.

## ✅ Learning Outcome
Able to identify suspicious authentication attempts in Windows systems.

---

*First SOC learning project — more to be added.*

