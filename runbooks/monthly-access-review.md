# Monthly access review

| | |
|---|---|
| Owner | IT Operations, with sign-off from the IT lead |
| When | First business day of each month |
| Why | Least privilege, and audit evidence for HIPAA, SOC 2 and client security reviews |
| Tool | [access-audit-toolkit](https://github.com/nicolereidportfolio/access-audit-toolkit) |

## Steps

- [ ] **Pull the exports** into a dated folder:
  - HR roster from the HRIS (active, on leave, terminated in the last 90 days)
  - Entra ID users with last sign-in and MFA status
  - Entra ID privileged role assignments
  - Okta users
- [ ] **Update the two reference lists** if anything changed last month: approved admins and registered service accounts.
- [ ] **Run the audit:**
      `python access_audit.py --data exports/2026-12 --out reports`
- [ ] **High findings:** open a ticket for each one the same day. Terminated users still enabled are fixed immediately using the [offboarding runbook](user-offboarding.md).
- [ ] **Medium findings:** email the manager or account owner. They have 5 business days to confirm the account is needed; otherwise it is disabled.
- [ ] **Low findings:** fix in the normal queue (department corrections, unused accounts).
- [ ] **Sign and file the report** with the month's change records.

## What "done" looks like

- Every High finding has a closed ticket.
- Every Medium finding has a manager's confirmation or a disabled account.
- The signed report is filed where an auditor would look for it.
- Anything that showed up two months running is raised as a process problem. A repeat finding usually means a gap in offboarding or in how admin rights are granted.

## Revision history

| Date | Change |
|---|---|
| 2026-12 | Published |
