# SNIPER BOT — Render + Bookmarklet

A mobile-friendly floating dashboard inspired by the supplied screenshots/video. It can be loaded on a trading page with a bookmarklet, dragged by its header, minimized to a floating logo, and closed.

## Important behavior / limitations
- **1m Standard**: manually runs a short scanner animation and displays a clearly labelled demo UP/DOWN result.
- **5s Auto Mode**: Start Auto repeats demo signal cycles; Stop Auto pauses them.
- This starter does **not** connect to a live market feed, does **not** predict real prices, and does **not** click Buy/Sell or place trades. Random demo results are not trading advice and may be wrong.
- The server validates the access key. Never put the key in client-side JavaScript or commit it to GitHub.

## Deploy to Render
1. Push this folder to a GitHub repository.
2. In Render, create **New + → Web Service** and connect the repository.
3. Runtime: Node. Build command: `npm install`. Start command: `npm start`.
4. In Render → Environment, add `ACCESS_KEY` with your chosen key. For this deployment, set it to the key you supplied in ChatGPT. Do not add it to a source file or commit it.
5. Deploy. Test `https://YOUR-RENDER-DOMAIN/health` — it should return `{"ok":true,...}`.

## Create the bookmark
1. Open `bookmarklet.txt`.
2. Replace `https://YOUR-RENDER-DOMAIN` with your actual Render domain in the bookmarklet.
3. Create a browser bookmark; edit its name to `SNIPER BOT`; paste the complete `javascript:(()=>{...})();` line into the bookmark URL/location.
4. Open the trading page and tap the bookmark. The floating SNIPER BOT panel should appear.
5. The browser may block bookmarklets on some sites or mobile browsers. If blocked, use the hosted page as a standalone demo or a browser that supports bookmarklets.

## Customize
- Logo: replace `public/sniper-logo.png`.
- Colors/layout: `public/style.css`.
- Dashboard and interactions: `public/widget.js`.
- Server-side access verification: `server.js`.

## Access key setup
Set `ACCESS_KEY` in Render environment variables. The key is intentionally not hard-coded in the repository so it is not exposed to anyone who can read the source.
