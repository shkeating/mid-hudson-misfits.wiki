# How to edit the theme on staging

The Mid-Hudson Misfits theme is a WordPress block theme. Theme changes are made in the theme files in the Git repo, then uploaded to staging as a zip and checked in Live Preview. This page covers that workflow. For what staging is and how it differs from live, see [How the environments differ](How-the-environments-differ).

Work on staging only. Never try changes out on the live site.

## Where things live in the theme
- `theme.json`: colours, fonts, font sizes, spacing and shadows. Change design tokens here first.
- `parts/`: header and footer.
- `templates/`: page layouts, including `front-page.html` for the home page.
- `patterns/`: the home page sections and reusable blocks.
- `assets/css/layout.css`: geometry for the home page compositions.
- `assets/images/` and `assets/fonts/`: web-sized images and the self-hosted fonts. Do not convert or edit the Houndcats PB font file (see the license notes in issue #10).
- `README.md`: how the home page layout works and what is still placeholder.

## Change the theme and upload it
1. Get the latest theme folder from the repo, or ask Shauna for it.
2. Edit the files. Keep colours, fonts and spacing in `theme.json` and use the preset names rather than hard-coded values.
3. Zip the theme folder so the folder named `mid-hudson-misfits` is at the top level of the zip.
4. In the staging admin, go to Appearance, Themes, then **Upload Theme** and choose the zip. Click **Install Now**.
5. WordPress says the theme is already installed and shows the installed and uploaded versions side by side. Click **Replace installed with uploaded**.
6. WordPress confirms "Theme updated successfully" and shows **Live Preview**, **Activate** and **Go to Themes page**. Choose **Live Preview** and check the pages.

Do not click **Activate** without checking with Shauna first.

## Look at templates and patterns in the editor
Inside Live Preview you can open the Site Editor and look at the templates, template parts and patterns. Use it to inspect how the pieces fit together. Make the lasting changes in the repo files, so they are tracked in Git.

## Check before you call it done
- Look at the front page at desktop width and at phone width. The theme must stay responsive.
- Check that text has enough contrast and that every photo has meaningful alt text (decorative art gets empty alt).
- Keep copy that is still a placeholder marked as such in the README.
- Do not add images without web-sizing them and adding the copyright metadata. See issue #8.

## Going live
Deploying to live is a separate step that Shauna does. Do not copy staging to live from HostGator's tools without checking what they will overwrite (see [How to use the staging site](How-to-use-the-staging-site)).

## Related
- [How to get access to staging](How-to-get-access-to-staging)
- [How the environments differ](How-the-environments-differ)
- [ADR-0003 Standalone block theme](ADR%E2%80%900003-Standalone-block-theme)
