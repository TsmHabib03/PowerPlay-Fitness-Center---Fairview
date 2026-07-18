# PowerPlay Fitness Center – Fairview

Marketing website for PowerPlay Fitness Center's Fairview, Quezon City branch — a
static, dependency-free landing page — plus the preserved source of a future
member-management system.

```
site/         → the public website (deploy this)
dashboard/    → PHP QR-attendance & membership system, preserved for future development (NOT deployed)
CONTENT.md    → every placeholder business fact and where to replace it
```

## The website (`site/`)

Pure HTML/CSS/JS. No build step, no framework, no backend.

**Run locally**

```sh
cd site
python -m http.server 8080
# open http://localhost:8080
```

**Deploy on Cloudflare Pages**

1. Push this repo to GitHub (suggested name: `powerplay-fairview`).
2. Cloudflare dashboard → Workers & Pages → Create → Pages → connect the repo.
3. Settings:
   - Framework preset: **None**
   - Build command: *(leave empty)*
   - Build output directory: **`site`**
4. Deploy. Security headers and asset caching are handled by `site/_headers`.

Only `site/` is published; `dashboard/` never ships.

## Before launch

- Address, phone, and hours for the Fairview branch aren't publicly available yet —
  the site links out to [Facebook](https://www.facebook.com/profile.php?id=61578258925003)
  as the live contact channel in the meantime. Add the real details to `CONTENT.md`
  and the corresponding spots in `site/index.html` once the branch publishes them —
  don't invent them in the meantime.
- Replace the placeholder photography in `site/assets/img/` (currently sourced from
  Wikimedia Commons — see the credits table in `CONTENT.md`) with real gym photos when
  available, keeping the same filenames and rough dimensions. No filter/tint is
  applied — photos display full color as uploaded.

## The dashboard (`dashboard/`)

A complete PHP application (QR check-in, attendance tracking, member management, admin
dashboard) kept intact for a future phase. It is not wired to the website in any way.

To revive it later:

```sh
cd dashboard
composer install            # restores vendor/ from composer.lock
cp .env.example .env        # then fill in real values
# import database/schema.sql into MySQL, serve public/ with PHP 8+
```

See `dashboard/docs/` for its original documentation.
