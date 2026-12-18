# Portfolio site: how to put it online (GitHub Pages, free)

## 1. Create the repo
1. Go to github.com → **New repository**.
2. Give it a name that isn't obvious, e.g. `ta-folio-x7`.
   (Don't name it `yourname.github.io`. That becomes your main public site.)
3. Set it to **Public**. On a free account GitHub Pages only works with public repos.
4. Click **Create repository**.

## 2. Upload the files
1. In the new repo click **Add file → Upload files**.
2. Drag in `index.html`, `robots.txt` and the `assets` folder (with your videos and images).
3. Click **Commit changes**.

## 3. Turn on Pages
1. Go to **Settings → Pages**.
2. Under "Build and deployment", set Source to **Deploy from a branch**, Branch to **main**, folder to **/ (root)** → **Save**.
3. After a minute or two your site is live at:
   `https://YOUR_USERNAME.github.io/ta-folio-x7/`

## Adding your content
- Put videos in `assets/` with these exact names: `potion.mp4`, `dissolve.mp4`, `hologram.mp4`, `glow.mp4`, `flag.mp4`, `fire.mp4`, `barrier.mp4`, `water.mp4`, `snow-surfer.mp4`, `tilevania.mp4`.
- Keep videos short and small (under ~10 MB, H.264 MP4, no audio).
  Files over 100 MB can't go on GitHub.
- To add a project, copy one whole `<section class="project wrap">…</section>` block in `index.html`.
- Anything in CAPS (YOUR NAME, YOUR_USERNAME…) is a placeholder to replace.

## About privacy
- The `noindex` tag and `robots.txt` ask Google and other search engines not to list the site.
  Only people you give the link to will find it.
- It's **unlisted, not locked**: anyone who has the URL can open it, and the repo is visible on your GitHub profile.
  You can hide the repo from your profile's pinned list, but not make it fully private on a free account.
