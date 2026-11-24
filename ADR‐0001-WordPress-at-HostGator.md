# ADR-0001 Build the Misfits website on WordPress at HostGator

- Status: Proposed (pending confirmation of the HostGator plan, renewal price, and cPanel access)
- Date: 2026-10-08
- Deciders: Shauna Keating, with input from the league's Client Design Lab collaborators and team members
- Audience: League officers and anyone who maintains the site later
- Related issues: #

## Summary
Build the new Mid-Hudson Misfits website on WordPress, hosted on the league's existing HostGator account, with a free membership plugin for the team portal. This adds no new hosting cost and can be maintained by volunteers who already know WordPress.

**To finalize this ADR:** Shauna confirms the HostGator plan name, renewal date, and renewal price, and confirms cPanel access (open items 1 and 2 below). The person who accepts it and the target date are not yet set.

Terms used below:
- **cPanel** is the control panel HostGator provides for managing the hosting account.
- **ADR** means architecture decision record: a short note explaining why a technical choice was made.
- **Client Design Lab** is the Figma project where the site rebuild is being designed.

## Context
The Mid-Hudson Misfits are rebuilding their website. The current site is built on Google Sites and was mapped on the Current Site Contents FigJam board. The new site map on the same board is about 20 pages, mostly static: home, about, our teams, get in the pack, contact, events and tickets, news articles, legal pages, and a password-protected member portal.

Facts that shape the decision:
- The league pays $158.27 USD per year to HostGator already. The account is a leftover from an older WordPress site that was never cancelled. The plan name, renewal date, and renewal price are not yet confirmed, and the current rate may be grandfathered and not guaranteed to continue.
- The team wants a login-protected area for team members. Planned content: onboarding packet, a Zeffy link for dues, links to waivers and incident report forms, and internal committee documents.
- The team is roughly 20 to 50 people (an intentionally high estimate, to leave wiggle room), more if parents and volunteers are counted. The site gets up to 180 visitors per 28 days, higher near a big bout. The portal would have about 20 users per month.
- Shauna has a web development background and will maintain the site, but it must keep working if she is unavailable. Other team members already know WordPress, so it is likely a better fit than other content management systems considering the features we want.
- Funding and status: the league is a nonprofit with NY state charity status. A 501(c)(3) application is in progress and not guaranteed. Options to get hosting or premium CMS products for free that require 501(c)(3) status (for example Google Workspace for Nonprofits) cannot be assumed.
- Existing services: Zeffy handles ticketing, donations, and newsletter signup. Slack and YouTube livestream stay external.

## Decision drivers
- Lowest realistic ongoing cost for a volunteer-run nonprofit
- Built-in or low-effort authentication for the member portal, since team members have varying levels of comfort with technology
- Maintainable by non-developers (at least short term), with low bus-factor risk
- Does not depend on 501(c)(3) status or nonprofit discounts
- Portable, so the site can move hosts if renewal pricing rises

## Options considered
WordPress on the existing HostGator account is the only option that adds no cost, includes login, and can be maintained by volunteers. The table lists the options in the order they were evaluated, not in order of preference.

| Option | Added yearly cost | Portal login | Maintainable by volunteers |
| --- | --- | --- | --- |
| WordPress on the existing HostGator cPanel account | $0 | Free plugins (Members, Paid Memberships Pro free tier) | Yes |
| Static site on Cloudflare Pages with Cloudflare Access for the portal | About the cost of the domain | One-time email PIN | Needs someone comfortable with Git or a headless CMS |
| Custom backend (for example Supabase) | $0 to $25 per month | Full custom auth | Developer only |
| Keep Google Sites plus a restricted second Google Site | $0 | Named Google accounts only | Yes, but limited design control. Publish rights are a bottleneck for people with access to the team Google account |

Why not the others:
- **Cloudflare static site (the fallback):** Cheapest on paper, but handoff risk is higher because routine edits require a developer-style workflow. Cloudflare Access free-tier user limits should be checked against current terms before relying on this path.
- **Supabase:** Free-tier projects pause after a week of inactivity, which does not suit a portal used in bursts. The paid tier adds cost and requires custom code to build and maintain.
- **Google Sites:** Remains a stopgap but does not support the design flexibility planned for the new site.

## Decision
Build the new site on WordPress, hosted on the league's existing HostGator cPanel account, with the following setup:
- A custom block theme (a WordPress theme built from editable blocks), customized to the new brand, with a short plugin list that Shauna has approved and tested for cross-compatibility. See ADR-0003.
- Portal: the free Members plugin (the plugin choice gets its own ADR, likely something like Simple Membership) to create a team member role and restrict portal pages to it. A separate parent/volunteer role may be added for shared pages.
- A login-protection plugin (login attempt limits, optional 2FA) secures the login page. The plugin choice gets its own ADR, likely something like Wordfence (Login Lockdown or Brute Force Mitigation are alternatives).
- A calendar subscription feed from the team Google calendar so visitors can add the team events schedule to a personal calendar. Could use an embed of Google Calendar or something fancier like a simple calendar plugin.
- Payments and signups: stay in Zeffy, linked from the site. No payment plugin is installed. The member area would have links to those.
- Sensitive documents: waivers and incident reports stay in Google Forms and Drive with restricted access. The portal links to them and does not store them. Less sensitive material could be posted to a members-only blog.
- Idea to explore: an automation so that a Slack post that is pinned, or pushed to a saved-content channel, gets posted to a members-only area in WordPress automatically.
- At least one other team member is a WordPress administrator: Shauna (Hail Shkatin') and Kristin (Cricket) to start. Credentials live in a shared password manager, automatic updates are on for core and plugins, and scheduled backups copy to a league-owned location.

## Consequences
Positive:
- No new hosting spend, and no dependence on nonprofit discounts
- Authentication and role management are available without custom code
- Several team members already know WordPress, which lowers bus-factor risk
- WordPress sites can be exported and moved to another cPanel host, so the choice is reversible. We would also be backing up the theme code and the site content.

Negative and risks:
- WordPress needs ongoing updates and basic security maintenance. Mitigated by automatic updates, a short plugin list, backups, and shared admin access.
- Shared hosting has resource caps (CPU and simultaneous process limits). Current traffic is far below any concern.
- HostGator renewal pricing may rise above the current rate. Mitigated by portability and by not cancelling until the new site is live.
- HostGator shared hosting is not suited to Node.js applications, so any future custom app would need a different host.

## Open items
1. Confirm the HostGator plan name, next renewal date, and renewal price in the HostGator Renewal Center.
2. Confirm cPanel access and that the domain is registered in the league's name.
3. Decide what renewal price would trigger a move to another cPanel host (threshold not yet set), and revisit this ADR if it is reached.
4. Confirm free-tier terms for any Cloudflare-based fallback before relying on it.
5. Revisit once 501(c)(3) status is decided, since it may unlock additional nonprofit programs.

## Review
Move status to Accepted once open items 1 and 2 are resolved. The person who accepts it and the target date are not yet set.

The goal is a league website that costs no more than it does today, that officers can keep running without a developer, and that gives the team a private place for member documents.
