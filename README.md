# PSB 2027 workshop

From Infrastructure to Impact: Developing Actionable Solutions and Community Pilots in Biomedical Cyberinfrastructure.

An in-person, half-day workshop at the Pacific Symposium on Biocomputing, January 3–7, 2027, Big Island, Hawaii. These are the conference dates; a workshop-specific date and time have not been added.

## Site

Repository: https://github.com/weber-nick/nih-psb-2027

Intended website: https://weber-nick.github.io/nih-psb-2027/

This is a static HTML and CSS site. No Ruby, Jekyll, package install, or JavaScript is required.

## Edit and preview

- Edit `index.html` for workshop content, speakers, and organizers.
- Edit `assets/site.css` for styling and responsive layout.
- The banner and four speaker photographs from the supplied Word document are in `assets/images/`.
- The other inherited images are retained from the 2026 project and are not displayed on the 2027 page.

Preview from this directory:

```sh
python3 -m http.server 8000
```

Open http://localhost:8000/ or open `index.html` directly in a browser.

## Publish

Create a public repository named `nih-psb-2027` under `weber-nick`, without initializing additional files. Push this repository's `main` branch. In repository Settings → Pages, set Source to **GitHub Actions**. The workflow deploys on pushes to `main` and can also be run manually from Actions.

The deployment uploads only `index.html`, `.nojekyll`, and `assets/`.

## Content sources

The 2027 webpage copy provides the overview, themes, format, four invited speakers, and six organizers. The workshop introduction PDF provides planned outcomes and breakout reporting fields. The supplied banner provides the conference dates and location. Where the PDF's older title and author list differ, the webpage copy and banner take precedence. No workshop-specific time or talk titles have been inferred from the 2026 program.
