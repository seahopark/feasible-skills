# Legal pages: structure and drafting rules

Drafts only. The operator reviews and publishes; regulated cases go to a lawyer.

## Before drafting: the data inventory

Fill this table from the code. Every row needs a file reference.

| Data | Source | Sent to | Stored where | Retention | Who can access | Code ref |
|---|---|---|---|---|---|---|
| Product photo | camera / upload | own API → LLM provider | browser storage only (resized) | until user clears | the user's device | `src/lib/image.ts` |
| Face photo (optional) | camera | own API → LLM provider | nowhere | request lifetime | — | `src/app/api/analyze/route.ts` |
| Analysis text result | LLM | own server | Redis session log | no automatic expiry; deleted on request | anyone with the session link | `src/lib/logger.ts` |
| Analytics identifiers | GA4 / pixel | Google / Meta | vendor | vendor policy | vendor, aggregated to operator | `AnalyticsScripts.tsx` |

Rows that are hard to fill are usually the policy risks: "no automatic expiry", "anyone with the link", "sent to a provider in another country".

## Privacy policy — article structure

1. **Information collected** — by category, including what is *not* collected (no accounts, no face storage). Split "not sent to our server", "not stored anywhere", and "stored only on your device"; they are different promises.
2. **Purpose of use** — one purpose per data category.
3. **Legal basis** — consent, contract, legitimate interest, as applicable to target markets.
4. **Cookies and similar technologies** — short: which vendor categories (analytics, advertising), that results are viewed in aggregate, how to turn optional cookies off. Region defaults if they differ.
5. **Third-party services** — every processor from the inventory, with what it receives.
6. **Retention** — per category. State "no automatic expiry" honestly if that is the case, and how to request deletion.
7. **Security** — transport encryption, access limits, rate limiting; no absolute promises.
8. **Children** — minimum age and what happens if a younger user is found.
9. **User rights** — access, deletion, objection, how to exercise them, expected response time.
10. **International transfer** — which providers process data in which countries.
11. **Changes** — how changes are announced; effective date.
12. **Contact** — operator name and a monitored email.

## Terms of service — article structure

1. Purpose
2. Definitions (service, user, user content, AI output)
3. Posting and amendment of terms
4. Service description and eligibility (minimum age)
5. **User content and license** — users own uploads; the service gets only the license needed to process and display them for the stated purpose
6. **Intellectual property** — the service, brand, and design belong to the operator; the user may freely use and share the generated result
7. Prohibited conduct (abuse, scraping, reverse engineering, uploading others' images without consent, illegal content)
8. Third-party services and advertising (if any)
9. **Disclaimer** — AI output can be wrong or incomplete; not professional advice in the relevant domain (medical, legal, financial, cosmetic, etc.)
10. Limitation of liability
11. Service changes and termination
12. Governing law and jurisdiction
13. Contact

## Drafting rules

- Numbered articles, short sentences, no marketing tone.
- Keep the legal tone consistent even if the product UI uses a casual voice.
- Every factual sentence ("photos are not stored on our servers") maps to a row in the inventory. Deliver that mapping with the draft.
- Write in the languages the service is offered in; keep article numbers identical across languages.
- Put the effective date at the top and keep a short change history at the bottom.
- When the product pivots, re-read both pages end to end. Removed features (scores, ads, accounts) leave stale clauses behind.

## Drift check prompts

Run on each release:

- Did any new code write to `localStorage`, `indexedDB`, cookies, a database, or logs?
- Was any third-party script, SDK, or API added or removed?
- Did consent defaults or gating change?
- Did any UI or FAQ text make a promise about data ("never stored", "deleted after analysis")?
- Did the age, contact, or operator details change?

Any "yes" means the privacy page, FAQ, and consent copy are checked in the same release.
