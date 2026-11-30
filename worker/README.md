# Movie Streaming Update API (Cloudflare Worker)

`index.js` is the whole backend: one file, no dependencies, no build step.
It holds the secrets and does the talking to GitHub and Watchmode so the phone
app never sees a key.

**Most people should use the Deploy to Cloudflare button in the main README
instead**, which does steps 2 and 3 for you. The manual steps below are for
anyone who'd rather set up the Worker by hand. The test and troubleshooting
sections apply either way.

## Manual setup (browser only, ~20 minutes, nothing to install)

### 1. Make a GitHub token for the Worker

GitHub -> profile picture -> Settings -> Developer settings ->
Personal access tokens -> Fine-grained tokens -> Generate new token.

- Repository access: **Only select repositories** -> pick this repo
- Permissions -> Repository permissions -> **Contents: Read and write**
- Nothing else. Copy the token now; GitHub shows it once.

### 2. Create the Worker

1. Sign up free at https://dash.cloudflare.com (no card needed).
2. Left sidebar: **Workers & Pages** -> **Create** -> **Create Worker**.
3. Name it `movie-streaming-update-api` -> **Deploy** (it deploys a hello-world stub).
4. Click **Edit code**. Delete everything in the editor, paste in all of
   `index.js`, and click **Deploy**.

### 3. Add the configuration

Worker -> **Settings** -> **Variables and Secrets** -> Add. Use the right *type*:

| Name | Type | Value |
|------|------|-------|
| `GITHUB_TOKEN` | **Secret** | token from step 1 |
| `WATCHMODE_API_KEY` | **Secret** | your Watchmode key |
| `APP_PASSPHRASE` | **Secret** | a long phrase you invent (this is your app login) |
| `TMDB_API_KEY` | **Secret** | TMDB "API Key" (v3), for posters. Free at themoviedb.org → Settings → API |
| `GITHUB_OWNER` | Text | your GitHub username |
| `GITHUB_REPO` | Text | this repo's name |
| `ALLOWED_ORIGIN` | Text | Optional. Defaults to `https://YOURUSERNAME.github.io` |

Notes:
- `ALLOWED_ORIGIN` is only needed if the app is served from somewhere other
  than your GitHub Pages address (for example `http://localhost:8000` while
  testing). Write each address **lowercase, no path, no trailing slash**, and
  comma-separate several.
- "Secret" values are hidden after saving. Text values stay readable.
- Click **Deploy** after adding variables.

### 4. Test it

Your Worker's address is shown on its overview page, like
`https://movie-streaming-update-api.YOURNAME.workers.dev`. In a Windows terminal use
`curl.exe` (plain `curl` in PowerShell is something else):

```
curl.exe https://movie-streaming-update-api.YOURNAME.workers.dev/api/health
```
Expect `{"ok":true}`. Then, with your passphrase:

```
curl.exe -H "X-Passphrase: YOUR PASSPHRASE" https://movie-streaming-update-api.YOURNAME.workers.dev/api/data
```
Expect your movies and services. Try again with a wrong passphrase and
expect `{"error":"Wrong or missing passphrase."}`.

## Troubleshooting

| You see | Meaning |
|---------|---------|
| `Wrong or missing passphrase` | header typo, or `APP_PASSPHRASE` not saved/deployed |
| `GitHub rejected the token` | wrong token, wrong repo selected, or Contents isn't Read and write |
| `GitHub returned 404` | `GITHUB_OWNER` / `GITHUB_REPO` misspelled |
| `Watchmode rejected the API key` | `WATCHMODE_API_KEY` wrong |
| `Server is missing the APP_PASSPHRASE secret` | add it, then Deploy |
| `Posters unavailable: ...missing the TMDB_API_KEY secret` | add it, then Deploy |
| `TMDB rejected the API key` | used the long "Read Access Token" instead of the short "API Key" |

## Changing the code later

If you used the Deploy to Cloudflare button, just edit `index.js` in the repo:
Cloudflare redeploys automatically. If you set the Worker up by hand, paste the
new `index.js` into the Cloudflare editor and Deploy.
