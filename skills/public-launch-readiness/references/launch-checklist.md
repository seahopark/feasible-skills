# Launch checklist (Audit mode)

Run against the repo **and** the production URL. Replace `$URL` with the canonical origin.

## 0. Working setup

| # | Item | How to verify |
|---|---|---|
| 0.1 | Single architecture doc + handoff log exist and are current | Read `CLAUDE.md` / `WORKLOG.md`; last WORKLOG entry matches latest commits |
| 0.2 | Local branch matches `origin` | `git fetch && git status -sb` |
| 0.3 | No API keys in client bundle | `grep -r "sk-\|AIza\|secret" .next/static` (adapt to framework); check env var prefixes like `NEXT_PUBLIC_` |
| 0.4 | Persistent logs go to a real store | grep for `fs.writeFile` in server code |

## 1. Legal

| # | Item | How to verify |
|---|---|---|
| 1.1 | Data inventory exists with code refs | `references/legal-pages.md` table filled |
| 1.2 | Privacy policy and terms reachable from every page | `curl -s $URL | grep -i "privacy\|terms"`; footer links |
| 1.3 | Every third party in code appears in the policy | Compare script tags/SDK imports with Article 5 |
| 1.4 | Data promises in UI match code | grep UI strings for "never", "not stored", "deleted" and trace each |
| 1.5 | Minimum age, operator, contact filled by owner | DECISION if missing |
| 1.6 | Effective date present | Read pages |
| 1.7 | Payments scope reviewed (if selling) | DECISION / N/A |

## 2. Consent

| # | Item | How to verify |
|---|---|---|
| 2.1 | Banner with accept, decline, and a later "change" link | Fresh incognito load on production |
| 2.2 | No ad/advertising cookies before consent | DevTools → Application → Cookies on first load |
| 2.3 | Every tracking/ad component reads consent | grep each third-party component for the consent hook |
| 2.4 | Consent update reaches every vendor | Accept and decline; inspect network calls (`gcs=` param for Google, pixel calls) |
| 2.5 | Verification tags (`ads.txt`, meta) not behind consent | `curl $URL/ads.txt`; `curl -s $URL | grep verification` |

## 3. Hardening

| # | Item | How to verify |
|---|---|---|
| 3.1 | Rate limit on paid API routes | Loop requests: `for i in $(seq 1 15); do curl -s -o /dev/null -w "%{http_code}\n" -X POST $URL/api/<route>; done` → expect 429 after the limit |
| 3.2 | Canonical redirects | `curl -sI https://www.<domain>` → 308 to canonical; repeat for each alias |
| 3.3 | Security headers | `curl -sI $URL | grep -i "x-frame\|content-security\|x-content-type\|referrer\|permissions"` |
| 3.4 | Access protection off, env vars live | Load `$URL` logged out; run one real core action |
| 3.5 | LLM errors handled | Structured output schema in code; retry only on 429/503; no raw provider text in UI |
| 3.6 | 404 and error pages | `curl -s -o /dev/null -w "%{http_code}" $URL/does-not-exist` → 404 with a real page |

## 4. Share and discovery

| # | Item | How to verify |
|---|---|---|
| 4.1 | OG image renders on production | `curl -s -o og.png -w "%{http_code} %{content_type}\n" "$URL/<og-route>"` → 200 image/png; open the file |
| 4.2 | Preview in real messengers | Paste link in the target messengers; check image and title |
| 4.3 | Core flow in in-app browsers | Real iOS + Android, from each source app; fallback guidance shows when blocked |
| 4.4 | sitemap / robots / canonical | `curl $URL/sitemap.xml`, `curl $URL/robots.txt`; no client-only state pages in sitemap |
| 4.5 | Structured data valid | Rich-results test on key pages |
| 4.6 | Shared images carry domain + handle | Generate one and look |

## 5. Analytics

| # | Item | How to verify |
|---|---|---|
| 5.1 | One KPI event defined and fired from code | grep event name; trigger it on production; see it in realtime view |
| 5.2 | Every funnel step has an event | Funnel line vs. event list |
| 5.3 | UTM on bio and every ad URL | Read links in place |
| 5.4 | Three-source cross-check done once | Same date range: cookieless counter vs consented analytics vs server log |
| 5.5 | Daily read-only review scheduled | See `service-delta-review` |

## 6–7. Channels and ads

| # | Item | How to verify |
|---|---|---|
| 6.1 | Handles reserved on all candidate channels | List with URLs |
| 6.2 | Bio, link with UTM, profile image set | Open each profile logged out |
| 6.3 | 6+ real posts before ads | Profile grid |
| 6.4 | Posting consent records kept | Folder or note with screenshots |
| 7.1 | Ad objective matches KPI | Ad manager: traffic / landing-page views |
| 7.2 | Budget is on the intended campaign only | Ad manager: list all active campaigns and spend |
| 7.3 | Ad audio licensed | Sound collection only |
| 7.4 | Review date and two thresholds written down | Plan doc |
