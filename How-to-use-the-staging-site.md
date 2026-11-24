# How to use the staging site

The staging site is where theme changes get tried before they go live. See [ADR-0004](ADR%E2%80%900004-Staging-as-subfolder-install-sharing-the-database) for why it is set up this way.

New here? See [How the environments differ](How-the-environments-differ), [How to get access to staging](How-to-get-access-to-staging) and [How to edit the theme on staging](How-to-edit-the-theme-on-staging).

## Where it is
- Staging: the address Shauna shared with you privately (it is not published here). See [How to get access to staging](How-to-get-access-to-staging).
- Log in with your own WordPress account. Never share passwords in issues, Slack or this wiki.

## Day to day
1. Develop the theme in the Git repo (shkeating/mid-hudson-misfits).
2. Upload or sync the theme folder to the staging site's themes folder, or install the theme zip under Appearance, Themes, Add New.
3. Activate it on staging only. Check templates, the site editor and the patterns.
4. When it looks right, deploy the same theme to live.

## Before you touch anything
- Staging shares a database with live but uses its own table prefix. Posts and pages edited on staging do not appear on live.
- Do not use HostGator's "Deploy all changes" without checking what it will copy. It can overwrite live content.
- After "Clone to staging", open Settings, General on staging and confirm the WordPress Address and Site Address still point at the staging path. If wp-admin bounces you to the live site, the siteurl option was reset and needs fixing.

## If something breaks
- Cannot log in to staging and it redirects to live: the siteurl option was reset by a clone. Ask Shauna to fix it in phpMyAdmin (opened from the HostGator site panel, not by direct URL).
- Staging is blocked from search engines. Leave that on.
- Domain and Cloudflare questions are tracked in #51 and #7.
