# Major incident response

| | |
|---|---|
| Owner | Service Delivery Manager |
| Trigger | A P1: a critical system is down, many users are affected, or a security event is suspected |
| Roles | Incident lead, technical lead, communications lead (one person can hold two roles on a small team) |

## The first 15 minutes

- [ ] **Declare the incident** and open a P1 ticket. Name the incident lead.
- [ ] **Open a bridge** (Teams or Zoom) and a single chat channel. All updates go there.
- [ ] **Write a one-line impact statement:** what is broken, who is affected, since when.
      *Example: "Users at all sites can't sign in to the EHR since 8:40 AM. Phones and email are working."*
- [ ] **Send the first notice** to affected users and leadership using the template below, even if you know nothing else yet.
- [ ] **If security is a possibility** (unusual sign-ins, ransomware note, data leaving the network): bring in the security contact now and don't wipe or reboot anything until they say so. Evidence matters.

## While working the incident

- [ ] Technical lead works the problem; the incident lead keeps everyone else off their back.
- [ ] **Keep a timeline in the ticket:** time, what was seen, what was done, by whom.
- [ ] **Update stakeholders on a fixed schedule** (every 30 minutes for a P1), even if the update is "no change."
- [ ] **Check recent changes first.** Most outages follow a change. Review the change log for the last 72 hours.
- [ ] **Contact the vendor** early if the system is theirs. Get a case number into the timeline.
- [ ] **Prefer restoring service over finding the cause.** Rolling back a change is a fix; the root cause can wait for the review.

## Resolution

- [ ] Confirm with two or three affected users that service is back.
- [ ] Send the resolution notice.
- [ ] Keep the ticket open as "monitoring" for a set period (usually 24 hours).
- [ ] Schedule the root cause review within 5 business days using the [RCA template](../templates/root-cause-analysis.md).

## Communication templates

**First notice**
> **[Investigating] [System] issue.** Since [time], [who] can't [do what]. We're working on it and will update you by [time + 30 min]. Workaround: [if any].

**Update**
> **[Update] [System] issue.** [What we know now.] [What we're doing.] Next update by [time].

**Resolved**
> **[Resolved] [System] issue.** Service was restored at [time]. Cause: [one plain sentence]. If you still have trouble, contact the helpdesk at [contact]. We'll share a full review by [date].

Write for the people affected, not for IT. Say what they can and can't do and when they'll hear from you next.

## Revision history

| Date | Change |
|---|---|
| 2026-12 | Published |
