# Operator profile: who runs the service

Fill this once per operating entity, before drafting any legal page, and keep it in one place that every launch reuses (a private repo file, a vault note, a password manager note for the sensitive parts). Policy pages, store listings, ad accounts, and app-store developer accounts all read from it.

Store only references to secrets here (e.g. "in password manager: <item name>"), never the values.

## 1. Entity

| Field | Notes |
|---|---|
| Entity type | None (individual) / sole proprietorship / corporation. Decides who is legally "the operator" and whose name goes on the policy pages |
| Legal name and trade name | Exactly as registered |
| Business registration number | Required on many commerce and store listings |
| Representative | Name as registered |
| Registered address | Some jurisdictions require it on the site footer when selling |
| Business category / codes | Check that "online service / software / e-commerce" is covered before launching paid features |
| Size facts | Headcount, capital, revenue band. Several obligations switch on or off by size (see section 3) |
| Tax and payout account | For platform payouts (ads, app stores, payment gateways) |
| Contact channels | A monitored email for privacy and legal requests, separate from personal email |

## 2. Registrations that depend on what the service does

| If the service… | Check |
|---|---|
| Sells anything online (subscriptions, digital goods, in-app purchases) | E-commerce / mail-order seller registration, seller info in footer, refund policy |
| Is an app on a store | Developer account type (individual vs organization) must match how you receive money; it usually cannot be changed later |
| Provides a communications or hosting-type service | Value-added telecom registration rules (small operators are often exempt) |
| Uses location data | Location-information business registration |
| Targets minors or may attract them | Parental-consent rules, age gates |
| Processes health, biometric, or other sensitive data | Separate consent, stricter security measures, possibly an impact assessment |

## 3. Data-protection roles

Each role needs a named person, a contact, and the date of appointment. On a solo or very small team, one person usually holds all of them; write that down rather than leaving the fields empty.

| Role | What it is | When it is required (verify for your jurisdiction) |
|---|---|---|
| **Privacy officer** (Korea: CPO, 개인정보 보호책임자) | Owns personal-data handling: requests, vendor checks, breach decisions. Named in the privacy policy | Korea: every personal-data handler. Small businesses meeting the "small business owner" (소상공인) definition may skip appointment, in which case the owner/representative *is* the officer. Very large handlers must also file the appointment with the regulator |
| **CISO** (정보보호 최고책임자) | Owns information security of the service | Korea: information-and-communications service providers; filing with the ministry is waived for small operators (e.g. capital ≤ KRW 100M, small enterprises), in which case the owner/representative is deemed the CISO. Medium-sized and larger providers must appoint and file |
| **DPO** (GDPR Art. 37) | Independent advisor on GDPR compliance | Only when core activities involve large-scale regular monitoring of people or large-scale sensitive data, or for public bodies. Most small apps do not need one, but should record that assessment |
| **EU / UK representative** (GDPR Art. 27) | Local contact for regulators and users | When you have no establishment in the EU/UK but offer services to or monitor people there, with narrow exemptions for occasional, low-risk processing |
| **Breach contact** | Who decides and notifies when data leaks | Always. Note the regulator notification deadlines for each market you serve |

Korean rules above were checked against current statutes and practitioner summaries in December 2026 (Personal Information Protection Act Art. 31 and Enforcement Decree Art. 32; Information and Communications Network Act Art. 45-3 and Decree Art. 36-7). Thresholds change; re-check before each launch and when headcount or capital grows.

## 4. Data-operations records to keep

Short, living documents. Each one should be updatable in minutes when something changes.

- **Processing inventory**: the data table from `legal-pages.md`, one per service
- **Processor / vendor list**: vendor, what it receives, region, contract or DPA link, date reviewed
- **Cross-border transfer list**: which vendors process data outside the home country
- **Access list**: who can read production data, logs, analytics, ad accounts; review when people change
- **Retention schedule**: what is deleted when, and how (manual request vs automatic expiry)
- **Request log**: access/deletion requests received, date, action, response date
- **Incident log and response steps**: who to call, how to assess, notification deadlines, template messages
- **Consent and posting records**: user or acquaintance consent for marketing content

## 5. Reuse across services

- The privacy policy's operator, contact, and officer articles are filled from this profile, never retyped.
- When a new service launches under the same entity, copy sections 3 and 4 and add only the service-specific inventory and vendors.
- When the entity changes (sole proprietorship → corporation, new representative, address change), update this profile first, then every policy page, store listing, and ad account that shows it.
