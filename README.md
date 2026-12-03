# onDimi Pros for Claude

Run your home-service office by talking to Claude. onDimi Pros texts your own
customers to confirm their appointment, remind them before it and move it
when plans change, and hands your office the short list of customers who need
a person. This plugin connects Claude to your onDimi Pros business and
teaches Claude how your office works, so it books the right customer on the
right day the first time.

It is for the people who run the business: the owner, the office staff and
the technicians. HVAC first; it works the same for any trade that books
appointments at a customer's home.

## What you can ask

- "What's on the schedule today?" or "Who hasn't confirmed for tomorrow?":
  the appointments in time order, with counts that match the list.
- "Book Mrs. Garcia for a tune-up Friday at 2 with Mike": Claude finds the
  customer, says the date back with its weekday, and books it after you say
  yes. The customer gets a text with the time.
- "Move the Johnson appointment to Tuesday morning": Claude offers the times
  that are free, and asks whether to tell the customer or change it quietly.
- "What needs the office?": who is waiting on you, why, and what they asked
  for, urgent first.
- "Add that we don't service window units": your customers get that answer
  from then on.
- "Add a duct cleaning service, 90 minutes": Claude reads it back and adds
  it after you say yes.
- "Who on the team is certified?" or "Update Jake's license, it expires
  March 31."
- The owner: "Is my subscription active? When do my free months end?" or
  "Is my business number ready?" Claude tells you where they stand; paying
  and getting a number are done in the onDimi Pros app (Office > Billing
  and Office > Your business number), never in Claude.
- A technician: "What's my day look like?", "Add a note to the Garcia job",
  "I'm done at the Johnsons".

## Phone calls say who is calling

onDimi contacts only the customers saved in your own business, each about
their own appointment, and only in the ways that customer allows (text,
email or phone call). On every phone call, onDimi's assistant says at the
start that it is the AI assistant for your business and that the call may be
transcribed. When it calls a customer, it first asks for them by name, then
says it.

## Getting started

1. Add the plugin, then connect **onDimi Pros** from the plugin's Connectors
   tab.
2. Sign in with your onDimi Pros account (the email and password you use at
   app.ondimi.com). New to onDimi Pros? Sign up first at
   app.ondimi.com/pros/signup.
3. Ask Claude "Let's set up my business." Claude goes through your business
   info, scheduling rules, messaging hours and the topics your customers get
   answers from. Nothing is sent to a customer at the moment of a change;
   changing messaging hours or scheduling rules changes when and what
   customers are sent later.

## What's included

- **Connector:** `https://api.ondimi.com/pros/mcp`, the onDimi Pros tools
  (your business, customers, appointments, the Needs office list, the team
  and their licenses, services, what your customers are told, and the
  status of your subscription and business number). The owner's tool list
  has 30 tools, the office's 21 and a technician's 3.
- **Skills:** getting started, booking an appointment, moving or cancelling
  one, the schedule, the Needs office list, customers, the team (with
  licenses and certification), services, the subscription and business
  number, what your customers are told, and a technician's own schedule.
- **Commands:** `/ondimi-pros:setup`, `/ondimi-pros:today`,
  `/ondimi-pros:book`, `/ondimi-pros:needs-office`,
  `/ondimi-pros:account`.

## Data and privacy

The plugin itself stores nothing and runs no code on your computer; it is
instructions plus a connector entry.

- **What is sent, and where.** When you use the connector, Claude sends your
  requests to onDimi at `api.ondimi.com` over HTTPS, signed in as you. onDimi
  sends back your own business's data: business info and rules, customer
  names, phone numbers, emails and addresses, appointments, notes, and the
  texts between your business and your customers. That data becomes part of
  your conversation with Claude.
- **One business only.** A connection can see only the business you signed
  in to, and only what your role allows. An owner can use everything, the
  office works with customers and appointments, and a technician sees only
  the appointments assigned to them.
- **Claude asks before it books, moves, cancels or texts.** onDimi tells
  every connected assistant to read a booking, a move, a cancellation or a
  text back to you first, and this plugin's skills spell that out step by
  step, with the full date and its weekday. onDimi itself turns down a
  booking whose date and weekday do not match. A booking or a text reaches a
  real customer, so read what Claude says back before you say yes.
- **How to disconnect.** Remove the connector under Customize → Connectors in
  Claude at any time. Changing your onDimi password also disconnects every
  assistant you connected, and so does being removed from the team.

onDimi's [Privacy Policy](https://pros.ondimi.com/privacy/) and
[Terms](https://pros.ondimi.com/terms/) apply.

## For maintainers

The `skills/` folder is kept byte-identical to the one in the ChatGPT plugin
(`ondimi-pros-chatgpt`), which also holds the checker. After any change run
it on this plugin too:

```
python ../ondimi-pros-chatgpt/scripts/check_skills.py skills commands
diff -r skills ../ondimi-pros-chatgpt/skills
claude plugin validate .
```

## Changes

- **1.1.0** (2 December 2026): for the six new onDimi Pros tools. The team
  skill now covers licenses and certification; a new services skill adds,
  changes and removes services; a new billing-and-number skill and the
  `/ondimi-pros:account` command check the subscription and the business
  number, read only. Nothing that costs money can be done from Claude.
  A team member's license is changed by their name as the certification
  list shows it (only the owner sees team emails), and the README, the
  plugin description and the skills that cover calls say how a phone call
  opens.
- **1.0.0**: first release.

## Support

Email [support@ondimi.com](mailto:support@ondimi.com), call 469-927-6386
(Monday to Friday, 9 AM to 5 PM Central), or go to
[pros.ondimi.com/contact](https://pros.ondimi.com/contact/). onDimi is in
Little Elm, Texas.
