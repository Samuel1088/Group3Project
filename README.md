# Group Three Web Programming and Application Project

A static HTML and CSS website covering foundational Computer Science concepts, including the history of computers, major areas of Computer Science, hardware and software, key terminologies, computer components, and advantages/disadvantages of technology.

## Project Structure

- `index.html` — Main HTML entrypoint
- `index.css` — Page layout and responsive styles
- `main-background.png` — Background image referenced by `index.css`

## Local Preview

Open `index.html` directly in a browser, or run a local static server from this folder:

```bash
npx serve .
```

## Publish to GitHub

This repository already points `origin` to `https://github.com/Samuel1088/Group3Project.git`. Push the `main` branch with:

```bash
git push -u origin main
```

## Deploy on Vercel

1. Sign in to [Vercel](https://vercel.com/) and click **Add New... → Project**.
2. Import the `Samuel1088/Group3Project` GitHub repository.
3. Keep the default settings for a static site:
   - **Framework Preset:** Other
   - **Root Directory:** `./`
   - **Build Command:** *(leave empty)*
   - **Output Directory:** *(leave empty)*
4. Click **Deploy**. Vercel will serve `index.html` automatically at the root URL (`/`).
