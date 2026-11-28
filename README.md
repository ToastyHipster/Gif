# DEV'd (installable web app)

Everything here is static: no build step, no server code.

## Put it online with GitHub Pages (no Claude connector)
1. Create a public repository at https://github.com/new (for example `devd`).
2. In the empty repository, click "uploading an existing file". From a computer, drag in ALL files from this folder, including the `icons` folder. Click "Commit changes".
3. Open Settings > Pages. Under "Build and deployment", choose "Deploy from a branch", branch `main`, folder `/ (root)`, then Save.
4. After a minute or two, the site is at https://<your-username>.github.io/devd/

## Or: Netlify Drop
Drag this folder (or the zip) onto https://app.netlify.com/drop, then claim the site with a free account so it stays online.

## On your Pixel
Open the site in Chrome, allow the camera when asked, then use the menu: "Add to Home screen" / "Install app".

## Updating
Replace the files with a newer version (upload again). The app checks for a new version each time it opens online.
