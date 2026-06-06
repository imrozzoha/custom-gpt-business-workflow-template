# Knowledge File Guidelines

This document explains what files are suitable for upload to a Custom GPT, how to prepare them, and how to maintain them over time.

---

## 1. What Files Are Suitable

**Good candidates for knowledge upload:**

| File Type | Examples |
|---|---|
| FAQs | Frequently asked customer questions and answers |
| Service descriptions | What you offer, how it works, what's included |
| Policy documents | HR policies, return policies, usage policies |
| Process guides | Step-by-step procedures, onboarding guides |
| Tone and style guides | Voice rules, prohibited phrases, brand language |
| Reply templates | Sample emails, standard responses, escalation scripts |
| Product/service catalogues | Feature lists, pricing tiers (if safe to expose) |
| Glossaries | Industry terms, internal jargon explained |
| Checklists | Intake checklists, quality-check lists |
| Short reference documents | One-pagers, quick-reference cards |

**Supported formats (OpenAI Custom GPT):**
- `.pdf`, `.docx`, `.txt`, `.md`, `.csv`, `.json`, `.xlsx` (check current OpenAI platform limits)

---

## 2. What Files Should NOT Be Uploaded

Avoid uploading documents that contain:

- **Highly sensitive personal data** — passports, tax file numbers, health records, financial account details
- **Client-confidential information** — contracts with specific clients, client PII, private correspondence
- **Internal-only strategic documents** — M&A plans, board materials, salary bands (unless the GPT is strictly internal and the ChatGPT workspace data controls are verified suitable)
- **Credentials, API keys, or passwords** — never upload any file containing secrets
- **Legal or compliance documents that require human interpretation** — the GPT may misapply complex legal text
- **Draft or unapproved content** — only upload documents that have been reviewed and approved for use

> **Rule of thumb:** If you would not be comfortable with a new employee reading this document on their first day, do not upload it to a Custom GPT.

---

## 3. How to Clean Documents Before Upload

Before uploading any document:

1. **Remove all personal data** — delete names, phone numbers, email addresses, and addresses unless they are genuinely needed (e.g. a contact page for the business itself).
2. **Remove credentials and internal links** — strip out any API keys, passwords, internal system URLs, or internal Slack/Confluence links.
3. **Remove version history and tracked changes** — export a clean final version of Word documents; do not upload files with revision history visible.
4. **Flatten headers and footers** — remove confidential stamps, draft watermarks, and internal distribution lists.
5. **Check embedded metadata** — some PDFs and Office files contain author names, internal file paths, or comments in metadata. Use "Inspect Document" in Word or equivalent tools to clean.
6. **Confirm the document is approved** — get sign-off from the document owner before uploading.

---

## 4. How to Structure FAQs, Policies, Service Docs, and Examples

Well-structured documents produce significantly better GPT retrieval quality.

### FAQs
```
Q: [Clear, natural question]
A: [Direct, complete answer in plain English]

Q: [Next question]
A: [Answer]
```
- Group related questions under headings (e.g. "Pricing", "Cancellation", "How it works").
- Keep each answer self-contained — do not reference other Q&As as "see above."
- Use the same language your customers use, not internal jargon.

### Policies
```
## [Policy Name]
Effective date: [Date]

### [Section heading]
[Policy text — plain language, numbered rules where possible]

### Exceptions
[Any exceptions to the policy]
```
- Break long policies into short, numbered rules.
- Use clear headings for each policy section.
- Avoid cross-references to other policies unless the other policy is also uploaded.

### Service Descriptions
```
## [Service Name]
What it is: [One sentence]
Who it is for: [Target audience]
What's included: [Bullet list]
What's not included: [Bullet list]
How to get started: [Steps]
Price: [If appropriate to include]
```

### Examples and Reply Templates
```
## [Template Name / Scenario]
Use when: [Trigger — e.g. "Customer reports a billing error"]
Tone: [e.g. "Empathetic and solution-focused"]

---
[Template text with [PLACEHOLDER] for variable fields]
---
```
- Label placeholders clearly (e.g. `[CUSTOMER_NAME]`, `[ORDER_NUMBER]`).
- Include a note about when the template should and should not be used.

---

## 5. Versioning and Maintenance Guidance

| Practice | Detail |
|---|---|
| File naming | Use clear version suffixes: `faqs-v2.pdf`, `tone-guide-2026-06.docx` |
| Review cycle | Review all uploaded files at least quarterly, or when the business changes |
| Removal | Delete outdated files from the Custom GPT before uploading replacements |
| Audit trail | Keep a log of when files were updated and who approved the change |
| Testing after update | Re-run relevant test cases from `test-cases.md` after any knowledge file change |

---

## 6. Sensitive Data Cautions

- **ChatGPT data settings:** Verify your organisation's ChatGPT plan and data controls before uploading any sensitive business documents. Enterprise plans with data opt-out configured offer stronger controls than free or Pro plans.
- **No secrets:** Never upload documents containing API keys, passwords, or credentials — even if they are "expired."
- **Employee data:** Do not upload staff directories, performance reviews, or salary information to a Custom GPT that is shared with multiple users.
- **Client data:** Do not upload documents containing identified client data (names, contracts, personal details) unless you have confirmed data-handling obligations and appropriate controls.
- **Regulatory context:** For healthcare, finance, or legal workflows, consult your compliance team before using a Custom GPT with business documents.

> If in doubt, remove the sensitive data from the document before uploading, or do not include that document at all.
