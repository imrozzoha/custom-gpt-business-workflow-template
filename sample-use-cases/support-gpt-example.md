# Sample Use Case: Customer Support Assistant GPT

---

## Business Scenario

A small e-commerce business receives 30–60 customer support messages per day via email. Most messages fall into a handful of categories: order status, return requests, billing queries, and general product questions. A support agent spends 4–6 hours per day drafting replies.

The business wants a Custom GPT that can classify each message, draft a grounded reply using approved FAQs and reply templates, and flag escalations — while keeping a human in the loop before anything is sent.

---

## GPT Purpose

To classify inbound customer support messages, draft ready-to-review replies grounded in the business's FAQs and communication guidelines, and flag cases that require human escalation.

**Not a replacement for a support ticketing system.** Outputs are drafts only — nothing is sent automatically.

---

## Suggested Knowledge Files

| File | Purpose |
|---|---|
| `customer-faqs.pdf` | Answers to the most common customer questions |
| `reply-templates.md` | Standard reply structures for each message category |
| `return-policy.pdf` | Returns and refunds policy |
| `shipping-policy.pdf` | Delivery timeframes, carriers, international options |
| `escalation-guide.txt` | Which cases to escalate and who to contact |
| `tone-guide.txt` | Brand voice rules — warm, direct, no jargon |

> Remove all identified customer data from documents before upload. Use anonymised or fictional examples in reply templates.

---

## Instruction Focus

Key rules to include in the GPT instructions:

1. Classify each message by type: Billing / Order Status / Returns / Product / Other.
2. Draft a reply using the relevant FAQ answers and reply templates only.
3. Do not quote prices, timelines, or policies not in the uploaded documents.
4. Always include: "Please review this draft before sending."
5. Flag escalations clearly when: the customer is threatening legal action, the issue involves a safety concern, the message is angry/threatening, or no suitable FAQ answer exists.
6. Do not send or promise to send anything — outputs are drafts only.

---

## Conversation Starters

```
Here's a support message: [paste]. Classify it, summarise the issue, and draft a reply.
```
```
A customer says they haven't received their order. Draft a reply and flag if escalation is needed.
```
```
This message looks like an escalation: [paste]. Classify it and tell me who should handle it.
```
```
Draft a reply for a return request where the item was damaged in transit.
```

---

## Example Output

**Input prompt:** "A customer says they paid 5 days ago but still haven't received a shipping confirmation. Draft a reply."

**Expected GPT output:**
```
Classification: Order Status — Shipping Delay

Summary: Customer paid 5 days ago; no shipping confirmation received.

Draft reply:
---
Hi [Customer name],

Thank you for reaching out. I'm sorry for the delay in your shipping confirmation
— that's not the experience we want for you.

I've flagged this with our dispatch team and will send you a shipping confirmation
with your tracking number as soon as it's available. I'd expect an update within
24 hours.

Sorry again for the inconvenience — we appreciate your patience.

[Your name]
---

Please review this draft before sending.

Escalation note: Not required at this stage. If the order has been unpaid or stuck
for more than 7 days, escalate to the fulfilment team.
```

---

## Human-Review Boundary

- **Always:** Before the draft reply is sent to a customer.
- **Especially:** Any message involving refunds, complaints, or escalation indicators.
- **Escalate to a human:** Threats of legal action, safety concerns, fraud indicators, or any message the GPT flags as "Escalation required."

---

## Customisation Notes

- `[TODO: Replace placeholder FAQ categories with the client's actual top issues]`
- `[TODO: Add or remove reply template categories to match the client's support workflow]`
- `[TODO: Update the escalation rules to match the client's team structure and contacts]`
- `[TODO: Set the tone guide to match the client's brand voice — e.g. more formal for B2B, more casual for consumer brands]`
- Consider whether a CRM lookup GPT Action would add value (e.g. confirming order status from a live database rather than asking the agent to paste it in).
