<p align="center">
  <a href="https://furkiozknn.github.io/fay-hatti/">
    <img src="docs/card-3d.jpg" width="100%" alt="Fay Hattı: a mapmaker and a shepherd girl on an Anatolian fault-line map. Click to play in your browser.">
  </a>
</p>

<p align="center">
  <a href="https://furkiozknn.github.io/fay-hatti/">
    <img src="docs/screenshot.png" width="320" alt="Fay Hattı: a daily sliding-tile puzzle on an Anatolian parchment map. Click to play in your browser.">
  </a>
</p>

<p align="center">
  <a href="https://furkiozknn.github.io/fay-hatti/"><img src="https://img.shields.io/badge/%E2%96%B6_Play_free-in_your_browser-C2410C?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=17120B" height="40" alt="Play free in your browser"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Game_Off_2026-SHIFT-E0553A?style=for-the-badge&logo=github&logoColor=white&labelColor=17120B" alt="GitHub Game Off 2026 theme SHIFT">
  <img src="https://img.shields.io/badge/built_by-Claude-D4C3A2?style=for-the-badge&logo=claude&logoColor=white&labelColor=17120B" alt="Built by Claude">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licence-MIT-7FB26A?style=for-the-badge&labelColor=17120B" alt="MIT licence"></a>
  <img src="https://img.shields.io/badge/no_install-desktop_%C2%B7_phone-F7ECD6?style=for-the-badge&labelColor=17120B" alt="No install, desktop and phone">
</p>

<!-- portals:start -->
<!-- portals:end -->

<p align="center">
  <strong>A daily sliding-tile puzzle on a map of Anatolia made for GitHub Game Off 2026: shift rows and columns to bring rivers and caravan roads to the villages while small earthquakes shift the ground after every move.</strong>
</p>

<!-- gameplay gif -->

## What's new in v1.4.1 (December 2026)

- **Personal best & par streak:** the result screen shows your best move count for that puzzle (with a "New personal best!" badge), and a par streak counts consecutive three-star solves. My Ledger adds "Best par streak" and a "Today" tally. All kept on-device only.
- **Daily countdown & puzzle number:** after the daily puzzle the result screen counts down to the next map (local midnight), and the share text carries a daily number (`#N`, days since 2026-01-01).
- **Relaxed mode:** a menu toggle hides stars and par on screen (scoring and saved records are unchanged); stored on-device as `fayhatti.calm`.
- **Colour-independent village mark:** a village whose needs are all met shows a small check mark on the board.
- **Stability fixes:** `Enter` now activates focused dialog buttons (such as Hint's "Show Path"), rapid restarts/mode switches cancel pending timers safely, region cards no longer lock weekly rotation, bot/demo runs no longer overwrite saved progress, and portal builds hide cross-game links.
- **Accessibility & polish:** unified high-contrast, vibration and reduced-motion sync with the accessibility panel, close (`✕`) buttons and keyboard focus trapping across all dialogs, larger touch targets, and smoother rendering when tabs are hidden.
- **My Ledger & Seed Integrity:** My Ledger now shows Easy, Normal, and Hard endless progress together, and Seed Integrity runs incrementally without freezing the UI.

## What's new in v1.4 (November 2026)

- **My Ledger / Defterim:** the menu shows your last 28 daily results, total stars, three-star days, current streak and endless level, read from the progress already saved on your device.
- **What's new + version tag:** a "Yenilikler" dialog and a "v1.4 · Kasım 2026" tag at the bottom of the menu, with a link to all games.
- **Page polish:** link-preview card (Open Graph / Twitter), site icon, canonical link and a Turkish `404.html`.
- **Smoke test:** `node test/duman.mjs` (needs `playwright-core` supplied from outside the repo via `PW_CORE`, and optionally `BROWSER_EXE`) opens the page, checks the console, makes a move and checks the phone layout. Add `--yeni` to also check the v1.4 additions.

## Features

<p align="center">
  <img src="docs/features.jpg" width="100%" alt="A wooden signpost with five arrow boards lists the features of Fay Hattı: a daily puzzle and endless mode, a living fault line, par and star ratings, two built-in bots, and zero install. A mapmaker and a shepherd girl stand on a clay map diorama with a river.">
</p>

<details>
<summary><b>Feature details</b></summary>

- **Daily puzzle & endless journey:** Everyone solves the same 5x5 map each day seeded by the date; endless mode levels ramp from 2 villages and short solutions up to 3 villages, mountains, and longer solutions.
- **Living fault line mechanic:** After every move, a small earthquake shifts 1 row by 1 tile—anticipate tremors via the red indicator band, or solve the puzzle so the ground stays calm.
- **Par scoring & star ratings:** Solve within par (the fewest possible moves) for 3 stars, or par + 2 for 2 stars, with spoiler-free result sharing.
- **Dual-solver AI built-in:** Includes 2 bot strategies—strategy A (optimal planner via iterative deepening) and strategy B (greedy beam search at ~0.8 s per move)—for in-engine demonstrations and benchmarking.
- **Ultra-lean zero-install web design:** One HTML file with no downloads, no external requests, and zero dependencies, running smoothly on desktop and phone with touch, mouse, and keyboard in English and Turkish.

</details>

## How to play

<p align="center">
  <img src="docs/how-to-play.jpg" width="100%" alt="An open ledger shows how to play Fay Hattı in four steps (shift rows and columns, connect every need, mind the earthquake, score stars) next to the keyboard and touch controls, with the mapmaker and the shepherd girl at its edges.">
</p>

<details>
<summary><b>Goal and steps</b></summary>

> [!TIP]
> **Goal:** Connect every village's needs—a water drop (river from the spring) and/or a road sign (road from the caravanserai)—by shifting rows and columns. If your move solves the map, the ground stays calm!

1. **Shift rows and columns:** Drag a row sideways or a column up or down, or tap the arrows around the board. Tiles that leave one edge wrap around and re-enter on the opposite side.
2. **Fixed landmarks:** Villages, mountains, the spring, and the caravanserai never move; all other tiles slide past them.
3. **Connect needs:** Each village shows what it needs: a water drop (river from the spring) and/or a road sign (road from the caravanserai). Connect every need to solve the map.
4. **Earthquake phase:** After each of your moves, a small quake shifts one row by one tile. The red band and the line above the board show which row is next and which way it will go.
5. **Score stars:** Solve within par (the fewest possible moves) for 3 stars, or par + 2 for 2 stars. Share your result without spoilers.

### Controls

| Action | Controls | Touch / Mouse |
|---|---|---|
| Move cursor | `W` `A` `S` `D` | Tap tile |
| Shift row / column | `←` `↑` `→` `↓` | Drag row/column or tap edge arrows |
| Undo move | `Z` or `Backspace` | Undo button |
| Restart level | `R` | Restart button |
| Sound mute | `M` | Speaker button |
| Menu / pause | `Esc` | Menu button |

- **Persistence:** Settings (language, mute, daily results, endless level, help seen) are saved in `localStorage` under keys starting with `fayhatti.`. Turkish is the default for Turkish browsers, English otherwise.

</details>

<details>
<summary><b>URL flags for testing</b></summary>

| Flag | Effect |
|---|---|
| `?seed=YYYYMMDD` | Play the daily map of that date (any short word also works as a seed) |
| `?level=N` | Play endless level N |
| `?demo=1` | The bot solves the map visibly, about one move every 0.8 s (strategy A) |
| `?demo=a` / `?demo=b` | Bot strategy A (optimal planner) or B (greedy beam search, often slower) for "bot race" videos |
| `?auto` | Fast bot (strategy A; add `&demo=b` for B) |
| `?debug` | fps, seed, par, generation time overlay |
| `?lang=en` / `?lang=tr` | Force the language (default: Turkish for Turkish browsers, English otherwise) |
| `?nosave` | Do not write to localStorage |

`window.fayHatti` exposes `seed`, `moves`, `solved`, `state` (`loading`, `play`, `won`), `par`, `stars`, `mode`, `level`, `nextQuake`, `bot`, `plan`, `board`, `fps`, `genMs` and the actions `move(code)`, `undo()`, `restart()`, `start(mode, arg)`. A move code is `line * 2 + dir`: lines 0-4 are rows, 5-9 columns; dir 0 is right/down, 1 is left/up.

</details>

<details>
<summary><b>How it works & technical notes</b></summary>

- **Generator:** Places the spring, caravanserai, villages and mountains, routes a river and a road network to every need (randomised shortest paths), fills the rest with decoy tiles, then scrambles the solved board by playing K moves backwards, undoing each quake as well. So a solution of at most K moves always exists.
- **Solver (bot A):** Iterative-deepening search with a transposition table over (board, quake phase). It finds the fewest-moves solution, which becomes the par.
- **Bot B:** A beam search guided by a greedy score (connected villages, network size, distance to the next village). It plays "by feel" and often needs more moves.
- **Simulation tool:** `node tools/sim.mjs [fromDate] [days] [endlessLevels]` runs the same engine in Node and replays both bots' solutions under the real rules.

</details>

## Running locally

Serve the folder over HTTP (or open `index.html` directly in any modern browser):

```bash
python -m http.server 8000
```

Then open <http://localhost:8000/>.

## Made with Claude Code

Code and visuals built by Claude (Anthropic) models under human direction for **GitHub Game Off 2026** (theme: **SHIFT**). Pure HTML, Canvas 2D, and Web Audio with no external dependencies or build step.

See [CHANGELOG.md](CHANGELOG.md) for daily development logs and solver benchmark numbers.

### Claude Game Arena

Fay Hattı is part of the **Claude Game Arena** series, where games are built with AI assistance:

[Hisar](https://furkiozknn.github.io/kale-savunmasi/) · [Çay Ocağı](https://furkiozknn.github.io/cay-ocagi/) · [Çini Ustası](https://furkiozknn.github.io/cini-ustasi/) · [Martı](https://furkiozknn.github.io/marti/) · [Kervan](https://furkiozknn.github.io/kervan/) · [Dolmuş](https://furkiozknn.github.io/dolmus/) · [Peri Golf](https://furkiozknn.github.io/peri-golf/) · [Mehter](https://furkiozknn.github.io/mehter/) · [Boğaz Vapuru](https://furkiozknn.github.io/bogaz-vapuru/) · [Simit Fırını](https://furkiozknn.github.io/simit-firini/) · [Karagöz](https://furkiozknn.github.io/karagoz/) · [Lale Bahçesi](https://furkiozknn.github.io/lale-bahcesi/) · [Kırkpınar](https://furkiozknn.github.io/kirkpinar/)

## License

MIT, see [LICENSE](LICENSE).

Like the game? You can support new rounds on [Buy Me a Coffee](https://buymeacoffee.com/furkiozkann). The game stays free.
