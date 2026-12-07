<div align="center">

# Crazy UNO

**A free 3D UNO for friends: online rooms by link, or everyone on one device. With bombs, dares and a +10 meteor.**

[![CI](https://github.com/danik3422/crazy-uno/actions/workflows/ci.yml/badge.svg)](https://github.com/danik3422/crazy-uno/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178c6)
![three.js](https://img.shields.io/badge/three.js-r170-black)

**[▶ Play](https://danylodev.com/projects/crazy-uno/)** · English · [Русский](README.ru.md)

<img src="docs/screenshots/table-classic.jpg" alt="The Classic table: your hand at the bottom, five bots around the table, the pile in the middle" width="880">

</div>

## What it is

Crazy UNO is the card game you know, played on a 3D table in the browser. Make a room and send the link: everyone
plays on their own phone or computer, with no sign-up and nothing to install. Or pass one phone around the table.

- **Online rooms** by link or a 4-letter code, up to **8 players**, bots for any free seat, a rematch vote at the end.
- **On one device**: hot-seat play with a privacy curtain between turns, or you against the bots.
- **Four modes**: *Classic* (the official rules), *No Mercy* (+10, colour roulette, 25 cards and you're out),
  *Party* (crazy cards, dares, events) and *Total chaos* (everything on).
- **13 crazy events** that hit the table now and then: a meteor, a bombing run, lightning, Robin Hood, upside down,
  a blind round, the coin of fate and more.
- **Bots of three levels**: easy, normal, and hard ones that play the game out a hundred times in their head
  before every move.
- **Five tables** (Classic, Neon, Space, Halloween, Winter), each with its own cards, floor, decor and sounds.
- **Skins** for the mascot that flies over the table and the van that comes for a knocked-out player.
- **Made for phones**: landscape play, iPhone Dynamic Island and home indicator taken into account, slide a finger
  along the hand to pick a card, Add to Home Screen as an app.
- **Four languages**: English, Ukrainian, Russian, Polish. Achievements and stats are kept on the device.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/home.jpg" alt="The home screen"><br><sub>Home: create a room, join by code, or play on one device</sub></td>
    <td width="50%"><img src="docs/screenshots/phone.jpg" alt="A game on a phone in landscape"><br><sub>On a phone: the Space table, your turn</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/color-pick.jpg" alt="Choosing a colour after a +4"><br><sub>After a wild: pick a colour, the one you hold most of is crowned</sub></td>
    <td><img src="docs/screenshots/challenge.jpg" alt="The +4 challenge"><br><sub>Challenge a +4: each choice shows what it costs</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/van.jpg" alt="The knock-out van taking a player away"><br><sub>No Mercy: 25 cards, and the van comes for you</sub></td>
    <td><img src="docs/screenshots/finale.jpg" alt="The podium at the end of a round"><br><sub>The end of a round: podium, confetti, the forfeit for the loser</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/screenshots/skins.jpg" alt="The skins tab"><br><sub>Skins for the mascot and the van, with a live 3D preview</sub></td>
  </tr>
</table>

### The five tables

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/table-neon.jpg" alt="The Neon table"><br><sub>Neon</sub></td>
    <td width="50%"><img src="docs/screenshots/table-space.jpg" alt="The Space table"><br><sub>Space</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/table-halloween.jpg" alt="The Halloween table"><br><sub>Halloween</sub></td>
    <td><img src="docs/screenshots/table-winter.jpg" alt="The Winter table"><br><sub>Winter</sub></td>
  </tr>
</table>

## Getting started

You need **Node.js 20 or newer**.

```bash
npm install
npm run dev      # server + client with hot reload: http://localhost:5173
```

| Command | What it does |
|---|---|
| `npm run dev` | dev server and client with hot reload on <http://localhost:5173> |
| `npm test` | the engine (hundreds of games) and the server (real WebSocket clients, reconnects, autopilot) |
| `npm run lint` | ESLint: TypeScript and the React hooks rules |
| `npm run build` | type check, the client into `dist/`, the server into `dist-server/` |
| `npm start` | the production server on `$PORT` (8080 by default) |

Add `?debug` to the address to reach the game from the browser console (`window.__uno`, `window.__knock('one')` and
more, see [`src/lib/debug.ts`](src/lib/debug.ts)).

## How it works

```
src/
  main.tsx        entry point
  app/            the app shell: which screen is open, the local game, joining a room
    hooks/          server check, the online game
    storage/        settings and an unfinished game saved on the device
  game/           the rules: plain TypeScript with no UI, runs in the browser and on the server
    engine/         Game.ts (moves, challenges, timers, the end of a round),
                    cardEffects.ts (what each card does), lookahead.ts (how the hard bot thinks)
    rules.ts        whether a card may be played, turn order, catching a missing UNO
    bot.ts          how bots and the autopilot decide
    events.ts       the random crazy events
    skins.ts        the mascot and van skins picked on this device
  net/            the protocol (shared with the server), the WebSocket client, the online mirror of the game
  three/          the 3D table (react-three-fiber)
    scene/          camera, table, arrows, turn marker, deck
    layout/         where every card lies (your hand, the opponents' fans, the deck, the pile), fitted to the screen
    cards/          a 3D card, its textures, dragging and the touch hand
    players/        opponents' plates, the finale's podium
    effects/        card and event effects, the bomb, the blast, confetti, the shared effect clock
    mascot/, van/   the flying mascot and the knock-out van, with their skins
    themes/         the five tables
  ui/
    screens/        home/, lobby/, setup/, skins/, about/, howto/: a folder per screen
    game/           everything over the table: the HUD, dialogs (GamePanel), banners, reactions, hooks/
    components/     shared components (avatar, icons, phone/: tips for phones)
    settings/       rules, table and theme panels
    profile/        profile, stats, achievements
  styles/         tokens.css (colours, fonts), global.css, buttons.css, utilities.css
  lib/            small helpers: a React store, localStorage, debug.ts
  i18n/, audio/, art/   translations, synthesised sounds, avatars and icons drawn in code
server/
  server.ts       HTTP and WebSocket on one port
  static.ts       serves the built page (with a preview for invite links)
  room/           Room.ts: members, the deal, rematch, timers; playerView.ts: what each player may see
  limits.ts       per-address limits
```

Styles live next to their component (`Lobby.tsx` + `Lobby.css`); shared colours and fonts are in
[`src/styles/tokens.css`](src/styles/tokens.css). Every card, avatar, 3D model and sound is drawn or synthesised in
code: there are no image or audio assets for the game itself.

**The server is the only source of truth.** Every player receives only their own cards; everyone else's arrive face
down as opaque placeholders.

Reliability:
- the client reconnects by itself (with a growing pause) and returns to its seat by token, even after a reload;
- a player who dropped out has their moves made by the autopilot after 12 seconds;
- whoever doesn't move in time (the timer ran out, or 75 seconds idle) draws a card and loses the turn, as in the
  official online UNO; if the host turned on *Autopilot*, a bot moves for them instead;
- whoever leaves mid-game is replaced by a bot; the host role passes to the next player;
- someone who joins mid-game watches as a spectator and plays from the next round;
- pings every 10–25 seconds clear dead connections; empty rooms are removed after 5 minutes.

## Deploying

Step by step in [DEPLOY.md](DEPLOY.md) (in Russian). In short, you need a host that keeps a Node process running with
WebSockets; plain static hosting won't do.

- **Render**: connect the repository, [`render.yaml`](render.yaml) is ready. It deploys `main` only after
  [CI](.github/workflows/ci.yml) passes. The free plan sleeps without visitors, and rooms reset then.
- **Railway / Fly.io / any VPS**: there is a [`Dockerfile`](Dockerfile); the port comes from `PORT`.
- **For an evening from your own laptop**: `npm run build && npm start`, then
  `npx cloudflared tunnel --url http://localhost:8080` gives you a public https link while the laptop is on.

## License and legal

**The code and the project's own material are under the [MIT License](LICENSE)**: the source code, the cards, themes,
avatars and 3D models drawn in code, the synthesised sounds, the texts and translations. You may use, change and
share them, commercially too, keeping the copyright notice and the license text. Everything comes as is, without
warranty.

**UNO® is a registered trademark of Mattel, Inc.** Crazy UNO is an independent, non-commercial fan project made for
fun and learning. It is not affiliated with, endorsed or sponsored by Mattel, Inc. or its licensees. The word "UNO"
is used only to say which game's rules it follows; no Mattel logos, card designs or other material are used:
everything was drawn and voiced from scratch. The game is free: no ads, purchases or donations.

**The MIT License covers only the author's own work and grants no rights to the UNO name or other Mattel
trademarks.** If you publish a fork, don't present it as an official UNO product, keep the legal notice, and for
commercial use rename the game and drop the word "UNO".

Third-party libraries (React, three.js, react-three-fiber, drei, ws, qrcode-generator, all MIT) and the Unbounded and
Rubik fonts (SIL Open Font License 1.1, loaded from Google Fonts) keep their own licenses.

Details in [NOTICE.md](NOTICE.md). Rights holders: write through the [project page](https://danylodev.com/projects/crazy-uno/)
or open an [issue](https://github.com/danik3422/crazy-uno/issues), and disputed material will be changed or removed
promptly.

---

<div align="center">

Made by [Danylo Syloats](https://danylodev.com/)

</div>
