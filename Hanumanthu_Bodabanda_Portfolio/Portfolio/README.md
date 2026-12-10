# Hanumanthu Bodabanda — Personal Portfolio

A responsive, single-page developer portfolio built with **HTML5, CSS3 and Bootstrap 5**. There is no JavaScript in this project, including no Bootstrap JavaScript bundle.

## Project structure

```text
Portfolio/
├── index.html
├── css/
│   └── style.css
├── assets/
│   ├── images/
│   │   ├── profile-placeholder.svg
│   │   ├── campusfix-placeholder.svg
│   │   ├── vaccisure-placeholder.svg
│   │   └── certificates/
│   └── resume/
│       └── resume.pdf
└── README.md
```

## Before publishing — personalize these items

1. Replace `assets/images/profile-placeholder.svg` with your own profile photo. Update its filename in `index.html` if needed.
2. Replace the CampusFix and VacciSure placeholder SVGs with actual screenshots. Update the corresponding image paths in `index.html`.
3. Replace `assets/resume/resume.pdf` with your latest resume PDF.
4. In `index.html`, replace:
   - `your.email@example.com`
   - `https://github.com/your-username`
   - `https://github.com/your-username/campusfix`
   - `https://www.linkedin.com/in/your-linkedin`
5. Fill in the bracketed Intermediate and SSC education details.
6. Keep the Codegnan “top 2 trainees” achievement only if it is accurate for your batch.

## Run locally

- Extract the ZIP.
- Open the `Portfolio` folder in VS Code.
- Open `index.html` in a browser. You can also use the VS Code Live Server extension; it is optional.
- Internet access is needed to load the Bootstrap CSS and Google Fonts CDNs. The page layout and custom styling are local.

## Contact form limitation

The contact form is frontend-only and uses native HTML validation. It does **not** send messages. To receive submissions, connect it to a backend or an external form service and update the form's `action` and `method`.

## Publish with GitHub Pages

1. Create a public GitHub repository, for example `my-portfolio`.
2. Upload the contents of this `Portfolio` folder to the repository root (so `index.html` is at the root).
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. Wait for GitHub Pages to publish. Your site URL will appear in the Pages settings.

## Technology and accessibility notes

- Bootstrap 5 CSS is loaded from jsDelivr; no Bootstrap JS is included.
- The mobile navigation uses a CSS checkbox toggle.
- Smooth scrolling, hover transitions and the hero entrance animation are CSS-only.
- Keyboard focus styles and `prefers-reduced-motion` support are included.
