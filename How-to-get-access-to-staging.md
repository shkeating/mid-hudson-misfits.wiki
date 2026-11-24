# How to get access to staging

For designers and developers working on the Misfits theme. Staging is a private copy of the site where theme changes are tried before they go live. Only logged-in admins can see it.

Never put passwords, login links with tokens, or recovery codes in this wiki, in issues, or in Slack. Share them only through the league's shared password manager.

## What you need
- A WordPress account on the staging site, created for you by an existing administrator (Shauna to start).
- Your own password, set by you. Use a password manager.
- A GitHub account that has been added to the shkeating/mid-hudson-misfits repo, if you will work with theme files.

## Ask for an account
1. Tell Shauna the email address you want to use.
2. She creates a user for you under Users, Add New on the staging site. Roles:
   - **Editor** is enough to preview the theme and view pages.
   - **Administrator** is needed to install or activate themes and to use the Site Editor (Appearance, Editor).
3. You get an email from WordPress with a link to set your password. Set it right away.

## Log in
1. Go to the staging admin: https://midhudsonmisfits.com/staging/4272/wp-admin/
2. Log in with your own username and password.
3. The top bar shows a red "Staging Environment" label. If you do not see it, you are not on staging. Stop and check the address.

## Check the theme without changing the site
The Mid-Hudson Misfits theme is installed on staging but not activated, so the public staging site still looks the old way. To see it:
1. In the staging admin, go to Appearance, Themes.
2. Click **Live Preview** on the Mid-Hudson Misfits theme.
3. Or open the front page with the theme preview on: https://midhudsonmisfits.com/staging/4272/?wp_theme_preview=mid-hudson-misfits

Preview does not change anything for visitors. Do not click **Activate** without checking with Shauna first.

## If something is wrong
- Cannot log in: use Lost your password on the login page, then ask Shauna to check your user.
- Site shows a coming soon page: normal for staging. Logged-in admins still see the real pages.
- Something looks broken: tell Shauna in Slack or open an issue on the project board with a screenshot and the page address.

## Related
- [How to use the staging site](How-to-use-the-staging-site)
- [How to edit the theme on staging](How-to-edit-the-theme-on-staging)
