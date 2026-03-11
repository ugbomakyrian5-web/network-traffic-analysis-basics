# 🔍 Network Traffic Analysis Basics – Strategic TAP Placement Lab

[![Platform](https://img.shields.io/badge/Platform-TryHackMe-black?style=flat&logo=tryhackme)](https://tryhackme.com)
[![Path](https://img.shields.io/badge/Path-SOC%20Level%201-blue?style=flat)](https://tryhackme.com/path/outline/soclevel1)
[![Topic](https://img.shields.io/badge/Topic-Network%20Forensics-orange?style=flat)](https://tryhackme.com)
[![Tool](https://img.shields.io/badge/Tool-Wireshark-blue?style=flat)](https://www.wireshark.org)
[![Status](https://img.shields.io/badge/Status-Completed-success?style=flat)]()

Hands-on SOC Level 1 lab focused on **strategic network visibility**.  
Tasked with placing network TAPs (Test Access Points) in the optimal locations to maximize visibility into enterprise traffic for threat detection and incident response.

Demonstrates core blue-team understanding: choosing monitoring points that provide the most actionable intelligence — specifically before the proxy and across the DNS server.

## 📌 Quick Summary
**Room**: Network Traffic Analysis Basics  
**Focus**: Determining optimal TAP placement for maximum visibility in a corporate network  
**Key Learning**:
- TAP before the proxy captures raw outbound traffic before any filtering
- TAP across the DNS server reveals domain resolution activity (critical for early threat detection)
- Correlating multiple data sources improves incident response speed

## 🎯 Objectives & Achievements
- Analyzed network architecture to identify high-value monitoring points
- Placed TAP **before the proxy** to see original client requests and potential malicious outbound traffic
- Placed TAP **across the DNS server** to monitor domain lookups, C2 communication, and anomalous queries
- Understood how combining these two vantage points enables powerful traffic correlation

## 🛠 Tools & Concepts
- Wireshark (for traffic analysis practice)
- Network TAP theory (passive traffic mirroring)
- Proxy & DNS traffic flow understanding
- Correlation of multiple monitoring points

## 🔎 Analysis & Reasoning

### 1. TAP Before the Proxy
**Placement**: Between clients and the proxy server

**Why it matters**:
- Captures all original outbound requests before any filtering or modification occurs
- Reveals potential malware C2 attempts, suspicious domains, and data exfiltration
- Shows user behavior in its raw form

**Visual Evidence**:
<img src="https://i.imgur.com/h5JafTC.png" width="850" alt="Network TAP placed before the proxy">
<figcaption style="font-size:0.9em; color:#666; text-align:center;">TAP placement before the proxy – captures raw client outbound traffic</figcaption>

### 2. TAP Across the DNS Server
**Placement**: Spanning the DNS server

**Why it matters**:
- Monitors all domain resolution activity (almost every connection starts with DNS)
- Helps detect C2 domains, DNS tunneling, beaconing, and suspicious TLDs
- Critical early indicator of compromise

**Visual Evidence**:
<img src="https://i.imgur.com/mbDXgxU.png" width="850" alt="Network TAP placed across the DNS server">
<figcaption style="font-size:0.9em; color:#666; text-align:center;">TAP placement across the DNS server – monitors domain resolution activity</figcaption>

### Why These Two Locations Together Are Powerful
Combining both taps allows analysts to correlate:
- DNS query → Domain resolved → Web request to that domain

This correlation is a fundamental skill in modern SOC network analysis.

## 🧠 Key Takeaways
- Strategic TAP placement is more important than collecting everything
- DNS and proxy traffic are two of the highest-value monitoring points
- Proper visibility dramatically improves detection speed and accuracy

## 📌 Skills Demonstrated
- Network architecture analysis
- Strategic monitoring point selection
- Understanding of proxy and DNS traffic flows
- Correlation of multiple data sources for threat detection
- Practical application of network forensics concepts

Strong foundation in network visibility and traffic analysis — essential for any SOC or threat hunting role.

Feel free to fork or star if this helps your learning!

MIT License – see the [LICENSE](LICENSE) file for details.
