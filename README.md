# Flip Shapes

A black-and-white puzzle game. Drag and rotate shapes to rebuild the target picture; wherever shapes overlap, black and white flip. Only how the shapes sit against each other counts, not where they are on the board.

- 230 levels in 23 packs of 10, from first steps to themed packs (Kitchen, Garden, Ocean, Space, Sports, City, Music, Winter and more)
- Timed pack runs with best times, and 1–3 stars per level
- **Versus**: head-to-head matches over the internet, with matchmaking or a private code (Firebase Realtime Database)
- Works on phones (drag, two-finger twist) and computers (drag, scroll to rotate, right-click to lock)
- No build step, no server, no dependencies: everything is in `index.html`

Made by [Kenedy Statner](https://kenedystatner.com).

## Solving rule

A level is solved when the picture matches the target exactly, down to its smallest piece. Position on the board does not matter, only how the pieces sit against each other. The match bar reads 100% only for an exact match.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole game |
| `favicon.svg`, `icon-512.png` | Browser tab and home-screen icons |
| `manifest.webmanifest` | Lets phones add it to the home screen like an app |
| `og.png` | Preview image shown when the link is shared |
| `database.rules.json` | Security rules for versus mode, paste into Firebase |

Progress (stars, best times, settings) is saved in each player's own browser.

## Publish on GitHub Pages

1. Create a new public repository on GitHub, e.g. `flip-shapes`.
2. Upload these files to it (or `git push` them).
3. In the repository: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, folder `/ (root)`.
4. After a minute the game is live at `https://<your-username>.github.io/flip-shapes/`.

## Add it to kenedystatner.com (Firebase Hosting)

1. Copy this folder into the site's public folder as `flip` (so `public/flip/index.html` exists).
2. Run `firebase deploy` from the site folder.
3. The game is live at `https://kenedystatner.com/flip/`.

## After it has a real address

Link-preview sites need full URLs. Replace `og.png` in the `og:image` line of `index.html` with the full address, e.g. `https://kenedystatner.com/flip/og.png`.

## Versus mode

**Find a match** pairs you with the next person who is also looking (one waiting seat; a seat goes stale after 20 seconds without a heartbeat, and searching gives up after 2 minutes). For a private game, one player taps **Versus → Create a private match** and shares the 4-letter code; the other joins with it. Both press **Ready**, a 3-2-1 countdown starts on both screens and the same level appears for both, with no match bar. The first player to press **Submit** gives the other 5 seconds; then their board submits itself. Results show both boards next to the target with an accuracy score. Higher accuracy wins; within 1%, whoever submitted first wins.

It runs on the Firebase project `kenedystatner` (Realtime Database + Anonymous sign-in). Setup checklist:

1. Realtime Database created (Databases & Storage → Realtime Database).
2. Anonymous sign-in enabled (Security → Authentication → Sign-in method).
3. The site's domain listed under Security → Authentication → Settings → Authorized domains (e.g. `your-username.github.io`, `kenedystatner.com`).
4. **Rules:** Realtime Database → Rules tab → replace everything with the contents of `database.rules.json` → Publish.

Versus mode needs the published site; it can't connect from inside the claude.ai preview. To test it on one computer without Firebase, open the page with `?local` at the end of the address in two tabs of the same browser.

### Rounds and health

Each player starts a match on **100**. Every round the less accurate player loses health: the accuracy gap in points (at least 5) times the round multiplier (1×, 1.5×, 2×, 2.5× …). Within 1 point is a tie and the later submitter takes the minimum. Rounds continue automatically until someone reaches 0. The host's screen does the scoring and writes it to the room, so both players always see the same numbers.

### Who is online

Each player on the Versus screens writes a small presence record (`online/<player id>`), removed automatically when they leave. The menu and the search screen show how many players are online, looking for a match, and in a match.

### Ranking

Matchmaking games are ranked; private code matches are not. Everyone starts at 1000 (Elo, K = 32). Tiers: Bronze, Silver (950+), Gold (1100+), Platinum (1250+), Diamond (1400+). The Versus menu shows your rank and a top-25 leaderboard. There is no server checking results, so a determined cheater could fake a rating; proper protection would need Firebase Cloud Functions (paid Blaze plan).

### Testing versus without Firebase

`python3 server.py <folder> 8765` (kept outside the repo) serves the game with a stand-in database; open `http://localhost:8765/index.html?local` in two tabs.
