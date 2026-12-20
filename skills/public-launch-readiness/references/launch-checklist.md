# Launch checklist (Audit mode)

Run against the repo **and** the production URL. Replace `$URL` with the canonical origin.

## 0. Working setup

| # | Item | How to verify |
|---|---|---|
| 0.1 | Single architecture doc + handoff log exist and are current | Read `CLAUDE.md` / `WORKLOG.md`; last WORKLOG entry matches latest commits |
| 0.2 | Local branch matches `origin` | `git fetch && git status -sb` |
| 0.3 | No API keys in client bundle | `grep -r "sk-\|AIza\|secret" .next/static` (adapt to framework); check env var prefixes like `NEXT_PUBLIC_` |
| 0.4 | Persistent logs go to a real store | grep for `fs.writeFile` in server code |

## 1. Operator profile

| # | Item | How to verify |
|---|---|---|
| 1.1 | Entity type, registered name, registration number, representative recorded | `references/operator-profile.md` section 1 filled; DECISION if missing |
| 1.2 | Monitored privacy/legal contact email | Send a test message and confirm someone receives it |
| 1.3 | Registrations triggered by the service checked (selling, app store, location, minors, sensitive data) | Section 2 table: each row PASS or N/A with reason |
| 1.4 | Privacy officer, CISO, DPO, EU/UK representative, breach contact: named or "not required" with reason | Section 3 table |
| 1.5 | Vendor list, access list, retention schedule, request log, incident steps exist | Section 4 files |

## 2. Legal

| # | Item | How to verify |
|---|---|---|
| 2.1 | Data inventory exists with code refs | `references/legal-pages.md` table filled |
| 2.2 | Privacy policy and terms reachable from every page | `curl -s $URL | grep -i "privacy\|terms"`; footer links |
| 2.3 | Every third party in code appears in the policy | Compare script tags/SDK imports with Article 5 |
| 2.4 | Data promises in UI match code | grep UI strings for "never", "not stored", "deleted" and trace each |
| 2.5 | Minimum age, governing law filled by owner; operator and contact match the operator profile | DECISION if missing |
| 2.6 | Effective date present | Read pages |
| 2.7 | Payments scope reviewed (if selling) | DECISION / N/A |

## 3. Consent

| # | Item | How to verify |
|---|---|---|
| 3.1 | Banner with accept, decline, and a later "change" link | Fresh incognito load on production |
| 3.2 | No ad/advertising cookies before consent | DevTools → Application → Cookies on first load |
| 3.3 | Every tracking/ad component reads consent | grep each third-party component for the consent hook |
| 3.4 | Consent update reaches every vendor | Accept and decline; inspect network calls (`gcs=` param for Google, pixel calls) |
| 3.5 | Verification tags (`ads.txt`, meta) not behind consent | `curl $URL/ads.txt`; `curl -s $URL | grep verification` |

## 4. Hardening

| # | Item | How to verify |
|---|---|---|
| 4.1 | Rate limit on paid API routes | Loop requests: `for i in $(seq 1 15); do curl -s -o /dev/null -w "%{http_code}\n" -X POST $URL/api/<route>; done` → expect 429 after the limit |
| 4.2 | Canonical redirects | `curl -sI https://www.<domain>` → 308 to canonical; repeat for each alias |
| 4.3 | Security headers | `curl -sI $URL | grep -i "x-frame\|content-security\|x-content-type\|referrer\|permissions"` |
| 4.4 | Access protection off, env vars live | Load `$URL` logged out; run one real core action |
| 4.5 | LLM errors handled | Structured output schema in code; retry only on 429/503; no raw provider text in UI |
| 4.6 | 404 and error pages | `curl -s -o /dev/null -w "%{http_code}" $URL/does-not-exist` → 404 with a real page |

## 5. Share and discovery

| # | Item | How to verify |
|---|---|---|
| 5.1 | OG image renders on production | `curl -s -o og.png -w "%{http_code} %{content_type}\n" "$URL/<og-route>"` → 200 image/png; open the file |
| 5.2 | Preview in real messengers | Paste link in the target messengers; check image and title |
| 5.3 | Core flow in in-app browsers | Real iOS + Android, from each source app; fallback guidance shows when blocked |
| 5.4 | sitemap / robots / canonical | `curl $URL/sitemap.xml`, `curl $URL/robots.txt`; no client-only state pages in sitemap |
| 5.5 | Structured data valid | Rich-results test on key pages |
| 5.6 | Shared images carry domain + handle | Generate one and look |

## 6. Analytics

| # | Item | How to verify |
|---|---|---|
| 6.1 | One KPI event defined and fired from code | grep event name; trigger it on production; see it in realtime view |
| 6.2 | Every funnel step has an event | Funnel line vs. event list |
| 6.3 | UTM on bio and every ad URL | Read links in place |
| 6.4 | Three-source cross-check done once | Same date range: cookieless counter vs consented analytics vs server log |
| 6.5 | Daily read-only review scheduled | See `service-delta-review` |

## 7–8. Channels and ads

| # | Item | How to verify |
|---|---|---|
| 7.1 | Handles reserved on all candidate channels | List with URLs |
| 7.2 | Bio, link with UTM, profile image set | Open each profile logged out |
| 7.3 | 6+ real posts before ads | Profile grid |
| 7.4 | Posting consent records kept | Folder or note with screenshots |
| 8.1 | Ad objective matches KPI | Ad manager: traffic / landing-page views |
| 8.2 | Budget is on the intended campaign only | Ad manager: list all active campaigns and spend |
| 8.3 | Ad audio licensed | Sound collection only |
| 8.4 | Review date and two thresholds written down | Plan doc |
