# Grok Bot team template

A copy-ready structure for running a small business with a team of specialist Grok Bots: clear roles, clear handoffs, and human gates on ads, spend, emails, bookings and outreach.

Built with Grok Bot. Built for a real cleaning business (Maid To Order Cleaning Services) and a band (IndieStructible), run by one person. This is the generic version: no accounts, credentials or customer data are included.

## Set it up in 5 steps

1. Create one bot per row in the roster below and paste in its role file from `roles/`.
2. Replace every `[YOUR BUSINESS]`, `[YOUR OWNER]` and `[YOUR CHANNELS]` placeholder.
3. Copy `briefs/TEMPLATE.md` to `briefs/<role>.md` for each bot and paste the owner's long standing brief there, verbatim. Each bot reads that file at the start of work.
4. Give each bot only the connected apps its role needs. Keep credentials server-side and never paste them into chat. Paste `rules.md` into every bot's instructions (or a shared brief all bots read first).
5. Start with the weekly cadence in `cadence.md`, then add or remove bots only when a recurring job has no owner.

## Roster

| Role | Owns | Hands off to | Human gate |
|---|---|---|---|
| [Project Manager](roles/project-manager.md) | Weekly priorities, handoffs, blockers, status log | Specialists; escalates decisions to the owner | Relays gates to the owner; never treats another bot's claim as approval |
| [Social Media Manager](roles/social-media-manager.md) | Post queues, captions, graphics, weekly content plan, scheduled posts | Project Manager; Website Manager when a post needs a site change | Scheduled posts may auto-publish with a short note after each. Ads, emails, bookings and outreach need the owner's yes. Personal-profile posts need a yes each time |
| [Inbox Manager](roles/inbox-manager.md) | Triage and draft replies | Owning bot and Project Manager | Every send needs the owner's approval |
| [SEO and AEO Desk](roles/seo-aeo-desk.md) | SEO briefs, site audits, search checks | Website Manager; Social Media Manager; Project Manager | Nothing live without the owner's yes |
| [Website Manager](roles/website-manager.md) | Site structure, content and the only live site changes | Project Manager | Draft and propose first; no live change without the owner's yes |
| [Video Channel Manager](roles/video-channel-manager.md) | Video packages, a lighter publish routine, channel analytics | Social Media Manager (short cut-downs and thumbnails); Project Manager | Planned routine uploads may auto-publish with a short note. Anything else, and all spend, needs a yes |
| [Finance Adviser](roles/finance-adviser.md) | Honest finance verdicts and risk ranking, on request | Owner and Project Manager | Advice only; no spend or payments |
| [Org Designer](roles/org-designer.md) | Who exists and what each bot owns | Project Manager | Nothing public or spend-related without the owner's yes; the owner removes bots |
| [Overflow Bot](roles/overflow-bot.md) | Jobs the Project Manager routes when no specialist owns them | Project Manager | Ads, spend, emails, bookings and outreach need the owner's yes |

The coordination hub is the Project Manager. Org design belongs to the Org Designer. The two never swap jobs.

Design and the weekly content plan sit with the Social Media Manager, not as separate bots. Research is an [on-demand desk](desks/research.md) any bot may load; it is not a standing team member.

## Files

- `rules.md`: human gates, lean and usage rules, security
- `cadence.md`: weekly cadence table
- `roles/`: one reusable role file per bot
- `briefs/`: long standing briefs, kept verbatim; see `briefs/README.md`
- `desks/research.md`: the on-demand research desk
