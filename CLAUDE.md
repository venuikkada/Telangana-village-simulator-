# Indian Village Simulator: notes for Claude Code

Claude Code reads this file at the start of every session. The full story of how the game was built, chat by chat, is in [docs/HISTORY.md](docs/HISTORY.md).

## About the owner

- **Venu Brushwood** (GitHub `venuikkada`). The game shows "Developed by Venu Brushwood" on the loading and title screens; keep it.
- In every reply, also give a short, practical tip on how to sell and market the game.
- Venu has limited credits: work efficiently, test only what changed, and skip long exploratory runs.
- Do not open the live website in a browser tool unless Venu asks.
- Commit as `git -c user.name="venuikkada" -c user.email="venuikkada@gmail.com" commit`.

## Links

- Live game: https://peru-dove-641366.hostingersite.com (Hostinger deploys automatically from `main`, about a minute after a push)
- GitHub: https://github.com/venuikkada/Telangana-village-simulator- (branch `main`)
- claude.ai copy (private): https://claude.ai/artifact/Vg1WxNsyeHmWuq5S7EZ2KB, with the `db` and `user` capabilities for cloud saves. Publish `dist/artifact.html` as `index.html` plus `i18n/{hi,bn,mr,ta,kn}.json`, always with that url so the link stays the same.

## What the game is

A free 3D open-world farming game set in Ramapuram, a Telangana village, for phones and PCs. It uses three.js 0.170 and plain JavaScript, with no framework and no bundler. Languages: English, Hindi, Bengali, Marathi, Telugu, Tamil and Kannada. Highlights: farming (7 crops and a mango orchard), seasons and weather, market prices, machines, workers, missions one after another, today's tasks, compulsory rest, 7 mini-games, free vehicles including a helicopter, a live generated village band for music, email accounts with online saves, and PUBG-style touch controls with a layout editor.

## Commands

```bash
npm install            # three, eslint, playwright, fonts
npm run build          # node tools/build.mjs: joins src/page.html + src/js/*.js (name order) into index.html, dist/game.mjs, dist/artifact.html, i18n/_source.json
npm run check          # build + syntax check + lint (no-undef, no-dupe-keys)
npm run i18n           # lists missing translations per language
node tools/t23_chain.cjs   # missions and music test (24 checks)
node tools/t22_tasks.cjs   # tasks, rest and mini-games
node tools/t3_mobile.cjs   # phone layout
```

Always run `npm run build` before committing: `index.html` is the built file that Hostinger serves, so a source change without a build does not go live.

## Code map (`src/js`, joined in name order)

| File | What it holds |
|---|---|
| `00_core.js` | `G` (game object), `isIOS`, `isMobile`, `Store` (safe localStorage), `h()` DOM helper, `L()`/`LN()` text helpers |
| `01_data.js` | Crops, prices, people, places |
| `02_render.js` | Renderer, graphics presets (LOW…CINEMATIC), the phone sharpness and shadow setup, materials, shader patches |
| `03_sky.js` | Sky, sun, fog, time of day |
| `04_terrain.js`, `05_builder.js`, `08_fields.js` | World, buildings, sign atlas, fields |
| `09_characters.js` | People: rounded bodies, faces, poses (instanced parts in `HPART_DEFS`) |
| `10_npc.js` | Villagers |
| `11*_vehicles*.js` | Vehicle models, driving, particle effects |
| `12_player.js` | Input, player, camera (`Cam`) |
| `12b_auto.js` | "Do it for me" helper |
| `12c_fun.js`, `12d_games.js` | Dress-up, funny moves, races, mangoes; mini-games (kites, cricket, fishing, rooster, lake jump, monkey, lucky wheel) |
| `14*_*.js` | Economy, farm actions, extras (daily gift, pet) |
| `15_missions.js`, `15b_coach.js` | Tutorial and farm goals; the coach that shows one step and the gold arrow |
| `15c_tasks.js` | Today's tasks and the compulsory 3–5 h rest |
| `15d_chain.js` | Mission after mission: farm work and funny village tasks take turns on the corner card |
| `16_audio.js`, `16b_music.js` | Ambience and effects; the live village band (tanpura, bansuri, santoor, tabla, harmonium, ragas by time of day) |
| `17_ui.js`, `17b_celebrate.js`, `17c_menu.js` | HUD, corner card, sheets; celebrations; six-tab settings menu |
| `18_save.js`, `18b_account.js` | Saves; email accounts (server side: `api/account.php`, SQLite outside `public_html`) |
| `19_main.js` | Boot, game loop, iPhone crash guard (`Guard`), `G.sys` (every module, for tests) |

`src/page.html` holds the HTML, CSS and the start-up watchdog script that explains on the loading screen why the game could not start.

## Rules for changes

- **Text:** write every string as `L('English', 'Telugu')`, or `LN({ en, te })` for objects. After building, `npm run i18n` lists the missing keys; add them to `i18n/{hi,bn,mr,ta,kn}.json` (compact JSON, keep `{0}` placeholders, delete unused keys). Bengali and Tamil use the informal "you"; Hindi, Marathi and Kannada are polite.
- **Phones first:** most players are on Android and iPhone. Keep the touch controls as they are unless asked. Test the phone layout at 844×390 (iPhone on its side) and 390×844.
- **iPhone:** needs iOS 15+ (WebGL 2). Keep storage access in `try/catch` (`Store`), keep audio unlocking on touch, and avoid browser APIs newer than Safari 15.4.
- **Security:** never put passwords or API keys in code.
- **Tests:** Playwright through `tools/harness.cjs`. Debug handles: `window.__tvs` (game), `window.__tvs.sys` (modules), `window.__tvs.S` (save state). Software rendering is slow, so use `waitFor` with long timeouts, run at most two test browsers at once, and never `pkill -f` a pattern that matches your own shell command.

## Open items

- An extra copy of the claude.ai page was made by mistake: https://claude.ai/artifact/PLXNEBmAepE2w6rAdbv61p. Delete it only if Venu confirms.
- Ideas Venu has not picked yet: festival events on real dates (Sankranti kites, Holi, Bathukamma), sharing cricket and fishing scores to WhatsApp, leaderboards, more languages (Gujarati, Malayalam, Punjabi, Odia, Assamese, Urdu), and proper 3D character models for a more realistic, PUBG-like look.
