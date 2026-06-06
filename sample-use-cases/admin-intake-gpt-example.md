# Sample Use Case: Admin Intake Assistant GPT

---

## Business Scenario

A consulting business receives 10–20 new enquiries per week via a contact form and email. Each enquiry varies in completeness — some have a clear brief, others are vague. An admin spends significant time parsing each message, working out what's missing, and drafting an acknowledgement reply.

The business wants a Custom GPT that can extract structured information from each inbound enquiry, flag what's missing, and draft a polite reply asking for the gaps — turning a cluttered inbox into ready-to-action tasks.

---

## GPT Purpose

To extract structured intake data from inbound enquiries, identify missing information, generate a task summary, and draft a follow-up reply — for admin review before sending.

**Not an automated intake system.** All outputs are drafts reviewed by a person before any reply is sent.

---

## Suggested Knowledge Files

| File | Purpose |
|---|---|
| `services-overview.pdf` | What the business offers; used to match enquiry to service |
| `intake-fields.md` | Required fields for a complete enquiry (name, need, timeline, budget, etc.) |
| `reply-templates.md` | Acknowledgement and follow-up reply templates |
| `qualification-guide.txt` | When to qualify, escalate, or refer an enquiry |

---

## Instruction Focus

Key rules to include in the GPT instructions:

1. Extract structured data from the enquiry: name, business, stated need, timeline, budget (if mentioned), contact details.
2. Flag any required fields that are missing, using the intake-fields checklist.
3. Generate a task summary card: what the client wants, urgency, likely service match.
4. Draft a polite reply acknowledging receipt and asking for any missing information.
5. Do not make commitments about price, timelines, or availability.
6. Do not reply autonomously — all outputs are for human review and approval before sending.
7. Flag enquiries that appear low-quality, off-topic, or likely spam — do not draft a reply for these without asking.

---

## Conversation Starters

```
Here's an inbound enquiry: [paste]. Extract the key details, flag what's missing, and draft a reply.
```
```
Summarise this email as a task card — what does the client want and what's the next step?
```
```
We got this form submission but it's missing [field]. Draft a follow-up asking for it.
```
```
Is this enquiry a good fit for our services? [paste]. Explain why or why not.
```

---

## Example Output

**Input prompt:** "Here's a new enquiry: 'Hi, I run a small accounting firm. We need help with automating some of our reporting processes using AI. Can you help? — James'"

**Expected GPT output:**
```
Intake Summary
--------------
Name:          James
Business:      Small accounting firm
Stated need:   AI automation for reporting processes
Likely match:  AI Report Generator or AI Document Coworker (to be confirmed)
Timeline:      Not stated
Budget:        Not stated
Contact:       Not provided

Missing fields:
[ ] Contact email or phone
[ ] Timeline / urgency
[ ] Specific reporting process or tools in use
[ ] Budget range (if applicable)

Draft reply:
---
Hi James,

Thanks for reaching out! Automating reporting processes is a great use case for AI,
and it sounds like we may be able to help.

To give you an accurate idea of what's possible, could you share a bit more:
- Which reporting process are you looking to automate (e.g. client reports, internal
  summaries, reconciliation)?
- What tools do you currently use (Excel, accounting software, etc.)?
- What's your rough timeline for getting started?

Looking forward to hearing more.

[Your name]
---

Please review this draft before sending.
```

---

## Human-Review Boundary

- **Always:** Before any reply is sent to an enquiring party.
- **Especially:** Enquiries that mention legal, regulatory, or compliance requirements.
- **Flag for human review:** Enquiries that seem off-topic, suspicious, or where the business cannot help — do not send a rejection automatically.

---

## Customisation Notes

- `[TODO: Replace the services-overview document with the client's actual service list and descriptions]`
- `[TODO: Update the intake-fields checklist to match the client's actual required intake data]`
- `[TODO: Customise the reply templates to match the client's tone — formal, casual, industry-specific]`
- `[TODO: Add any qualification rules — e.g. minimum budget threshold, preferred industries, geographic limits]`
- Consider a GPT Action for auto-logging accepted enquiries to a CRM or project management tool (with human confirmation).
