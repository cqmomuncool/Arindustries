# AR Industries customer app

Static web app (PWA). No build step.

## Put it on GitHub Pages
1. Create a new GitHub repo and upload everything in this folder (keep the `icons` folder).
2. Repo Settings > Pages > Source: "Deploy from a branch", Branch: `main`, folder `/ (root)`. Save.
3. After a minute your app is live at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

## Install on iPhone
Open the link in **Safari** > Share button > **Add to Home Screen**.
It opens full screen like an app.

## Change things
- Colors: the `:root{...}` block at the top of the `<style>` in `index.html`.
- Hero background: save the dark warehouse photo from ardoors.net as `hero-bg.jpg` in the same folder as `index.html` and it is used automatically. Until then a dark gradient is shown.
- Phone numbers and address: search `index.html` for `909` and `Pullman`.
- Services text: the `SERVICES` list near the bottom of `index.html`.
- After editing, bump `CACHE="ar-app-v1"` in `sw.js` to `v2` so phones pick up the update.
