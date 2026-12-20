# public-launch-readiness

## Goal

Take a service built mostly with AI coding agents from a working deploy to a public launch: legal pages and consent, production hardening, link previews and SEO, analytics, social accounts, and the first ad round. Each item is verified against the code and the live site.

## When to use

1. You need one page that says who the service is for, how it reaches them, and how it pays for itself, so policy, copy, and metrics stay consistent.
2. You built a web service with Claude Code, Cursor, Codex, or similar and want to know what is missing before opening it to the public.
3. You need to record who operates the service (entity, registrations, privacy officer, CISO) once and reuse it across services.
4. You need a privacy policy and terms that match what the code actually does.
5. You are about to open Instagram / Threads / TikTok accounts and run the first ads.
6. A release changed data handling or tracking, and the policy pages may now be wrong.

## Modes

Plan, Audit, Draft, Drift check. See [`SKILL.md`](SKILL.md).

## Files

- [`SKILL.md`](SKILL.md): procedure in launch order (launch canvas → working setup → operator profile → legal → consent → hardening → share/SEO → analytics → channels → ads → launch gate)
- [`references/lean-canvas-to-launch.md`](references/lean-canvas-to-launch.md): one-page Lean Business Canvas as launch input, fill order, consistency checks, which canvas changes count as pivots and what to re-check
- [`references/operator-profile.md`](references/operator-profile.md): entity facts, registrations triggered by the service, data-protection roles (privacy officer/CPO, CISO, DPO, EU representative), data-operations records, reuse across services
- [`references/legal-pages.md`](references/legal-pages.md): data inventory table, privacy and terms article structures, drift-check prompts
- [`references/launch-checklist.md`](references/launch-checklist.md): audit items with verification commands
- [`references/channel-launch.md`](references/channel-launch.md): account setup, channel kit, opening order, first paid round, review

Not legal advice. The skill drafts and finds gaps; the operator decides and publishes.
