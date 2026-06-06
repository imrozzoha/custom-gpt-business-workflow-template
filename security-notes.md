# Security Notes

Governance principles and data-handling requirements for Custom GPT deployments. Review this document before configuring any Custom GPT for a client workflow.

---

## 1. Data and Document Security

### Use business-approved documents only
Only upload documents that have been reviewed and approved by the relevant document owner or manager. Do not upload documents in draft status, under legal review, or sourced from third parties without permission.

### Highly sensitive data requires verified workspace controls
Avoid uploading highly sensitive personal data, confidential client records, or regulated information (health, financial, legal) unless:
- The client's ChatGPT plan and workspace data controls have been reviewed and confirmed suitable
- The client's data retention and opt-out settings are verified
- A privacy or compliance check has been completed for the specific data type

If in doubt, do not upload it. Use a sanitised version of the document instead.

### Keep client-specific documents private
Client instructions, knowledge files, tone guides, and schemas are confidential. Do not:
- Commit client-specific files to this public repository
- Share client instructions or schemas in public channels, screenshots, or demos
- Store client documents in uncontrolled locations (personal email, personal Google Drive, etc.)

---

## 2. Credentials and Secrets

### Never include secrets in any GPT component
Do not embed credentials, API keys, tokens, or passwords in:
- GPT system instructions
- Knowledge files
- OpenAPI schemas (including `securitySchemes` — reference external secrets management instead)
- Conversation starters or example prompts

If a GPT Action requires authentication, the credential is configured in the GPT's "Authentication" section — not in the schema or instructions. Follow the guidance in `actions-openapi/actions-security-notes.md`.

---

## 3. Human Review Requirements

### Human review before use in business context
Custom GPT outputs are drafts and decision-support tools, not finished, approved outputs. **Human review is required** before any output is:
- Sent to a customer, client, or external party
- Used in a regulated context (compliance, legal, financial, medical)
- Published on behalf of the business
- Used as the basis for a consequential decision

This requirement must be documented in the GPT's instructions, in the handover guide, and communicated clearly to all users.

### Do not automate high-risk decisions
Custom GPTs are not a replacement for human judgement in high-risk decisions. Examples of decisions that must never be automated without a human in the loop:
- Approving or rejecting applications (credit, employment, benefits)
- Sending communications that create legal obligations
- Acting on financial instructions
- Any action affecting safety, health, or legal rights

---

## 4. GPT Actions and API Integration

### Authentication is mandatory for any GPT Action
If the Custom GPT uses GPT Actions to call an external API, authentication must be configured. Unauthenticated API endpoints that expose business data are not acceptable.

Supported authentication methods (OpenAI Custom GPT platform):
- API key (transmitted via header or query parameter — use header)
- OAuth 2.0
- Service account bearer token

### Least-privilege access
The API key or service account used for a GPT Action must have the minimum permissions needed for the action to function. Do not use admin-level credentials for a read-only lookup.

### No autonomous high-risk actions via GPT Actions
GPT Actions that write, modify, or delete records — or that send communications — require a human approval step. The GPT should prepare the action and present it for review; a person confirms before it executes.

See `actions-openapi/actions-security-notes.md` for full requirements.

---

## 5. Custom GPT Platform Limitations

### Not a replacement for a secure production application in every case
A Custom GPT running on the ChatGPT platform is suitable for many internal workflow support tasks. It is not always suitable as a replacement for a secure production application, particularly when:
- Strict data residency requirements apply
- Auditability and logging of every AI interaction is required
- The workflow involves regulated data types (healthcare, financial services, legal)
- Access control at the API or data layer is required (beyond who can open the GPT)
- The output will be used for automated decisions without human review

In these cases, a purpose-built RAG chatbot or AI agent (with client-owned infrastructure, API keys, logging, and guardrails) is a more appropriate pattern. See the Secure RAG Chatbot pattern at [ai.imrozzoha.com](https://ai.imrozzoha.com).

### Not every Custom GPT can be shared publicly
The privacy and data implications of making a Custom GPT public (visible to all ChatGPT users) depend on what knowledge files it holds and what actions it can take. Assess before publishing:
- Does it contain any business-specific or sensitive information?
- Could it be used to extract business data or cause reputational harm if misused?
- Has the client reviewed and approved the public listing?

When in doubt, keep the GPT private or restricted to the client's workspace.

---

## 6. User Access and Sharing

### Control who can use the GPT
Limit access to the Custom GPT to the team members who need it. Options (depending on the ChatGPT plan):
- Private (owner only)
- Shared via link (anyone with the link can use it)
- Organisation-level (all members of the ChatGPT team plan)
- Public (anyone on ChatGPT)

Default to the most restrictive access level that meets the workflow need.

### Brief users before they start
All users of the Custom GPT must understand:
- What it can and cannot do
- That outputs must be reviewed before use
- What not to paste into it (sensitive client data, credentials, private information)
- How to escalate if something goes wrong

---

## 7. Incident and Misuse Response

If the GPT produces unexpected, harmful, or policy-violating output:

1. **Stop using the output immediately.** Do not send or publish it.
2. **Document the prompt and output** — screenshot or copy the conversation.
3. **Report to the GPT owner** (the person who configured and maintains it).
4. **Review the instructions and knowledge files** for the cause.
5. **Update instructions or test cases** to prevent recurrence.

If the GPT produces content that could cause legal, reputational, or safety harm, escalate to your legal or compliance team and do not use it until the issue is resolved.

---

## Summary Checklist

Before deploying a Custom GPT for a client workflow, confirm:

- [ ] All knowledge files reviewed and approved for upload
- [ ] No sensitive personal data, credentials, or secrets in any uploaded file
- [ ] Human-review requirement documented in instructions and handover guide
- [ ] Out-of-scope boundaries tested (see `test-cases.md`)
- [ ] GPT Actions (if used) configured with authenticated, least-privilege access
- [ ] No high-risk autonomous actions without a human approval step
- [ ] Access level set correctly (private / org / public) and agreed with client
- [ ] All users briefed on limitations and review requirements
- [ ] Client-specific files kept private and not committed to public repos
