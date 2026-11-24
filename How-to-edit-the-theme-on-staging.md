# How to edit the theme on staging

The Mid-Hudson Misfits theme is a WordPress block theme. There are two ways to change it, and they behave differently. Pick the right one before you start.

Work on staging only. Never edit the live site to try something out.

## Two ways to edit

| | Site Editor (in the browser) | Theme files (in Git) |
| --- | --- | --- |
| Where | Appearance, Editor on staging | The repo shkeating/mid-hudson-misfits |
| Good for | Trying layouts, swapping text and images, quick visual changes | Real changes that need to last: colours, fonts, spacing, patterns, CSS |
| Where changes are saved | In the staging database, as customizations on top of the theme | In the theme files, tracked in Git |
| If you re-upload the theme zip | Edits made in the Site Editor stay and keep overriding the file version of that template or part until you reset them under the editor's Clear customizations option | The files update and become the new baseline |
| Needs | Administrator account on staging | GitHub access and a way to upload a zip |

Rule of thumb: use the Site Editor to explore, then record what you decided in the repo files so it is not lost.

## Where things live in the theme
- `theme.json`: colours, fonts, font sizes, spacing and shadows. Change design tokens here first.
- `parts/`: header and footer.
- `templates/`: page layouts, including `front-page.html` for the home page.
- `patterns/`: the home page sections and reusable blocks.
- `assets/css/layout.css`: geometry for the home page compositions.
- `assets/images/` and `assets/fonts/`: web-sized images and the self-hosted fonts. Do not convert or edit the Houndcats PB font file (see the license notes in issue #10).
- `README.md`: how the home page layout works and what is still placeholder.

## Option 1: try changes in the Site Editor
1. Log in to staging (see [How to get access to staging](How-to-get-access-to-staging)).
2. Go to Appearance, Themes, and click **Live Preview** on Mid-Hudson Misfits. Do not activate it.
3. In the preview, open the editor from the left panel. You can edit templates, template parts and patterns.
4. Take screenshots of what you changed and note it in the issue you are working on. Do not rely on the saved edits as the record.

## Option 2: change the theme files
1. Clone the repo, or ask Shauna for the latest theme folder.
2. Edit the files. Keep colours, fonts and spacing in `theme.json` and use the preset names rather than hard-coded values.
3. Zip the theme folder so the folder name `mid-hudson-misfits` is at the top of the zip.
4. On staging, go to Appearance, Themes, Add New, Upload Theme and choose the zip.
5. WordPress says the theme is already installed. Choose **Replace installed with uploaded**.
6. Open Live Preview again and check the pages.

Do not use the Theme File Editor in wp-admin. Block themes do not use it, and edits made there are not tracked in Git.

## Check before you call it done
- Look at the front page at desktop width and at phone width. The theme must stay responsive.
- Check that text has enough contrast and that every photo has meaningful alt text (decorative art gets empty alt).
- Keep copy that is still a placeholder marked as such in the README.
- Do not add images without web-sizing them and adding the copyright metadata. See issue #8.

## Going live
Deploying to live is a separate step that Shauna does. Do not copy staging to live from HostGator's tools without checking what they will overwrite (see [How to use the staging site](How-to-use-the-staging-site)).

## Related
- [How to get access to staging](How-to-get-access-to-staging)
- [ADR-0003 Standalone block theme](ADR%E2%80%900003-Standalone-block-theme)
