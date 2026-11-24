# ADR-0003 Staging as subfolder install sharing the database

- Status: Accepted
- Date: 2026-11-23
- Deciders: Shauna Keating
- Related issues: #6, #51

## Context
Shauna and Jazmin need a staging site for theme development on the league's existing HostGator Hatchling plan. The Hatchling plan has no separate staging environment, only the HostGator WordPress plugin's staging feature, which creates a subfolder install.

## Decision
Use the HostGator staging feature. Staging is a subfolder install of WordPress on the same domain. It uses the same MySQL database as live, with a different table prefix, so the two sites never read each other's tables. Theme code is shared through the Git repo and deployed to each site separately.

## Options considered
1. Separate hosting account or subdomain site with its own database. Rejected: extra cost and setup for a volunteer league.
2. HostGator staging subfolder install (chosen). Free, already on the plan.
3. Local-only development. Rejected: Jazmin and Shauna need a shared preview.

## Consequences
- Staging runs in a subfolder of the live domain. A root .htaccess rewrite maps the real domain into the folder the site was provisioned in, so the staging URL path has to resolve through that rewrite.
- Staging siteurl has to point at the real domain's staging path or wp-admin logins redirect to production. "Clone to staging" resets it, so recheck after every clone.
- Do not use "Deploy all changes" from staging to live without checking what it copies. With a shared database it can overwrite live content.
- Staging must not be indexed. Crawler blocking for staging is in place, and live blocking is covered in ADR-0001.
- Properly connecting the real domain to the WordPress site is tracked in #51 and planned for after Jingle Jam.
