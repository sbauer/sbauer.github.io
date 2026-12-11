# Personal site

This site uses [Jekyll](https://jekyllrb.com/) with the
[Alembic theme](https://alembic.darn.es/). GitHub Pages builds the repository root
from `master` and serves it at <https://www.shanebauer.com>.

## Local preview

Use Ruby 3.3 and the Bundler version recorded in `Gemfile.lock`. The older Ruby
included with macOS is not sufficient.

```sh
gem install bundler -v 4.0.23
bundle install
bundle exec jekyll serve
```

Open <http://localhost:4000>. To include unpublished drafts in the preview:

```sh
bundle exec jekyll serve --drafts
```

Restart the server after changing `_config.yml`.

## Design

The site uses a text-first layout with a white background, charcoal text, and
emerald accents. Shared navigation stays visible on small screens; there is no
photo banner or JavaScript menu. The original photographs remain in `images/`
for use in posts.

The site follows the visitor's system light or dark preference by default. A small
theme icon at the end of the shared header opens a System / Light / Dark menu that
lets visitors override it. The choice is saved in `localStorage` under `theme` and
applies on every page. Choosing System clears it. A small inline script in
`_layouts/default.html` applies a saved choice before the stylesheet loads to avoid
a flash of the wrong theme. Without
JavaScript the icon stays hidden and the automatic behavior still works. If the
browser blocks storage, the menu still works for the current page, but the choice
isn't remembered.

Colors are CSS custom properties at the top of `assets/styles.scss`. The
`dark-palette` mixin holds the dark overrides and is applied both by the
`prefers-color-scheme: dark` media query and by `data-theme="dark"`. Use those
variables instead of hard-coded colors so new styles work in every mode.

Local layouts in `_layouts/` and shared header/footer includes define the page
structure. `assets/styles.scss` contains the responsive design without external
font dependencies. The default layout links it with a build-time `?v=` value
because GitHub Pages lets browsers cache CSS for a day; keep that query string so
returning visitors get new styles with new HTML. Alembic still supplies the blog helpers and other theme
includes. Keep the header, readable content width, and keyboard focus styles
consistent when adding pages.

## Writing a blog post

The blog lives at `/blog/`. Published posts appear newest first, with their dates
and excerpts. The homepage remains separate from the blog.

Create `_posts/YYYY-MM-DD-your-post-title.md`, using the intended publication date
in the filename. Create `_posts/` when publishing the first post. Begin with YAML
front matter and Markdown content:

```markdown
---
title: "Your post title"
---

A short introduction that also serves as the listing excerpt.

<!-- more -->

## A heading

The rest of the post goes here.
```

Posts inherit the theme's `post` layout, the site's Camden Yards banner image, and are
published at `/blog/YYYY/MM/DD/your-post-title/`. Set `feature_image` in a post's front
matter to use a different banner from `images/`. Use `<!-- more -->` to mark the end of the
excerpt; keep introductions short because the theme also limits listing excerpts.
Future-dated posts stay hidden until a build on or after their publication date;
GitHub Pages does not automatically rebuild just because that date has arrived.

For images, add a file under `images/` and reference it with a relative URL filter:

```liquid
![Describe the image]({{ "/images/my-post-image.jpg" | relative_url }})
```

### Drafts and publishing

Start with `_drafts/example-post.md` for an unpublished example. Draft filenames
do not need a date, and drafts are excluded from normal builds and the public
feed. Use `--drafts` only for local previews.

To publish, move the draft into `_posts/` with a dated filename, update its title
and content, and remove any example text. Build locally:

```sh
bundle exec jekyll build
```

Review the changes, then merge them into `master` to trigger the existing GitHub
Pages deployment. Do not commit generated `_site/` output.

Readers can subscribe through the blog's feed link at `/feed.xml`. The feed
updates when the site is rebuilt with published posts.
