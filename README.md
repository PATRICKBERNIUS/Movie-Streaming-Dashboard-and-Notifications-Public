# Movie Streaming Update

> **Note:** This project was made mostly with AI. I designed the features and
> made the decisions; most of the code was written by Claude (Anthropic's AI
> assistant), working in stages with me reviewing, testing, and asking why at
> each step.

A "want to watch" list that tells you which movies on it are streaming on the
services you pay for. It's an app you add to your phone's home screen, plus a
push notification every Friday listing what you can watch.

![The app on a phone](images/app.png)
![A Friday notification](images/notification.png)

## What it does

- **Your watchlist as a poster grid**, built for a phone.
- **Add movies** with suggestions as you type, so you always get the right
  film (not a remake with the same title).
- **Check availability** shows which of your services has each movie.
- **Your services** can be changed in the app.
- **Every Friday** you get a notification of what's streaming. Tap it to open
  the app.

Availability is for the **US only**, and only subscriptions count (not rent or
buy).

## Set up your own copy

About 20 minutes, all in your web browser. Everything used is free.

**You'll need free accounts at** [GitHub](https://github.com/signup),
[Cloudflare](https://dash.cloudflare.com/sign-up),
[Watchmode](https://api.watchmode.com/) and
[TMDB](https://www.themoviedb.org/signup), and the free **ntfy** app on your
phone (search "ntfy" in the App Store or Google Play, or see https://ntfy.sh/).

Open a notes app before you start. You'll collect a few things along the way:

| Write down | You get it in |
|---|---|
| Watchmode API key | Step 1 |
| TMDB API key | Step 1 |
| A passphrase you make up | Step 2 |
| Your project name | Step 2 |
| Your app's server address | Step 2 |
| A notification topic you make up | Step 6 |

### Step 1: Get your two API keys

**Watchmode** (which services have each movie):

1. Go to https://api.watchmode.com/ and sign up.
2. Copy your **API key** into your notes.

![Where to find the Watchmode API key](images/01-watchmode-key.png)

**TMDB** (posters, titles and years):

1. Sign in at https://www.themoviedb.org/, click your profile picture →
   **Settings** → **API**, and request a key (choose "Personal" use).
2. Copy the short **API Key** into your notes. Not the long "Read Access Token".

![Where to find the TMDB API Key](images/02-tmdb-key.png)

### Step 2: Deploy

1. Click this button:

   [![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/PATRICKBERNIUS/movie-streaming-dashboard-and-notifications-public)

2. Sign in to Cloudflare if asked.
3. **If this is your first time connecting GitHub to Cloudflare:** click
   **New GitHub connection**. GitHub asks which repositories Cloudflare can use:
   choose **All repositories**, then **Install & Authorize**. (You can narrow
   this later; see "Optional extras" at the bottom.)

   ![GitHub asking to authorize Cloudflare](images/03-authorize-cloudflare.png)

   > ⚠️ **If you land on a page called "Select a repository", don't pick
   > anything there.** Close it and click the Deploy button above again.
   >
   > ![The page to skip](images/04-select-repository-page.png)

4. Fill in the form. **Fill in every field before clicking Deploy.** Fields
   left as they are keep example values, and the app won't work.

   | Field | What to enter |
   |---|---|
   | **Create private Git repository** | Leave it **unchecked**. The app only works if the repo is public. |
   | **Project name** | Keep `movie-streaming-app`, or pick your own. Write it down. |
   | `GITHUB_TOKEN` | Type `later`. You'll make the real one in step 3. |
   | `WATCHMODE_API_KEY` | Your Watchmode key from step 1. |
   | `TMDB_API_KEY` | Your TMDB key from step 1. |
   | `APP_PASSPHRASE` | Make up a password and write it down. You'll use it to unlock the app. |
   | `GITHUB_OWNER` | Your GitHub username. |
   | `GITHUB_REPO` | The same name as **Project name**. |

   ![The filled-in deploy form](images/05-deploy-form.png)

5. Click **Deploy** and wait for the green check mark (about a minute).

   ![A successful build](images/06-build-success.png)

6. Click **Overview** at the top and copy your app's server address into your
   notes. It looks like `movie-streaming-app.yourname.workers.dev`.

   ![Where to find the server address](images/07-worker-address.png)

Cloudflare has now made a copy of this project in your GitHub account (named
after your project name) and set up the server that runs it.

### Step 3: Let the app save to your GitHub repo

The app saves your watchlist into your new repo, so it needs a GitHub "token"
(a password for apps).

1. On GitHub, click your profile picture → **Settings** → **Developer
   settings** (at the very bottom of the left menu) → **Personal access
   tokens** → **Fine-grained tokens** → **Generate new token**.
2. **Token name:** anything, like `movie app`.
3. **Expiration:** pick the longest option you're comfortable with. When it
   expires, the app stops saving until you make a new one.
4. **Repository access:** choose **Only select repositories** and pick your new
   repo (your project name).
5. **Permissions:** click **Add permissions** → **Contents** → set it to
   **Read and write**. Leave everything else alone.
6. Click **Generate token** and copy it. GitHub only shows it once.

   ![The token settings](images/08-token-settings.png)

7. Back in Cloudflare, open your Worker → **Settings** → **Variables and
   Secrets**. Click the pencil next to `GITHUB_TOKEN`, replace `later` with
   your token, and click **Deploy**.

   ![Editing GITHUB_TOKEN in Cloudflare](images/09-cloudflare-variables.png)

> If Cloudflare shows a yellow box asking you to "update your Wrangler
> configuration", you can ignore it.

### Step 4: Add the Friday job

Cloudflare's copy leaves out one file (GitHub doesn't let it copy automatic
jobs), so you add it yourself.

1. Open [this file](https://github.com/PATRICKBERNIUS/Movie-Streaming-Dashboard-and-Notifications-Public/blob/main/.github/workflows/weekly-check.yml)
   and click the **Copy raw file** button (two overlapping squares, top right
   of the file).

   ![The Copy raw file button](images/10-copy-raw-file.png)

2. Go to your new repo on GitHub and click **Add file** → **Create new file**.
3. In the name box, type exactly: `.github/workflows/weekly-check.yml`
   (GitHub turns each `/` into a folder as you type.)
4. Paste into the big box below and click **Commit changes** twice.

   ![Creating the workflow file](images/11-create-workflow-file.png)

### Step 5: Turn on the app

1. In your new repo, click **Settings** → **Pages** (left menu).
2. Under **Source**, pick **Deploy from a branch**. Under **Branch**, pick
   `main` and `/docs`, then click **Save**.

   ![The Pages settings](images/12-pages-settings.png)

3. Wait 1–2 minutes. Your app is now at
   `https://YOURUSERNAME.github.io/YOUR-PROJECT-NAME/` (your username in
   lowercase).

### Step 6: Set up the Friday notification

1. Open the **ntfy** app on your phone, tap **+**, and make up a topic name.
   Anyone who knows the name can read your notifications, so make it long and
   random, like `yourname-movies-8f2k9q`. Write it down.

   ![Subscribing in ntfy](images/13-ntfy-subscribe.png)

2. In your new repo, click **Settings** → **Secrets and variables** →
   **Actions** → **New repository secret**. Add these two, one at a time:

   | Name | Secret |
   |---|---|
   | `WATCHMODE_API_KEY` | Your Watchmode key (same as before) |
   | `NTFY_TOPIC` | Your topic name |

   ![The two Actions secrets](images/14-actions-secrets.png)

### Step 7: Open the app

1. On your phone, open `https://YOURUSERNAME.github.io/YOUR-PROJECT-NAME/`.
2. Enter your server address (step 2) and passphrase, then tap **Unlock**.
   You only do this once per device.

   ![The unlock screen](images/15-unlock-screen.png)

3. Add your streaming services and a movie or two, then tap **Check
   availability**.
4. Add it to your home screen. **iPhone:** in Safari, tap **Share** → **Add to
   Home Screen**. **Android:** in Chrome, tap **⋮** → **Add to Home screen**.
5. Test the Friday notification now: in your repo, click **Actions** →
   **Weekly streaming availability check** → **Run workflow**. A notification
   arrives in a minute or two.

   ![Running the workflow by hand](images/16-run-workflow.png)

You're done. 🎉

## Keeping it working

- **Keep your repo public.** If it's private, the app shows a 404 page.
- **If Friday notifications stop:** GitHub pauses automatic jobs in repos with
  no activity for 60 days. Go to **Actions**, click the workflow, and click
  **Enable workflow**.
- **If the app says GitHub rejected the token:** your token expired. Make a new
  one (step 3).

## Troubleshooting

| The app says | What to do |
|---|---|
| "... still has the example value" | That field wasn't filled in on the deploy form. Fix it in Cloudflare: Worker → **Settings** → **Variables and Secrets** → pencil icon. |
| "Can't reach that server address" | Check the address you typed (tap **Lock** to enter it again). It's on your Worker's **Overview** page in Cloudflare. |
| "That passphrase didn't work" | Check `APP_PASSPHRASE` in Cloudflare. If you've forgotten it, set a new one there. |
| "GitHub couldn't find the repo ..." | Check `GITHUB_OWNER` and `GITHUB_REPO` in Cloudflare, and that your token was made for this repo (step 3). |
| "GitHub rejected the token" | Make a new token (step 3) and paste it into `GITHUB_TOKEN`. |
| A 404 page instead of the app | Make sure the repo is public and Pages is on (step 5). |

More details: [`worker/README.md`](worker/README.md).

## Optional extras

- **Narrow Cloudflare's GitHub access.** GitHub → **Settings** →
  **Applications** → **Cloudflare Workers and Pages** → **Configure** →
  **Only select repositories** → pick your repo → **Save**.
- **Change the notification day or time.** Edit the `cron` line in
  `.github/workflows/weekly-check.yml`. It's in UTC; the default is Fridays at
  15:00 UTC (11:00 AM Eastern in summer).
- **Use the app from another address.** The server only accepts your GitHub
  Pages address. To allow others, add a text variable `ALLOWED_ORIGIN` to the
  Worker with a comma-separated list of addresses (lowercase, no trailing
  slash).

## How it works

```
phone app --passphrase--> Cloudflare Worker --token--> your GitHub repo (movies.json, streaming_services.json)
                                            --key----> Watchmode (where is it streaming?)
                                            --key----> TMDB (posters, titles, years)
GitHub Actions (every Friday) -> check_availability.py -> Watchmode -> ntfy -> phone
```

- **The repo is the database.** Your watchlist and services are JSON files in
  your repo, and every change is a commit.
- **The Worker holds every secret.** The app is a public web page, so it can't
  safely hold keys. It only knows your passphrase; the Worker, a small server on
  Cloudflare's free tier, holds the keys and makes the calls.
- **One lookup per movie.** Each movie stores its TMDB ID once matched, and
  Watchmode accepts TMDB IDs directly, so each check is one request per movie.
- **No frameworks, no build step.** The app is plain HTML, CSS and JavaScript,
  and the Worker is one file. The app and the Friday job use the same matching
  rules, so they always agree. Availability is never cached.

## Folder layout

```
docs/                                the phone app, served by GitHub Pages
worker/index.js                      the server (Cloudflare Worker)
worker/README.md                     manual Worker setup and troubleshooting
check_availability.py                the Friday job
.github/workflows/weekly-check.yml   when the Friday job runs
movies.json                          your watchlist
streaming_services.json              your services
seen_state.json                      what the Friday job last found
wrangler.jsonc, package.json,        what the Deploy to Cloudflare button reads
  .dev.vars.example
tests/                               tests with fake APIs, no keys needed
images/                              screenshots for this README
```

## Testing

Both parts are tested against fake versions of GitHub, Watchmode and TMDB, so
no real keys are needed. From the repo root:

```
node tests/test_worker.mjs
python tests/test_check_availability.py
```
