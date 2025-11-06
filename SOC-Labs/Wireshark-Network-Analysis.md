# 🐬 SOC Lab 2: Wireshark Network Packet Analysis

## 🎯 Objective
Analyze captured network traffic to identify suspicious or abnormal activity.

## 🧰 Tools Used
- Wireshark
- pcap sample capture files

## 📝 Steps Performed
1. Opened Wireshark and loaded a `.pcap` capture file.
2. Applied filters to analyze traffic:
   - `http`
   - `tcp.stream eq 1`
   - `dns`
   - `icmp`
3. Observed packet patterns and noted unusual traffic behavior.

## 🔍 Findings
- Detected repeated DNS queries to unknown domains.
- Observed failed connection attempts to external server.
- Possible beaconing or malware callback behavior.

## ✅ Learning Outcome
Able to filter, review, and detect suspicious traffic patterns in packet capture files.

---

*Second SOC learning project — demonstrates network traffic investigation skills.*
