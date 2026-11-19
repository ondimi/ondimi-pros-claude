---
name: team
description: See and manage the business's team in onDimi Pros, and put a technician on an appointment. Use when the owner asks "who's on my team?", "add Mike as a technician", "invite Sara to the office", "change Ben's number", "make Sara office instead", "remove Tom", or "put Ben on the Garcia job".
---

# The team

The team is the owner, the office staff and the technicians. The owner
manages it. Office staff work with customers and appointments; a technician
sees only the appointments assigned to them.

## Before you start

Call `business_profile` once for `your_role` and `technicians` (the
technicians' names). Only the owner manages the team.

## Steps

1. Call `team_list` (no arguments). Each member has a `name`, `email`,
   `mobile` and `role` (owner, office or technician). Members are picked by
   their email. When the user names someone ("remove Tom"), find them in the
   list and say the name and email back before changing anything.
2. **Invite someone.** Ask for the first and last name, the email, the
   mobile and the role: office or technician. Read it back and get a yes,
   because the person is emailed an invitation to set a password. Then
   `team_manage` with `action=add`, `email`, `first_name`, `last_name`,
   `mobile` and `role`.
3. **Change someone.** Read the change back, get a yes, then `team_manage`
   with `action=edit`, the member's `email`, and only what changes:
   `first_name`, `last_name`, `mobile` or `role`.
4. **Remove someone.** Say what it means: their sign-in stops, any AI
   assistant they connected is disconnected, and the appointments they were
   assigned are left with no technician. After a clear yes, `team_manage`
   with `action=remove` and `email`. Then offer to reassign their
   appointments.
5. **Put a technician on an appointment.** Find the customer
   (`customers_find` with `search`: the last name alone first), then
   `appointment_update` with `customer_id`, `action=assign_technician` and
   `technician` set to the technician's name, as listed in `technicians`.
   Use "" as the name to take the technician off. This sends the customer
   nothing.

## Watch for

- **Which technician.** With more than one technician and none named, ask by
  name: "Ben or Mike?" If `appointment_update` refuses the name
  (`technician_not_found`, `technician_ambiguous`), the message lists the
  names. A first name that several technicians share is never picked for
  you: use the full name. If two technicians have the same full name, change
  one of the names first (step 3), then use that name.
- **What the owner cannot do here:** edit or remove their own account, make
  someone else an owner, or use an email that another account already has.
  The tool refuses each with a plain reason; pass it on.
- **Not the owner.** Managing the team is for the owner. If the tool says
  the user's role can't do this, say it needs the business owner.
- **A technician with jobs on the calendar.** Before removing one, show what
  they are assigned with the `schedule` skill (the `technician` filter), so
  the owner can reassign first.

## Never

- Invite, change or remove anyone without the owner's yes to the exact
  person and role.
- Guess an email address or a phone number for a new team member.
- Pick a technician for a job yourself when more than one could take it.
