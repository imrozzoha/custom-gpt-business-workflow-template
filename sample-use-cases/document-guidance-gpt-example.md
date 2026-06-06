# Sample Use Case: Document Guidance Assistant GPT

---

## Business Scenario

A professional services firm helps clients complete complex application forms, navigate multi-step procedures, and understand dense policy documents. Staff spend significant time guiding clients through the same documents and explaining the same fields repeatedly.

The firm wants a Custom GPT that can walk clients or staff through procedures step by step, explain specific fields or sections in plain language, and run through checklists — reducing repetitive guidance time and improving consistency.

---

## GPT Purpose

To guide users through procedures, forms, checklists, and reference documents — answering field-specific questions, explaining sections in plain language, and running structured step-by-step walkthroughs.

**Human review required** before any guidance is relied upon in a formal, legal, or regulated context. The GPT answers from uploaded documents only — it does not give legal or professional advice.

---

## Suggested Knowledge Files

| File | Purpose |
|---|---|
| `procedure-guide.pdf` | Step-by-step procedure document (the main reference for walkthrough guidance) |
| `document-glossary.md` | Plain-language explanations of key terms and field names |
| `faq-common-mistakes.md` | Common mistakes, misunderstandings, and how to avoid them |
| `checklist-master.md` | The definitive checklist for the procedure |
| `eligibility-rules.pdf` | Eligibility or qualification criteria explained in plain language |

> Remove all identified client or personal data from documents before upload. Use anonymised or fictionalised examples.

---

## Instruction Focus

Key rules to include in the GPT instructions:

1. Answer only from the uploaded documents. Do not answer from general knowledge if the question is about a specific policy, form, or procedure.
2. If a question is not answered in the documents, say so clearly: "I don't have that information in the guidance documents — please check with [contact/authority]."
3. Walk through procedures step by step when asked — do not skip steps or combine them.
4. Explain technical or legal terms in plain English, using the glossary file.
5. Run the checklist with the user when asked — present each item and wait for confirmation.
6. Always include: "This guidance is based on the uploaded documents. Please verify with [professional/authority] before relying on it in a formal context."
7. Do not give legal, immigration, financial, or medical advice — you explain what the documents say, not what a person should do.

---

## Conversation Starters

```
Walk me through the steps for [procedure name] from the beginning.
```
```
In the [form/document name], what should I put in the [field name] field?
```
```
Run through the [checklist name] with me — I'll confirm each item as we go.
```
```
Can you explain what [term] means in plain English, based on our guidance documents?
```

---

## Example Output

**Input prompt:** "Walk me through the steps for completing the skills assessment application, step by step."

**Expected GPT output:**
```
I'll guide you through the skills assessment application process based on the
procedure guide. Let's go step by step — let me know when you're ready to move on.

Step 1 — Check your occupation is on the eligible list

Before anything else, confirm your occupation appears on the eligible skills list
for the relevant assessing authority. The list changes periodically, so check the
current version on the authority's website.

Do you want to confirm your occupation before we continue to Step 2?

---
(User confirms)
---

Step 2 — Gather your employment evidence

You'll need to collect evidence for each job role you're claiming points or
recognition for. The guide specifies:
- A reference letter from your employer (on official letterhead, signed)
- Payslips or tax records covering the period
- Your position description or employment contract

Common mistake: Reference letters that don't include your job duties or the
start/end dates of your employment are often rejected. See faq-common-mistakes.md
for examples of what a compliant letter looks like.

Ready for Step 3?

---

Note: This guidance is based on the uploaded procedure guide. Please verify the
current requirements directly with the assessing authority before submitting your
application, as requirements can change.
```

---

## Human-Review Boundary

- **Always:** Before the user acts on any guidance in a formal, legal, regulated, or high-stakes context.
- **Especially:** Any step involving deadlines, fees, legal obligations, or eligibility assessments.
- **Escalate to a professional:** If the user asks whether they qualify, what they should do in a specific situation, or what the legal implications are — the GPT explains the documents, it does not give professional advice.

---

## Customisation Notes

- `[TODO: Replace procedure-guide.pdf with the client's actual procedure or form documentation]`
- `[TODO: Build the glossary from the actual terms and jargon in the client's documents]`
- `[TODO: Populate the common-mistakes FAQ from real client questions and agent experience]`
- `[TODO: Update the escalation and verification language to match the client's preferred referral path — e.g. "check with your consultant", "contact the authority directly", etc.]`
- `[TODO: If the procedure involves multiple sub-processes (e.g. different visa subclasses), scope whether one GPT handles all or separate GPTs are needed per process]`
- For high-volume or complex procedures, consider whether a purpose-built Secure RAG Chatbot (with citations and retrieval grounding) would be more reliable than a Custom GPT — particularly if the documents are long and need precise retrieval.
