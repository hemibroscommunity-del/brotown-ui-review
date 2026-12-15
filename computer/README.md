# BroTown: every screen, for a UI review

Captured 2026-12-15 14:31 UTC from game version 2.3.7260 (ac573a2), by `tools/qa/ui-review/capture.mjs`.

Every picture is the game as a player with nothing remembered gets it: the dashboard along the bottom with its row of buttons (Bro, Points, Quests, Ranks, Codex, More), the round portrait and three bars at the top left. The game also has a newer menu style (a "Gear | Menu" row and a different set of pages) that is switched OFF for players; its screens are not in these pictures (84 left out: `charhud-desk`, `topbar-gold`, `ui2-quest-landing`, `ui2-quest-page`, `ui2-quest-rewards`, `ui2-quest-road`, `dash-frame-closed`, `dash-frame-gear`, `dash-frame-social`, `dash-frame-settings`, `dash-frame-homestead`, `ui2-bro-landing`, `ui4-bro`, `former-look`, `og-hud`, `menus3-dock`, `menus3-settings`, `menus3-counter`, `menus3-woodworker`, `menus3-cookhouse`, `menus3-gemcut`, `menus3-gemset`, `menus3-bag`, `menus3-gear`, `menus3-item`, `menus3-feats`, `menus3-quests`, `menus3-quest`, `menus3-codex`, `menus3-cxmonster`, `menus3-skills`, `menus3-skill`, `menus3-power`, `menus3-partners`, `menus3-roster`, `menus3-player`, `menus3-chat`, `menus3-ranks`, `v17wide-bro`, `ui2-bro-combat`, `ui2-bro-character`, `ui2-bro-titles`, `ui2-combat-weapon`, `ui2-combat-tree`, `ui2-combat-tree-deep`, `ui2-combat-shared`, `ui4-combat-hub`, `ui4-combat-weapon`, `ui4-combat-shared`, `dash-item-page`, `dash-gear-panels`, `dash-gear-look-bag`, `dash-gear-look-worn`, `dash-gear-look-thing`, `ui2-bro-equipment`, `ui2-ranks-landing`, `ui2-ranks-group`, `ui2-ranks-board`, `ui2-ranks-spin`, `ui2-ranks-points`, `ui2-feats-tiers`, `ui2-feats-gallery`, `ui2-feats-medal`, `ui2-feats-ap`, `ui2-feats-quests`, `dash-codex-loot`, `dash-codex-item`, `dash-pets-owned`, `dash-pets-one`, `dash-pets-release`, `dash-pets-all`, `ui2-life-landing`, `ui2-life-skill`, `ui2-life-unlocks`, `ui2-kit`, `ui4-kit-roles`, `ui4-kit-tab`, `ui4-kit-stepper`, `ui4-kit-inspect`, `ui4-kit-compare`, `ui4-kit-overlay`, `ui4-kit-leveltile`, `ui4-kit-strip`, `ui4-look-before`). Where a screen's description below mentions "the new frame", "the Menu's tile" or `?ui2=1`, that is the switched-off style.

BroTown is a multiplayer action RPG played in the browser, mainly on iPhones. These are pictures of its screens in one view:

- **Computer (mouse and keyboard)** (`desktop/`): A computer's browser window (1440 x 900) with a mouse: the game fills the window with the same dashboard along the bottom as a phone, an upright phone's height (243 px), the world above it (bars at its sides past 2.2:1); the touch controls are hidden, the buttons wear their key letters and the keyboard does the controls' jobs (WASD, E, Q, Space, X, Shift, F/right-click...).

Every screen comes twice:

- `NN-name.jpg`: the screen as the player sees it
- `NN-name.labels.jpg`: the same screen with every control (button, tab, link, field) boxed and numbered -- green = fine, amber = small or drawn over by something, red = cut off or covered; a dashed box is a control partly scrolled out of its list (only the part that shows is boxed). The numbers match the list under each screen below.

Things the game draws itself (the world, the minimap, name plates, health bars, damage numbers) are in the pictures but not in the numbered lists.

`FINDINGS.md` lists every problem the automatic check found; `manifest.json` has all of this as data.

## Why each screen is the way it is: DESIGN-NOTES.md

The game's owner has changed these screens many times, for reasons the pictures cannot show. `DESIGN-NOTES.md` has them, a section for each part of the game: what it is for, what was decided and why, what was tried before and changed, and what has already been turned down. Under each screen below, "Design notes" names its sections.

Every screen also follows: [The look: Lantern Slate, icons and type](DESIGN-NOTES.md#the-look-lantern-slate-icons-and-type), [Phone first, then sideways, then computer](DESIGN-NOTES.md#phone-first-then-sideways-then-computer).

`sheets/` has the same screens several to a picture, by section, each titled "NN. Title" (NN is the number in the screen's file name) -- handy for giving ChatGPT a whole section in one upload:

- `sheets/desktop-01-before-the-game.jpg`
- `sheets/desktop-02-before-the-game.jpg`
- `sheets/desktop-03-arriving-in-brotown.jpg`
- `sheets/desktop-04-the-world-hud.jpg`
- `sheets/desktop-05-the-world-hud.jpg`
- `sheets/desktop-06-talking-to-characters.jpg`
- `sheets/desktop-07-dashboard.jpg`
- `sheets/desktop-08-dashboard.jpg`
- `sheets/desktop-09-dashboard.jpg`
- `sheets/desktop-10-dashboard.jpg`
- `sheets/desktop-11-dashboard.jpg`
- `sheets/desktop-12-dashboard-more.jpg`
- `sheets/desktop-13-dashboard-more.jpg`
- `sheets/desktop-14-buildings-brotown.jpg`
- `sheets/desktop-15-buildings-brotown.jpg`
- `sheets/desktop-16-buildings-brotown.jpg`
- `sheets/desktop-17-buildings-brotown.jpg`
- `sheets/desktop-18-maps-and-chat.jpg`
- `sheets/desktop-19-other-players.jpg`
- `sheets/desktop-20-other-players.jpg`
- `sheets/desktop-21-harvesting-life-skills.jpg`
- `sheets/desktop-22-fighting.jpg`
- `sheets/desktop-23-the-owner-s-test-panel.jpg`

## For ChatGPT: `chatgpt/` (start with its START-HERE.md)

The quickest way to have ChatGPT review every screen with its reasons: 17 folders, one chat each. Each holds brief.md (what its screens are for, what the check found on them, their design notes in full, the task and the shape of the answer) and one picture a screen with its views side by side. `ui-review-for-chatgpt.zip` is that folder alone.

## A prompt to paste into ChatGPT with the pictures

```
These are screenshots of my mobile-first browser game BroTown (a multiplayer action RPG), on a computer window (desktop). Each screen has a plain picture and a ".labels" picture where every control is numbered (green = fine, amber = small or drawn over, red = cut off or covered), or comes on a contact sheet with other screens, titled with its number. README.md says what each screen is for and lists its controls. DESIGN-NOTES.md says why each screen is the way it is: what I decided and why, what I tried before and changed, and what not to suggest; each screen in README.md names its notes. Read a screen's notes before judging it and don't suggest what they already rule out; if you still think one of my decisions is wrong, name the note and say why. For each screen, tell me: (1) anything hard to read, find or tap, (2) controls that are too small, crowded, cut off or overlapping, (3) layout and visual hierarchy improvements, (4) anything inconsistent between the views. Be specific: name the screen file and the control number, and suggest the fix.
```

## Computer (mouse and keyboard)

### The world (HUD)

#### The whole window -- [desktop/00-desktop-window.jpg](desktop/00-desktop-window.jpg)

The whole browser window on a computer: the game in its centred column, black bars either side.

Design notes: [The world screen (HUD) and the controls](DESIGN-NOTES.md#the-world-screen-hud-and-the-controls)

### Before the game

#### The login door -- [desktop/01-login-door.jpg](desktop/01-login-door.jpg) ([with numbered boxes](desktop/01-login-door.labels.jpg))

The first screen of the game: create a new character, or continue with a Login Key on a device that already has one.

Design notes: [The login door and your Login Key](DESIGN-NOTES.md#the-login-door-and-your-login-key)

Controls (numbers as in the .labels picture):

- 1. Continue (360x96)
- 2. Create Character (360x96)

#### Character creator -- [desktop/02-creator.jpg](desktop/02-creator.jpg) ([with numbered boxes](desktop/02-creator.labels.jpg))

Making a new character: the bro on the left, the Trait Picker on the right (a wide Bro type button over tabs for hair, hats, skin, eyes, eyewear, beard, clothes), the name field and ENTER BRO TOWN.

Design notes: [The character creator](DESIGN-NOTES.md#the-character-creator)

Controls (numbers as in the .labels picture):

- 1. field: Type a name (202x56) -- partly covered by button.bt-cc-btn "Generate a random name"
- 2. Generate a random name (50x50)
- 3. Randomize Bro (202x48)
- 4. Back to the look you started with (202x48)
- 5. Enter BroTown (216x56)
- 6. Back to the main menu (30x34)
- 7. Bro type (438x70)
- 8. Hair (143x71)
- 9. Hats (143x71)
- 10. Skin (143x71)
- 11. Eyes (143x71)
- 12. Eyewear (143x71)
- 13. Beard (143x71)
- 14. Shirt (143x71)
- 15. Pants (143x71)
- 16. Shoes (143x71)
- 17. Human (83x83)
- 18. Monkey (83x83)
- 19. Alien (83x83)

#### Creator: Bro type tab -- [desktop/03-creator-tab-species.jpg](desktop/03-creator-tab-species.jpg) ([with numbered boxes](desktop/03-creator-tab-species.labels.jpg))

The character creator with the "Bro type" tab of the Trait Picker open.

Design notes: [The character creator](DESIGN-NOTES.md#the-character-creator)

Controls (numbers as in the .labels picture):

- 1. field: Type a name (202x56) -- partly covered by button.bt-cc-btn "Generate a random name"
- 2. Generate a random name (50x50)
- 3. Randomize Bro (202x48)
- 4. Back to the look you started with (202x48)
- 5. Enter BroTown (216x56)
- 6. Back to the main menu (30x34)
- 7. Bro type (438x70)
- 8. Hair (143x71)
- 9. Hats (143x71)
- 10. Skin (143x71)
- 11. Eyes (143x71)
- 12. Eyewear (143x71)
- 13. Beard (143x71)
- 14. Shirt (143x71)
- 15. Pants (143x71)
- 16. Shoes (143x71)
- 17. Human (83x83)
- 18. Monkey (83x83)
- 19. Alien (83x83)

#### Creator: hair tab -- [desktop/04-creator-tab-hair.jpg](desktop/04-creator-tab-hair.jpg) ([with numbered boxes](desktop/04-creator-tab-hair.labels.jpg))

The character creator with the "hair" tab of the Trait Picker open.

Design notes: [The character creator](DESIGN-NOTES.md#the-character-creator)

Controls (numbers as in the .labels picture):

- 1. field: Type a name (202x56) -- partly covered by button.bt-cc-btn "Generate a random name"
- 2. Generate a random name (50x50)
- 3. Randomize Bro (202x48)
- 4. Back to the look you started with (202x48)
- 5. Enter BroTown (216x56)
- 6. Back to the main menu (30x34)
- 7. Bro type (438x70)
- 8. Hair (143x71)
- 9. Hats (143x71)
- 10. Skin (143x71)
- 11. Eyes (143x71)
- 12. Eyewear (143x71)
- 13. Beard (143x71)
- 14. Shirt (143x71)
- 15. Pants (143x71)
- 16. Shoes (143x71)
- 17. None (83x83)
- 18. Wavy (83x83)
- 19. Long (83x83)
- 20. Split Hair (83x83)
- 21. Dirty Blonde (83x83)
- 22. Slick Back Hair (83x83)
- 23. Afro (83x83)
- 24. Blonde Hair (83x83)
- 25. Flat Top (83x83)

#### Creator: hat tab -- [desktop/05-creator-tab-hat.jpg](desktop/05-creator-tab-hat.jpg) ([with numbered boxes](desktop/05-creator-tab-hat.labels.jpg))

The character creator with the "hat" tab of the Trait Picker open.

Design notes: [The character creator](DESIGN-NOTES.md#the-character-creator)

Controls (numbers as in the .labels picture):

- 1. field: Type a name (202x56) -- partly covered by button.bt-cc-btn "Generate a random name"
- 2. Generate a random name (50x50)
- 3. Randomize Bro (202x48)
- 4. Back to the look you started with (202x48)
- 5. Enter BroTown (216x56)
- 6. Back to the main menu (30x34)
- 7. Bro type (438x70)
- 8. Hair (143x71)
- 9. Hats (143x71)
- 10. Skin (143x71)
- 11. Eyes (143x71)
- 12. Eyewear (143x71)
- 13. Beard (143x71)
- 14. Shirt (143x71)
- 15. Pants (143x71)
- 16. Shoes (143x71)
- 17. None (83x83)
- 18. Old School Helmet (83x83)
- 19. Top Hat (83x83)
- 20. Purple Hat (83x83)
- 21. Beanie (83x83)
- 22. Red Cap (83x83)
- 23. Shark Hat (83x83)
- 24. Bandana (83x83)
- 25. Sombrero (83x83)
- 26. Bucket Hat (83x83)
- 27. Derby (83x83)
- 28. Crown (83x83)
- 29. Wizard Hat (83x83)
- 30. Mickey Ears (83x83)
- 31. Evil Crown (83x83)
- 32. Barbarian Helmet (83x83)
- 33. Army Helmet (83x83)
- 34. Axe On Head (83x83)
- 35. Golden Bucket (83x83)
- 36. Arabian Robe (83x83)
- 37. Headphones (83x83)
- 38. Devil Horns (83x83)
- 39. Cat Ears (83x83)
- 40. New Idea (83x83)

#### Creator: skin tab -- [desktop/06-creator-tab-skin.jpg](desktop/06-creator-tab-skin.jpg) ([with numbered boxes](desktop/06-creator-tab-skin.labels.jpg))

The character creator with the "skin" tab of the Trait Picker open.

Design notes: [The character creator](DESIGN-NOTES.md#the-character-creator)

Controls (numbers as in the .labels picture):

- 1. field: Type a name (202x56) -- partly covered by button.bt-cc-btn "Generate a random name"
- 2. Generate a random name (50x50)
- 3. Randomize Bro (202x48)
- 4. Back to the look you started with (202x48)
- 5. Enter BroTown (216x56)
- 6. Back to the main menu (30x34)
- 7. Bro type (438x70)
- 8. Hair (143x71)
- 9. Hats (143x71)
- 10. Skin (143x71)
- 11. Eyes (143x71)
- 12. Eyewear (143x71)
- 13. Beard (143x71)
- 14. Shirt (143x71)
- 15. Pants (143x71)
- 16. Shoes (143x71)
- 17. Original color (54x54)
- 18. Alabaster (54x54)
- 19. Porcelain (54x54)
- 20. Ivory (54x54)
- 21. Alien Cyan (54x54)
- 22. Rosy (54x54)
- 23. Pale (54x54)
- 24. Fair (54x54)
- 25. Sand (54x54)
- 26. Honey (54x54)
- 27. Tan (54x54)
- 28. Olive (54x54)
- 29. Brown (54x54)
- 30. Deep (54x54)
- 31. Ebony (54x54)
- 32. Monkey Brown (54x54)
- 33. Purple (54x54)
- 34. Yellow (54x54)
- 35. Red (54x54)
- 36. Orange (54x54)
- 37. Green (54x54)
- 38. Blue (54x54)
- 39. Pink (54x54)
- 40. Gray (54x54)
- 41. Charcoal (54x54)
- 42. Snow (54x54)
- 43. Tattoo your body or face (436x98)
- 44. Eraser, and open the editor (29x29)
- 45. Colour 1, and open the editor (29x29)
- 46. Colour 2, and open the editor (29x29)
- 47. Colour 3, and open the editor (29x29)
- 48. Colour 4, and open the editor (29x29)
- 49. Colour 5, and open the editor (29x29)
- 50. Colour 6, and open the editor (29x29)
- 51. Colour 7, and open the editor (29x29)
- 52. Colour 8, and open the editor (29x29)
- 53. Colour 9, and open the editor (29x29)
- 54. Colour 10, and open the editor (29x29)
- 55. Colour 11, and open the editor (29x29)
- 56. Colour 12, and open the editor (29x29)
- 57. Colour 13, and open the editor (29x29)
- 58. Colour 14, and open the editor (29x29)
- 59. Colour 15, and open the editor (29x29)
- 60. Brush 1 wide, and open the editor (137x34)
- 61. Brush 2 wide, and open the editor (137x34)
- 62. Brush 3 wide, and open the editor (137x34)

#### Creator: eyes tab -- [desktop/07-creator-tab-eyes.jpg](desktop/07-creator-tab-eyes.jpg) ([with numbered boxes](desktop/07-creator-tab-eyes.labels.jpg))

The character creator with the "eyes" tab of the Trait Picker open.

Design notes: [The character creator](DESIGN-NOTES.md#the-character-creator)

Controls (numbers as in the .labels picture):

- 1. field: Type a name (202x56) -- partly covered by button.bt-cc-btn "Generate a random name"
- 2. Generate a random name (50x50)
- 3. Randomize Bro (202x48)
- 4. Back to the look you started with (202x48)
- 5. Enter BroTown (216x56)
- 6. Back to the main menu (30x34)
- 7. Bro type (438x70)
- 8. Hair (143x71)
- 9. Hats (143x71)
- 10. Skin (143x71)
- 11. Eyes (143x71)
- 12. Eyewear (143x71)
- 13. Beard (143x71)
- 14. Shirt (143x71)
- 15. Pants (143x71)
- 16. Shoes (143x71)
- 17. Normal (83x83)
- 18. Sleepy Eyes (83x83)
- 19. One Eye (83x83)
- 20. Demon Eyes (83x83)
- 21. WTF Eyes (83x83)
- 22. Alien Eyes (83x83)
- 23. DEFAULT (112x29)
- 24. Brown (54x54)
- 25. Amber (54x54)
- 26. Green (54x54)
- 27. Blue (54x54)
- 28. Ice (54x54)
- 29. Violet (54x54)
- 30. Red (54x54)
- 31. White (54x54)

#### Creator: eyewear tab -- [desktop/08-creator-tab-eyewear.jpg](desktop/08-creator-tab-eyewear.jpg) ([with numbered boxes](desktop/08-creator-tab-eyewear.labels.jpg))

The character creator with the "eyewear" tab of the Trait Picker open.

Design notes: [The character creator](DESIGN-NOTES.md#the-character-creator)

Controls (numbers as in the .labels picture):

- 1. field: Type a name (202x56) -- partly covered by button.bt-cc-btn "Generate a random name"
- 2. Generate a random name (50x50)
- 3. Randomize Bro (202x48)
- 4. Back to the look you started with (202x48)
- 5. Enter BroTown (216x56)
- 6. Back to the main menu (30x34)
- 7. Bro type (438x70)
- 8. Hair (143x71)
- 9. Hats (143x71)
- 10. Skin (143x71)
- 11. Eyes (143x71)
- 12. Eyewear (143x71)
- 13. Beard (143x71)
- 14. Shirt (143x71)
- 15. Pants (143x71)
- 16. Shoes (143x71)
- 17. None (83x83)
- 18. 3D Glasses (83x83)
- 19. Goggles (83x83)
- 20. Laser Glasses (83x83)
- 21. Thug Life (83x83)
- 22. White Glass (83x83)
- 23. Golden Monocle (83x83)
- 24. Golden Glasses (83x83)
- 25. Eye Patch (83x83)

#### Creator: beard tab -- [desktop/09-creator-tab-beard.jpg](desktop/09-creator-tab-beard.jpg) ([with numbered boxes](desktop/09-creator-tab-beard.labels.jpg))

The character creator with the "beard" tab of the Trait Picker open.

Design notes: [The character creator](DESIGN-NOTES.md#the-character-creator)

Controls (numbers as in the .labels picture):

- 1. field: Type a name (202x56) -- partly covered by button.bt-cc-btn "Generate a random name"
- 2. Generate a random name (50x50)
- 3. Randomize Bro (202x48)
- 4. Back to the look you started with (202x48)
- 5. Enter BroTown (216x56)
- 6. Back to the main menu (30x34)
- 7. Bro type (438x70)
- 8. Hair (143x71)
- 9. Hats (143x71)
- 10. Skin (143x71)
- 11. Eyes (143x71)
- 12. Eyewear (143x71)
- 13. Beard (143x71)
- 14. Shirt (143x71)
- 15. Pants (143x71)
- 16. Shoes (143x71)
- 17. None (83x83)
- 18. Beard (83x83)

#### Creator: shirt tab -- [desktop/10-creator-tab-shirt.jpg](desktop/10-creator-tab-shirt.jpg) ([with numbered boxes](desktop/10-creator-tab-shirt.labels.jpg))

The character creator with the "shirt" tab of the Trait Picker open.

Design notes: [The character creator](DESIGN-NOTES.md#the-character-creator)

Controls (numbers as in the .labels picture):

- 1. field: Type a name (202x56) -- partly covered by button.bt-cc-btn "Generate a random name"
- 2. Generate a random name (50x50)
- 3. Randomize Bro (202x48)
- 4. Back to the look you started with (202x48)
- 5. Enter BroTown (216x56)
- 6. Back to the main menu (30x34)
- 7. Bro type (438x70)
- 8. Hair (143x71)
- 9. Hats (143x71)
- 10. Skin (143x71)
- 11. Eyes (143x71)
- 12. Eyewear (143x71)
- 13. Beard (143x71)
- 14. Shirt (143x71)
- 15. Pants (143x71)
- 16. Shoes (143x71)
- 17. None (83x83)
- 18. T-Shirt (83x83)
- 19. Pattern or draw on this shirt (436x98)
- 20. Eraser, and open the editor (29x29)
- 21. Colour 1, and open the editor (29x29)
- 22. Colour 2, and open the editor (29x29)
- 23. Colour 3, and open the editor (29x29)
- 24. Colour 4, and open the editor (29x29)
- 25. Colour 5, and open the editor (29x29)
- 26. Colour 6, and open the editor (29x29)
- 27. Colour 7, and open the editor (29x29)
- 28. Colour 8, and open the editor (29x29)
- 29. Colour 9, and open the editor (29x29)
- 30. Colour 10, and open the editor (29x29)
- 31. Colour 11, and open the editor (29x29)
- 32. Colour 12, and open the editor (29x29)
- 33. Colour 13, and open the editor (29x29)
- 34. Colour 14, and open the editor (29x29)
- 35. Colour 15, and open the editor (29x29)
- 36. Brush 1 wide, and open the editor (137x34)
- 37. Brush 2 wide, and open the editor (137x34)
- 38. Brush 3 wide, and open the editor (137x34)

#### Creator: pants tab -- [desktop/11-creator-tab-pants.jpg](desktop/11-creator-tab-pants.jpg) ([with numbered boxes](desktop/11-creator-tab-pants.labels.jpg))

The character creator with the "pants" tab of the Trait Picker open.

Design notes: [The character creator](DESIGN-NOTES.md#the-character-creator)

Controls (numbers as in the .labels picture):

- 1. field: Type a name (202x56) -- partly covered by button.bt-cc-btn "Generate a random name"
- 2. Generate a random name (50x50)
- 3. Randomize Bro (202x48)
- 4. Back to the look you started with (202x48)
- 5. Enter BroTown (216x56)
- 6. Back to the main menu (30x34)
- 7. Bro type (438x70)
- 8. Hair (143x71)
- 9. Hats (143x71)
- 10. Skin (143x71)
- 11. Eyes (143x71)
- 12. Eyewear (143x71)
- 13. Beard (143x71)
- 14. Shirt (143x71)
- 15. Pants (143x71)
- 16. Shoes (143x71)
- 17. Original color (83x83)
- 18. Black (83x83)
- 19. Gray (83x83)
- 20. White (83x83)
- 21. Brown (83x83)
- 22. Red (83x83)
- 23. Orange (83x83)
- 24. Yellow (83x83)
- 25. Green (83x83)
- 26. Teal (83x83)
- 27. Blue (83x83)
- 28. Navy (83x83)
- 29. Pattern or draw on these pants (436x98)
- 30. Eraser, and open the editor (29x29)
- 31. Colour 1, and open the editor (29x29)
- 32. Colour 2, and open the editor (29x29)
- 33. Colour 3, and open the editor (29x29)
- 34. Colour 4, and open the editor (29x29)
- 35. Colour 5, and open the editor (29x29)
- 36. Colour 6, and open the editor (29x29)
- 37. Colour 7, and open the editor (29x29)
- 38. Colour 8, and open the editor (29x29)
- 39. Colour 9, and open the editor (29x29)
- 40. Colour 10, and open the editor (29x29)
- 41. Colour 11, and open the editor (29x29)
- 42. Colour 12, and open the editor (29x29)
- 43. Colour 13, and open the editor (29x29)
- 44. Colour 14, and open the editor (29x29)
- 45. Colour 15, and open the editor (29x29)
- 46. Brush 1 wide, and open the editor (137x34)
- 47. Brush 2 wide, and open the editor (137x34)
- 48. Brush 3 wide, and open the editor (137x34)

#### Creator: shoes tab -- [desktop/12-creator-tab-shoes.jpg](desktop/12-creator-tab-shoes.jpg) ([with numbered boxes](desktop/12-creator-tab-shoes.labels.jpg))

The character creator with the "shoes" tab of the Trait Picker open.

Design notes: [The character creator](DESIGN-NOTES.md#the-character-creator)

Controls (numbers as in the .labels picture):

- 1. field: Type a name (202x56) -- partly covered by button.bt-cc-btn "Generate a random name"
- 2. Generate a random name (50x50)
- 3. Randomize Bro (202x48)
- 4. Back to the look you started with (202x48)
- 5. Enter BroTown (216x56)
- 6. Back to the main menu (30x34)
- 7. Bro type (438x70)
- 8. Hair (143x71)
- 9. Hats (143x71)
- 10. Skin (143x71)
- 11. Eyes (143x71)
- 12. Eyewear (143x71)
- 13. Beard (143x71)
- 14. Shirt (143x71)
- 15. Pants (143x71)
- 16. Shoes (143x71)
- 17. Original color (83x83)
- 18. Black (83x83)
- 19. Brown (83x83)
- 20. Tan (83x83)
- 21. White (83x83)
- 22. Gray (83x83)
- 23. Red (83x83)
- 24. Blue (83x83)
- 25. Pattern these shoes (436x123)
- 26. Plain (79x80)
- 27. Stripes (80x80)
- 28. Bands (80x80)
- 29. Checks (80x80)
- 30. Diagonal (79x80)

#### Creator: the drawing editor -- [desktop/13-creator-paint.jpg](desktop/13-creator-paint.jpg) ([with numbered boxes](desktop/13-creator-paint.labels.jpg))

The editor the creator opens to draw on the character -- here a tattoo, from the Skin tab (the Shirt and Pants tabs open it for a worn shirt or trousers): canvas, brushes, colours, Done.

Design notes: [The character creator](DESIGN-NOTES.md#the-character-creator)

Controls (numbers as in the .labels picture):

- 1. field: Type a name (202x56) -- covered by div.bt-modal-scrim "Draw your tattoo"
- 2. Generate a random name (50x50) -- covered by button.bt-paint-size.bt-paint-size--on "Brush 1 wide"
- 3. Randomize Bro (202x48) -- covered by div.bt-modal-scrim "Draw your tattoo"
- 4. Back to the look you started with (202x48) -- covered by div.bt-modal-scrim "Draw your tattoo"
- 5. Enter BroTown (216x56) -- covered by div.bt-modal-scrim "Draw your tattoo"
- 6. Back to the main menu (30x34) -- covered by div.bt-modal-scrim "Draw your tattoo"
- 7. Bro type (438x70) -- covered by h2.bt-paint-title "TATTOOS"
- 8. Hair (143x71) -- covered by canvas.bt-bodyink-cv "Your character — draw straight"
- 9. Hats (143x71) -- covered by canvas.bt-bodyink-cv "Your character — draw straight"
- 10. Skin (143x71) -- partly covered by div.bt-paint "TATTOOS Front • Chest + Arms C"
- 11. Eyes (143x71) -- covered by canvas.bt-bodyink-cv "Your character — draw straight"
- 12. Eyewear (143x71) -- covered by canvas.bt-bodyink-cv "Your character — draw straight"
- 13. Beard (143x71) -- partly covered by div.bt-paint "TATTOOS Front • Chest + Arms C"
- 14. Shirt (143x71) -- covered by canvas.bt-bodyink-cv "Your character — draw straight"
- 15. Pants (143x71) -- covered by canvas.bt-bodyink-cv "Your character — draw straight"
- 16. Shoes (143x71) -- partly covered by div.bt-paint "TATTOOS Front • Chest + Arms C"
- 17. Original color (54x54) -- covered by div.bt-paint-note "Draw on the chest or the arms."
- 18. Alabaster (54x54) -- covered by button.bt-paint-size "Drag to move the view"
- 19. Porcelain (54x54) -- covered by button.bt-paint-size "Zoom out"
- 20. Ivory (54x54) -- covered by button.bt-paint-size "Zoom in"
- 21. Alien Cyan (54x54) -- covered by div.bt-bodyink-bar "− + 100%"
- 22. Rosy (54x54) -- covered by div.bt-modal-scrim "Draw your tattoo"
- 23. Pale (54x54)
- 24. Fair (54x54) -- covered by div.bt-paint-note "Draw on the chest or the arms."
- 25. Sand (54x54) -- covered by div.bt-paint "TATTOOS Front • Chest + Arms C"
- 26. Honey (54x54) -- covered by div.bt-paint "TATTOOS Front • Chest + Arms C"
- 27. Tan (54x54) -- covered by div.bt-paint "TATTOOS Front • Chest + Arms C"
- 28. Olive (54x54) -- covered by div.bt-paint "TATTOOS Front • Chest + Arms C"
- 29. Brown (54x54) -- covered by div.bt-modal-scrim "Draw your tattoo"
- 30. Deep (54x54)
- 31. Ebony (54x54) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 32. Monkey Brown (54x54) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 33. Purple (54x54) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 34. Yellow (54x54) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 35. Red (54x54) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 36. Orange (54x54) -- covered by div.bt-modal-scrim "Draw your tattoo"
- 37. Green (54x54)
- 38. Blue (54x54) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 39. Pink (54x54) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 40. Gray (54x54) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 41. Charcoal (54x54) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 42. Snow (54x54) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 43. Tattoo your body or face (436x98) -- covered by button "Colour 6"
- 44. Eraser, and open the editor (29x29) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 45. Colour 1, and open the editor (29x29) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 46. Colour 2, and open the editor (29x29) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 47. Colour 3, and open the editor (29x29) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 48. Colour 4, and open the editor (29x29) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 49. Colour 5, and open the editor (29x29) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 50. Colour 6, and open the editor (29x29) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 51. Colour 7, and open the editor (29x29) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 52. Colour 8, and open the editor (29x29) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 53. Colour 9, and open the editor (29x29) -- covered by div.bt-modal-scrim "Draw your tattoo"
- 54. Colour 10, and open the editor (29x29)
- 55. Colour 11, and open the editor (29x29)
- 56. Colour 12, and open the editor (29x29) -- covered by button.bt-cc-tab "Nothing to redo"
- 57. Colour 13, and open the editor (29x29) -- covered by button.bt-cc-tab "Nothing to redo"
- 58. Colour 14, and open the editor (29x29) -- covered by button.bt-cc-tab "Nothing to redo"
- 59. Colour 15, and open the editor (29x29) -- covered by button.bt-cc-tab "Erase the whole tattoo"
- 60. Brush 1 wide, and open the editor (137x34) -- covered by div.bt-modal-scrim "Draw your tattoo"
- 61. Brush 2 wide, and open the editor (137x34) -- covered by div.bt-modal-scrim "Draw your tattoo"
- 62. Brush 3 wide, and open the editor (137x34) -- partly covered by div.bt-modal-scrim "Draw your tattoo"
- 63. Edit Face (front) (56x52)
- 64. Edit Chest + Arms (front) (72x65)
- 65. Turn round to the back (44x44)
- 66. Choose a ready-made design for your tattoo (158x34)
- 67. Drag to move the view (48x44)
- 68. Zoom out (48x44)
- 69. Zoom in (48x44)
- 70. The whole area, at the zoom this opened on (48x44)
- 71. Draw freehand (57x44)
- 72. Drag for a straight line (57x44)
- 73. Drag for a box outline (57x44)
- 74. Drag for a circle outline (57x44)
- 75. Click an area to flood it — with the eraser chosen, to clear (57x44)
- 76. Pick a letter, then click to place it (57x44)
- 77. Click something you already drew to pick it up — recolour, r (57x44)
- 78. Brush 1 wide (116x44)
- 79. Brush 2 wide (116x44)
- 80. Brush 3 wide (116x44)
- 81. Mirror: paint both halves at once (62x44)
- 82. Eraser (49x49)
- 83. Colour 1 (49x49)
- 84. Colour 2 (49x49)
- 85. Colour 3 (49x49)
- 86. Colour 4 (49x49)
- 87. Colour 5 (49x49)
- 88. Colour 6 (49x49)
- 89. Colour 7 (49x49)
- 90. Colour 8 (49x49)
- 91. Colour 9 (49x49)
- 92. Colour 10 (49x49)
- 93. Colour 11 (49x49)
- 94. Colour 12 (49x49)
- 95. Colour 13 (49x49)
- 96. Colour 14 (49x49)
- 97. Colour 15 (49x49)
- 98. Erase the whole tattoo (100x38)
- 99. Done (100x38)

#### Creator: two designs on the pants -- [desktop/14-creator-paint-designs.jpg](desktop/14-creator-paint-designs.jpg) ([with numbered boxes](desktop/14-creator-paint-designs.labels.jpg))

The Pants editor with two ready-made Flame designs placed on the trousers, the second still held: Keep shape, Copy, Place and Cancel in the Select row; the layer row (To back, Back, Forward, To front, Delete) says "Layer 2 of 2 · design".

Design notes: [The character creator](DESIGN-NOTES.md#the-character-creator)

Controls (numbers as in the .labels picture):

- 1. field: Type a name (202x56) -- covered by div.bt-modal-scrim "Draw your pants"
- 2. Generate a random name (50x50) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 3. Randomize Bro (202x48) -- covered by div.bt-modal-scrim "Draw your pants"
- 4. Back to the look you started with (202x48) -- covered by div.bt-modal-scrim "Draw your pants"
- 5. Enter BroTown (216x56) -- covered by div.bt-modal-scrim "Draw your pants"
- 6. Back to the main menu (30x34) -- covered by div.bt-modal-scrim "Draw your pants"
- 7. Bro type (438x70) -- covered by div.bt-paint-head "PANTS DESIGN Pattern Drawing"
- 8. Hair (143x71) -- covered by canvas.bt-bodyink-cv "Your character — draw straight"
- 9. Hats (143x71) -- covered by canvas.bt-bodyink-cv "Your character — draw straight"
- 10. Skin (143x71) -- partly covered by div.bt-paint "PANTS DESIGN Pattern Drawing F"
- 11. Eyes (143x71) -- covered by canvas.bt-bodyink-cv "Your character — draw straight"
- 12. Eyewear (143x71) -- covered by canvas.bt-bodyink-cv "Your character — draw straight"
- 13. Beard (143x71) -- partly covered by div.bt-paint "PANTS DESIGN Pattern Drawing F"
- 14. Shirt (143x71) -- covered by canvas.bt-bodyink-cv "Your character — draw straight"
- 15. Pants (143x71) -- covered by canvas.bt-bodyink-cv "Your character — draw straight"
- 16. Shoes (143x71) -- partly covered by div.bt-paint "PANTS DESIGN Pattern Drawing F"
- 17. Original color (83x83) -- covered by button.bt-paint-size "Drag to move the view"
- 18. Black (83x83) -- covered by button.bt-paint-size "Zoom in"
- 19. Gray (83x83) -- covered by button.bt-paint-size[data-zoom-pct=100] "The whole area, at the zoom th"
- 20. White (83x83) -- partly covered by div.bt-modal-scrim "Draw your pants"
- 21. Brown (83x83) -- covered by button.bt-paint-tool "Drag for a circle outline"
- 22. Red (83x83) -- covered by svg.bt-paint-tool-icon
- 23. Orange (83x83) -- covered by button.bt-paint-tool.bt-paint-tool--on "Click something you already dr"
- 24. Yellow (83x83) -- partly covered by div.bt-modal-scrim "Draw your pants"
- 25. Green (83x83) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 26. Teal (83x83) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 27. Blue (83x83) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 28. Navy (83x83) -- partly covered by div.bt-modal-scrim "Draw your pants"
- 29. Pattern or draw on these pants (436x98) -- covered by button "Colour 6"
- 30. Eraser, and open the editor (29x29) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 31. Colour 1, and open the editor (29x29) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 32. Colour 2, and open the editor (29x29) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 33. Colour 3, and open the editor (29x29) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 34. Colour 4, and open the editor (29x29) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 35. Colour 5, and open the editor (29x29) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 36. Colour 6, and open the editor (29x29) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 37. Colour 7, and open the editor (29x29) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 38. Colour 8, and open the editor (29x29) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 39. Colour 9, and open the editor (29x29) -- covered by div.bt-modal-scrim "Draw your pants"
- 40. Colour 10, and open the editor (29x29)
- 41. Colour 11, and open the editor (29x29)
- 42. Colour 12, and open the editor (29x29) -- covered by button.bt-cc-tab "Nothing to redo"
- 43. Colour 13, and open the editor (29x29) -- covered by button.bt-cc-tab "Nothing to redo"
- 44. Colour 14, and open the editor (29x29) -- covered by button.bt-cc-tab "Nothing to redo"
- 45. Colour 15, and open the editor (29x29) -- covered by button.bt-cc-tab "Erase the whole pants"
- 46. Brush 1 wide, and open the editor (137x34) -- covered by div.bt-modal-scrim "Draw your pants"
- 47. Brush 2 wide, and open the editor (137x34) -- covered by div.bt-modal-scrim "Draw your pants"
- 48. Brush 3 wide, and open the editor (137x34) -- partly covered by div.bt-modal-scrim "Draw your pants"
- 49. Pattern (209x34)
- 50. Drawing (209x34)
- 51. Edit Pants (front) (75x106)
- 52. Turn round to the back (44x44)
- 53. Choose a ready-made design for your pants (158x34)
- 54. Drag to move the view (48x44)
- 55. Zoom out (48x44)
- 56. Zoom in (48x44)
- 57. The whole area, at the zoom this opened on (48x44)
- 58. Draw freehand (57x44)
- 59. Drag for a straight line (57x44)
- 60. Drag for a box outline (57x44)
- 61. Drag for a circle outline (57x44)
- 62. Click an area to flood it — with the eraser chosen, to clear (57x44)
- 63. Pick a letter, then click to place it (57x44)
- 64. Click something you already drew to pick it up — recolour, r (57x44)
- 65. Keeping the proportions you drew — click to size width and h (85x44)
- 66. Make a copy of this one beside it, and hold the copy (85x44)
- 67. Finished with this one (85x44)
- 68. Throw this one away (85x44)
- 69. Mirror: paint both halves at once (62x44)
- 70. Send it behind everything else (81x38)
- 71. One step further back (81x38)
- 72. Take this one off the drawing (81x38)
- 73. Eraser (49x49)
- 74. Colour 1 (49x49)
- 75. Colour 2 (49x49)
- 76. Colour 3 (49x49)
- 77. Colour 4 (49x49)
- 78. Colour 5 (49x49)
- 79. Colour 6 (49x49)
- 80. Colour 7 (49x49)
- 81. Colour 8 (49x49)
- 82. Colour 9 (49x49)
- 83. Colour 10 (49x49)
- 84. Colour 11 (49x49)
- 85. Colour 12 (49x49)
- 86. Colour 13 (49x49)
- 87. Colour 14 (49x49)
- 88. Colour 15 (49x49)
- 89. Undo the last thing you did (100x38)
- 90. Erase the whole pants (100x38)
- 91. Done (100x38)

### Arriving in BroTown

#### Welcome, first seconds in the world -- [desktop/15-welcome.jpg](desktop/15-welcome.jpg) ([with numbered boxes](desktop/15-welcome.labels.jpg))

A brand-new character just arrived in BroTown: the welcome plate (with Skip tutorial) over the world with the dashboard folded.  The review then plays on as a player who pressed Skip tutorial, so no tutorial coach card is in the screens after this one.

Design notes: [Arriving in BroTown](DESIGN-NOTES.md#arriving-in-brotown)

Controls (numbers as in the .labels picture):

- 1. Skip tutorial (118x40)
- 2. Reviewer, level 1: open Bro (209x72)
- 3. Ride the skateboard (48x48)
- 4. Weapon in hand: Fists (40x40)
- 5. No bow yet (40x40)
- 6. No staff yet (40x40)
- 7. Hide the keyboard controls (H) (252x22)
- 8. More keys (49x17)
- 9. Minimize dashboard (56x44)
- 10. Bro (126x44)
- 11. Points (124x44)
- 12. Quests (124x44)
- 13. Leaderboards (124x44)
- 14. Codex (124x44)
- 15. More (124x44)
- 16. Filter: All Items (101x32)
- 17. 2,550 coins (34x32)
- 18. Iron Greaves (44x44)
- 19. Copper Greaves (44x44)
- 20. Iron Torso (44x44)
- 21. Copper Torso (44x44)
- 22. meal_garden_stew (44x44)
- 23. bar_copper (44x44)
- 24. fish_minnow (44x44)
- 25. ore_copper_ore (44x44)
- 26. wood_pine_log (44x44)
- 27. Info (130x18)
- 28. Skills (130x18)
- 29. Sword, level 1: its stats and points (87x37)
- 30. Bow, level 1: its stats and points (87x37)
- 31. Staff, level 1: its stats and points (87x37)
- 32. Sword, empty (44x44)
- 33. Bow, empty (44x44)
- 34. Staff, empty (44x44)
- 35. Chest, empty (44x44)
- 36. Legs, empty (44x44)
- 37. Cape, empty (44x44)
- 38. Shield, empty (44x44)
- 39. Amulet, empty (44x44)
- 40. Gem, empty (44x44)
- 41. Pet: No pet (138x19)
- 42. Open the world map (178x178)
- 43. Alerts: 11 new (40x40)

### The world (HUD)

#### BroTown, nothing open -- [desktop/16-hud.jpg](desktop/16-hud.jpg) ([with numbered boxes](desktop/16-hud.labels.jpg))

The resting game screen in the town square, as a player has it (v2.3.6920 on: no top bar): at the top left your round portrait in its steel frame with the HP, MP and energy bars running out to its right (a tap on the portrait opens Bro; your name and level are the plate under your bro); at the top right the minimap with its name plate ("BroTown", "safe") and the alerts bell under it with its count; the townsfolk with their name plates and quest marks; the controls (the stick, the weapon slots, the jump and attack buttons); and the dashboard band at the foot: its button row (the fold chip, Bro, Points, Quests, Ranks, Codex, More) and, unfolded, the Bro tab at rest (the bag and your gold at the left, your bro with Info and Skills in the middle, the nine worn slots and the pet bar at the right).

Design notes: [The world screen (HUD) and the controls](DESIGN-NOTES.md#the-world-screen-hud-and-the-controls)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Weapon in hand: Fists (40x40)
- 4. No bow yet (40x40)
- 5. No staff yet (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. Expand dashboard (56x44)
- 8. Bro (126x44)
- 9. Points (124x44)
- 10. Quests (124x44)
- 11. Leaderboards (124x44)
- 12. Codex (124x44)
- 13. More (124x44)
- 14. Open the world map (178x178)
- 15. Alerts: 11 new (40x40)

#### No man's land on the minimap -- [desktop/25-hud-pvp.jpg](desktop/25-hud-pvp.jpg) ([with numbered boxes](desktop/25-hud-pvp.labels.jpg))

In No man's land the minimap's name plate says "No man's land 1" in red under the land's name. Nothing is said or played on the way in; the plate and the red line along the band show it, and a tap on the plate says who can attack you.

Design notes: [Where you are and whether you're safe (the minimap's plate), and the player frame (gone)](DESIGN-NOTES.md#where-you-are-and-whether-youre-safe-the-minimaps-plate-and-the-player-frame-gone)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Weapon in hand: Fists (40x40)
- 4. No bow yet (40x40)
- 5. No staff yet (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. Expand dashboard (56x44)
- 8. Bro (126x44)
- 9. Points (124x44)
- 10. Quests (124x44)
- 11. Leaderboards (124x44)
- 12. Codex (124x44)
- 13. More (124x44)
- 14. Open the world map (178x178)
- 15. Alerts: 11 new (40x40)
- 16. No man's land 1: players can attack you here. Click for what (170x39)

#### The minimap plate's window (No man's land) -- [desktop/26-nml-popup.jpg](desktop/26-nml-popup.jpg) ([with numbered boxes](desktop/26-nml-popup.labels.jpg))

A tap on the minimap's name plate in No man's land: who can attack you here and exactly what a player kill would take ("your 2,550 gold and the 12 things in your bag"), the Bank to keep things safe, then the rules.

Design notes: [Where you are and whether you're safe (the minimap's plate), and the player frame (gone)](DESIGN-NOTES.md#where-you-are-and-whether-youre-safe-the-minimaps-plate-and-the-player-frame-gone)

Controls (numbers as in the .labels picture):

- 1. Close (30x30)
- 2. Got it (290x38)
- 3. Alerts: 11 new (40x40)
- 4. No man's land 1: players can attack you here. Click for what (170x39)

#### Outlaw, on the minimap -- [desktop/27-hud-outlaw.jpg](desktop/27-hud-outlaw.jpg) ([with numbered boxes](desktop/27-hud-outlaw.labels.jpg))

While you carry the red skull (you attacked a player first) the minimap's name plate says "Outlaw · 18 min" in red; a tap on it says the minutes left and that a player kill now takes everything, worn gear too.

Design notes: [Where you are and whether you're safe (the minimap's plate), and the player frame (gone)](DESIGN-NOTES.md#where-you-are-and-whether-youre-safe-the-minimaps-plate-and-the-player-frame-gone)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Weapon in hand: Fists (40x40)
- 4. No bow yet (40x40)
- 5. No staff yet (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. Expand dashboard (56x44)
- 8. Bro (126x44)
- 9. Points (124x44)
- 10. Quests (124x44)
- 11. Leaderboards (124x44)
- 12. Codex (124x44)
- 13. More (124x44)
- 14. Open the world map (178x178)
- 15. Alerts: 11 new (40x40)
- 16. Outlaw: you attacked a player first, 18 minutes left. Click  (170x39)

#### BroTown, dashboard band open -- [desktop/28-hud-band.jpg](desktop/28-hud-band.jpg) ([with numbered boxes](desktop/28-hud-band.labels.jpg))

The same screen with the dashboard band unfolded: the bag, what you have equipped and your combat skills at a glance (since v2.3.4152 the same band on every screen, sideways and on a computer too, its slots counted from the room it has).

Design notes: [The world screen (HUD) and the controls](DESIGN-NOTES.md#the-world-screen-hud-and-the-controls), [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Weapon in hand: Fists (40x40)
- 4. No bow yet (40x40)
- 5. No staff yet (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Minimize dashboard (56x44)
- 9. Bro (126x44)
- 10. Points (124x44)
- 11. Quests (124x44)
- 12. Leaderboards (124x44)
- 13. Codex (124x44)
- 14. More (124x44)
- 15. Filter: All Items (101x32)
- 16. 2,550 coins (34x32)
- 17. Iron Greaves (44x44)
- 18. Copper Greaves (44x44)
- 19. Iron Torso (44x44)
- 20. Copper Torso (44x44)
- 21. meal_garden_stew (44x44)
- 22. bar_copper (44x44)
- 23. fish_minnow (44x44)
- 24. ore_copper_ore (44x44)
- 25. wood_pine_log (44x44)
- 26. Info (130x18)
- 27. Skills (130x18)
- 28. Sword, level 1: its stats and points (87x37)
- 29. Bow, level 1: its stats and points (87x37)
- 30. Staff, level 1: its stats and points (87x37)
- 31. Sword, empty (44x44)
- 32. Bow, empty (44x44)
- 33. Staff, empty (44x44)
- 34. Chest, empty (44x44)
- 35. Legs, empty (44x44)
- 36. Cape, empty (44x44)
- 37. Shield, empty (44x44)
- 38. Amulet, empty (44x44)
- 39. Gem, empty (44x44)
- 40. Pet: No pet (138x19)
- 41. Open the world map (178x178)
- 42. Alerts: 11 new (40x40)

#### BroTown, dashboard closed -- [desktop/29-hud-folded.jpg](desktop/29-hud-folded.jpg) ([with numbered boxes](desktop/29-hud-folded.labels.jpg))

The same screen with the dashboard closed: on every screen (upright, sideways, a computer) the band folds to its button row and the world takes the room; OPEN, or I on a computer, brings it back. (The old side column, ?oneband=0, folds to a strip at the edge.)

Design notes: [The world screen (HUD) and the controls](DESIGN-NOTES.md#the-world-screen-hud-and-the-controls)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Weapon in hand: Fists (40x40)
- 4. No bow yet (40x40)
- 5. No staff yet (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. Expand dashboard (56x44)
- 8. Bro (126x44)
- 9. Points (124x44)
- 10. Quests (124x44)
- 11. Leaderboards (124x44)
- 12. Codex (124x44)
- 13. More (124x44)
- 14. Open the world map (178x178)
- 15. Alerts: 11 new (40x40)

#### The weapon pill: three weapons, the bow in hand -- [desktop/31-hud-weapons.jpg](desktop/31-hud-weapons.jpg) ([with numbered boxes](desktop/31-hud-weapons.labels.jpg))

The weapon pill centred at the foot of the world (the owner: "Put it centered bottom of screen area"): sword, bow and staff in three wells, the one in hand ringed in glowing gold in colour, the others grey. A tap or click on a grey well takes that weapon; on a computer the wells wear 1, 2 and 3.

Design notes: [The world screen (HUD) and the controls](DESIGN-NOTES.md#the-world-screen-hud-and-the-controls)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. Expand dashboard (56x44)
- 8. Bro (126x44)
- 9. Points (124x44)
- 10. Quests (124x44)
- 11. Leaderboards (124x44)
- 12. Codex (124x44)
- 13. More (124x44)
- 14. Open the world map (178x178)
- 15. Alerts: 11 new (40x40)

#### Next to Mayor Bro -- [desktop/32-near-mayor.jpg](desktop/32-near-mayor.jpg) ([with numbered boxes](desktop/32-near-mayor.labels.jpg))

Walking up to a character with a quest to give: the ! badge over his head and the name plates.  A step closer and his dialogue opens by itself (a tap on him, or E on a computer, opens it too).

Design notes: [Townsfolk, quest badges and the keepers](DESIGN-NOTES.md#townsfolk-quest-badges-and-the-keepers)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. Expand dashboard (56x44)
- 8. Bro (126x44)
- 9. Points (124x44)
- 10. Quests (124x44)
- 11. Leaderboards (124x44)
- 12. Codex (124x44)
- 13. More (124x44)
- 14. Open the world map (178x178)
- 15. Alerts: 11 new (40x40)

### Talking to characters

#### Mayor Bro talking -- [desktop/33-mayor-dialogue.jpg](desktop/33-mayor-dialogue.jpg) ([with numbered boxes](desktop/33-mayor-dialogue.labels.jpg))

Mayor Bro's dialogue: his portrait, his lines, and Next.  This is how every quest giver talks.

Design notes: [Talking to characters and taking quests](DESIGN-NOTES.md#talking-to-characters-and-taking-quests)

Controls (numbers as in the .labels picture):

- 1. See the quest (164x40)

#### A quest offered -- [desktop/34-quest-offer.jpg](desktop/34-quest-offer.jpg) ([with numbered boxes](desktop/34-quest-offer.labels.jpg))

The quest offer at the end of the dialogue: what the quest asks, its rewards, Accept.

Design notes: [Talking to characters and taking quests](DESIGN-NOTES.md#talking-to-characters-and-taking-quests)

Controls (numbers as in the .labels picture):

- 1. Accept Quest (326x64)
- 2. Not now (326x40)

#### Quest accepted -- [desktop/35-quest-accepted.jpg](desktop/35-quest-accepted.jpg) ([with numbered boxes](desktop/35-quest-accepted.labels.jpg))

After Accept: the QUEST ACCEPTED banner, and the quest pinned on screen with its objective.

Design notes: [Talking to characters and taking quests](DESIGN-NOTES.md#talking-to-characters-and-taking-quests)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. Expand dashboard (56x44)
- 8. Bro (126x44)
- 9. Points (124x44)
- 10. Quests (124x44)
- 11. Leaderboards (124x44)
- 12. Codex (124x44)
- 13. More (124x44)
- 14. Open the world map (178x178)
- 15. Alerts: 11 new (40x40)

#### The big arrow, the first weapon -- [desktop/36-guide-arrow.jpg](desktop/36-guide-arrow.jpg) ([with numbered boxes](desktop/36-guide-arrow.labels.jpg))

Just after the first quest hands over the sword and shield: a big gold arrow points at where to go to wear them (the fold handle, the Gear button or the weapon's tile), with a short line beside it.

Design notes: [Talking to characters and taking quests](DESIGN-NOTES.md#talking-to-characters-and-taking-quests)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. Expand dashboard (56x44)
- 8. Bro (126x44)
- 9. Points (124x44)
- 10. Quests (124x44)
- 11. Leaderboards (124x44)
- 12. Codex (124x44)
- 13. More (124x44)
- 14. Open the world map (178x178)
- 15. Alerts: 11 new (40x40)

#### A quest's tasks done: the card -- [desktop/37-quest-ready-card.jpg](desktop/37-quest-ready-card.jpg) ([with numbered boxes](desktop/37-quest-ready-card.labels.jpg))

The moment every task of a quest is done (the owner, 2026-12-02: "quest completion messages appear briefly on the screen then disappear and it's not effective"): a card at the top of the screen for 8 s, "QUEST COMPLETE", the quest's name and "Return to <giver>" beside the giver's face, while the Quests button flashes (sideways at rest the chip that opens the dashboard); a tap puts it away. The two gold words over your bro's head stay. ?questdone=0: the words alone, as before.

Design notes: [A quest's tasks done: the card that stays, and the Quests button flashing (v2.3.6953, card OG part 33)](DESIGN-NOTES.md#a-quests-tasks-done-the-card-that-stays-and-the-quests-button-flashing-v236953-card-og-part-33)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. Expand dashboard (56x44)
- 8. Bro (126x44)
- 9. Points (124x44)
- 10. Quests (124x44)
- 11. Leaderboards (124x44)
- 12. Codex (124x44)
- 13. More (124x44)
- 14. Open the world map (178x178)
- 15. Alerts: 12 new (40x40)

### Dashboard

#### Bro: the Overview -- [desktop/38-dash-bro.jpg](desktop/38-dash-bro.jpg) ([with numbered boxes](desktop/38-dash-bro.labels.jpg))

The Bro tab opens on its Overview, a showcase of your character with no scroll: three page marks (Overview lit, Combat, Progress); your portrait, name, title ("No title equipped") and "LV N" (no XP bar), a gold "N points" chip while points wait; Combat overview (DPS, Damage, Defense of the weapon in hand, Gear worn n/6; a tap: Details); Weapon mastery (Sword, Bow, Staff with their levels, "Equipped" on the one in hand; a tap: its combat stats); and one Your progress row (achievements n/33, lifetime kills, achievement points; a tap: Progress). 600 px and wider the three pages stand side by side.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [Bro: your pages, the Points window and Equipment](DESIGN-NOTES.md#bro-your-pages-the-points-window-and-equipment)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. No title. Choose one (56x14) -- small for a mouse: 56x14 px
- 9. Gear worn 2/6 (90x24)
- 10. Combat stats: details (174x68)
- 11. Sword mastery, level 1: show its combat stats (56x113)
- 12. Bow mastery, level 1: show its combat stats (56x113)
- 13. Staff mastery, level 1: show its combat stats (56x113)
- 14. Sword Lv 1 (63x57)
- 15. Bow Lv 1 (63x57)
- 16. Staff Lv 1 (63x57)
- 17. Survival (67x57)
- 18. Damage 2 (67x55)
- 19. DPS 4.1 (67x55)
- 20. Attack speed 2.02 /s (67x55)
- 21. Range 9.4 (67x55)
- 22. Crit chance 1.0% (67x55)
- 23. Crit damage +0% (67x55)
- 24. Special damage +0% (67x55)
- 25. Element power +0 (67x55)
- 26. Achievements 0 of 33, lifetime kills 0, achievement points 0 (273x41)
- 27. Life Skills: Total level 10 (135x33)
- 28. Titles: 0 unlocked (135x33)
- 29. Homestead: Nothing ready (135x33)
- 30. Pet: No pet (135x33)
- 31. Party: No party (135x33)
- 32. Points: All spent (135x33)
- 33. Achievements: 0 of 33 (135x33)
- 34. Equipment: 2 of 6 worn (135x33)
- 35. Close (56x44)
- 36. Bro (124x44)
- 37. Points (124x44)
- 38. Quests (124x44)
- 39. Leaderboards (124x44)
- 40. Codex (124x44)
- 41. More (124x44)
- 42. Open the world map (178x178)
- 43. Alerts: 12 new (40x40)

#### Bro: Combat stats -- [desktop/39-dash-bro-combat.jpg](desktop/39-dash-bro-combat.jpg) ([with numbered boxes](desktop/39-dash-bro-combat.labels.jpg))

The Combat page, from the Overview's Details: "‹ Overview" (the back chip) and the page marks, the Sword | Bow | Staff picker on the weapon in hand, then all thirteen stats at once in small cells, the label over its number: Offense (Damage, DPS, Attack speed, Range, Crit chance, Crit damage, Special damage, Element power, with the weapon's XP or "No sword equipped" beside the heading), Survivability (Defense, Armor, Dodge, Resist) and Mobility (Move speed). A cell is a tap to its explainer.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [Bro: your pages, the Points window and Equipment](DESIGN-NOTES.md#bro-your-pages-the-points-window-and-equipment)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. No title. Choose one (56x14) -- small for a mouse: 56x14 px
- 9. Gear worn 2/6 (90x24)
- 10. Combat stats: details (174x68)
- 11. Sword mastery, level 1: show its combat stats (56x113)
- 12. Bow mastery, level 1: show its combat stats (56x113)
- 13. Staff mastery, level 1: show its combat stats (56x113)
- 14. Sword Lv 1 (63x57)
- 15. Bow Lv 1 (63x57)
- 16. Staff Lv 1 (63x57)
- 17. Survival (67x57)
- 18. Damage 2 (67x55)
- 19. DPS 4.1 (67x55)
- 20. Attack speed 2.02 /s (67x55)
- 21. Range 9.4 (67x55)
- 22. Crit chance 1.0% (67x55)
- 23. Crit damage +0% (67x55)
- 24. Special damage +0% (67x55)
- 25. Element power +0 (67x55)
- 26. Achievements 0 of 33, lifetime kills 0, achievement points 0 (273x41)
- 27. Life Skills: Total level 10 (135x33)
- 28. Titles: 0 unlocked (135x33)
- 29. Homestead: Nothing ready (135x33)
- 30. Pet: No pet (135x33)
- 31. Party: No party (135x33)
- 32. Points: All spent (135x33)
- 33. Achievements: 0 of 33 (135x33)
- 34. Equipment: 2 of 6 worn (135x33)
- 35. Close (56x44)
- 36. Bro (124x44)
- 37. Points (124x44)
- 38. Quests (124x44)
- 39. Leaderboards (124x44)
- 40. Codex (124x44)
- 41. More (124x44)
- 42. Open the world map (178x178)
- 43. Alerts: 12 new (40x40)

#### Bro: the Bow's combat stats -- [desktop/40-dash-bro-bow.jpg](desktop/40-dash-bro-bow.jpg) ([with numbered boxes](desktop/40-dash-bro-bow.labels.jpg))

The Combat page opened from the Overview's Bow tile: the picker on Bow, and the thirteen stats as the bow would fight (its damage, swings a second, reach in tiles, the Bow lane's crit, special and elemental power; the shared five the same under every weapon), "No bow equipped" and dashes when there is none.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [Bro: your pages, the Points window and Equipment](DESIGN-NOTES.md#bro-your-pages-the-points-window-and-equipment)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. No title. Choose one (56x14) -- small for a mouse: 56x14 px
- 9. Gear worn 2/6 (90x24)
- 10. Combat stats: details (174x68)
- 11. Sword mastery, level 1: show its combat stats (56x113)
- 12. Bow mastery, level 1: show its combat stats (56x113)
- 13. Staff mastery, level 1: show its combat stats (56x113)
- 14. Sword Lv 1 (63x57)
- 15. Bow Lv 1 (63x57)
- 16. Staff Lv 1 (63x57)
- 17. Survival (67x57)
- 18. Damage 2 (67x55)
- 19. DPS 4.1 (67x55)
- 20. Attack speed 2.02 /s (67x55)
- 21. Range 9.4 (67x55)
- 22. Crit chance 1.0% (67x55)
- 23. Crit damage +0% (67x55)
- 24. Special damage +0% (67x55)
- 25. Element power +0 (67x55)
- 26. Achievements 0 of 33, lifetime kills 0, achievement points 0 (273x41)
- 27. Life Skills: Total level 10 (135x33)
- 28. Titles: 0 unlocked (135x33)
- 29. Homestead: Nothing ready (135x33)
- 30. Pet: No pet (135x33)
- 31. Party: No party (135x33)
- 32. Points: All spent (135x33)
- 33. Achievements: 0 of 33 (135x33)
- 34. Equipment: 2 of 6 worn (135x33)
- 35. Close (56x44)
- 36. Bro (124x44)
- 37. Points (124x44)
- 38. Quests (124x44)
- 39. Leaderboards (124x44)
- 40. Codex (124x44)
- 41. More (124x44)
- 42. Open the world map (178x178)
- 43. Alerts: 12 new (40x40)

#### Bro: Progress -- [desktop/41-dash-bro-progress.jpg](desktop/41-dash-bro-progress.jpg) ([with numbered boxes](desktop/41-dash-bro-progress.labels.jpg))

The Progress page, from the Overview's progress row: the back chip and marks, the three counters (achievements n/33, lifetime kills, achievement points; a tap: Achievements) over the achievements bar, then every door of the Bro tab as tiles two across: Life Skills, Titles, Homestead, Pet, Party or Clan, Points (gold and glowing while points wait), Achievements, Equipment.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [Bro: your pages, the Points window and Equipment](DESIGN-NOTES.md#bro-your-pages-the-points-window-and-equipment)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. No title. Choose one (56x14) -- small for a mouse: 56x14 px
- 9. Gear worn 2/6 (90x24)
- 10. Combat stats: details (174x68)
- 11. Sword mastery, level 1: show its combat stats (56x113)
- 12. Bow mastery, level 1: show its combat stats (56x113)
- 13. Staff mastery, level 1: show its combat stats (56x113)
- 14. Sword Lv 1 (63x57)
- 15. Bow Lv 1 (63x57)
- 16. Staff Lv 1 (63x57)
- 17. Survival (67x57)
- 18. Damage 2 (67x55)
- 19. DPS 4.1 (67x55)
- 20. Attack speed 2.02 /s (67x55)
- 21. Range 9.4 (67x55)
- 22. Crit chance 1.0% (67x55)
- 23. Crit damage +0% (67x55)
- 24. Special damage +0% (67x55)
- 25. Element power +0 (67x55)
- 26. Achievements 0 of 33, lifetime kills 0, achievement points 0 (273x41)
- 27. Life Skills: Total level 10 (135x33)
- 28. Titles: 0 unlocked (135x33)
- 29. Homestead: Nothing ready (135x33)
- 30. Pet: No pet (135x33)
- 31. Party: No party (135x33)
- 32. Points: All spent (135x33)
- 33. Achievements: 0 of 33 (135x33)
- 34. Equipment: 2 of 6 worn (135x33)
- 35. Close (56x44)
- 36. Bro (124x44)
- 37. Points (124x44)
- 38. Quests (124x44)
- 39. Leaderboards (124x44)
- 40. Codex (124x44)
- 41. More (124x44)
- 42. Open the world map (178x178)
- 43. Alerts: 12 new (40x40)

#### Bro: Equipment (a window, reached by name) -- [desktop/42-dash-bro-equipment.jpg](desktop/42-dash-bro-equipment.jpg) ([with numbered boxes](desktop/42-dash-bro-equipment.labels.jpg))

The Equipment window over the Bro card: equipment slots, the figure, your stats as pills and families, under a title row with a close back to the card. Since the Gear tab the card's Equipment door opens Gear; this window is reached only by name (the roads that ask for it).

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [Bro: your pages, the Points window and Equipment](DESIGN-NOTES.md#bro-your-pages-the-points-window-and-equipment)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Close Equipment (44x28)
- 9. Weapon (46x46)
- 10. Shield (46x46)
- 11. Chest (46x46)
- 12. Legs (46x46)
- 13. Amulet (46x46)
- 14. Cape (46x46)
- 15. HP 50 of 50: what it is made of (638x22)
- 16. EN 100 of 100: what it is made of (638x22)
- 17. MP 102 of 102: what it is made of (638x22)
- 18. DAMAGE 4.09 DPS ▶ (638x22)
- 19. DEFENSE 0% damage ▶ (638x22)
- 20. Close (56x44)
- 21. Bro (124x44)
- 22. Points (124x44)
- 23. Quests (124x44)
- 24. Leaderboards (124x44)
- 25. Codex (124x44)
- 26. More (124x44)
- 27. Open the world map (178x178)
- 28. Alerts: 12 new (40x40)

#### Bro: Points in the dashboard -- [desktop/43-dash-bro-points.jpg](desktop/43-dash-bro-points.jpg) ([with numbered boxes](desktop/43-dash-bro-points.labels.jpg))

Four tabs show the weapon and Body stats. The demo occupies the same space as the grid, keeping the payment source and Apply visible.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [Bro: your pages, the Points window and Equipment](DESIGN-NOTES.md#bro-your-pages-the-points-window-and-equipment)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Close (42x39)
- 9. Sword, Lv 1, 0 Sword points (191x42)
- 10. Bow, Lv 1, 0 Bow points (191x42)
- 11. Staff, Lv 1, 0 Staff points (191x42)
- 12. Body, All weapons (191x42)
- 13. Power 0 (269x58)
- 14. Speed 0 (269x58)
- 15. Range 0 (269x58)
- 16. Luck 0 (269x58)
- 17. Special 0 (269x58)
- 18. Element 0 (269x58)
- 19. Demo (164x48)
- 20. Open the world map (178x178)
- 21. Alerts: 12 new (40x40)

#### Bro: Life Skills -- [desktop/48-dash-bro-skills.jpg](desktop/48-dash-bro-skills.jpg) ([with numbered boxes](desktop/48-dash-bro-skills.labels.jpg))

The Life Skills page, under Bro (the card's Life Skills row opens it; back returns to the card): your life skills (mining, woodcutting, fishing, cooking, farming...) and their levels.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [Life skills](DESIGN-NOTES.md#life-skills)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Back from Life Skills (840x32)
- 9. Woodcutting, level 1 (162x68)
- 10. Fishing, level 1 (162x68)
- 11. Mining, level 1 (162x68)
- 12. Farming, level 1 (162x68)
- 13. Trapping, level 1 (162x68)
- 14. Cooking, level 1 (162x68)
- 15. Smithing, level 1 (162x68)
- 16. Woodworking, level 1 (162x68)
- 17. Gem Cutting, level 1 (162x68)
- 18. Enchanting, level 1 (162x68)
- 19. Close (56x44)
- 20. Bro (124x44)
- 21. Points (124x44)
- 22. Quests (124x44)
- 23. Leaderboards (124x44)
- 24. Codex (124x44)
- 25. More (124x44)
- 26. Open the world map (178x178)
- 27. Alerts: 12 new (40x40)

#### Bro: a life skill in detail -- [desktop/49-dash-bro-skill-detail.jpg](desktop/49-dash-bro-skill-detail.jpg) ([with numbered boxes](desktop/49-dash-bro-skill-detail.labels.jpg))

One life skill opened: what it unlocks at each level, the XP it pays, each hit's odds.  Under the new frame (v2.3.6694) these lines are the skill's How it works page (Mining): each hit and the next level's, full and less XP, the benefit, where it is found, how it is earned, as facts in one container.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [Life skills](DESIGN-NOTES.md#life-skills), [Life Skills under the new dashboard (v2.3.6694, card UI2-life, the build's step 6)](DESIGN-NOTES.md#life-skills-under-the-new-dashboard-v236694-card-ui2-life-the-builds-step-6)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Back from Life Skills (840x32)
- 9. ‹ All skills (53x25)
- 10. Close (56x44)
- 11. Bro (124x44)
- 12. Points (124x44)
- 13. Quests (124x44)
- 14. Leaderboards (124x44)
- 15. Codex (124x44)
- 16. More (124x44)
- 17. Open the world map (178x178)
- 18. Alerts: 12 new (40x40)

#### Codex -- [desktop/50-dash-encyclopedia.jpg](desktop/50-dash-encyclopedia.jpg) ([with numbered boxes](desktop/50-dash-encyclopedia.labels.jpg))

v2.3.6938 (card OG part 18, the owner's wireframe v9.5), under the former look (the default): the zero-scroll Codex. Four folder tabs (Monsters, Townsfolk, Gather, Items); on the left six picture tiles two by three (a monster's kills or "???", a spare slot dashed) and the pager "1 / 2"; on the right one card: the monster's picture, name, "Lv 1-40 · land · type", More, its element and kills, and its LOOT TABLE four chips two by two with a small pager past four. Nothing scrolls. `?cxgrid=0`: today's nine cards. Under the new frame (?ui2=1): The Codex (v2.3.6693): the kinds in one row at the top (Monsters chosen; Items, Resources, Townsfolk, Lands with their honest "Not in the Codex yet", Pets with its door to the pet journal), and under them a card for each kind of monster, three across: its picture first and largest, its name, its element and land, your kills, NEW; one not met a shape, "???" and "Not met yet". Sideways the kinds a column at the left and the cards one row. `?ui2=0`: today's tabs and grid.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The Monster Codex](DESIGN-NOTES.md#the-monster-codex)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Monsters (210x26)
- 9. Townsfolk (210x26)
- 10. Gather (210x26)
- 11. Items (210x26)
- 12. ??? (66x41)
- 13. ??? (66x41)
- 14. ??? (66x41)
- 15. ??? (66x41)
- 16. ??? (66x41)
- 17. ??? (66x41)
- 18. Next page (30x26)
- 19. Close (56x44)
- 20. Bro (124x44)
- 21. Points (124x44)
- 22. Quests (124x44)
- 23. Leaderboards (124x44)
- 24. Codex (126x44)
- 25. More (124x44)
- 26. Open the world map (178x178)
- 27. Alerts: 12 new (40x40)

#### Codex: a monster -- [desktop/51-dash-codex-monster.jpg](desktop/51-dash-codex-monster.jpg) ([with numbered boxes](desktop/51-dash-codex-monster.labels.jpg))

The zero-scroll Codex's Monsters tab with every monster met (the owner's lever): six picture tiles two by three on the left with each one's kills, the pager under them; the second tile pressed, its card on the right -- its name, its land and levels, and its drops as rows (each its picture, name and chance: Every kill, or a percent), a Drops door at its top.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The Monster Codex](DESIGN-NOTES.md#the-monster-codex)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Monsters (210x26)
- 9. Townsfolk (210x26)
- 10. Gather (210x26)
- 11. Items (210x26)
- 12. Snowman (66x41)
- 13. Fire Goblin (66x41)
- 14. Mummy (66x41)
- 15. Rock Golem (66x41)
- 16. Storm Eye (66x41)
- 17. Water Frog (66x41)
- 18. Next page (30x26)
- 19. Open its full page: what it does, its fight, where it lives  (48x26)
- 20. Next page (24x22)
- 21. Gold, Every kill (686x22)
- 22. Fire Goblin Remains, Every kill (686x22)
- 23. Lava Shard, 10% (686x22)
- 24. Rare Gem, 0.5% (686x22)
- 25. Close (56x44)
- 26. Bro (124x44)
- 27. Points (124x44)
- 28. Quests (124x44)
- 29. Leaderboards (124x44)
- 30. Codex (126x44)
- 31. More (124x44)
- 32. Open the world map (178x178)
- 33. Alerts: 12 new (40x40)

#### Codex: Townsfolk -- [desktop/52-dash-codex-grid-folk.jpg](desktop/52-dash-codex-grid-folk.jpg) ([with numbered boxes](desktop/52-dash-codex-grid-folk.labels.jpg))

The zero-scroll Codex's Townsfolk tab (v2.3.6938): six portraits two by three, a green dot on a quest giver, the pager; the card their name, "role · building", one of their lines, SERVICES (the building they keep, Diego's shop) and QUESTS & ACTIONS (Quests opens the Quests tab).

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The zero-scroll Codex (v2.3.6938, card OG part 18)](DESIGN-NOTES.md#the-zero-scroll-codex-v236938-card-og-part-18)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Monsters (210x26)
- 9. Townsfolk (210x26)
- 10. Gather (210x26)
- 11. Items (210x26)
- 12. Mayor Bro (66x41)
- 13. Diego (66x41)
- 14. Ace (66x41)
- 15. Blacksmith Bro (66x41)
- 16. Lil Bro (66x41)
- 17. Beastmaster Bro (66x41)
- 18. Next page (30x26)
- 19. Open the Quests tab (680x32)
- 20. Close (56x44)
- 21. Bro (124x44)
- 22. Points (124x44)
- 23. Quests (124x44)
- 24. Leaderboards (124x44)
- 25. Codex (126x44)
- 26. More (124x44)
- 27. Open the world map (178x178)
- 28. Alerts: 12 new (40x40)

#### Codex: Gather -- [desktop/53-dash-codex-grid-gather.jpg](desktop/53-dash-codex-grid-gather.jpg) ([with numbered boxes](desktop/53-dash-codex-grid-gather.labels.jpg))

The zero-scroll Codex's Gather tab (v2.3.6938): each grown tier of mining, woodcutting and fishing, its picture and "Lv N" (the level it asks); the card "Mining Lv 5 · Ore", the XP a harvest starts from, and its YIELD (a tap opens the item).

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The zero-scroll Codex (v2.3.6938, card OG part 18)](DESIGN-NOTES.md#the-zero-scroll-codex-v236938-card-og-part-18)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Monsters (210x26)
- 9. Townsfolk (210x26)
- 10. Gather (210x26)
- 11. Items (210x26)
- 12. Copper Ore (66x41)
- 13. Iron Ore (66x41)
- 14. Black Steel Ore (66x41)
- 15. Titanium Ore (66x41)
- 16. Obsidian Ore (66x41)
- 17. Pine Log (66x41)
- 18. Next page (30x26)
- 19. Copper Ore, Every harvest (680x18)
- 20. Close (56x44)
- 21. Bro (124x44)
- 22. Points (124x44)
- 23. Quests (124x44)
- 24. Leaderboards (124x44)
- 25. Codex (126x44)
- 26. More (124x44)
- 27. Open the world map (178x178)
- 28. Alerts: 12 new (40x40)

#### Codex: an item and its sources -- [desktop/54-dash-codex-grid-item.jpg](desktop/54-dash-codex-grid-item.jpg) ([with numbered boxes](desktop/54-dash-codex-grid-item.labels.jpg))

The zero-scroll Codex (v2.3.6938): a met monster's loot chip opened (the Iron Great Sword): the Items tab with it chosen, its kind and line, DROPPED BY / SOURCE four monsters two by two with the small pager, and Back in the header to the monster.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The zero-scroll Codex (v2.3.6938, card OG part 18)](DESIGN-NOTES.md#the-zero-scroll-codex-v236938-card-og-part-18)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Monsters (210x26)
- 9. Townsfolk (210x26)
- 10. Gather (210x26)
- 11. Items (210x26)
- 12. Iron Greatsword (66x41)
- 13. Gold Nugget (66x41)
- 14. Fire Goblin Remains (66x41)
- 15. Lava Shard (66x41)
- 16. Skeleton Remains (66x41)
- 17. Wind Shard (66x41)
- 18. Previous page (30x26)
- 19. Next page (30x26)
- 20. ‹ Back (47x28)
- 21. Next page (24x22)
- 22. Snowman, 0.2% (338x23)
- 23. Fire Goblin, 0.2% (338x23)
- 24. Mummy, 0.2% (338x23)
- 25. Rock Golem, 0.2% (338x23)
- 26. Close (56x44)
- 27. Bro (124x44)
- 28. Points (124x44)
- 29. Quests (124x44)
- 30. Leaderboards (124x44)
- 31. Codex (126x44)
- 32. More (124x44)
- 33. Open the world map (178x178)
- 34. Alerts: 12 new (40x40)

#### More -- [desktop/55-dash-more.jpg](desktop/55-dash-more.jpg) ([with numbered boxes](desktop/55-dash-more.labels.jpg))

The row's More button: the game's other pages as tiles in three rows filling the band -- Daily spin, Achievements, Homestead, Alerts; Map, Social, Party, Guild, Pets; Journey, Settings, Account, Feedback, About -- each its picture and one word, gold-edged with a count where something waits (the daily spin, the alerts). A tile opens its page with a back button to More.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The More page and its pages](DESIGN-NOTES.md#the-more-page-and-its-pages)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Daily spin (162x58)
- 9. Achievements (246x58)
- 10. Homestead (246x58)
- 11. Notifications (162x58)
- 12. Map (162x58)
- 13. Social (162x58)
- 14. Party (162x58)
- 15. Guild (162x58)
- 16. Pets (162x58)
- 17. Journey (162x58)
- 18. Settings (162x58)
- 19. Account (162x58)
- 20. Feedback (162x58)
- 21. About (162x58)
- 22. Close (56x44)
- 23. Bro (124x44)
- 24. Points (124x44)
- 25. Quests (124x44)
- 26. Leaderboards (124x44)
- 27. Codex (124x44)
- 28. More (126x44)
- 29. Open the world map (178x178)
- 30. Alerts: 12 new (40x40)

#### The one Bro tab: Info -- [desktop/66-one-bro.jpg](desktop/66-one-bro.jpg) ([with numbered boxes](desktop/66-one-bro.labels.jpg))

Gear and Bro as ONE tab, "Bro" (the owner, 2026-12-01: "I really like the system prototyped here where "bro" is consolidated into one menu"): the row Close, Bro, Quests, Ranks, Codex, More; the bag at the left, Equipped at the right with a Pet bar under the nine, and the middle card on Info: the bro wearing his gear, his name and Lv, and beneath him three chips, Sword, Bow and Staff, each Lv N and a thin XP bar. On the bro (v2.3.6935, card OG part 15), once the worker sends your sheet: ELO (the Ranks trophy) top left, ATK (a blade) bottom left, DEF (a shield) bottom right, each its picture and number, all three of the weapon in your hand; his name and Lv over him. ?onebro=0 the two tabs. Since v2.3.7116 (card OG part 42, the owner's showcase mockups) Info and Skills are one gold pill and Info is the bro, large, on a soft blue glow with a shadow at his feet, ELO, ATK and DEF a column at his left (each its word over a large number; a tap on ATK or DEF lights what feeds it), then the three weapons, each its picture large (35 px on a phone) with its level on a tag at its corner (no heading, the owner: "Skip adding the "weapon levels" text to just enlargen the 3 primary weapon skill icons"; no name); `?broshow=0` the card before.

Design notes: [The one Bro tab: Info and Skills (v2.3.6924, card OG part 3)](DESIGN-NOTES.md#the-one-bro-tab-info-and-skills-v236924-card-og-part-3)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Minimize dashboard (56x44)
- 9. Bro (126x44)
- 10. Points (124x44)
- 11. Quests (124x44)
- 12. Leaderboards (124x44)
- 13. Codex (124x44)
- 14. More (124x44)
- 15. Filter: All Items (101x32)
- 16. 2,550 coins (34x32)
- 17. slime-remnants (44x44)
- 18. Pine Shield (44x44)
- 19. Copper Great Sword (44x44)
- 20. Iron Greaves (44x44)
- 21. Copper Greaves (44x44)
- 22. Iron Torso (44x44)
- 23. Copper Torso (44x44)
- 24. meal_garden_stew (44x44)
- 25. bar_copper (44x44)
- 26. Info (130x18)
- 27. Skills (130x18)
- 28. Sword, level 1: its stats and points (87x37)
- 29. Bow, level 1: its stats and points (87x37)
- 30. Staff, level 1: its stats and points (87x37)
- 31. Sword, empty (44x44)
- 32. Bow: Pine Bow (44x44)
- 33. Staff: Pine Staff (44x44)
- 34. Chest, empty (44x44)
- 35. Legs, empty (44x44)
- 36. Cape, empty (44x44)
- 37. Shield, empty (44x44)
- 38. Amulet, empty (44x44)
- 39. Gem, empty (44x44)
- 40. Pet: No pet (138x19)
- 41. Open the world map (178x178)
- 42. Alerts: 12 new (40x40)

#### The one Bro tab: Skills -- [desktop/67-one-bro-skills.jpg](desktop/67-one-bro-skills.jpg) ([with numbered boxes](desktop/67-one-bro-skills.labels.jpg))

The middle card's Skills half of the pill (v2.3.7116, card OG part 42, the owner's showcase mockup): a list of doors, Character (your face), Sword, Bow and Staff (each Lv N), Life skills, a thin line between two, each a tap to its page in the card (upright; sideways the five are squares in one row). `?broshow=0`: the ten life skills as picture tiles (v2.3.6928).

Design notes: [The one Bro tab: Info and Skills (v2.3.6924, card OG part 3)](DESIGN-NOTES.md#the-one-bro-tab-info-and-skills-v236924-card-og-part-3)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Minimize dashboard (56x44)
- 9. Bro (126x44)
- 10. Points (124x44)
- 11. Quests (124x44)
- 12. Leaderboards (124x44)
- 13. Codex (124x44)
- 14. More (124x44)
- 15. Filter: All Items (101x32)
- 16. 2,550 coins (34x32)
- 17. slime-remnants (44x44)
- 18. Pine Shield (44x44)
- 19. Copper Great Sword (44x44)
- 20. Iron Greaves (44x44)
- 21. Copper Greaves (44x44)
- 22. Iron Torso (44x44)
- 23. Copper Torso (44x44)
- 24. meal_garden_stew (44x44)
- 25. bar_copper (44x44)
- 26. Info (130x18)
- 27. Skills (130x18)
- 28. Character: your defense stats and points (264x28)
- 29. Sword, level 1: its stats and points (264x28)
- 30. Bow, level 1: its stats and points (264x28)
- 31. Staff, level 1: its stats and points (264x28)
- 32. Life skills: the ten skills (264x28)
- 33. Sword, empty (44x44)
- 34. Bow: Pine Bow (44x44)
- 35. Staff: Pine Staff (44x44)
- 36. Chest, empty (44x44)
- 37. Legs, empty (44x44)
- 38. Cape, empty (44x44)
- 39. Shield, empty (44x44)
- 40. Amulet, empty (44x44)
- 41. Gem, empty (44x44)
- 42. Pet: No pet (138x19)
- 43. Open the world map (178x178)
- 44. Alerts: 12 new (40x40)

#### The one Bro tab: Character -- [desktop/68-one-bro-character.jpg](desktop/68-one-bro-character.jpg) ([with numbered boxes](desktop/68-one-bro-character.labels.jpg))

Skills, Character (v2.3.7116, the owner's showcase mockup: "Move detailed attributes and point allocation into Skills"): your combat level, the body's stats (Defense, Armor, Dodge, Resist, Move speed) and Points for the shared lane. ELO, ATK and DEF are on Info, at the bro's left.

Design notes: [The one Bro tab: Info and Skills (v2.3.6924, card OG part 3)](DESIGN-NOTES.md#the-one-bro-tab-info-and-skills-v236924-card-og-part-3)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Minimize dashboard (56x44)
- 9. Bro (126x44)
- 10. Points (124x44)
- 11. Quests (124x44)
- 12. Leaderboards (124x44)
- 13. Codex (124x44)
- 14. More (124x44)
- 15. Filter: All Items (101x32)
- 16. 2,550 coins (34x32)
- 17. slime-remnants (44x44)
- 18. Pine Shield (44x44)
- 19. Copper Great Sword (44x44)
- 20. Iron Greaves (44x44)
- 21. Copper Greaves (44x44)
- 22. Iron Torso (44x44)
- 23. Copper Torso (44x44)
- 24. meal_garden_stew (44x44)
- 25. bar_copper (44x44)
- 26. Info (130x18)
- 27. Skills (130x18)
- 28. Back (28x24)
- 29. Points › (264x26)
- 30. Sword, empty (44x44)
- 31. Bow: Pine Bow (44x44)
- 32. Staff: Pine Staff (44x44)
- 33. Chest, empty (44x44)
- 34. Legs, empty (44x44)
- 35. Cape, empty (44x44)
- 36. Shield, empty (44x44)
- 37. Amulet, empty (44x44)
- 38. Gem, empty (44x44)
- 39. Pet: No pet (138x19)
- 40. Open the world map (178x178)
- 41. Alerts: 12 new (40x40)

#### The one Bro tab: worn slots filled green -- [desktop/69-one-bro-worn.jpg](desktop/69-one-bro-worn.jpg) ([with numbered boxes](desktop/69-one-bro-worn.labels.jpg))

The owner, 2026-12-01: the bag's next row peeks under the third, cut off and shaded (no empty strip); the nine Equipped slots centred between the title and the Pet bar; every slot that holds an item has the game's green behind the item ("I like green background better"), its grade border and the hand's gold as before; empty slots plain.

Design notes: [The one Bro tab: Info and Skills (v2.3.6924, card OG part 3)](DESIGN-NOTES.md#the-one-bro-tab-info-and-skills-v236924-card-og-part-3)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Minimize dashboard (56x44)
- 9. Bro (126x44)
- 10. Points (124x44)
- 11. Quests (124x44)
- 12. Leaderboards (124x44)
- 13. Codex (124x44)
- 14. More (124x44)
- 15. Filter: All Items (101x32)
- 16. 2,550 coins (34x32)
- 17. slime-remnants (44x44)
- 18. Pine Shield (44x44)
- 19. Copper Great Sword (44x44)
- 20. Iron Greaves (44x44)
- 21. Copper Greaves (44x44)
- 22. Iron Torso (44x44)
- 23. Copper Torso (44x44)
- 24. meal_garden_stew (44x44)
- 25. bar_copper (44x44)
- 26. Info (130x18)
- 27. Skills (130x18)
- 28. Sword, level 1: its stats and points (87x37)
- 29. Bow, level 1: its stats and points (87x37)
- 30. Staff, level 1: its stats and points (87x37)
- 31. Sword, empty (44x44)
- 32. Bow: Pine Bow (44x44)
- 33. Staff: Pine Staff (44x44)
- 34. Chest, empty (44x44)
- 35. Legs, empty (44x44)
- 36. Cape, empty (44x44)
- 37. Shield, empty (44x44)
- 38. Amulet, empty (44x44)
- 39. Gem, empty (44x44)
- 40. Pet: No pet (138x19)
- 41. Open the world map (178x178)
- 42. Alerts: 12 new (40x40)

#### The one Bro tab: ATK lit

A tap on the ATK badge on the bro (v2.3.6935, card OG part 15: "highlight the items and points contributing to that stat instead of taking to points allocation screen"): the weapon in hand wears a gold ring and glow outside its green, its damage on a small tag under it, every other slot dimmed; the three chips under the bro give way to the lit points (each spent point that adds to ATK, its picture and +n; a tap opens Points at that lane). A second tap or a tap anywhere else puts it out.

Design notes: [The one Bro tab: Info and Skills (v2.3.6924, card OG part 3)](DESIGN-NOTES.md#the-one-bro-tab-info-and-skills-v236924-card-og-part-3)

_Not captured in this view: nothing to press at button[data-stat-badge="atk"]_

#### Quests: one list (a word beside each giver) and one card -- [desktop/72-og-quest-cards.jpg](desktop/72-og-quest-cards.jpg) ([with numbered boxes](desktop/72-og-quest-cards.labels.jpg))

Since v2.3.6951 (the owner, 2026-12-02: "They don't realize which one they're on"): no tab row; ONE list on the left, every quest in it (in hand, the tracked one first; the daily rewards as one entry; untaken; done, dimmed), each the giver's picture with its kind's word beside it (Active gold, Daily blue, Untaken lavender, Done green) and its name under the word; the card's top says the same word (?questwords=0: the four tabs). Since v2.3.6937 (the owner, 2026-12-01, with their wireframe: "Modify the structures of quest and codex to be like this wireframe mockup."): the Quests tab in today's band is four folder tabs (Active | Daily | Untaken | Done); on the left a 60 px rail of quest tiles (the thing's picture, a gold star on the one you track, a corner badge: the count "0/4", a green tick once it can be handed in, "!" for one on offer); on the right ONE card: the giver's face (a tap shows their line in a bubble), the quest's name, "giver · place", the star (Track); what to do with its count and bar ("Ready! Return to <giver>" once it is all there); the reward chips; Gold Road (the world map's gold road, only where the map can show it) and Codex (the Codex tab). The card never scrolls on an upright phone. Daily is today's daily rewards card; an empty tab says "No quests here". ?questcards=0 gives back today's pages.

Design notes: [Quests as the owner's wireframe: one list with a word beside each giver, one card (v2.3.6937, card OG part 17; the list v2.3.6951, card OG part 31)](DESIGN-NOTES.md#quests-as-the-owners-wireframe-one-list-with-a-word-beside-each-giver-one-card-v236937-card-og-part-17-the-list-v236951-card-og-part-31)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Active: Into the Blue (185x42)
- 9. Daily: Daily rewards (185x42)
- 10. Mayor Bro. Click to hear what they said (40x40)
- 11. Track this quest (40x40)
- 12. Show the way on the world map (312x34)
- 13. Codex (312x34)
- 14. Close (56x44)
- 15. Bro (124x44)
- 16. Points (124x44)
- 17. Quests (126x44)
- 18. Leaderboards (124x44)
- 19. Codex (124x44)
- 20. More (124x44)
- 21. Open the world map (178x178)
- 22. Alerts: 12 new (40x40)

#### Ranks and your place -- [desktop/73-og-ranks-drum.jpg](desktop/73-og-ranks-drum.jpg) ([with numbered boxes](desktop/73-og-ranks-drum.labels.jpg))

A full-width board with five places per page, medal shields and a highlighted personal row. A shortcut appears when your place is on another page.

Design notes: [Ranks as the owner's wireframe v9.8: the drum, five rows, YOUR RANK (v2.3.6940, card OG part 20)](DESIGN-NOTES.md#ranks-as-the-owners-wireframe-v98-the-drum-five-rows-your-rank-v236940-card-og-part-20)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. All Ranks (97x30)
- 9. Close (56x44)
- 10. Bro (124x44)
- 11. Points (124x44)
- 12. Quests (124x44)
- 13. Leaderboards (126x44)
- 14. Codex (124x44)
- 15. More (124x44)
- 16. Open the world map (178x178)
- 17. Alerts: 12 new (40x40)

#### All Ranks -- [desktop/74-og-ranks-dir.jpg](desktop/74-og-ranks-dir.jpg) ([with numbered boxes](desktop/74-og-ranks-dir.labels.jpg))

One group at a time with large icons. Skills has ten buttons in two rows. A tap opens its board and the close button returns to the previous page.

Design notes: [Ranks as the owner's wireframe v9.8: the drum, five rows, YOUR RANK (v2.3.6940, card OG part 20)](DESIGN-NOTES.md#ranks-as-the-owners-wireframe-v98-the-drum-five-rows-your-rank-v236940-card-og-part-20)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Core (195x30)
- 9. Fun (195x30)
- 10. Stats (195x30)
- 11. Skills (195x30)
- 12. Close (35x30)
- 13. Mining (161x67)
- 14. Woodcutting (161x67)
- 15. Fishing (161x67)
- 16. Farming (161x67)
- 17. Cooking (161x67)
- 18. Blacksmithing (161x67)
- 19. Woodworking (161x67)
- 20. Gem Cutting (161x67)
- 21. Trapping (161x67)
- 22. Enchanting (161x67)
- 23. Close (56x44)
- 24. Bro (124x44)
- 25. Points (124x44)
- 26. Quests (124x44)
- 27. Leaderboards (126x44)
- 28. Codex (124x44)
- 29. More (124x44)
- 30. Open the world map (178x178)
- 31. Alerts: 12 new (40x40)

### The world (HUD)

#### Round Bro portrait and three gauges -- [desktop/75-hud-frame.jpg](desktop/75-hud-frame.jpg) ([with numbered boxes](desktop/75-hud-frame.labels.jpg))

The compact steel case shows HP, MP and EN with centred numbers, resource icons and a gold portrait ring. The name and level stay under your bro. A tap opens Bro.

Design notes: [No top bar, the framed HUD and your name plate (v2.3.6930, card OG part 9)](DESIGN-NOTES.md#no-top-bar-the-framed-hud-and-your-name-plate-v236930-card-og-part-9)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. Expand dashboard (56x44)
- 8. Bro (126x44)
- 9. Points (124x44)
- 10. Quests (124x44)
- 11. Leaderboards (124x44)
- 12. Codex (124x44)
- 13. More (124x44)
- 14. Open the world map (178x178)
- 15. Alerts: 12 new (40x40)

### Dashboard: More

#### A window that could not open -- [desktop/121-lazy-cantopen.jpg](desktop/121-lazy-cantopen.jpg) ([with numbered boxes](desktop/121-lazy-cantopen.labels.jpg))

"Couldn't open this": a window whose code could not be loaded (a game left open across an update), with Reload and Close, over the game, which plays on.

Design notes: [A window that could not open](DESIGN-NOTES.md#a-window-that-could-not-open)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Back from Settings (840x32)
- 9. Close (56x44)
- 10. Bro (124x44)
- 11. Points (124x44)
- 12. Quests (124x44)
- 13. Leaderboards (124x44)
- 14. Codex (124x44)
- 15. More (126x44)
- 16. Open the world map (178x178)
- 17. Alerts: 12 new (40x40)
- 18. Reload (77x40)
- 19. Close (67x40)

#### Settings -- [desktop/122-more-settings.jpg](desktop/122-more-settings.jpg) ([with numbered boxes](desktop/122-more-settings.labels.jpg))

Settings: sound, graphics, controls and the rest.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The More page and its pages](DESIGN-NOTES.md#the-more-page-and-its-pages)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Back from Settings (840x32)
- 9. (button, no label) (56x44)
- 10. field: 100 (666x44)
- 11. field: 100 (666x44)
- 12. Close (56x44)
- 13. Bro (124x44)
- 14. Points (124x44)
- 15. Quests (124x44)
- 16. Leaderboards (124x44)
- 17. Codex (124x44)
- 18. More (126x44)
- 19. Open the world map (178x178)
- 20. Alerts: 12 new (40x40)

#### Pets -- [desktop/123-more-pets.jpg](desktop/123-more-pets.jpg) ([with numbered boxes](desktop/123-more-pets.labels.jpg))

Your pets: the ones you caught, the one out with you, the journal of kinds.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The More page and its pages](DESIGN-NOTES.md#the-more-page-and-its-pages)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Back from Pets (840x32)
- 9. More room (385x40)
- 10. Close (56x44)
- 11. Bro (124x44)
- 12. Points (124x44)
- 13. Quests (124x44)
- 14. Leaderboards (124x44)
- 15. Codex (124x44)
- 16. More (126x44)
- 17. Open the world map (178x178)
- 18. Alerts: 12 new (40x40)

#### Social -- [desktop/124-more-social.jpg](desktop/124-more-social.jpg) ([with numbered boxes](desktop/124-more-social.labels.jpg))

Social: your friends list and messages.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The More page and its pages](DESIGN-NOTES.md#the-more-page-and-its-pages)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Back from Social (840x32)
- 9. Add friend (101x38)
- 10. Blocked players (44x38)
- 11. Friends (0) (411x34)
- 12. Requests (0) (411x34)
- 13. Close (56x44)
- 14. Bro (124x44)
- 15. Points (124x44)
- 16. Quests (124x44)
- 17. Leaderboards (124x44)
- 18. Codex (124x44)
- 19. More (126x44)
- 20. Open the world map (178x178)
- 21. Alerts: 12 new (40x40)

### Dashboard

#### Bro: Achievements -- [desktop/125-dash-bro-achievements.jpg](desktop/125-dash-bro-achievements.jpg) ([with numbered boxes](desktop/125-dash-bro-achievements.labels.jpg))

The Achievements page (a tile on More, a door on Bro's Progress): the back chip and ACHIEVEMENTS, your achievement points and "n/33", the title line ("No title yet: tap one you have"), the tier tabs (All, Common, Rare, Super-rare), then one row an achievement -- its picture, name, what it asks, its AP and the day it was earned; the test character has two (First Blood, Blooded).

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [Feats (v2.3.6695, card UI2-feats, the build's step 6)](DESIGN-NOTES.md#feats-v236695-card-ui2-feats-the-builds-step-6)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Back from Achievements (145x32)
- 9. All (41x44)
- 10. Common (78x44)
- 11. Rare (53x44)
- 12. Super-rare (87x44)
- 13. First Blood 10 AP Defeat your first monster Dec 15 (824x50)
- 14. Blooded 10 AP Melee, Bow or Magic to Lv 10 Dec 15 (824x50)
- 15. Into the Dark 10 AP Clear a dungeon (824x50)
- 16. Close (56x44)
- 17. Bro (124x44)
- 18. Points (124x44)
- 19. Quests (124x44)
- 20. Leaderboards (124x44)
- 21. Codex (124x44)
- 22. More (124x44)
- 23. Open the world map (178x178)
- 24. Alerts: 14 new (40x40)

### Dashboard: More

#### Journey -- [desktop/131-more-journey.jpg](desktop/131-more-journey.jpg) ([with numbered boxes](desktop/131-more-journey.labels.jpg))

Your journey: kills, deaths, lifetime gold and XP, duels won and the deepest zone (the Character page's old third tab).

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The More page and its pages](DESIGN-NOTES.md#the-more-page-and-its-pages)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Back from Journey (840x32)
- 9. Close (56x44)
- 10. Bro (124x44)
- 11. Points (124x44)
- 12. Quests (124x44)
- 13. Leaderboards (124x44)
- 14. Codex (124x44)
- 15. More (126x44)
- 16. Open the world map (178x178)
- 17. Alerts: 14 new (40x40)

#### Account -- [desktop/132-more-account.jpg](desktop/132-more-account.jpg) ([with numbered boxes](desktop/132-more-account.labels.jpg))

Your account: Log out (or Switch character, with more than one bro on the device), then your Login Key: how to carry this character to another device.

Design notes: [The login door and your Login Key](DESIGN-NOTES.md#the-login-door-and-your-login-key), [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The More page and its pages](DESIGN-NOTES.md#the-more-page-and-its-pages)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Back from Account (840x32)
- 9. Log out to the character screen (828x44)
- 10. Close (56x44)
- 11. Bro (124x44)
- 12. Points (124x44)
- 13. Quests (124x44)
- 14. Leaderboards (124x44)
- 15. Codex (124x44)
- 16. More (126x44)
- 17. Open the world map (178x178)
- 18. Alerts: 14 new (40x40)

#### Notifications -- [desktop/133-more-notifications.jpg](desktop/133-more-notifications.jpg) ([with numbered boxes](desktop/133-more-notifications.labels.jpg))

Notifications: world chat and the game's news, newest first (the bell that was in the world's corner), with Show on screen.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The More page and its pages](DESIGN-NOTES.md#the-more-page-and-its-pages)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Back from Notifications (840x32)
- 9. Show on screen (115x36)
- 10. Close (56x44)
- 11. Bro (124x44)
- 12. Points (124x44)
- 13. Quests (124x44)
- 14. Leaderboards (124x44)
- 15. Codex (124x44)
- 16. More (126x44)
- 17. Open the world map (178x178)
- 18. Alerts (40x40)

#### About & privacy -- [desktop/134-more-about.jpg](desktop/134-more-about.jpg) ([with numbered boxes](desktop/134-more-about.labels.jpg))

About the game, privacy, rules and credits.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The More page and its pages](DESIGN-NOTES.md#the-more-page-and-its-pages)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Back from About & privacy (840x32)
- 9. Close (56x44)
- 10. Bro (124x44)
- 11. Points (124x44)
- 12. Quests (124x44)
- 13. Leaderboards (124x44)
- 14. Codex (124x44)
- 15. More (126x44)
- 16. Open the world map (178x178)
- 17. Alerts (40x40)

#### Feedback -- [desktop/135-more-feedback.jpg](desktop/135-more-feedback.jpg) ([with numbered boxes](desktop/135-more-feedback.labels.jpg))

Sending feedback to the developer.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The More page and its pages](DESIGN-NOTES.md#the-more-page-and-its-pages)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Back from Feedback (840x32)
- 9. Submit (410x44)
- 10. Browse (410x44)
- 11. field: Tell us what's working or broken… (828x72)
- 12. Close (56x44)
- 13. Bro (124x44)
- 14. Points (124x44)
- 15. Quests (124x44)
- 16. Leaderboards (124x44)
- 17. Codex (124x44)
- 18. More (126x44)
- 19. Open the world map (178x178)
- 20. Alerts (40x40)

### Dashboard

#### Bag -- [desktop/136-dash-bag.jpg](desktop/136-dash-bag.jpg) ([with numbered boxes](desktop/136-dash-bag.labels.jpg))

The bag: everything you carry, filtered by kind; a tap on an item opens its card.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The bag and item cards](DESIGN-NOTES.md#the-bag-and-item-cards)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Minimize dashboard (56x44)
- 9. Bro (126x44)
- 10. Points (124x44)
- 11. Quests (124x44)
- 12. Leaderboards (124x44)
- 13. Codex (124x44)
- 14. More (124x44)
- 15. Filter: All Items (101x32)
- 16. 2,550 coins (34x32)
- 17. slime-remnants (44x44)
- 18. Pine Shield (44x44)
- 19. Copper Great Sword (44x44)
- 20. Iron Greaves (44x44)
- 21. Copper Greaves (44x44)
- 22. Iron Torso (44x44)
- 23. Copper Torso (44x44)
- 24. meal_garden_stew (44x44)
- 25. bar_copper (44x44)
- 26. Info (130x18)
- 27. Skills (130x18)
- 28. Sword, level 1: its stats and points (87x37)
- 29. Bow, level 1: its stats and points (87x37)
- 30. Staff, level 1: its stats and points (87x37)
- 31. Sword, empty (44x44)
- 32. Bow: Pine Bow (44x44)
- 33. Staff: Pine Staff (44x44)
- 34. Chest, empty (44x44)
- 35. Legs, empty (44x44)
- 36. Cape, empty (44x44)
- 37. Shield, empty (44x44)
- 38. Amulet, empty (44x44)
- 39. Gem, empty (44x44)
- 40. Pet: No pet (138x19)
- 41. Open the world map (178x178)
- 42. Alerts (40x40)

#### An item card -- [desktop/137-item-card.jpg](desktop/137-item-card.jpg) ([with numbered boxes](desktop/137-item-card.labels.jpg))

The item card on its sell sheet: the item's picture and name over the Auction House's price sheet (how many, your price, Put it up / Back). The Gear tab offers no Sell (v2.3.4191); the card keeps its own.

Design notes: [The bag and item cards](DESIGN-NOTES.md#the-bag-and-item-cards)

Controls (numbers as in the .labels picture):

- 1. Pin to the top of the bag (26x26)
- 2. Woodcutting Axe (80x80)
- 3. X (218x44)
- 4. field: 0 (84x36)
- 5. Put it up (97x44)
- 6. Back (97x44)
- 7. Open the world map (178x178)
- 8. Alerts (40x40)

#### The Gear tab -- [desktop/138-gear-tab.jpg](desktop/138-gear-tab.jpg) ([with numbered boxes](desktop/138-gear-tab.labels.jpg))

The resting dashboard as the owner's second mockup and notes (v2.3.4151, A4 v2.3.4191): the bag ("All Items" with a funnel and a chevron, the coins beside it -- the coin picture with the amount as a count badge, as on a bag slot -- three square slots a row and three rows in view, the rest by scrolling) | ONE card, no tabs, which never scrolls: "<name> Lv N" on top, your bro full-body in the middle wearing what is equipped (the Character page's own figure, facing southwest), the HP, MP and EN bars below (stamina is the game's energy: one bar) -- no skill tiles (they are on the Bro page) and no headshot | "Equipped" over Sword, Bow, Staff / Chest, Legs, Cape / Shield, Amulet, Gem, its cells the bag's squares' size (the weapon in hand gold). In the sideways one band the three sit in one short row (the figure at the card's left, the name and bars beside it); a computer switches weapons with its keys 1 2 3 (no weapon bar in the tab).

Design notes: [The Gear tab](DESIGN-NOTES.md#the-gear-tab)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Minimize dashboard (56x44)
- 9. Bro (126x44)
- 10. Points (124x44)
- 11. Quests (124x44)
- 12. Leaderboards (124x44)
- 13. Codex (124x44)
- 14. More (124x44)
- 15. Filter: All Items (101x32)
- 16. 2,550 coins (34x32)
- 17. Test Staff (44x44)
- 18. Test Bow (44x44)
- 19. Test Great Sword (44x44)
- 20. Copper Great Sword (44x44)
- 21. slime-remnants (44x44)
- 22. Pine Shield (44x44)
- 23. Iron Greaves (44x44)
- 24. Copper Greaves (44x44)
- 25. Iron Torso (44x44)
- 26. Info (130x18)
- 27. Skills (130x18)
- 28. Sword, level 1: its stats and points (87x37)
- 29. Bow, level 1: its stats and points (87x37)
- 30. Staff, level 1: its stats and points (87x37)
- 31. Sword, empty (44x44)
- 32. Bow: Pine Bow (44x44)
- 33. Staff: Pine Staff (44x44)
- 34. Chest, empty (44x44)
- 35. Legs, empty (44x44)
- 36. Cape, empty (44x44)
- 37. Shield, empty (44x44)
- 38. Amulet, empty (44x44)
- 39. Gem, empty (44x44)
- 40. Pet: No pet (138x19)
- 41. Open the world map (178x178)
- 42. Alerts (40x40)

#### Gear tab: a slot tapped -- [desktop/139-gear-slot-selected.jpg](desktop/139-gear-slot-selected.jpg) ([with numbered boxes](desktop/139-gear-slot-selected.labels.jpg))

The Sword slot tapped: its bright blue ring (3 px, a dark gap and a glow, unlike a rare piece's thin edge), the bag filtered to swords (the pill reads "Swords" with an × beside it that clears it), and the card, wearing the same blue, showing the sword: its framed picture beside its name in its grade's colour, the grade's stars under it (one white for normal, two blue rare, three orange elite, four gold godly), "Hardness N/5" as a number line of five marks, its numbers as four large pills two to a row (each its picture: DMG, DPS, SPD, RNG), and one gold button, Unequip, at the card's foot.

Design notes: [The Gear tab](DESIGN-NOTES.md#the-gear-tab)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Minimize dashboard (56x44)
- 9. Bro (126x44)
- 10. Points (124x44)
- 11. Quests (124x44)
- 12. Leaderboards (124x44)
- 13. Codex (124x44)
- 14. More (124x44)
- 15. Filter: Swords (72x32)
- 16. Clear the filter (26x32)
- 17. 2,550 coins (34x32)
- 18. Test Great Sword (44x44)
- 19. Copper Great Sword (44x44)
- 20. Close the details (36x36)
- 21. Sword, empty (44x44)
- 22. Bow: Pine Bow (44x44)
- 23. Staff: Pine Staff (44x44)
- 24. Chest, empty (44x44)
- 25. Legs, empty (44x44)
- 26. Cape, empty (44x44)
- 27. Shield, empty (44x44)
- 28. Amulet, empty (44x44)
- 29. Gem, empty (44x44)
- 30. Pet: No pet (138x19)
- 31. Open the world map (178x178)
- 32. Alerts (40x40)

#### Gear tab: a bag weapon compared -- [desktop/140-gear-compare.jpg](desktop/140-gear-compare.jpg) ([with numbered boxes](desktop/140-gear-compare.labels.jpg))

With the bag filtered to swords, a spare sword in the bag tapped: its blue ring, and the card (wearing the same blue) showing it -- its framed picture, its name in its grade's colour, its stars and "Hardness N/5" (no "Copper · Greatsword" subtitle), then its numbers as large pills two to a row, each with the change against the sword in its slot inside it (a green ▲ +N, a red ▼ -N, or "--" for the same), ONE gold button at its foot (Equip) with a "⋯" beside it for the rest (Drop, Pin, Inspect where they apply); the name always whole (smaller rather than cut) -- no Sell in the Gear tab. Tapping it again, or the bag's empty space, brings the overview back.

Design notes: [The Gear tab](DESIGN-NOTES.md#the-gear-tab)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Minimize dashboard (56x44)
- 9. Bro (126x44)
- 10. Points (124x44)
- 11. Quests (124x44)
- 12. Leaderboards (124x44)
- 13. Codex (124x44)
- 14. More (124x44)
- 15. Filter: Swords (72x32)
- 16. Clear the filter (26x32)
- 17. 2,550 coins (34x32)
- 18. Test Great Sword (44x44)
- 19. Copper Great Sword (44x44)
- 20. Close the details (36x36)
- 21. Equip (268x32)
- 22. Sword, empty (44x44)
- 23. Bow: Pine Bow (44x44)
- 24. Staff: Pine Staff (44x44)
- 25. Chest, empty (44x44)
- 26. Legs, empty (44x44)
- 27. Cape, empty (44x44)
- 28. Shield, empty (44x44)
- 29. Amulet, empty (44x44)
- 30. Gem, empty (44x44)
- 31. Pet: No pet (138x19)
- 32. Open the world map (178x178)
- 33. Alerts (40x40)

#### Gear tab: the card's "⋯" open -- [desktop/141-gear-more.jpg](desktop/141-gear-more.jpg) ([with numbered boxes](desktop/141-gear-more.labels.jpg))

A material in the bag picked, then the card's "⋯" (at its foot) tapped: a list over the card, never beside it, of what the piece can do besides its gold button -- Pin, Drop, Inspect where it has them, never Sell -- with a ✕ (Esc) that shuts it and keeps the pick.  A piece you can wear has no "⋯" (v2.3.4191, the owner): its gold Equip alone.

Design notes: [The Gear tab](DESIGN-NOTES.md#the-gear-tab)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Minimize dashboard (56x44)
- 9. Bro (126x44)
- 10. Points (124x44)
- 11. Quests (124x44)
- 12. Leaderboards (124x44)
- 13. Codex (124x44)
- 14. More (124x44)
- 15. Filter: All Items (101x32)
- 16. 2,550 coins (34x32)
- 17. Test Staff (44x44)
- 18. Test Bow (44x44)
- 19. Test Great Sword (44x44)
- 20. Copper Great Sword (44x44)
- 21. slime-remnants (44x44)
- 22. Pine Shield (44x44)
- 23. Iron Greaves (44x44)
- 24. Copper Greaves (44x44)
- 25. Iron Torso (44x44)
- 26. Close the details (36x36) -- covered by button[data-esc] "Close"
- 27. More actions (40x32) -- covered by div[data-gear-more-menu] "MORE ✕ Drop Pin"
- 28. Close (28x26)
- 29. Drop (260x30)
- 30. Pin (260x30)
- 31. Sword, empty (44x44)
- 32. Bow: Pine Bow (44x44)
- 33. Staff: Pine Staff (44x44)
- 34. Chest, empty (44x44)
- 35. Legs, empty (44x44)
- 36. Cape, empty (44x44)
- 37. Shield, empty (44x44)
- 38. Amulet, empty (44x44)
- 39. Gem, empty (44x44)
- 40. Pet: No pet (138x19)
- 41. Open the world map (178x178)
- 42. Alerts (40x40)

#### Gear tab: a material picked -- [desktop/142-gear-material.jpg](desktop/142-gear-material.jpg) ([with numbered boxes](desktop/142-gear-material.labels.jpg))

A stack in the bag (an ore, a fish, a log) picked: the card shows its framed picture, its name, one white star, "Qty N", and at most two lines of what it is for ("Smelt 1 into a Copper Bar at the Blacksmith"); its main action gold at the foot where it has one (Light fire, Eat, Drink), and Drop and Pin behind "⋯".

Design notes: [The Gear tab](DESIGN-NOTES.md#the-gear-tab)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Minimize dashboard (56x44)
- 9. Bro (126x44)
- 10. Points (124x44)
- 11. Quests (124x44)
- 12. Leaderboards (124x44)
- 13. Codex (124x44)
- 14. More (124x44)
- 15. Filter: All Items (101x32)
- 16. 2,550 coins (34x32)
- 17. Test Staff (44x44)
- 18. Test Bow (44x44)
- 19. Test Great Sword (44x44)
- 20. Copper Great Sword (44x44)
- 21. slime-remnants (44x44)
- 22. Pine Shield (44x44)
- 23. Iron Greaves (44x44)
- 24. Copper Greaves (44x44)
- 25. Iron Torso (44x44)
- 26. Close the details (36x36)
- 27. More actions (40x32)
- 28. Sword, empty (44x44)
- 29. Bow: Pine Bow (44x44)
- 30. Staff: Pine Staff (44x44)
- 31. Chest, empty (44x44)
- 32. Legs, empty (44x44)
- 33. Cape, empty (44x44)
- 34. Shield, empty (44x44)
- 35. Amulet, empty (44x44)
- 36. Gem, empty (44x44)
- 37. Pet: No pet (138x19)
- 38. Open the world map (178x178)
- 39. Alerts (40x40)

#### Gear tab: the filter menu -- [desktop/143-gear-filter-open.jpg](desktop/143-gear-filter-open.jpg) ([with numbered boxes](desktop/143-gear-filter-open.labels.jpg))

The filter pill tapped: a menu drops down over the bag panel only (the other two panels stay put), its rows in groups (Weapons: Swords, Bows, Staffs; Armour: Chest, Legs, Capes, Shields, Amulets; Gems & shards, Ore & bars, Wood, Crops & seeds, Fish, Food & drinks, Potions, Quest items, Other), each with its count, a group you hold nothing of greyed; its ✕ (Esc) closes it.

Design notes: [The Gear tab](DESIGN-NOTES.md#the-gear-tab)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Minimize dashboard (56x44)
- 9. Bro (126x44)
- 10. Points (124x44)
- 11. Quests (124x44)
- 12. Leaderboards (124x44)
- 13. Codex (124x44)
- 14. More (124x44)
- 15. Filter: All Items (101x32)
- 16. 2,550 coins (34x32)
- 17. Test Staff (44x44) -- covered by span "All items"
- 18. Test Bow (44x44) -- covered by span "All items"
- 19. Test Great Sword (44x44) -- covered by button[data-gear-filter-row=all] "All items 18"
- 20. Copper Great Sword (44x44) -- covered by span "Armour"
- 21. slime-remnants (44x44) -- covered by span "Armour"
- 22. Pine Shield (44x44) -- covered by button[data-gear-group=armour] "Armour 5 ›"
- 23. Iron Greaves (44x44) -- covered by button[data-gear-group=supplies] "Supplies 5 ›"
- 24. Copper Greaves (44x44) -- covered by button[data-gear-group=supplies] "Supplies 5 ›"
- 25. Iron Torso (44x44) -- covered by button[data-gear-group=supplies] "Supplies 5 ›"
- 26. Close the filter menu (24x23)
- 27. All items 18 (132x22)
- 28. Weapons 4 › (132x22)
- 29. Armour 5 › (132x22)
- 30. Materials 4 › (132x22)
- 31. Supplies 5 › (132x22)
- 32. Info (130x18)
- 33. Skills (130x18)
- 34. Sword, level 1: its stats and points (87x37)
- 35. Bow, level 1: its stats and points (87x37)
- 36. Staff, level 1: its stats and points (87x37)
- 37. Sword, empty (44x44)
- 38. Bow: Pine Bow (44x44)
- 39. Staff: Pine Staff (44x44)
- 40. Chest, empty (44x44)
- 41. Legs, empty (44x44)
- 42. Cape, empty (44x44)
- 43. Shield, empty (44x44)
- 44. Amulet, empty (44x44)
- 45. Gem, empty (44x44)
- 46. Pet: No pet (138x19)
- 47. Open the world map (178x178)
- 48. Alerts (40x40)

#### Gear tab: a filter with nothing in it -- [desktop/144-gear-filter-empty.jpg](desktop/144-gear-filter-empty.jpg) ([with numbered boxes](desktop/144-gear-filter-empty.labels.jpg))

Potions picked from the menu with none in the bag: never a mysterious empty bag -- "No potions in your bag" and a Show all button; the pill reads "Filter: Potions" with its ×.

Design notes: [The Gear tab](DESIGN-NOTES.md#the-gear-tab)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Minimize dashboard (56x44)
- 9. Bro (126x44)
- 10. Points (124x44)
- 11. Quests (124x44)
- 12. Leaderboards (124x44)
- 13. Codex (124x44)
- 14. More (124x44)
- 15. Filter: Potions (72x32)
- 16. Clear the filter (26x32)
- 17. 2,550 coins (34x32)
- 18. Show all (75x32)
- 19. Info (130x18)
- 20. Skills (130x18)
- 21. Sword, level 1: its stats and points (87x37)
- 22. Bow, level 1: its stats and points (87x37)
- 23. Staff, level 1: its stats and points (87x37)
- 24. Sword, empty (44x44)
- 25. Bow: Pine Bow (44x44)
- 26. Staff: Pine Staff (44x44)
- 27. Chest, empty (44x44)
- 28. Legs, empty (44x44)
- 29. Cape, empty (44x44)
- 30. Shield, empty (44x44)
- 31. Amulet, empty (44x44)
- 32. Gem, empty (44x44)
- 33. Pet: No pet (138x19)
- 34. Open the world map (178x178)
- 35. Alerts (40x40)

#### A fish weighed (the weigh-in card) -- [desktop/145-fish-weigh.jpg](desktop/145-fish-weigh.jpg) ([with numbered boxes](desktop/145-fish-weigh.labels.jpg))

Inspect on a fish in the bag: the server weighs one catch of it, and this card says the weight, your best of that kind, a place on its board and how many more you have to weigh, with Records for the boards.

Design notes: [Rare fish: the weigh-in card and Biggest fish](DESIGN-NOTES.md#rare-fish-the-weigh-in-card-and-biggest-fish)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Close (44x40)
- 7. Records (64x44)
- 8. Hide the keyboard controls (H) (252x22)
- 9. More keys (49x17)
- 10. Minimize dashboard (56x44)
- 11. Bro (126x44)
- 12. Points (124x44)
- 13. Quests (124x44)
- 14. Leaderboards (124x44)
- 15. Codex (124x44)
- 16. More (124x44)
- 17. Filter: All Items (101x32)
- 18. 2,550 coins (34x32)
- 19. fish_trout_albino (44x44)
- 20. Test Staff (44x44)
- 21. Test Bow (44x44)
- 22. Test Great Sword (44x44)
- 23. Copper Great Sword (44x44)
- 24. slime-remnants (44x44)
- 25. Pine Shield (44x44)
- 26. Iron Greaves (44x44)
- 27. Copper Greaves (44x44)
- 28. Info (130x18)
- 29. Skills (130x18)
- 30. Sword, level 1: its stats and points (87x37)
- 31. Bow, level 1: its stats and points (87x37)
- 32. Staff, level 1: its stats and points (87x37)
- 33. Sword, empty (44x44)
- 34. Bow: Pine Bow (44x44)
- 35. Staff: Pine Staff (44x44)
- 36. Chest, empty (44x44)
- 37. Legs, empty (44x44)
- 38. Cape, empty (44x44)
- 39. Shield, empty (44x44)
- 40. Amulet, empty (44x44)
- 41. Gem, empty (44x44)
- 42. Pet: No pet (138x19)
- 43. Open the world map (178x178)
- 44. Alerts (40x40)

#### Leaderboards: Biggest fish -- [desktop/146-fish-board.jpg](desktop/146-fish-board.jpg) ([with numbered boxes](desktop/146-fish-board.labels.jpg))

Leaderboards, Records, Biggest fish: the ten heaviest of each kind of fish weighed, one row a player, the face, the name and level, and the kilos (an albino or a large one says so).

Design notes: [Rare fish: the weigh-in card and Biggest fish](DESIGN-NOTES.md#rare-fish-the-weigh-in-card-and-biggest-fish)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Show the next fish (142x20)
- 9. All Ranks (97x30)
- 10. Close (56x44)
- 11. Bro (124x44)
- 12. Points (124x44)
- 13. Quests (124x44)
- 14. Leaderboards (126x44)
- 15. Codex (124x44)
- 16. More (124x44)
- 17. Open the world map (178x178)
- 18. Alerts (40x40)

#### A mystery piece in the bag -- [desktop/147-bag-unrevealed.jpg](desktop/147-bag-unrevealed.jpg) ([with numbered boxes](desktop/147-bag-unrevealed.labels.jpg))

A rare-or-better drop waiting in the bag as a "?": its silhouette on the rare-blue edge, and its card with Reveal and Equip.

Design notes: [A mystery piece in the bag](DESIGN-NOTES.md#a-mystery-piece-in-the-bag)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Minimize dashboard (56x44)
- 9. Bro (126x44)
- 10. Points (124x44)
- 11. Quests (124x44)
- 12. Leaderboards (124x44)
- 13. Codex (124x44)
- 14. More (124x44)
- 15. Filter: All Items (101x32)
- 16. 2,550 coins (34x32)
- 17. Iron Torso (44x44)
- 18. fish_trout_albino (44x44)
- 19. Test Staff (44x44)
- 20. Test Bow (44x44)
- 21. Test Great Sword (44x44)
- 22. Copper Great Sword (44x44)
- 23. slime-remnants (44x44)
- 24. Pine Shield (44x44)
- 25. Iron Greaves (44x44)
- 26. Close the details (36x36)
- 27. Reveal (224x32)
- 28. More actions (40x32)
- 29. Sword, empty (44x44)
- 30. Bow: Pine Bow (44x44)
- 31. Staff: Pine Staff (44x44)
- 32. Chest, empty (44x44)
- 33. Legs, empty (44x44)
- 34. Cape, empty (44x44)
- 35. Shield, empty (44x44)
- 36. Amulet, empty (44x44)
- 37. Gem, empty (44x44)
- 38. Pet: No pet (138x19)
- 39. Open the world map (178x178)
- 40. Alerts (40x40)

### Buildings (BroTown)

#### At a building's door -- [desktop/148-near-door.jpg](desktop/148-near-door.jpg) ([with numbered boxes](desktop/148-near-door.labels.jpg))

Standing at the foot of a building's steps: the Enter button over the name on its sign (a phone) -- E does the same on a computer.

Design notes: [Building doors and the Enter button](DESIGN-NOTES.md#building-doors-and-the-enter-button)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. E ENTER BANK (106x38)
- 3. Ride the skateboard (48x48)
- 4. Switch to Fists (40x40)
- 5. Weapon in hand: Pine Bow (40x40)
- 6. Switch to Pine Staff (40x40)
- 7. Hide the keyboard controls (H) (252x22)
- 8. Expand dashboard (56x44)
- 9. Bro (126x44)
- 10. Points (124x44)
- 11. Quests (124x44)
- 12. Leaderboards (124x44)
- 13. Codex (124x44)
- 14. More (124x44)
- 15. Open the world map (178x178)
- 16. Alerts (40x40)

#### Digging a plot in town -- [desktop/149-town-plot.jpg](desktop/149-town-plot.jpg) ([with numbered boxes](desktop/149-town-plot.labels.jpg))

Standing on open grass in BroTown with a shovel in the bag: a faint square on the ground just in front of you where a plot can go, and the Dig button (E on a computer). On a plot of yours the same button takes its next step (Plant, Water, Fertilize, Harvest), with Fill in beside it on one not planted.

Design notes: [Digging and working a plot in town (v2.3.7005, card FRM PR 5)](DESIGN-NOTES.md#digging-and-working-a-plot-in-town-v237005-card-frm-pr-5)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Dig (73x38)
- 3. Ride the skateboard (48x48)
- 4. Switch to Fists (40x40)
- 5. Hide the keyboard controls (H) (252x22)
- 6. Expand dashboard (56x44)
- 7. Bro (126x44)
- 8. Points (124x44)
- 9. Quests (124x44)
- 10. Leaderboards (124x44)
- 11. Codex (124x44)
- 12. More (124x44)
- 13. Open the world map (178x178)
- 14. Alerts (40x40)

#### Digging in town with no shovel -- [desktop/150-town-plot-noshovel.jpg](desktop/150-town-plot-noshovel.jpg) ([with numbered boxes](desktop/150-town-plot-noshovel.labels.jpg))

On open grass in BroTown with no shovel in the bag: no square on the ground, and the farm's button says "Dig: needs a shovel"; a press says where to get one (Farmer Bro gives one, the Feed & Seed sells one).

Design notes: [Digging and working a plot in town (v2.3.7005, card FRM PR 5)](DESIGN-NOTES.md#digging-and-working-a-plot-in-town-v237005-card-frm-pr-5)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Dig: needs a shovel (157x38)
- 3. Ride the skateboard (48x48)
- 4. Hide the keyboard controls (H) (252x22)
- 5. Expand dashboard (56x44)
- 6. Bro (126x44)
- 7. Points (124x44)
- 8. Quests (124x44)
- 9. Leaderboards (124x44)
- 10. Codex (124x44)
- 11. More (124x44)
- 12. Open the world map (178x178)
- 13. Alerts (40x40)

#### A plot of yours in town, just dug -- [desktop/151-town-plot-mine.jpg](desktop/151-town-plot-mine.jpg) ([with numbered boxes](desktop/151-town-plot-mine.labels.jpg))

A plot you have just dug in BroTown: dug soil with "Your plot (1 of 6)" and "Needs Planting" over it, and the farm's button on its next step, Plant (the seed picker with more than one kind of seed), with Fill in beside it to give the plot back to grass.

Design notes: [Digging and working a plot in town (v2.3.7005, card FRM PR 5)](DESIGN-NOTES.md#digging-and-working-a-plot-in-town-v237005-card-frm-pr-5)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Plant Carrot (120x38)
- 3. Fill in (85x38)
- 4. Ride the skateboard (48x48)
- 5. Switch to Pine Staff (40x40) -- partly covered by button[data-farm-step=plant] "Plant Carrot"
- 6. Hide the keyboard controls (H) (252x22)
- 7. Expand dashboard (56x44)
- 8. Bro (126x44)
- 9. Points (124x44)
- 10. Quests (124x44)
- 11. Leaderboards (124x44)
- 12. Codex (124x44)
- 13. More (124x44)
- 14. Open the world map (178x178)
- 15. Alerts: 2 new (40x40)

#### Blacksmith (forge) -- [desktop/152-building-forge.jpg](desktop/152-building-forge.jpg) ([with numbered boxes](desktop/152-building-forge.labels.jpg))

The Blacksmith: smithing weapons and armour, hardening, smelting and salvage, its room behind the menu.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The Blacksmith (forge)](DESIGN-NOTES.md#the-blacksmith-forge)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. Smelt (85x48)
- 3. Forge (85x48)
- 4. Armor (85x48)
- 5. Upgrade (85x48)
- 6. Salvage (85x48)
- 7. Smelt (84x44)
- 8. All (9) (84x44)
- 9. Hide the keyboard controls (H) (252x22)
- 10. Expand dashboard (56x44)
- 11. Bro (126x44)
- 12. Points (124x44)
- 13. Quests (124x44)
- 14. Leaderboards (124x44)
- 15. Codex (124x44)
- 16. More (124x44)
- 17. Alerts: 2 new (40x40)

#### Woodworker -- [desktop/153-building-woodwork.jpg](desktop/153-building-woodwork.jpg) ([with numbered boxes](desktop/153-building-woodwork.labels.jpg))

The Woodworker: bows, staffs, traps and hardened wood.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The Woodworker](DESIGN-NOTES.md#the-woodworker)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. Bow (85x48)
- 3. Staff (85x48)
- 4. Hardened (85x48)
- 5. Upgrade (85x48)
- 6. Traps (85x48)
- 7. Hide the keyboard controls (H) (252x22)
- 8. Expand dashboard (56x44)
- 9. Bro (126x44)
- 10. Points (124x44)
- 11. Quests (124x44)
- 12. Leaderboards (124x44)
- 13. Codex (124x44)
- 14. More (124x44)
- 15. Alerts: 2 new (40x40)

#### Gem Works: cut gems -- [desktop/154-building-gemcut.jpg](desktop/154-building-gemcut.jpg) ([with numbered boxes](desktop/154-building-gemcut.labels.jpg))

The Gem Works on its Cut gems tab: shards to gems -- a row a land to crack its shards for raw gems, three raw gems combined into an elemental gem, the Rare Gem cut into any.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The Gem Works (cut gems, set gems)](DESIGN-NOTES.md#the-gem-works-cut-gems-set-gems)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. Cut gems Shards to gems (217x49)
- 3. Set gems Gems into gear (217x49)
- 4. Crack (58x44)
- 5. All 12 (58x44)
- 6. Crack (58x44)
- 7. All 12 (58x44)
- 8. Crack (58x44)
- 9. All 12 (58x44)
- 10. Crack (58x44)
- 11. All 12 (58x44)
- 12. Crack (58x44)
- 13. All 12 (58x44)
- 14. Crack (58x44)
- 15. All 12 (58x44)
- 16. Hide the keyboard controls (H) (252x22)
- 17. Expand dashboard (56x44)
- 18. Bro (126x44)
- 19. Points (124x44)
- 20. Quests (124x44)
- 21. Leaderboards (124x44)
- 22. Codex (124x44)
- 23. More (124x44)
- 24. Alerts: 2 new (40x40)

#### Gem Works: set gems -- [desktop/155-building-enchant.jpg](desktop/155-building-enchant.jpg) ([with numbered boxes](desktop/155-building-enchant.labels.jpg))

The Gem Works on its Set gems tab (the enchanter).

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The Gem Works (cut gems, set gems)](DESIGN-NOTES.md#the-gem-works-cut-gems-set-gems)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. Cut gems Shards to gems (217x49)
- 3. Set gems Gems into gear (217x49)
- 4. Hide the keyboard controls (H) (252x22)
- 5. Expand dashboard (56x44)
- 6. Bro (126x44)
- 7. Points (124x44)
- 8. Quests (124x44)
- 9. Leaderboards (124x44)
- 10. Codex (124x44)
- 11. More (124x44)
- 12. Alerts: 2 new (40x40)

#### Cookhouse -- [desktop/156-building-cook.jpg](desktop/156-building-cook.jpg) ([with numbered boxes](desktop/156-building-cook.labels.jpg))

The Cookhouse: recipes to cook from what you carry.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The Cookhouse](DESIGN-NOTES.md#the-cookhouse)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. Hide the keyboard controls (H) (252x22)
- 3. Expand dashboard (56x44)
- 4. Bro (126x44)
- 5. Points (124x44)
- 6. Quests (124x44)
- 7. Leaderboards (124x44)
- 8. Codex (124x44)
- 9. More (124x44)
- 10. Alerts: 2 new (40x40)

#### Gambling Den -- [desktop/157-building-gamble.jpg](desktop/157-building-gamble.jpg) ([with numbered boxes](desktop/157-building-gamble.labels.jpg))

The Gambling Den: the free daily spin and the games.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The Gambling Den and daily rewards](DESIGN-NOTES.md#the-gambling-den-and-daily-rewards)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. 10g (45x44)
- 3. 50g (45x44)
- 4. 100g (51x44)
- 5. 500g (51x44)
- 6. 1000g (58x44)
- 7. Hide the keyboard controls (H) (252x22)
- 8. Expand dashboard (56x44)
- 9. Bro (126x44)
- 10. Points (124x44)
- 11. Quests (124x44)
- 12. Leaderboards (124x44)
- 13. Codex (124x44)
- 14. More (124x44)
- 15. Alerts: 2 new (40x40)

#### Daily rewards -- [desktop/158-daily-rewards.jpg](desktop/158-daily-rewards.jpg) ([with numbered boxes](desktop/158-daily-rewards.labels.jpg))

The Daily Rewards window (from the Gambling Den, or the "Daily rewards" card on the Quests page): the login streak and the free daily spin.

Design notes: [The Gambling Den and daily rewards](DESIGN-NOTES.md#the-gambling-den-and-daily-rewards)

Controls (numbers as in the .labels picture):

- 1. Close (44x36)

#### Free daily spin (login wheel) -- [desktop/159-login-spin.jpg](desktop/159-login-spin.jpg) ([with numbered boxes](desktop/159-login-spin.labels.jpg))

The login wheel: the green FREE DAILY SPIN plate, the wheel with its gold amounts (100 about half of it, a thin 10K), the fixed pointer at the top and one big SPIN button.  It opens by itself once the loading screen and a new character's first steps are over, once a day per account; this picture opens it by hand.

Design notes: [The login wheel (free daily spin)](DESIGN-NOTES.md#the-login-wheel-free-daily-spin)

Controls (numbers as in the .labels picture):

- 1. Close (44x44)
- 2. SPIN (300x56)
- 3. Open the world map (178x178)

#### Feed & Seed -- [desktop/160-building-farm.jpg](desktop/160-building-farm.jpg) ([with numbered boxes](desktop/160-building-farm.labels.jpg))

The Feed & Seed: visit your farm, buy seeds, the order board.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The Feed & Seed and the Land Office](DESIGN-NOTES.md#the-feed--seed-and-the-land-office)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. VISIT YOUR FARM (444x60)
- 3. 🌱 Buy (218x44)
- 4. 📜 Deliver (218x44)
- 5. +1 2 (68x44)
- 6. +5 10 (68x44)
- 7. +1 3 (68x44)
- 8. +5 15 (68x44)
- 9. +1 5 (68x44)
- 10. Hide the keyboard controls (H) (252x22)
- 11. Expand dashboard (56x44)
- 12. Bro (126x44)
- 13. Points (124x44)
- 14. Quests (124x44)
- 15. Leaderboards (124x44)
- 16. Codex (124x44)
- 17. More (124x44)
- 18. Alerts: 2 new (40x40)

#### Land Office -- [desktop/161-building-farmhome.jpg](desktop/161-building-farmhome.jpg) ([with numbered boxes](desktop/161-building-farmhome.labels.jpg))

The Land Office: the trip to your own farm.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The Feed & Seed and the Land Office](DESIGN-NOTES.md#the-feed--seed-and-the-land-office)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. 🚶 TRAVEL TO FARM (440x48)
- 3. Cancel (440x40)
- 4. Hide the keyboard controls (H) (252x22)
- 5. Expand dashboard (56x44)
- 6. Bro (126x44)
- 7. Points (124x44)
- 8. Quests (124x44)
- 9. Leaderboards (124x44)
- 10. Codex (124x44)
- 11. More (124x44)
- 12. Alerts: 2 new (40x40)

#### Bank -- [desktop/162-building-bank.jpg](desktop/162-building-bank.jpg) ([with numbered boxes](desktop/162-building-bank.labels.jpg))

The Bank's vault: your gold and the vault's, put in and taken out by 10, 100, All or a typed amount; the vault (48 kinds) and your bag, a tap moving an item, a stack asking how many.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The Bank, the market and the Auction House](DESIGN-NOTES.md#the-bank-the-market-and-the-auction-house)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. 10 (36x34)
- 3. 100 (43x34)
- 4. All (37x34)
- 5. Put in amount (244x34)
- 6. Take out amount (244x34)
- 7. Woodcutting Axe x1 (48x48)
- 8. Fishing Pole x1 (48x48)
- 9. Mining Pickaxe x1 (48x48)
- 10. Pine Log x12 (48x48)
- 11. Copper Ore x9 (48x48)
- 12. Minnow x9 (48x48)
- 13. Copper Bar x4 (48x48)
- 14. Garden Stew x2 (48x48)
- 15. Slime Remains x4 (48x48)
- 16. Albino Trout x2 (48x48)
- 17. Farming Shovel x1 (48x48)
- 18. Carrot Seeds x1 (48x48)
- 19. Frost x12 (48x48)
- 20. Ember x12 (48x48)
- 21. Sky x12 (48x48)
- 22. Hollows x12 (48x48)
- 23. Thunder x12 (48x48)
- 24. Tidal x12 (48x48)
- 25. Mist x12 (48x48)
- 26. Verdant x12 (48x48)
- 27. Raw Flame Gem x4 (48x48)
- 28. Raw Frost Gem x4 (48x48)
- 29. Raw Water Gem x4 (48x48)
- 30. Raw Venom Gem x4 (48x48)
- 31. Hide the keyboard controls (H) (252x22)
- 32. Expand dashboard (56x44)
- 33. Bro (126x44)
- 34. Points (124x44)
- 35. Quests (124x44)
- 36. Leaderboards (124x44)
- 37. Codex (124x44)
- 38. More (124x44)
- 39. Alerts: 4 new (40x40)

#### General Store (market) -- [desktop/163-building-exchange.jpg](desktop/163-building-exchange.jpg) ([with numbered boxes](desktop/163-building-exchange.labels.jpg))

The General Store's Marketplace: an order book where players post buy and sell orders for kinds of gear, with a way to the Auction House at its top.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The Bank, the market and the Auction House](DESIGN-NOTES.md#the-bank-the-market-and-the-auction-house)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. AUCTION HOUSE Buy now or bid › (440x44)
- 3. Buy (144x44)
- 4. Sell (144x44)
- 5. My Orders (144x44)
- 6. Weapons (107x44)
- 7. Armor (107x44)
- 8. Shields (107x44)
- 9. Amulets (107x44)
- 10. Great Sword (144x44)
- 11. Bow (144x44)
- 12. Staff (144x44)
- 13. FILTERS: Iron · Any element › (440x44)
- 14. field: 100 (84x44)
- 15. Place Buy Order (100G) (440x44)
- 16. ↻ (44x44)
- 17. Hide the keyboard controls (H) (252x22)
- 18. Expand dashboard (56x44)
- 19. Bro (126x44)
- 20. Points (124x44)
- 21. Quests (124x44)
- 22. Leaderboards (124x44)
- 23. Codex (124x44)
- 24. More (124x44)
- 25. Alerts: 4 new (40x40)

#### Auction House -- [desktop/164-building-auctionhouse.jpg](desktop/164-building-auctionhouse.jpg) ([with numbered boxes](desktop/164-building-auctionhouse.labels.jpg))

The Auction House: its clerk behind the counter and its one button, Market, which opens the players' listings and bids.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The Bank, the market and the Auction House](DESIGN-NOTES.md#the-bank-the-market-and-the-auction-house)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. MARKET Buy, sell, and bid with players (440x72)
- 3. Hide the keyboard controls (H) (252x22)
- 4. Expand dashboard (56x44)
- 5. Bro (126x44)
- 6. Points (124x44)
- 7. Quests (124x44)
- 8. Leaderboards (124x44)
- 9. Codex (124x44)
- 10. More (124x44)
- 11. Alerts: 4 new (40x40)

#### Saloon -- [desktop/165-building-party.jpg](desktop/165-building-party.jpg) ([with numbered boxes](desktop/165-building-party.labels.jpg))

The Saloon: your party and finding one.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The halls: Saloon, Post Office, Sheriff, Guild Hall, Town Hall, Hotel, arena](DESIGN-NOTES.md#the-halls-saloon-post-office-sheriff-guild-hall-town-hall-hotel-arena)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. Alliance board › (440x40)
- 3. Invite a player Pick a player, then click Invite to Party on (440x61)
- 4. Hide the keyboard controls (H) (252x22)
- 5. Expand dashboard (56x44)
- 6. Bro (126x44)
- 7. Points (124x44)
- 8. Quests (124x44)
- 9. Leaderboards (124x44)
- 10. Codex (124x44)
- 11. More (124x44)
- 12. Alerts: 4 new (40x40)

#### Post Office -- [desktop/166-building-post.jpg](desktop/166-building-post.jpg) ([with numbered boxes](desktop/166-building-post.labels.jpg))

The Post Office: your mail and friends' messages.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The halls: Saloon, Post Office, Sheriff, Guild Hall, Town Hall, Hotel, arena](DESIGN-NOTES.md#the-halls-saloon-post-office-sheriff-guild-hall-town-hall-hotel-arena)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. Messages from friends Write to a friend. They read it when t (440x61)
- 3. Hide the keyboard controls (H) (252x22)
- 4. Expand dashboard (56x44)
- 5. Bro (126x44)
- 6. Points (124x44)
- 7. Quests (124x44)
- 8. Leaderboards (124x44)
- 9. Codex (124x44)
- 10. More (124x44)
- 11. Alerts: 4 new (40x40)

#### Sheriff's Office -- [desktop/167-building-sheriff.jpg](desktop/167-building-sheriff.jpg) ([with numbered boxes](desktop/167-building-sheriff.labels.jpg))

The Sheriff's Office: the player list (duels start from a player's card) and the arena sign-up.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The halls: Saloon, Post Office, Sheriff, Guild Hall, Town Hall, Hotel, arena](DESIGN-NOTES.md#the-halls-saloon-post-office-sheriff-guild-hall-town-hall-hotel-arena)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. Duel a player Pick a player, then click Duel on their card › (440x61)
- 3. The arena Sign up for the gladiator arena › (440x61)
- 4. Hide the keyboard controls (H) (252x22)
- 5. Expand dashboard (56x44)
- 6. Bro (126x44)
- 7. Points (124x44)
- 8. Quests (124x44)
- 9. Leaderboards (124x44)
- 10. Codex (124x44)
- 11. More (124x44)
- 12. Alerts: 4 new (40x40)

#### Guild Hall -- [desktop/168-building-guildhall.jpg](desktop/168-building-guildhall.jpg) ([with numbered boxes](desktop/168-building-guildhall.labels.jpg))

The Guild Hall: a row saying clans are parties now (made in the Saloon), and the skill guilds.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The halls: Saloon, Post Office, Sheriff, Guild Hall, Town Hall, Hotel, arena](DESIGN-NOTES.md#the-halls-saloon-post-office-sheriff-guild-hall-town-hall-hotel-arena)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. Party Make a party in the Tavern; at 20 active members it is (440x61)
- 3. Skill guilds Your rank in each life skill’s guild, and its q (440x61)
- 4. Hide the keyboard controls (H) (252x22)
- 5. Expand dashboard (56x44)
- 6. Bro (126x44)
- 7. Points (124x44)
- 8. Quests (124x44)
- 9. Leaderboards (124x44)
- 10. Codex (124x44)
- 11. More (124x44)
- 12. Alerts: 4 new (40x40)

#### Town Board -- [desktop/169-building-townhall.jpg](desktop/169-building-townhall.jpg) ([with numbered boxes](desktop/169-building-townhall.labels.jpg))

The town board (v2.3.3766; on the square's noticeboard since v2.3.3899, the Town Hall's door opens nothing): the board of everything to do in the world, under eight headings (v2.3.3801: the owner's review's), a line under every tile, the leaderboard, the world map, the Codex and Journey at its foot.

Design notes: [The Town Hall's board and the map pins](DESIGN-NOTES.md#the-town-halls-board-and-the-map-pins), [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. Quests (62x32)
- 3. Explore the Lands (120x32)
- 4. Dungeons (79x32)
- 5. Fight (53x32)
- 6. Craft & Grow (93x32)
- 7. Trade & Bank (96x32)
- 8. Gambling (77x32)
- 9. Town Life (77x32)
- 10. Mayor’s Story Main story quests (148x110)
- 11. Town Quests Help the townsfolk (148x110)
- 12. Guild Hall 10 skill guilds (148x110)
- 13. Earth Forest West · Flora (148x110)
- 14. Flame Fields North · Fire (148x110)
- 15. Frost Ridge NW · Frost (148x110)
- 16. Wind Dunes NE · Wind (148x110)
- 17. Stone Hollows East · Stone (148x110)
- 18. Electric Foundry SE · Storm (148x110)
- 19. Water Caves South · Water (148x110)
- 20. Poison Forest SW · Venom (148x110)
- 21. Hide the keyboard controls (H) (252x22)
- 22. Expand dashboard (56x44)
- 23. Bro (126x44)
- 24. Points (124x44)
- 25. Quests (124x44)
- 26. Leaderboards (124x44)
- 27. Codex (124x44)
- 28. More (124x44)
- 29. Alerts: 4 new (40x40)

#### Town Board: a page -- [desktop/170-building-townhall-page.jpg](desktop/170-building-townhall-page.jpg) ([with numbered boxes](desktop/170-building-townhall-page.labels.jpg))

A page of the town board (v2.3.3766): what the arena is, where it is, and the Red pin and Blue pin buttons.

Design notes: [The Town Hall's board and the map pins](DESIGN-NOTES.md#the-town-halls-board-and-the-map-pins), [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. ‹ All things to do (114x36)
- 3. Red pin (381x48)
- 4. Blue pin (381x48)
- 5. Hide the keyboard controls (H) (252x22)
- 6. Expand dashboard (56x44)
- 7. Bro (126x44)
- 8. Points (124x44)
- 9. Quests (124x44)
- 10. Leaderboards (124x44)
- 11. Codex (124x44)
- 12. More (124x44)
- 13. Alerts: 4 new (40x40)

#### Town Board: a page with one action -- [desktop/171-building-townhall-action.jpg](desktop/171-building-townhall-action.jpg) ([with numbered boxes](desktop/171-building-townhall-action.labels.jpg))

A page of the town board with no one place (v2.3.3801): Town Quests -- what they are, look for the gold "!", and one button, Open Quests, in place of the pins.

Design notes: [The Town Hall's board and the map pins](DESIGN-NOTES.md#the-town-halls-board-and-the-map-pins), [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. ‹ All things to do (114x36)
- 3. Open Quests (770x48)
- 4. Hide the keyboard controls (H) (252x22)
- 5. Expand dashboard (56x44)
- 6. Bro (126x44)
- 7. Points (124x44)
- 8. Quests (124x44)
- 9. Leaderboards (124x44)
- 10. Codex (124x44)
- 11. More (124x44)
- 12. Alerts: 4 new (40x40)

#### Hotel -- [desktop/172-building-hotel.jpg](desktop/172-building-hotel.jpg) ([with numbered boxes](desktop/172-building-hotel.labels.jpg))

The Hotel (v2.3.3539): a free rest -- full health, stamina and mana, and Well Rested, +10% combat XP for 30 minutes -- paid by the server.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The halls: Saloon, Post Office, Sheriff, Guild Hall, Town Hall, Hotel, arena](DESIGN-NOTES.md#the-halls-saloon-post-office-sheriff-guild-hall-town-hall-hotel-arena)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. Rest Full health, stamina and mana, then Well Rested › (440x61)
- 3. Hide the keyboard controls (H) (252x22)
- 4. Expand dashboard (56x44)
- 5. Bro (126x44)
- 6. Points (124x44)
- 7. Quests (124x44)
- 8. Leaderboards (124x44)
- 9. Codex (124x44)
- 10. More (124x44)
- 11. Alerts: 4 new (40x40)

#### Gladiator Arena -- [desktop/173-building-arena.jpg](desktop/173-building-arena.jpg) ([with numbered boxes](desktop/173-building-arena.labels.jpg))

The arena window (from the Sheriff's Office).

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The halls: Saloon, Post Office, Sheriff, Guild Hall, Town Hall, Hotel, arena](DESIGN-NOTES.md#the-halls-saloon-post-office-sheriff-guild-hall-town-hall-hotel-arena)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. Enter Arena · 100G (440x44)
- 3. Hide the keyboard controls (H) (252x22)
- 4. Expand dashboard (56x44)
- 5. Bro (126x44)
- 6. Points (124x44)
- 7. Quests (124x44)
- 8. Leaderboards (124x44)
- 9. Codex (124x44)
- 10. More (124x44)
- 11. Alerts: 4 new (40x40)

#### Diego's shop -- [desktop/174-shop-diego.jpg](desktop/174-shop-diego.jpg) ([with numbered boxes](desktop/174-shop-diego.labels.jpg))

Diego, the shopkeeper standing outside the General Store: his shop window, buying and selling.

Design notes: [Diego's shop](DESIGN-NOTES.md#diegos-shop)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Dig (73x38) -- covered by div[data-shop-deal] "Click his shelf to buy · click"
- 3. Switch to Fists (40x40) -- covered by div "Click his shelf to buy · click"
- 4. Weapon in hand: Pine Bow (40x40) -- covered by div "Click his shelf to buy · click"
- 5. Switch to Pine Staff (40x40) -- covered by div "Click his shelf to buy · click"
- 6. Hide the keyboard controls (H) (252x22)
- 7. More keys (49x17)
- 8. Minimize dashboard (56x44)
- 9. Bro (126x44)
- 10. Points (124x44)
- 11. Quests (124x44)
- 12. Leaderboards (124x44)
- 13. Codex (124x44)
- 14. More (124x44)
- 15. Filter: All Items (101x32)
- 16. 2,550 coins (34x32)
- 17. wood_oak (44x44)
- 18. fish_minnow (44x44)
- 19. gem_raw_flora (44x44)
- 20. gem_raw_light (44x44)
- 21. gem_raw_dark (44x44)
- 22. gem_raw_wind (44x44)
- 23. gem_raw_stone (44x44)
- 24. gem_raw_storm (44x44)
- 25. gem_raw_venom (44x44)
- 26. Info (130x18)
- 27. Skills (130x18)
- 28. Sword, level 1: its stats and points (87x37)
- 29. Bow, level 1: its stats and points (87x37)
- 30. Staff, level 1: its stats and points (87x37)
- 31. Sword, empty (44x44)
- 32. Bow: Pine Bow (44x44)
- 33. Staff: Pine Staff (44x44)
- 34. Chest, empty (44x44)
- 35. Legs, empty (44x44)
- 36. Cape, empty (44x44)
- 37. Shield, empty (44x44)
- 38. Amulet, empty (44x44)
- 39. Gem, empty (44x44)
- 40. Pet: No pet (138x19)
- 41. Close (40x40)
- 42. Fishing Pole (68x68)
- 43. Mining Pickaxe (68x68)
- 44. Woodcutting Axe (68x68)

#### Ace's coin flip -- [desktop/175-ace-flip.jpg](desktop/175-ace-flip.jpg) ([with numbered boxes](desktop/175-ace-flip.labels.jpg))

Ace, outside the Gambling Den: his coin flip game.

Design notes: [Ace's coin flip](DESIGN-NOTES.md#aces-coin-flip)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. GOLD (136x39)
- 3. ITEMS (136x39)
- 4. RECORDS (136x39)
- 5. 10 (91x40)
- 6. 212 (91x40)
- 7. 425 (91x40)
- 8. Max 850 (91x40)
- 9. Alerts: 4 new (40x40)

### Maps and chat

#### World map -- [desktop/176-world-map.jpg](desktop/176-world-map.jpg) ([with numbered boxes](desktop/176-world-map.labels.jpg))

The world map (a tap on the minimap; on a phone a FRAME in the middle of the play area, the game dimmed round it, v2.3.7101): the Wheel, its eight lands, where you are, the quest's road, zoom buttons and the compass, and the key bottom left -- its marks little pictures of what they mark (a house, a tent, two peaks, an arch, a flag; zoomed in a horned head for a monster, a fish, a tree, a rock with metal, a person), drawn the same on the map.

Design notes: [The minimap and the world map](DESIGN-NOTES.md#the-minimap-and-the-world-map)

Controls (numbers as in the .labels picture):

- 1. Close the map (46x46)
- 2. Zoom in (46x46)
- 3. Zoom out (46x46)
- 4. Back to you (46x46)

#### World map, your pins -- [desktop/177-world-map-pin.jpg](desktop/177-world-map-pin.jpg) ([with numbered boxes](desktop/177-world-map-pin.labels.jpg))

The world map with both your pins up (a tap on open ground drops one, blue then red; a tap on one lifts it): the blue and the red pin on the map, a dashed line from you to each in its colour, "Remove blue" and "Remove red" at the top, "your pins" in the key; the minimap shows them too, with a solid line to each (v2.3.3879, v2.3.4045).

Design notes: [The minimap and the world map](DESIGN-NOTES.md#the-minimap-and-the-world-map)

Controls (numbers as in the .labels picture):

- 1. Close the map (46x46)
- 2. Zoom in (46x46)
- 3. Zoom out (46x46)
- 4. Back to you (46x46)
- 5. Remove blue (134x44)
- 6. Remove red (127x44)

#### World map, replace which pin? -- [desktop/178-map-pin-replace.jpg](desktop/178-map-pin-replace.jpg) ([with numbered boxes](desktop/178-map-pin-replace.labels.jpg))

Both pins are up and you tap open ground on the world map: a small card under the top chips asks "Replace which pin?" with Blue, Red and Cancel (and a ✕), and a white ghost pin stands where you tapped (v2.3.4045).

Design notes: [The map pins' cards](DESIGN-NOTES.md#the-map-pins-cards)

Controls (numbers as in the .labels picture):

- 1. Close the map (46x46)
- 2. Zoom in (46x46)
- 3. Zoom out (46x46)
- 4. Back to you (46x46)
- 5. Remove blue (134x44)
- 6. Remove red (127x44)
- 7. Cancel (44x44)
- 8. Blue (77x44)
- 9. Red (77x44)
- 10. Cancel (77x44)

#### You reached a pin -- [desktop/179-map-pin-arrive.jpg](desktop/179-map-pin-arrive.jpg) ([with numbered boxes](desktop/179-map-pin-arrive.labels.jpg))

Walking up to one of your pins (within about 160 game px), out of a fight and with no other card up: a small card beside or under the minimap, "You reached the blue pin. Remove it?" with Remove and Keep (and a ✕, which keeps it). Keep leaves the pin up and it never asks again (v2.3.4045).

Design notes: [The map pins' cards](DESIGN-NOTES.md#the-map-pins-cards)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Dig (73x38)
- 3. Ride the skateboard (48x48)
- 4. Switch to Fists (40x40)
- 5. Hide the keyboard controls (H) (252x22)
- 6. Expand dashboard (56x44)
- 7. Bro (126x44)
- 8. Points (124x44)
- 9. Quests (124x44)
- 10. Leaderboards (124x44)
- 11. Codex (124x44)
- 12. More (124x44)
- 13. Open the world map (178x178)
- 14. Alerts: 4 new (40x40)
- 15. Keep the pin (44x44)
- 16. Remove (119x44)
- 17. Keep (119x44)

#### Remove a pin (from the minimap) -- [desktop/180-map-pin-remove.jpg](desktop/180-map-pin-remove.jpg) ([with numbered boxes](desktop/180-map-pin-remove.labels.jpg))

A tap on one of your pins on the minimap: instead of opening the world map, a small card beside or under the minimap asks "Remove the red pin?" with Remove and Cancel (and a ✕). A tap anywhere else on the minimap still opens the map (v2.3.4045).

Design notes: [The map pins' cards](DESIGN-NOTES.md#the-map-pins-cards)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Dig (73x38)
- 3. Ride the skateboard (48x48)
- 4. Switch to Fists (40x40)
- 5. Hide the keyboard controls (H) (252x22)
- 6. Expand dashboard (56x44)
- 7. Bro (126x44)
- 8. Points (124x44)
- 9. Quests (124x44)
- 10. Leaderboards (124x44)
- 11. Codex (124x44)
- 12. More (124x44)
- 13. Open the world map (178x178)
- 14. Alerts: 4 new (40x40)
- 15. Cancel (44x44)
- 16. Remove (119x44)
- 17. Cancel (119x44)

#### Chat -- [desktop/181-chat.jpg](desktop/181-chat.jpg) ([with numbered boxes](desktop/181-chat.labels.jpg))

Writing in the chat.  On a phone a tap on your own bro opens the chat box high over him, its tail pointing down at him (no Send button: the keyboard's own key sends; the smiley opens the emotes, the mic types by voice); on a computer C opens the chat bar at the top (All / Area / Whisper, the line and Send).

Design notes: [Chat, the bell and emotes](DESIGN-NOTES.md#chat-the-bell-and-emotes)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Dig (73x38)
- 3. Ride the skateboard (48x48)
- 4. Switch to Fists (40x40)
- 5. Everyone in the world (40x32)
- 6. Everyone in this zone (50x32)
- 7. One player, by name (69x32)
- 8. ✕ (44x44)
- 9. field: Click to type… (1240x44)
- 10. Send (106x44)
- 11. Hide the keyboard controls (H) (252x22)
- 12. Expand dashboard (56x44)
- 13. Bro (126x44)
- 14. Points (124x44)
- 15. Quests (124x44)
- 16. Leaderboards (124x44)
- 17. Codex (124x44)
- 18. More (124x44)
- 19. Open the world map (178x178)
- 20. Alerts: 4 new (40x40)

### Other players

#### Player list -- [desktop/182-player-list.jpg](desktop/182-player-list.jpg) ([with numbered boxes](desktop/182-player-list.labels.jpg))

Everyone in the game: the list a party or a duel starts from.

Design notes: [Other players: the list, player cards, trades and duels](DESIGN-NOTES.md#other-players-the-list-player-cards-trades-and-duels)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Close (28x28)
- 3. Dig (73x38)
- 4. Ride the skateboard (48x48)
- 5. Switch to Fists (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. Expand dashboard (56x44)
- 8. Bro (126x44)
- 9. Points (124x44)
- 10. Quests (124x44)
- 11. Leaderboards (124x44)
- 12. Codex (124x44)
- 13. More (124x44)
- 14. Open the world map (178x178)
- 15. Alerts: 4 new (40x40)

#### Another player's card -- [desktop/183-player-card.jpg](desktop/183-player-card.jpg) ([with numbered boxes](desktop/183-player-card.labels.jpg))

What a tap on another player opens: their portrait (a tap on it opens their Inspect card), name and level, the buttons to party, trade, add a friend and duel, and Mute, Block and Report.  The player here is a sparring clone of you from the test panel, standing still.

Design notes: [Other players: the list, player cards, trades and duels](DESIGN-NOTES.md#other-players-the-list-player-cards-trades-and-duels)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Dig (73x38)
- 3. Ride the skateboard (48x48)
- 4. Switch to Fists (40x40)
- 5. Hide the keyboard controls (H) (252x22)
- 6. More keys (49x17)
- 7. Minimize dashboard (56x44)
- 8. Bro (126x44)
- 9. Points (124x44)
- 10. Quests (124x44)
- 11. Leaderboards (124x44)
- 12. Codex (124x44)
- 13. More (124x44)
- 14. Party (68x30)
- 15. Trade (68x30)
- 16. Duel (68x30)
- 17. Add friend (68x30)
- 18. More for Sword Clone: clan, mute, block, report (40x30)
- 19. Back to your Bro (95x30)
- 20. Sword: Copper Great Sword (44x44)
- 21. Chest: Chest (44x44)
- 22. Open the world map (178x178)
- 23. Alerts: 5 new (40x40)

#### Another player, in the dashboard -- [desktop/184-dash-inspect.jpg](desktop/184-dash-inspect.jpg) ([with numbered boxes](desktop/184-dash-inspect.labels.jpg))

What a tap on another player (or inspect from Friends) shows: no window over the world, the band shows THEIR three panels in the Bro tab's place (the owner, 2026-12-01: ""inspect" players just changes the dashboard instead of a new overlay menu").  Left: their Sword, Bow and Staff levels, Party, Trade, Duel and Add friend, "..." (the whole player card: clan, mute, block, report) and Back to Bro.  Middle: their name, Lv and full-body bro, their title, clan and AP where they fit.  Right: Equipped, the pieces the phone knows of them at their cells, the rest plain.  With the worker's sheet of a real player (v2.3.6933, card OG part 13): their ELO, ATK and DEF of their best weapon under the name, an Info | Skills pair of tabs (their ten life skills, the level on each), and all nine of their cells.  The player here is a sparring clone of you (no sheet: the panels as before).  ?dashinspect=0 the card instead.

Design notes: [Another player, inside the dashboard (v2.3.6926, card OG part 5)](DESIGN-NOTES.md#another-player-inside-the-dashboard-v236926-card-og-part-5), [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Dig (73x38)
- 3. Ride the skateboard (48x48)
- 4. Switch to Fists (40x40)
- 5. Hide the keyboard controls (H) (252x22)
- 6. More keys (49x17)
- 7. Minimize dashboard (56x44)
- 8. Bro (126x44)
- 9. Points (124x44)
- 10. Quests (124x44)
- 11. Leaderboards (124x44)
- 12. Codex (124x44)
- 13. More (124x44)
- 14. Party (68x30)
- 15. Trade (68x30)
- 16. Duel (68x30)
- 17. Add friend (68x30)
- 18. More for Sword Clone: clan, mute, block, report (40x30)
- 19. Back to your Bro (95x30)
- 20. Sword: Copper Great Sword (44x44)
- 21. Chest: Chest (44x44)
- 22. Open the world map (178x178)
- 23. Alerts: 6 new (40x40)

#### A tap on a player in No man's land -- [desktop/185-nml-ask-tap.jpg](desktop/185-nml-ask-tap.jpg) ([with numbered boxes](desktop/185-nml-ask-tap.labels.jpg))

Out of town (No man's land begins just outside BroTown) a tap on another player opens this small window at the top instead of the player card: "Attack <name>?" with their level, the red skull and its (i), and Attack, Party, Trade and Ignore (Trade since v2.3.4988: the owner, "add trading to the character menu when you tap another player"). Shown with a stand-in player.

Design notes: [Other players: the list, player cards, trades and duels](DESIGN-NOTES.md#other-players-the-list-player-cards-trades-and-duels)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Dig (73x38)
- 3. Ride the skateboard (48x48)
- 4. Switch to Fists (40x40)
- 5. Hide the keyboard controls (H) (252x22)
- 6. Expand dashboard (56x44)
- 7. Bro (126x44)
- 8. Points (124x44)
- 9. Quests (124x44)
- 10. Leaderboards (124x44)
- 11. Codex (124x44)
- 12. More (124x44)
- 13. Open the world map (178x178)
- 14. Alerts: 6 new (40x40)
- 15. Attacking a player gives you a red skull. Click for what No  (40x36)
- 16. Attack (57x40)
- 17. Party (57x40)
- 18. Trade (57x40)
- 19. Ignore (57x40)
- 20. No man's land 1: players can attack you here. Click for what (170x39)

#### In a party: the chip -- [desktop/186-party-hud.jpg](desktop/186-party-hud.jpg) ([with numbered boxes](desktop/186-party-hud.labels.jpg))

In a party of four (shown with stand-in friends): the party chip at the top left -- the party mark, 4/4 and a pip a friend, coloured as their health bar (one friend low, in red).  A tap opens the list.

Design notes: [Your party on the screen: the chip and its list](DESIGN-NOTES.md#your-party-on-the-screen-the-chip-and-its-list)

Controls (numbers as in the .labels picture):

- 1. Party, 4 of 4: click to see who (92x32)
- 2. Hide party (28x28)
- 3. Reviewer, level 1: open Bro (209x72)
- 4. Dig (73x38)
- 5. Ride the skateboard (48x48)
- 6. Switch to Fists (40x40)
- 7. Hide the keyboard controls (H) (252x22)
- 8. Expand dashboard (56x44)
- 9. Bro (126x44)
- 10. Points (124x44)
- 11. Quests (124x44)
- 12. Leaderboards (124x44)
- 13. Codex (124x44)
- 14. More (124x44)
- 15. Open the world map (178x178)
- 16. Alerts: 6 new (40x40)

#### In a party: the list opened -- [desktop/187-party-hud-open.jpg](desktop/187-party-hud-open.jpg) ([with numbered boxes](desktop/187-party-hud-open.labels.jpg))

The same party with its list opened by a tap: each member's name, level and health bar, the leader's crown, a kick (two taps) on each friend for the leader, and ✖ to leave (two taps).  A tap on its head folds it back to the chip.

Design notes: [Your party on the screen: the chip and its list](DESIGN-NOTES.md#your-party-on-the-screen-the-chip-and-its-list)

Controls (numbers as in the .labels picture):

- 1. Fold the party list (97x32)
- 2. Leave party (24x24)
- 3. Kick (24x24)
- 4. Kick (24x24)
- 5. Kick (24x24)
- 6. Hide party (28x28)
- 7. Reviewer, level 1: open Bro (209x72)
- 8. Dig (73x38)
- 9. Ride the skateboard (48x48)
- 10. Switch to Fists (40x40)
- 11. Hide the keyboard controls (H) (252x22)
- 12. Expand dashboard (56x44)
- 13. Bro (126x44)
- 14. Points (124x44)
- 15. Quests (124x44)
- 16. Leaderboards (124x44)
- 17. Codex (124x44)
- 18. More (124x44)
- 19. Open the world map (178x178)
- 20. Alerts: 6 new (40x40)

#### An Inspect card (your own) -- [desktop/188-inspect-self.jpg](desktop/188-inspect-self.jpg) ([with numbered boxes](desktop/188-inspect-self.labels.jpg))

The Inspect card, a player's profile (level, achievement points, the title they chose and their rarest achievement, the three combat levels, what they wear, kills), here your own -- the one way to show it without a second player.  For another player it opens from the portrait on their card, with Invite to Party, Trade and Duel at its foot; nothing in the game opens your own yet (where its button goes is the owner's call).

Design notes: [Other players: the list, player cards, trades and duels](DESIGN-NOTES.md#other-players-the-list-player-cards-trades-and-duels)

Controls (numbers as in the .labels picture):

- 1. Close (34x34)
- 2. Leaderboard (38x30)
- 3. Pine Bow (56x56)
- 4. Chest (56x56)
- 5. Rarest achievement: Blooded (170x97)
- 6. Dig (73x38)
- 7. Hide the keyboard controls (H) (252x22)
- 8. Expand dashboard (56x44)
- 9. Bro (126x44)
- 10. Points (124x44)
- 11. Quests (124x44)
- 12. Leaderboards (124x44)
- 13. Codex (124x44)
- 14. More (124x44)

#### A trade request -- [desktop/189-trade-request.jpg](desktop/189-trade-request.jpg) ([with numbered boxes](desktop/189-trade-request.labels.jpg))

Another player asking to trade with you (shown with a stand-in player): the trade drawer over the dashboard, "Open trade" or "Decline". Opened, the trade is a drawer joined to the top of your bag.

Design notes: [Other players: the list, player cards, trades and duels](DESIGN-NOTES.md#other-players-the-list-player-cards-trades-and-duels)

Controls (numbers as in the .labels picture):

- 1. Open trade (700x46)
- 2. Decline (700x46)
- 3. Reviewer, level 1: open Bro (209x72)
- 4. Dig (73x38) -- covered by button[data-ui-review-n=2] "Decline"
- 5. Hide the keyboard controls (H) (252x22)
- 6. Expand dashboard (56x44)
- 7. Bro (126x44)
- 8. Points (124x44)
- 9. Quests (124x44)
- 10. Leaderboards (124x44)
- 11. Codex (124x44)
- 12. More (124x44)
- 13. Open the world map (178x178)

#### A duel challenge -- [desktop/190-duel-request.jpg](desktop/190-duel-request.jpg) ([with numbered boxes](desktop/190-duel-request.labels.jpg))

Another player challenging you to a duel (shown with a stand-in player): Accept or Decline.  A challenge from a player's card carries no stake, so there is no wager line.

Design notes: [Other players: the list, player cards, trades and duels](DESIGN-NOTES.md#other-players-the-list-player-cards-trades-and-duels)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Dig (73x38)
- 3. Ride the skateboard (48x48)
- 4. Switch to Fists (40x40)
- 5. Hide the keyboard controls (H) (252x22)
- 6. Expand dashboard (56x44)
- 7. Bro (126x44)
- 8. Points (124x44)
- 9. Quests (124x44)
- 10. Leaderboards (124x44)
- 11. Codex (124x44)
- 12. More (124x44)
- 13. Open the world map (178x178)
- 14. Alerts: 6 new (40x40)

### Harvesting (life skills)

#### At a tree, with an axe -- [desktop/191-harvest-near.jpg](desktop/191-harvest-near.jpg) ([with numbered boxes](desktop/191-harvest-near.labels.jpg))

Standing at a resource you hold the tool for: its name over it, and on a phone the right button showing the tool (a word -- WAIT, then CHOP, PUMP, REEL or FLIP -- comes only once the harvest has started).  A tap (phone), E or a click (computer) starts the harvest.

Design notes: [Harvesting (woodcutting, mining, fishing)](DESIGN-NOTES.md#harvesting-woodcutting-mining-fishing)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. Expand dashboard (56x44)
- 8. Bro (126x44)
- 9. Points (124x44)
- 10. Quests (124x44)
- 11. Leaderboards (124x44)
- 12. Codex (124x44)
- 13. More (124x44)
- 14. Open the world map (178x178)
- 15. Alerts: 6 new (40x40)

#### Chopping: the hits land -- [desktop/192-harvest-windup.jpg](desktop/192-harvest-windup.jpg) ([with numbered boxes](desktop/192-harvest-windup.labels.jpg))

The harvest under way: the character chops, each hit a number off the tree, the green bar over the tree counting its HP down ("7/10"), the button's ring filling.

Design notes: [Harvesting (woodcutting, mining, fishing)](DESIGN-NOTES.md#harvesting-woodcutting-mining-fishing)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. WAIT (84x84)
- 4. Switch to Fists (40x40)
- 5. Weapon in hand: Pine Bow (40x40)
- 6. Switch to Pine Staff (40x40)
- 7. Hide the keyboard controls (H) (252x22)
- 8. Expand dashboard (56x44)
- 9. Bro (126x44)
- 10. Points (124x44)
- 11. Quests (124x44)
- 12. Leaderboards (124x44)
- 13. Codex (124x44)
- 14. More (124x44)
- 15. Open the world map (178x178)
- 16. Alerts: 6 new (40x40)

#### Chopping: the gesture -- [desktop/193-harvest-ready.jpg](desktop/193-harvest-ready.jpg) ([with numbered boxes](desktop/193-harvest-ready.labels.jpg))

The tree is down to 0 and the game asks for the gesture: on a phone, chop side to side on the right button (the axe and arrows show how); on a computer, drag the mouse side to side or hold E (the line over the button says so).

Design notes: [Harvesting (woodcutting, mining, fishing)](DESIGN-NOTES.md#harvesting-woodcutting-mining-fishing)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. CHOP (84x84)
- 4. Switch to Fists (40x40)
- 5. Weapon in hand: Pine Bow (40x40)
- 6. Switch to Pine Staff (40x40)
- 7. Hide the keyboard controls (H) (252x22)
- 8. Expand dashboard (56x44)
- 9. Bro (126x44)
- 10. Points (124x44)
- 11. Quests (124x44)
- 12. Leaderboards (124x44)
- 13. Codex (124x44)
- 14. More (124x44)
- 15. Open the world map (178x178)
- 16. Alerts: 6 new (40x40)

#### A fish caught: its weight on the card -- [desktop/194-fish-card.jpg](desktop/194-fish-card.jpg) ([with numbered boxes](desktop/194-fish-card.labels.jpg))

A fish caught: the server weighs it at the catch, and a card in the quest card's form says it over your bro. An ordinary catch is one short line ("Minnow · 0.12 kg") for 4 s; your personal best of that fish is the big card for 8 s: "NEW PERSONAL BEST", the fish and its weight, "Your heaviest Minnow yet!" (the first of a kind is always one). An albino or a large one says so in its name. A tap puts it away; a new catch replaces it. ?fishcard=0: only an albino's or a large one's floating words, as before.

Design notes: [A fish caught: its weight on the card (v2.3.6958, card OG part 37)](DESIGN-NOTES.md#a-fish-caught-its-weight-on-the-card-v236958-card-og-part-37)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Ride the skateboard (48x48)
- 3. Switch to Fists (40x40)
- 4. Weapon in hand: Pine Bow (40x40)
- 5. Switch to Pine Staff (40x40)
- 6. Hide the keyboard controls (H) (252x22)
- 7. Expand dashboard (56x44)
- 8. Bro (126x44)
- 9. Points (124x44)
- 10. Quests (124x44)
- 11. Leaderboards (124x44)
- 12. Codex (124x44)
- 13. More (124x44)
- 14. Open the world map (178x178)
- 15. Alerts: 7 new (40x40)

### Fighting

#### A fight (sparring clone) -- [desktop/195-spar-fight.jpg](desktop/195-spar-fight.jpg) ([with numbered boxes](desktop/195-spar-fight.labels.jpg))

Fighting: your target's HP bar and name plate, damage numbers, and on a phone the shield, special and attack buttons that come up in a fight.  The opponent is a sparring clone from the test panel.

Design notes: [Fighting](DESIGN-NOTES.md#fighting)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Weapon in hand: Fists (40x40)
- 3. Switch to Pine Bow (40x40)
- 4. Switch to Pine Staff (40x40)
- 5. Hide the keyboard controls (H) (252x22)
- 6. Expand dashboard (56x44)
- 7. Bro (126x44)
- 8. Points (124x44)
- 9. Quests (124x44)
- 10. Leaderboards (124x44)
- 11. Codex (124x44)
- 12. More (124x44)
- 13. Open the world map (178x178)
- 14. Alerts: 8 new (40x40)

#### A monster you locked on -- [desktop/196-lock-reticle.jpg](desktop/196-lock-reticle.jpg) ([with numbered boxes](desktop/196-lock-reticle.labels.jpg))

A snowman you clicked or tapped to lock on: four thin orange corner lines round it, slowly growing and shrinking, with the orange chip over its head.  With a sword in hand and no lock, the same lines, softer, come up on a monster as soon as it is inside your swing's reach.

Design notes: [Fighting](DESIGN-NOTES.md#fighting)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Weapon in hand: Fists (40x40)
- 3. Switch to Pine Bow (40x40)
- 4. Switch to Pine Staff (40x40)
- 5. Hide the keyboard controls (H) (252x22)
- 6. Expand dashboard (56x44)
- 7. Bro (126x44)
- 8. Points (124x44)
- 9. Quests (124x44)
- 10. Leaderboards (124x44)
- 11. Codex (124x44)
- 12. More (124x44)
- 13. Open the world map (178x178)
- 14. Alerts: 8 new (40x40)
- 15. No man's land 3: players can attack you here. Click for what (170x39)

#### You died (the death card) -- [desktop/204-death-card.jpg](desktop/204-death-card.jpg) ([with numbered boxes](desktop/204-death-card.labels.jpg))

The card over the scene for the five seconds between a death and coming back: "You died", what killed you, and "Back in BroTown in N" counting down. It never takes a tap or a click. Once you are back, one line in the chat says what happened.

Design notes: [Dying: the death card](DESIGN-NOTES.md#dying-the-death-card)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Weapon in hand: Fists (40x40)
- 3. Switch to Pine Bow (40x40)
- 4. Switch to Pine Staff (40x40)
- 5. Hide the keyboard controls (H) (252x22)
- 6. Expand dashboard (56x44)
- 7. Bro (126x44)
- 8. Points (124x44)
- 9. Quests (124x44)
- 10. Leaderboards (124x44)
- 11. Codex (124x44)
- 12. More (124x44)
- 13. Open the world map (178x178)
- 14. Alerts: 8 new (40x40)
- 15. No man's land 3: players can attack you here. Click for what (170x39)

### The owner's Test panel

#### The owner's card: the economy -- [desktop/205-dev-econ-card.jpg](desktop/205-dev-econ-card.jpg) ([with numbered boxes](desktop/205-dev-econ-card.labels.jpg))

The owner's Test panel, its economy box: the five numbers (those nothing counts yet say so), then each day of the book: gold and items the game made and destroyed, and the room's own counts.

Design notes: [The owner's card: the economy (the Test panel)](DESIGN-NOTES.md#the-owners-card-the-economy-the-test-panel)

Controls (numbers as in the .labels picture):

- 1. Reload the economy (350x44)
- 2. Show usage (350x44)
- 3. Forget key on this device (350x44)
- 4. Open the world map (178x178)
- 5. Alerts: 8 new (40x40)
- 6. No man's land 3: players can attack you here. Click for what (170x39)

#### The usage meter -- [desktop/206-dev-usage-meter.jpg](desktop/206-dev-usage-meter.jpg) ([with numbered boxes](desktop/206-dev-usage-meter.labels.jpg))

The owner's Test panel, its Usage box: today's rows written with the estimate against the free and paid plans (or "Too early"), Cloudflare's page named as the truth, today and since the server started (rows written, read, messages, the biggest kinds), and the six cost switches each with its rows.

Design notes: [The usage meter (the Test panel)](DESIGN-NOTES.md#the-usage-meter-the-test-panel)

Controls (numbers as in the .labels picture):

- 1. Open the world map (178x178)
- 2. Alerts: 8 new (40x40)
- 3. No man's land 3: players can attack you here. Click for what (170x39)

#### The Test panel sets a switch -- [desktop/207-dev-set-switch.jpg](desktop/207-dev-set-switch.jpg) ([with numbered boxes](desktop/207-dev-set-switch.labels.jpg))

The owner's Test panel, its "Set a switch" row: the usual switches as chips, a name, on/off or a number, and Set, which asks once with what it will do before it sends.

Design notes: [The Test panel sets a switch](DESIGN-NOTES.md#the-test-panel-sets-a-switch)

Controls (numbers as in the .labels picture):

- 1. Expo: let everyone on one Wi-Fi in (350x44)
- 2. Back to normal (350x44)
- 3. Show live flags (350x44)
- 4. newersave (90x40)
- 5. max_players (101x40)
- 6. ip_sockets (89x40)
- 7. ip_joins_min (100x40)
- 8. roomrewind (97x40)
- 9. field: switch name (like newersave) (350x44)
- 10. on (172x40)
- 11. off (172x40)
- 12. Sure? Set newersave (350x44)
- 13. Show the newest posts (350x44)
- 14. Sweep the feedback board (350x44)
- 15. Open the world map (178x178)
- 16. Alerts: 8 new (40x40)
- 17. No man's land 3: players can attack you here. Click for what (170x39)

#### The Test panel renames a character -- [desktop/208-dev-rename.jpg](desktop/208-dev-rename.jpg) ([with numbered boxes](desktop/208-dev-rename.labels.jpg))

The owner's Test panel, the Character section's "Rename my character": a new name, the Staff word chip (a name only the owner may take), and Rename, which asks once with what it will do before it sends.

Design notes: [The Test panel renames a character](DESIGN-NOTES.md#the-test-panel-renames-a-character)

Controls (numbers as in the .labels picture):

- 1. 20 shards each (172x40)
- 2. 3 raw gems each (172x40)
- 3. Heal / refill (350x44)
- 4. God mode ON — 29 min left (tap to stop) (350x44)
- 5. Ripen my farm now (350x44)
- 6. 1 (53x36)
- 7. 3 (53x36)
- 8. 5 (53x36)
- 9. 10 (53x36)
- 10. 11 (53x36)
- 11. 20 (53x36)
- 12. Golden (83x36)
- 13. Big (83x36)
- 14. Lv 1 (83x36)
- 15. Lv 21 (83x36)
- 16. Frost (83x36)
- 17. Flame (83x36)
- 18. Dunes (83x36)
- 19. Hollows (83x36)
- 20. Foundry (83x52)
- 21. Water (83x52)
- 22. Poison (83x52)
- 23. Earth Forest (83x52)
- 24. field: new name (20 letters at most) (227x34)
- 25. Staff word: yes (117x36)
- 26. Sure? Rename (112x36)
- 27. Cancel (66x36)
- 28. Light them all (172x40)
- 29. Forget them all (172x40)
- 30. Show a banner (Gladiator, no points) (350x44)
- 31. Next fish: albino (172x40)
- 32. Next fish: large (172x40)
- 33. Cooked albino trout (172x40)
- 34. Cooked large trout (172x40)
- 35. Albino trout (to weigh) (172x40)
- 36. Large pike (to weigh) (172x40)
- 37. Open the world map (178x178)
- 38. Alerts: 8 new (40x40)
- 39. No man's land 3: players can attack you here. Click for what (170x39)

#### The Test panel looks after the feedback board -- [desktop/209-dev-feedback-owner.jpg](desktop/209-dev-feedback-owner.jpg) ([with numbered boxes](desktop/209-dev-feedback-owner.labels.jpg))

The owner's Test panel, its feedback rows: the board's newest posts, each with a Take down that asks once more, and Sweep the feedback board.

Design notes: [The Test panel looks after the feedback board](DESIGN-NOTES.md#the-test-panel-looks-after-the-feedback-board), [The Test panel silences from a chat report](DESIGN-NOTES.md#the-test-panel-silences-from-a-chat-report)

Controls (numbers as in the .labels picture):

- 1. Show the newest posts again (350x44)
- 2. Sweep the feedback board (350x44)
- 3. field: the player's code (bp_…) (350x44)
- 4. field: player name (350x44)
- 5. Show where their AP came from (350x44)
- 6. Show flagged players (350x44)
- 7. Open the world map (178x178)
- 8. Alerts: 8 new (40x40)
- 9. No man's land 3: players can attack you here. Click for what (170x39)

### Dashboard

#### Pets: with two pets -- [desktop/212-dash-pets-companion.jpg](desktop/212-dash-pets-companion.jpg) ([with numbered boxes](desktop/212-dash-pets-companion.labels.jpg))

The Pets page with two pets caught (a frost pet at level 20 out with you, an ember one at 35): "2/30 in your collection" and the one out with you, the Pet House's room and its More room button (its price), then each pet a card -- its picture, name, level and "With you" on the one out, its XP -- on one page that scrolls. More, Pets with no pets is its empty state.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [Pets (v2.3.6696, card UI2-pets)](DESIGN-NOTES.md#pets-v236696-card-ui2-pets)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (209x72)
- 2. Weapon in hand: Fists (40x40)
- 3. Switch to Pine Bow (40x40)
- 4. Switch to Pine Staff (40x40)
- 5. Hide the keyboard controls (H) (252x22)
- 6. More keys (49x17)
- 7. More room (385x40)
- 8. Close (56x44)
- 9. Bro (124x44)
- 10. Points (124x44)
- 11. Quests (124x44)
- 12. Leaderboards (124x44)
- 13. Codex (124x44)
- 14. More (126x44)
- 15. Open the world map (178x178)
- 16. Alerts: 8 new (40x40)
- 17. No man's land 3: players can attack you here. Click for what (170x39)
