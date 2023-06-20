## Based on the following articles:

**- [OWASP - Threat Modeling](https://owasp.org/www-community/Threat_Modeling)**
**- [A Beginners Guide to the STRIDE Security Threat Model](https://www.ockam.io/blog/introduction_to_STRIDE_security_model)**

## Explain threat modeling using real-world non-technical examples.

A bank plans to launch a new mobile banking app and wants to model potential threats. They consider issues like:

- **Authentication threats** - customers using easy-to-guess passwords, spoofing attacks mimicking the bank's app

- **Data tampering** - malicious code altering transaction records or account balances

- **Repudiation of actions** - customers claiming transactions they made were fraudulent

- **Sensitive data disclosure** - account numbers, balances or transactions being exposed

- **Denial of service attacks overloading the app's servers**

- **Privilege escalation threats if an attacker gains access to an employee or admin account**

For each threat, they determine likelihood, impact, risks and plan mitigations like: multi-factor authentication, encryption, alerting, logging, failovers, role-based access controls and auditing.

## What are the four questions that can help us organize threat modeling?

- **What are we working on?** - Define the full scope including interfaces, components, data flows, dependencies, configurations, etc. This ensures no part of the system is overlooked.

- **What can go wrong?** - Identify threats using formal techniques like STRIDE, attacker personas and use cases, misuse cases, attack trees and graphs. This comprehensively enumerates possible vulnerabilities and threats.

- **What are we going to do about it?** - For each threat, decide on a risk response (avoid, mitigate, transfer, accept). Then define specific technical, process or organizational controls as countermeasures.

- **Did we do a good job?** - Verify that the threat modeling process covered enough detail, that all significant threats were identified, and that proposed controls are likely to be effective. Revise as needed.

## You are the project lead for a new application. How would you explain the benefits of Threat Modeling to the rest of the team?

I would say threat modeling will help us:

- Build a more secure application by identifying vulnerabilities early and enabling us to refine the design and implementation to remediate threats.

- Prioritize security improvements based on likelihood, impact and risk of specific threats. This focuses our efforts on the issues that matter most.

- Make more informed, data-driven security decisions with a clear understanding of threats and potential mitigations.

- Produce an assurance argument justifying security-related decisions and architecturally "mapping" threats to controls.

- Adopt a structured, continuous threat modeling practice that produces improvements throughout development lifecycle.

- Reduce insecure debt and rework by surfacing issues early rather than fixing problems after release.

- Communicate a clear "line of sight" across security efforts, leading to better accountability and traceability for audits.

## Things I want to know more about

**- Formal vs informal threat modeling approaches.**

When is a formal method like STRIDE most useful?

**- Integrating threat modeling outputs into the development lifecycle.**

How can threats and countermeasures be communicated to developers effectively?

**- Automating some aspects of threat modeling.**

What tools exist and how can they supplement a manual process?

**- Combining threat modeling with other security activities like formal risk assessment, penetration testing and security requirements engineering.**

How do they complement each other?