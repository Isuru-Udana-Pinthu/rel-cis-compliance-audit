# 🛡️ RHEL 9 Server Compliance & Security Audit (CIS Benchmarks)

![OS](https://img.shields.io/badge/OS-Red%20Hat%20Enterprise%20Linux%209-CC0000.svg) ![Tool](https://img.shields.io/badge/Audit%20Tool-Lynis-blue.svg) ![Domain](https://img.shields.io/badge/Domain-GRC%20%26%20Security%20Auditing-success.svg)

> **Overview:** This project demonstrates a practical Governance, Risk, and Compliance (GRC) audit on a local Red Hat Enterprise Linux (RHEL 9) environment. The assessment was conducted using the **Lynis** auditing tool to identify misconfigurations and enforce hardening strategies aligned with **CIS (Center for Internet Security)** standards.

## 📈 Audit Results: Before & After Remediation
Here is the visual proof of the system's security posture improvement after applying the CIS Benchmark remediations:

| Before Remediation (Score: 64) | After Remediation (Score: 66) |
| :---: | :---: |
| <img src="./Evidence_Screenshots/baseline_score_64.png" width="400"> | <img src="./Evidence_Screenshots/remediated_score_66.png" width="400"> |

*(Note: The full terminal outputs and remediation evidence are available in the artifacts section below).*

## 🛠️ Audit Methodology & Lifecycle
1. **Initial Assessment:** Executed a baseline system audit to identify security gaps (`Hardening Index: 64`).
2. **Gap Analysis:** Mapped identified vulnerabilities to industry-standard CIS Benchmarks.
3. **Remediation:** Applied technical configurations (e.g., SSH hardening, USB storage restrictions, Legal banners).
4. **Verification:** Re-ran the audit to validate control effectiveness (`Hardening Index: 66`).

## 📊 Key Remediation Highlights
The following critical vulnerabilities were identified and remediated during the audit:

| Control Area | Identified Gap | CIS Benchmark | Remediation Action | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Authentication** | SSH Root Login permitted | CIS 5.2.3 | Configured `PermitRootLogin no` in `sshd_config` | ✅ Fixed |
| **Compliance** | Missing Legal Warning Banners | CIS 1.7.1 | Added warning banners to `/etc/issue` and `/etc/issue.net` | ✅ Fixed |
| **Data Protection** | USB Storage enabled | CIS 1.1.23 | Disabled via `/etc/modprobe.d/disable-usb-storage.conf` | ✅ Fixed |
| **Malware Defense** | No Malware/Rootkit scanner | CIS 3.x | Installed and configured `rkhunter` | ✅ Fixed |

## 📂 Project Artifacts
* [📑 View Full Audit & Remediation Report (PDF)](./REL%20CIS%20Compliance%20Audit%20Report.pdf)
* [📸 View Terminal Evidence & Screenshots](./Evidence_Screenshots)
