# Math Quiz Champions 🍫

A single-file math quiz game — solo or full-game pass-and-play multiplayer (2–8 players), 10 questions per game, 10 seconds per question, 10 topics, 3 difficulty levels (Low/Medium/High), 1,195+ procedurally generated questions. Winner gets a chocolate 🍫 celebration.

## What's in this folder
- **`index.html`** — the entire game. One file, no dependencies.
- **`.nojekyll`** — an empty marker file. Without it, GitHub Pages can run its default Jekyll build process and replace your game with a generic theme page (this is almost certainly what caused the "Maths-Wizard-" placeholder page you saw earlier instead of the actual game).
- **`README.md`** — this file.

## Play it right now, no upload needed
Double-click `index.html`, or drag it into any browser tab. That's it — no server, no internet connection required.

---

# Full setup: from zero to a shareable link

Follow these steps in order. Don't skip the visibility step — a private repo is the #1 reason people get a 404 on GitHub Pages.

## Step 1 — Create a GitHub account (skip if you have one)
Go to [github.com](https://github.com) → **Sign up** → follow the prompts. It's free.

## Step 2 — Create a new repository
1. Click the **+** icon in the top-right corner → **New repository**
2. Name it, e.g. `math-quiz-champions`
3. **Set visibility to Public** — this matters. GitHub Pages will not build a site for a private repo unless you're on a paid plan; it just silently 404s.
4. Do **not** check "Add a README" if you plan to upload the one included here (or check it and overwrite it in Step 3 — either is fine).
5. Do **not** use the "Choose a theme" / Jekyll theme picker option if it's offered. This is what generates the generic placeholder page that overrides your game.
6. Click **Create repository**.

## Step 3 — Upload the three files
1. On your new repo's page, click **Add file → Upload files**
2. Drag in all three files from this folder: `index.html`, `.nojekyll`, and `README.md`
   - `.nojekyll` has no filename extension and no content — that's correct, it's just a flag file. Make sure your browser/file manager didn't hide it (it can look invisible on some systems since it starts with a dot; if you can't see it after downloading, let me know and I'll zip the files instead).
3. Scroll down, write a commit message like "Add math quiz game"
4. Click **Commit changes**
5. Confirm on the repo's main **Code** tab that `index.html` and `.nojekyll` are both listed at the **top level** — not inside any subfolder. This is the second most common cause of a 404.

## Step 4 — Turn on GitHub Pages
1. In your repo, click **Settings** (top menu bar)
2. In the left sidebar, click **Pages**
3. Under "Build and deployment" → **Source**, select **Deploy from a branch**
4. Under **Branch**, choose your default branch (usually `main`) and folder **/ (root)**
5. Click **Save**

## Step 5 — Confirm it actually built
1. Go to the **Actions** tab in your repo
2. Look for a workflow run called "pages build and deployment"
3. A green checkmark ✅ means it's live. A red ✗ means it failed — click into it to see the error (almost always a missing file or wrong folder).
4. Back in **Settings → Pages**, once built, GitHub shows a message like "Your site is live at `https://<username>.github.io/<repo-name>/`" with a link — click it.

## Step 6 — Test it
Open the link on your phone and on a desktop browser. You should see the "Math Quiz Champions" home screen with Solo Play / Multiplayer buttons — not a blank page, not a theme placeholder, not a 404.

Share that link with anyone — it works on any device with a browser, no download needed.

---

# Troubleshooting

**Still seeing a 404?**
- Double-check the repo is Public (repo name at the top of the page should NOT say "Private")
- Check the Actions tab for a failed build (red ✗) and read the error
- Confirm the branch selected in Settings → Pages matches your repo's actual default branch name

**Seeing a "Maths-Wizard-" / generic title-and-tagline placeholder page instead of the game?**
- This means Jekyll's default theme is still running instead of serving your file directly. Confirm `.nojekyll` is actually present at the repo root (check the Code tab file list — it may not show without clicking "show hidden files" depending on your view, but it should still be listed like any other file)
- Also confirm there's no `_config.yml` file anywhere in the repo (delete it if one exists — it's what tells Jekyll to apply a theme)

**Game loads but looks broken/unstyled?**
- Make sure you uploaded the whole `index.html` file without any modification — it's fully self-contained (HTML, CSS, and JS all in one file), so nothing external should be missing.

---

## Later: Play Store / App Store
Once the web version is confirmed working, wrapping it for Android/iOS app stores requires a native packaging step (e.g. Capacitor) and your own developer accounts. Ask me when you're ready and I'll walk you through that separately — it's a bigger process best done after the web version is confirmed live.

## Customizing later
Everything — question generators, topics, difficulty ranges, timer length, number of questions, and styling — lives in the single `index.html` file in clearly labeled sections:
- `GENERATORS` — one function per topic, difficulty-aware; add a new key here to add a new topic.
- `startTimer()` — change `state.timeLeft = 10` to adjust the per-question timer.
- `pickQuestions(topics, difficulty, 10)` — change `10` to alter how many questions are in a game.
