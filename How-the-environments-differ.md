# How the environments differ

Three places hold the Misfits site. Knowing which one you are in keeps test changes away from the public site. This page is public, so it describes the environments without giving addresses.

| | Git repo | Staging | Live |
| --- | --- | --- | --- |
| What it is | The theme files on GitHub (shkeating/mid-hudson-misfits) | A private copy of the WordPress site, in a subfolder on the league's HostGator account | The public website at the league's domain |
| Who can see it | Anyone with repo access (the repo is public) | Logged-in admins only | Everyone |
| How to tell | GitHub | Red "Staging Environment" label in the admin bar | No staging label |
| What changes here | Theme code, the source of truth | Uploaded theme zips, checked in Live Preview | Only what Shauna deploys |
| Theme state today | Latest version | Mid-Hudson Misfits is installed but not activated. Twenty Twenty-Five is still the active theme | Not switched to the new site yet |

## How they connect
- Staging shares the live site's database but uses its own table prefix, so pages and posts edited on staging do not appear on live. See [ADR-0004](ADR%E2%80%900004-Staging-as-subfolder-install-sharing-the-database) for why.
- Work flows one way: change the files in the repo, upload the zip to staging, check it in Live Preview, then Shauna deploys to live.
- Pointing the league's domain at the new site is tracked in issue #51.

## Rules of thumb
- Try things on staging, never on live.
- If you are not sure which one you are on, look for the red "Staging Environment" label.
- Do not activate the theme on staging without checking with Shauna.
- Do not use HostGator's deploy tools without checking what they will overwrite (see [How to use the staging site](How-to-use-the-staging-site)).

## Related
- [How to get access to staging](How-to-get-access-to-staging)
- [How to edit the theme on staging](How-to-edit-the-theme-on-staging)
