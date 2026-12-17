# Mert Korkmaz — Academic homepage

Personal academic website adapted from [Sen Li's academic-homepage-template](https://github.com/senli1073/academic-homepage-template) (MIT license).

## Edit content

- `contents/config.yml`: title, navigation, section order, and banner.
- `contents/*.md`: individual sections.
- `static/assets/img/profile.svg`: temporary initials avatar; replace it with your photograph and update `index.html`.
- `static/css/main.css`: visual overrides.

## Preview locally

Run `python -m http.server 8000` from the repository root and visit http://localhost:8000. Markdown is fetched over HTTP, so opening index.html directly is not supported.

## Deployment

In GitHub Settings → Pages, choose Deploy from a branch, then `main` and `/ (root)`. For a private repository, Pages availability depends on your plan and the site can be publicly visible. To use `https://korkmaz-mert.github.io/`, name the repository `korkmaz-mert.github.io`; otherwise the usual project-site path is `https://korkmaz-mert.github.io/merkor.github.io/`. Review visibility and content before enabling Pages.
