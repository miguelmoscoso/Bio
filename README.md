# Miguel Moscoso — Personal Portfolio

A clean, responsive personal portfolio site built with plain HTML, CSS, and JavaScript. No frameworks or build tools — it runs by simply opening `index.html`.

## Project Structure

```
├── index.html                      # All page content and sections
├── style.css                       # All styling (colors, layout, animations)
├── script.js                       # Mobile nav, scroll animations, active links
├── resume/
│   └── Miguel-Moscoso-Resume.pdf   # Linked by the "Download Resume" button
├── images/
│   ├── Moscoso_Miguel.jpg          # Hero photo
│   └── moscoso-express-logo.svg    # Company logo (recreated as SVG — replace with original file anytime)
└── README.md
```

## How to Deploy to GitHub Pages

1. Create a new repository on GitHub (e.g., `my-portfolio`, or `USERNAME.github.io` for a root-level site).
2. Upload every file and folder in this project to the repository root (drag-and-drop works on github.com: **Add file → Upload files**).
3. In the repository, go to **Settings → Pages**.
4. Under **Build and deployment**, set Source to **Deploy from a branch**, pick the `main` branch and `/ (root)` folder, then save.
5. Wait a minute or two. Your site will be live at `https://USERNAME.github.io/REPO-NAME/` (or `https://USERNAME.github.io/` if you named the repo `USERNAME.github.io`).

All paths in the site are relative, so it works in a subdirectory or at the root without changes.

## How to Replace Images

- **Hero photo**: replace `images/Moscoso_Miguel.jpg` with a new file of the same name, or update the `src` on the `.hero-photo` img in `index.html`.
- **Company logo**: replace `images/moscoso-express-logo.svg` with your original logo file (update the `src` in the About section if the filename changes).

## How to Update Resume Information

- **Resume PDF**: Replace `resume/Miguel-Moscoso-Resume.pdf` with a new file using the same name (or update the `href` on the "Download Resume" button in the Connect section of `index.html`).
- **Experience**: Each job is an `<article class="exp-card">` block in `index.html`. Copy one to add a position.
- **Skills**: Each category is a `<div class="skill-card">` block; individual skills are `<span>` tags inside `.tags`.
- **Education / Connect links**: Edit the matching sections directly in `index.html`.

## Customizing the Look

All colors, spacing, and shadows live in the `:root` variables at the top of `style.css`. Change `--accent` to re-theme the whole site in one line.
