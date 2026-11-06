# Viper Service History

[![Live Demo](https://img.shields.io/badge/Live-Demo-66b2ff?style=for-the-badge&logo=google-chrome&logoColor=white)](https://dreamerskymaster.github.io/viper-service-history/)
[![Launch Video](https://img.shields.io/badge/Launch%20Video-MP4-ff0055?style=for-the-badge&logo=youtube&logoColor=white)](brag-output/brag.mp4)
[![Architecture: Zero--Build](https://img.shields.io/badge/Architecture-Zero--Build-10b981?style=for-the-badge)](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/First_steps/What_is_JavaScript)
[![License: Reference](https://img.shields.io/badge/License-Reference-yellow.svg?style=for-the-badge)](LICENSE)

An interactive, single-file service and expense dashboard for a 2013 Volkswagen Passat SE (nicknamed "Viper"), styled like a night-time instrument cluster with offline localStorage persistence.

![Viper Service History Demo](docs/demo.gif)

## Run Locally
Double-click `index.html` or run:
```bash
python3 -m http.server 8000
```

## Live site

After you deploy (see below), the page will be at:

```
https://<your-username>.github.io/viper-service-history/
```

Replace `<your-username>` with your GitHub username.

## Privacy: read this first

This dashboard contains real personal data: full VIN, license plate, home address, owner name, insurance carrier, and financial figures. GitHub Pages sites are public, and on a free GitHub plan Pages only works on a public repository. Publishing as is puts all of that on the open web.

Pick one of these before you push:

1. Private repository, no Pages. Safest. You still get version history and can open `index.html` locally.
2. Private repository with Pages. Requires a paid plan (GitHub Pro or higher). The URL is still public once Pages is on, so this only hides the source, not the page.
3. Public repository with a redacted build. Keep a full private copy for yourself and publish a version with the VIN masked, the plate hidden, and the address removed. Ask and this redacted `index.html` can be generated for you.

Do not publish the full version to a public repo unless you are comfortable with your VIN, plate, and address being searchable.

## Features

- Four tabs: Maintenance, Expenses, Full history, and Flags.
- Maintenance cards grouped by status (done, upcoming, watch) with priority tags, provider tags (DIY, Nahid, Hank May's, dealer, verified, planned), category chips, live search, and per card detail notes.
- Mark upcoming jobs as done with one click. The state is saved in your browser.
- Expenses tab with category totals and a running grand total that only counts confirmed amounts.
- Full history tab: a chronological owner and Carfax timeline, oldest first, including the lease, the lease buyout, and your ownership.
- Flags tab: reconciliation notes with severity levels. Each flag has a Clear button, plus Show cleared, Clear all, and Restore all controls. Cleared flags are remembered and drop out of the action needed count.
- Everything persists across visits using `localStorage`. Nothing is sent anywhere; there is no backend and no analytics.
- Works fully offline once loaded (the only external request is Google Fonts, and it degrades gracefully without them).

## Vehicle at a glance

- 2013 Volkswagen Passat SE, 2.5L 5 cylinder (engine code CBUA), front wheel drive.
- Second hand, owned outright, no lien.
- Maintenance philosophy: sell within about 12 months, so spend only on reliability and safety and avoid over investing.

## Run it locally

Option A, simplest: double click `index.html` to open it in your browser.

Option B, local web server (useful if a browser blocks local file features):

```bash
cd viper-service-history
python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser.

## Deploy to GitHub Pages

First check that you have the tools:

```bash
git --version
gh --version   # optional, only for the CLI method
```

If git is missing on macOS, install with Homebrew:

```bash
brew install git gh
```

### Method 1: GitHub CLI (fastest)

```bash
cd viper-service-history
gh auth login                      # one time, follow the prompts
git init
git add .
git commit -m "Initial commit: Viper service history dashboard"
gh repo create viper-service-history --public --source=. --remote=origin --push
```

Then turn on Pages (either command below works after you set OWNER to your username):

```bash
gh api -X POST -H "Accept: application/vnd.github+json" \
  /repos/OWNER/viper-service-history/pages \
  -f "source[branch]=main" -f "source[path]=/"
```

If that API call gives you trouble, just use the web UI step in Method 2.

For a private repo instead, swap `--public` for `--private` (remember Pages then needs a paid plan).

### Method 2: Web plus git (no CLI needed)

1. On github.com, click New repository. Name it `viper-service-history`. Choose Public or Private. Do not add a README (this repo already has one). Click Create.
2. In your terminal:

```bash
cd viper-service-history
git init
git add .
git commit -m "Initial commit: Viper service history dashboard"
git branch -M main
git remote add origin https://github.com/<your-username>/viper-service-history.git
git push -u origin main
```

3. On GitHub, open the repo, then Settings, then Pages.
4. Under Build and deployment, set Source to "Deploy from a branch".
5. Set Branch to `main` and folder to `/ (root)`, then Save.
6. Wait about one minute, refresh the Pages settings, and your live URL will appear.

### Updating the site later

Any time you change `index.html`:

```bash
git add index.html
git commit -m "Update service records"
git push
```

Pages redeploys automatically within a minute or two.

## How to edit the data

All content lives in four JavaScript arrays inside the `<script>` block at the bottom of `index.html`. No database, no separate data files.

- `RECORDS`: maintenance items. Fields: `id`, `title`, `cat`, `status` (done, upcoming, or watch), `prio`, `who`, `cost`, `date`, `miles`, `note`.
- `EXPENSES`: money spent. Fields: `d` (display date), `sort` (sort key), `item`, `where`, `cat`, `amt` (use `null` for unknown so it is not counted), `pay`, `note`.
- `HISTORY`: the timeline. An entry with an `owner` field starts a new owner band; other entries are events with `d`, `mi`, `prov`, `work`, and an optional `major` flag.
- `FLAGS`: reconciliation notes. Fields: `sev` (high, med, info, good), `t` (title), `p` (paragraph).

The grand total, category chips, tab counts, and stat cards all recompute from these arrays on load, so you only edit the data, not the display code.

## localStorage keys

- `viper_service_tracker_v2`: which upcoming jobs you have marked done.
- `viper_flags_cleared_v2`: which flags you have cleared.

To reset progress, clear these keys in your browser dev tools, or use the in page controls (the maintenance reset button and the flags Restore all button).

## Repository structure

```
viper-service-history/
  index.html     the entire dashboard (markup, styles, data, and logic)
  README.md      this file
  LICENSE        personal use notice
  .gitignore     OS and editor noise
```

## Tech notes

- Plain HTML, CSS, and vanilla JavaScript. Fonts: Oswald, Inter, and JetBrains Mono via Google Fonts.
- No dependencies to install, no bundler, no framework.
- Tested in current Chrome, Safari, Firefox, and Edge.

## License

Personal project. See the LICENSE file. The code is here for reference; the vehicle data is personal, so please do not copy it.
