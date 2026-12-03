---
name: billing-and-number
description: Check the business's onDimi Pros subscription and its own phone number for texts and calls, without changing either. Use when the owner asks "is my subscription active?", "when does my free period end?", "is a card on file?", "why is the Office locked?", "how many technicians can I have?", "what's my business number?", "is my number ready?", or "why can't we text customers yet?".
---

# Subscription and business number

Two things the owner may want to check: the business's onDimi subscription
(is it active, when the free months end, is the Office locked) and the
business's own phone number that texts and calls its customers. Both are
read only here. Anything that costs money happens in the Office app, never
in this chat.

## Before you start

Call `business_profile` once for `your_role` and `texting`. Only the owner
can see the subscription. The owner and the office can see the business
number.

## Steps

1. **The subscription.** Call `subscription_status` (no arguments).
   - `has_subscription` false: the business has no paid subscription and
     nothing is charged. Pass on `note`.
   - Otherwise say `name` and `state` in plain words: free (in the free
     months), active, ending (it was cancelled and stops on `ends_on`),
     past_due (the last payment did not go through), paused or canceled.
   - In the free months, say the date they end from `free_ends_on` (the
     first charge date) with its weekday, and how many days are left
     (`free_days_left`). `free_ends_on` is null unless the state is free.
     Say the date of the next charge from `next_charge_on` when there is
     one, with no amount.
   - Say whether a card is on file (`card_on_file`) and how many
     technicians are used out of how many allowed (`technicians`: `used`
     and `max`).
   - `locked` true means the team can't use the Office until the
     subscription is fixed. Pass on `lock_reason`.
   - For anything to do about it (add or change a card, choose another
     option, cancel, unlock the Office), send the owner to `manage_at`:
     Office > Billing in the onDimi Pros app.
2. **The business number.** Call `business_number` (no arguments). Say the
   `status` in plain words:
   - ready: the number is `number`, and customers get texts and calls from
     it. On every phone call, onDimi's assistant says at the start that it
     is the AI assistant for the business and that the call may be
     transcribed. When it calls a customer, it first asks for them by name,
     then says it.
   - setting_up: onDimi is still getting `number` ready. Texts can't go out
     yet; there is nothing to do but wait.
   - failed: setting the number up did not finish. The owner can try again
     in Office > Your business number, or write to support@ondimi.com.
   - none: the business has no number yet. Getting one costs money and is
     done by the owner in Office > Your business number (`manage_at`). Say
     the area code given at sign-up (`area_code`) when there is one.
3. If `texting.status` in `business_profile` is "being set up" while the
   number is ready, onDimi is still registering the number for texting: no
   text can go out yet, and there is nothing to change here.

## Watch for

- **Locked Office.** When any tool says the Office is locked, an owner can
  call `subscription_status` to see why; office staff and technicians need
  the owner. Do not try other tools to get around it.
- **Dates.** Say every date with its weekday, read from `calendar` in
  `business_profile` when it is in the next three weeks.
- **Not the owner.** If the tool says the user's role can't do this, say the
  subscription is for the business owner to check.

## Never

- State a price, an amount charged or a cost for a number. Send the owner to
  Office > Billing or Office > Your business number instead.
- Offer to add a card, change, cancel or pay for the subscription, or buy,
  pick or retry a number here. None of that is possible in this chat.
- Promise when a number or texting will be ready.
- Guess the subscription state or the number when a tool did not return it.
