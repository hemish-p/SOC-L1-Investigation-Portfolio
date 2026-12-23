# Incident Report: ID(8815) — Inbound Email Containing Suspicious External Link

## 1. Alert Summary

| Field | Details |
| :--- | :--- |
| **Timestamp (UTC)** | 12/09/2026 05:27:05.028 |
| **Detection Source** | Splunk SIEM |
| **Affected Asset** | Hannah Harris / `10.20.2.17` / `h.harris@thetrydaily.thm` |
| **Final Disposition** | True Positive |

## 2. Observables & IOCs

| Type | Value (Defanged) | Verdict / Context |
| :--- | :--- | :--- |
| Sender | `urgents@amazon[.]biz` | Spoofed address |
| URL / Domain | `hxxp[://]bit[.]ly/3sHkX3da12340` | Malicious |
| IP | `67[.]199[.]248[.]11` | Malicious |

## 3. Investigation Findings

* **Log & Telemetry Analysis:** When analyzing SIEM logs, the recipient received an email with a suspicious link. Multiple phishing indicators were present, including the unauthorized TLD domain (`urgents@amazon[.]biz`), the generic salutation `"Dear Customer"`, urgency language pressuring the user to click, and a Bitly-shortened URL (`hxxp[://]bit[.]ly/3sHkX3da12340`).
* **Context Verification:** Internal SIEM email logs confirmed that the recipient clicked the URL, while firewall logs confirmed that the URL was blocked when the user attempted to open it.
* **Threat Intelligence:** Checking TryDetectThis flagged both the URL `hxxp[://]bit[.]ly/3sHkX3da12340` and the destination IP address `67[.]199[.]248[.]11` as **Malicious**.

## 4. Disposition & Recommended Action

* **Status:** Open — Confirmed True Positive (Escalated to Tier 2 / Incident Response)
* **Action / Next Step:** Search and purge the email from all other users' inboxes, block `hxxp[://]bit[.]ly/3sHkX3da12340` at the email gateway, and check Hannah Harris's endpoint (`10.20.2.17`) for browser or script artifacts from the redirect.

## 5. Evidence Screenshots

![Splunk Email Event 1](../../Screenshots/Ss1.png)
![Splunk Email Event 2](../../Screenshots/Ss2.png)
![TryDetectThis URL Analysis](../../Screenshots/Ss3.png)
![TryDetectThis IP Analysis](../../Screenshots/Ss4.png)


