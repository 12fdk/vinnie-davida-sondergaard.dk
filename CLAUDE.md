# CLAUDE.md

## About this repo

This is the **production website** https://vinnie-davida-sondergaard.dk.
`main` deploys to it through **GitHub Pages**.

## Workflow — ALWAYS use a branch and a PR

- Never commit or push to `main`. It is protected and only accepts pull requests.
- Before you change files, create a branch from an up-to-date `main` (or continue
  on the branch of the open PR for the same task).
- Every pushed branch gets a test site at `https://<branch>.vinnie-preview.pages.dev`.
  Check it before the merge. Details: [`.github/PREVIEW.md`](.github/PREVIEW.md).
- Booking buttons on test sites are live. Do not submit forms or make bookings.
- Do not merge a PR unless the user asks for it.

## Design reference — ALWAYS USE

**[`design.md`](design.md) is the design source of truth for this repo.**
Always read and follow `design.md` when creating or testing any design here. It
contains the brand, color palette, typography, content/copy, and the catalogue
of reusable media assets in [`assets/images/source/`](assets/images/source/).

The site has **three distinct focuses** (each should look/feel different in tone;
see `design.md` §2):

- **Klinik** — Fysiurgisk massage; calm/clinical, leads to booking & calendar.
- **Workout** — Outdoor training (currently TRX, may expand); energetic, with signup.
- **People & Performance** — B2B professional services; polished and premium.

## Local preview — ALWAYS run after each new feature

After implementing each new feature/change, **start a local test server so I can
verify it in the browser**. This is a static site, so serve from the repo root:

```bash
python3 -m http.server 8765
```

Then share the URLs to check:
- Landing: http://localhost:8765/
- Klinik: http://localhost:8765/klinik/
- Workout: http://localhost:8765/workout/
- People & Performance: http://localhost:8765/people-performance/

Notes:
- If port 8765 is busy, free it (`pkill -f "http.server 8765"`) or pick another port.
- Run the server in the background so work can continue, and stop it when no longer needed.
