# Revival Project by Val — Website

Static website for **Revival Project by Val**: unofficial fan translations and
preservation / quality-of-life mods. Free **xdelta patches only — no ROMs,
no game images**.

- GitHub username: `revivalprojectbyval`
- Intended repository: `revivalprojectbyval.github.io`
- Intended URL after publishing: <https://revivalprojectbyval.github.io/>

> This package was prepared locally only. Nothing has been uploaded or
> published yet.

## Deploy to GitHub Pages

### Option A — upload through the GitHub website (easiest)

1. Sign in to GitHub as `revivalprojectbyval`.
2. Create a new **public** repository named exactly:

   ```text
   revivalprojectbyval.github.io
   ```

   The name must match the username exactly, otherwise the site will not be
   served from the root URL above.
3. Open the new repository and choose **Add file → Upload files**.
4. Upload the **contents** of this `website-repo/` folder (not the folder
   itself), so the repository root contains at least:

   ```text
   index.html
   README.md
   .nojekyll
   releases/
   ```

   Note: `.nojekyll` is an empty hidden file. If the upload dialog does not
   show it, create it in GitHub with **Add file → Create new file**, name it
   `.nojekyll`, and leave it empty. It tells GitHub Pages to serve the files
   as-is, without Jekyll processing.
5. Commit the upload to the `main` branch.
6. Open **Settings → Pages** in the repository.
7. Under **Build and deployment**, set:
   - Source: **Deploy from a branch**
   - Branch: `main`
   - Folder: `/ (root)`
8. Save, wait a minute or two, then open
   <https://revivalprojectbyval.github.io/>.

### Option B — push with Git

From inside this `website-repo/` folder, after creating the empty public
repository `revivalprojectbyval.github.io` on GitHub:

```bash
git init
git branch -M main
git add index.html README.md .nojekyll releases
git commit -m "Add Revival Project by Val website"
git remote add origin https://github.com/revivalprojectbyval/revivalprojectbyval.github.io.git
git push -u origin main
```

Then confirm **Settings → Pages** uses branch `main` and folder `/ (root)`
as in Option A.

## Updating the site

Replace `index.html` with the new exported page, commit, and push (or upload
the replacement through the GitHub website). GitHub Pages redeploys
automatically after each commit to `main`. If the old page still shows,
wait a few minutes and hard-refresh the browser.

## Patch downloads (Releases)

Do **not** commit ROMs, disc images (BIN/ISO), or other copyrighted game
files to this repository.

Publish each patch as a **GitHub Release** with the xdelta patch zip
attached as a release asset:

1. Open **Releases → Draft a new release**.
2. Use a clear tag, for example `guardians-crusade-v1.0` or
   `tomarunner-en-v1.0`.
3. Write the changelog, requirements (exact game version/region), and
   installation steps in the release notes.
4. Attach only the patch package (xdelta + README), never the game itself.
5. Link that release from the project entry on the website.

The `releases/` folder in this repo is only a placeholder structure — one
folder per project with a README describing what will be released there.
It is not where the patch files themselves are stored; those go in GitHub
Releases (optionally mirrored elsewhere).

## Repository layout

```text
.
├── index.html          # the whole static website (single file)
├── README.md           # this file
├── .nojekyll           # serve files as-is on GitHub Pages
└── releases/
    ├── README.md
    ├── guardians-crusade-qol-tech/README.md
    ├── tomarunner-en/README.md
    ├── reco-love-en/README.md
    ├── dream-c-club-zero-portable-en/README.md
    ├── saekano-blessing-flowers-en/README.md
    ├── danmachi-battle-chronicle-en/README.md
    └── tales-of-the-rays-offline-en/README.md
```

## Custom domain (optional, later)

A custom domain can be added later in **Settings → Pages → Custom domain**,
with DNS pointed at GitHub Pages. It is not required to launch; the free
`revivalprojectbyval.github.io` address works on its own.

## Disclaimer

Unofficial fan work, not affiliated with the original publishers or
developers. Patches are free and require a legally obtained copy of the
original game.
