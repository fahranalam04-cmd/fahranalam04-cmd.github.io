# fahranalam04-cmd.github.io

Personal portfolio: one static page, no build step, served by GitHub Pages from `main`.

The page is styled as a match loading screen, "Team Fahran": me plus my four projects as a five-stack. Each project gets a role named for what it does: Pendulum rewinds, Heartwood survives, the VALORANT predictor predicts, QueryPilot refuses.

- `index.html`: a one-screen hub. Clicking a banner (or pressing 2–5) opens that project's full-screen view, which has its own URL (`#pendulum`, `#heartwood`, `#valorant`, `#querypilot`) and supports Esc, the arrow keys and the browser's back button. Every number is copied from that project's README or `reports/` files.
- `main.js`: the hub intro, the transitions and one canvas illustration per project. The illustrations are labelled as such: scripted, with invented players, or replayed from a saved report (QueryPilot's red-team case comes from `reports/redteam.json`).
- `styles.css`: layout and motion. Under `prefers-reduced-motion` the illustrations show still frames, and without JavaScript the hub links jump to plain sections with all the content.
- `assets/`: live-demo screenshots used as hover previews and no-JS fallbacks, the VALORANT illustration, the favicon and the social preview image (`og.png`).

No analytics or tracking. Not affiliated with or endorsed by Riot Games.

Preview locally by opening `index.html` in a browser. The previous design is tagged `v5-live`.
