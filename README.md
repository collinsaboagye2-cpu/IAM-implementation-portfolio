<p align="center">
  <img src="assets/banner.svg" alt="Collins Kofi Aboagye, identity and access management. An animated badge shows access granted, changed and removed." width="100%">
</p>

I'm a federal cybersecurity professional moving into IAM engineering. I bring about ten years of experience across the U.S. Department of the Army and the private sector, including work as an ISSO and GRC analyst. I know what an access control has to prove to an assessor. This repository documents the lab where I'm learning to build those controls.

- **Looking for:** IAM Analyst, IAM Administrator, and IAM Engineer roles · Maryland / DC metro
- **Credentials:** PMP · MS, Information Systems
- **Contact:** [LinkedIn](https://www.linkedin.com/in/kofi-aboagye)

## The lab

One HR system, one identity governance platform, one directory, and one sign-in service, connected the way they would be in a company.

<p align="center">
  <img src="assets/architecture.svg" alt="Six employee records flow from SimplifyHR through midPoint into OpenLDAP. Users sign in through Auth0 to reach applications using OIDC, OAuth and SAML." width="100%">
</p>

<p align="center"><em>The target design. The progress table below shows which parts are built.</em></p>

| Lab component | What it does | Similar enterprise tools |
| --- | --- | --- |
| SimplifyHR | Holds the employee records every other system trusts | Workday, SAP SuccessFactors |
| midPoint | Decides who gets which access, and records why | SailPoint, Saviynt |
| OpenLDAP | Stores the accounts people use | Active Directory |
| Auth0 | Handles sign-in and federation | Okta, Microsoft Entra ID |

## Progress

I mark a capability **Built** only when its screenshots and configuration are in this repository.

| Capability | Business result | NIST SP 800-53 | Status |
| --- | --- | --- | --- |
| Architecture and stakeholder mapping | Requirements drive the design | PL-8 | **In&nbsp;progress** |
| Joiner: onboarding from HR | New hires can work on day one | AC-2, IA-4 | Next |
| Provisioning to a directory | No accounts typed in by hand | AC-2(1) | Next |
| Leaver: removing access | Former staff lose access promptly | AC-2(3), PS-4 | Next |
| Role-based access control | Access follows the job, not the person | AC-3(7), AC-6 | Planned |
| Mover: changing departments | Old access doesn't pile up | PS-5 | Planned |
| Access request and approval | Every exception has a named approver | AC-2 | Planned |
| Access certification | Stale access gets found and removed | AC-2, AC-6(7) | Planned |
| OIDC single sign-on | One login, fewer passwords | IA-2, IA-8 | Planned |
| OAuth delegated access | Apps get only the permissions granted | AC-3, AC-6 | Planned |
| SAML enterprise SSO | Enterprise apps trust one sign-in | IA-2, IA-8 | Planned |
| Consent and token claims | Apps receive only the data they need | PT-4 | Planned |

## Evidence

- [`screenshots/`](screenshots) shows each capability working.
- [`artifacts/`](artifacts) holds the configuration behind it: resource XML, Groovy mappings, and role definitions, with secrets removed.
