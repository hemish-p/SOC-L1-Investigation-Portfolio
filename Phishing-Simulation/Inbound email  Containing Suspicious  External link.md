Incident Report: Inbound email  Containing Suspicious  External link 



1. Alert Summary
	Timestamp (UTC): 12/09/2026 05:23:52.028
	Detection Source:  Splunk SIEM 
	Affected Asset : Julia Garcia / 10.20.2.8/ j.garcia@thetrydaily.thm
	Final Disposition: False Positive
	
	
	
2. Observables & IOCs

Type	Value (Defanged)	Verdict / Context
Sender 	onboarding@hrconnex.thm	Authorized partner
URL / Domain	hxxps[://]hrconnex[.]thm/onboarding/15400654060/j[.]garcia	CLEAN


3. Investigation Findings

	• Log & Telemetry Analysis: 
		○ SIEM logs showed an inbound registration email at 5 : 23 : 52 from onboarding@hrconnex.thm to j.garcia@thetrydaily.thm  through the recipient did not receive the  email in her inbox or spam folder  indicating the  firwall or email gateway likely blocked the email. 
	
	• Context Verification: 
		○ Internal SIEM email  logs confirmed  expected business activity : Hannah Harris (HR) had previously notified Jacob Carter (IT) to expect emails from hrconnex.thm, the new third-party HR partner handling account setup and onboarding paperwork
	
	
	• Threat Intelligence: checking the extracted url hxxps[://]hrconnex[.]thm/onboarding/15400654060/j[.]garcia in TryDetectThis returned CLEAN reputation verdict 
	
	
4. Disposition & Recommended Action
	Status: Closed as  False Positive
	Action / Next Step: Escalate to IT/Network security team to verify hrconnex.thm was blocked by firewall and allowlist if confirmed 
	
	
	
5. Evidence Screenshots

![Splunk Search Query](../Screenshots/ss1.png)
![Splunk Email Logs](../Screenshots/ss2.png)


