# Wayfinder Publications

Selected research and essays published in **English and Japanese**.

## Editorial rules
- English and Japanese editions are edited independently, not blindly machine-translated.
- Only reviewed and explicitly approved material belongs here.
- This repository is public. Never commit private notes, personal data, source archives, credentials, or unapproved drafts.
- Add matched article pairs under `_articles_en/` and `_articles_ja/`, using the same `translation_key`.

## Structure
- `_articles_en/`, `_articles_ja/`: published articles.
- `en/`, `ja/`: language landing pages.
- `templates/`: article templates, excluded from the site.
- `.github/workflows/deploy.yml`: automatic build and deployment.

## Publish
1. Prepare and review both language editions separately.
2. Confirm the content is suitable for public release.
3. Copy templates into the corresponding article collections.
4. Set matching `translation_key` and reciprocal `translation_url` values.
5. Merge approved changes into `main`; GitHub Actions deploys automatically.

The site is built with Jekyll and GitHub Pages. Set **Settings → Pages → Build and deployment → Source** to **GitHub Actions** once.

Expected address: https://argon111.github.io/-wayfinder-publications/
