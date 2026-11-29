# AI architecture (planned)

> Status: **design only.** None of this is built yet. The current demo makes no network calls.

AnFund plans to use **Claude (Anthropic)** as its AI infrastructure. This document records what the AI layer is for, what it must never do, and the constraints that come from Vietnamese law.

## What the AI layer does

| Use case                    | Who it serves | What Claude does                                                                                          |
| --------------------------- | ------------- | --------------------------------------------------------------------------------------------------------- |
| Document intake             | Borrower      | Reads uploaded documents (ID card, land-use certificate, payslips) and pre-fills the profile form         |
| Profile summary for lenders | Lender        | Writes a plain-Vietnamese summary of a verified borrower profile                                          |
| Offer explainer             | Borrower      | Explains each offer in everyday language: total cost, effective rate, what the collateral condition means |
| Verification assistant      | AnFund staff  | Flags missing or inconsistent documents for a human reviewer                                              |

## Hard rules

1. **Claude never makes a credit decision.** It summarises, extracts and explains. Approval, rejection, pricing and matching stay with humans and with the lenders.
2. **A human checks every extracted field** before it reaches a lender. Fields the model is unsure about are highlighted, not silently filled.
3. **No customer data in prompts during development.** Tests and demos use synthetic documents only.
4. **Every AI output shown to a user is labelled as AI-generated.**

## Legal constraints (Vietnam)

- **Personal Data Protection Law (Law 91/2025/QH15)**, in force since 1 January 2026, and its implementing Decree 356/2025/NĐ-CP. Financial and identity data are sensitive. Sending them to an AI service hosted outside Vietnam is a cross-border transfer and needs the borrower's explicit consent and an impact assessment.
- **P2P sandbox (Decree 94/2025/NĐ-CP, amended by Decree 382/2026/NĐ-CP)**. Operating a live P2P platform requires a licence from the State Bank of Vietnam. This repository is a reference implementation, not a licensed platform.

These notes are a starting point for the team, not legal advice.

## Integration sketch

```
Browser ──► AnFund server (Nitro) ──► Claude API
                │                         │
                │  strips fields not      │  returns summary /
                │  needed for the task    │  extraction + confidence
                ▼                         ▼
          Human reviewer  ◄───────── flagged fields
```

The API key lives only on the server. The browser never calls the Claude API directly.
