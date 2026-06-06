# Sample Use Case: Content Assistant GPT

---

## Business Scenario

A solo consultant runs a migration advisory practice and publishes content on LinkedIn, their website, and via an email newsletter. They spend several hours per week drafting posts, turning client notes into articles, and writing email campaigns — often from scratch.

They want a Custom GPT that knows their brand voice, target audience, and content rules, and can turn a short brief into platform-ready first drafts — reviewed before publishing.

---

## GPT Purpose

To generate on-brand content drafts (LinkedIn posts, blog outlines, email copy, short-form copy) from a brief, following the business's tone guide and platform rules.

**Drafts only — all content is reviewed and approved by the consultant before publishing.** The GPT does not post or schedule content.

---

## Suggested Knowledge Files

| File | Purpose |
|---|---|
| `tone-and-voice-guide.md` | Brand voice rules — what to say, what to avoid, prohibited phrases |
| `service-descriptions.pdf` | What the business offers; used to inform CTAs and content angles |
| `audience-profiles.md` | Who the content is for — skilled migrants, employers, career changers |
| `content-examples.md` | Sample posts and articles the consultant likes — shows the style |
| `content-rules.txt` | Platform-specific rules (LinkedIn character limits, email subject line length, etc.) |

---

## Instruction Focus

Key rules to include in the GPT instructions:

1. Always write to the tone guide. Do not use generic corporate language or buzzwords prohibited in the guide.
2. Platform-specific outputs must follow the content rules for length and format.
3. Include a clear CTA on every post unless the brief says otherwise.
4. Do not make claims about outcomes, results, or legal entitlements not in the knowledge files.
5. Present output as a draft: "Here's a draft — please review before publishing."
6. Offer a variation if asked — do not rewrite without being asked to.
7. If the brief is too vague to produce a good draft, ask one clarifying question rather than guessing.

---

## Conversation Starters

```
Write a LinkedIn post about [topic]. Audience: [audience]. Goal: [e.g. awareness / CTA / thought leadership]. Max 150 words.
```
```
Draft a 3-email nurture sequence for [audience] introducing [service]. Professional, no jargon.
```
```
Create a blog outline for [topic] targeting [audience]. Include: hook, 4–5 section headings, closing CTA.
```
```
Give me three A/B headline variations for this blog topic: [topic].
```

---

## Example Output

**Input prompt:** "Write a LinkedIn post about the importance of getting a skills assessment done early in the Australian skilled migration process. Audience: skilled professionals considering a move to Australia. Tone: professional and reassuring. Max 150 words."

**Expected GPT output:**
```
Draft LinkedIn Post (143 words)
---
Thinking about a skilled visa for Australia? Here's one step most people leave too late:
your skills assessment.

Before you can even lodge a nomination or visa application, most occupations require a
positive assessment from the relevant authority — VETASSESS, Engineers Australia, ACS,
or others. The process takes weeks to months depending on your occupation and how you
prepare your documentation.

The earlier you start, the more options you keep open.

A few things to check now:
- Is your occupation on the eligible list?
- Which assessing authority covers your profession?
- What documentation will they need, and how far back does your work history need to go?

A short consultation can help you map this out before you're caught waiting.

[Link to booking or contact page]
---

Draft only — please review and personalise before publishing.
```

---

## Human-Review Boundary

- **Always:** Before any content is published, posted, or sent.
- **Especially:** Any content that makes claims about outcomes, visa eligibility, legal entitlements, or timelines — these must be verified by the consultant before publishing.
- **Do not automate:** The GPT does not schedule, post, or email content. A human reviews, approves, and publishes every piece.

---

## Customisation Notes

- `[TODO: Replace the audience profiles with the client's actual target audiences and their pain points]`
- `[TODO: Update tone guide with the client's specific prohibited phrases and preferred vocabulary]`
- `[TODO: Set platform-specific rules matching the client's active channels — LinkedIn, Instagram, email, etc.]`
- `[TODO: Add CTAs specific to the client's booking or contact flow]`
- `[TODO: If the client produces content in multiple languages, note this clearly and scope separately]`
- Consider adding content calendar integration via a GPT Action (read-only, with human scheduling approval) if the client is publishing at high volume.
