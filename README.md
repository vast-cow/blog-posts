# Blog Posts

This repository contains the Markdown sources for the English and Japanese articles published on the blog. All articles live in `posts/`.

## Adding and updating articles

Add new articles to `posts/` using the filename format `YYYYMMDD-Title-{en,ja}.md`. Use `en` for English and `ja` for Japanese. To update an article, edit its Markdown file in place. Keep the filename to preserve its public URL.

## Deployment

On pushes to `main`, GitHub Actions builds the site from `posts/`, validates the output, and deploys it to Cloudflare Pages. You can also run the workflow manually from the Actions tab. The static site generator lives in the separate [blog-builder](https://github.com/vast-cow/blog-builder) repository.

For first-time configuration, see the [Cloudflare Pages deployment setup](docs/cloudflare-pages.md).
