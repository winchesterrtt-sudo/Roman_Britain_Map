# Putting the Roman Britain map live

The map is hosted in its own public GitHub repository, **Roman_Britain_Map**, using GitHub Pages. The
Squarespace page **Roman_Britain_Map** (`/roman-map-of-britannia`) shows it in an iframe.

GitHub's website accepts at most 100 files per upload, so the files are split into three ready-made
batches in `_github_upload\`. Each batch already has the right folder structure.

## 1. Create the repository

1. Sign in at https://github.com as winchesterrtt-sudo.
2. Click **+** (top right) → **New repository**.
3. Repository name: `Roman_Britain_Map`. Description (optional): *Zoomable map of Roman Britannia, AD 125*.
4. Choose **Public**. GitHub Pages on a free account only works for public repositories.
5. Leave "Add a README", ".gitignore" and "licence" **unticked** (the README is in the upload).
6. Click **Create repository**.

## 2. Upload the files (three uploads)

1. On the new, empty repository page, click the **uploading an existing file** link.
2. In File Explorer, open `_github_upload\upload_1_of_3`, select **everything inside it** (Ctrl+A:
   `.nojekyll`, `index.html`, `README.md`, `readme.txt` and the `tiles` folder) and drag it onto the
   GitHub page. Use Chrome or Edge so the folders are kept.
3. Wait until all 67 files are listed, type a commit message such as `Upload 1 of 3`, and click
   **Commit changes**.
4. Back on the repository's main page, click **Add file** → **Upload files**.
5. Open `upload_2_of_3`, select the `tiles` folder inside it, drag it onto the page (70 files), and
   commit.
6. Do the same with `upload_3_of_3` (70 files).
7. Check: the repository should show `tiles/map_files/` with folders `0` to `13`, and folder `13`
   should hold 140 files.

## 3. Switch on GitHub Pages

1. In the repository, click **Settings** (top bar) → **Pages** (left menu).
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Set **Branch** to **main**, folder **/ (root)**, and click **Save**.
4. Wait 1-2 minutes, then refresh. The page shows "Your site is live at
   https://winchesterrtt-sudo.github.io/Roman_Britain_Map/".
5. Open that address. The map should load and zoom. Then try
   https://winchesterrtt-sudo.github.io/Roman_Britain_Map/?embed=1 (no title bar, floating
   "About & credits" button).
6. Optional: on the repository's main page, click the cog next to **About**, tick **Use your GitHub
   Pages website**, and save, so the address shows on the repository page.

## 4. Squarespace page settings

1. In Squarespace, go to **Pages** and add a page (or open the existing **Roman_Britain_Map** page).
2. Click the page's cog (**Settings**):
   - **General:** Page title `Roman_Britain_Map` (or `Roman Britain Map` for a tidier menu name).
     Set the **URL slug** to `roman-map-of-britannia`. Squarespace page addresses use hyphens; an
     underscored slug would not match the address the map files expect.
   - **SEO:** paste the SEO title and description from `Roman_Britannia_page_text.md`.
   - **Social Image:** upload `roman-britannia-map-ad-125.jpg`.
   - Save.
3. Edit the page:
   - Add a **Text** block with the heading and introduction from `Roman_Britannia_page_text.md`.
   - Add a **Code** block below it. Paste the `<iframe ...></iframe>` from the "Embed code" section
     of `Roman_Britannia_page_text.md`. Leave "Display Source" off, then click outside the block.
     The editor may not show the map; the live page will.
   - Add a **Text** block below with "What's on the map", "How to use the map" and "Sources".
   - Click **Save**, then **Exit**.
4. Open https://www.winchesterrtt.com/roman-map-of-britannia in a private window and check:
   - the map loads;
   - Ctrl + scroll zooms;
   - plain scrolling scrolls the page;
   - the About & credits button works.

## Updating the map later

1. Rebuild the tiles with `scripts\web_tiles.py` from the new PDF (see `README.md`).
2. In the repository, upload the changed files over the old ones in the same batches; GitHub replaces
   files with the same names.
3. GitHub caches files for up to 10 minutes. If the old map still shows, press Ctrl+Shift+R.

Do not upload `Roman_Britannia_page_text.md`, `GitHub_upload_steps.md`, the preview JPG or
`_github_upload` itself: they are only for you.
