# How the game was built

Indian Village Simulator was built in claude.ai chats between 1 October and 11 November 2026, from Venu's requests. This log records what was asked and what was made, newest first, so work can continue in Claude Code. Commit ids refer to `main`.

## 11 November 2026: better look, quieter rain, credit (`18b642a`)

**Asked:** "The game character and atmosphere are not looking good. I want a clear, better character, good-looking like PUBG, with the same touch controls." Then: "Put my name in the game, developed by Venu Brushwood. Rain sound very minimal, only the best music while working."

**Made:**
- People rebuilt from rounded shapes instead of boxes: shaped torso and hips, a head with a jaw, eye whites and pupils, eyebrows, nose, lips, ears, neck and hands (`09_characters.js`). A soft fill keeps faces readable in shade.
- Phones on the Smooth setting now draw a sharper picture with sun shadows, a longer view, clearer air and richer colours. If the phone is slow, sharpness drops first and then shadows turn off by themselves (`02_render.js`).
- Rain is about a quarter of its old volume; a brighter work song, "Song of the fields", plays while farming (`16_audio.js`, `16b_music.js`).
- "Developed by Venu Brushwood" on the loading and title screens.
- Note: real PUBG-level realism needs professionally made 3D models; this was a big step up from blocks, not that.

## 4 November 2026: iPhone, music, mission after mission (`37815d3`)

**Asked:** "It's not working on iPhone, make it work in the iPhone browser. Put some beautiful BGM music. Give me mission after mission, with funny tasks after the work, like going to the temple."

**Made:**
- **iPhone:** tested in Safari's own engine (WebKit) with an iPhone setup, where the game ran without errors. Added iPad detection; a start-up watchdog that explains on the loading screen why the game could not start (old iOS, slow connection) with a Try again button; an "update to iOS 15" message when 3D cannot start; automatic light graphics after a phone runs out of memory (`Guard` in `19_main.js`); sound that plays with the silent switch on and comes back after calls; a name box you can type in; the page scrolls back after the keyboard closes. No real iPhone was available, so this was never confirmed on a device.
- **Music:** a new live village band (`16b_music.js`): tanpura, bansuri flute with glides, santoor, tabla (keherwa and dadra) and harmonium, playing composed songs (intro, A, A, B, A, ending) in a raga for the time of day: Mohanam in the morning, Madhyamavati at noon, Hamsadhwani in the evening, a Hindolam lullaby at night, santoor in the rain, and faster songs at festivals and mini-games.
- **Missions:** one mission at a time on the corner card, the next right after it (`15d_chain.js`). Farm work and fun take turns: chai at Yadamma's stall, the temple bell, a six in gully cricket, Ranga's runaway rooster, the naughty monkey, a lake cannonball, the chicken dance and more. Each has a funny one-line story and a reward, ▶ Play starts mini-games straight away, ⏭ skips, and every 5 in a row pays ₹2,500. During the tutorial the fun comes as breaks between lessons.
- Test `tools/t23_chain.cjs` (24 checks).

## 25 October 2026: tasks, rest, more fun (`a5f7982`)

**Asked:** "Make task-wise missions and don't show 'go to field and work' every time. He needs to take compulsory rest for 3–5 hours. Add more funny things. The graphics in cricket, kites and the other games need to be good."

**Made:** Today's tasks, 5 a day with a bonus (`15c_tasks.js`); a compulsory 3–5 hour rest after about 4 hours of work; a rooster chase, a lake jump and a naughty monkey; better-looking kites, cricket ground and team, fishing rod and fish.

## 5 October 2026: accounts, settings, fun (`b332ede` to `da4f420`)

- Email sign-up and sign-in with the farm saved online; a forgotten password sends a 6-digit code (`api/account.php`, `18b_account.js`).
- Settings like the big mobile games: six tabs (Basic, Graphics, Controls, Sensitivity, Audio, Account), a drag-and-resize layout editor for the touch buttons, a floating joystick and a gyroscope.
- Dress-up, 17 funny moves, free cars, jeep and helicopter, Explore mode, golden mangoes, places to discover, races.
- Holi colours, kite fights, gully cricket, fishing and a daily lucky wheel.

## 2–3 October 2026: languages and phone controls

- Hindi, Bengali, Marathi, Tamil and Kannada added to English and Telugu; renamed to Indian Village Simulator.
- Corner mission card, daytime only, celebrations.
- Bigger touch buttons (Work above Run), driving buttons, reliable two-finger controls, PUBG-style auto run (push the stick onto the runner icon), pleasant rain.

## 1 October 2026: first version (`9022170` to `f1167db`)

- 3D Telangana village with farming, crops, seasons, weather, market, machines, workers, village development, missions and a tutorial.
- Step-by-step coach with a gold arrow, "Do it for me", daily gift, trophies, pet dog, photo mode with WhatsApp sharing, Easy mode.
- Deployed to Hostinger with automatic deploys from GitHub; robots.txt for search engines.

## Standing requests

- Every reply should include a tip on selling and marketing the game.
- Keep work efficient, because credits are limited.
