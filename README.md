# BroTown: every menu and screen, labelled, on five devices

Screenshots of every menu and screen of **BroTown**, a multiplayer action RPG played in the browser (mainly on iPhones), taken on 2026-12-15 from the game as players have it. Each device has its own folder. Every screen comes twice: as the player sees it, and with every button, tab and field boxed and numbered, and each device's README says what every screen is for and what each numbered control does.

## The devices

| Folder | Device | Screens | Start here |
|---|---|---|---|
| `phone-upright/` | Phone held upright: an iPhone-sized touch screen, 390 x 844: the game's main platform | 136 | [phone-upright/README.md](phone-upright/README.md) |
| `phone-sideways/` | Phone turned sideways: the same phone on its side, 844 x 390 | 135 | [phone-sideways/README.md](phone-sideways/README.md) |
| `tablet/` | Tablet held upright: an iPad-sized touch screen, 820 x 1180 | 128 | [tablet/README.md](tablet/README.md) |
| `computer/` | Computer: a 1440 x 900 window with a mouse and keyboard | 129 | [computer/README.md](computer/README.md) |
| `laptop/` | Laptop: a shorter 1366 x 768 window with a mouse and keyboard | 128 | [laptop/README.md](laptop/README.md) |

## What is in each folder

- **`README.md`**: every screen in order: its title, what it is for, a link to its two pictures, its numbered controls (the numbers match the boxes), and the design notes that explain it. Near its top, a prompt to paste into ChatGPT.
- **The pictures**, in the folder named after the view (`portrait/`, `landscape/`, `tablet/`, `desktop/`, `laptop/`):
  - `NN-name.jpg`: the screen as the player sees it.
  - `NN-name.labels.jpg`: the same screen with every control boxed and numbered. Green means fine, amber means small or drawn over by something, red means cut off or covered.
- **`FINDINGS.md`**: every problem the automatic check found, screen by screen.
- **`DESIGN-NOTES.md`**: why each screen is the way it is: what the owner decided and why, what was tried before, and what not to suggest. It is the same in every folder.
- **`sheets/`**: several screens to a picture, by section, for a quick look.
- **`manifest.json`**: all of the above as data.
- **`not-captured/`** (where there is one): what was on screen when a step could not reach its screen.

The pictures are smaller than they were taken, to keep the repository light. The computer, laptop and tablet pictures are at one picture pixel per screen point; the phones are at one and a half. All their words stay readable.

## How the pictures were taken

- A brand-new test character named **Reviewer**, on a private copy of the game's server, with the tutorial skipped. The test setup gave it gathering tools, gold, goods and a set of armour so the menus have something in them; the bag, the gold and the bell's count come from that, not from normal play.
- Other players are stand-ins: a "Rival Bro" who exists only on that screen (a trade request, a duel challenge), or a sparring copy of Reviewer.
- Every screen is the menu style players have: the row of buttons along the bottom (Bro, Points, Quests, Ranks, Codex, More), and the round portrait with three bars at the top left. The game also has a newer menu style that is switched off for players; it is not in these pictures.

## Good to know, device by device

- **Phone turned sideways:** the menus open in a strip one third of the screen tall (130 of 390 points), and the world keeps the rest. That is the owner's own layout (2026-11-02: "the 1/3 idea where the menu takes up that much of the bottom of the screen even in landscape orientation"), so short pages there are on purpose. Judge what fits in that strip.
- **Computer and laptop:** the world is never wider than 2.2 times its height, so a wide window shows dark bars at its sides. The menus sit in a band along the bottom, with a box of keyboard controls at its right.

### Screens not captured

A few steps could not reach their screen. Each is listed here, and the folder's `not-captured/` has what was on screen instead.

**Phone held upright** (`phone-upright/`):

- `70-one-bro-lit`: Bro: a stat badge (ELO, ATK, DEF) pressed. The badges need the character sheet from the game's server; the test server on this machine never sent it, so the screen could not be reached here. The same on every device.

**Phone turned sideways** (`phone-sideways/`):

- `41-dash-bro-progress`: Bro: Progress. Not needed as its own picture: sideways the Progress panel stands beside Overview and Combat, so it is in 38-dash-bro.jpg (and in not-captured/41-dash-bro-progress.jpg).
- `54-dash-codex-grid-item`: Codex: the next page of tiles. The page arrows sit below the strip, so they could not be pressed. This is a real layout problem worth judging: not-captured/54-dash-codex-grid-item.jpg shows the monster card losing its bottom line.
- `65-side-panels-item`: Sideways, a bag item picked in the side panels. The item's bar did not appear on this phone (the side-panel layout gives a narrow phone none).
- `70-one-bro-lit`: Bro: a stat badge (ELO, ATK, DEF) pressed. The badges need the character sheet from the game's server; the test server on this machine never sent it, so the screen could not be reached here. The same on every device.

**Tablet held upright** (`tablet/`):

- `41-dash-bro-progress`: Bro: Progress. Not needed as its own picture: on a tablet the Progress panel stands beside Overview and Combat, so it is in 38-dash-bro.jpg (and in not-captured/41-dash-bro-progress.jpg).
- `70-one-bro-lit`: Bro: a stat badge (ELO, ATK, DEF) pressed. The badges need the character sheet from the game's server; the test server on this machine never sent it, so the screen could not be reached here. The same on every device.

**Computer** (`computer/`):

- `70-one-bro-lit`: Bro: a stat badge (ELO, ATK, DEF) pressed. The badges need the character sheet from the game's server; the test server on this machine never sent it, so the screen could not be reached here. The same on every device.

**Laptop** (`laptop/`):

- `70-one-bro-lit`: Bro: a stat badge (ELO, ATK, DEF) pressed. The badges need the character sheet from the game's server; the test server on this machine never sent it, so the screen could not be reached here. The same on every device.

## Asking an AI to review it

Point the AI at this repository and paste something like this:

> These are screenshots of every menu in my browser game BroTown, on five devices, in the repository hemibroscommunity-del/brotown-ui-review. Start with its README.md, then pick one device folder and read its README.md: it says what each screen is for and lists its numbered controls, and links each screen's two pictures (plain, and with numbered boxes). Before judging a screen, read the design notes its entry names in DESIGN-NOTES.md: they are my decisions, so don't suggest what they rule out (if you think one is wrong, say which and why). For each screen, tell me: (1) anything hard to read, find or tap; (2) controls that are too small, crowded, cut off or overlapping; (3) layout and visual hierarchy; (4) anything that differs between devices and looks like a mistake. Name the screen's file and the control's number, and suggest the exact fix.

One device a chat works best: the phone held upright first, since it is the main platform.
