# doodles

Quick, throwaway static HTML pages the owner shares with friends (game rules,
little explainers). No backend, no data, no build step: GitHub Pages serves the
files as they are.

## How it's set up

- Repo: `pjtemps/doodles`, public (GitHub Pages on a free org needs that).
- Pages deploys from the `main` branch, root folder. Each push to `main` is
  live about a minute later.
- Each page is a folder holding an `index.html`:
  `game-rules/index.html` → https://pjtemps.github.io/doodles/game-rules/
- The root `index.html` only says "nothing to see here". Never turn it into a
  list of pages, and don't add a list anywhere else.
- `.nojekyll` makes Pages serve files as-is (no Jekyll processing). Keep it.
- `hello/` is the sample page used to test the setup.

## "Add a page called X with this HTML"

1. Turn X into a folder name (slug): lowercase, words joined by hyphens, only
   `a-z`, `0-9` and `-` ("Game Rules!" → `game-rules`). If that folder already
   exists, ask whether to replace it or use another name.
2. Save the HTML exactly as given to `<slug>/index.html`; don't restyle or
   rewrite it. If it's only a fragment, wrap it in a minimal page (doctype,
   `<meta charset="utf-8">`, the viewport meta, a `<title>`). Images or other
   files the page uses go in the same folder, linked with relative paths.
3. Commit straight to `main` ("Add <slug>") and push. This is the owner's
   standing instruction: no other branches, no pull requests, because Pages
   only serves `main`.
4. Wait for the deploy: poll
   `gh api repos/pjtemps/doodles/pages/builds/latest --jq '{status, commit}'`
   until `commit` is the SHA you pushed and `status` is `built` (`errored`:
   check the repo's Actions run). Then confirm the page answers 200:
   `curl -sI https://pjtemps.github.io/doodles/<slug>/`
5. Reply with the link: `https://pjtemps.github.io/doodles/<slug>/`

To change or delete a page: edit or remove its folder, push to `main`, and wait
for the deploy the same way.

## Good to know

- Everything here is public. The site has no list of pages, but anyone who
  opens the repo on GitHub sees every folder. Never put anything private here.
- A new Claude session needs `pjtemps/doodles` attached (selected when the
  session starts) to read this file and push.
