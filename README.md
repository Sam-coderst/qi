# BOUNDARY · preview 0.1.0

## Online rooms · 0.2.0

The home screen now offers **Create online room** and **Join room**. The host configures 2–4 players and starts a room. Share the six-character code or the Copy invite link; each guest joins on the same public site. The match waits until every seat is filled. Only the current player may submit an action; the server runs the shared rules engine and rejects invalid actions or stale revisions. Refreshing the same tab resumes its seat using browser session storage; closing its browser session can lose the seat. Rooms expire after a day without requests. Room state is held in server memory, so redeploying or restarting the service ends existing rooms. This is a testing release and has no accounts or matchmaking.

### GitHub and a Node host

GitHub stores the repository. **GitHub Pages alone cannot run this game's room server.** To put both the page and the server on one public address, connect the GitHub repository to a Node Web Service such as Render. Upload the contents of this folder as the repository root, choose Node, set Build Command to `npm install`, Start Command to `npm start`, and use the public service URL for all players. Node 20+ is required. No secrets or database are needed for this preview. Existing rooms do not survive service sleep/restart; for lasting rooms, add durable storage before a public launch.

If the repository contains this folder inside a larger project, set the Web Service Root Directory to `BOUNDARY`.

Run `npm test` to check rules and the online room API. Local play still runs with `npm start`, then `http://localhost:8099/`; players on other networks cannot join through localhost.

An original 9 × 9 spatial strategy board game. Local 2–4 player play, 1–3 computer opponents, four one-use skills, territory scoring, automatic local save, JSON import/export, replay and English/简体中文 UI.

## Run

Requires Node.js. Open a terminal in this folder and run `node server.cjs`, then open `http://localhost:8099/` in a browser. No packages or accounts are needed. If port 8099 is occupied, set `PORT` to a free port first (`$env:PORT=8100` in PowerShell).

Run `node --test tests/rules.test.cjs` for the 22 rule tests.

## Preview status

This is a review build. Automated rule tests pass. Browser interaction and appearance have **not** been fully verified in the authoring environment because its loopback connection timed out. Please report any issue with the screen, action, expected behavior and observed behavior. No ZIP is needed to run after extraction.

## 0.1.1 changes

Select a highlighted destination to move; the game immediately asks you to build a wall. Select “Stay & build” for zero movement. Corners are selected using a small board diagram. The random seed was an internal repeatability value, **not** a room code, and is now generated automatically. This build supports play on one device and does not yet offer internet rooms. Online rooms would require a reachable shared server and synchronized turn validation.

## Files

`js/engine.js` is the pure rules engine; `js/ai.js` is the AI policy used by `js/ai-worker.js`; `js/app.js` manages state, saves, input and replay; `js/renderer.js` draws the SVG board; `js/i18n.js` holds translations. `css/main.css` contains responsive styling.
