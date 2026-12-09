# Incident Report: Inbound Email Containing Suspicious External Link

## 1. Alert Summary
* **Timestamp (UTC):** 12/09/2026 05:27:05.028
* **Detection Source:** Splunk SIEM
* **Affected Asset:** Hannah Harris / 10.20.2.17 / h.harris@thetrydaily.thm
* **Final Disposition:** **True Positive**

## 2. Observables & IOCs
| Type | Value (Defanged) | Verdict / Context |
| :--- | :--- | :--- |
| **Sender** | `urgents@amazon[.]biz` | Spoofed address |
| **URL / Domain** | `hxxp[:]//bit[.]ly/3sHkX3da12340` | **Malicious** |
| **IP** | `67[.]199[.]248[.]11` | **Malicious** |

## 3. Investigation Findings
* **Log & Telemetry Analysis:** Analyzing SIEM logs showed the recipient received an email with a suspicious link. Multiple indicators confirmed phishing, including the unauthorized TLD domain (`urgents@amazon[.]biz`), generic `"Dear Customer"` salutation, urgency-driven wording to trick the user into clicking, and a Bitly-shortened URL (`hxxp[:]//bit[.]ly/3sHkX3da12340`).
* **Context Verification:** Internal SIEM email logs confirmed delivery to the recipient's inbox, while firewall logs confirmed the user attempted to open the link and that it was blocked.
* **Threat Intelligence:** Checking TryDetectThis confirmed that both the URL (`hxxp[:]//bit[.]ly/3sHkX3da12340`) and destination IP address (`67[.]199[.]248[.]11`) are flagged as **Malicious**.

## 4. Disposition & Recommended Action
* **Status:** Open — Confirmed **True Positive** (Escalated to Tier 2 / Incident Response)
* **Action / Next Step:** Search and purge the email from all other users' inboxes, block `urgents@amazon[.]biz` and `hxxp[:]//bit[.]ly/3sHkX3da12340` at the email gateway, and inspect Hannah Harris's endpoint (`10.20.2.17`) for browser or script artifacts from the redirect.

## 5. Evidence Screenshots
![Phishing Email Log](../Screenshots/Ss1.png)
![Phishing Email Log](../Screenshots/Ss2.png)
![TryDetectThis URL Check](../Screenshots/Ss3.png)
![TryDetectThis IP Check](../Screenshots/Ss4.png)
