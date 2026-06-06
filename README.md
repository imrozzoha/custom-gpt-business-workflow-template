# Custom GPT for Business Workflow — Template & Playbook

A public, sanitised template and delivery playbook for the **Custom GPT for Business Workflow** solution, offered through the [IC AI Automation Marketplace](https://ai.imrozzoha.com).

---

## 1. Project Overview

This repository documents how a Custom GPT project is scoped, configured, tested, and handed over. It is intended for freelance clients and collaborators who want to understand the delivery approach before requesting a build.

This is **not** a code application. It is a structured configuration and documentation playbook — the artefacts needed to set up, maintain, and govern a Custom GPT tailored to one specific business workflow.

---

## 2. What Is a Custom GPT for Business Workflow?

A Custom GPT is a tailored AI assistant built inside OpenAI's ChatGPT platform. It is configured with:

- **Custom instructions** — defining the GPT's role, rules, and boundaries
- **Knowledge files** — your approved business documents (FAQs, policies, templates, tone guides)
- **Conversation starters** — pre-built prompts for the most common tasks
- **Optional GPT Actions** — API integrations for structured lookups or lightweight data writes (where appropriate and securely authenticated)

The result is a workflow-specific assistant that knows your business context, follows your rules, and produces structured drafts or answers — all reviewed by a person before use.

---

## 3. Problems It Solves

| Pain Point | How a Custom GPT Helps |
|---|---|
| Off-the-shelf ChatGPT doesn't know your business, tone, or rules | Instructions and knowledge files are configured once; the GPT applies them every session |
| Every task requires re-explaining the context | Conversation starters and system instructions carry context automatically |
| Inconsistent drafts or tone across staff | A shared Custom GPT enforces a consistent voice and structure |
| Slow, repetitive work: drafting replies, summarising docs, intake triage | The GPT handles the first draft; a human reviews and sends |
| No workflow boundaries in a generic chatbot | Explicit out-of-scope rules and refusal instructions are built in |

---

## 4. Typical Use Cases

- **Customer support assistant** — drafts replies from FAQs and escalation rules
- **Admin intake assistant** — extracts structured data from enquiries and drafts responses
- **Recruiter assistant** — screens CVs, drafts outreach, and summaries against a role brief
- **Content assistant** — generates on-brand posts, emails, and copy from a short brief
- **Internal knowledge assistant** — answers questions over policies, manuals, and SOPs
- **Document guidance assistant** — guides users through procedures or checklists

> See `sample-use-cases/` for detailed examples of each.

---

## 5. What This Template Contains

```
README.md                          ← This file
gpt-instructions-template.md      ← Blank-fill instructions template
knowledge-file-guidelines.md      ← What to upload and how to prepare it
conversation-starters.md          ← Ready-to-use starter prompts by workflow type
test-cases.md                     ← Test framework: happy-path, boundary, hallucination
handover-guide.md                 ← How the client uses and maintains the GPT
security-notes.md                 ← Data, privacy, and usage governance principles
actions-openapi/
  README.md                       ← When and how to use GPT Actions
  sample-openapi-schema.yaml      ← Illustrative OpenAPI schema (example only)
  actions-security-notes.md       ← Auth and least-privilege requirements for Actions
sample-use-cases/
  support-gpt-example.md
  admin-intake-gpt-example.md
  recruiter-gpt-example.md
  content-gpt-example.md
  document-guidance-gpt-example.md
docs/                             ← Reserved for client-specific delivery docs
```

---

## 6. Delivery Workflow

```
Discovery
  │  Understand the workflow, audience, tone, and constraints
  ▼
Scoping
  │  Define the GPT's purpose, boundaries, and success criteria
  ▼
Document Preparation
  │  Client provides approved docs; documents are cleaned and structured
  ▼
Instructions Authoring
  │  Draft and iterate on system instructions using gpt-instructions-template.md
  ▼
Knowledge Upload
  │  Upload approved files to the Custom GPT; verify retrieval quality
  ▼
Conversation Starters
  │  Configure starter prompts aligned to the most common tasks
  ▼
Testing
  │  Run happy-path, boundary, refusal, hallucination, and tone tests (test-cases.md)
  ▼
Handover
  │  Client walkthrough; handover-guide.md delivered; maintenance notes agreed
  ▼
Optional: GPT Actions
     Wire in API integration with authenticated, least-privilege access
```

---

## 7. How to Customise for a Client

1. **Clone or copy this template** for each new client engagement.
2. **Fill in `gpt-instructions-template.md`** — replace all `[TODO]` blocks with the client's workflow, tone, and rules.
3. **Prepare knowledge files** following `knowledge-file-guidelines.md`.
4. **Select and adapt conversation starters** from `conversation-starters.md`.
5. **Run the test suite** from `test-cases.md` before handover.
6. **Complete `handover-guide.md`** with client-specific notes.
7. **Assess GPT Actions need** — if required, follow `actions-openapi/README.md` and configure authentication securely.
8. **Store client-specific docs privately** — do not commit them to this public repo.

---

## 8. Security and Governance Principles

- Use **business-approved documents only** — do not upload highly sensitive data unless the client's ChatGPT workspace, data controls, and retention policies are suitable.
- **Human review is required** before any draft or GPT output is sent to a client, customer, or used in a regulated context.
- Custom GPTs are assistants, not autonomous agents — they do not take high-risk actions without a person in the loop.
- Optional GPT Actions must use **proper authentication and least-privilege access**.
- Keep client-specific instructions, knowledge files, and schemas **private** — never commit them to a public repository.
- See `security-notes.md` for the full governance checklist.

---

## 9. Testing and Validation Approach

Before handover, each Custom GPT is tested against:

- **Happy-path tests** — does it answer correctly for the main intended tasks?
- **Boundary and refusal tests** — does it refuse correctly when asked about out-of-scope topics?
- **Hallucination checks** — does it stay grounded in the knowledge files, not invent facts?
- **Tone and brand checks** — does the output match the client's voice and style?
- **Human-review checks** — does it include appropriate review prompts and caveats?
- **Escalation checks** — does it correctly flag cases that need a human?

Full test case templates are in `test-cases.md`.

---

## 10. Handover Approach

At handover, the client receives:

- A working Custom GPT configured in their ChatGPT account (or shared via link if the GPT is publishable)
- Completed `handover-guide.md` with client-specific notes
- Guidance on how to update knowledge files, maintain instructions, and test changes
- Clear documentation of what the GPT should and should not be used for
- Contact details for support and future iterations

---

## 11. Optional GPT Actions / API Integration

GPT Actions allow a Custom GPT to call external APIs — for example, to look up a customer record, check a product status, or log a note to a CRM.

When GPT Actions are included in scope:

- The API must support **OpenAPI 3.x schema** format
- Authentication must be configured (API key, OAuth, or bearer token) — never hardcoded in the schema
- Access must follow **least-privilege** principles — the GPT should only be able to read or write what it genuinely needs
- High-risk actions (delete, modify financial records, send communications autonomously) require a human-in-the-loop approval step

See `actions-openapi/` for an illustrative example schema and security notes.

> **Note:** Not every workflow requires GPT Actions. Many high-value Custom GPTs operate entirely on knowledge files and instructions, with no API integration. Actions add complexity and should be included only where they provide clear, safe value.

---

## 12. Model Configuration

When referencing AI models in configuration examples or environment variables, use stable placeholders only:

```
OPENAI_MODEL=gpt-4o-mini
ANTHROPIC_MODEL=claude-3-5-haiku-latest
```

Do not hardcode specific versioned model IDs in client-facing documentation — model availability changes and version-locked configs become stale.

---

## 13. About This Template

This template is maintained by **Imrozzoha Chowdhury** — Senior Staff DevSecOps & Platform Engineer and freelance AI automation specialist based in Sydney, Australia.

- **AI Automation Marketplace:** [ai.imrozzoha.com](https://ai.imrozzoha.com)
- **Portfolio:** [imrozzoha.com](https://imrozzoha.com)
- **GitHub:** [github.com/imrozzoha](https://github.com/imrozzoha)

To request a custom implementation for your workflow, visit [ai.imrozzoha.com](https://ai.imrozzoha.com) and open the Custom GPT for Business Workflow card.

---

> **Disclaimer:** This is a public template and playbook. Client-specific instructions, knowledge files, and configurations are kept private and are not included here. This template does not represent a complete production application and is not suitable for every security-sensitive or regulated workflow without additional controls.
