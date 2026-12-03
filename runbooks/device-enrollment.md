# Device enrollment: Windows and macOS

| | |
|---|---|
| Owner | IT Operations |
| Trigger | New hire, replacement or reassigned laptop |
| Goal | The user opens the box and signs in. Apps, policies and encryption arrive on their own. |
| Systems | Windows Autopilot and Intune; Apple Business Manager and Jamf Pro |

## Before the device ships

- [ ] **Confirm the user's account exists** and is in the right department group. Apps and policies follow group membership.
- [ ] **Record the serial number** in the asset register against the user.

### Windows (Autopilot)

- [ ] **Confirm the hardware hash is registered.** Devices bought through a partner usually are; check *Intune > Devices > Windows > Enrollment > Devices.* If not, capture it on the device:
      `Install-Script Get-WindowsAutopilotInfo; Get-WindowsAutopilotInfo -OutputFile hash.csv`
      and import the CSV.
- [ ] **Set the group tag** so the device lands in the right dynamic group and gets the right deployment profile.
- [ ] **Assign the user** to the device record (optional, but it personalizes the sign-in screen).
- [ ] **Check that the Enrollment Status Page** is set to block use until required apps install.

### macOS (Jamf)

- [ ] **Confirm the device is in Apple Business Manager** and assigned to the Jamf MDM server.
- [ ] **Confirm it falls in the right PreStage Enrollment** in Jamf, which sets the setup screens, admin account and enrollment package.
- [ ] **Assign the user** in the PreStage or inventory record so policies scoped to their department apply.

## At first sign-in

1. User connects to Wi-Fi and signs in with their work account.
2. The device enrolls, joins Entra ID (Windows) or Jamf (Mac), and installs required apps.
3. The user sets up MFA if they haven't already.

Expect 20–60 minutes depending on the app set and network speed. Tell the user this in advance so they don't think it's stuck.

## Verification

- [ ] Device shows **Compliant** in Intune, or **Managed** with a recent check-in in Jamf.
- [ ] **Encryption is on and the key is escrowed:** BitLocker key visible in Entra / Intune, FileVault key in Jamf.
- [ ] Required apps are installed (spot-check the line-of-business ones).
- [ ] The user can open email, Teams and one department app.
- [ ] Asset register updated to "Deployed" with the user's name and date.

## Common problems

| Symptom | Likely cause | Fix |
|---|---|---|
| Windows goes to a personal setup screen | Hash not registered or profile not assigned yet | Register the hash, wait for the profile to show "Assigned", reset the device |
| Enrollment Status Page stuck on apps | One required app failing to install | Check the app's install status in Intune; remove it from the blocking list if needed |
| Mac skips remote management screen | Not assigned to Jamf in Apple Business Manager | Assign it, then erase and restart setup |
| Mac shows enrolled but no policies | User or department not set in inventory | Fill in the inventory record and run `sudo jamf recon` |

## Revision history

| Date | Change |
|---|---|
| 2026-12 | Published |
