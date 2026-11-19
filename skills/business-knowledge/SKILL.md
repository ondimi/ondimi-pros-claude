---
name: business-knowledge
description: Keep what onDimi Pros tells customers about the business correct and current. Use when the owner says "add that we don't service window units", "our hours changed", "update the warranty wording", "what are customers being told about financing?", "what does the AI know about us?", or shares services, service area, policies or how to prepare for an appointment.
---

# What customers are told

When a customer texts a question, the AI answers from two places: the
business's topics and its business facts. Changing either changes what every
customer hears from that moment, so the owner sees the wording first.

## Steps

1. Call `knowledge_topics` (no arguments). Each topic has a `topic` name, a
   `summary` of what belongs in it, its `text`, and `main` (true for the
   business's main topics; fill those first).
2. Pick the topic the new fact belongs in, by its `summary`. Topics are
   edited here, not created or removed: when nothing fits exactly, put the
   fact in the closest topic under a clear heading.
3. Write the new text with the owner's exact facts: services, areas, hours,
   policies, how to prepare. Keep everything already in the topic that is
   still true, because the update replaces the whole `text` and the old text
   is not kept. Keep it short and factual; the AI quotes from it. A topic
   holds at most 1000 characters and 500 words.
4. Show the owner the text as it is now and as it will be, and get a yes.
5. Call `knowledge_topic_update` with `topic` (the topic's name) and `text`.
   Read back what was saved from the result.
6. For business facts, call `business_info`. It holds `business_name`,
   `phone`, `email`, the address, `website`, `business_hours`, `time_zone`,
   `language`, and the facts customers ask about that this business has:
   `service_area`, `membership_name`, `membership_price`,
   `membership_perks`, `financing_offer`, `warranty_terms`, `emergency_fee`,
   `review_link`, and whether the thank-you text after an appointment is on
   (`thank_you_text_on`). Change them with `business_info_update`, sending
   only the fields that change, after reading the change back.

## Before you start

- Call `business_profile` once for `your_role` and `business_name`. Only
  the owner can change topics and business facts; the office can read them.
  If a tool says the user's role can't do this, say it needs the owner.
- If the same fact appears in a topic and in the business facts (the hours,
  the warranty), update both so customers get one answer.

## Watch for

- **Prices, fees and promises.** Use the owner's exact numbers and wording.
  If a price or a fee is missing, ask for it or leave it out. Never fill one
  in, round it, or copy one from another business.
- **Topic not found.** If `knowledge_topic_update` answers `unknown_topic`,
  the message lists the topic names; pick from that list with the owner.
- **Too long.** Over 500 words, `knowledge_topic_update` answers
  `too_long`; over 1000 characters it is refused with a plain message.
  Nothing is saved either way: shorten it with the owner rather than cutting
  it yourself.
- **A fact this business does not have.** `business_info_update` refuses it
  (`not_available`) and saves nothing. Put the fact in a topic instead.
- **Something customers should hear now.** A topic only answers customers
  who ask. To tell one customer about a change, send a text with the
  `customers` skill.
- **When texts go out and when appointments can be booked** are not topics.
  They are the messaging hours and the scheduling rules; the
  `getting-started` skill covers both.

## Never

- Invent a price, a policy, a guarantee or a service the owner did not
  state.
- Put private notes about a particular customer in a topic or a business
  fact; any customer can be told what is in them.
- Save a change the owner has not seen in its final wording.
