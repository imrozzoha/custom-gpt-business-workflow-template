# GPT Actions — Security and Authentication Requirements

Requirements and best practices for any Custom GPT that uses GPT Actions to call external APIs.

---

## 1. Authentication Is Mandatory

Every GPT Action that calls an external API must use authentication. Unauthenticated API endpoints that expose business data are not acceptable.

**Supported authentication methods (OpenAI Custom GPT platform):**

| Method | When to Use |
|---|---|
| API Key (header) | Simple, internal APIs where a shared secret is appropriate |
| OAuth 2.0 | User-delegated access; required when each user should have their own permissions |
| Bearer Token | Service account access; short-lived tokens preferred |

**Configuration rule:** Authentication credentials must be configured in the Custom GPT's "Authentication" section in the ChatGPT interface. They must never be hardcoded in:
- The OpenAPI schema
- The GPT system instructions
- Knowledge files
- Conversation starters

---

## 2. Least-Privilege Access

The API key or service account used for the GPT Action must have only the permissions the action genuinely needs.

| Scenario | Required Permission |
|---|---|
| Read-only order lookup | `orders:read` |
| Read-only customer status | `customers:read` |
| Log a CRM note | `crm:notes:write` |
| Look up product availability | `products:read` |

Do not:
- Use admin-level credentials for a read-only lookup
- Reuse a GPT Action credential for other systems or users
- Grant write access unless the specific action requires it

---

## 3. No Autonomous High-Risk Actions

GPT Actions that write, modify, delete, or communicate must require a human approval step.

**Actions that require human confirmation before execution:**

- Sending emails or messages on behalf of the business
- Creating or modifying CRM records
- Placing orders or initiating transactions
- Deleting any record
- Logging or recording personal data

**Implementation approach:**
- The GPT prepares the action and shows the user what will happen.
- The user explicitly confirms (e.g. "Yes, log this note").
- Only then does the GPT execute the action.
- This confirmation step must be built into the GPT instructions — do not rely on users knowing to ask.

---

## 4. API Design for GPT Actions

If you are building or adapting an API specifically for a GPT Action, follow these principles:

**Endpoint design:**
- Expose only the endpoints the GPT needs — do not expose the full API surface
- Use read-only endpoints where possible; avoid general-purpose write endpoints
- Return the minimum data needed — do not return entire records if only a status field is needed

**Response design:**
- Return clear, human-readable status values (not internal codes)
- Include only the fields the GPT needs to form a useful response
- Do not return sensitive PII unless the workflow genuinely requires it

**Error handling:**
- Return clear error messages that the GPT can relay to the user
- Use standard HTTP status codes (200, 401, 404, 500)
- Do not expose internal stack traces or system details in error responses

---

## 5. Data Handling via GPT Actions

When a GPT Action retrieves data from an API, that data passes through the OpenAI platform before being shown to the user. Consider:

- **Data minimisation:** Only retrieve the fields needed for the response. Avoid pulling entire customer records when only a status is needed.
- **No sensitive PII in responses:** Do not return health records, financial account numbers, national ID numbers, or other highly sensitive fields via a GPT Action unless the use case is explicitly scoped and the data controls verified.
- **No secrets in responses:** API responses must not include credentials, tokens, or internal keys.

---

## 6. Testing GPT Actions Before Handover

Before any Custom GPT with Actions is handed over to a client, test:

- [ ] Authentication works correctly — unauthenticated requests return 401
- [ ] The action is called with the correct parameters
- [ ] The returned data is correctly used in the GPT's response
- [ ] The GPT handles API errors gracefully (404, 500) without crashing
- [ ] Least-privilege access is confirmed — the API key cannot do more than it needs to
- [ ] No credentials appear in the GPT instructions, schema, or knowledge files
- [ ] Human confirmation step works correctly for any write actions

---

## 7. Rotating and Revoking Credentials

- API keys used for GPT Actions should have an expiry or rotation schedule.
- If a key is compromised or the engagement ends, revoke it immediately.
- The client must know how to revoke or rotate the key and how to update the GPT's Authentication configuration.
- Document the credential management process in the client's handover guide.
