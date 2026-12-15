# Portfolio — Shravan Paladugula

Live at https://shravanpaladugula.vercel.app

A single static page: a 3D circuit board (three.js) rises out of black liquid, the name types itself out, and scrolling flies the camera from chip to chip, one full screen per project. A "Professional" switch in the top-right corner (or `/#resume`) shows a plain résumé-style version of the same content.

No build step and no dependencies to install. Vercel serves the `site/` folder as is (see `vercel.json`).

## Layout

| Path | What it is |
| --- | --- |
| `site/index.html` | The whole site: markup, styles and scripts |
| `site/images/` | One photo per project, sized for how the page shows them |
| `site/resume.pdf` | Résumé, served at `/resume.pdf` |
| `resume/` | Résumé source (`resume.html`) and the script that turns it into `site/resume.pdf` |
| `photos/` | Full-size project photos from the previous site (not served) |

## Editing content

All the text is data near the middle of `site/index.html`:

| Array | Holds |
| --- | --- |
| `P` | Projects: name, one-liner, year, award, description, tools |
| `BOARD` | Project order on the board (chip U1 is the first entry) |
| `GH` | GitHub repo for each project, where there is one |
| `X` | Experience |
| `A` | Awards |
| `S` | Skills |
| `IMG` | Photo for each project |
| `LEAD` | Leadership entries on the Professional view |

The board holds 12 project chips. Adding a 13th means making room on the board in the three.js section at the bottom of the file.

## Preview locally

```bash
cd site
python3 -m http.server 8000   # http://localhost:8000
```

## Rebuild the résumé PDF

```bash
npm install --no-save playwright-core
node resume/build.mjs          # writes site/resume.pdf
```
