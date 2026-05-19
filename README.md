# Pigs Rules — Network Intrusion Detection with Snort & Snorby

## Overview
A hands-on lab exercise simulating a real-world NIDS deployment. The objective was to configure Snort to detect malicious network behavior, generate alerts based on custom rules, and route those alerts to a web-based SIEM dashboard (Snorby) for centralized review and analysis.

---

## Tools & Technologies
| Tool | Purpose |
|------|---------|
| **Snort** | Open-source NIDS engine — monitored live traffic and evaluated packets against custom rules |
| **Snorby** | Web-based SIEM dashboard — centralized alert visualization and incident review |
| **Linux Terminal** | Configuration, execution, and troubleshooting |
| **Unified2 Logging** | Binary log format used to pipe Snort alerts into Snorby |

---

## Key Findings
- Detected active **TCP port scanning** originating from `172.29.0.1` targeting `172.29.0.3`
- Custom Snort rule successfully triggered and generated **78,000+ alerts** captured in Snorby
- Confirmed full pipeline functionality: packet capture → rule evaluation → unified2 log → SIEM ingestion

---

## Methodology

1. Copied and modified the default Snort configuration file for the lab environment
2. Commented out protected system-level rule paths; added a local rule include statement
3. Authored a custom Snort rule to detect TCP port scanning behavior:
   ```
   alert tcp 172.29.0.1 36730 -> 172.29.0.3 any (msg:"PORTSCAN: 172.29.0.1 scanning 172.29.0.3"; flags:S; sid:1000001; rev:1;)
   ```
4. Validated the configuration using Snort's test mode (`-T` flag) — passed successfully
5. Launched Snort in daemon mode on the `eth0` interface with unified2 output enabled
6. Confirmed alerts appeared in real-time console output and were ingested into Snorby

---

## Outcome
Successfully deployed a functional NIDS pipeline from scratch. Port scan activity was detected, logged, and visualized in a SIEM — demonstrating core SOC skills including rule authoring, IDS configuration, log pipeline management, and alert triage.

---

## Recommendations
- Expand the ruleset to detect additional attack patterns (e.g., SYN floods, banner grabbing)
- Apply network segmentation and firewall rules to restrict external access
- Forward Snorby alerts to SOC analysts for structured triage workflows
- Enable automated alert classification where applicable

---

## Report
📄 [Pigs Rules Report.pdf](https://github.com/enablepedro/pigs-rules-snort-nids/blob/56228c482d5aedf1bb77aa46526ebf848afbeedf/Pigs%20Rules%20Report.pdf)

---

*Part of my cybersecurity portfolio — UCF Cybersecurity Bootcamp | IronCircle IR Expert Certified*
