---
name: public-launch-readiness
description: |
  Take a service built mostly with AI coding agents ("vibe coding") from "it works on
  my deploy URL" to a public launch: legal pages and consent, production hardening,
  share/SEO/analytics plumbing, social accounts, and the first acquisition push.
  Every item is checked against the actual code and the live site, not against what
  the agent says it did.

  Use when:
  - "I built this with Claude Code / Cursor / Codex. What do I need before I open it to the public?"
  - "Write a privacy policy and terms for my service"
  - "Run a launch checklist on this repo" / "Is this ready to go public?"
  - "I'm about to start Instagram / Threads / TikTok and ads for this service. What do I set up first?"
  - After a feature change, to check whether the policy pages still match what the code does
---

# Public Launch Readiness Skill

A vibe-coded service usually works before it is ready. The agent builds the feature path fast. Nobody asks it for the parts a stranger, a regulator, a crawler, a bot, or an ad platform will touch: what the service does with personal data, what happens when someone calls the API 10,000 times, what the link preview looks like in a messenger, whether the analytics actually fire after a cookie banner.

This skill covers those parts in launch order. It came out of launching a small AI web app (camera upload → LLM analysis → shareable result card) as a solo builder with two coding agents working on the same repo. The pitfalls listed below all happened in that launch.

**This is not legal advice.** The skill produces drafts and a gap list. A person accountable for the service decides what to publish, and anything involving payments, minors, health data, or a regulated industry should be reviewed by a lawyer.

## Modes

Ask which one the user wants if it is not obvious.

| Mode | Input | Output |
|---|---|---|
| **Plan** | An idea or early prototype | A filled launch canvas, then a launch plan: which sections below apply, in order, with owner decisions marked |
| **Audit** | A repo + a live URL | A pass/fail/unknown table for every applicable checklist item, each with evidence (file:line, curl output, screenshot) |
| **Draft** | Audit results | Privacy policy, terms, cookie banner copy, channel kit drafts |
| **Drift check** | A merged change, a release, or a canvas change | Which policy sentences, consent behavior, or analytics events the change made untrue |

## Core principles

1. **Policy follows code, not the other way round.** Write the privacy policy from a data inventory you built by reading the code (what is sent where, what is stored, for how long), not from what the service is supposed to do. Every time data handling changes, the policy changes in the same release. "We never store your photos" must be grep-verifiable.
2. **Verify on the live site.** An agent's "done" report, a passing build, and a working local dev server are not evidence that production works. Check the deployed URL with curl, a real phone, and the in-app browsers your users will come from.
3. **One owner decision per gate.** The agent drafts and checks. The human decides: contact identity, minimum age, jurisdiction, what to collect, ad budget, which accounts to open. Mark these as decisions, never fill them in silently.
4. **Fix the package before buying traffic.** Paid traffic on a broken funnel, an empty profile grid, or untracked events is money spent on nothing you can learn from.
5. **Measure one thing that means "used it".** Pick a single event that proves a visitor got the core value (e.g. `analysis_complete`, `first_card_created`). Followers, page views, and profile visits are not that event.

## Procedure

Work through the sections in order. Skip a section only when you can state why it does not apply (e.g. "no accounts, no payments").

### 0. Launch canvas (input to every later step)

See [`references/lean-canvas-to-launch.md`](references/lean-canvas-to-launch.md).

Fill a one-page Lean Business Canvas before the launch work: problem, customer segment, value proposition, solution, channels, revenue streams, cost structure, customer metrics, business metrics, unfair advantage. Policy pages, bios, ad copy, the KPI event, rate limits, and the ad budget all read from it.

- Run the consistency checks in the reference (segment ↔ channel, revenue ↔ legal and consent, cost ↔ rate limits, metrics ↔ analytics and ad review).
- "No revenue yet" is a valid entry and keeps seller registration and payment terms out of scope until it changes.
- A change to problem, segment, value, solution, or revenue is a pivot: run Drift check across policy pages, channel copy, and analytics in the same release.

### 1. Working setup for agent-built code

Do this first, because the later sections touch the same files from several sessions.

- **One architecture doc and one handoff log.** Keep a single source for architecture and conventions (e.g. `CLAUDE.md`) and a separate append-only `WORKLOG.md` where every agent session leaves a 3-line note: what changed, why, what is left. Rules files for other agents (e.g. `.agent/rules/`) point to the same two files.
- **Fetch before every session.** When two agents or two machines push to one repo, start each session with `git fetch` and compare with `origin`. If a push is rejected, read the remote diff for the same files before merging. Never force-push over it. Real case: a policy rewrite collided with another agent's design-system refactor of the same two pages; a force-push would have reverted the whole redesign.
- **Assign surfaces.** Decide which agent or person owns which areas (UI, tracking/ads code, policy pages). Overlap without assignment produced the same error-handling logic written twice in one day.
- **Secrets stay server-side.** LLM and third-party API keys live in server routes and platform environment variables, never in client bundles. Check the built client output, not only the source.
- **Persistent storage is real storage.** Serverless platforms have read-only or ephemeral filesystems. Logging to a local file "works" locally and silently fails in production. Use a managed store (Redis, Postgres, KV) for anything you need to read later.

### 2. Operator profile (before any legal page)

See [`references/operator-profile.md`](references/operator-profile.md).

Legal pages need facts about the operator that the code cannot tell you, and the same facts are reused by every later service, store listing, and ad account. Collect them once and keep them in one place.

1. **Entity**: individual, sole proprietorship, or corporation; registered name, registration number, representative, address, business category, size facts (headcount, capital, revenue band), a monitored contact email.
2. **Registrations triggered by what the service does**: online selling, app-store developer account type, location data, minors, sensitive or biometric data.
3. **Data-protection roles**: privacy officer (Korea: CPO), CISO, GDPR DPO, EU/UK representative, breach contact. Small operators are often exempt from appointing or filing, in which case the owner/representative holds the role by law. Record the name anyway, and record why a role is not required.
4. **Data-operations records**: processing inventory, vendor list, cross-border transfers, access list, retention schedule, request log, incident steps.

Missing facts are owner decisions. Do not draft operator or officer articles with placeholders that might get published.

### 3. Data inventory → legal pages

See [`references/legal-pages.md`](references/legal-pages.md) for article-by-article structures.

1. **Build the data inventory from code.** For each input (photos, text, device info, cookies, analytics IDs, feedback), record: where it is sent (your server, LLM provider, analytics vendors), whether and where it is stored (server DB, browser storage, nowhere), retention, and who can access it (e.g. anyone holding a share link). Grep for storage calls (`localStorage`, `indexedDB`, `fetch(`, DB clients, logging) and for every third-party script tag.
2. **List third parties.** LLM API, hosting, analytics (GA4, Vercel, PostHog), tag managers, ad pixels (Meta, TikTok), ad networks, databases, rate-limit stores. Each one appears in the privacy policy and, if it sets cookies or tracks, in the consent layer.
3. **Owner decisions** (ask, do not assume; operator facts come from the profile in step 2):
   - Minimum age (check the target markets' rules; 13/14/16 differ)
   - Governing law and jurisdiction
   - Whether you need data-subject request handling (access/deletion). If you store nothing personal and have no accounts, say so precisely and still give a contact for deletion requests of anything that is logged.
4. **Draft privacy policy and terms as numbered articles**, not narrative prose. Numbered articles are what readers, reviewers, and ad-network crawlers expect, and they make later edits traceable ("Article 6 changed on 2026-11-17").
5. **Terms must cover user content and AI output**: who owns uploads (the user), the limited license the service needs to process them, who owns the generated result and what the user may do with it (share, post), disclaimers that AI output may be wrong, prohibited uses, liability limits.
6. **Put an effective date and a changelog line** on both pages. Update them in the same commit as the behavior change.
7. **Payments change the scope.** Selling anything (subscriptions, in-app purchases) usually brings business registration, e-commerce/seller disclosures, refund policy, and app-store rules. Treat this as a separate review, not a line in the terms.

### 4. Consent and tracking

1. **Pick a consent model per region before you write the banner.** Common setup: Google Consent Mode v2 with `ad_storage` denied by default everywhere, `analytics_storage` denied by default in EEA/UK/CH and granted elsewhere (only if that is lawful for your markets; this is an owner decision). Update consent dynamically on accept/decline for every vendor (`gtag('consent','update')`, `fbq('consent', ...)`).
2. **Gate every tracking and ad script**, including ones added later by another agent. Real case: the analytics loader was consent-gated, but the ad slot component never imported the consent context and rendered ads after the user declined.
3. **Know what consent does to your numbers.** Blocking all scripts until "Accept" means most visitors never appear in analytics; one launch saw ad-platform landing-page views with zero matching analytics sessions for this reason. A cookieless first-party counter (e.g. Vercel Analytics) gives you a baseline to compare against.
4. **Know what consent does to verification bots.** Ad-network and domain-verification crawlers do not click "Accept". If their verification depends on a script, keep the verification meta tag or `ads.txt` outside the consent gate.
5. **Banner copy**: purpose in one or two sentences, an explicit accept and decline, and a persistent way to change the choice later (footer link). Vendor and region detail belongs in the privacy policy, not the banner.

### 5. Production hardening

See the checklist in [`references/launch-checklist.md`](references/launch-checklist.md) for verification commands.

- **Cost guard on every paid API route.** Rate-limit LLM/vision endpoints per IP (sliding window in Redis or similar) and return the same user-facing error the UI already handles for provider rate limits. Without it, one script can spend your monthly budget.
- **Decide which endpoints are not rate-limited on purpose**, e.g. link-preview image routes that messenger crawlers hit often. Write the reason down.
- **Canonical domain.** Every alias (www, old subdomains, platform default domains) redirects with 308 to one host. Keep preview-deploy URLs reachable for review by redirecting only an explicit list of hosts.
- **Security headers.** At minimum `X-Frame-Options`/`frame-ancestors 'self'`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy` scoped to what you use (e.g. `camera=(self)`). If the service asks for camera or microphone permission, clickjacking is a real risk, not a theoretical one. A full `script-src` CSP breaks tag managers without nonces; add it later with a proper allowlist.
- **Remove access protection** (platform SSO walls, basic auth) and confirm production environment variables are set by loading the live page, not by reading the dashboard.
- **LLM failure behavior.** Use structured output (response schema) instead of regex-parsing JSON. Classify provider errors by status code, retry only on 429/503, never show raw provider errors to users, and do not fill a failed response with fake "fallback" results that look real.
- **Error, 404, and empty states** exist and say what to do next.

### 6. Share and discovery

- **Link previews.** Test the OG image route on production with curl and open the PNG. Real case: the dynamic OG route returned 500 in production for days, so every shared link went out without an image. Debug link-preview renderers with a production build (`build && start`), not the dev server.
- **In-app browsers.** If growth comes from KakaoTalk, Instagram, LINE, or TikTok, test the core flow (camera, upload, login) inside those in-app browsers on real iOS and Android devices. Provide an "open in browser" path when they block features.
- **SEO basics.** `sitemap.xml` with only crawlable pages, `robots.txt`, canonical tags, per-page metadata, JSON-LD where it fits (Article, FAQPage, Breadcrumb), and a few real content pages that answer what the service is for. Ad networks that review content (e.g. AdSense) reject thin single-page apps.
- **Share artifacts carry attribution.** Saved/shared images include the domain and the social handle, so reposts credit you.

### 7. Analytics that answer a question

1. **Write the funnel** in one line: landing → start → core action → value moment → share/return.
2. **Instrument each step** with one named event, fired from code you can grep. Avoid tag-manager-only triggers you cannot see in the repo; one launch had custom events stuck at zero for weeks because of a tag-manager trigger, while page-view events looked fine.
3. **UTM every link you control**: bio link, each ad creative (`utm_content=<creative-id>`), posts.
4. **Cross-check three sources** on the same date range: a cookieless counter, consented analytics, and your own server log of core actions. They will differ; know why before you trust any of them.
5. **Read it daily without noise.** A scheduled read-only review of new sessions and feedback (see `service-delta-review`) turns raw logs into product decisions.

### 8. Accounts and channel setup

See [`references/channel-launch.md`](references/channel-launch.md).

- Reserve the same handle on every channel you might use, even ones you will not post on yet.
- Decide the voice and point of view for the official account before the first post: a brand account introduces users' cases in third person and ends with a call to action. It does not post "I tried this" reviews.
- Build a small channel kit: bio per platform, link with UTM, profile image, highlight covers, 6+ posts that show real results before any ad runs.
- Get written consent from anyone whose content you post, keep the record, and promise removal on request.

### 9. First acquisition push

- Fill the profile grid before ads, so a visitor who taps through from an ad sees what the service does.
- Choose the ad objective that matches the KPI: traffic optimized for landing-page views, not profile visits. One campaign optimized for profile visits produced 423 profile visits and 8 link clicks.
- Check where the budget actually goes. One "paused for insufficient funds" campaign turned out to have spent the top-up on a different campaign with the wrong objective.
- Use licensed audio in ads (business accounts cannot use trending tracks in ads).
- Set a short review window (e.g. 2 weeks) with two numbers decided in advance: link CTR and share of paid sessions that reach the core event. Low CTR → fix the message. Good CTR, low completion → fix the landing page or in-app flow.

### 10. Launch gate and after launch

- Run the checklist in Audit mode and resolve every "fail" and "unknown" or record why it is accepted.
- After launch, run **Drift check** on every release that touches data handling, third parties, tracking, or what the UI promises. Typical drift: a feature starts storing photos on the device, but the policy and FAQ still say "never stored".

## Output format

**Audit** — one table per section:

| # | Item | Status | Evidence | Fix / decision needed |
|---|---|---|---|---|
| 5.1 | Rate limit on `/api/analyze` | FAIL | no limiter in `src/app/api/analyze/route.ts` | Add IP sliding window, reuse rate-limit error code |

Status values: `PASS`, `FAIL`, `UNKNOWN` (could not verify; say what is needed), `N/A` (with reason), `DECISION` (owner must choose).

End with: decisions waiting for the owner, then unverified items. Do not hedge inside the table.

**Draft** — the full page text in the service's language(s), plus a list of every factual claim in the draft mapped to the code location that makes it true.

## Pitfalls

- Treating an agent's completion message as verification. Read the code and load the live URL.
- Writing the policy from the product brief. Briefs describe intent; the policy must describe behavior.
- Fixing consent in one component and missing another that renders third-party content.
- Running ads before tracking works, then trying to diagnose four layers (analytics, server logs, code, ad account) at once. Check them in that order and do not blame the code until each layer is checked.
- Reusing the same "launch" copy after a pivot. When the product changes (scores removed, face photo optional, ads removed), policy, terms, store text, bios, and pinned posts all change with it.
