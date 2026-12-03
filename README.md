# IT Operations Runbooks

Standard operating procedures for a small-to-mid-size IT team running Microsoft 365, Entra ID, Intune, Okta and Jamf. Each one is written so a technician on their second week, or an on-call engineer at 2 AM, can follow it without having to ask anyone.

I've written SOPs like these for helpdesk teams and client companies throughout my career, including the onboarding SOPs that got visiting engineers working on day one at an automotive company's US headquarters. These are generic, sanitized versions: no client names, tenants or internal details.

| Runbook | Use it when |
|---|---|
| [User offboarding](runbooks/user-offboarding.md) | Anyone leaves, voluntarily or not |
| [Device enrollment: Windows and macOS](runbooks/device-enrollment.md) | A new or reassigned laptop goes to a user |
| [Major incident response](runbooks/major-incident-response.md) | An outage or security event affects many users or a critical system |
| [Monthly access review](runbooks/monthly-access-review.md) | First business day of each month |
| [Root cause analysis template](templates/root-cause-analysis.md) | Within 5 business days of a major incident |

## How these are written

- **Checklists, not essays.** Every step is a checkbox a technician can tick in the ticket.
- **Verification is a step.** Each runbook ends with how to prove it worked.
- **Order matters and is explained.** For example, sessions are revoked before groups are removed, because removing groups doesn't sign anyone out.
- **Every runbook has an owner and a revision history,** so a stale procedure is visible.

Related tools: [m365-onboarding-automation](https://github.com/nicolereidportfolio/m365-onboarding-automation) and [access-audit-toolkit](https://github.com/nicolereidportfolio/access-audit-toolkit).
