# External blog build

Every push to `main` in `vast-cow/blog-posts` starts `trigger-build.yml`, including article additions, edits, deletions, renames, and configuration-only changes. The workflow also accepts manual runs. Its only job dispatches `deploy.yml` on `main` in `vast-cow/blog-builder`. The builder handles the build and deployment to Cloudflare Pages. The caller finishes as soon as GitHub accepts the dispatch. [GitHub CLI workflow dispatch](https://cli.github.com/manual/gh_workflow_run)

```mermaid
flowchart LR
    Push["Push to main"] --> Posts["blog-posts / trigger-build.yml"]
    Manual["Manual run"] --> Posts
    Posts -->|workflow_dispatch| Builder["blog-builder / deploy.yml on main"]
    Builder --> Pages["Cloudflare Pages"]
```

If a future workflow updates articles and pushes with its repository `GITHUB_TOKEN`, that push will not start this workflow. Have the updating workflow explicitly dispatch `trigger-build.yml` after the push. [GitHub workflow trigger restrictions](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow#triggering-a-workflow-from-a-workflow)

## Create the dispatch token

Use a GitHub account with write access to `vast-cow/blog-builder` that can select `vast-cow` as the token's resource owner.

1. Open your GitHub account **Settings**. Go to **Developer settings** → **Personal access tokens** → **Fine-grained tokens**, then click **Generate new token**.
2. Give the token a name and set an expiration date.
3. Select `vast-cow` as **Resource owner**. Under **Repository access**, choose **Only select repositories** and select `blog-builder` as the sole repository.
4. Under **Repository permissions**, set **Actions** to **Read and write**. Keep the automatically granted **Metadata** permission at **Read-only** and leave other optional permissions unset.
5. Generate the token and copy its value. If the owner requires approval, wait until the token is approved before testing it.

[GitHub's fine-grained token setup](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-fine-grained-personal-access-token) and [dispatch API permissions](https://docs.github.com/en/rest/actions/workflows#create-a-workflow-dispatch-event)

## Add the repository secret

1. In `vast-cow/blog-posts`, open **Settings** → **Secrets and variables** → **Actions**.
2. On the **Secrets** tab, click **New repository secret**.
3. Enter `BLOG_BUILDER_TOKEN` in **Name**, paste the token in **Secret**, and click **Add secret**.

Add the secret before pushing the workflow to `main` so its first automatic run can authenticate. [GitHub repository secrets](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets#creating-secrets-for-a-repository)

## Run manually and check the result

1. Once the workflow is on the default branch, open **Actions** in `vast-cow/blog-posts` and select **Trigger external blog build** in the sidebar.
2. Click **Run workflow**, select `main` in the branch dropdown, and click **Run workflow** again. [GitHub manual runs](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow)
3. Open the run in `blog-posts` to confirm that the dispatch step succeeded.
4. Open the corresponding run on `main` in the [builder's run history](https://github.com/vast-cow/blog-builder/actions/workflows/deploy.yml). Check the build and Cloudflare Pages deployment status and inspect the failed job's logs if needed.

## Rotate the token

1. Before the current token expires, create a replacement with the same repository access and permissions and a new expiration date.
2. In the `blog-posts` repository's **Actions** secrets, edit `BLOG_BUILDER_TOKEN`, replace its value, and save it.
3. Start a new manual run and confirm that the corresponding `deploy.yml` run appears in the builder's run history.
4. Delete the old token from your GitHub account's **Fine-grained tokens** list to revoke it. [GitHub token deletion](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#deleting-a-personal-access-token)

## Troubleshoot dispatch failures

- If the run reports a missing secret, check that `BLOG_BUILDER_TOKEN` is an Actions repository secret in `vast-cow/blog-posts` and contains the current token.
- For authentication or access failures, check that the token is active, unexpired, and approved where required. Confirm the resource owner, repository selection, **Actions** permission, and the token owner's write access to `blog-builder`.
- If the dispatch fails, check that Actions is enabled in `blog-builder` and `deploy.yml` is enabled and present on both the default branch and `main`. It must accept `workflow_dispatch` without any inputs that lack defaults. [GitHub dispatch requirements](https://docs.github.com/en/rest/actions/workflows#create-a-workflow-dispatch-event)
- The dispatch step reports the CLI exit code and suppresses its output to keep credentials out of logs. An exit code of `126` or `127` points to a CLI startup problem. Check that `gh` is available and executable on the runner, then retry.
