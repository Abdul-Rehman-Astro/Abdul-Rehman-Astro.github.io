# Abdul Rehman — personal website

Live at **https://abdul-rehman-astro.github.io** (GitHub Pages, served from `main`).

Plain HTML/CSS/JS, no build step. Edit and push; the site updates in about a minute.

| What to change | Where |
|---|---|
| Text, experience, projects, papers | `index.html` (each section is marked with a `=====` comment) |
| Colours and fonts | top of `assets/style.css` (`:root`) |
| Photo | add `assets/profile.jpg` and change the `<img>` in the hero |
| CV | add `cv.pdf` and uncomment the CV button in the hero |
| Email | uncomment the Email button in the Contact section |

To add a project, copy one `<article class="card project" ...>` block. `data-cat` sets its filter: `health`, `defence`, `earth`, `vision` or `apps`.
