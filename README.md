# feasible-skills

PM/QA workflows I've built and used while working on [Feasible Research](https://research.feasible.kr), packaged as [Claude Code / OpenClaw Skills](https://code.claude.com/docs/en/skills). Anything tied to a specific client or project has been generalized out — what's here is meant to be dropped into other products and teams as-is.

## Skills

| Skill | What it does | When to use it |
|---|---|---|
| [`user-story-mapping`](skills/user-story-mapping/SKILL.md) | Builds a user story map around the user journey (Jeff Patton framework) | When you need to organize a backlog/MVP scope around user workflows |
| [`story-authoring`](skills/story-authoring/SKILL.md) | Turns ideas, feature requests, design work, bugs, chores, and releases into current-state-verified, testable stories without inventing missing decisions | Before creating or revising an issue that needs type selection, splitting, user-value framing, or acceptance criteria |
| [`product-spec`](skills/product-spec/SKILL.md) | Reverse-engineers a product from screenshots/usage into a Business Discovery doc + a Product Spec doc | When an existing product's feature definitions aren't documented anywhere |
| [`feasible-lab-prd`](skills/feasible-lab-prd/SKILL.md) | Generates an Acceptance-Criteria-centric PRD draft | When you need to quickly draft a Markdown PRD for a new feature/project |
| [`functional-tc-authoring`](skills/functional-tc-authoring/SKILL.md) | Writes manual-QA functional test-case sheets grounded in the actual frontend code | When you need TCs pulled accurately from the code, not guessed from the UI |
| [`browser-agent-smoketest`](skills/browser-agent-smoketest/SKILL.md) | Writes a full-cycle smoke test as a prompt an AI browser agent (e.g. Claude in Chrome) can execute on its own | When you need a quick "is the whole service still working" pass after a deploy, run by an AI instead of a human |
| [`policy-doc`](skills/policy-doc/SKILL.md) | Generates and maintains service policy docs (PRD/TC → policy.md), verified against code | When planning and actual implementation have drifted and you need to reconcile the policy doc |
| [`ai-usage-retro`](skills/ai-usage-retro/SKILL.md) | Weekly/monthly feedback loop with two lenses: how you hand work to your agent (your real messages) and how the tool is set up (settings, sessions, automations, versions). Suggests better prompts, models, setup changes, and new features, and asks how last time's suggestions went | On a recurring cadence, to keep improving how you work with your AI agents. Follow-up to `openclaw-usage-review`, which covers the tool side for OpenClaw |
| [`performance-review-project`](skills/performance-review-project/SKILL.md) | Creates a project workspace that connects hypotheses, work records, release dates, outcome metrics, and evidence into a repeatable review loop | When you want to review what a project changed, not only what the team did, using MCP, local exports, or manual sources with Claude Code, Codex, OpenClaw, or another agent |
| [`idea-prioritization`](skills/idea-prioritization/SKILL.md) | Separates open exploration from selection; uses a 4-axis qualitative check and scores only when inputs support it | When you have a defined idea to evaluate or several candidates to prioritize |
| [`competitor-research`](skills/competitor-research/SKILL.md) | Finds direct competitors and substitutes from the customer's core job, separating them from surface-level lookalikes | When checking whether an idea already exists or whether its difference is real |
| [`repo-investigation`](skills/repo-investigation/SKILL.md) | Traces a feature across code and deployment, then judges whether a specific user can use it in a named environment | When code presence and actual availability may differ |
| [`org-diagnosis-pivot`](skills/org-diagnosis-pivot/SKILL.md) | Two-phase: a 40-question diagnostic bank to turn a vague complaint into facts, then a pivot-decision frame to judge direction | Evaluating a company to join, clarifying a vague in-tenure complaint, or deciding whether a stalled product should pivot |
| [`public-launch-readiness`](skills/public-launch-readiness/SKILL.md) | Takes an AI-built ("vibe-coded") service to a public launch in order: a one-page Lean Business Canvas as launch input, agent working setup, operator profile (entity, registrations, CPO/CISO/DPO roles), data inventory → privacy policy and terms, consent, production hardening, link previews/SEO, analytics, social accounts, first ad round. Every item is verified against the code and the live site | Before opening a service to the public, when drafting policy pages, or after a release that changed data handling or tracking |
| [`service-delta-review`](skills/service-delta-review/SKILL.md) | Sets up a recurring, read-only job that reads only the data that arrived since the last run (AI outputs, sessions, feedback, analytics), cross-checks sources, and alerts only when something is worth attention. Covers Hermes, OpenClaw, Claude Code, and plain cron | When a live service stores user-facing results or feedback and you want an agent to review the new ones daily without sending "nothing changed" noise |
| [`openclaw-usage-review`](skills/openclaw-usage-review/SKILL.md) | Reviews how you actually used OpenClaw this week and suggests features and settings to try, tells you what became usable after an upgrade, and keeps settings pinned to written reasons | When you self-host OpenClaw and suspect you're only using a fraction of it, or just upgraded and want to know what's new for you |
| [`ux-writing-brand-voice`](skills/ux-writing-brand-voice/SKILL.md) | Writes and reviews UI copy against 7 baseline guidelines, and runs a team workshop to define brand voice and tone (benchmark, interviews, core values, persona, channel messages) | When you write or review product copy, or a product has no voice document yet |
| [`localization-system`](skills/localization-system/SKILL.md) | Designs a multi-language UI system (structure/rules/glossary split, key naming formula) and runs translate / review / Q&A with a 5-item checklist | When you set up localization, or translate and review UI strings consistently |
| [`linear-sheets-gantt`](skills/linear-sheets-gantt/SKILL.md) | Explains the Google Sheets Gantt workaround for Linear's limited schedule views, states its limits (no planned start date), and builds the scheduled sync on request | When someone needs a date-based Gantt of Linear issues and the built-in views are not enough |

Each skill's `SKILL.md` has the full procedure; some also ship templates under `references/`.

## Usage

If you use Claude Code or OpenClaw, copy the skill folder you want straight into your workspace's skills directory.

```bash
git clone https://github.com/seahopark/feasible-skills.git
cp -r feasible-skills/skills/product-spec ~/your-workspace/skills/
```

## License

MIT — use it, fork it, adapt it.
