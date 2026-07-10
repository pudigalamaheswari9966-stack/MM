# Our Story

A small one-page site: tap a year, see the photo full-screen with red heart
animations, your song playing, and a love quote.

## How to put this online with GitHub (free link)

1. Go to https://github.com and log in (or create a free account).
2. Click the **+** icon (top right) → **New repository**.
3. Give it a name, e.g. `our-story`, keep it **Public**, click **Create repository**.
4. On the new repo page, click **Add file → Upload files**.
5. Drag in **everything from this folder** (`index.html`, `README.md`, and the
   whole `assets` folder with its `images` and `audio` subfolders) and click
   **Commit changes**.
6. Go to the repo's **Settings → Pages** (left sidebar).
7. Under "Build and deployment" → **Source**, choose **Deploy from a branch**,
   branch **main**, folder **/(root)**, then **Save**.
8. Wait about a minute, refresh the page — GitHub will show your live link,
   something like:
   `https://your-username.github.io/our-story/`

That link is the one you can share. Anyone who opens it and taps a year
gets the photo, the animation, and the music.

## Adding more years later

Open `index.html`, find the `YEARS` array near the top of the `<script>`
section, and copy one of the existing entries — change the `year`, `tag`,
`date`, `img` (put the new photo in `assets/images/`), and `quote`. A new
tile appears on the homepage automatically.

## Changing the song

Replace `assets/audio/bgm.aac` with any other audio file and keep the same
file name — or rename it and update the `src` on the `<audio>` tag at the
bottom of `index.html`.
