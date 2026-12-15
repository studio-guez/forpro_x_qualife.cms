# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

This is a headless Kirby CMS 5 (PHP 8.4, Apache) for rendezvousdesformateurs.ch. Editors work in the Panel. The Nuxt frontend in the sibling repo `../forpro_x_qualife` reads content through the KQL plugin's `/api/query` endpoint. Production runs at cms.rendezvousdesformateurs.ch, hosted on Infomaniak. Panel labels and content are in French.

The CMS renders no pages itself. Both the `/` route in `site/config/config.php` and `site/templates/default.php` redirect to `/panel`.

## Commands

```bash
cp .env.example.php .env.php   # set CONTENT_SALT and COOKIE_KEY (64-char hex); DEBUG => true only locally
docker-compose up -d --build   # Panel: http://localhost:8080 (container name: cms-app)

# Composer is not in the app image; run it through the official image
docker run --rm -v $(pwd):/app composer:latest update --ignore-platform-req=ext-gd
docker run --rm -v $(pwd):/app composer:latest audit
```

On first run you have to fix permissions on the writable directories, and `content/` must be pulled from production with rsync. README.md has the commands for both.

There are no tests and no linter.

Secrets go in `.env.php`, which is gitignored and returns a PHP array. `site/config/config.php` reads its keys explicitly; nothing is read through `getenv`.

## Architecture

The content model is two blueprints:

- `site/blueprints/site.yml` holds the site-wide fields:
  - the header title and its left and right images
  - the intro text and the kick-off URL
  - the information blocks, built from `writer` and `cta` fieldsets
  - the footer
  - the pages section
- `site/blueprints/pages/default.yml` is the template for every child page, and each child page is one event. Its fields are the date, time, location, a `registration` toggle and a ticketing URL. Resources are either a URL (`files`) or an uploaded file (`pdf`), depending on `resource_type`. The only statuses are `draft` and `listed`.

Page folders are numbered by event date (`num: '{{ page.datetime.toDate("Ymd") }}'`), which gives paths like `content/YYYYMMDD_slug/default.txt`.

What is in git and what is not:

- **Not committed:** `content/` (its own `.gitignore`), accounts, sessions, cache, media and `.env.php`.
- **Committed:** Kirby core (`kirby/`), `vendor/` and the KQL plugin in `site/plugins/kql`, which `getkirby/composer-installer` installs there. After a Composer update, commit the changes to these directories.

The API is open on purpose. `api.basicAuth: false`, `api.allowInsecure: true` and `kql.auth: false` mean anyone who can reach `/api/query` can read content through KQL.

`assets/css/custom-panel.css` is loaded into the Panel through `panel.css`. It shows bold text in writer fields in the frontend's blue.

## Coupling with the frontend repo

- The frontend's KQL queries select fields by name: in `pages/index.vue` (the page and its `fetchedEvent` type) and in `server/routes/llms.txt.ts`. When you add or rename a blueprint field, update both.
- KQL returns toggle fields as the strings `'true'` and `'false'`.
- This compose file creates the Docker network `forpro_shared`. The frontend's compose file joins it as an external network and reaches this container at `http://cms-app`, so start this repo first.
- The frontend sends Basic auth credentials, but its `/api/CMS_KQLRequest` proxy forwards any query the browser sends. Turning on `kql.auth` or `api.basicAuth` would not restrict what can be read through the frontend.

## Git

Work happens on `preprod` and is merged into `main` through pull requests.
