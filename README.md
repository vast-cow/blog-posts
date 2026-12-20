# Blog Posts

This repository contains the Markdown sources for the articles published on the blog. All articles live in `posts/`.

## Adding and updating articles

Add new articles to `posts/`. To update an article, edit its Markdown file in place. Keep the filename to preserve its public URL.

## Site settings

Edit `site.yaml` to set the site name in the page header, page titles, and RSS feed. The optional `title` must be a non-blank string and defaults to `Technical Blog`. The optional `copyright` enables a footer notice and requires a non-blank `holder`. Set `startYear` to a positive integer no later than the build year in UTC to show a range when the years differ. Omit it to show only the build year. The notice updates when the site is rebuilt.

The builder reads `site.yaml` alongside `posts/`. Unsupported or duplicate keys, YAML aliases, and invalid values fail the build.

## Local preview and build

Check out `blog-builder` and `blog-posts` side by side. Install Node.js 22.18 or later on the Node.js 22 release line and the [builder's search browsers](https://github.com/vast-cow/blog-builder#search-browsers). From this repository, run the following commands and open `http://localhost:4173/`.

```sh
cd ../blog-builder
npm ci
BLOG_CONTENT_DIR=../blog-posts npm run preview
```

For a build with the public site URL, replace the example URL and run this command from `blog-builder`. The output is under `blog-builder/dist/`.

```sh
BLOG_CONTENT_DIR=../blog-posts BLOG_PUBLIC_URL=https://example.com/ npm run build
```

## Deployment

On pushes to `main`, GitHub Actions builds the site from `posts/` and `site.yaml`, validates the output, and deploys it to Cloudflare Pages. You can also run the workflow manually from the Actions tab. The static site generator lives in the separate [blog-builder](https://github.com/vast-cow/blog-builder) repository. Publish builder changes before publishing content changes that depend on them.

For first-time configuration, see the [Cloudflare Pages deployment setup](docs/cloudflare-pages.md).
