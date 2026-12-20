# public-launch-readiness

## Goal

Take a service built mostly with AI coding agents from a working deploy to a public launch: legal pages and consent, production hardening, link previews and SEO, analytics, social accounts, and the first ad round. Each item is verified against the code and the live site.

## When to use

1. You built a web service with Claude Code, Cursor, Codex, or similar and want to know what is missing before opening it to the public.
2. You need a privacy policy and terms that match what the code actually does.
3. You are about to open Instagram / Threads / TikTok accounts and run the first ads.
4. A release changed data handling or tracking, and the policy pages may now be wrong.

## Modes

Plan, Audit, Draft, Drift check. See [`SKILL.md`](SKILL.md).

## Files

- [`SKILL.md`](SKILL.md): procedure in launch order (working setup → legal → consent → hardening → share/SEO → analytics → channels → ads → launch gate)
- [`references/legal-pages.md`](references/legal-pages.md): data inventory table, privacy and terms article structures, drift-check prompts
- [`references/launch-checklist.md`](references/launch-checklist.md): audit items with verification commands
- [`references/channel-launch.md`](references/channel-launch.md): account setup, channel kit, opening order, first paid round, review

Not legal advice. The skill drafts and finds gaps; the operator decides and publishes.
