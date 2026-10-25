<h1 align="center">🌍 WorldNewsViewer</h1>

<p align="center">Live world news on a spinning 3D globe — coloured by sentiment, with AI that links the same story across countries.</p>

<p align="center">
  <img src="https://img.shields.io/badge/3D-Globe.gl%20%2B%20Three.js-black" alt="Globe.gl">
  <img src="https://img.shields.io/badge/AI-TensorFlow.js%20USE-ff6f00" alt="TF.js">
  <img src="https://img.shields.io/badge/stack-vanilla%20JS-f7df1e" alt="Vanilla JS">
  <img src="https://img.shields.io/badge/repo-partial%20upload-yellow" alt="Partial">
</p>

<p align="center"><img src="https://github.com/user-attachments/assets/cedf4ca4-37b1-4d04-8081-2ac162d28a66" width="760" alt="Globe view"></p>

> **Partial upload.** This repo has `index.html` and the stylesheet. The `js/` folder (globe, news, AI,
> store) isn't committed, so the page loads without its logic.
> [Details →](#status--known-issues)

## Features

| | |
|---|---|
| 🌐 **3D globe** | Country markers, pulses, orbit effects; click a country for its news |
| 📰 **Live news** | Multi-country headlines (TheNewsAPI) with region and category filters plus a breaking ticker |
| 🙂 **Sentiment map** | Each country coloured positive, neutral or negative from its headlines |
| 🧠 **Event detection** | Universal Sentence Encoder in the browser groups related stories across borders |

<table>
  <tr>
    <td width="70%"><img src="https://github.com/user-attachments/assets/35e6955f-0ff7-469f-927c-eb70caa909cb" alt="News feed"><br><sub>Live news feed</sub></td>
    <td width="30%"><img src="https://github.com/user-attachments/assets/d49e7120-9247-4bcb-a22f-207597923abc" alt="Overlay"><br><sub>Country overlay</sub></td>
  </tr>
</table>

## How it works

```mermaid
flowchart LR
    A["TheNewsAPI"] --> N["news.js<br/>fetch + filter"]
    N --> S["Sentiment"]
    N --> U["USE embeddings<br/>similar stories"]
    S --> G["globe.js<br/>Globe.gl + Three.js"]
    U --> G
```

## Run it

Runs entirely in the browser, with no backend.

1. Add `js/` (`config.js`, `store.js`, `news.js`, `globe.js`, `ai.js`, `app.js`) and move `style.css` to `css/style.css`, which is the path `index.html` expects.
2. Put your TheNewsAPI key in `js/config.js`.
3. Serve the folder: `python -m http.server 8000`, then open <http://localhost:8000>.

## Status & known issues

| Issue | Effect |
|---|---|
| `js/` folder not committed | No globe, news or AI. Only the static layout renders |
| `style.css` is at the root, but the page links `css/style.css` | Page loads unstyled |
| API key lives in client-side `config.js` | Anyone can read it in the browser; use a small proxy for public hosting |
| USE model (~25 MB) loads on start | Slow first load on mobile |
| Headline-level sentiment | Coarse; sarcasm and mixed stories get misread |

## Roadmap

- [ ] Commit `js/`, fix the CSS path, add `config.example.js`
- [ ] Serverless proxy to hide the API key
- [ ] Timeline scrubber to replay how a story spreads
