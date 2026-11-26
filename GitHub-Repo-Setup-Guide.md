# Setting Up the AI Literacy Games Repository on GitHub — A Complete Beginner's Guide

This guide takes someone who has **never used GitHub** from zero to a fully public, open-source repository with a live demo website — all through the browser. No coding, no installs, no command line, no credit card.

- **Time:** about 20 minutes
- **Cost:** $0
- **You'll end up with:** a public repo, a live "pick-your-game" website, an illustrated demo page, a filled-in **About** section, and a tagged **v1.0.0** release.

> This guide assumes the GitHub username **`DL508`** and a repository named **`k12-ai-literacy-games`**. GitHub shows usernames in lowercase inside web links, so your links will use `dl508`. If you use a different username or repo name, just substitute it wherever you see those below.

---

## What you'll upload

Keep every filename exactly as provided. These are all the files in the project:

```
index.html                      ← welcome menu (shown first)
ai-quest-academy.html           ← 🚀 students game
the-socratic-staffroom.html     ← 🏛️ teachers game
the-ai-talk.html                ← ☕ parents game
demo.html                       ← illustrated walkthrough
README.md                       ← the repo's front page
LICENSE                         ← MIT open-source license
CONTRIBUTING.md                 ← how others can help (optional but recommended)
GitHub-Repo-Setup-Guide.md      ← this guide
.nojekyll                       ← tells GitHub Pages to serve files as-is
screenshots/                    ← folder of preview images (4 files)
.github/                        ← folder of issue templates (bug, content, translation)
```

> **Don't rename anything to something else by accident.** The links and the welcome menu depend on these exact names. `index.html` is special — it's the page a website shows by default — so leave it named `index.html`.

---

## Part 1 — Create your free account (skip if you have `DL508`)

1. Go to **<https://github.com/signup>**.
2. Enter your email, a password, and the username (**`DL508`**). Finish the puzzle and **verify your email** from the link GitHub sends.
3. Choose the **Free** plan if asked. You never need a paid plan.

If you already have the `DL508` account, just **sign in** and continue.

---

## Part 2 — Create the repository (your project folder)

1. Signed in, click the **+** (top-right) → **New repository**.
2. **Repository name:** `k12-ai-literacy-games`
3. **Description:** `Free, open-source AI-literacy games for K–12 students, teachers, and parents.`
4. Set it to **Public** (required for free GitHub Pages and for open source).
5. Check **"Add a README file."** (We'll replace it in a moment — it just makes the next steps smoother.)
6. Under **"Add a license,"** you *can* pick **MIT** here. If you do, you can skip uploading the `LICENSE` file later. Either way works; this project already includes a `LICENSE` file.
7. Click **Create repository**.

---

## Part 3 — Upload the project files

GitHub lets you drag files right into the browser.

1. On your new repo page, click **Add file** → **Upload files**.
2. From your computer, **drag in all the top-level files**: `index.html`, `ai-quest-academy.html`, `the-socratic-staffroom.html`, `the-ai-talk.html`, `demo.html`, `README.md`, `LICENSE`, `GitHub-Repo-Setup-Guide.md`, and `.nojekyll`.
   - When GitHub asks whether to replace the existing `README.md` (and `LICENSE`, if you added one in Part 2), **yes, replace it** — the included versions are the ones you want.
3. Scroll down to **"Commit changes"** ("commit" just means "save") and click the green **Commit changes** button.

### Uploading the `screenshots` folder
Folders upload by dragging the whole folder in:

1. Click **Add file** → **Upload files** again.
2. **Drag the entire `screenshots` folder** onto the upload area (not the four files individually — drag the folder, so GitHub keeps them inside `screenshots/`). You should see `screenshots/landing.svg`, `screenshots/students.svg`, `screenshots/teachers.svg`, `screenshots/parents.svg`.
3. Click **Commit changes**.

> **Tip if folder-drag doesn't work in your browser:** click **Add file → Create new file**, and in the name box type `screenshots/landing.svg`. Typing the `/` creates the folder. Then paste the file's contents and commit. Repeat for each image. (Dragging the folder is easier; try that first.)

When you're done, your repo's front page should show the README with the game screenshots, and the file list should include a `screenshots` folder.

### Uploading the issue templates (the `.github` folder)
This optional folder gives visitors tidy forms for reporting bugs or suggesting content.

1. Click **Add file** → **Upload files** and **drag the entire `.github` folder** in. GitHub will keep its contents at `.github/ISSUE_TEMPLATE/…`.
2. Click **Commit changes**.

> **If folder-drag doesn't work:** click **Add file → Create new file** and type the name `.github/ISSUE_TEMPLATE/bug_report.yml` (typing the `/`s creates the folders), paste that file's contents, and commit. Repeat for `content_suggestion.yml`, `translation.yml`, and `config.yml`. Once uploaded, anyone clicking **Issues → New issue** will see your templates. (You can also skip this folder entirely — it's a nice-to-have.)

---

## Part 4 — Turn on the live website (GitHub Pages)

This publishes your files as a real website.

1. On the repo page, click the **Settings** tab.
2. In the left menu, click **Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Under **Branch**, pick **`main`**, keep the folder **`/ (root)`**, and click **Save**.
5. Wait **1–3 minutes**, then reload the page. A banner appears: **"Your site is live at …"**

Your links will be:

```
Menu (share this one):   https://dl508.github.io/k12-ai-literacy-games/
Demo walkthrough:        https://dl508.github.io/k12-ai-literacy-games/demo.html
Students:                https://dl508.github.io/k12-ai-literacy-games/ai-quest-academy.html
Teachers:                https://dl508.github.io/k12-ai-literacy-games/the-socratic-staffroom.html
Parents:                 https://dl508.github.io/k12-ai-literacy-games/the-ai-talk.html
```

**Open the menu link** in a new tab and on your phone to confirm everything works.

---

## Part 5 — Fill in the "About this project" section

The **About** box is the short summary that appears in the top-right of your repository's front page. A good one helps people (and search engines) understand the project at a glance — this mirrors how well-known open-source projects present themselves.

1. On your repo's main page, next to **About** (top-right), click the **⚙️ gear icon**.
2. Fill in the panel:
   - **Description:**
     > `Free, open-source AI-literacy games for the whole K–12 school community — students, teachers, and parents. No accounts, no tracking. MIT licensed.`
   - **Website:** paste your live menu link:
     > `https://dl508.github.io/k12-ai-literacy-games/`
   - **Topics** (type each, press Enter): `ai-literacy`, `education`, `k12`, `edtech`, `games`, `socratic-method`, `open-source`, `teachers`, `parents`, `students`, `html`, `javascript`
   - Check **"Use your GitHub Pages website"** if offered, so the Website field auto-fills.
3. Click **Save changes**.

Your repo now has a professional-looking header: a one-line description, a clickable live-site link, and topic tags that make it discoverable.

---

## Part 6 — Publish "versions" with Releases (recommended)

A **Release** is GitHub's way of marking an official version (like **v1.0.0**) that people can cite and download as a `.zip`. It's optional but makes the project feel finished and lets you track updates over time.

1. On the repo's front page, in the right sidebar, click **Releases** → **Create a new release** (or **Draft a new release**).
2. Click **Choose a tag**, type **`v1.0.0`**, and select **"Create new tag on publish."**
3. **Release title:** `v1.0.0 — First public release`
4. **Describe this release** (example):
   > First open-source release of the AI Literacy Games. Includes three complete games — AI Quest Academy (students), The Socratic Staffroom (teachers), and The AI Talk (parents) — plus a welcome menu and an illustrated demo page. MIT licensed.
5. Click **Publish release**.

GitHub automatically attaches a downloadable **Source code (zip/tar)** so anyone can grab that exact version.

### Releasing a new version later
When you update a game, upload the new file (Part 7), then repeat Part 6 with the next number: **`v1.1.0`** for new content/features, or **`v1.0.1`** for small fixes. Each release keeps a permanent snapshot, so schools can stay on a version that works for them.

---

## Part 7 — Updating a game or page later (no code)

1. Repo page → **Add file → Upload files**.
2. Drag in the new file using the **exact same filename** it's replacing.
3. **Commit changes** and confirm the replacement.
4. Wait ~1 minute; the live site updates automatically. (If your browser shows the old version, refresh hard or open a private/incognito window.)

Updating one file never affects the others.

---

## Part 8 — Share it

- Share the **menu link** (`…/k12-ai-literacy-games/`) with everyone — it lets each person pick their game.
- Or share the **direct links** per audience (students to classrooms, teachers to staff, parents on a handout).
- Make a free **QR code** by pasting any link into a "QR code generator" website — handy for posters and back-to-school night.

**Sample note:**
> Three free AI-literacy games — no sign-up, no download, nothing collected:
> https://dl508.github.io/k12-ai-literacy-games/
> Pick Students, Teachers, or Parents. About 15 minutes each.

---

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| "There isn't a GitHub Pages site here" / 404 | Pages not on yet, or still publishing | Re-check Part 4 (Source = Deploy from a branch, Branch = `main`); wait 2–3 min and reload |
| README shows but screenshots are broken | The `screenshots` folder wasn't uploaded, or files landed at the top level | Re-upload by dragging the **folder** so images sit inside `screenshots/` |
| A game link gives 404 | Filename typo or not uploaded | Confirm the file is in the repo and the link spelling matches exactly (names are case-sensitive) |
| Changes don't show after re-upload | Browser cached the old file | Hard-refresh or use a private/incognito window; wait a minute |
| Can't find Settings → Pages | Repo is Private | Settings → General → "Change visibility" → **Public** |
| No sound in a game | Browsers block audio until first tap (normal) | Tap any button; check the game's 🔊 toggle |

---

## Quick checklist

- [ ] Signed in to GitHub (`DL508`)
- [ ] Created **public** repo `k12-ai-literacy-games`
- [ ] Uploaded all top-level files, the `screenshots` folder, and (optional) the `.github` folder
- [ ] Turned on **Settings → Pages** (Deploy from `main`, root)
- [ ] Confirmed the live menu link opens and games play
- [ ] Filled in the **About** section (description, website, topics)
- [ ] Published a **v1.0.0** release
- [ ] Shared the menu link / QR code

That's it — a public, open-source, live project anyone in your school community can use. 🎓
