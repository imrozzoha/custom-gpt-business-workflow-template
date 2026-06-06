# GPT Actions — Overview

This folder contains reference material for adding optional GPT Actions to a Custom GPT.

---

## What Are GPT Actions?

GPT Actions allow a Custom GPT to call external APIs during a conversation. This means the GPT can:

- Look up a record (customer status, order details, product info)
- Check availability or retrieve structured data
- Log a note or create a lightweight record (where explicitly scoped and approved)

Actions are optional and should only be included when they provide clear, safe value for the specific workflow.

---

## When to Use GPT Actions

**Good candidates:**
- Read-only lookups where the answer depends on live data (e.g. "What is the current status of order #12345?")
- Structured data retrieval that cannot be uploaded as a static knowledge file (e.g. real-time stock availability)
- Lightweight, human-approved writes (e.g. logging a note to a CRM after human confirms)

**Not appropriate for:**
- Autonomous high-risk actions (sending emails, modifying financial records, deleting data)
- Actions that bypass a human review step
- Any API that does not support proper authentication
- Actions where the least-privilege principle cannot be followed

---

## How GPT Actions Work

1. The Custom GPT's instructions reference a GPT Action by name.
2. When the user's request matches the action, the GPT calls the configured API endpoint.
3. The API returns structured data (typically JSON).
4. The GPT uses the returned data to form its response.
5. If the action is a write, the GPT presents the result for human review before confirming.

---

## Files in This Folder

| File | Purpose |
|---|---|
| `sample-openapi-schema.yaml` | Illustrative OpenAPI 3.x schema for a mock business lookup API — not connected to a real system |
| `actions-security-notes.md` | Authentication, least-privilege, and governance requirements for GPT Actions |

---

## Important Notice

> The `sample-openapi-schema.yaml` in this folder is an **illustrative example only**. It does not connect to a real API, does not contain real credentials, and is provided solely to show the format and structure expected by the OpenAI Custom GPT platform.
>
> Authentication must always be configured securely in the GPT's Authentication section — never hardcoded in the schema. See `actions-security-notes.md` for requirements.

---

## Getting Help

If a client requires GPT Actions as part of a Custom GPT delivery, scope this separately as it involves API design, authentication setup, and additional testing. Contact [ai.imrozzoha.com](https://ai.imrozzoha.com) to discuss.
