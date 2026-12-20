# Launch canvas: one page that every launch artifact reads from

A one-page Lean Business Canvas, filled before the launch work starts and kept current. The point is not the canvas itself. Policy pages, bios, ad copy, analytics events, and budget all make claims about the same few things: who the service is for, what problem it solves, how it reaches people, and how it pays for itself. When those claims come from one page, they stay consistent, and when the page changes you know what else must change.

Section names follow the Lean Business Canvas used in Pivotal / VMware Tanzu Labs practice (which splits metrics into customer and business metrics). The guidance below is specific to launching a small service.

## Fill order and launch questions

Fill in this order. Write one or two lines per section. If a section cannot be filled, that is an owner decision, not something to invent.

| # | Section | Launch question | Feeds |
|---|---|---|---|
| 1 | **Problem** | What does the user try to do today, and what goes wrong? (top 1–3) | Ad hook, first line of bio, landing headline |
| 2 | **Customer segment** | Who exactly, where, in which language? Who is the first reachable group (early adopters)? | Channel choice, ad targeting, minimum age, language of policy pages |
| 3 | **Value proposition** | One sentence: what they get, in their words | Bio, ad headline, OG text, app-store subtitle |
| 4 | **Solution** | The smallest flow that delivers the value (e.g. one photo → one suggestion) | Core-action event, demo reel script, data inventory |
| 5 | **Channels** | Where this segment already spends time, and why that channel reaches them | Accounts to open, paid channel, in-app browsers to test |
| 6 | **Revenue streams** | Free, ads, subscription, one-time purchase, none yet? | Legal scope (seller registration, refund policy, terms), consent design (ads), store account type |
| 7 | **Cost structure** | Cost per core action (LLM/API, storage), fixed monthly costs, ad budget | Rate limits, budget caps, provider choice |
| 8 | **Customer metrics** | Which event proves a user got the value? | The KPI event in analytics |
| 9 | **Business metrics** | Acquisition cost per core action, revenue per user, monthly burn | Ad review thresholds, go/stop decisions |
| 10 | **Unfair advantage** | What others cannot easily copy (optional for a first launch) | Positioning only |

## Consistency checks

Run these after filling the canvas and again before launch:

- **Segment ↔ channel**: each channel is justified by where the segment is. If ad auto-targeting sends most traffic to a group outside the segment, read the canvas before changing tone or localization.
- **Problem / value ↔ copy**: bio, ad copy, and landing headline say the same value in the same words.
- **Solution ↔ data inventory**: the privacy policy's purposes match the solution; nothing is collected that the solution does not need.
- **Revenue ↔ legal and consent**: ads imply ad consent and ad-network disclosures; paid features imply seller registration, refund terms, and payment processors in the vendor list. "No revenue yet" is a valid entry and keeps those sections out of scope.
- **Cost ↔ hardening**: rate limits and budget caps are set from the cost per core action, not guessed.
- **Customer metric ↔ analytics**: the KPI event exists in code and fires in production.
- **Business metric ↔ ad review**: the two-week review thresholds come from this section.

## Canvas changes are pivots

Treat any change to Problem, Customer segment, Value proposition, Solution, or Revenue streams as a pivot, and run the Drift check:

| Canvas change | Re-check |
|---|---|
| Segment or language | Channels, ad targeting, policy languages, minimum age |
| Value or solution | Bios, pinned posts, ad copy, OG text, FAQ, data inventory, KPI event |
| Revenue added or removed | Terms, privacy policy (ad networks, payment processors), consent banner, operator profile registrations |
| Cost changes (new model, new provider) | Vendor list, cross-border transfers, rate limits |

Example from a real launch: removing all in-app ads to rethink the business model meant deleting ad components, removing the ad loader from the consent layer, and rewriting the privacy policy's ad-network clauses in the same change. A later shift from "score your makeup" to "one suggestion from what you own" made old score-based posts and ad creatives wrong, and they had to be archived before the next ad round.

## Template

```markdown
# Launch canvas — <service> — updated YYYY-MM-DD

1. Problem:
2. Customer segment (early adopters):
3. Value proposition:
4. Solution (core flow):
5. Channels (and why):
6. Revenue streams:
7. Cost structure (per core action / monthly / ads):
8. Customer metric (event name):
9. Business metrics (thresholds):
10. Unfair advantage:

Open decisions:
Changed since last version:
```
