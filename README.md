# Borderless Profile Portfolio

A responsive, borderless portfolio page based on the supplied GitHub profile content. The project, research-interest, and achievements sections use CSS Grid to create table-like columns without hard table lines.

## Preview locally

Open `index.html` in a browser. No build tools or dependencies are required. An internet connection is needed for the remote project images, shields, GitHub statistics, and Google Fonts.

## Publish with GitHub Pages

1. Create a GitHub repository named `omarasim6.github.io` (or use the exact repository name for your GitHub Pages site).
2. Upload `index.html`, `styles.css`, and the `assets` folder to the repository's root.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then save.
6. After GitHub Pages finishes deploying, open `https://omarasim6.github.io/`.

If you use a normal project repository instead of `omarasim6.github.io`, the site URL will be `https://omarasim6.github.io/REPOSITORY-NAME/`.

## Important GitHub README limitation

GitHub profile README files are rendered with GitHub-controlled styles. They do not allow custom CSS to reliably remove table borders. This project is a separate GitHub Pages website, where the CSS is under your control and the borderless grid layout works as intended.

## Files

- `index.html` — all portfolio content and page structure.
- `styles.css` — responsive layout, colors, spacing, and borderless table-like grids.
- `assets/profile-banner-location-pin.png` — banner image used at the top of the page.
