# Handover Guide

This guide explains how to use, maintain, and govern your Custom GPT after handover. Read through it before your first session, and refer back whenever you update the GPT or onboard a new team member.

---

## 1. How to Use the GPT

### Opening the GPT
- Your Custom GPT is accessed through ChatGPT at: `[TODO: insert link or name of the GPT]`
- It is available to: `[TODO: describe who has access — e.g. "team members with a ChatGPT account linked to your organisation's workspace"]`

### Starting a session
1. Open the GPT using the link above.
2. Use one of the four conversation starters for the most common tasks, or type your request directly.
3. For best results, provide clear context: include the relevant message, document, or scenario in your prompt.
4. Review every output before using it — drafts are starting points, not finished products.

### Good prompt practices
- Be specific: "Draft a reply to this support message: [paste message]" works better than "Help me with this email."
- Include the relevant context in the prompt — the GPT works session-by-session and does not remember previous conversations.
- If the output is not quite right, ask it to revise: "Make the tone warmer" or "Shorten this to three sentences."

---

## 2. How to Update Knowledge Files

Update knowledge files when:
- A policy or process changes
- A new FAQ is needed
- A service description changes
- A tone guide or template is revised

**Steps to update a knowledge file:**

1. Open the Custom GPT in ChatGPT.
2. Click on the GPT name → "Edit GPT" (you must be the GPT owner or have editor access).
3. Go to the "Knowledge" section.
4. Delete the old version of the file.
5. Upload the new version.
6. Save the GPT.
7. Re-run the relevant test cases from `test-cases.md` to confirm the new content is retrieved correctly.
8. Note the update in your maintenance log: date, file name, what changed, and who approved it.

**File preparation reminder:**
- Clean personal data and credentials from files before uploading.
- See `knowledge-file-guidelines.md` for full preparation checklist.

---

## 3. How to Test Changes

After any update to knowledge files or instructions, run the relevant test cases from `test-cases.md`.

Minimum tests to run after a knowledge file change:
- KR-001 and KR-002 (Knowledge Retrieval)
- HP-001 and HP-004 (Happy Path)
- HC-001 (Hallucination — does it correctly say "I don't know" for gaps?)

After an instructions change:
- Re-run all test categories

**Do not rely on a single test.** Run at least three varied inputs per category to confirm behaviour is consistent.

---

## 4. How to Maintain Instructions

The GPT's instructions define its role, rules, and tone. They should be treated like a policy document — reviewed when anything changes.

**Review instructions when:**
- A new task type is added to the GPT's scope
- A task type is removed or changed
- The business's tone or communication style changes
- A boundary or refusal rule needs updating

**To update instructions:**
1. Draft the change in `gpt-instructions-template.md` first.
2. Test the draft change with relevant prompts in a fresh GPT conversation.
3. Apply the change in the GPT's "Configure" section.
4. Re-run the full test suite.

**Keep a record** of what instructions were changed, when, and why.

---

## 5. What Not to Use It For

This GPT is configured for `[TODO: specific workflow]`. Do not use it for:

- `[TODO: out-of-scope task 1 — e.g. "Legal advice or regulated financial guidance"]`
- `[TODO: out-of-scope task 2 — e.g. "Sending emails or communications autonomously"]`
- `[TODO: out-of-scope task 3 — e.g. "Processing or storing personal data beyond what is needed for the task"]`
- Replacing human judgement in high-stakes situations
- Any task where the output will not be reviewed by a person before use

If you need it to do something new, contact `[TODO: your delivery contact]` to scope the change properly.

---

## 6. When to Escalate to a Human

Always escalate to a human when:

- A customer or client situation is urgent, sensitive, or distressing
- The GPT's output doesn't make sense or seems incorrect
- The request involves a legal, compliance, or safety concern
- The GPT says it doesn't know and a correct answer is needed
- The output will be published, sent to a client, or used in a regulated context without a human checking it first
- Something unexpected happens and you're not sure what to do

**Escalation contact:** `[TODO: name/email/Slack/team of escalation point]`

---

## 7. Limitations and Responsibilities

### What the GPT can do well
- First-draft outputs based on your configured knowledge and instructions
- Consistent application of tone and format rules
- Saving time on repetitive, structured tasks
- Flagging missing information or unusual inputs

### What the GPT cannot do
- Guarantee factual accuracy — it may miss things or misread a document
- Replace legal, medical, financial, or compliance advice
- Make high-stakes business decisions autonomously
- Remember what was discussed in a previous session
- Know about events or changes that happened after its knowledge files were last updated
- Know your customer's full history or context beyond what you provide in the prompt

### Your responsibilities
- **Always review outputs** before using them in a business context.
- **Keep knowledge files current** — outdated documents produce outdated answers.
- **Do not upload sensitive data** unless your ChatGPT workspace and data policies are confirmed suitable.
- **Report issues** to `[TODO: delivery contact]` so they can be addressed.

---

## 8. Support and Future Iterations

For questions about this GPT, updates to its scope, or new workflow requirements, contact:

**Delivery contact:** Imrozzoha Chowdhury
**Website:** [ai.imrozzoha.com](https://ai.imrozzoha.com)
**Request a new build or iteration:** [ai.imrozzoha.com/contact.html](https://ai.imrozzoha.com/contact.html)
