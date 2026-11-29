# Faiza Rahman — Personal Portfolio

A responsive, single-page personal portfolio built with semantic HTML5, modern CSS, and vanilla JavaScript. It is designed to deploy directly to GitHub Pages without a build step or framework.

## Project structure

```text
Faiza-Portfolio/
├── index.html
├── style.css
├── script.js
├── README.md
├── .nojekyll
└── assets/
    ├── profile.jpg
    └── resume.pdf
```

## Run locally

1. Download or clone this repository.
2. Keep `index.html`, `style.css`, `script.js`, and the `assets` folder together.
3. Open `index.html` in a browser.

For a local development server, open the folder in VS Code and use the Live Server extension. No compilation or package installation is required.

## Personalize the portfolio

- Replace `assets/profile.jpg` with another portrait, keeping the same filename.
- Replace `assets/resume.pdf` with your latest CV, keeping the same filename.
- Update project descriptions and repository URLs in `index.html` when your repositories are public.
- Add final conference links to the Research section when publication URLs are available.
- The current contact location is intentionally shown as **Dhaka, Bangladesh** rather than a full home address. Avoid publishing a private residential address or personal phone number on a public portfolio.
- The GitHub profile link currently points to `https://github.com/FaizaRahmanSanjana`.

## Contact form

The contact form currently uses a `mailto:` fallback. When a visitor submits the form, their default email application opens with the subject and message prepared. A static GitHub Pages website cannot receive or store form submissions on its own.

### Option A: Formspree

1. Create a form at [Formspree](https://formspree.io/) and copy its form endpoint.
2. In `index.html`, add the endpoint to the form element, for example: `action="https://formspree.io/f/YOUR_FORM_ID"` and `method="POST"`.
3. In `script.js`, replace the current `contactForm` submit handler with a `fetch()` POST to the Formspree endpoint, sending the form fields as `FormData`.
4. Test the form after deployment. Do not publish private API keys in client-side JavaScript.

### Option B: Web3Forms

1. Create an access key at [Web3Forms](https://web3forms.com/).
2. Add a hidden input inside the form in `index.html`: `<input type="hidden" name="access_key" value="YOUR_ACCESS_KEY">`.
3. Add the fields expected by Web3Forms and replace the mailto submit handler in `script.js` with a `fetch("https://api.web3forms.com/submit", { method: "POST", body: new FormData(contactForm) })` request.
4. Follow the provider's current documentation for spam protection and deployment testing.

## Deploy with GitHub Pages

### Recommended personal website repository

GitHub Pages uses the special repository name `FaizaRahmanSanjana.github.io` for the root personal website.

1. Create a new **public** repository named `FaizaRahmanSanjana.github.io`.
2. Open a terminal in the `Faiza-Portfolio` folder.
3. Run:

```bash
git init
git add .
git commit -m "Create personal portfolio website"
git branch -M main
git remote add origin https://github.com/FaizaRahmanSanjana/FaizaRahmanSanjana.github.io.git
git push -u origin main
```

4. On GitHub, open **Settings → Pages**.
5. Under **Build and deployment**, select **Deploy from a branch**.
6. Select branch **main** and folder **/(root)**, then click **Save**.
7. Wait for the deployment to finish. Your site will be available at:

```text
https://FaizaRahmanSanjana.github.io/
```

### Alternative: repository named `portfolio`

Create a repository named `portfolio`, then use these commands instead of the remote command above:

```bash
git remote add origin https://github.com/FaizaRahmanSanjana/portfolio.git
git push -u origin main
```

Enable Pages using **Settings → Pages → Deploy from a branch → main → /(root)**.

The project site URL will be:

```text
https://FaizaRahmanSanjana.github.io/portfolio/
```

If you already added a different remote, check it with `git remote -v`. To correct it, run:

```bash
git remote set-url origin https://github.com/FaizaRahmanSanjana/portfolio.git
```

## Updating the live site

After changing files, run:

```bash
git add .
git commit -m "Update portfolio"
git push
```

GitHub Pages automatically publishes the updated files after the push.

## Features

- Dark theme by default and a light theme toggle saved in local storage.
- Responsive navigation with a mobile hamburger menu.
- Smooth anchor navigation and active section highlighting.
- Scroll-reveal animations using Intersection Observer.
- Project filtering for All, AI & Data Science, and Web & Software.
- Responsive project, skills, research, experience, and awards layouts.
- Downloadable CV and copy-email button.
- Contact form with a mailto fallback and clear instructions for connecting a form provider.
- Reduced-motion support and keyboard-visible focus styles.

## Notes

- Google Fonts are loaded from Google Fonts; the site uses fallback fonts if they are unavailable.
- The repository links and contact email are ordinary public links.
- `.nojekyll` is included so GitHub Pages serves the static files without Jekyll processing.
