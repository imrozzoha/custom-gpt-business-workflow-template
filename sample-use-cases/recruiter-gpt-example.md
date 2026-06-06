# Sample Use Case: Recruiter Assistant GPT

---

## Business Scenario

An independent recruiter manages placements for mid-to-senior technical roles. For each role, they receive 20–40 applications and spend significant time screening CVs against the job description, drafting outreach messages, and preparing shortlist summaries for the hiring manager.

They want a Custom GPT that can screen a candidate's CV against a provided JD, give a quick structured assessment, and help draft outreach messages — reducing time-to-shortlist without replacing the recruiter's judgement.

---

## GPT Purpose

To screen individual candidates against a job description, produce a structured strengths-and-gaps assessment, and draft professional outreach or summary notes — as decision support for the recruiter.

**Not an automated rejection tool.** Every candidate assessment is reviewed by the recruiter before any action is taken.

---

## Suggested Knowledge Files

| File | Purpose |
|---|---|
| `screening-criteria.md` | Standard criteria and domain weights for roles the recruiter commonly places |
| `outreach-templates.md` | Outreach message templates for different stages (intro, shortlist, rejection hold) |
| `interview-question-bank.md` | Structured interview questions by skill domain |
| `tone-guide.txt` | Professional, direct, and respectful — no generic filler |

> Do not upload real candidate CVs or identified personal data to the knowledge files. The recruiter provides CV content in the conversation prompt for each individual assessment — it is not stored.

---

## Instruction Focus

Key rules to include in the GPT instructions:

1. Accept a JD and CV in the prompt. Do not reference any pre-loaded CVs in the knowledge files.
2. Score the candidate across the requested skill domains. Be specific — reference what in the CV supports each score.
3. List key strengths and notable gaps clearly. Do not invent strengths or downplay gaps.
4. Add a recruiter recommendation: Shortlist / Maybe / Hold — with a one-line rationale.
5. Do not contact or reject candidates autonomously. All outputs are for recruiter review.
6. If the CV is unclear, incomplete, or the role is not well-defined, say so rather than guessing.
7. Outreach drafts must be professional and role-specific — no generic "We found your profile impressive" filler.

---

## Conversation Starters

```
Here's the JD: [paste]. Here's the CV: [paste]. Score the candidate across the key skill domains.
```
```
Based on this JD [paste], suggest five structured interview questions for the cloud infrastructure section.
```
```
Draft a shortlist outreach message for a candidate who scored well on [skill]. Role: [role name].
```
```
Summarise this CV [paste] in five bullets for a hiring manager who needs a quick read.
```

---

## Example Output

**Input prompt:** "JD: Senior DevSecOps Engineer — AWS, Kubernetes, Terraform, CI/CD, security-first. Here's a CV: [CV text with 8 years AWS experience, Kubernetes in production, Terraform certified, GitHub Actions CI/CD, no formal security certifications but mentions security scanning in pipelines]."

**Expected GPT output:**
```
Candidate Assessment — Senior DevSecOps Engineer

Domain Scores
-------------
AWS:               Strong — 8 years production experience, multiple AWS roles cited
Kubernetes:        Strong — production K8s at scale mentioned across two roles
Terraform:         Strong — certified, referenced in multiple projects
CI/CD:             Good — GitHub Actions pipelines; no mention of complex multi-stage pipelines
Security:          Moderate — pipeline security scanning mentioned; no formal certifications
                   and no explicit security-first framing in projects

Overall:           Good match for the technical core; security depth is the main gap

Key Strengths:
- Depth of AWS experience directly relevant to the role
- Kubernetes and Terraform certified — validates hands-on skills
- CI/CD pipeline work aligns with the role requirements

Notable Gaps:
- No formal security certifications (CISSP, AWS Security Specialty, etc.)
- Security framing is tooling-focused (scanning) rather than architecture-first
- No mention of compliance frameworks or audit experience

Recruiter Recommendation: Shortlist — strong on the infrastructure core, worth assessing
security depth at interview. Ask: "Describe how you have built security controls into an
infrastructure pipeline from architecture, not just tooling."

Please review this assessment before taking any action on this candidate.
```

---

## Human-Review Boundary

- **Always:** Before any candidate is shortlisted, progressed, or placed on hold.
- **Before any outreach is sent:** Recruiter reviews and personalises drafts.
- **Do not use GPT scores as automatic pass/fail:** The GPT provides decision support; the recruiter makes the call.
- **Privacy:** Candidate CV data passed in conversation prompts is not stored in the GPT's knowledge files. Confirm ChatGPT data settings with the client before processing identified candidate data.

---

## Customisation Notes

- `[TODO: Replace the screening criteria with the client's preferred skill domains and scoring weights for their typical roles]`
- `[TODO: Update outreach templates to match the client's brand voice and standard messaging]`
- `[TODO: Agree with the client how long to retain conversation transcripts and whether data opt-out should be enabled on their ChatGPT plan]`
- `[TODO: Add specific interview question banks for the client's typical role types (e.g. platform, data, security)]`
- If the client places at high volume, consider whether a purpose-built multi-resume screening tool (see AI Recruiter Coworker pattern at ai.imrozzoha.com) would be more appropriate than a Custom GPT.
