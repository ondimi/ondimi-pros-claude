---
name: team
description: See and manage the business's team in onDimi Pros, who is licensed or certified, and put a technician on an appointment. Use when the owner asks "who's on my team?", "add Mike as a technician", "invite Sara to the office", "change Ben's number", "make Sara office instead", "remove Tom", "put Ben on the Garcia job", "who is certified?", "update Jake's license", or "do installs need a certified technician?".
---

# The team

The team is the owner, the office staff and the technicians. The owner
manages it. Office staff work with customers and appointments; a technician
sees only the appointments assigned to them.

## Before you start

Call `business_profile` once for `your_role` and `technicians` (the
technicians' names). Only the owner manages the team. The owner and the
office can both keep licenses and certification up to date.

## Steps

1. Call `team_list` (no arguments). Each member has a `name`, `email`,
   `mobile`, `role` (owner, office or technician) and `certified`,
   `license_number`, `license_expires_on` and `license_expired`. Members
   are picked by their email. When the user names someone ("remove Tom"), find them in the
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
6. **Who is certified.** Call `certification` (no arguments). It returns
   `jobs_need_certified_technician` (on or off), `for_services` (the
   services it covers; an empty list means every job), the business's
   `services`, and `members`, each with `name`, `role`, `certified`,
   `license_number`, `license_expires_on` and `license_expired`. Only the
   owner sees team emails: for the owner each member also has `email`.
   Say who is certified, and name any license that has expired or expires
   within a month.
7. **Update someone's license.** Find the person in the list from step 6
   and say their name back exactly as listed. Read back what will be saved
   (certified yes or no, the license number, the expiry date with its
   weekday) and get a yes. Then `certification_manage` with `action=member`,
   `name` (the name exactly as the list shows it) and only what changes:
   `certified`, `license_number` or `license_expires_on` (YYYY-MM-DD). Empty
   text clears a license number or an expiry date. A license number has
   only letters, digits, spaces and - / . # in it.
8. **Jobs that need a certified technician.** Read back the setting as it
   will be ("Installs and Repairs need a certified technician") and get a
   yes, then `certification_manage` with `action=jobs_rule`, `required`
   true or false and, when only some services need it, `services` spelled
   as in the `services` list. An empty `services` list means every job.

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
- **Certification is a record for now.** It is shown to the team; booking
  and the technicians offered to customers stay as they are. Do not tell
  the user that it keeps anyone off a job. A service that is not on the
  services list is refused: show the list and ask. `person_not_found`
  means no one on the team has that name; the message lists the names.
  `member_needed` means the change needs the person's `name`.
  `name_ambiguous` means two team members share that name: only the owner
  can make the change, with the person's `email` in place of `name`.
  `email_lookup_not_allowed` means an office user gave an email: use the
  name. A date not written YYYY-MM-DD is refused (`bad_date`).
- **A technician with jobs on the calendar.** Before removing one, show what
  they are assigned with the `schedule` skill (the `technician` filter), so
  the owner can reassign first.

## Never

- Invite, change or remove anyone without the owner's yes to the exact
  person and role.
- Guess an email address or a phone number for a new team member.
- Pick a technician for a job yourself when more than one could take it.
- Change anyone's license or certification without a yes to the exact
  person and values, or make up a license number or expiry date.
