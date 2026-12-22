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

The "ask about me" button in the bottom-right corner opens a chat. On Vercel it calls `/api/chat`, which sends the question plus `api/profile.md` to an AI model. If no model answers, the page replies from its own data instead, so the chat never breaks.

`api/chat.js` tries these in order and uses the first one whose key is set (Vercel project, Settings, Environment Variables, then redeploy):

| Variable | Provider | Cost |
| --- | --- | --- |
| `GROQ_API_KEY` | Groq, key from https://console.groq.com/keys | Free tier, no card; requests stop at the limit |
| `GEMINI_API_KEY` | Google Gemini, key from https://aistudio.google.com/apikey | Free tier, no card |
| `OPENROUTER_API_KEY` | OpenRouter free models, key from https://openrouter.ai/keys | Free, about 50 requests a day |
| (none) | Vercel AI Gateway via the project's OIDC token | Needs a card on the Vercel account |

Each provider's model is picked from its live model list, so a retired model doesn't break the chat. To pin one, set `GROQ_MODEL`, `GEMINI_MODEL`, `OPENROUTER_MODEL` or `GATEWAY_MODEL`. One visitor can ask about 25 questions per 10 minutes.

The chat only knows what is in `api/profile.md`, so keep it in step with the arrays in `site/index.html`.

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
