# Incident Report: ID(8814) — Inbound Email Containing Suspicious External Link

## 1. Alert Summary

| Field | Details |
| :--- | :--- |
| **Timestamp (UTC)** | 12/09/2026 05:23:52.028 |
| **Detection Source** | Splunk SIEM |
| **Affected Asset** | Julia Garcia / `10.20.2.8` / `j.garcia@thetrydaily.thm` |
| **Final Disposition** | False Positive |

## 2. Observables & IOCs

| Type | Value (Defanged) | Verdict / Context |
| :--- | :--- | :--- |
| Sender | `onboarding@hrconnex.thm` | Authorized partner |
| URL / Domain | `hxxps[://]hrconnex[.]thm/onboarding/15400654060/[j.]garcia` | CLEAN |

## 3. Investigation Findings

* **Log & Telemetry Analysis:** SIEM logs showed an inbound registration email at `05:23:52` from `onboarding@hrconnex.thm` to `j.garcia@thetrydaily.thm`; the recipient did not receive the email in her inbox or spam folder, indicating the firewall or email gateway likely blocked it.
* **Context Verification:** Internal SIEM email logs confirmed expected business activity: Hannah Harris (HR) had previously notified Jacob Carter (IT) to expect emails from `hrconnex.thm`, the new third-party HR partner handling account setup and onboarding paperwork.
* **Threat Intelligence:** Checking `hxxps[://]hrconnex[.]thm/onboarding/15400654060/[j.]garcia` in TryDetectThis returned a **CLEAN** reputation verdict.

## 4. Disposition & Recommended Action

* **Status:** Closed as **False Positive**
* **Action / Next Step:** Escalate to the IT / Network Security team to verify whether `hrconnex.thm` was blocked by the firewall and allowlist it if confirmed.

## 5. Evidence Screenshots

* Screenshot 1 (Splunk Search Overview & Email Event): `../Screenshots/ss1.png`
* Screenshot 2 (Email Headers & Payload Details): `../Screenshots/ss2.png`

![Splunk Search Overview](../Screenshots/id8814-splunk-overview.png)
![Email Headers and Details](../Screenshots/id8814-email-details.png)
