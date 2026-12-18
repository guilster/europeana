# Europeana for Paperless Paper

A [Paperless Paper Open Integration](https://docs.paperlesspaper.de/open-integration/overview) that shows a random, freely-licensed image from [Europeana](https://www.europeana.eu) on your e-paper device. A new image is picked every time the device refreshes, according to the refresh schedule set on the device.

## Features

- Random image per refresh from the Europeana Search API (`sort=random`, one request per refresh)
- Only images that may be shared and displayed (`reusability=open`: Public Domain, CC0, CC BY, CC BY-SA) with a displayable preview
- Selectable orientation (landscape / portrait): only images with a matching aspect ratio are picked
- Uses the full-size image when the browser can display it, falling back to Europeana's preview thumbnail
- One or more selectable categories (Maps and Geography, Manuscripts, Industrial Heritage, Art, Natural History, Photography, ...)
- Optional caption overlay (title, creator, provider, license)
- Image fills the 7-inch panel edge to edge (`object-fit: cover`) — no empty bars, no stretching

## Files

- `config.json` — integration manifest (settings form + render page declaration)
- `render.html` — the render page the app screenshots on every refresh

## Setup

1. **Get a Europeana API key** (free): https://europeana.eu/api/get-api-key
2. **Host this folder on GitHub Pages:** push these files to a repository, then in the repo: **Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)`**.
   - Your manifest URL will be `https://<your-username>.github.io/<repo-name>/config.json`.
   - GitHub Pages serves HTTPS with `Access-Control-Allow-Origin: *`, which the manifest requires.
3. **Install the integration in the Paperless Paper app** using that manifest URL.
4. **Configure the integration settings** in the app: paste your Europeana API key, choose orientation, categories, and whether to show the caption.

## Local validation (optional)

```bash
npx paperlesspaper-openintegration check ./config.json
npx paperlesspaper-openintegration dev ./config.json   # local preview, simulates the host
```
