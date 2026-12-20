# Portfolio

Personal portfolio of **Sam Stephen**: Cloud & Cyber Security student (SOC · SIEM · AWS · Linux · Python) and web developer, based in Madurai, India.

A dark, minimal, single-page site in plain HTML, CSS and JavaScript. No frameworks and no build step.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8080
```

## Deploy with GitHub Pages

Settings → Pages → Source: **Deploy from a branch** → `main` / root. The site will be live at `https://samstephendev.github.io/Portfolio/`.

## Edit

- Content lives in `index.html` (hero, about, skills, projects, contact).
- Colours and spacing are CSS variables at the top of `styles.css`. Change `--accent` to re-theme.
- To add an email or LinkedIn button, uncomment the block in the Contact section.
