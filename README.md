# vincent.github.io

Personal site of Vincent Lark, built with [Hugo](https://gohugo.io) and the
[Academia](https://github.com/themefisher/academia-hugo) theme (vendored in `themes/academia-hugo/`).

## Run locally

Requires Hugo **extended** 0.163.3 or newer.

```bash
hugo server        # http://localhost:1313
hugo --gc --minify # build into public/
```

## Deploy

Every push to `master` builds and deploys with `.github/workflows/hugo.yml`.
One-time setup: **Settings → Pages → Build and deployment → Source: GitHub Actions**.

## Where things are

| What | File |
| --- | --- |
| Site title, URL, permalinks | `config/_default/hugo.toml` |
| Email, footer/contact links | `config/_default/params.toml` (`contact_links`) |
| Navigation | `config/_default/menus.toml` |
| Homepage sections (hero, skills, experience timeline, projects, publications, photo, contact) | `content/home/*.md` |
| Profile, bio, education | `content/authors/admin/_index.md` |
| Projects (one folder per GitHub repo, `featured.png` = card image) | `content/project/` |
| Photo posts | `content/post/` (served at `/photo/`) |
| Avatar | `static/img/avatar.jpg` |

## Adding a photo

```bash
hugo new post/my-photo/index.md
```

Then put the image next to it as `content/post/my-photo/featured.jpg`, and set the
title, date and caption (plus a link to the Instagram post) in `index.md`.

The `sample-photo-*` posts are placeholders. Delete them once real photos are in.
