# Build a free personal website with GitHub Pages

This is the source for [Linli Zhou’s personal website](https://zhoulinli.github.io/). It includes a homepage, an author profile, two writing sections, article pages, and a sitemap. You can download it, replace my content with yours, and publish your own site for free with a public GitHub repository.

## Files to edit

| What to change | Where to edit |
| --- | --- |
| Site title, description, name, contact details and social links | `_config.yml`. Set `url` to `https://YOUR-USERNAME.github.io`, `repository` to `YOUR-USERNAME/YOUR-USERNAME.github.io`, and leave `baseurl` as `""`. Remove profile fields and links you do not use. |
| Homepage and project links | `_pages/about.md` |
| Headshot | Put your photo in `images/` and update `author.avatar` in `_config.yml`. Remove my photo from your copy. |
| Top navigation | `_data/navigation.yml`. Match each menu URL to the destination page’s `permalink`. |
| Section pages and articles | Adapt the pages in `_pages/` and the dated Markdown file in `_posts/`. Replace my articles and examples with your own work before publishing. |

## 1. Download the site and create your repository

Click **Code → Download ZIP** at the top of this repository. Unzip it and open the extracted folder. Create a new **public** repository on GitHub named `YOUR-USERNAME.github.io`, replacing `YOUR-USERNAME` with your GitHub username. Leave the new repository empty.

## 2. Make it yours

Start with a short bio, one or two projects, and a way to reach you. Add more navigation when you have content for it.

## 3. Publish the site

From inside the downloaded and customized folder, run the following. Replace both instances of `YOUR-USERNAME` in the remote URL.

```bash
git init -b main
git add .
git commit -m "Create my personal website"
git remote add origin https://github.com/YOUR-USERNAME/YOUR-USERNAME.github.io.git
git push -u origin main
```

In your GitHub repository, go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then select **main** and **/ (root)** and click **Save**. Open the **Actions** tab to check the deployment. Once it succeeds, visit `https://YOUR-USERNAME.github.io/`. GitHub Pages builds the Jekyll site from your repository, so you can publish without installing Ruby on your computer.

[GitHub Pages quickstart](https://docs.github.com/en/pages/quickstart) · [Configure a publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-github-pages)

## Add an article

Create a file such as `_posts/2026-11-30-my-first-article.md`. Add this at the top, then write the article below it in Markdown.

```yaml
---
title: "My first article"
date: 2026-11-30
permalink: /posts/my-first-article/
excerpt: "One sentence about what readers will learn."
tags:
  - Portfolio
---
```

Dated Markdown posts appear automatically on the current Development page and in the sitemap. To add a research article as a standalone page, use a file in `_pages/` with its own `permalink`, then link to it from the relevant section page. Set `mermaid: true` for Mermaid diagrams or `math: true` for MathJax equations in the page’s front matter. Keep existing permalinks when you move or rename files. If you change a public URL, use `redirect_from` in the destination page’s front matter.

## Preview locally, if you want

Use the Ruby version in `.ruby-version`, with Bundler installed.

```bash
bundle install
bundle exec jekyll serve --config _config.yml,_config.dev.yml
```

Open [localhost:4000](http://localhost:4000/). Restart the server after editing a configuration file. To publish updates, commit and push them to the branch selected in **Settings → Pages**.

## Project structure

| Path | Purpose |
| --- | --- |
| `_config.yml` | Site settings and author profile |
| `_data/navigation.yml` | Menu links |
| `_pages/`, `_posts/` | Pages and articles |
| `images/` | Site images |
| `_layouts/`, `_includes/`, `_sass/`, `assets/` | Layout, styling, and browser assets |

The site uses Jekyll and the AcademicPages adaptation of Minimal Mistakes. See [LICENSE](LICENSE) for the theme license. Use your own bio, articles, images, and profile links in your copy.
