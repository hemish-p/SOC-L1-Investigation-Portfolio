# Incident Report: ID(8817) — Inbound Email Containing Suspicious External Link

## 1. Alert Summary

| Field | Details |
| :--- | :--- |
| **Timestamp (UTC)** | `12/9/26 5:30:45.662 AM` (Email Source)<br>`12/9/26 5:31:54.662 AM` (Firewall Source) |
| **Detection Source** | Firewall and Email |
| **Affected Asset** | Charlotte Allen / `10.20.2.25` / `c.allen@thetrydaily.thm` |
| **Final Disposition** | True Positive |

## 2. Observables & IOCs

| Type | Value (Defanged) | Verdict / Context |
| :--- | :--- | :--- |
| Sender | `no-reply@m1crosoftsupport[.]co` | Spoofed address |
| URL / Domain | `hxxps[://]m1crosoftsupport[.]co/login` | Malicious |
| IP | `45[.]148[.]10[.]131` | Malicious |

## 3. Reason for Classifying as True Positive

* The recipient received an email at `12/9/26 5:30:45.662 AM`; SIEM log review confirmed the sender address (`no-reply@m1crosoftsupport[.]co`) is spoofed.
* Threat intelligence flagged the embedded URL (`hxxps[://]m1crosoftsupport[.]co/login`) as **Malicious**.
* The email uses social engineering and spear-phishing tactics designed to create fear and urgency.

## 4. Reason for Escalating the Alert

* SIEM and firewall logs indicate the recipient clicked `hxxps[://]m1crosoftsupport[.]co/login` and the outbound connection was allowed, while threat intelligence flagged destination IP `45[.]148[.]10[.]131` as **Malicious**.

## 5. Recommended Remediation Actions

* Block `hxxps[://]m1crosoftsupport[.]co/login` and `no-reply@m1crosoftsupport[.]co` at the email gateway.
* Add `45[.]148[.]10[.]131` to the firewall blacklist.
* Reset Charlotte Allen's credentials due to potential account compromise, and review active sessions and MFA tokens alongside the password reset.
* Search and purge the email from all other users' inboxes.

## 6. Evidence Screenshots
![SIEM](../../Screenshots/id-8817(1).png)
![Threat-Inelligence](../../Screenshots/id-8817(3).png)
![Threat-Inelligence](../../Screenshots/id-8817(4).png)
