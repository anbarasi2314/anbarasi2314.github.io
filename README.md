# Anbarasi A. Portfolio

A personal portfolio built with plain HTML, CSS and JavaScript (no frameworks, no build step).

## Folder structure

```
anbarasi-portfolio/
├── index.html                  All page content
├── css/style.css               Styles (colours are at the top, in :root)
├── js/script.js                Mobile menu, active link, scroll animation
├── assets/
│   ├── profile-photo.jpg       Your photo
│   ├── jobshield-screenshot.webp
│   ├── signbridge-screenshot.webp
│   ├── certificates/           Certificate images (thumbnail + full size)
│   └── Anbarasi-Resume.pdf     The Download resume button uses this file
└── README.md
```

## Run it in VS Code (Live Server)

1. Extract the ZIP.
2. Open VS Code, choose **File > Open Folder** and select the `anbarasi-portfolio` folder.
3. Open the **Extensions** panel (Ctrl+Shift+X), search for **Live Server** (by Ritwick Dey) and install it.
4. Right-click `index.html` and choose **Open with Live Server**.
5. The site opens at `http://127.0.0.1:5500`. It reloads whenever you save a file.

You can also just double-click `index.html`. Everything works that way too, but Live Server is better for editing.

## Publish it with GitHub Pages (free)

1. Sign in at github.com and click **New repository**.
2. Name it `anbarasi2314.github.io` to get the address `https://anbarasi2314.github.io`. Any other name works too, but then the address becomes `https://anbarasi2314.github.io/<repo-name>/`.
3. Set it to **Public** and click **Create repository**.
4. Upload the files: click **uploading an existing file**, drag in everything **inside** the `anbarasi-portfolio` folder (so `index.html` is at the top level, not inside another folder), then click **Commit changes**.
5. Go to **Settings > Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main** and folder to **/ (root)**, then click **Save**.
6. Wait one to two minutes and refresh. Your live link appears at the top of the Pages screen.

To update the site later, edit your files and upload them again (or use Git: `git add .`, `git commit -m "Update"`, `git push`).

## Things to check and edit

- **Certificates:** they live in `assets/certificates/`. Each has a small `-thumb.webp` and a full-size `.webp`. Clicking a thumbnail opens the full certificate. The NPTEL certificates show your roll number and a QR code, so remove them if you'd rather not publish those.
- **Education dates:** B.Tech is shown as "2026 – Present", exactly as on your resume. If that is a typo (for example, it should be 2024), fix it in `index.html` in the Education section **and** on your resume.
- **Live demo links:** none are shown because none were verified. If JobShield is deployed and working, add a second button next to "View on GitHub" in the JobShield project card in `index.html`.
- **Project screenshots:** these were captured from your repositories. To replace them, save new images in `assets/` with the same file names (or update the `src` in `index.html`).
- **Resume:** to update it, replace `assets/Anbarasi-Resume.pdf` with the new file, keeping the same name. Note that the PDF itself contains your phone number and home address, because it is the resume you uploaded. Anyone who downloads it will see them. Use a version without them if you prefer.
- **Colours:** change `--black`, `--purple` and `--white` at the top of `css/style.css`.
- **Link preview image:** for a preview picture when you share the link on LinkedIn or WhatsApp, add an `og:image` meta tag in `index.html` using the full address of an image on your published site.
