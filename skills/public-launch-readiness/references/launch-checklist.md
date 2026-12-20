# Launch checklist (Audit mode)

Run against the repo **and** the production URL. Replace `$URL` with the canonical origin.

## 0. Launch canvas

| # | Item | How to verify |
|---|---|---|
| 0.1 | Canvas filled and dated; unknowns listed as open decisions | `references/lean-canvas-to-launch.md` template |
| 0.2 | Each channel justified by the customer segment | Canvas sections 2 and 5 |
| 0.3 | Revenue entry matches legal scope and consent design | Canvas section 6 vs terms, privacy vendors, banner |
| 0.4 | Cost per core action known; rate limit and budget caps derived from it | Canvas section 7 vs limiter config |
| 0.5 | Customer metric = KPI event in code; business metric = ad review thresholds | Canvas sections 8–9 vs analytics and channel plan |
| 0.6 | Bio, ad copy, landing headline use the canvas value proposition | Read side by side |

## 1. Working setup

| # | Item | How to verify |
|---|---|---|
| 1.1 | Single architecture doc + handoff log exist and are current | Read `CLAUDE.md` / `WORKLOG.md`; last WORKLOG entry matches latest commits |
| 1.2 | Local branch matches `origin` | `git fetch && git status -sb` |
| 1.3 | No API keys in client bundle | `grep -r "sk-\|AIza\|secret" .next/static` (adapt to framework); check env var prefixes like `NEXT_PUBLIC_` |
| 1.4 | Persistent logs go to a real store | grep for `fs.writeFile` in server code |

## 2. Operator profile

| # | Item | How to verify |
|---|---|---|
| 2.1 | Entity type, registered name, registration number, representative recorded | `references/operator-profile.md` section 1 filled; DECISION if missing |
| 2.2 | Monitored privacy/legal contact email | Send a test message and confirm someone receives it |
| 2.3 | Registrations triggered by the service checked (selling, app store, location, minors, sensitive data) | Section 2 table: each row PASS or N/A with reason |
| 2.4 | Privacy officer, CISO, DPO, EU/UK representative, breach contact: named or "not required" with reason | Section 3 table |
| 2.5 | Vendor list, access list, retention schedule, request log, incident steps exist | Section 4 files |

## 3. Legal

| # | Item | How to verify |
|---|---|---|
| 3.1 | Data inventory exists with code refs | `references/legal-pages.md` table filled |
| 3.2 | Privacy policy and terms reachable from every page | `curl -s $URL | grep -i "privacy\|terms"`; footer links |
| 3.3 | Every third party in code appears in the policy | Compare script tags/SDK imports with Article 5 |
| 3.4 | Data promises in UI match code | grep UI strings for "never", "not stored", "deleted" and trace each |
| 3.5 | Minimum age, governing law filled by owner; operator and contact match the operator profile | DECISION if missing |
| 3.6 | Effective date present | Read pages |
| 3.7 | Payments scope reviewed (if selling) | DECISION / N/A |

## 4. Consent

| # | Item | How to verify |
|---|---|---|
| 4.1 | Banner with accept, decline, and a later "change" link | Fresh incognito load on production |
| 4.2 | No ad/advertising cookies before consent | DevTools → Application → Cookies on first load |
| 4.3 | Every tracking/ad component reads consent | grep each third-party component for the consent hook |
| 4.4 | Consent update reaches every vendor | Accept and decline; inspect network calls (`gcs=` param for Google, pixel calls) |
| 4.5 | Verification tags (`ads.txt`, meta) not behind consent | `curl $URL/ads.txt`; `curl -s $URL | grep verification` |

## 5. Hardening

| # | Item | How to verify |
|---|---|---|
| 5.1 | Rate limit on paid API routes | Loop requests: `for i in $(seq 1 15); do curl -s -o /dev/null -w "%{http_code}\n" -X POST $URL/api/<route>; done` → expect 429 after the limit |
| 5.2 | Canonical redirects | `curl -sI https://www.<domain>` → 308 to canonical; repeat for each alias |
| 5.3 | Security headers | `curl -sI $URL | grep -i "x-frame\|content-security\|x-content-type\|referrer\|permissions"` |
| 5.4 | Access protection off, env vars live | Load `$URL` logged out; run one real core action |
| 5.5 | LLM errors handled | Structured output schema in code; retry only on 429/503; no raw provider text in UI |
| 5.6 | 404 and error pages | `curl -s -o /dev/null -w "%{http_code}" $URL/does-not-exist` → 404 with a real page |

## 6. Share and discovery

| # | Item | How to verify |
|---|---|---|
| 6.1 | OG image renders on production | `curl -s -o og.png -w "%{http_code} %{content_type}\n" "$URL/<og-route>"` → 200 image/png; open the file |
| 6.2 | Preview in real messengers | Paste link in the target messengers; check image and title |
| 6.3 | Core flow in in-app browsers | Real iOS + Android, from each source app; fallback guidance shows when blocked |
| 6.4 | sitemap / robots / canonical | `curl $URL/sitemap.xml`, `curl $URL/robots.txt`; no client-only state pages in sitemap |
| 6.5 | Structured data valid | Rich-results test on key pages |
| 6.6 | Shared images carry domain + handle | Generate one and look |

## 7. Analytics

| # | Item | How to verify |
|---|---|---|
| 7.1 | One KPI event defined and fired from code | grep event name; trigger it on production; see it in realtime view |
| 7.2 | Every funnel step has an event | Funnel line vs. event list |
| 7.3 | UTM on bio and every ad URL | Read links in place |
| 7.4 | Three-source cross-check done once | Same date range: cookieless counter vs consented analytics vs server log |
| 7.5 | Daily read-only review scheduled | See `service-delta-review` |

## 8–9. Channels and ads

| # | Item | How to verify |
|---|---|---|
| 8.1 | Handles reserved on all candidate channels | List with URLs |
| 8.2 | Bio, link with UTM, profile image set | Open each profile logged out |
| 8.3 | 6+ real posts before ads | Profile grid |
| 8.4 | Posting consent records kept | Folder or note with screenshots |
| 9.1 | Ad objective matches KPI | Ad manager: traffic / landing-page views |
| 9.2 | Budget is on the intended campaign only | Ad manager: list all active campaigns and spend |
| 9.3 | Ad audio licensed | Sound collection only |
| 9.4 | Review date and two thresholds written down | Plan doc |
