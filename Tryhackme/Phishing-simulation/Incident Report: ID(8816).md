# Incident Report: ID(8816) — Access to Blacklisted External URL Blocked by Firewall

## 1. Alert Summary

| Field | Details |
| :--- | :--- |
| **Timestamp (UTC)** | 12/09/2026 05:29:41.662 AM |
| **Detection Source** | Firewall |
| **Affected Asset** | Hannah Harris / `10.20.2.17` / `h.harris@thetrydaily.thm` |
| **Final Disposition** | True Positive |

## 2. Observables & IOCs

| Type | Value (Defanged) | Verdict / Context |
| :--- | :--- | :--- |
| Sender | `urgents@amazon[.]biz` | Spoofed address |
| URL / Domain | `hxxp[://]bit[.]ly/3sHkX3da12340` | Malicious |
| IP | `67[.]199[.]248[.]11` | Malicious |

## 3. Investigation Findings

* **Log & Telemetry Analysis:** When analyzing the logs, it was confirmed that the recipient, Hannah Harris, tried to open the malicious URL `hxxp[://]bit[.]ly/3sHkX3da12340`. After checking firewall logs, it was confirmed that the firewall blocked the request as it is already on the blacklist.
* **Context Verification:** Internal SIEM firewall logs confirmed that the recipient clicked the URL and the connection was never established because the malicious IP is blacklisted.
* **Threat Intelligence:** Checking TryDetectThis flagged both the URL `hxxp[://]bit[.]ly/3sHkX3da12340` and the destination IP address `67[.]199[.]248[.]11` as **Malicious**.

## 4. Disposition & Recommended Action

* **Status:** Closed — Escalating to link with the previously reported True Positive phishing alert (`ID 8815`).
* **Action / Next Step:**
  * Check the email inboxes of other users who received the email containing the malicious URL `hxxp[://]bit[.]ly/3sHkX3da12340`.
  * Check for browser scripts or artifacts from the redirect.

## 5. Evidence Screenshots

![Firewall Block Event ID 8816](../../Screenshots/id-8816.png)

