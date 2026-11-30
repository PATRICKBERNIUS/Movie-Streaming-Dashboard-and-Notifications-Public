# Movie Streaming Update

> **Note:** This project was made mostly with AI. I designed the features and
> made the decisions; most of the code was written by Claude (Anthropic's AI
> assistant), working in stages with me reviewing, testing, and asking why at
> each step.

A "want to watch" list that tells you which movies on it are streaming on the
services you subscribe to. It's a phone app you install on your home screen,
plus a weekly push notification every Friday.

You can set up your own copy in about 15 minutes, all in the browser. You
bring your own (free) API keys, and everything runs on free tiers of GitHub,
Cloudflare, and ntfy.

<!-- Add a screenshot of the app and of a Friday notification here -->

## What it does

- **Poster grid** of your watchlist, two columns, built for a phone.
- **Add movies** with suggestions as you type. Picking one saves the exact film
  and year, so a remake or an older film with the same title can't be mixed up.
- **Match years:** a review screen that finds the right film for movies added
  without one. Confirm, correct, or skip each, then save them all at once.
- **Check availability** sorts the list into *Available*, *Not on your
  services*, and *Not checked yet*, showing which of your services has each movie.
- **Your services** are editable in the app.
- **Friday notification:** a weekly digest of what's streaming. Tapping it
  opens the app.

Limits to know about: availability is for the **US only**, and only
subscription streams count (not rent or buy).

## How it works

```
phone app --passphrase--> Cloudflare Worker --token--> GitHub repo (movies.json, streaming_services.json)
                                            --key----> Watchmode (where is it streaming?)
                                            --key----> TMDB (posters, titles, years)
GitHub Actions (every Friday) -> check_availability.py -> Watchmode -> ntfy -> phone
```

- **The repo is the database.** The watchlist and service list are JSON files
  in your repo. The app edits them through GitHub's API, so every change is a
  commit and the history is free.
- **The Worker holds every secret.** The app is a static page, and anything in
  a static page can be read by whoever opens it. So the page only knows a
  passphrase, and the Worker, a small server on Cloudflare's free tier,
  holds the GitHub token and API keys and makes the calls for it.
- **One lookup per movie.** Each movie stores its TMDB ID once it's matched.
  Watchmode accepts TMDB IDs directly, so a check needs one Watchmode call
  per movie instead of a search plus a lookup.

## Setup

**You'll need free accounts at:** [GitHub](https://github.com/signup),
[Cloudflare](https://dash.cloudflare.com/sign-up),
[Watchmode](https://api.watchmode.com/), and
[TMDB](https://www.themoviedb.org/signup), plus the
[ntfy](https://ntfy.sh/) app on your phone. No credit card needed for any of them.

### 1. Get your API keys

- **Watchmode** (which services have each movie): sign up at
  https://api.watchmode.com/ and copy your API key. The free plan has a monthly
  request limit; each Friday check uses about one request per movie, plus any
  checks you run from the app.
- **TMDB** (posters, titles, years): Settings → API. Copy the short
  **API Key**, not the long "Read Access Token".

### 2. Deploy

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/PATRICKBERNIUS/movie-streaming-dashboard-and-notifications-public)

Click the button and sign in to Cloudflare and GitHub when asked. This makes
your own copy of this repo on GitHub and deploys the server (the "Worker") to
Cloudflare. Fill in the form; each field says what to put in it. For
`GITHUB_TOKEN`, type `later` for now, since the repo it needs access to doesn't
exist until this step finishes.

When it's done, open the Worker in Cloudflare and copy its address from the
overview page. It looks like
`movie-streaming-update-api.YOURNAME.workers.dev`. You'll need it in step 6.

### 3. Give the Worker access to your repo

The Worker saves your watchlist to your new repo, so it needs a GitHub token.

1. GitHub → profile picture → **Settings** → **Developer settings** →
   **Personal access tokens** → **Fine-grained tokens** → **Generate new token**.
2. Repository access: **Only select repositories** → pick your new repo.
3. Permissions → Repository permissions → **Contents: Read and write**.
   Nothing else.
4. Copy the token (GitHub only shows it once).
5. Cloudflare → your Worker → **Settings** → **Variables and Secrets** → edit
   `GITHUB_TOKEN`, paste the token, and save.

**Optional:** your Worker redeploys every time your repo changes, including
every time you add a movie. That's harmless, but you can limit it to code
changes: Worker → **Settings** → **Build** → **Build watch paths**, and set
it to only include `worker/*`.

### 4. Turn on the app

In your new repo on GitHub:

1. Make sure the repo is **public** (Settings → General, at the bottom).
   GitHub Pages, which serves the app, is free only for public repos. Your
   watchlist will be visible in the repo; your keys will not.
2. **Settings → Pages** → Source: *Deploy from a branch*, branch `main`,
   folder `/docs` → Save. After a minute or two, your app is at
   `https://YOURUSERNAME.github.io/YOUR-REPO-NAME/`.

### 5. Set up the Friday notification

1. In the ntfy app, subscribe to a topic name you make up. Anyone who knows the
   topic name can read its notifications, so make it long and random, like
   `yourname-movies-8f2k9q`.
2. Repo **Settings → Secrets and variables → Actions** → **New repository
   secret**. Add `WATCHMODE_API_KEY` (same key as before) and `NTFY_TOPIC`.

### 6. Open the app

Open your app's address on your phone. The first time, it asks for your
Worker's address (from step 2) and your passphrase; after that it remembers
both. Add a movie or two, pick your services, and tap **Check availability**.

To install it, on iPhone open it in Safari → Share → **Add to Home Screen**.
On Android, open it in Chrome → menu → **Add to Home screen**.

To test the Friday notification right away: repo **Actions** tab →
*Weekly streaming availability check* → **Run workflow**.

## Customizing

- **Notification day and time:** edit the `cron` line in
  `.github/workflows/weekly-check.yml`. It's in UTC; the default is
  Fridays 15:00 UTC.
- **Your services:** edit them in the app. Matching is strict on purpose:
  "Peacock Premium" counts as Peacock, but "Cinemax" does not count as Max.

## Troubleshooting

- **App shows an error about the passphrase, GitHub, or keys:** see the
  troubleshooting table in [`worker/README.md`](worker/README.md).
- **"Can't reach that server address":** check the Worker address you
  typed (tap **Lock** to enter it again). If it's right, see the next item.
- **App works on your Pages address but not somewhere else:** the Worker only
  accepts requests from `https://YOURUSERNAME.github.io` by default. To allow
  other addresses, add a text variable `ALLOWED_ORIGIN` to the Worker with a
  comma-separated list (lowercase, no trailing slash).
- **Friday notification stopped coming:** GitHub pauses scheduled workflows
  in repos with no activity for 60 days. Go to the **Actions** tab and
  re-enable the workflow.
- **Friday job fails with "No services listed":** add at least one service
  in the app.
- **App says GitHub rejected the token:** you may still have `later` in
  `GITHUB_TOKEN`. Do step 3.

## Design decisions

- **No frameworks, no build step.** The app is plain HTML, CSS, and JavaScript,
  and the Worker is a single file.
- **Availability is never cached.** Streaming catalogs change often, so every
  check is live.
- **The app and the Friday job share the same matching rules,** so they
  always agree.

## Folder layout

```
docs/                                the phone app, served by GitHub Pages
  index.html, app.js, style.css
  manifest.webmanifest, icons/       makes it installable on a home screen
worker/index.js                      the API (Cloudflare Worker)
worker/README.md                     manual Worker setup and troubleshooting
wrangler.jsonc, package.json,        what the Deploy to Cloudflare button reads
  .dev.vars.example
check_availability.py                the Friday job
.github/workflows/weekly-check.yml   when the Friday job runs
movies.json                          the watchlist
streaming_services.json              your services
seen_state.json                      what the Friday job last reported
tests/                               tests with fake APIs, no keys needed
```

## Testing

The Worker is tested by importing it in Node and replacing `fetch` with fake
GitHub, Watchmode, and TMDB servers, so every route and error path can be
checked without real keys. The Friday job is tested the same way in Python.
From the repo root:

```
node tests/test_worker.mjs
python tests/test_check_availability.py
```
