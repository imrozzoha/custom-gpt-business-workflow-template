# Conversation Starters

Pre-built prompt examples for each Custom GPT workflow type. These are designed to be configured as the four visible starter buttons in a Custom GPT, and to be shared with users in the handover guide.

Adapt the wording to match the client's specific tone and workflow before configuring.

---

## 1. Support Assistant GPT

> **Use case:** Drafts customer replies from FAQs and support rules. Human reviews and sends.

**Starter 1 — New message triage**
```
Here's a customer message: [paste message]. Classify the issue type, summarise the problem, and draft a reply.
```

**Starter 2 — FAQ lookup**
```
A customer is asking about [topic]. What should I tell them based on our FAQs?
```

**Starter 3 — Escalation check**
```
Would this message need escalation? [paste message]. Tell me what type and who should handle it.
```

**Starter 4 — Tone review**
```
Draft an apology reply for a customer who has been waiting longer than expected for a resolution.
```

---

## 2. Admin Intake Assistant GPT

> **Use case:** Extracts structured data from enquiries and drafts acknowledgement replies.

**Starter 1 — Parse an enquiry**
```
Here's an inbound enquiry: [paste text]. Extract the key details, flag what's missing, and draft a reply asking for the gaps.
```

**Starter 2 — Missing info follow-up**
```
We received this form submission but it's missing [field]. Draft a polite follow-up asking for it.
```

**Starter 3 — Task summary**
```
Summarise this email as a task card: what does the client want, what's the urgency, and what's the next step?
```

**Starter 4 — Route to service**
```
This enquiry came in: [paste]. Which of our services is the best match? Explain why.
```

---

## 3. Recruiter Assistant GPT

> **Use case:** Screens candidates, drafts outreach, and prepares comparison summaries against a role brief.

**Starter 1 — Resume screen**
```
Here's the job description: [paste JD]. Here's a candidate's CV: [paste CV]. Score their fit, list key strengths and gaps.
```

**Starter 2 — Outreach draft**
```
Draft a brief outreach message to a candidate shortlisted for [role]. Keep it professional and specific to the role.
```

**Starter 3 — Interview prep**
```
Based on this JD [paste JD], suggest five structured interview questions focused on [skill area].
```

**Starter 4 — Candidate summary**
```
Summarise this CV [paste CV] in five bullet points for a hiring manager who needs a quick read.
```

---

## 4. Content Assistant GPT

> **Use case:** Generates on-brand posts, blogs, and emails from a short brief. Human reviews before publishing.

**Starter 1 — LinkedIn post**
```
Write a LinkedIn post about [topic]. Audience: [audience]. Tone: [tone]. Goal: [goal — e.g. awareness, CTA, thought leadership]. Max 150 words.
```

**Starter 2 — Email draft**
```
Draft a short email for [audience] about [topic]. Include a single clear CTA: [CTA text]. Keep it under 100 words.
```

**Starter 3 — Blog outline**
```
Create a structured blog outline on [topic] for [audience]. Include: headline, intro hook, 4–5 section headings, and a conclusion CTA.
```

**Starter 4 — Variation set**
```
Give me three variations of this caption/headline for A/B testing: [paste original]. Each should take a different angle.
```

---

## 5. Internal Knowledge Assistant GPT

> **Use case:** Answers staff questions from uploaded policies, manuals, and SOPs.

**Starter 1 — Policy lookup**
```
What does our [policy name] say about [specific topic]?
```

**Starter 2 — Process walkthrough**
```
Walk me through the steps for [process name] according to our documentation.
```

**Starter 3 — Document search**
```
Is there anything in our uploaded documents about [topic]? If so, summarise it.
```

**Starter 4 — Gap flag**
```
I'm looking for guidance on [topic] but can't find it in our docs. Can you confirm whether it's covered?
```

---

## 6. Document Guidance Assistant GPT

> **Use case:** Guides users through procedures, forms, checklists, and reference documents.

**Starter 1 — Step-by-step guidance**
```
Walk me through how to complete [document/form/process] step by step.
```

**Starter 2 — Field explanation**
```
In the [document name], what should I put in the [field name] field?
```

**Starter 3 — Checklist run**
```
Run through the [checklist name] with me. I'll confirm each item as we go.
```

**Starter 4 — Comparison**
```
What's the difference between [option A] and [option B] in our [document/policy]?
```

---

## Configuration Tips

- **Choose four starters per GPT** — ChatGPT shows four buttons at the start of a conversation.
- **Make starters specific** — generic starters like "Help me" get less useful responses than task-specific ones.
- **Use the client's vocabulary** — if the client calls it "an enquiry form" not "a ticket", use their language.
- **Pair with instructions** — starters work best when the GPT's instructions explicitly handle the task the starter triggers.
- **Test each starter** before handover — run it and verify the output matches the expected behaviour.
