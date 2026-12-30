# Plan: test sites on Cloudflare Pages

GitHub Pages serves one site per repository, and here that is production.
Test sites therefore run on Cloudflare Pages, one per branch.

| Branch | Host | URL |
| --- | --- | --- |
| `main` | GitHub Pages | https://vinnie-davida-sondergaard.dk |
| any other branch | Cloudflare Pages | `https://<branch>.vinnie-preview.pages.dev` |

In the preview URL, branch names are lowercased and other characters become
hyphens. The exact URL is in the workflow log.

## Setup (once)

- [x] Create the Cloudflare Pages project. If the name is taken, Cloudflare may
      assign a different `pages.dev` address; use the one it prints. `--force` makes
      Wrangler 4.177 create a Pages project instead of delegating to Workers.

  ```bash
  npx wrangler login
  npx wrangler pages project create vinnie-preview --production-branch main --force
  ```

- [x] Create a Cloudflare API token: custom token, permission
      **Account > Cloudflare Pages > Edit**.
- [x] Add the repository secrets (each command prompts for the value):

  ```bash
  gh secret set CLOUDFLARE_API_TOKEN -R 12fdk/vinnie-davida-sondergaard.dk
  gh secret set CLOUDFLARE_ACCOUNT_ID -R 12fdk/vinnie-davida-sondergaard.dk
  ```

- [x] Re-run the **Deploy preview** workflow on a branch and open its URL.
- [x] Confirm that the preview is not indexable (expect `x-robots-tag: noindex`):

  ```bash
  curl -sI https://<branch>.vinnie-preview.pages.dev | grep -i x-robots-tag
  ```

Until the secrets exist, the workflow skips the deploy with a warning.

## Daily use

1. Push a branch. The preview deploys automatically.
2. Check the preview URL on phone and desktop.
3. Merge the PR to `main`. Production deploys through `pages.yml`.

For one fixed test address, keep a long-lived `test` branch:
`https://test.vinnie-preview.pages.dev`.

## Good to know

- **Bookings are real.** EZME and EasyMe buttons on a preview reach the live
  calendar and shop.
- **Previews are public** to anyone with the link. Cloudflare Access can put a
  login in front of them.
- Previews leave out `CNAME`, `.github` and `assets/originals`.

## Suggested follow-ups (not done here)

- [ ] `CLAUDE.md` calls this repo a test website and a safe sandbox, but `main`
      is production. Correct it.
- [ ] `pages.yml` publishes the whole repo, including 191 MB in
      `assets/originals` that no page uses. Leave that folder out of the deploy.
