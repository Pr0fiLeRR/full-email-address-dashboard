## Detection as Code - Sentinel Workbook Automation by Full Email Address

<img align="left" alt="MITRE ATT&CK Logo" width="120px" src="https://attack.mitre.org/theme/images/mitre_attack_logo.png"/>
<br/>

- [T1566 - Phishing](https://attack.mitre.org/techniques/T1566)

### Instructions

- Line 7
    - Replace the tenant ID to your company's tenant ID. This ID you are seeing is just a place holder I randomly chose, if it points to a legitimate ID, it wasn't meant to.
- Line 8
    - Replace it to a variable, although this investigation is done by full email address, when you use the contains with a domain address, it will still bring it all. This gmail.com is just a place holder, this is better used with variables.
- Line 27-36
    - This will mount the link to the incident's page automatically for you to make it more accessible.

<br/>
<img align="left" alt="Detections.ai logo" width="120px" src="https://detections.ai/detections-logo-navbar.svg"/>
<br/>

<p>This is a KQL script to automate investigation by full email address. This can be pitched as a workbook as well. Keep in mind all the extra stuff is there for automation purposes, this doesn't need to be your day-to-day query. There's simpler stuff you can make it on the fly in a matter of seconds that can give you similar results. This here is for extra information in case you need a single pane of glass.</p>

- [Link to this contribution](https://detections.ai/rules/019c132a-e02a-74fa-8950-304249026cac)
