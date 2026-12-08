# Hi, I'm Eli

IT student and blue-team researcher. I learn by building things and by investigating how attacks show up in real telemetry.
My work covers detection engineering, DFIR, network analysis and ML for defenders. Every project ships with tests, write-ups and its blind spots documented.
Write-ups live on [The Guarded Kernel](https://theguardedkernel.be). Feedback and collaboration are always welcome.

## Projects

| Project | What it is |
|---|---|
| [DetectionFoundry](https://github.com/ElidioColonnaPXL/DetectionFoundry) | Detection-as-code library: one Sigma rule per detection, converted to Splunk, Sentinel and Elastic, plus Wazuh and YARA. CI proves each rule fires on the attack and stays quiet on the lookalike. A weekly job checks coverage against CISA KEV, EPSS and MISP. |
| [GuardedSense](https://github.com/ElidioColonnaPXL/GuardedSense) | Machine learning for the blue team: phishing/spam filtering, network anomaly detection and more. Each model has a reproducible training script, ATT&CK mapping, a write-up on where it goes blind and a CI-checked performance sheet. |
| [PentaSOC](https://github.com/ElidioColonnaPXL/PentaSOC) | Raspberry Pi blue-team homelab for SIEM, network monitoring, detection validation and incident-response practice. |
| [IncidentDossier](https://github.com/ElidioColonnaPXL/IncidentDossier) | Evidence-led DFIR case studies with timelines, technical findings, IOCs, ATT&CK mapping and response recommendations. |
| [DFIRdocker](https://github.com/ElidioColonnaPXL/DFIRdocker) | Offline-first Docker toolbox for DFIR built on Volatility 3, with The Sleuth Kit, YARA, TShark, oletools and Windows artefact parsers. |
| [infosec-wiki](https://github.com/ElidioColonnaPXL/infosec-wiki) | Obsidian-compatible knowledge base covering SOC operations, DFIR, detection and network security. |

## Current Focus

- **SC-200**: Microsoft Sentinel, Defender XDR and KQL
- **HTB COAE** (Certified Offensive AI Expert): learning how AI systems get attacked, to better defend them
- Growing DetectionFoundry and GuardedSense with new detections and models
- Publishing DFIR investigations and detection write-ups

## Certifications

<p>
  <a href="https://www.credly.com/org/hack-the-box/badge/hack-the-box-certified-defensive-security-analyst-h">
    <img alt="HTB Certified Defensive Security Analyst (CDSA)" src="https://img.shields.io/badge/HTB-CDSA-0073E6?style=for-the-badge&logo=hackthebox&logoColor=white" />
  </a>
  <img alt="CompTIA A+" src="https://img.shields.io/badge/CompTIA-A%2B-C8202F?style=for-the-badge&logo=comptia&logoColor=white" />
</p>

## Toolkit

**Detection & SIEM:** Sigma · YARA · Wazuh · Microsoft Sentinel (KQL) · Splunk (SPL) · Elastic<br>
**Network:** Suricata · Zeek · Wireshark<br>
**DFIR:** Volatility 3 · The Sleuth Kit · oletools<br>
**Code:** Python · PowerShell · Bash · scikit-learn
