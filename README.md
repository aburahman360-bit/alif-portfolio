# Muhammad Alif Izzuddin — Portfolio

A static portfolio site built from my CV. No build step, no dependencies, no
web fonts and no JavaScript beyond one line that sets the footer year. Open
`index.html` in a browser.

```
index.html                      content, metadata and JSON-LD
styles.css                      all styling, including dark mode and print
favicon.svg                     icon
site.webmanifest                installable-app metadata
Muhammad-Alif-Izzuddin-CV.pdf   linked from "Download CV"
```

## Design

The page is set like a printed résumé. Section labels sit in a narrow left
column and the content runs beside them; below 720px the labels move above
their section. Rules between sections do the work that cards and shadows did
before.

Type is one serif stack (Iowan Old Style, Charter, Sitka Text, Cambria,
Georgia), so each platform uses a good serif it already has. Dates, labels and
tags use the system sans at a smaller size. The only colour is the rust link
accent, `#9a3412` in light mode and `#f0a178` in dark.

Dark mode follows the operating system through `prefers-color-scheme`; there is
no toggle. `prefers-contrast: more` darkens the secondary text and rules. The
print stylesheet drops the navigation, turns links black and prints LinkedIn's
URL next to it.

## Editing

All content is in `index.html`. To add a job or project, copy an
`<article class="entry">` block. Projects use `entry entry--tight`. List the
newest first.

To change the palette, edit the custom properties at the top of `styles.css`:
the first `:root` block is light mode, the one inside
`@media (prefers-color-scheme: dark)` is dark.

## Deploying to GitHub Pages

1. Create a new **public** repository on GitHub.
   - Name it `<your-username>.github.io` to serve at `https://<your-username>.github.io`
   - Or any name (e.g. `portfolio`) to serve at `https://<your-username>.github.io/portfolio/`

2. From this folder, push the files:

   ```bash
   git init -b main
   git add .
   git commit -m "Add portfolio site"
   git remote add origin https://github.com/<your-username>/<repo>.git
   git push -u origin main
   ```

3. On GitHub: **Settings → Pages → Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: **main**, folder: **/ (root)** → **Save**

4. Wait about a minute, then reload the Pages settings page for the live URL.

To update later: edit the files, then `git add . && git commit -m "Update" && git push`.

## Custom domain (optional)

Add a file named `CNAME` in this folder containing just your domain
(e.g. `alifizzuddin.com`), push it, then point a `CNAME` DNS record at
`<your-username>.github.io`.
