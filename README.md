# Local OCR

A one-page web app that extracts text from images using a vision model running in your own
[LM Studio](https://lmstudio.ai). Images are sent only to your LM Studio server, never to the internet.

## Features
- Drag and drop, click to choose, or paste a screenshot (Ctrl+V); several images at once
- Output modes: plain text, keep layout/tables (Markdown), key fields as JSON, translate to English, or a custom instruction
- Copy or download each result, or all results as one .txt file
- Remembers your settings in the browser

## Setup
1. In LM Studio: **Settings → Local Model API** → server **on**, **CORS on**.
2. Download a vision model, e.g. `qwen2.5-vl-7b-instruct`.
3. On the PC running LM Studio, use `http://localhost:1234/v1`, then **Test connection**.
4. From a phone or other device, run `tailscale serve --bg 1234` on the PC and use the https
   address it prints plus `/v1`. Plain `http://192.168…` addresses are blocked by browsers on the
   https (GitHub Pages) version. Do not expose LM Studio directly to the internet.

## Host on GitHub Pages
Put `index.html` in a repository → **Settings → Pages** → deploy from the `main` branch.
The page works on any device that can reach a PC running LM Studio.
