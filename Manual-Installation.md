# Manual Installation
If you'd prefer to manually install JKAN over the [guided wizard](https://jkan.io/#get-started), use these steps.

1) [Fork](https://help.github.com/articles/fork-a-repo/) the JKAN [code repository](https://github.com/timwis/jkan)

2) [Register an application](https://github.com/settings/applications/new) with GitHub to allow your users to sign in using their GitHub credentials.

- **Application name**: Whatever your site will be called (ie. JKAN)
- **Homepage URL** and **Authorization callback URL**: `https://<you-github-username>.github.io/jkan/`
- **Application description**: Whatever you like - users will see this when signing in to your JKAN site

After clicking **Register**, you'll be given a `Client ID` and a `Client Secret`. Hang on to them for the next steps.

3) In order to authenticate with GitHub securely, you'll need to setup a tiny authentication server called [Gatekeeper](https://github.com/prose/gatekeeper). You can run it yourself using the documentation on its repository or use the **Deploy** button below to run it on Heroku for free. Pick an `App Name` and use the `Client ID` and `Client Secret` from Step 2. 

[![Deploy Gatekeeper to Heroku](https://www.herokucdn.com/deploy/button.png)](https://dashboard.heroku.com/new?button-url=https%3A%2F%2Fgithub.com%2Fprose%2Fgatekeeper&template=https%3A%2F%2Fgithub.com%2Fprose%2Fgatekeeper%2Ftree%2Fmaster)

4) Edit the `_config.yml` file in your JKAN fork using GitHub's [built-in editing](https://help.github.com/articles/editing-files-in-your-repository/).  Put your `Client ID` from Step 2 under `github_client_id` and the URL of your Gatekeeper instance in the under `gatekeeper_host` (if you used Heroku, it will be `https://<app-name-you-picked>.herokuapp.com`).

You should be able to view your site momentarily at `http://<your-github-username>.github.io/jkan/`. From there you can sign in and visit the `/admin/` page for more configuration (optional) or modify the other settings in `_config.yml` manually.
