# Alireza Alvandi Academic Website

Static personal academic website for GitHub Pages. It uses plain HTML and CSS with no build step, no package manager, and no configuration.

You can also preview it locally by opening `index.html` in a browser.

## File Tree

```text
academic-website/
├── README.md
├── index.html
├── styles.css
└── assets/
    ├── README.md
    └── cv.pdf
```

## Editing Content

- Edit your name, bio, contact links, CV summary, publications, and projects in `index.html`.
- The publication block is clearly marked:
  `<!-- EDIT PUBLICATIONS START -->` through `<!-- EDIT PUBLICATIONS END -->`.
- The project block is clearly marked:
  `<!-- EDIT PROJECTS START -->` through `<!-- EDIT PROJECTS END -->`.
- To add another publication or project, copy one existing `<article class="entry ...">` block and change the text.

## Updating The CV

The site links to:

```text
assets/cv.pdf
```

Replace this file with a newer resume/CV whenever needed, keeping the same filename.

## Changing The Look

Open `styles.css`.

- Change `--accent` and `--accent-dark` near the top to swap the accent color.
- Change `--font-body` if you want a different serif font.
- Change `--font-ui` if you want a different navigation/UI font.

## Deploying To GitHub Pages

1. Create a public GitHub repository, for example `al1reeza.github.io`.
2. Upload the contents of this `academic-website/` folder to the repository root.
3. Commit and push.
4. In GitHub, open the repository settings.
5. Go to **Pages**.
6. Set the source to **Deploy from a branch**.
7. Choose branch `main` and folder `/root`.
8. Save.

For a user site named `al1reeza.github.io`, the site will appear at:

```text
https://al1reeza.github.io
```

For a project repository, it will appear at:

```text
https://al1reeza.github.io/repository-name/
```
