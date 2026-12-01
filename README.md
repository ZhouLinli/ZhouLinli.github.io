# Build a free personal website with GitHub Pages

This repository contains [Linli Zhou’s personal website](https://zhoulinli.github.io/). Download it, replace the bio, photo, links, and articles with your own, and publish your copy for free from a public GitHub repository.

## Where do I make a change?

| I want to… | Edit this file or folder |
| --- | --- |
| Change the browser title, search description, or public site address | [`_config.yml`](_config.yml) → `title`, `description`, `url`, and `repository` |
| Change the homepage heading, bio, or project links | [`_pages/home.md`](_pages/home.md) → `title` at the top and Markdown below |
| Add or update a tool on the homepage | [`_pages/home.md`](_pages/home.md) → edit the **Tools I Built** section. For a new tool, copy one `<details>` block and replace its title, description, and links. Update the **Tools I Built** submenu in [`_data/navigation.yml`](_data/navigation.yml) to point to the new block’s `id`. |
| Change the sidebar name, role, email, or social links | [`_config.yml`](_config.yml) → the `author:` block |
| Replace the headshot | Add your file to [`images/`](images/) and set `author.avatar` in [`_config.yml`](_config.yml) to its filename |
| Rename, reorder, or add a menu item | [`_data/navigation.yml`](_data/navigation.yml) → use `children` for a dropdown and put each destination on a child’s `url` |
| Add or edit a research article | [`_pages/research/articles/`](_pages/research/articles/) → use `article_section: data-collection` to list it on the Data Collection page |
| Add or edit a professional development post | [`_posts/`](_posts/) → use a dated Markdown filename |
| Change spacing, type, or the shared design | [`_sass/_page.scss`](_sass/_page.scss) for homepage and article styles, [`_sass/_variables.scss`](_sass/_variables.scss) for shared theme settings |

## Which file creates each page?

| Page | Public path | Source |
| --- | --- | --- |
| Homepage | `/` | [`_pages/home.md`](_pages/home.md) |
| Expertise articles and resources | `/Expertise/` | [`_pages/expertise.md`](_pages/expertise.md) |
| Research overview (legacy address) | `/Research/` | [`_pages/research/overview.md`](_pages/research/overview.md) |
| Data Collection | `/Research/Data-Collection/` | [`_pages/research/data-collection.md`](_pages/research/data-collection.md) |
| Data Visualization | `/Research/Data-Visualization/` | [`_pages/research/data-visualization.md`](_pages/research/data-visualization.md) |
| Analytics Methods | `/Research/Analytics-Methods/` | [`_pages/research/analytics-methods.md`](_pages/research/analytics-methods.md) |
| LinkedIn alumni pipeline article | `/Research/Data-Collection/linkedin-alumni-pipeline/` | [`_pages/research/articles/linkedin-alumni-pipeline.md`](_pages/research/articles/linkedin-alumni-pipeline.md) |
| Professional development overview (legacy address) | `/Synthesis/` | [`_pages/professional-development/overview.md`](_pages/professional-development/overview.md) |
| Economics & Business Intelligence | `/Synthesis/Economics/` | [`_pages/professional-development/economics-and-bi.md`](_pages/professional-development/economics-and-bi.md) |
| Professional & Personal Development | `/Synthesis/Development/` | [`_pages/professional-development/article-list.md`](_pages/professional-development/article-list.md) |
| Narration Studio article | `/posts/2026/11/local-ai-narration-on-mac/` | [`_posts/2026-11-28-local-ai-narration-on-mac.md`](_posts/2026-11-28-local-ai-narration-on-mac.md) |
| Sitemap, tag index, and missing-page message | `/sitemap/`, `/tags/`, `/404.html` | [`_pages/site-utilities/`](_pages/site-utilities/) |

The `permalink` field in each page sets its public URL. For example, the Professional Development files live under `_pages/professional-development/`, and their public URLs retain `/Synthesis/` so existing links keep working.

## 1. Download and personalize your copy

1. Click **Code → Download ZIP**, unzip it, and open the extracted folder.
2. In `_config.yml`, change the site and author names, description, and contact links. Set `url` to `https://YOUR-USERNAME.github.io`, `repository` to `YOUR-USERNAME/YOUR-USERNAME.github.io`, and leave `baseurl: ""` for a user site. Remove contact and profile fields you do not use.
3. Replace the photo in `images/` and update `author.avatar`. Edit `_pages/home.md` with your bio and projects. The photo and links in the sidebar come from `_config.yml`.
4. Replace the included articles and section descriptions with your own. If you drop a section, update the menu in `_data/navigation.yml` and any links to that section. Review the site before publishing to make sure it shows your name, photo, and links.
5. Create an empty **public** GitHub repository named `YOUR-USERNAME.github.io`, substituting your GitHub username.

## 2. Publish on GitHub Pages

Open Terminal in the extracted folder. Replace both instances of `YOUR-USERNAME` in the remote URL.

```bash
git init -b main
git add .
git commit -m "Create my personal website"
git remote add origin https://github.com/YOUR-USERNAME/YOUR-USERNAME.github.io.git
git push -u origin main
```

On GitHub, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then select **main** and **/ (root)** and save. In **Actions**, open the Pages run and check that it succeeds. Visit `https://YOUR-USERNAME.github.io/`. GitHub Pages builds the Jekyll site, so Ruby is optional for publishing.

[GitHub Pages quickstart](https://docs.github.com/en/pages/quickstart) · [Configure the publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-github-pages)

## Add or update content

### Publish a new blog article

1. Copy [the Narration Studio post](_posts/2026-11-28-local-ai-narration-on-mac.md) into `_posts/`. Name it `YYYY-MM-DD-short-title.md` using the intended publication date and a recognizable, lowercase slug.
2. Replace the front matter at the top of the copy. Update the **title**, **date**, **permalink**, **excerpt**, and optional **expertise_topic**. Update or remove copied **tags**, **mermaid**, **math**, and other settings that do not apply to the new article.
3. Replace the Markdown body. Put new images under `images/`, add descriptive alt text, and check that in-article links and any image paths work.
4. Preview the site using the commands below. Open `/Expertise/`, check the new entry and its summary, open the article, and verify **← Back to Expertise** returns to the list. Posts with a future publication date are held until that date.
5. Commit the Markdown and any new images, push the branch, and open the pull request. After merging, check the GitHub Pages deployment and open the live article.

Example front matter:

```yaml
---
title: "How I check survey response patterns"
date: 2025-01-15
permalink: /posts/check-survey-response-patterns/
excerpt: "How I compare response patterns and decide what to investigate next."
expertise_topic: Survey Research
tags:
  - Surveys
---
```

Use the same date in the filename and front matter. The permalink must be unique. Keep it when editing a published article so shared URLs continue to work. The Expertise page lists published posts newest first and reads the title, excerpt, and optional topic directly from each article. The shared article layout adds the return link. Leave the homepage, navigation YAML, Expertise list, and sitemap alone for an ordinary new post.

### Publish a research article with a Data Collection permalink

Copy [the alumni pipeline article](_pages/research/articles/linkedin-alumni-pipeline.md) into `_pages/research/articles/`. Follow the same checklist above, but choose a unique permalink such as `/Research/Data-Collection/my-research-article/` and keep `article_section: data-collection`. That field adds the entry to both Expertise and Data Collection. A new article should live in one of these two locations so it appears only once in Expertise.

### Add a page to the menu

Create a Markdown file in `_pages/` with a `title` and a unique `permalink`, then write its body. Add an entry in `_data/navigation.yml` whose `url` matches that permalink. The menu `title` sets the label on the navigation bar. The page `title` sets the heading visitors see after clicking it.

For a dropdown, give the parent a label and put URLs on the child items. A homepage link such as `/#analytics-methods` uses the `id` of a `<details>` block in `_pages/home.md` and opens the corresponding row. A link such as `/Research/Data-Collection/` matches the destination page’s `permalink`.

```yaml
main:
  - title: "📊 Explore My Expertise"
    url: /Expertise/
  - title: "🛠️ Tools I Built"
    children:
      - title: IssueCraft
        url: "/#issuecraft"
```

## Preview on your computer

Use the Ruby version in `.ruby-version` and install Bundler. From the repository folder, run:

```bash
bundle install
bundle exec jekyll serve --config _config.yml,_config.dev.yml
```

Open [localhost:4000](http://localhost:4000/). Restart the server after changing a configuration file. To publish, commit and push the changes to the branch you selected in **Settings → Pages**.

## Repository structure

| Path | What it does |
| --- | --- |
| `_config.yml`, `_config.dev.yml` | Public site settings and the local preview override |
| `_data/navigation.yml`, `_data/ui-text.yml` | Menu links and shared theme labels |
| `_pages/`, `_posts/`, `images/` | Editable pages, dated posts, and images |
| `_layouts/` | Page shells for articles and lists |
| `_includes/` | Shared components such as the sidebar, menu, footer, and article navigation |
| `_sass/`, `assets/` | Theme styles, browser scripts, fonts, and the stylesheet entry point |
| `Gemfile`, `Gemfile.lock`, `.ruby-version` | Dependencies and Ruby version for local preview |

## FAQ

**Why does the homepage bio change but the sidebar still show the old profile?** The bio lives in `_pages/home.md`. The sidebar uses `author:` in `_config.yml`. Restart a running local Jekyll preview after saving config changes.

**Why is the new headshot missing?** Check that the image is committed under `images/` and that `author.avatar` matches the filename exactly, including capitalization and extension. Use a filename such as `headshot.jpg` in the config.

**Why did renaming a menu entry leave the page heading the same?** Update the page’s `title` as well as the menu label. Update the parent overview link text too if it repeats that label. Keep the existing permalink unless you want a new public address.

**Can I rename or move a file without breaking its link?** Yes, if you keep its explicit `permalink`. If you change the public path, add the old path under `redirect_from` on the new destination, and update the menu and any internal links.

**Why does an article open directly but not show up in a list?** A research article needs `article_section: data-collection`. A Development article belongs in `_posts/` with a valid `YYYY-MM-DD-name.md` filename and a publication date that has arrived. Edit the article’s `excerpt` to change its listing summary.

**Why does my Markdown show up as plain text or fail the build?** Check that the YAML front matter starts on the first line and ends with a second `---`. Use spaces for indenting YAML. Quote values that contain a colon followed by a space.

**Why is GitHub still showing the old site?** Confirm that your commit is on the branch selected in **Settings → Pages**, then check the latest Pages run in **Actions**. A local change or an unmerged branch will not update the published site. If the run succeeded, refresh the page.

**Where do I change the sitemap or tag list?** Look in `_pages/site-utilities/`. The sitemap is generated automatically. To omit a page from the visitor-facing list, use `sitemap_list: false` in that page’s front matter. Update a post’s `tags` to change where it appears in the tag index.

The site uses Jekyll and the AcademicPages adaptation of Minimal Mistakes. See [LICENSE](LICENSE) for the theme license. Use your own bio, articles, images, and profile links in your copy.
