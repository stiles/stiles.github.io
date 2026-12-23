# [mattstiles.me](https://mattstiles.me/)

My portfolio and [résumé](https://mattstiles.me/resume/). Jekyll renders the
pages from Liquid templates and YAML. The site uses plain JavaScript and CSS.

## Run locally

Tested with Ruby 4.0.6, Bundler 4.1.2 and Jekyll 4.4.1. Use a managed Ruby
or Homebrew Ruby on macOS. From the repository root, run

```sh
bundle install
bundle exec jekyll serve --livereload
```

Open [localhost:4000](http://localhost:4000). Restart Jekyll after editing
`_config.yml`. Generated files go in `_site/`.

To keep gems inside the checkout, run `bundle config set --local path vendor/bundle`
before installing. Bundler settings in `.bundle/` stay local.

## Edit the site

| Content | File |
| --- | --- |
| Homepage section order | `_layouts/home.html` |
| Rotating headline phrases | `_data/roles.yml` |
| Introduction and biography | `_includes/header.html`, `_includes/about.html` |
| Résumé | `resume.html` |
| Projects and category order | `_data/projects.yml`, `_data/buckets.yml` |
| Project cards and dialogs | `_includes/portfolio_grid.html`, `_includes/modals.html` |
| Metadata, colors and social profiles | `_config.yml`, `_includes/head.html` |
| Formspree contact form | `_includes/contact_static.html` |
| Styles and interactions | `_layouts/style.css`, `js/site.js` |

The root `style.css` tells Jekyll to render the CSS layout. The site hosts
Noto Serif for major headings, Geist for body text and Geist Mono for code.
With reduced motion or JavaScript disabled, the headline shows all the
phrases as one sentence.

### Add a project

Copy a similar entry in `_data/projects.yml`. Use a unique title and a
`bucket` key from `_data/buckets.yml`. Set `url` for a live project, `repo`
for source code or both. Internal projects can omit both links.

For a screenshot, add matching WebP and JPEG files to `img/portfolio/`.
Use the filename without its extension for `img` and supply `w`, `h` and
`alt`. Add `crop: left` if a wide screenshot loses text at its left edge.
Omit those fields for a text card. Within each category,
image cards appear first, then text cards, each in YAML order.

### Feature a project

Move `featured: true` to one entry. It appears above the categories.
Choose one demo format and optionally add a `caption`.

- For video, follow Airspace. Set `video_mp4` and `video_webm` to site paths,
  `video_poster` to the JPEG basename in `img/portfolio/`, and include
  `video_alt`, `w` and `h`. The muted loop starts paused with reduced motion.
- For a command-line demo, supply `terminal_steps` with `cmd` and `out` for
  each step. Use YAML literal blocks (`|`) to preserve column spacing.
  `terminal_meta` sets the terminal title.

### Update the portrait

The navigation and About section use `img/profile.webp`. Keep large originals
in `img/raw/`, which Jekyll skips. To refresh the social preview, open
`img/raw/share.html` locally and capture the 1200 × 630 viewport at 1× as
`img/og-image.png`.

## Check and publish

```sh
bundle exec rake test                 # Build and check local links and assets
EXTERNAL=1 bundle exec rake test      # Also request external links
JEKYLL_ENV=production bundle exec jekyll build
```

Check the homepage, a project dialog and the résumé at phone and desktop
widths. GitHub Pages publishes from `main` at the domain in `CNAME`.
Google Analytics loads only in production.
