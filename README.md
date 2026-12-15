# Day 3 · Lab 1 — Enterprise Application SSO with the Microsoft Entra SAML Toolkit

> Hands-on lab from the CyberAndChill SC-300 bootcamp (independent practice, not official Microsoft training).
> SC-300 domain: **Plan and implement workload identities**

## Objective
Configure SAML 2.0 single sign-on between Microsoft Entra ID (identity provider) and Microsoft's hosted
SAML Toolkit (service provider). Prove that an **assigned** user can sign in and an **unassigned** user is denied.

## Environment
| Item | Value |
|---|---|
| Tenant | Nonproduction Entra test tenant (Security Defaults ON) |
| Configuring account | `SC300-Lab-Admin` with a temporary **Cloud Application Administrator** role |
| Test user (assigned) | `SC300-Lab-Helpdesk` |
| Test user (unassigned) | `SC300-Lab-User01` |
| Application | `SC300-Lab-SAML-Toolkit` (gallery app) |
| Cost | No paid Azure resources; no extra licenses |

## Key concepts
- **IdP (Entra ID):** authenticates the user and issues a signed SAML assertion.
- **SP (SAML Toolkit):** validates the assertion and creates its own session.
- **Entity ID:** identifies the SP. **Reply/ACS URL:** where Entra posts the assertion.
- **NameID:** links the assertion to the matching SP account (here, the user's UPN).
- **Signing certificate:** lets the SP verify that Entra issued the assertion.

## Least-privilege approach
- `SC300-Lab-Admin` normally holds only Privileged Role Administrator.
- A temporary **Cloud Application Administrator** role was assigned by a separate Global Admin account
  (not self-assigned). Microsoft Learn lists it as the minimum role for configuring enterprise-app SSO.
- The role is removed after Day 3 Lab 2.

## Steps and evidence

### 1. Assign a temporary role
<img width="953" height="332" alt="image" src="https://github.com/user-attachments/assets/46e0c176-42cd-4d53-9ddc-1b5d5028c7ef" />

*Figure 1.1 – Temporary Cloud Application Administrator assignment (Active, directory scope, ends 12/20/2026) for SC300-Lab-Admin, made by a separate Global Admin.*

### 2. Add the gallery application
<img width="854" height="499" alt="image" src="https://github.com/user-attachments/assets/d661dd5a-91e4-4864-af84-c7b94c07e7bf" />

*Figure 1.2 – SC300-Lab-SAML-Toolkit created from the Microsoft Entra gallery as a local enterprise application (service principal).*

### 3. Select SAML and save the initial Basic SAML Configuration
<img width="716" height="280" alt="image" src="https://github.com/user-attachments/assets/8e515899-6a7b-4dd1-a718-41c3129be7c4" />

*Figure 1.3 – SAML single sign-on selected; initial Basic SAML Configuration saved (Entity ID, temporary Reply URL, and Sign on URL).*

### 4. Confirm the active signing certificate
<img width="771" height="384" alt="image" src="https://github.com/user-attachments/assets/78d24c1d-1a2a-4ce7-bcfc-ede2cd9d6d1e" />

*Figure 1.4 – Active token-signing certificate for SC300-Lab-SAML-Toolkit; Certificate (Raw) downloaded for the service provider (public certificate only).*

### 5–6. Register the Toolkit account and create the SP connection
<img width="1530" height="535" alt="image" src="https://github.com/user-attachments/assets/755609c7-d807-44ee-91d9-022260655871" />

*Figure 1.5 – Toolkit connection created with Entra's Login URL, Identifier, Logout URL and certificate; SP-initiated and ACS URLs generated.*

### 7. Finalize the Entra URLs
<img width="770" height="195" alt="image" src="https://github.com/user-attachments/assets/5b6a3212-a768-439c-9861-8a9b543592c5" />

*Figure 1.6 – Final Basic SAML Configuration using the connection-specific ACS and SP-initiated URLs.*

### 8. Inspect the NameID claim
<img width="779" height="333" alt="image" src="https://github.com/user-attachments/assets/c6005763-8b57-4eaf-9aab-ccc2bc9ee02f" />

*Figure 1.7 – NameID: format Email address, source user.userprincipalname (unchanged).*

### 9. Assign only the designated test user
<img width="782" height="194" alt="image" src="https://github.com/user-attachments/assets/b9d11a33-0863-4f2c-bac1-719a56eb4583" />

*Figure 1.8 – Only SC300-Lab-Helpdesk assigned (msiam_access). This is app access, not an admin role.*

<img width="726" height="464" alt="image" src="https://github.com/user-attachments/assets/f77028f7-d2d1-4a1c-88e5-bd1263e80212" />

*Figure 1.9 – Assignment required = Yes, so unassigned users cannot obtain a token for this app.*

### 10. SP-initiated sign-in as the assigned user
<img width="806" height="173" alt="image" src="https://github.com/user-attachments/assets/dd8fd31c-368b-44b7-ac28-95809f5ff014" />
*Figure 1.10 – After a local Toolkit sign-out, Helpdesk signs in through SAML and returns authenticated.*

### 11. Verify in Entra sign-in logs
<img width="879" height="305" alt="image" src="https://github.com/user-attachments/assets/704a215e-202e-4db2-ad22-ca20886d7a94" />

*Figure 1.11 – Sign-in log: Helpdesk → SC300-Lab-SAML-Toolkit, protocol SAML 2.0, status Success (single-factor requirement; existing MFA claim in the session token).*

### 12. Negative control: unassigned user
<img width="409" height="514" alt="image" src="https://github.com/user-attachments/assets/1ad845af-d1cd-43de-beb8-686c356c4839" />

*Figure 1.12 – Unassigned SC300-Lab-Admin blocked by Entra with AADSTS50105, even though it administers the app.*

<img width="849" height="432" alt="image" src="https://github.com/user-attachments/assets/c0772728-4a0c-49f7-bc10-6796be50ec01" />

*Figure 1.13 – Sign-in log: SC300-Lab-Admin → SC300-Lab-SAML-Toolkit, Failure, error 50105 (user not assigned to the application), after successful MFA.*

## Validation checklist
- [ ] Enterprise app uses SAML and requires assignment
- [ ] Entity ID and connection-specific ACS URL match on both sides
- [ ] Uploaded certificate matches the active Entra signing certificate
- [ ] NameID (UPN) matches the registered Toolkit account
- [ ] Only Helpdesk is assigned
- [ ] SAML sign-in succeeds after a local sign-out
- [ ] Success event in sign-in logs (checked Interactive *and* Interrupted events)
- [ ] Unassigned user denied with AADSTS50105

## Findings / troubleshooting notes
- <What actually happened. Any errors, prompts, or differences from the guide.>
- AADSTS50105 is an app-assignment problem. Resetting passwords or changing MFA does not fix it.

## Cleanup / state after lab
- App `SC300-Lab-SAML-Toolkit` and the Helpdesk assignment are kept as lab evidence.
- Temporary Cloud Application Administrator role: kept for Lab 2, then removed (see Lab 2).

## Skills demonstrated
SAML 2.0 federation · enterprise app (service principal) configuration · claims/NameID mapping ·
app assignment and access control · sign-in log analysis · least-privilege role management

## Redaction
Tenant IDs, object IDs, request/correlation IDs, IP addresses, full UPNs, and Toolkit connection URLs are blurred in all screenshots.
