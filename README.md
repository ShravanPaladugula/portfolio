# Portfolio — Shravan Paladugula

Live at https://shravanpaladugula.vercel.app

A single static page: a 3D circuit board (three.js) rises out of black liquid, the name types itself out, and scrolling flies the camera from chip to chip, one full screen per project. A "Professional" switch in the top-right corner (or `/#resume`) shows a plain résumé-style version of the same content.

No build step and no dependencies to install. Vercel serves the `site/` folder as is, plus one serverless function for the chat (see `vercel.json`).

## Layout

| Path | What it is |
| --- | --- |
| `site/index.html` | The whole site: markup, styles and scripts |
| `site/images/` | One photo per project, sized for how the page shows them |
| `site/resume.pdf` | Résumé, served at `/resume.pdf` |
| `resume/` | Résumé source (`resume.html`) and the script that turns it into `site/resume.pdf` |
| `photos/` | Full-size project photos from the previous site (not served) |
| `api/chat.js` | Chat endpoint (`POST /api/chat`): answers questions about Shravan through Vercel AI Gateway |
| `api/profile.md` | Everything the chat knows. Update it when you change the site's content |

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

## Chat

The "ask about me" button in the bottom-right corner opens a chat. On Vercel it calls `/api/chat`, which sends the question plus `api/profile.md` to Claude Haiku through Vercel AI Gateway, authenticated with the project's OIDC token (no API key to manage). If that call fails, for example when the gateway's free monthly credit runs out, the page answers from its own data instead, so the chat never breaks. Previews outside Vercel use those built-in answers too.

- Change the model with a `CHAT_MODEL` environment variable on the Vercel project.
- Usage and spend are under AI Gateway in the Vercel dashboard; set a budget there to cap spend.
- The chat only knows what is in `api/profile.md`, so keep it in step with the arrays in `site/index.html`.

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
