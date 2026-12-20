# Cloudflare Pages deployment setup

## 1. Create a Cloudflare Pages project

Use Direct Upload because GitHub Actions builds and validates the site using a separate builder repository. The [existing workflow](../.github/workflows/deploy.yml) then uses Wrangler to upload the generated files to Pages. See [Cloudflare's Direct Upload guide for CI/CD](https://developers.cloudflare.com/pages/how-to/use-direct-upload-with-continuous-integration/).

You can create the project using either the Cloudflare dashboard or the Wrangler CLI.

### Option 1: Cloudflare dashboard

1. Open [Workers & Pages](https://dash.cloudflare.com/?to=/:account/workers-and-pages).
2. Click **+ Create application**.
3. Under **Upload your static files**, click the **Need to use the legacy Pages workflow? Continue to Pages** link. If the same prompt appears again, click the link once more, for a total of two clicks.
4. Under **Drag and drop your files**, click **Get started**.
5. Enter a project name under **Create a name for your project**.
6. Click **Create project**.

You can also open the [project creation screen](https://dash.cloudflare.com/?to=/:account/pages/new/upload) directly.

**This creates an empty Pages project. There is no need to upload files or deploy manually.** The existing GitHub Actions workflow performs the initial deployment.

### Option 2: Wrangler CLI

With Node.js and npm available, log in to Wrangler and create the project with `main` as its production branch. Replace `example` with your desired project name. If Wrangler prompts you to choose an account, select the account that will host the blog.

```sh
npx wrangler login
npx wrangler pages project create example --production-branch main
```

### Confirm the project name and hostname

After creating the project with either method, record the project name and its assigned `pages.dev` hostname from the project's page under **Workers & Pages** in the Cloudflare dashboard or from the output of `npx wrangler pages project list`. Use the actual assigned hostname, which can include a suffix if the preferred hostname was taken. The public URL is the HTTPS URL for that hostname, such as `https://example.pages.dev`. It serves the blog after the first production deployment. See [Cloudflare's Direct Upload setup guide](https://developers.cloudflare.com/pages/get-started/direct-upload/) and the [Wrangler Pages command reference](https://developers.cloudflare.com/workers/wrangler/commands/pages/).

## 2. Obtain Cloudflare credentials

In the Cloudflare dashboard, select the account that owns the Pages project. Open **Workers & Pages** and copy the **Account ID** under **Account Details**. See [Cloudflare's instructions for finding your account ID](https://developers.cloudflare.com/fundamentals/account/find-account-and-zone-ids/#find-account-id-in-workers--pages).

1. Open your Cloudflare profile settings and go to **User settings → API credentials → API tokens**, then select **Create token**.
2. Under **Policies**, choose **Start from scratch** and start with an **Account** policy. Limit its scope to the account that owns the Pages project. If your dashboard uses the **Custom Token** form, select **Get started** and set **Account Resources** to **Include → Specific account**, then select that account.
3. Grant only **Cloudflare Pages: Edit** (listed as **Pages Write** in the permissions reference).
4. Select **Continue to summary**. Confirm the permission and account, then select **Create token**. Copy the token immediately so you can add it as a GitHub environment secret. Cloudflare displays it only once.

See [Cloudflare's API token setup instructions](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/) and [API token permissions reference](https://developers.cloudflare.com/fundamentals/api/reference/permissions/).

## 3. Configure GitHub Actions

| Setting name | Where to add it | Value |
| --- | --- | --- |
| `BLOG_PUBLIC_URL` | Repository variable | `https://example.pages.dev` |
| `CF_PROJECT_NAME` | Repository variable | `example` |
| `CLOUDFLARE_ACCOUNT_ID` | `production` environment secret | Cloudflare Account ID |
| `CLOUDFLARE_API_TOKEN` | `production` environment secret | The API token you created |

1. In the GitHub repository, open **Settings → Secrets and variables → Actions → Variables**. Click **New repository variable**, enter the name and value, then click **Add variable**. Repeat for the second variable. See [GitHub's repository variable instructions](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-variables#creating-configuration-variables-for-a-repository).
2. In the same repository, open **Settings → Environments**. Select `production` if it exists. Otherwise, click **New environment**, enter `production`, and click **Configure environment**. Under **Environment secrets**, click **Add environment secret**, enter the name and value, then click **Add secret**. Repeat for the second secret. See [GitHub's environment configuration instructions](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments).

Set `BLOG_PUBLIC_URL` to the HTTPS URL at the domain root, with no subdirectory, query string, or fragment. The build uses this URL for the RSS feed and sitemap and checks that their links use it. Set `CF_PROJECT_NAME` to the exact Pages project name using lowercase letters, digits, and hyphens.

## 4. Configure a custom domain (optional)

1. In the Cloudflare dashboard, open **Workers & Pages**, select the Pages project, then go to **Custom domains → Set up a custom domain**. Enter the hostname and continue. Attach the hostname to the project before adding any manual DNS record.
2. Follow Cloudflare's DNS prompts. For an apex domain such as `example.com`, add it as a zone in the same Cloudflare account and point its nameservers to those assigned by Cloudflare. For a subdomain such as `blog.example.com` using an external DNS provider, add a `CNAME` pointing to the assigned Pages hostname, such as `example.pages.dev`. When the zone already uses Cloudflare DNS, confirm the record in the setup flow so Cloudflare can create it. See [Cloudflare's custom domain instructions](https://developers.cloudflare.com/pages/configuration/custom-domains/).
3. Once the domain is active, update the `BLOG_PUBLIC_URL` repository variable to the new HTTPS root, such as `https://blog.example.com`. Run the workflow on `main` as described below to build and deploy the site with the updated feed and sitemap URLs. If you are setting up the custom domain before the first deployment, use the updated value for that first run.

## 5. First deployment and verification

1. Commit at least one regular `.md` article directly under `posts/` on `main`. Follow the [article filename convention](../README.md#adding-and-updating-articles).
2. Push your local `main` with `git push origin main`, or merge a pull request into `main`. A push to `main` starts **Build and deploy blog** automatically.
3. To start a run manually, open the repository's **Actions** tab, select **Build and deploy blog**, click **Run workflow**, choose `main` from the branch menu, and click **Run workflow** again. The workflow file must be present on the repository's default branch for manual dispatch. See [GitHub's manual workflow instructions](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow).
4. In the Actions run, confirm that both `build` and `deploy` succeeded. In the Pages project's **Deployments** tab, confirm that the corresponding deployment is marked **Production**.
5. Open the configured public URL and check that the homepage and an article load. Open `/feed.xml` and `/sitemap.xml` on the same hostname. Check that the feed contains article entries, the sitemap lists the homepage and articles, and their links use the configured HTTPS domain.

## 6. Troubleshooting

| Symptom | What to check |
| --- | --- |
| Missing `BLOG_PUBLIC_URL` or `CF_PROJECT_NAME` | Check the exact names and values under **Actions → Variables** in repository settings. A missing public URL fails **Check build inputs**. A missing project name fails **Check Pages project name**. |
| Wrangler reports missing credentials, an authentication error, or a permission error | Confirm that both secrets are set under **Settings → Environments → production**. Make sure the Account ID belongs to the project and the token is active with **Cloudflare Pages: Edit** on that account. Replace the token secret if it has expired or been revoked. |
| The project name is invalid or the project is missing | Compare `CF_PROJECT_NAME` with the project name shown by `npx wrangler pages project list` in the target account. Enter the project name by itself, such as `example`. |
| The `deploy` job is skipped | The workflow deploys only from `refs/heads/main` after `build` succeeds. Run it on `main` and fix any build failure shown in the Actions logs. |
| Deployment is waiting for approval | Check the `production` environment's protection rules. If they require a reviewer, the job waits for approval before it can use the secrets. |
| The **Run workflow** button is missing | Confirm that the workflow is on the GitHub repository's default branch, Actions is enabled, and your account has write access. |
| The build reports `No Markdown articles found` | Make sure the run's branch contains a committed `.md` file directly under `posts/`. The workflow ignores symlinks. |
| The feed or sitemap has the wrong URLs | Check that `BLOG_PUBLIC_URL` is set to the desired HTTPS domain root, then start a new run on `main` to rebuild and redeploy. |
| The public URL does not serve the blog | Confirm that the project has a successful production deployment and that the Pages production branch is `main`. For a custom domain, also check that it is active in Pages and its DNS records point to the correct project. |
