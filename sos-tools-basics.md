# SOC (Security Operations Center) Tools Overview

Blue Team / SOC tools are grouped by primary use case:

## 1. SIEM (Security Information and Event Management)
Collects, aggregates, and analyzes logs to detect threats.
* Examples: Splunk ES, Microsoft Sentinel, Google SecOps, Elastic Security, Wazuh
* Open-source to practice later: Wazuh / Elastic Security

## 2. EDR / XDR (Endpoint / Extended Detection and Response)
Monitors endpoints (laptops, servers) and responds to malicious activity.
* Examples: CrowdStrike Falcon, Microsoft Defender for Endpoint, Cortex XDR, Sophos XDR

## 3. Network Analysis
Captures and inspects network traffic/packets.
* Examples: Wireshark (free/practical), Zeek, Suricata

## 4. Threat Intelligence
Analyzes indicators (IPs, domains, file hashes) to understand threats.
* Examples: VirusTotal, OpenCTI, MISP

## 5. SOC Automation
Automates repetitive alert triage and response workflows.
* Examples: Shuffle, Tines, Torq, Swirlane
