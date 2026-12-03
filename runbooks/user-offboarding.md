# User offboarding

| | |
|---|---|
| Owner | IT Operations |
| Trigger | HR offboarding ticket, or a call from HR for an involuntary exit |
| Time to complete | 30–45 minutes |
| Systems | Entra ID, Exchange Online, OneDrive, Intune, Okta, phone system |

## Timing

- **Voluntary exit:** start at the end of the person's last working day.
- **Involuntary exit:** HR tells IT the meeting time. Complete steps 1–4 while the meeting is happening, not after.

Do not delete the account. Deleting it loses mailbox and OneDrive data that the manager, legal or an auditor may need.

## Steps

### 1. Cut off access (do these first, in this order)

- [ ] **Block sign-in** in Entra ID: *Users > [user] > Edit properties > Settings > Account enabled: off.*
- [ ] **Revoke all sessions.** Blocking sign-in does not end sessions already open on phones and browsers.
      `Revoke-MgUserSignInSession -UserId user@company.com`
- [ ] **Reset the password** to a random value no one keeps.
- [ ] **Deactivate in Okta** (*Directory > People > [user] > More actions > Deactivate*). Apps with provisioning turned on are deprovisioned automatically; note any that aren't.
- [ ] **Remove MFA methods and registered devices** so the account can't be recovered through an old phone.

### 2. Preserve data

- [ ] **Convert the mailbox to a shared mailbox** (*Exchange admin center > Recipients > Mailboxes > [user] > Convert to shared*), and grant the manager access if HR approved it.
- [ ] **Set an automatic reply** naming who to contact instead.
- [ ] **Place a litigation hold** if HR or legal asks for one, or if the role is covered by a retention policy.
- [ ] **Give the manager access to OneDrive** if approved. Tell them when it will be deleted (30 days by default after the license is removed).

### 3. Remove access rights

- [ ] **Remove the user from all groups** except any the retention policy needs. Licenses assigned through groups go with them.
- [ ] **Remove any admin roles** (*Entra > Roles and administrators*). If there was one, note it in the ticket for the monthly access review.
- [ ] **Remove the user from shared mailboxes, Teams they own, and distribution lists.** Transfer Team ownership to the manager first.
- [ ] **Release the phone number** in the phone system and update call queues or IVR menus that pointed to the user.

### 4. Devices

- [ ] **Retire or wipe company devices in Intune** (*Devices > [device] > Retire* for personal phones, *Wipe* for company laptops once they are back).
- [ ] **Remove the user's Jamf assignment** for Macs and set the device to re-enroll on its next setup.
- [ ] **Arrange hardware return** with HR and update the asset register when it arrives.

### 5. Close out

- [ ] Confirm with HR that their side is complete.
- [ ] Attach a screenshot or command output for steps 1 and 3 to the ticket.
- [ ] Set a reminder to remove remaining licenses and close the shared mailbox at the end of the retention period.

## Verification

- [ ] Signing in as the user fails (test in a private browser window).
- [ ] The user does not appear as active in Okta.
- [ ] The user appears in no Entra groups except retention-related ones.
- [ ] The next monthly access review shows no finding for this user.

## Escalate if

- The user holds an admin role you can't remove: escalate to the IT lead before closing.
- HR reports that the user may be taking data or acting against the company: stop, don't tip them off, and call the IT lead and security contact.

## Revision history

| Date | Change |
|---|---|
| 2026-12 | Published |
