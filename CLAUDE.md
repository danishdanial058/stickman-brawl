# Stickman Brawl: notes for Claude

A doodle-style stickman fighting game. It is one HTML file with all the CSS and JavaScript inline and a `<canvas>` for the fight. There is no build step and no npm, and the game uses no frameworks.

The owner is Danish (Didi). Explain changes simply, test them, then commit and push.

## The two builds (keep them in sync)

**Nov 2026: the website is ahead.** `docs/index.html` has the big update (20-stage Arcade, 7 bosses, loadout, rivals, new fighters and weapons) and plays online on its own lobby `sbx/v9` with snapshot version 9 (v6 Gasing + Keris, v7 Jester + Shift, v8 Shift's Garage + arena effects + leaderboard, v9 since the Nov 29 release: Practice mode, City Street arena, Moves guide, weapon stances, left-right punches, Storm Breaker + new Earthshatter, Cannon Blast and VFX upgrades), because its packets carry new weapon, shield, fighter and state data. Gasing and Keris only drop offline, and Jester and Shift play as Street Brawler online (`NET_OFF`, `netSkin`): their effects, the gasing top/tali and Shift's car form are not sent to online guests yet. `index.html` (app) is still the old version on `sbx/v4`, so website and app players can't match each other until it is updated. The work copy is `/home/claude/preview/arsenal_ui.html`.

The same game lives in two files. **Every gameplay, UI or CSS change must be applied to both**, usually with a small Python find-and-replace script that asserts each snippet matches exactly once per file.

| File | What it is | Differences |
|---|---|---|
| `index.html` | Android app (packed into the APK) | `<body class="app">`, local fonts from `fonts/` (added by the workflow), no-zoom viewport |
| `docs/index.html` | Website at https://brawl.expresslearn.my (GitHub Pages from `/docs`, `docs/CNAME`) | SEO/OG meta, manifest/icons, Google Fonts |

Other web files: `docs/privacy.html` (privacy policy; contact `stickmanbrawl.support@gmail.com`, do not put the owner's personal email or GitHub on public pages), `docs/manifest.webmanifest` and icons.

**CrazyGames is dropped (Nov 28 2026):** the submission was rejected and the owner doesn't want it any more. The `crazygames/` build, the SDK hooks (`CG`, `cgGameplay`, `cgBreakAd`, `cgRoom`, the ad overlay) and every CrazyGames mention were removed. Don't add them back.

## Shipping

- **APK:** `.github/workflows/build-apk.yml` builds on every push to the app files. It creates the Android project inline (MainActivity is a full-screen WebView with system bars hidden) and publishes a GitHub release tagged `build-N` with `StickmanBrawl.apk`. `paths-ignore` skips server/, docs/, cloudflare/, render.yaml and this file.
- **Website:** pushing `docs/` updates GitHub Pages within a couple of minutes.
- `debug.keystore` is a public debug signing key. **Replace it with a private release key before any Play Store upload**, and never commit that key.

## Godot 4 test (Nov 28 2026)

- `godot/` is a small Godot 4.4.1 test of a possible engine move: Street Brawler vs the CPU on the Notebook arena with the notebook VFX, all drawn in code in `main.gd` (GDScript, GL Compatibility renderer). The live game is still the HTML one.
- `.github/workflows/build-godot.yml` installs Godot + export templates on every push to `godot/`, runs a self-test (`-- --selftest`: a CPU vs CPU match that must print `SELFTEST OK` with no script errors), exports Web (no threads) and Android (debug-signed with `debug.keystore`), and publishes a pre-release `godot-test-N` with `StickmanBrawlGodot.apk` and `StickmanBrawlGodot-web.zip`.
- Android export needs `rendering/textures/vram_compression/import_etc2_astc=true`, or it fails with a blank "configuration errors" message. The Android SDK/Java/keystore paths are appended to Godot's own `editor_settings-4.4.tres` in CI.

## Online play

- Host-authoritative over MQTT 3.1.1 on a WebSocket. The client in the game is the `Mqtt` class, topic prefix `sbx/v4` (`NET_PREFIX`).
- Main server: Cloudflare Worker + Durable Object (`cloudflare/src/index.js`, `wrangler.toml`), URL `wss://stickman-brawl.hackerrank.workers.dev/mqtt`. Backup: Render Node server (`server/server.js`, `render.yaml`) at `wss://stickman-brawl-server.onrender.com/mqtt`. Both accept the topic prefixes `sbx/` and `stickmanbrawl-dd058/`.
- Binary packets: snapshots start with `0xB4` (protocol v4, about 110 bytes, every 32 ms) and inputs with `0xB5`. The input flags byte holds l/r/b/j/d plus the dodge direction (32 = right, 64 = left). If you change the packet format, bump the protocol version and the topic prefix together.
- Relay (TURN), website only so far: the game fetches short-lived relay logins from the Worker's `/turn` (`turnFetch`, `TURN_URL`, allowed origin list `TURN_ORIGINS` in `cloudflare/src/index.js`) and adds them to the direct link, so Wi-Fi vs mobile data still gets an unordered channel. The TURN key lives only in Worker secrets `TURN_KEY_ID`/`TURN_KEY_API_TOKEN`, set by `.github/workflows/deploy-server.yml` from GitHub secrets (plus `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`). The workflow deploys on pushes to `cloudflare/` or by hand. When the app gets this update, add its page origin to `TURN_ORIGINS`.
- Direct link: once matched, the two players try a WebRTC data channel (`p2p`, `p2pStart`/`p2pSignal`/`gameSend`; offer/answer/ICE are sent as `sdp`/`ice` messages on the match topic, STUN only). Game packets (snapshots and inputs) go over it, unordered and without retransmits, and fall back to the server when it isn't open or goes quiet for 0.9 s. Old clients ignore the extra messages. The guest sends inputs 30 times a second (keeps phone Wi-Fi and data radios awake), and out-of-order packets are dropped (`net.lastCk`, input `seq`). The guest's ping label shows "· direct" when the link is on.
- Everything received is untrusted: parse it defensively and clamp it (`num`, `okColor`, `cleanName`).
- Private rooms: "Invite a friend" (Online setup screen) makes a 6-character room. The room is its own matchmaking topic (`lobbyT()` → `r/<room>` instead of `lobby`). Invite links carry `?room=`, and opening one joins that room at boot.
- Local testing: `?broker=ws://127.0.0.1:PORT/mqtt` makes the game use a local broker and also exposes `window.__netdbg.g`, the game state, for test scripts.

## Leaderboard (website only)

- Server: `cloudflare/src/leaderboard.js`, one Durable Object `Leaderboard` (binding `LB`, migration v2) on the Worker route `/lb`. GET `?b=s|w|x&me=<id>` gives the top 50 for Survival/Wins/Level; POST sends a player's best numbers.
- Each player gets `save.lbId` + `save.lbKey` (`lbIdent`); only the SHA-256 of the key is stored. Scores are clamped, rate-limited, and a new player's first numbers are capped (`FIRST`).
- CORS only allows `LB_ORIGINS` (website now). Add the app's origin when it gets this update.
- Client: `LB_URL` (override with `?lb=`), `lbSubmit` after results and when the screen opens, screen `scrRank` from the home button `hbRank`.
- Deploys: `deploy-server.yml` needs repository secrets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` (set Nov 26 2026); the TURN ones are optional.

## Secrets

Keep API keys in `.env`, which git ignores (`.env.example` is the template), or in Cloudflare/Render secrets. **Never put a key in any of the HTML files.** Everything in them is public.

## Game code map (search these names in index.html)

- Logical canvas is 960x540 (`CFG.W/H`, `CFG.GROUND=452`). `render()` scales it to fit with "contain", and on wider screens it fills the sides with a mirrored, dimmed backdrop (keeps online play fair).
- Stages: `LAYOUTS`, `buildStage`, `placeStage`, `landOn`, `groundY`, `stageHazards`, `ringOut`, `respawn` (10 arenas with hazards: lava, spikes, conveyors, ice, moving platforms).
- Fighters: `Fighter` class, `TRAITS` + `applyTraits` (band, ninja, robo, champ, phantom, each with its own special: shadow, rocket, crown, haunt), ragdoll KO with the `Rag` class (Verlet). Website also has Jester (`jesterGag` every 4th hit, `kS_punch`) and Shift (Up-Punch-Kick toggles `f.car` via `shiftToggle`, `drawKart`, `kS_cannon` as bot, `kS_ram` as car).
- Weapons (10): `TOOL_IDS`, thrown weapons and `THROWN_IDS`, boomerang returns, bow fires arrows that stick.
- Effects: impact, arcs, bolts, craters, chunks, sparks, smoke, blast, shatter, trails. Online they are synced as events ('im','ar','bo','cr','bl','sh').
- Practice mode (website): `MODES` id `practice`, wooden dummy `makeDummy`/`drawDummy` (never breaks, pinned by `prPin`), `practiceTick`, `prHit`, weapon grid + dummy settings bar `#prBar` (`PR_MODES` Stand/Block/Jump/Hit back), saves `save.prBest/prTool/prMode`. No XP, coins or quests (`track` skips it).
- Specials changed Nov 29: Gauntlet is two-handed (`P.xtra='gauntlet2'`), its special is Storm Breaker (`wGaunt`, timings in `GT`, damage `SPD.gBolt/gJab/gMeteor`); War Hammer Earthshatter leaps, hangs, plunges and raises rock pillars (`wHammer`, particles `rpill`/`rcloud`/`focus`). Unarmed and Gauntlet punches alternate left/right (`v.alt`, per-arm shoulder offsets `P.sF/P.sB`, reach `P.rF/P.rB`, far arm drawn darker).
- Preview build: the work copy has `PREVIEW_ALL=true`, `SABER_PREVIEW=true` (weapon tester button) and `NET_PREFIX='sbx/preview-saber'`; a release sets them back and bumps the lobby + snapshot byte.
- Music: a sequencer with `SONGS`, `makeMelody`, `inst`, `drum`, `playStep`.
- UI screens: scrPlay, scrSetup, scrQuest, scrArmor, scrSettings, scrGuide, scrAch, results. Helpers `openScr`/`closeScr`/`backScr`. Quests are in `QSETS` (daily/weekly/monthly).
- Save: `save` object, `loadSave`/`writeSave` (localStorage via `sGet`/`sSet`).
- Input: `P1KEYS`/`P2KEYS`, `hold`, `virt` (touch held state), `pressAct`, `fire`, `dirTap` (double-tap = dodge, `tapDir` gives the direction).
- Touch controls: `.pad` floats over the arena (see-through). Settings > Movement switches between the arrow buttons and a floating joystick (`save.ctl`, `joySet`/`joyReset`, body class `joy-on`).
- First-fight guide: `TIPS`, `tipMark`, `drawTips` (touch buttons and the joystick glow).

## Testing

- After editing, check the JavaScript parses: pull the biggest `<script>` out of each file and run `node --check` on it.
- Use Playwright (Python) for screenshots and to drive a match: Play, then the `button[data-m=versus]` mode, then `#fightBtn`. Use `has_touch=True` at phone sizes such as 915x412 and 412x915.

## Open ideas / to-do

- Dodge on the joystick needs a quick double flick. Options were offered: add a **Dodge button** and/or loosen the flick timing (the user hasn't chosen yet).
- Big Ink boss redesign, a cloud save transfer code, a release keystore for the Play Store.
