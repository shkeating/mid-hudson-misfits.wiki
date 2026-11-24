# Mid-Hudson Misfits website wiki

Documentation, how-tos and decision records for the Misfits website rebuild. The task board is the [GitHub project](https://github.com/users/shkeating/projects/7).

## How-tos
- [How the environments differ](How-the-environments-differ)
- [How to get access to staging](How-to-get-access-to-staging)
- [How to edit the theme on staging](How-to-edit-the-theme-on-staging)
- [How to use the staging site](How-to-use-the-staging-site)

## Decisions (ADRs)
Architecture decision records. One page per decision, numbered in order, never deleted. If a decision changes, write a new ADR and mark the old one Superseded.

| ADR | Decision | Status |
| --- | --- | --- |
| [ADR-0000](ADR%E2%80%900000-template) | Template | n/a |
| [ADR-0001](ADR%E2%80%900001-WordPress-at-HostGator) | Build the site on WordPress at HostGator | Proposed |
| [ADR-0002](ADR%E2%80%900002-AI-crawler-policy) | Allow AI search, block anything tied to AI training | Accepted |
| [ADR-0003](ADR%E2%80%900003-Standalone-block-theme) | Standalone blank block theme, not a Twenty Twenty-Five child theme | Accepted |
| [ADR-0004](ADR%E2%80%900004-Staging-as-subfolder-install-sharing-the-database) | Staging is a subfolder install that shares the live database with its own table prefix | Accepted |

## Conventions
- Page names: `ADR-NNNN-Short-title` for decisions, `How-to-...` for guides.
- Statuses: Proposed, Accepted, Superseded by ADR-NNNN, Rejected.
- Never put passwords, salts, API keys or database credentials in the wiki. The wiki is public if the repo is public.
- Link the related GitHub issue from each ADR.
