# BroTown: every screen, for a UI review

Captured 2026-12-15 14:09 UTC from game version 2.3.7260 (2d122e6), by `tools/qa/ui-review/capture.mjs`.

Every picture is the game as a player with nothing remembered gets it: the dashboard along the bottom with its row of buttons (Bro, Points, Quests, Ranks, Codex, More), the round portrait and three bars at the top left. The game also has a newer menu style (a "Gear | Menu" row and a different set of pages) that is switched OFF for players; its screens are not in these pictures (82 left out: `topbar-gold`, `ui2-quest-landing`, `ui2-quest-page`, `ui2-quest-rewards`, `ui2-quest-road`, `dash-frame-closed`, `dash-frame-gear`, `dash-frame-social`, `dash-frame-settings`, `dash-frame-homestead`, `ui2-bro-landing`, `ui4-bro`, `former-look`, `og-hud`, `menus3-dock`, `menus3-settings`, `menus3-counter`, `menus3-woodworker`, `menus3-cookhouse`, `menus3-gemcut`, `menus3-gemset`, `menus3-bag`, `menus3-gear`, `menus3-item`, `menus3-feats`, `menus3-quests`, `menus3-quest`, `menus3-codex`, `menus3-cxmonster`, `menus3-skills`, `menus3-skill`, `menus3-power`, `menus3-partners`, `menus3-roster`, `menus3-player`, `menus3-chat`, `menus3-ranks`, `ui2-bro-combat`, `ui2-bro-character`, `ui2-bro-titles`, `ui2-combat-weapon`, `ui2-combat-tree`, `ui2-combat-tree-deep`, `ui2-combat-shared`, `ui4-combat-hub`, `ui4-combat-weapon`, `ui4-combat-shared`, `dash-item-page`, `dash-gear-panels`, `dash-gear-look-bag`, `dash-gear-look-worn`, `dash-gear-look-thing`, `ui2-bro-equipment`, `ui2-ranks-landing`, `ui2-ranks-group`, `ui2-ranks-board`, `ui2-ranks-spin`, `ui2-ranks-points`, `ui2-feats-tiers`, `ui2-feats-gallery`, `ui2-feats-medal`, `ui2-feats-ap`, `ui2-feats-quests`, `dash-codex-loot`, `dash-codex-item`, `dash-pets-owned`, `dash-pets-one`, `dash-pets-release`, `dash-pets-all`, `ui2-life-landing`, `ui2-life-skill`, `ui2-life-unlocks`, `ui2-kit`, `ui4-kit-roles`, `ui4-kit-tab`, `ui4-kit-stepper`, `ui4-kit-inspect`, `ui4-kit-compare`, `ui4-kit-overlay`, `ui4-kit-leveltile`, `ui4-kit-strip`, `ui4-look-before`). Where a screen's description below mentions "the new frame", "the Menu's tile" or `?ui2=1`, that is the switched-off style.

BroTown is a multiplayer action RPG played in the browser, mainly on iPhones. These are pictures of its screens in one view:

- **Tablet, upright (iPad-sized touch screen)** (`tablet/`): A tablet-sized touch screen held upright (820 x 1180 CSS px): the phone layout on a bigger screen.

Every screen comes twice:

- `NN-name.jpg`: the screen as the player sees it
- `NN-name.labels.jpg`: the same screen with every control (button, tab, link, field) boxed and numbered -- green = fine, amber = small or drawn over by something, red = cut off or covered; a dashed box is a control partly scrolled out of its list (only the part that shows is boxed). The numbers match the list under each screen below.

Things the game draws itself (the world, the minimap, name plates, health bars, damage numbers) are in the pictures but not in the numbered lists.

`FINDINGS.md` lists every problem the automatic check found; `manifest.json` has all of this as data.

## Why each screen is the way it is: DESIGN-NOTES.md

The game's owner has changed these screens many times, for reasons the pictures cannot show. `DESIGN-NOTES.md` has them, a section for each part of the game: what it is for, what was decided and why, what was tried before and changed, and what has already been turned down. Under each screen below, "Design notes" names its sections.

Every screen also follows: [The look: Lantern Slate, icons and type](DESIGN-NOTES.md#the-look-lantern-slate-icons-and-type), [Phone first, then sideways, then computer](DESIGN-NOTES.md#phone-first-then-sideways-then-computer).

`sheets/` has the same screens several to a picture, by section, each titled "NN. Title" (NN is the number in the screen's file name) -- handy for giving ChatGPT a whole section in one upload:

- `sheets/tablet-01-before-the-game.jpg`
- `sheets/tablet-02-before-the-game.jpg`
- `sheets/tablet-03-arriving-in-brotown.jpg`
- `sheets/tablet-04-the-world-hud.jpg`
- `sheets/tablet-05-the-world-hud.jpg`
- `sheets/tablet-06-talking-to-characters.jpg`
- `sheets/tablet-07-dashboard.jpg`
- `sheets/tablet-08-dashboard.jpg`
- `sheets/tablet-09-dashboard.jpg`
- `sheets/tablet-10-dashboard.jpg`
- `sheets/tablet-11-dashboard.jpg`
- `sheets/tablet-12-dashboard-more.jpg`
- `sheets/tablet-13-dashboard-more.jpg`
- `sheets/tablet-14-buildings-brotown.jpg`
- `sheets/tablet-15-buildings-brotown.jpg`
- `sheets/tablet-16-buildings-brotown.jpg`
- `sheets/tablet-17-buildings-brotown.jpg`
- `sheets/tablet-18-maps-and-chat.jpg`
- `sheets/tablet-19-other-players.jpg`
- `sheets/tablet-20-other-players.jpg`
- `sheets/tablet-21-harvesting-life-skills.jpg`
- `sheets/tablet-22-fighting.jpg`
- `sheets/tablet-23-the-owner-s-test-panel.jpg`

## For ChatGPT: `chatgpt/` (start with its START-HERE.md)

The quickest way to have ChatGPT review every screen with its reasons: 17 folders, one chat each. Each holds brief.md (what its screens are for, what the check found on them, their design notes in full, the task and the shape of the answer) and one picture a screen with its views side by side. `ui-review-for-chatgpt.zip` is that folder alone.

## A prompt to paste into ChatGPT with the pictures

```
These are screenshots of my mobile-first browser game BroTown (a multiplayer action RPG), on a tablet (tablet). Each screen has a plain picture and a ".labels" picture where every control is numbered (green = fine, amber = small or drawn over, red = cut off or covered), or comes on a contact sheet with other screens, titled with its number. README.md says what each screen is for and lists its controls. DESIGN-NOTES.md says why each screen is the way it is: what I decided and why, what I tried before and changed, and what not to suggest; each screen in README.md names its notes. Read a screen's notes before judging it and don't suggest what they already rule out; if you still think one of my decisions is wrong, name the note and say why. For each screen, tell me: (1) anything hard to read, find or tap, (2) controls that are too small, crowded, cut off or overlapping, (3) layout and visual hierarchy improvements, (4) anything inconsistent between the views. Be specific: name the screen file and the control number, and suggest the fix.
```

## Tablet, upright (iPad-sized touch screen)

### Before the game

#### The login door -- [tablet/01-login-door.jpg](tablet/01-login-door.jpg) ([with numbered boxes](tablet/01-login-door.labels.jpg))

The first screen of the game: create a new character, or continue with a Login Key on a device that already has one.

Design notes: [The login door and your Login Key](DESIGN-NOTES.md#the-login-door-and-your-login-key)

Controls (numbers as in the .labels picture):

- 1. Continue (360x96)
- 2. Create Character (360x96)

#### Character creator -- [tablet/02-creator.jpg](tablet/02-creator.jpg) ([with numbered boxes](tablet/02-creator.labels.jpg))

Making a new character: the bro on the left, the Trait Picker on the right (a wide Bro type button over tabs for hair, hats, skin, eyes, eyewear, beard, clothes), the name field and ENTER BRO TOWN.

Design notes: [The character creator](DESIGN-NOTES.md#the-character-creator)

Controls (numbers as in the .labels picture):

- 1. field: Tap to name (337x56)
- 2. Generate a random name (50x50)
- 3. Randomize Bro (337x48)
- 4. Back to the look you started with (337x48)
- 5. Enter BroTown (360x56)
- 6. Back to the main menu (30x34)
- 7. Bro type (412x54)
- 8. Hair (135x55)
- 9. Hats (135x55)
- 10. Skin (135x55)
- 11. Eyes (135x55)
- 12. Eyewear (135x55)
- 13. Beard (135x55)
- 14. Shirt (135x55)
- 15. Pants (135x55)
- 16. Shoes (135x55)
- 17. Human (66x66)
- 18. Monkey (66x66)
- 19. Alien (66x66)

#### Creator: Bro type tab -- [tablet/03-creator-tab-species.jpg](tablet/03-creator-tab-species.jpg) ([with numbered boxes](tablet/03-creator-tab-species.labels.jpg))

The character creator with the "Bro type" tab of the Trait Picker open.

Design notes: [The character creator](DESIGN-NOTES.md#the-character-creator)

Controls (numbers as in the .labels picture):

- 1. field: Tap to name (337x56)
- 2. Generate a random name (50x50)
- 3. Randomize Bro (337x48)
- 4. Back to the look you started with (337x48)
- 5. Enter BroTown (360x56)
- 6. Back to the main menu (30x34)
- 7. Bro type (412x54)
- 8. Hair (135x55)
- 9. Hats (135x55)
- 10. Skin (135x55)
- 11. Eyes (135x55)
- 12. Eyewear (135x55)
- 13. Beard (135x55)
- 14. Shirt (135x55)
- 15. Pants (135x55)
- 16. Shoes (135x55)
- 17. Human (66x66)
- 18. Monkey (66x66)
- 19. Alien (66x66)

#### Creator: hair tab -- [tablet/04-creator-tab-hair.jpg](tablet/04-creator-tab-hair.jpg) ([with numbered boxes](tablet/04-creator-tab-hair.labels.jpg))

The character creator with the "hair" tab of the Trait Picker open.

Design notes: [The character creator](DESIGN-NOTES.md#the-character-creator)

Controls (numbers as in the .labels picture):

- 1. field: Tap to name (337x56)
- 2. Generate a random name (50x50)
- 3. Randomize Bro (337x48)
- 4. Back to the look you started with (337x48)
- 5. Enter BroTown (360x56)
- 6. Back to the main menu (30x34)
- 7. Bro type (412x54)
- 8. Hair (135x55)
- 9. Hats (135x55)
- 10. Skin (135x55)
- 11. Eyes (135x55)
- 12. Eyewear (135x55)
- 13. Beard (135x55)
- 14. Shirt (135x55)
- 15. Pants (135x55)
- 16. Shoes (135x55)
- 17. None (66x66)
- 18. Wavy (66x66)
- 19. Long (66x66)
- 20. Split Hair (66x66)
- 21. Dirty Blonde (66x66)
- 22. Slick Back Hair (66x66)
- 23. Afro (66x66)
- 24. Blonde Hair (66x66)
- 25. Flat Top (66x66)

#### Creator: hat tab -- [tablet/05-creator-tab-hat.jpg](tablet/05-creator-tab-hat.jpg) ([with numbered boxes](tablet/05-creator-tab-hat.labels.jpg))

The character creator with the "hat" tab of the Trait Picker open.

Design notes: [The character creator](DESIGN-NOTES.md#the-character-creator)

Controls (numbers as in the .labels picture):

- 1. field: Tap to name (337x56)
- 2. Generate a random name (50x50)
- 3. Randomize Bro (337x48)
- 4. Back to the look you started with (337x48)
- 5. Enter BroTown (360x56)
- 6. Back to the main menu (30x34)
- 7. Bro type (412x54)
- 8. Hair (135x55)
- 9. Hats (135x55)
- 10. Skin (135x55)
- 11. Eyes (135x55)
- 12. Eyewear (135x55)
- 13. Beard (135x55)
- 14. Shirt (135x55)
- 15. Pants (135x55)
- 16. Shoes (135x55)
- 17. None (66x66)
- 18. Old School Helmet (66x66)
- 19. Top Hat (66x66)
- 20. Purple Hat (66x66)
- 21. Beanie (66x66)
- 22. Red Cap (66x66)
- 23. Shark Hat (66x66)
- 24. Bandana (66x66)
- 25. Sombrero (66x66)
- 26. Bucket Hat (66x66)
- 27. Derby (66x66)
- 28. Crown (66x66)
- 29. Wizard Hat (66x66)
- 30. Mickey Ears (66x66)
- 31. Evil Crown (66x66)
- 32. Barbarian Helmet (66x66)
- 33. Army Helmet (66x66)
- 34. Axe On Head (66x66)
- 35. Golden Bucket (66x66)
- 36. Arabian Robe (66x66)
- 37. Headphones (66x66)
- 38. Devil Horns (66x66)
- 39. Cat Ears (66x66)
- 40. New Idea (66x66)
- 41. Dark Bucket Hat (66x66)
- 42. Red Bandana (66x66)
- 43. Asian Hat (66x66)
- 44. Fez Hat (66x66)
- 45. Russian Hat (66x66)
- 46. Brown Cowboy Hat (66x66)
- 47. Folded Brim (66x66)
- 48. Gray Hat (66x66)
- 49. Safety Helmet (66x66)
- 50. Naruto Headband (66x66)
- 51. Sheriff Hat (66x66)
- 52. Chinese Hat (66x66)
- 53. Spartan Helmet (66x66)
- 54. Blue Bandana (66x66)
- 55. Kermit Hat (66x66)
- 56. Halo (66x66)

#### Creator: skin tab -- [tablet/06-creator-tab-skin.jpg](tablet/06-creator-tab-skin.jpg) ([with numbered boxes](tablet/06-creator-tab-skin.labels.jpg))

The character creator with the "skin" tab of the Trait Picker open.

Design notes: [The character creator](DESIGN-NOTES.md#the-character-creator)

Controls (numbers as in the .labels picture):

- 1. field: Tap to name (337x56)
- 2. Generate a random name (50x50)
- 3. Randomize Bro (337x48)
- 4. Back to the look you started with (337x48)
- 5. Enter BroTown (360x56)
- 6. Back to the main menu (30x34)
- 7. Bro type (412x54)
- 8. Hair (135x55)
- 9. Hats (135x55)
- 10. Skin (135x55)
- 11. Eyes (135x55)
- 12. Eyewear (135x55)
- 13. Beard (135x55)
- 14. Shirt (135x55)
- 15. Pants (135x55)
- 16. Shoes (135x55)
- 17. Original color (44x44)
- 18. Alabaster (44x44)
- 19. Porcelain (44x44)
- 20. Ivory (44x44)
- 21. Alien Cyan (44x44)
- 22. Rosy (44x44)
- 23. Pale (44x44)
- 24. Fair (44x44)
- 25. Sand (44x44)
- 26. Honey (44x44)
- 27. Tan (44x44)
- 28. Olive (44x44)
- 29. Brown (44x44)
- 30. Deep (44x44)
- 31. Ebony (44x44)
- 32. Monkey Brown (44x44)
- 33. Purple (44x44)
- 34. Yellow (44x44)
- 35. Red (44x44)
- 36. Orange (44x44)
- 37. Green (44x44)
- 38. Blue (44x44)
- 39. Pink (44x44)
- 40. Gray (44x44)
- 41. Charcoal (44x44)
- 42. Snow (44x44)
- 43. Tattoo your body or face (410x195)
- 44. Eraser, and open the editor (22x22) -- small for a finger: 22x22 px (aim for 44)
- 45. Colour 1, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 46. Colour 2, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 47. Colour 3, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 48. Colour 4, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 49. Colour 5, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 50. Colour 6, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 51. Colour 7, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 52. Colour 8, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 53. Colour 9, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 54. Colour 10, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 55. Colour 11, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 56. Colour 12, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 57. Colour 13, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 58. Colour 14, and open the editor (22x22) -- small for a finger: 22x22 px (aim for 44)
- 59. Colour 15, and open the editor (22x22) -- small for a finger: 22x22 px (aim for 44)
- 60. Brush 1 wide, and open the editor (130x26) -- drawn 130x26, touch area 132x32 px, under the 44 px touch guide
- 61. Brush 2 wide, and open the editor (130x26) -- drawn 130x26, touch area 132x32 px, under the 44 px touch guide
- 62. Brush 3 wide, and open the editor (130x26) -- drawn 130x26, touch area 132x32 px, under the 44 px touch guide

#### Creator: eyes tab -- [tablet/07-creator-tab-eyes.jpg](tablet/07-creator-tab-eyes.jpg) ([with numbered boxes](tablet/07-creator-tab-eyes.labels.jpg))

The character creator with the "eyes" tab of the Trait Picker open.

Design notes: [The character creator](DESIGN-NOTES.md#the-character-creator)

Controls (numbers as in the .labels picture):

- 1. field: Tap to name (337x56)
- 2. Generate a random name (50x50)
- 3. Randomize Bro (337x48)
- 4. Back to the look you started with (337x48)
- 5. Enter BroTown (360x56)
- 6. Back to the main menu (30x34)
- 7. Bro type (412x54)
- 8. Hair (135x55)
- 9. Hats (135x55)
- 10. Skin (135x55)
- 11. Eyes (135x55)
- 12. Eyewear (135x55)
- 13. Beard (135x55)
- 14. Shirt (135x55)
- 15. Pants (135x55)
- 16. Shoes (135x55)
- 17. Normal (66x66)
- 18. Sleepy Eyes (66x66)
- 19. One Eye (66x66)
- 20. Demon Eyes (66x66)
- 21. WTF Eyes (66x66)
- 22. Alien Eyes (66x66)
- 23. DEFAULT (87x22) -- small for a finger: drawn 87x22, touch area 97x30 px (aim for 44)
- 24. Brown (44x44)
- 25. Amber (44x44)
- 26. Green (44x44)
- 27. Blue (44x44)
- 28. Ice (44x44)
- 29. Violet (44x44)
- 30. Red (44x44)
- 31. White (44x44)

#### Creator: eyewear tab -- [tablet/08-creator-tab-eyewear.jpg](tablet/08-creator-tab-eyewear.jpg) ([with numbered boxes](tablet/08-creator-tab-eyewear.labels.jpg))

The character creator with the "eyewear" tab of the Trait Picker open.

Design notes: [The character creator](DESIGN-NOTES.md#the-character-creator)

Controls (numbers as in the .labels picture):

- 1. field: Tap to name (337x56)
- 2. Generate a random name (50x50)
- 3. Randomize Bro (337x48)
- 4. Back to the look you started with (337x48)
- 5. Enter BroTown (360x56)
- 6. Back to the main menu (30x34)
- 7. Bro type (412x54)
- 8. Hair (135x55)
- 9. Hats (135x55)
- 10. Skin (135x55)
- 11. Eyes (135x55)
- 12. Eyewear (135x55)
- 13. Beard (135x55)
- 14. Shirt (135x55)
- 15. Pants (135x55)
- 16. Shoes (135x55)
- 17. None (66x66)
- 18. 3D Glasses (66x66)
- 19. Goggles (66x66)
- 20. Laser Glasses (66x66)
- 21. Thug Life (66x66)
- 22. White Glass (66x66)
- 23. Golden Monocle (66x66)
- 24. Golden Glasses (66x66)
- 25. Eye Patch (66x66)

#### Creator: beard tab -- [tablet/09-creator-tab-beard.jpg](tablet/09-creator-tab-beard.jpg) ([with numbered boxes](tablet/09-creator-tab-beard.labels.jpg))

The character creator with the "beard" tab of the Trait Picker open.

Design notes: [The character creator](DESIGN-NOTES.md#the-character-creator)

Controls (numbers as in the .labels picture):

- 1. field: Tap to name (337x56)
- 2. Generate a random name (50x50)
- 3. Randomize Bro (337x48)
- 4. Back to the look you started with (337x48)
- 5. Enter BroTown (360x56)
- 6. Back to the main menu (30x34)
- 7. Bro type (412x54)
- 8. Hair (135x55)
- 9. Hats (135x55)
- 10. Skin (135x55)
- 11. Eyes (135x55)
- 12. Eyewear (135x55)
- 13. Beard (135x55)
- 14. Shirt (135x55)
- 15. Pants (135x55)
- 16. Shoes (135x55)
- 17. None (66x66)
- 18. Beard (66x66)

#### Creator: shirt tab -- [tablet/10-creator-tab-shirt.jpg](tablet/10-creator-tab-shirt.jpg) ([with numbered boxes](tablet/10-creator-tab-shirt.labels.jpg))

The character creator with the "shirt" tab of the Trait Picker open.

Design notes: [The character creator](DESIGN-NOTES.md#the-character-creator)

Controls (numbers as in the .labels picture):

- 1. field: Tap to name (337x56)
- 2. Generate a random name (50x50)
- 3. Randomize Bro (337x48)
- 4. Back to the look you started with (337x48)
- 5. Enter BroTown (360x56)
- 6. Back to the main menu (30x34)
- 7. Bro type (412x54)
- 8. Hair (135x55)
- 9. Hats (135x55)
- 10. Skin (135x55)
- 11. Eyes (135x55)
- 12. Eyewear (135x55)
- 13. Beard (135x55)
- 14. Shirt (135x55)
- 15. Pants (135x55)
- 16. Shoes (135x55)
- 17. None (66x66)
- 18. T-Shirt (66x66)
- 19. Pattern or draw on this shirt (410x195)
- 20. Eraser, and open the editor (22x22) -- small for a finger: 22x22 px (aim for 44)
- 21. Colour 1, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 22. Colour 2, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 23. Colour 3, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 24. Colour 4, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 25. Colour 5, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 26. Colour 6, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 27. Colour 7, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 28. Colour 8, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 29. Colour 9, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 30. Colour 10, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 31. Colour 11, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 32. Colour 12, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 33. Colour 13, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 34. Colour 14, and open the editor (22x22) -- small for a finger: 22x22 px (aim for 44)
- 35. Colour 15, and open the editor (22x22) -- small for a finger: 22x22 px (aim for 44)
- 36. Brush 1 wide, and open the editor (130x26) -- drawn 130x26, touch area 132x32 px, under the 44 px touch guide
- 37. Brush 2 wide, and open the editor (130x26) -- drawn 130x26, touch area 132x32 px, under the 44 px touch guide
- 38. Brush 3 wide, and open the editor (130x26) -- drawn 130x26, touch area 132x32 px, under the 44 px touch guide

#### Creator: pants tab -- [tablet/11-creator-tab-pants.jpg](tablet/11-creator-tab-pants.jpg) ([with numbered boxes](tablet/11-creator-tab-pants.labels.jpg))

The character creator with the "pants" tab of the Trait Picker open.

Design notes: [The character creator](DESIGN-NOTES.md#the-character-creator)

Controls (numbers as in the .labels picture):

- 1. field: Tap to name (337x56)
- 2. Generate a random name (50x50)
- 3. Randomize Bro (337x48)
- 4. Back to the look you started with (337x48)
- 5. Enter BroTown (360x56)
- 6. Back to the main menu (30x34)
- 7. Bro type (412x54)
- 8. Hair (135x55)
- 9. Hats (135x55)
- 10. Skin (135x55)
- 11. Eyes (135x55)
- 12. Eyewear (135x55)
- 13. Beard (135x55)
- 14. Shirt (135x55)
- 15. Pants (135x55)
- 16. Shoes (135x55)
- 17. Original color (66x66)
- 18. Black (66x66)
- 19. Gray (66x66)
- 20. White (66x66)
- 21. Brown (66x66)
- 22. Red (66x66)
- 23. Orange (66x66)
- 24. Yellow (66x66)
- 25. Green (66x66)
- 26. Teal (66x66)
- 27. Blue (66x66)
- 28. Navy (66x66)
- 29. Purple (66x66)
- 30. Pink (66x66)
- 31. Pattern or draw on these pants (410x195)
- 32. Eraser, and open the editor (22x22) -- small for a finger: 22x22 px (aim for 44)
- 33. Colour 1, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 34. Colour 2, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 35. Colour 3, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 36. Colour 4, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 37. Colour 5, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 38. Colour 6, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 39. Colour 7, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 40. Colour 8, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 41. Colour 9, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 42. Colour 10, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 43. Colour 11, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 44. Colour 12, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 45. Colour 13, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 46. Colour 14, and open the editor (22x22) -- small for a finger: 22x22 px (aim for 44)
- 47. Colour 15, and open the editor (22x22) -- small for a finger: 22x22 px (aim for 44)
- 48. Brush 1 wide, and open the editor (130x26) -- drawn 130x26, touch area 132x32 px, under the 44 px touch guide
- 49. Brush 2 wide, and open the editor (130x26) -- drawn 130x26, touch area 132x32 px, under the 44 px touch guide
- 50. Brush 3 wide, and open the editor (130x26) -- drawn 130x26, touch area 132x32 px, under the 44 px touch guide

#### Creator: shoes tab -- [tablet/12-creator-tab-shoes.jpg](tablet/12-creator-tab-shoes.jpg) ([with numbered boxes](tablet/12-creator-tab-shoes.labels.jpg))

The character creator with the "shoes" tab of the Trait Picker open.

Design notes: [The character creator](DESIGN-NOTES.md#the-character-creator)

Controls (numbers as in the .labels picture):

- 1. field: Tap to name (337x56)
- 2. Generate a random name (50x50)
- 3. Randomize Bro (337x48)
- 4. Back to the look you started with (337x48)
- 5. Enter BroTown (360x56)
- 6. Back to the main menu (30x34)
- 7. Bro type (412x54)
- 8. Hair (135x55)
- 9. Hats (135x55)
- 10. Skin (135x55)
- 11. Eyes (135x55)
- 12. Eyewear (135x55)
- 13. Beard (135x55)
- 14. Shirt (135x55)
- 15. Pants (135x55)
- 16. Shoes (135x55)
- 17. Original color (66x66)
- 18. Black (66x66)
- 19. Brown (66x66)
- 20. Tan (66x66)
- 21. White (66x66)
- 22. Gray (66x66)
- 23. Red (66x66)
- 24. Blue (66x66)
- 25. Pattern these shoes (410x199)
- 26. Plain (76x76)
- 27. Stripes (76x76)
- 28. Bands (76x76)
- 29. Checks (76x76)
- 30. Diagonal (76x76)

#### Creator: the drawing editor -- [tablet/13-creator-paint.jpg](tablet/13-creator-paint.jpg) ([with numbered boxes](tablet/13-creator-paint.labels.jpg))

The editor the creator opens to draw on the character -- here a tattoo, from the Skin tab (the Shirt and Pants tabs open it for a worn shirt or trousers): canvas, brushes, colours, Done.

Design notes: [The character creator](DESIGN-NOTES.md#the-character-creator)

Controls (numbers as in the .labels picture):

- 1. Edit Face (front) (63x59)
- 2. Edit Chest + Arms (front) (81x74)
- 3. Turn round to the back (46x46)
- 4. Choose a ready-made design for your tattoo (179x34) -- 179x34 px, under the 44 px touch guide
- 5. Drag to move the view (48x44)
- 6. Zoom out (48x44)
- 7. Zoom in (48x44)
- 8. The whole area, at the zoom this opened on (48x44)
- 9. Draw freehand (65x44)
- 10. Drag for a straight line (65x44)
- 11. Drag for a box outline (65x44)
- 12. Drag for a circle outline (65x44)
- 13. Tap an area to flood it — with the eraser chosen, to clear i (65x44)
- 14. Pick a letter, then tap to place it (65x44)
- 15. Tap something you already drew to pick it up — recolour, res (65x44)
- 16. Brush 1 wide (133x44)
- 17. Brush 2 wide (133x44)
- 18. Brush 3 wide (133x44)
- 19. Mirror: paint both halves at once (62x44)
- 20. Eraser (55x55)
- 21. Colour 1 (55x55)
- 22. Colour 2 (55x55)
- 23. Colour 3 (55x55)
- 24. Colour 4 (55x55)
- 25. Colour 5 (55x55)
- 26. Colour 6 (55x55)
- 27. Colour 7 (55x55)
- 28. Colour 8 (55x55)
- 29. Colour 9 (55x55)
- 30. Colour 10 (55x55)
- 31. Colour 11 (55x55)
- 32. Colour 12 (55x55)
- 33. Colour 13 (55x55)
- 34. Colour 14 (55x55)
- 35. Colour 15 (55x55)
- 36. Erase the whole tattoo (113x38) -- 113x38 px, under the 44 px touch guide
- 37. Done (113x38) -- 113x38 px, under the 44 px touch guide

#### Creator: two designs on the pants -- [tablet/14-creator-paint-designs.jpg](tablet/14-creator-paint-designs.jpg) ([with numbered boxes](tablet/14-creator-paint-designs.labels.jpg))

The Pants editor with two ready-made Flame designs placed on the trousers, the second still held: Keep shape, Copy, Place and Cancel in the Select row; the layer row (To back, Back, Forward, To front, Delete) says "Layer 2 of 2 · design".

Design notes: [The character creator](DESIGN-NOTES.md#the-character-creator)

Controls (numbers as in the .labels picture):

- 1. Pattern (235x34) -- 235x34 px, under the 44 px touch guide
- 2. Drawing (235x34) -- 235x34 px, under the 44 px touch guide
- 3. Edit Pants (front) (84x120)
- 4. Turn round to the back (46x46)
- 5. Choose a ready-made design for your pants (179x34) -- 179x34 px, under the 44 px touch guide
- 6. Drag to move the view (48x44)
- 7. Zoom out (48x44)
- 8. Zoom in (48x44)
- 9. The whole area, at the zoom this opened on (48x44)
- 10. Draw freehand (65x44)
- 11. Drag for a straight line (65x44)
- 12. Drag for a box outline (65x44)
- 13. Drag for a circle outline (65x44)
- 14. Tap an area to flood it — with the eraser chosen, to clear i (65x44)
- 15. Pick a letter, then tap to place it (65x44)
- 16. Tap something you already drew to pick it up — recolour, res (65x44)
- 17. Keeping the proportions you drew — tap to size width and hei (99x44)
- 18. Make a copy of this one beside it, and hold the copy (99x44)
- 19. Finished with this one (99x44)
- 20. Throw this one away (99x44)
- 21. Mirror: paint both halves at once (62x44)
- 22. Send it behind everything else (91x38) -- 91x38 px, under the 44 px touch guide
- 23. One step further back (91x38) -- 91x38 px, under the 44 px touch guide
- 24. Take this one off the drawing (91x38) -- 91x38 px, under the 44 px touch guide
- 25. Eraser (55x55)
- 26. Colour 1 (55x55)
- 27. Colour 2 (55x55)
- 28. Colour 3 (55x55)
- 29. Colour 4 (55x55)
- 30. Colour 5 (55x55)
- 31. Colour 6 (55x55)
- 32. Colour 7 (55x55)
- 33. Colour 8 (55x55)
- 34. Colour 9 (55x55)
- 35. Colour 10 (55x55)
- 36. Colour 11 (55x55)
- 37. Colour 12 (55x55)
- 38. Colour 13 (55x55)
- 39. Colour 14 (55x55)
- 40. Colour 15 (55x55)
- 41. Undo the last thing you did (113x38) -- 113x38 px, under the 44 px touch guide
- 42. Erase the whole pants (113x38) -- 113x38 px, under the 44 px touch guide
- 43. Done (113x38) -- 113x38 px, under the 44 px touch guide

### Arriving in BroTown

#### Welcome, first seconds in the world -- [tablet/15-welcome.jpg](tablet/15-welcome.jpg) ([with numbered boxes](tablet/15-welcome.labels.jpg))

A brand-new character just arrived in BroTown: the welcome plate (with Skip tutorial) over the world with the dashboard folded.  The review then plays on as a player who pressed Skip tutorial, so no tutorial coach card is in the screens after this one.

Design notes: [Arriving in BroTown](DESIGN-NOTES.md#arriving-in-brotown)

Controls (numbers as in the .labels picture):

- 1. Skip tutorial (118x40) -- 118x40 px, under the 44 px touch guide
- 2. Reviewer, level 1: open Bro (418x144)
- 3. Ride the skateboard (44x44)
- 4. Jump (65x65)
- 5. Weapon in hand: Fists (44x44)
- 6. No bow yet (44x44)
- 7. No staff yet (44x44)
- 8. Minimize dashboard (56x44)
- 9. Bro (122x44)
- 10. Points (120x44)
- 11. Quests (120x44)
- 12. Leaderboards (120x44)
- 13. Codex (120x44)
- 14. More (120x44)
- 15. Filter: All Items (128x32) -- 128x32 px, under the 44 px touch guide
- 16. 2,550 coins (34x32) -- 34x32 px, under the 44 px touch guide
- 17. Iron Greaves (53x53)
- 18. Copper Greaves (53x53)
- 19. Iron Torso (53x53)
- 20. Copper Torso (53x53)
- 21. meal_garden_stew (53x53)
- 22. bar_copper (53x53)
- 23. fish_minnow (53x53)
- 24. ore_copper_ore (53x53)
- 25. wood_pine_log (53x53)
- 26. Info (127x18) -- small for a finger: 127x18 px (aim for 44)
- 27. Skills (127x18) -- small for a finger: 127x18 px (aim for 44)
- 28. Sword, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 29. Bow, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 30. Staff, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 31. Sword, empty (53x53)
- 32. Bow, empty (53x53)
- 33. Staff, empty (53x53)
- 34. Chest, empty (53x53)
- 35. Legs, empty (53x53)
- 36. Cape, empty (53x53)
- 37. Shield, empty (53x53)
- 38. Amulet, empty (53x53)
- 39. Gem, empty (53x53)
- 40. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)
- 41. Open the world map (132x132)
- 42. Alerts: 11 new (40x40) -- 40x40 px, under the 44 px touch guide

### The world (HUD)

#### BroTown, nothing open -- [tablet/16-hud.jpg](tablet/16-hud.jpg) ([with numbered boxes](tablet/16-hud.labels.jpg))

The resting game screen in the town square, as a player has it (v2.3.6920 on: no top bar): at the top left your round portrait in its steel frame with the HP, MP and energy bars running out to its right (a tap on the portrait opens Bro; your name and level are the plate under your bro); at the top right the minimap with its name plate ("BroTown", "safe") and the alerts bell under it with its count; the townsfolk with their name plates and quest marks; the controls (the stick, the weapon slots, the jump and attack buttons); and the dashboard band at the foot: its button row (the fold chip, Bro, Points, Quests, Ranks, Codex, More) and, unfolded, the Bro tab at rest (the bag and your gold at the left, your bro with Info and Skills in the middle, the nine worn slots and the pet bar at the right).

Design notes: [The world screen (HUD) and the controls](DESIGN-NOTES.md#the-world-screen-hud-and-the-controls)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Weapon in hand: Fists (44x44)
- 5. No bow yet (44x44)
- 6. No staff yet (44x44)
- 7. Expand dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Open the world map (132x132)
- 15. Alerts: 11 new (40x40) -- 40x40 px, under the 44 px touch guide

#### No man's land on the minimap -- [tablet/25-hud-pvp.jpg](tablet/25-hud-pvp.jpg) ([with numbered boxes](tablet/25-hud-pvp.labels.jpg))

In No man's land the minimap's name plate says "No man's land 1" in red under the land's name. Nothing is said or played on the way in; the plate and the red line along the band show it, and a tap on the plate says who can attack you.

Design notes: [Where you are and whether you're safe (the minimap's plate), and the player frame (gone)](DESIGN-NOTES.md#where-you-are-and-whether-youre-safe-the-minimaps-plate-and-the-player-frame-gone)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Weapon in hand: Fists (44x44)
- 5. No bow yet (44x44)
- 6. No staff yet (44x44)
- 7. Expand dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Open the world map (132x132)
- 15. Alerts: 11 new (40x40) -- 40x40 px, under the 44 px touch guide
- 16. No man's land 1: players can attack you here. Tap for what i (126x29) -- small for a finger: 126x29 px (aim for 44)

#### The minimap plate's window (No man's land) -- [tablet/26-nml-popup.jpg](tablet/26-nml-popup.jpg) ([with numbered boxes](tablet/26-nml-popup.labels.jpg))

A tap on the minimap's name plate in No man's land: who can attack you here and exactly what a player kill would take ("your 2,550 gold and the 12 things in your bag"), the Bank to keep things safe, then the rules.

Design notes: [Where you are and whether you're safe (the minimap's plate), and the player frame (gone)](DESIGN-NOTES.md#where-you-are-and-whether-youre-safe-the-minimaps-plate-and-the-player-frame-gone)

Controls (numbers as in the .labels picture):

- 1. Close (30x30) -- small for a finger: 30x30 px (aim for 44)
- 2. Got it (290x38) -- 290x38 px, under the 44 px touch guide

#### Outlaw, on the minimap -- [tablet/27-hud-outlaw.jpg](tablet/27-hud-outlaw.jpg) ([with numbered boxes](tablet/27-hud-outlaw.labels.jpg))

While you carry the red skull (you attacked a player first) the minimap's name plate says "Outlaw · 18 min" in red; a tap on it says the minutes left and that a player kill now takes everything, worn gear too.

Design notes: [Where you are and whether you're safe (the minimap's plate), and the player frame (gone)](DESIGN-NOTES.md#where-you-are-and-whether-youre-safe-the-minimaps-plate-and-the-player-frame-gone)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Weapon in hand: Fists (44x44)
- 5. No bow yet (44x44)
- 6. No staff yet (44x44)
- 7. Expand dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Open the world map (132x132)
- 15. Alerts: 11 new (40x40) -- 40x40 px, under the 44 px touch guide
- 16. Outlaw: you attacked a player first, 18 minutes left. Tap fo (126x29) -- small for a finger: 126x29 px (aim for 44)

#### BroTown, dashboard band open -- [tablet/28-hud-band.jpg](tablet/28-hud-band.jpg) ([with numbered boxes](tablet/28-hud-band.labels.jpg))

The same screen with the dashboard band unfolded: the bag, what you have equipped and your combat skills at a glance (since v2.3.4152 the same band on every screen, sideways and on a computer too, its slots counted from the room it has).

Design notes: [The world screen (HUD) and the controls](DESIGN-NOTES.md#the-world-screen-hud-and-the-controls), [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Weapon in hand: Fists (44x44)
- 5. No bow yet (44x44)
- 6. No staff yet (44x44)
- 7. Minimize dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Filter: All Items (128x32) -- 128x32 px, under the 44 px touch guide
- 15. 2,550 coins (34x32) -- 34x32 px, under the 44 px touch guide
- 16. Iron Greaves (53x53)
- 17. Copper Greaves (53x53)
- 18. Iron Torso (53x53)
- 19. Copper Torso (53x53)
- 20. meal_garden_stew (53x53)
- 21. bar_copper (53x53)
- 22. fish_minnow (53x53)
- 23. ore_copper_ore (53x53)
- 24. wood_pine_log (53x53)
- 25. Info (127x18) -- small for a finger: 127x18 px (aim for 44)
- 26. Skills (127x18) -- small for a finger: 127x18 px (aim for 44)
- 27. Sword, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 28. Bow, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 29. Staff, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 30. Sword, empty (53x53)
- 31. Bow, empty (53x53)
- 32. Staff, empty (53x53)
- 33. Chest, empty (53x53)
- 34. Legs, empty (53x53)
- 35. Cape, empty (53x53)
- 36. Shield, empty (53x53)
- 37. Amulet, empty (53x53)
- 38. Gem, empty (53x53)
- 39. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)
- 40. Open the world map (132x132)
- 41. Alerts: 11 new (40x40) -- 40x40 px, under the 44 px touch guide

#### BroTown, dashboard closed -- [tablet/29-hud-folded.jpg](tablet/29-hud-folded.jpg) ([with numbered boxes](tablet/29-hud-folded.labels.jpg))

The same screen with the dashboard closed: on every screen (upright, sideways, a computer) the band folds to its button row and the world takes the room; OPEN, or I on a computer, brings it back. (The old side column, ?oneband=0, folds to a strip at the edge.)

Design notes: [The world screen (HUD) and the controls](DESIGN-NOTES.md#the-world-screen-hud-and-the-controls)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Weapon in hand: Fists (44x44)
- 5. No bow yet (44x44)
- 6. No staff yet (44x44)
- 7. Expand dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Open the world map (132x132)
- 15. Alerts: 11 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Controls in use -- [tablet/30-hud-controls.jpg](tablet/30-hud-controls.jpg) ([with numbered boxes](tablet/30-hud-controls.labels.jpg))

Walking with the left stick (a phone) or WASD (a computer): the movement stick and the contextual right button show while you play.

Design notes: [The world screen (HUD) and the controls](DESIGN-NOTES.md#the-world-screen-hud-and-the-controls)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Weapon in hand: Fists (44x44)
- 5. No bow yet (44x44)
- 6. No staff yet (44x44)
- 7. Expand dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Open the world map (132x132)
- 15. Alerts: 11 new (40x40) -- 40x40 px, under the 44 px touch guide

#### The weapon pill: three weapons, the bow in hand -- [tablet/31-hud-weapons.jpg](tablet/31-hud-weapons.jpg) ([with numbered boxes](tablet/31-hud-weapons.labels.jpg))

The weapon pill centred at the foot of the world (the owner: "Put it centered bottom of screen area"): sword, bow and staff in three wells, the one in hand ringed in glowing gold in colour, the others grey. A tap or click on a grey well takes that weapon; on a computer the wells wear 1, 2 and 3.

Design notes: [The world screen (HUD) and the controls](DESIGN-NOTES.md#the-world-screen-hud-and-the-controls)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Dig: needs a shovel (157x38) -- 157x38 px, under the 44 px touch guide
- 3. Ride the skateboard (44x44)
- 4. Jump (65x65)
- 5. Switch to Fists (44x44)
- 6. Expand dashboard (56x44)
- 7. Bro (122x44)
- 8. Points (120x44)
- 9. Quests (120x44)
- 10. Leaderboards (120x44)
- 11. Codex (120x44)
- 12. More (120x44)
- 13. Open the world map (132x132)
- 14. Alerts: 11 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Next to Mayor Bro -- [tablet/32-near-mayor.jpg](tablet/32-near-mayor.jpg) ([with numbered boxes](tablet/32-near-mayor.labels.jpg))

Walking up to a character with a quest to give: the ! badge over his head and the name plates.  A step closer and his dialogue opens by itself (a tap on him, or E on a computer, opens it too).

Design notes: [Townsfolk, quest badges and the keepers](DESIGN-NOTES.md#townsfolk-quest-badges-and-the-keepers)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Expand dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Open the world map (132x132)
- 15. Alerts: 11 new (40x40) -- 40x40 px, under the 44 px touch guide

### Talking to characters

#### Mayor Bro talking -- [tablet/33-mayor-dialogue.jpg](tablet/33-mayor-dialogue.jpg) ([with numbered boxes](tablet/33-mayor-dialogue.labels.jpg))

Mayor Bro's dialogue: his portrait, his lines, and Next.  This is how every quest giver talks.

Design notes: [Talking to characters and taking quests](DESIGN-NOTES.md#talking-to-characters-and-taking-quests)

Controls (numbers as in the .labels picture):

- 1. See the quest (121x40) -- 121x40 px, under the 44 px touch guide

#### A quest offered -- [tablet/34-quest-offer.jpg](tablet/34-quest-offer.jpg) ([with numbered boxes](tablet/34-quest-offer.labels.jpg))

The quest offer at the end of the dialogue: what the quest asks, its rewards, Accept.

Design notes: [Talking to characters and taking quests](DESIGN-NOTES.md#talking-to-characters-and-taking-quests)

Controls (numbers as in the .labels picture):

- 1. Accept Quest (326x64)
- 2. Not now (326x40) -- 326x40 px, under the 44 px touch guide

#### Quest accepted -- [tablet/35-quest-accepted.jpg](tablet/35-quest-accepted.jpg) ([with numbered boxes](tablet/35-quest-accepted.labels.jpg))

After Accept: the QUEST ACCEPTED banner, and the quest pinned on screen with its objective.

Design notes: [Talking to characters and taking quests](DESIGN-NOTES.md#talking-to-characters-and-taking-quests)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Expand dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Open the world map (132x132)
- 15. Alerts: 11 new (40x40) -- 40x40 px, under the 44 px touch guide

#### The big arrow, the first weapon -- [tablet/36-guide-arrow.jpg](tablet/36-guide-arrow.jpg) ([with numbered boxes](tablet/36-guide-arrow.labels.jpg))

Just after the first quest hands over the sword and shield: a big gold arrow points at where to go to wear them (the fold handle, the Gear button or the weapon's tile), with a short line beside it.

Design notes: [Talking to characters and taking quests](DESIGN-NOTES.md#talking-to-characters-and-taking-quests)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Expand dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Open the world map (132x132)
- 15. Alerts: 11 new (40x40) -- 40x40 px, under the 44 px touch guide

#### A quest's tasks done: the card -- [tablet/37-quest-ready-card.jpg](tablet/37-quest-ready-card.jpg) ([with numbered boxes](tablet/37-quest-ready-card.labels.jpg))

The moment every task of a quest is done (the owner, 2026-12-02: "quest completion messages appear briefly on the screen then disappear and it's not effective"): a card at the top of the screen for 8 s, "QUEST COMPLETE", the quest's name and "Return to <giver>" beside the giver's face, while the Quests button flashes (sideways at rest the chip that opens the dashboard); a tap puts it away. The two gold words over your bro's head stay. ?questdone=0: the words alone, as before.

Design notes: [A quest's tasks done: the card that stays, and the Quests button flashing (v2.3.6953, card OG part 33)](DESIGN-NOTES.md#a-quests-tasks-done-the-card-that-stays-and-the-quests-button-flashing-v236953-card-og-part-33)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Expand dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Open the world map (132x132)
- 15. Alerts: 12 new (40x40) -- 40x40 px, under the 44 px touch guide

### Dashboard

#### Bro: the Overview -- [tablet/38-dash-bro.jpg](tablet/38-dash-bro.jpg) ([with numbered boxes](tablet/38-dash-bro.labels.jpg))

The Bro tab opens on its Overview, a showcase of your character with no scroll: three page marks (Overview lit, Combat, Progress); your portrait, name, title ("No title equipped") and "LV N" (no XP bar), a gold "N points" chip while points wait; Combat overview (DPS, Damage, Defense of the weapon in hand, Gear worn n/6; a tap: Details); Weapon mastery (Sword, Bow, Staff with their levels, "Equipped" on the one in hand; a tap: its combat stats); and one Your progress row (achievements n/33, lifetime kills, achievement points; a tap: Progress). 600 px and wider the three pages stand side by side.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [Bro: your pages, the Points window and Equipment](DESIGN-NOTES.md#bro-your-pages-the-points-window-and-equipment)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. No title. Choose one (55x14) -- small for a finger: 55x14 px (aim for 44)
- 8. Gear worn 2/6 (87x27) -- small for a finger: 87x27 px (aim for 44)
- 9. Combat stats: details (169x78)
- 10. Sword mastery, level 1: show its combat stats (54x129)
- 11. Bow mastery, level 1: show its combat stats (54x129)
- 12. Staff mastery, level 1: show its combat stats (54x129)
- 13. Sword Lv 1 (61x65)
- 14. Bow Lv 1 (61x65)
- 15. Staff Lv 1 (61x65)
- 16. Survival (65x65)
- 17. Damage 2 (65x64)
- 18. DPS 4.1 (65x64)
- 19. Attack speed 2.02 /s (65x64)
- 20. Range 9.4 (65x64)
- 21. Crit chance 1.0% (65x64)
- 22. Crit damage +0% (65x64)
- 23. Special damage +0% (65x64)
- 24. Element power +0 (65x64)
- 25. Achievements 0 of 33, lifetime kills 0, achievement points 0 (267x41) -- 267x41 px, under the 44 px touch guide
- 26. Life Skills: Total level 10 (132x39) -- 132x39 px, under the 44 px touch guide
- 27. Titles: 0 unlocked (132x39) -- 132x39 px, under the 44 px touch guide
- 28. Homestead: Nothing ready (132x39) -- 132x39 px, under the 44 px touch guide
- 29. Pet: No pet (132x39) -- 132x39 px, under the 44 px touch guide
- 30. Party: No party (132x39) -- 132x39 px, under the 44 px touch guide
- 31. Points: All spent (132x39) -- 132x39 px, under the 44 px touch guide
- 32. Achievements: 0 of 33 (132x39) -- 132x39 px, under the 44 px touch guide
- 33. Equipment: 2 of 6 worn (132x39) -- 132x39 px, under the 44 px touch guide
- 34. Close (56x44)
- 35. Bro (121x44)
- 36. Points (121x44)
- 37. Quests (121x44)
- 38. Leaderboards (121x44)
- 39. Codex (121x44)
- 40. More (121x44)
- 41. Open the world map (132x132)
- 42. Alerts: 12 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Bro: Combat stats -- [tablet/39-dash-bro-combat.jpg](tablet/39-dash-bro-combat.jpg) ([with numbered boxes](tablet/39-dash-bro-combat.labels.jpg))

The Combat page, from the Overview's Details: "‹ Overview" (the back chip) and the page marks, the Sword | Bow | Staff picker on the weapon in hand, then all thirteen stats at once in small cells, the label over its number: Offense (Damage, DPS, Attack speed, Range, Crit chance, Crit damage, Special damage, Element power, with the weapon's XP or "No sword equipped" beside the heading), Survivability (Defense, Armor, Dodge, Resist) and Mobility (Move speed). A cell is a tap to its explainer.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [Bro: your pages, the Points window and Equipment](DESIGN-NOTES.md#bro-your-pages-the-points-window-and-equipment)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. No title. Choose one (55x14) -- small for a finger: 55x14 px (aim for 44)
- 8. Gear worn 2/6 (87x27) -- small for a finger: 87x27 px (aim for 44)
- 9. Combat stats: details (169x78)
- 10. Sword mastery, level 1: show its combat stats (54x129)
- 11. Bow mastery, level 1: show its combat stats (54x129)
- 12. Staff mastery, level 1: show its combat stats (54x129)
- 13. Sword Lv 1 (61x65)
- 14. Bow Lv 1 (61x65)
- 15. Staff Lv 1 (61x65)
- 16. Survival (65x65)
- 17. Damage 2 (65x64)
- 18. DPS 4.1 (65x64)
- 19. Attack speed 2.02 /s (65x64)
- 20. Range 9.4 (65x64)
- 21. Crit chance 1.0% (65x64)
- 22. Crit damage +0% (65x64)
- 23. Special damage +0% (65x64)
- 24. Element power +0 (65x64)
- 25. Achievements 0 of 33, lifetime kills 0, achievement points 0 (267x41) -- 267x41 px, under the 44 px touch guide
- 26. Life Skills: Total level 10 (132x39) -- 132x39 px, under the 44 px touch guide
- 27. Titles: 0 unlocked (132x39) -- 132x39 px, under the 44 px touch guide
- 28. Homestead: Nothing ready (132x39) -- 132x39 px, under the 44 px touch guide
- 29. Pet: No pet (132x39) -- 132x39 px, under the 44 px touch guide
- 30. Party: No party (132x39) -- 132x39 px, under the 44 px touch guide
- 31. Points: All spent (132x39) -- 132x39 px, under the 44 px touch guide
- 32. Achievements: 0 of 33 (132x39) -- 132x39 px, under the 44 px touch guide
- 33. Equipment: 2 of 6 worn (132x39) -- 132x39 px, under the 44 px touch guide
- 34. Close (56x44)
- 35. Bro (121x44)
- 36. Points (121x44)
- 37. Quests (121x44)
- 38. Leaderboards (121x44)
- 39. Codex (121x44)
- 40. More (121x44)
- 41. Open the world map (132x132)
- 42. Alerts: 12 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Bro: the Bow's combat stats -- [tablet/40-dash-bro-bow.jpg](tablet/40-dash-bro-bow.jpg) ([with numbered boxes](tablet/40-dash-bro-bow.labels.jpg))

The Combat page opened from the Overview's Bow tile: the picker on Bow, and the thirteen stats as the bow would fight (its damage, swings a second, reach in tiles, the Bow lane's crit, special and elemental power; the shared five the same under every weapon), "No bow equipped" and dashes when there is none.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [Bro: your pages, the Points window and Equipment](DESIGN-NOTES.md#bro-your-pages-the-points-window-and-equipment)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. No title. Choose one (55x14) -- small for a finger: 55x14 px (aim for 44)
- 8. Gear worn 2/6 (87x27) -- small for a finger: 87x27 px (aim for 44)
- 9. Combat stats: details (169x78)
- 10. Sword mastery, level 1: show its combat stats (54x129)
- 11. Bow mastery, level 1: show its combat stats (54x129)
- 12. Staff mastery, level 1: show its combat stats (54x129)
- 13. Sword Lv 1 (61x65)
- 14. Bow Lv 1 (61x65)
- 15. Staff Lv 1 (61x65)
- 16. Survival (65x65)
- 17. Damage 2 (65x64)
- 18. DPS 4.1 (65x64)
- 19. Attack speed 2.02 /s (65x64)
- 20. Range 9.4 (65x64)
- 21. Crit chance 1.0% (65x64)
- 22. Crit damage +0% (65x64)
- 23. Special damage +0% (65x64)
- 24. Element power +0 (65x64)
- 25. Achievements 0 of 33, lifetime kills 0, achievement points 0 (267x41) -- 267x41 px, under the 44 px touch guide
- 26. Life Skills: Total level 10 (132x39) -- 132x39 px, under the 44 px touch guide
- 27. Titles: 0 unlocked (132x39) -- 132x39 px, under the 44 px touch guide
- 28. Homestead: Nothing ready (132x39) -- 132x39 px, under the 44 px touch guide
- 29. Pet: No pet (132x39) -- 132x39 px, under the 44 px touch guide
- 30. Party: No party (132x39) -- 132x39 px, under the 44 px touch guide
- 31. Points: All spent (132x39) -- 132x39 px, under the 44 px touch guide
- 32. Achievements: 0 of 33 (132x39) -- 132x39 px, under the 44 px touch guide
- 33. Equipment: 2 of 6 worn (132x39) -- 132x39 px, under the 44 px touch guide
- 34. Close (56x44)
- 35. Bro (121x44)
- 36. Points (121x44)
- 37. Quests (121x44)
- 38. Leaderboards (121x44)
- 39. Codex (121x44)
- 40. More (121x44)
- 41. Open the world map (132x132)
- 42. Alerts: 12 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Bro: Progress

The Progress page, from the Overview's progress row: the back chip and marks, the three counters (achievements n/33, lifetime kills, achievement points; a tap: Achievements) over the achievements bar, then every door of the Bro tab as tiles two across: Life Skills, Titles, Homestead, Pet, Party or Clan, Points (gold and glowing while points wait), Achievements, Equipment.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [Bro: your pages, the Points window and Equipment](DESIGN-NOTES.md#bro-your-pages-the-points-window-and-equipment)

_Not captured in this view: nothing to press at [data-bro-progress]_

#### Bro: Equipment (a window, reached by name) -- [tablet/42-dash-bro-equipment.jpg](tablet/42-dash-bro-equipment.jpg) ([with numbered boxes](tablet/42-dash-bro-equipment.labels.jpg))

The Equipment window over the Bro card: equipment slots, the figure, your stats as pills and families, under a title row with a close back to the card. Since the Gear tab the card's Equipment door opens Gear; this window is reached only by name (the roads that ask for it).

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [Bro: your pages, the Points window and Equipment](DESIGN-NOTES.md#bro-your-pages-the-points-window-and-equipment)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Close Equipment (44x28) -- small for a finger: 44x28 px (aim for 44)
- 8. Weapon (46x46)
- 9. Shield (46x46)
- 10. Chest (46x46)
- 11. Legs (46x46)
- 12. Amulet (46x46)
- 13. Cape (46x46)
- 14. HP 50 of 50: what it is made of (618x22) -- small for a finger: 618x22 px (aim for 44)
- 15. EN 100 of 100: what it is made of (618x22) -- small for a finger: 618x22 px (aim for 44)
- 16. MP 102 of 102: what it is made of (618x22) -- small for a finger: 618x22 px (aim for 44)
- 17. DAMAGE 4.09 DPS ▶ (618x22) -- small for a finger: 618x22 px (aim for 44)
- 18. DEFENSE 0% damage ▶ (618x22) -- small for a finger: 618x22 px (aim for 44)
- 19. Close (56x44)
- 20. Bro (121x44)
- 21. Points (121x44)
- 22. Quests (121x44)
- 23. Leaderboards (121x44)
- 24. Codex (121x44)
- 25. More (121x44)
- 26. Open the world map (132x132)
- 27. Alerts: 12 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Bro: Points in the dashboard -- [tablet/43-dash-bro-points.jpg](tablet/43-dash-bro-points.jpg) ([with numbered boxes](tablet/43-dash-bro-points.labels.jpg))

Four tabs show the weapon and Body stats. The demo occupies the same space as the grid, keeping the payment source and Apply visible.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [Bro: your pages, the Points window and Equipment](DESIGN-NOTES.md#bro-your-pages-the-points-window-and-equipment)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Close (42x44) -- 42x44 px, under the 44 px touch guide
- 8. Sword, Lv 1, 0 Sword points (186x47)
- 9. Bow, Lv 1, 0 Bow points (186x47)
- 10. Staff, Lv 1, 0 Staff points (186x47)
- 11. Body, All weapons (186x47)
- 12. Power 0 (262x66)
- 13. Speed 0 (262x66)
- 14. Range 0 (262x66)
- 15. Luck 0 (262x66)
- 16. Special 0 (262x66)
- 17. Element 0 (262x66)
- 18. Demo (160x53)
- 19. Open the world map (132x132)
- 20. Alerts: 12 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Bro: Life Skills -- [tablet/48-dash-bro-skills.jpg](tablet/48-dash-bro-skills.jpg) ([with numbered boxes](tablet/48-dash-bro-skills.labels.jpg))

The Life Skills page, under Bro (the card's Life Skills row opens it; back returns to the card): your life skills (mining, woodcutting, fishing, cooking, farming...) and their levels.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [Life skills](DESIGN-NOTES.md#life-skills)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Back from Life Skills (820x32) -- 820x32 px, under the 44 px touch guide
- 8. Woodcutting, level 1 (158x68)
- 9. Fishing, level 1 (158x68)
- 10. Mining, level 1 (158x68)
- 11. Farming, level 1 (158x68)
- 12. Trapping, level 1 (158x68)
- 13. Cooking, level 1 (158x68)
- 14. Smithing, level 1 (158x68)
- 15. Woodworking, level 1 (158x68)
- 16. Gem Cutting, level 1 (158x68)
- 17. Enchanting, level 1 (158x68)
- 18. Close (56x44)
- 19. Bro (121x44)
- 20. Points (121x44)
- 21. Quests (121x44)
- 22. Leaderboards (121x44)
- 23. Codex (121x44)
- 24. More (121x44)
- 25. Open the world map (132x132)
- 26. Alerts: 12 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Bro: a life skill in detail -- [tablet/49-dash-bro-skill-detail.jpg](tablet/49-dash-bro-skill-detail.jpg) ([with numbered boxes](tablet/49-dash-bro-skill-detail.labels.jpg))

One life skill opened: what it unlocks at each level, the XP it pays, each hit's odds.  Under the new frame (v2.3.6694) these lines are the skill's How it works page (Mining): each hit and the next level's, full and less XP, the benefit, where it is found, how it is earned, as facts in one container.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [Life skills](DESIGN-NOTES.md#life-skills), [Life Skills under the new dashboard (v2.3.6694, card UI2-life, the build's step 6)](DESIGN-NOTES.md#life-skills-under-the-new-dashboard-v236694-card-ui2-life-the-builds-step-6)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Back from Life Skills (820x32) -- 820x32 px, under the 44 px touch guide
- 8. ‹ All skills (53x25) -- drawn 53x25, touch area 95x39 px, under the 44 px touch guide
- 9. Close (56x44)
- 10. Bro (121x44)
- 11. Points (121x44)
- 12. Quests (121x44)
- 13. Leaderboards (121x44)
- 14. Codex (121x44)
- 15. More (121x44)
- 16. Open the world map (132x132)
- 17. Alerts: 12 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Codex -- [tablet/50-dash-encyclopedia.jpg](tablet/50-dash-encyclopedia.jpg) ([with numbered boxes](tablet/50-dash-encyclopedia.labels.jpg))

v2.3.6938 (card OG part 18, the owner's wireframe v9.5), under the former look (the default): the zero-scroll Codex. Four folder tabs (Monsters, Townsfolk, Gather, Items); on the left six picture tiles two by three (a monster's kills or "???", a spare slot dashed) and the pager "1 / 2"; on the right one card: the monster's picture, name, "Lv 1-40 · land · type", More, its element and kills, and its LOOT TABLE four chips two by two with a small pager past four. Nothing scrolls. `?cxgrid=0`: today's nine cards. Under the new frame (?ui2=1): The Codex (v2.3.6693): the kinds in one row at the top (Monsters chosen; Items, Resources, Townsfolk, Lands with their honest "Not in the Codex yet", Pets with its door to the pet journal), and under them a card for each kind of monster, three across: its picture first and largest, its name, its element and land, your kills, NEW; one not met a shape, "???" and "Not met yet". Sideways the kinds a column at the left and the cards one row. `?ui2=0`: today's tabs and grid.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The Monster Codex](DESIGN-NOTES.md#the-monster-codex)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Monsters (205x32) -- 205x32 px, under the 44 px touch guide
- 8. Townsfolk (205x32) -- 205x32 px, under the 44 px touch guide
- 9. Gather (205x32) -- 205x32 px, under the 44 px touch guide
- 10. Items (205x32) -- 205x32 px, under the 44 px touch guide
- 11. ??? (66x45)
- 12. ??? (66x45)
- 13. ??? (66x45)
- 14. ??? (66x45)
- 15. ??? (66x45)
- 16. ??? (66x45)
- 17. Next page (30x26) -- small for a finger: 30x26 px (aim for 44)
- 18. Close (56x44)
- 19. Bro (120x44)
- 20. Points (120x44)
- 21. Quests (120x44)
- 22. Leaderboards (120x44)
- 23. Codex (122x44)
- 24. More (120x44)
- 25. Open the world map (132x132)
- 26. Alerts: 12 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Codex: a monster -- [tablet/51-dash-codex-monster.jpg](tablet/51-dash-codex-monster.jpg) ([with numbered boxes](tablet/51-dash-codex-monster.labels.jpg))

The zero-scroll Codex's Monsters tab with every monster met (the owner's lever): six picture tiles two by three on the left with each one's kills, the pager under them; the second tile pressed, its card on the right -- its name, its land and levels, and its drops as rows (each its picture, name and chance: Every kill, or a percent), a Drops door at its top.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The Monster Codex](DESIGN-NOTES.md#the-monster-codex)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Monsters (205x32) -- 205x32 px, under the 44 px touch guide
- 8. Townsfolk (205x32) -- 205x32 px, under the 44 px touch guide
- 9. Gather (205x32) -- 205x32 px, under the 44 px touch guide
- 10. Items (205x32) -- 205x32 px, under the 44 px touch guide
- 11. Snowman (66x45)
- 12. Fire Goblin (66x45)
- 13. Mummy (66x45)
- 14. Rock Golem (66x45)
- 15. Storm Eye (66x45)
- 16. Water Frog (66x45)
- 17. Next page (30x26) -- small for a finger: 30x26 px (aim for 44)
- 18. Open its full page: what it does, its fight, where it lives  (48x26) -- small for a finger: 48x26 px (aim for 44)
- 19. Next page (24x22) -- small for a finger: 24x22 px (aim for 44)
- 20. Gold, Every kill (660x22) -- small for a finger: 660x22 px (aim for 44)
- 21. Fire Goblin Remains, Every kill (660x22) -- small for a finger: 660x22 px (aim for 44)
- 22. Lava Shard, 10% (660x22) -- small for a finger: 660x22 px (aim for 44)
- 23. Rare Gem, 0.5% (660x22) -- small for a finger: 660x22 px (aim for 44)
- 24. Close (56x44)
- 25. Bro (120x44)
- 26. Points (120x44)
- 27. Quests (120x44)
- 28. Leaderboards (120x44)
- 29. Codex (122x44)
- 30. More (120x44)
- 31. Open the world map (132x132)
- 32. Alerts: 12 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Codex: Townsfolk -- [tablet/52-dash-codex-grid-folk.jpg](tablet/52-dash-codex-grid-folk.jpg) ([with numbered boxes](tablet/52-dash-codex-grid-folk.labels.jpg))

The zero-scroll Codex's Townsfolk tab (v2.3.6938): six portraits two by three, a green dot on a quest giver, the pager; the card their name, "role · building", one of their lines, SERVICES (the building they keep, Diego's shop) and QUESTS & ACTIONS (Quests opens the Quests tab).

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The zero-scroll Codex (v2.3.6938, card OG part 18)](DESIGN-NOTES.md#the-zero-scroll-codex-v236938-card-og-part-18)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Monsters (205x32) -- 205x32 px, under the 44 px touch guide
- 8. Townsfolk (205x32) -- 205x32 px, under the 44 px touch guide
- 9. Gather (205x32) -- 205x32 px, under the 44 px touch guide
- 10. Items (205x32) -- 205x32 px, under the 44 px touch guide
- 11. Mayor Bro (66x45)
- 12. Diego (66x45)
- 13. Ace (66x45)
- 14. Blacksmith Bro (66x45)
- 15. Lil Bro (66x45)
- 16. Beastmaster Bro (66x45)
- 17. Next page (30x26) -- small for a finger: 30x26 px (aim for 44)
- 18. Open the Quests tab (654x32) -- 654x32 px, under the 44 px touch guide
- 19. Close (56x44)
- 20. Bro (120x44)
- 21. Points (120x44)
- 22. Quests (120x44)
- 23. Leaderboards (120x44)
- 24. Codex (122x44)
- 25. More (120x44)
- 26. Open the world map (132x132)
- 27. Alerts: 12 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Codex: Gather -- [tablet/53-dash-codex-grid-gather.jpg](tablet/53-dash-codex-grid-gather.jpg) ([with numbered boxes](tablet/53-dash-codex-grid-gather.labels.jpg))

The zero-scroll Codex's Gather tab (v2.3.6938): each grown tier of mining, woodcutting and fishing, its picture and "Lv N" (the level it asks); the card "Mining Lv 5 · Ore", the XP a harvest starts from, and its YIELD (a tap opens the item).

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The zero-scroll Codex (v2.3.6938, card OG part 18)](DESIGN-NOTES.md#the-zero-scroll-codex-v236938-card-og-part-18)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Monsters (205x32) -- 205x32 px, under the 44 px touch guide
- 8. Townsfolk (205x32) -- 205x32 px, under the 44 px touch guide
- 9. Gather (205x32) -- 205x32 px, under the 44 px touch guide
- 10. Items (205x32) -- 205x32 px, under the 44 px touch guide
- 11. Copper Ore (66x45)
- 12. Iron Ore (66x45)
- 13. Black Steel Ore (66x45)
- 14. Titanium Ore (66x45)
- 15. Obsidian Ore (66x45)
- 16. Pine Log (66x45)
- 17. Next page (30x26) -- small for a finger: 30x26 px (aim for 44)
- 18. Copper Ore, Every harvest (654x26) -- small for a finger: 654x26 px (aim for 44)
- 19. Close (56x44)
- 20. Bro (120x44)
- 21. Points (120x44)
- 22. Quests (120x44)
- 23. Leaderboards (120x44)
- 24. Codex (122x44)
- 25. More (120x44)
- 26. Open the world map (132x132)
- 27. Alerts: 12 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Codex: an item and its sources -- [tablet/54-dash-codex-grid-item.jpg](tablet/54-dash-codex-grid-item.jpg) ([with numbered boxes](tablet/54-dash-codex-grid-item.labels.jpg))

The zero-scroll Codex (v2.3.6938): a met monster's loot chip opened (the Iron Great Sword): the Items tab with it chosen, its kind and line, DROPPED BY / SOURCE four monsters two by two with the small pager, and Back in the header to the monster.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The zero-scroll Codex (v2.3.6938, card OG part 18)](DESIGN-NOTES.md#the-zero-scroll-codex-v236938-card-og-part-18)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Monsters (205x32) -- 205x32 px, under the 44 px touch guide
- 8. Townsfolk (205x32) -- 205x32 px, under the 44 px touch guide
- 9. Gather (205x32) -- 205x32 px, under the 44 px touch guide
- 10. Items (205x32) -- 205x32 px, under the 44 px touch guide
- 11. Iron Greatsword (66x45)
- 12. Gold Nugget (66x45)
- 13. Fire Goblin Remains (66x45)
- 14. Lava Shard (66x45)
- 15. Skeleton Remains (66x45)
- 16. Wind Shard (66x45)
- 17. Previous page (30x26) -- small for a finger: 30x26 px (aim for 44)
- 18. Next page (30x26) -- small for a finger: 30x26 px (aim for 44)
- 19. ‹ Back (47x28) -- small for a finger: 47x28 px (aim for 44)
- 20. Next page (24x22) -- small for a finger: 24x22 px (aim for 44)
- 21. Snowman, 0.2% (325x31) -- small for a finger: 325x31 px (aim for 44)
- 22. Fire Goblin, 0.2% (325x31) -- small for a finger: 325x31 px (aim for 44)
- 23. Mummy, 0.2% (325x31) -- small for a finger: 325x31 px (aim for 44)
- 24. Rock Golem, 0.2% (325x31) -- small for a finger: 325x31 px (aim for 44)
- 25. Close (56x44)
- 26. Bro (120x44)
- 27. Points (120x44)
- 28. Quests (120x44)
- 29. Leaderboards (120x44)
- 30. Codex (122x44)
- 31. More (120x44)
- 32. Open the world map (132x132)
- 33. Alerts: 12 new (40x40) -- 40x40 px, under the 44 px touch guide

#### More -- [tablet/55-dash-more.jpg](tablet/55-dash-more.jpg) ([with numbered boxes](tablet/55-dash-more.labels.jpg))

The row's More button: the game's other pages as tiles in three rows filling the band -- Daily spin, Achievements, Homestead, Alerts; Map, Social, Party, Guild, Pets; Journey, Settings, Account, Feedback, About -- each its picture and one word, gold-edged with a count where something waits (the daily spin, the alerts). A tile opens its page with a back button to More.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The More page and its pages](DESIGN-NOTES.md#the-more-page-and-its-pages)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Daily spin (158x67)
- 8. Achievements (240x67)
- 9. Homestead (240x67)
- 10. Notifications (158x67)
- 11. Map (158x67)
- 12. Social (158x67)
- 13. Party (158x67)
- 14. Guild (158x67)
- 15. Pets (158x67)
- 16. Journey (158x67)
- 17. Settings (158x67)
- 18. Account (158x67)
- 19. Feedback (158x67)
- 20. About (158x67)
- 21. Close (56x44)
- 22. Bro (120x44)
- 23. Points (120x44)
- 24. Quests (120x44)
- 25. Leaderboards (120x44)
- 26. Codex (120x44)
- 27. More (122x44)
- 28. Open the world map (132x132)
- 29. Alerts: 12 new (40x40) -- 40x40 px, under the 44 px touch guide

#### The one Bro tab: Info -- [tablet/66-one-bro.jpg](tablet/66-one-bro.jpg) ([with numbered boxes](tablet/66-one-bro.labels.jpg))

Gear and Bro as ONE tab, "Bro" (the owner, 2026-12-01: "I really like the system prototyped here where "bro" is consolidated into one menu"): the row Close, Bro, Quests, Ranks, Codex, More; the bag at the left, Equipped at the right with a Pet bar under the nine, and the middle card on Info: the bro wearing his gear, his name and Lv, and beneath him three chips, Sword, Bow and Staff, each Lv N and a thin XP bar. On the bro (v2.3.6935, card OG part 15), once the worker sends your sheet: ELO (the Ranks trophy) top left, ATK (a blade) bottom left, DEF (a shield) bottom right, each its picture and number, all three of the weapon in your hand; his name and Lv over him. ?onebro=0 the two tabs. Since v2.3.7116 (card OG part 42, the owner's showcase mockups) Info and Skills are one gold pill and Info is the bro, large, on a soft blue glow with a shadow at his feet, ELO, ATK and DEF a column at his left (each its word over a large number; a tap on ATK or DEF lights what feeds it), then the three weapons, each its picture large (35 px on a phone) with its level on a tag at its corner (no heading, the owner: "Skip adding the "weapon levels" text to just enlargen the 3 primary weapon skill icons"; no name); `?broshow=0` the card before.

Design notes: [The one Bro tab: Info and Skills (v2.3.6924, card OG part 3)](DESIGN-NOTES.md#the-one-bro-tab-info-and-skills-v236924-card-og-part-3)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Minimize dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Filter: All Items (128x32) -- 128x32 px, under the 44 px touch guide
- 15. 2,550 coins (34x32) -- 34x32 px, under the 44 px touch guide
- 16. slime-remnants (53x53)
- 17. Pine Shield (53x53)
- 18. Copper Great Sword (53x53)
- 19. Iron Greaves (53x53)
- 20. Copper Greaves (53x53)
- 21. Iron Torso (53x53)
- 22. Copper Torso (53x53)
- 23. meal_garden_stew (53x53)
- 24. bar_copper (53x53)
- 25. Info (127x18) -- small for a finger: 127x18 px (aim for 44)
- 26. Skills (127x18) -- small for a finger: 127x18 px (aim for 44)
- 27. Sword, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 28. Bow, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 29. Staff, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 30. Sword, empty (53x53)
- 31. Bow: Pine Bow (53x53)
- 32. Staff: Pine Staff (53x53)
- 33. Chest, empty (53x53)
- 34. Legs, empty (53x53)
- 35. Cape, empty (53x53)
- 36. Shield, empty (53x53)
- 37. Amulet, empty (53x53)
- 38. Gem, empty (53x53)
- 39. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)
- 40. Open the world map (132x132)
- 41. Alerts: 12 new (40x40) -- 40x40 px, under the 44 px touch guide

#### The one Bro tab: Skills -- [tablet/67-one-bro-skills.jpg](tablet/67-one-bro-skills.jpg) ([with numbered boxes](tablet/67-one-bro-skills.labels.jpg))

The middle card's Skills half of the pill (v2.3.7116, card OG part 42, the owner's showcase mockup): a list of doors, Character (your face), Sword, Bow and Staff (each Lv N), Life skills, a thin line between two, each a tap to its page in the card (upright; sideways the five are squares in one row). `?broshow=0`: the ten life skills as picture tiles (v2.3.6928).

Design notes: [The one Bro tab: Info and Skills (v2.3.6924, card OG part 3)](DESIGN-NOTES.md#the-one-bro-tab-info-and-skills-v236924-card-og-part-3)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Minimize dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Filter: All Items (128x32) -- 128x32 px, under the 44 px touch guide
- 15. 2,550 coins (34x32) -- 34x32 px, under the 44 px touch guide
- 16. slime-remnants (53x53)
- 17. Pine Shield (53x53)
- 18. Copper Great Sword (53x53)
- 19. Iron Greaves (53x53)
- 20. Copper Greaves (53x53)
- 21. Iron Torso (53x53)
- 22. Copper Torso (53x53)
- 23. meal_garden_stew (53x53)
- 24. bar_copper (53x53)
- 25. Info (127x18) -- small for a finger: 127x18 px (aim for 44)
- 26. Skills (127x18) -- small for a finger: 127x18 px (aim for 44)
- 27. Character: your defense stats and points (258x32) -- 258x32 px, under the 44 px touch guide
- 28. Sword, level 1: its stats and points (258x32) -- 258x32 px, under the 44 px touch guide
- 29. Bow, level 1: its stats and points (258x32) -- 258x32 px, under the 44 px touch guide
- 30. Staff, level 1: its stats and points (258x32) -- 258x32 px, under the 44 px touch guide
- 31. Life skills: the ten skills (258x32) -- 258x32 px, under the 44 px touch guide
- 32. Sword, empty (53x53)
- 33. Bow: Pine Bow (53x53)
- 34. Staff: Pine Staff (53x53)
- 35. Chest, empty (53x53)
- 36. Legs, empty (53x53)
- 37. Cape, empty (53x53)
- 38. Shield, empty (53x53)
- 39. Amulet, empty (53x53)
- 40. Gem, empty (53x53)
- 41. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)
- 42. Open the world map (132x132)
- 43. Alerts: 12 new (40x40) -- 40x40 px, under the 44 px touch guide

#### The one Bro tab: Character -- [tablet/68-one-bro-character.jpg](tablet/68-one-bro-character.jpg) ([with numbered boxes](tablet/68-one-bro-character.labels.jpg))

Skills, Character (v2.3.7116, the owner's showcase mockup: "Move detailed attributes and point allocation into Skills"): your combat level, the body's stats (Defense, Armor, Dodge, Resist, Move speed) and Points for the shared lane. ELO, ATK and DEF are on Info, at the bro's left.

Design notes: [The one Bro tab: Info and Skills (v2.3.6924, card OG part 3)](DESIGN-NOTES.md#the-one-bro-tab-info-and-skills-v236924-card-og-part-3)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Minimize dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Filter: All Items (128x32) -- 128x32 px, under the 44 px touch guide
- 15. 2,550 coins (34x32) -- 34x32 px, under the 44 px touch guide
- 16. slime-remnants (53x53)
- 17. Pine Shield (53x53)
- 18. Copper Great Sword (53x53)
- 19. Iron Greaves (53x53)
- 20. Copper Greaves (53x53)
- 21. Iron Torso (53x53)
- 22. Copper Torso (53x53)
- 23. meal_garden_stew (53x53)
- 24. bar_copper (53x53)
- 25. Info (127x18) -- small for a finger: 127x18 px (aim for 44)
- 26. Skills (127x18) -- small for a finger: 127x18 px (aim for 44)
- 27. Back (28x24) -- small for a finger: 28x24 px (aim for 44)
- 28. Points › (258x26) -- small for a finger: 258x26 px (aim for 44)
- 29. Sword, empty (53x53)
- 30. Bow: Pine Bow (53x53)
- 31. Staff: Pine Staff (53x53)
- 32. Chest, empty (53x53)
- 33. Legs, empty (53x53)
- 34. Cape, empty (53x53)
- 35. Shield, empty (53x53)
- 36. Amulet, empty (53x53)
- 37. Gem, empty (53x53)
- 38. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)
- 39. Open the world map (132x132)
- 40. Alerts: 12 new (40x40) -- 40x40 px, under the 44 px touch guide

#### The one Bro tab: worn slots filled green -- [tablet/69-one-bro-worn.jpg](tablet/69-one-bro-worn.jpg) ([with numbered boxes](tablet/69-one-bro-worn.labels.jpg))

The owner, 2026-12-01: the bag's next row peeks under the third, cut off and shaded (no empty strip); the nine Equipped slots centred between the title and the Pet bar; every slot that holds an item has the game's green behind the item ("I like green background better"), its grade border and the hand's gold as before; empty slots plain.

Design notes: [The one Bro tab: Info and Skills (v2.3.6924, card OG part 3)](DESIGN-NOTES.md#the-one-bro-tab-info-and-skills-v236924-card-og-part-3)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Minimize dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Filter: All Items (128x32) -- 128x32 px, under the 44 px touch guide
- 15. 2,550 coins (34x32) -- 34x32 px, under the 44 px touch guide
- 16. slime-remnants (53x53)
- 17. Pine Shield (53x53)
- 18. Copper Great Sword (53x53)
- 19. Iron Greaves (53x53)
- 20. Copper Greaves (53x53)
- 21. Iron Torso (53x53)
- 22. Copper Torso (53x53)
- 23. meal_garden_stew (53x53)
- 24. bar_copper (53x53)
- 25. Info (127x18) -- small for a finger: 127x18 px (aim for 44)
- 26. Skills (127x18) -- small for a finger: 127x18 px (aim for 44)
- 27. Sword, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 28. Bow, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 29. Staff, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 30. Sword, empty (53x53)
- 31. Bow: Pine Bow (53x53)
- 32. Staff: Pine Staff (53x53)
- 33. Chest, empty (53x53)
- 34. Legs, empty (53x53)
- 35. Cape, empty (53x53)
- 36. Shield, empty (53x53)
- 37. Amulet, empty (53x53)
- 38. Gem, empty (53x53)
- 39. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)
- 40. Open the world map (132x132)
- 41. Alerts: 12 new (40x40) -- 40x40 px, under the 44 px touch guide

#### The one Bro tab: ATK lit

A tap on the ATK badge on the bro (v2.3.6935, card OG part 15: "highlight the items and points contributing to that stat instead of taking to points allocation screen"): the weapon in hand wears a gold ring and glow outside its green, its damage on a small tag under it, every other slot dimmed; the three chips under the bro give way to the lit points (each spent point that adds to ATK, its picture and +n; a tap opens Points at that lane). A second tap or a tap anywhere else puts it out.

Design notes: [The one Bro tab: Info and Skills (v2.3.6924, card OG part 3)](DESIGN-NOTES.md#the-one-bro-tab-info-and-skills-v236924-card-og-part-3)

_Not captured in this view: nothing to press at button[data-stat-badge="atk"]_

#### Quests: one list (a word beside each giver) and one card -- [tablet/72-og-quest-cards.jpg](tablet/72-og-quest-cards.jpg) ([with numbered boxes](tablet/72-og-quest-cards.labels.jpg))

Since v2.3.6951 (the owner, 2026-12-02: "They don't realize which one they're on"): no tab row; ONE list on the left, every quest in it (in hand, the tracked one first; the daily rewards as one entry; untaken; done, dimmed), each the giver's picture with its kind's word beside it (Active gold, Daily blue, Untaken lavender, Done green) and its name under the word; the card's top says the same word (?questwords=0: the four tabs). Since v2.3.6937 (the owner, 2026-12-01, with their wireframe: "Modify the structures of quest and codex to be like this wireframe mockup."): the Quests tab in today's band is four folder tabs (Active | Daily | Untaken | Done); on the left a 60 px rail of quest tiles (the thing's picture, a gold star on the one you track, a corner badge: the count "0/4", a green tick once it can be handed in, "!" for one on offer); on the right ONE card: the giver's face (a tap shows their line in a bubble), the quest's name, "giver · place", the star (Track); what to do with its count and bar ("Ready! Return to <giver>" once it is all there); the reward chips; Gold Road (the world map's gold road, only where the map can show it) and Codex (the Codex tab). The card never scrolls on an upright phone. Daily is today's daily rewards card; an empty tab says "No quests here". ?questcards=0 gives back today's pages.

Design notes: [Quests as the owner's wireframe: one list with a word beside each giver, one card (v2.3.6937, card OG part 17; the list v2.3.6951, card OG part 31)](DESIGN-NOTES.md#quests-as-the-owners-wireframe-one-list-with-a-word-beside-each-giver-one-card-v236937-card-og-part-17-the-list-v236951-card-og-part-31)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Active: Into the Blue (185x49)
- 8. Daily: Daily rewards (185x49)
- 9. Mayor Bro. Tap to hear what they said (40x40) -- 40x40 px, under the 44 px touch guide
- 10. Track this quest (40x40) -- 40x40 px, under the 44 px touch guide
- 11. Show the way on the world map (302x34) -- 302x34 px, under the 44 px touch guide
- 12. Codex (302x34) -- 302x34 px, under the 44 px touch guide
- 13. Close (56x44)
- 14. Bro (120x44)
- 15. Points (120x44)
- 16. Quests (122x44)
- 17. Leaderboards (120x44)
- 18. Codex (120x44)
- 19. More (120x44)
- 20. Open the world map (132x132)
- 21. Alerts: 12 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Ranks and your place -- [tablet/73-og-ranks-drum.jpg](tablet/73-og-ranks-drum.jpg) ([with numbered boxes](tablet/73-og-ranks-drum.labels.jpg))

A full-width board with five places per page, medal shields and a highlighted personal row. A shortcut appears when your place is on another page.

Design notes: [Ranks as the owner's wireframe v9.8: the drum, five rows, YOUR RANK (v2.3.6940, card OG part 20)](DESIGN-NOTES.md#ranks-as-the-owners-wireframe-v98-the-drum-five-rows-your-rank-v236940-card-og-part-20)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. All Ranks (97x35) -- 97x35 px, under the 44 px touch guide
- 8. Close (56x44)
- 9. Bro (120x44)
- 10. Points (120x44)
- 11. Quests (120x44)
- 12. Leaderboards (122x44)
- 13. Codex (120x44)
- 14. More (120x44)
- 15. Open the world map (132x132)
- 16. Alerts: 12 new (40x40) -- 40x40 px, under the 44 px touch guide

#### All Ranks -- [tablet/74-og-ranks-dir.jpg](tablet/74-og-ranks-dir.jpg) ([with numbered boxes](tablet/74-og-ranks-dir.labels.jpg))

One group at a time with large icons. Skills has ten buttons in two rows. A tap opens its board and the close button returns to the previous page.

Design notes: [Ranks as the owner's wireframe v9.8: the drum, five rows, YOUR RANK (v2.3.6940, card OG part 20)](DESIGN-NOTES.md#ranks-as-the-owners-wireframe-v98-the-drum-five-rows-your-rank-v236940-card-og-part-20)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Core (189x35) -- 189x35 px, under the 44 px touch guide
- 8. Fun (189x35) -- 189x35 px, under the 44 px touch guide
- 9. Stats (189x35) -- 189x35 px, under the 44 px touch guide
- 10. Skills (189x35) -- drawn 189x35, touch area 189x38 px, under the 44 px touch guide
- 11. Close (40x35) -- 40x35 px, under the 44 px touch guide
- 12. Mining (157x78)
- 13. Woodcutting (157x78)
- 14. Fishing (157x78)
- 15. Farming (157x78)
- 16. Cooking (157x78)
- 17. Blacksmithing (157x78)
- 18. Woodworking (157x78)
- 19. Gem Cutting (157x78)
- 20. Trapping (157x78)
- 21. Enchanting (157x78)
- 22. Close (56x44)
- 23. Bro (120x44)
- 24. Points (120x44)
- 25. Quests (120x44)
- 26. Leaderboards (122x44)
- 27. Codex (120x44)
- 28. More (120x44)
- 29. Open the world map (132x132)
- 30. Alerts: 12 new (40x40) -- 40x40 px, under the 44 px touch guide

### The world (HUD)

#### Round Bro portrait and three gauges -- [tablet/75-hud-frame.jpg](tablet/75-hud-frame.jpg) ([with numbered boxes](tablet/75-hud-frame.labels.jpg))

The compact steel case shows HP, MP and EN with centred numbers, resource icons and a gold portrait ring. The name and level stay under your bro. A tap opens Bro.

Design notes: [No top bar, the framed HUD and your name plate (v2.3.6930, card OG part 9)](DESIGN-NOTES.md#no-top-bar-the-framed-hud-and-your-name-plate-v236930-card-og-part-9)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Expand dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Open the world map (132x132)
- 15. Alerts: 12 new (40x40) -- 40x40 px, under the 44 px touch guide

### Dashboard: More

#### A window that could not open -- [tablet/121-lazy-cantopen.jpg](tablet/121-lazy-cantopen.jpg) ([with numbered boxes](tablet/121-lazy-cantopen.labels.jpg))

"Couldn't open this": a window whose code could not be loaded (a game left open across an update), with Reload and Close, over the game, which plays on.

Design notes: [A window that could not open](DESIGN-NOTES.md#a-window-that-could-not-open)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Back from Settings (820x32) -- 820x32 px, under the 44 px touch guide
- 8. Close (56x44)
- 9. Bro (120x44)
- 10. Points (120x44)
- 11. Quests (120x44)
- 12. Leaderboards (120x44)
- 13. Codex (120x44)
- 14. More (122x44)
- 15. Open the world map (132x132)
- 16. Alerts: 12 new (40x40) -- 40x40 px, under the 44 px touch guide
- 17. Reload (77x40) -- 77x40 px, under the 44 px touch guide
- 18. Close (67x40) -- 67x40 px, under the 44 px touch guide

#### Settings -- [tablet/122-more-settings.jpg](tablet/122-more-settings.jpg) ([with numbered boxes](tablet/122-more-settings.labels.jpg))

Settings: sound, graphics, controls and the rest.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The More page and its pages](DESIGN-NOTES.md#the-more-page-and-its-pages)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Back from Settings (820x32) -- 820x32 px, under the 44 px touch guide
- 8. (button, no label) (56x44)
- 9. field: 100 (646x44)
- 10. field: 100 (646x44)
- 11. Auto (260x44)
- 12. Left (260x44)
- 13. Right (260x44)
- 14. Close (56x44)
- 15. Bro (120x44)
- 16. Points (120x44)
- 17. Quests (120x44)
- 18. Leaderboards (120x44)
- 19. Codex (120x44)
- 20. More (122x44)
- 21. Open the world map (132x132)
- 22. Alerts: 12 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Pets -- [tablet/123-more-pets.jpg](tablet/123-more-pets.jpg) ([with numbered boxes](tablet/123-more-pets.labels.jpg))

Your pets: the ones you caught, the one out with you, the journal of kinds.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The More page and its pages](DESIGN-NOTES.md#the-more-page-and-its-pages)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Back from Pets (820x32) -- 820x32 px, under the 44 px touch guide
- 8. More room (375x40) -- 375x40 px, under the 44 px touch guide
- 9. Close (56x44)
- 10. Bro (120x44)
- 11. Points (120x44)
- 12. Quests (120x44)
- 13. Leaderboards (120x44)
- 14. Codex (120x44)
- 15. More (122x44)
- 16. Open the world map (132x132)
- 17. Alerts: 12 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Social -- [tablet/124-more-social.jpg](tablet/124-more-social.jpg) ([with numbered boxes](tablet/124-more-social.labels.jpg))

Social: your friends list and messages.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The More page and its pages](DESIGN-NOTES.md#the-more-page-and-its-pages)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Back from Social (820x32) -- 820x32 px, under the 44 px touch guide
- 8. Add friend (101x38) -- 101x38 px, under the 44 px touch guide
- 9. Blocked players (44x38) -- 44x38 px, under the 44 px touch guide
- 10. Friends (0) (401x34) -- 401x34 px, under the 44 px touch guide
- 11. Requests (0) (401x34) -- 401x34 px, under the 44 px touch guide
- 12. Close (56x44)
- 13. Bro (120x44)
- 14. Points (120x44)
- 15. Quests (120x44)
- 16. Leaderboards (120x44)
- 17. Codex (120x44)
- 18. More (122x44)
- 19. Open the world map (132x132)
- 20. Alerts: 12 new (40x40) -- 40x40 px, under the 44 px touch guide

### Dashboard

#### Bro: Achievements -- [tablet/125-dash-bro-achievements.jpg](tablet/125-dash-bro-achievements.jpg) ([with numbered boxes](tablet/125-dash-bro-achievements.labels.jpg))

The Achievements page (a tile on More, a door on Bro's Progress): the back chip and ACHIEVEMENTS, your achievement points and "n/33", the title line ("No title yet: tap one you have"), the tier tabs (All, Common, Rare, Super-rare), then one row an achievement -- its picture, name, what it asks, its AP and the day it was earned; the test character has two (First Blood, Blooded).

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [Feats (v2.3.6695, card UI2-feats, the build's step 6)](DESIGN-NOTES.md#feats-v236695-card-ui2-feats-the-builds-step-6)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Back from Achievements (145x32) -- 145x32 px, under the 44 px touch guide
- 8. All (41x44) -- 41x44 px, under the 44 px touch guide
- 9. Common (78x44)
- 10. Rare (53x44)
- 11. Super-rare (87x44)
- 12. First Blood 10 AP Defeat your first monster Dec 15 (804x50)
- 13. Blooded 10 AP Melee, Bow or Magic to Lv 10 Dec 15 (804x50)
- 14. Into the Dark 10 AP Clear a dungeon (804x50)
- 15. Close (56x44)
- 16. Bro (121x44)
- 17. Points (121x44)
- 18. Quests (121x44)
- 19. Leaderboards (121x44)
- 20. Codex (121x44)
- 21. More (121x44)
- 22. Open the world map (132x132)
- 23. Alerts: 14 new (40x40) -- 40x40 px, under the 44 px touch guide

### Dashboard: More

#### Journey -- [tablet/131-more-journey.jpg](tablet/131-more-journey.jpg) ([with numbered boxes](tablet/131-more-journey.labels.jpg))

Your journey: kills, deaths, lifetime gold and XP, duels won and the deepest zone (the Character page's old third tab).

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The More page and its pages](DESIGN-NOTES.md#the-more-page-and-its-pages)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Back from Journey (820x32) -- 820x32 px, under the 44 px touch guide
- 8. Close (56x44)
- 9. Bro (120x44)
- 10. Points (120x44)
- 11. Quests (120x44)
- 12. Leaderboards (120x44)
- 13. Codex (120x44)
- 14. More (122x44)
- 15. Open the world map (132x132)
- 16. Alerts: 14 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Account -- [tablet/132-more-account.jpg](tablet/132-more-account.jpg) ([with numbered boxes](tablet/132-more-account.labels.jpg))

Your account: Log out (or Switch character, with more than one bro on the device), then your Login Key: how to carry this character to another device.

Design notes: [The login door and your Login Key](DESIGN-NOTES.md#the-login-door-and-your-login-key), [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The More page and its pages](DESIGN-NOTES.md#the-more-page-and-its-pages)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Back from Account (820x32) -- 820x32 px, under the 44 px touch guide
- 8. Log out to the character screen (808x44)
- 9. Copy Login Key (808x44)
- 10. Close (56x44)
- 11. Bro (120x44)
- 12. Points (120x44)
- 13. Quests (120x44)
- 14. Leaderboards (120x44)
- 15. Codex (120x44)
- 16. More (122x44)
- 17. Open the world map (132x132)
- 18. Alerts: 14 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Notifications -- [tablet/133-more-notifications.jpg](tablet/133-more-notifications.jpg) ([with numbered boxes](tablet/133-more-notifications.labels.jpg))

Notifications: world chat and the game's news, newest first (the bell that was in the world's corner), with Show on screen.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The More page and its pages](DESIGN-NOTES.md#the-more-page-and-its-pages)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Back from Notifications (820x32) -- 820x32 px, under the 44 px touch guide
- 8. Show on screen (115x36) -- 115x36 px, under the 44 px touch guide
- 9. Close (56x44)
- 10. Bro (120x44)
- 11. Points (120x44)
- 12. Quests (120x44)
- 13. Leaderboards (120x44)
- 14. Codex (120x44)
- 15. More (122x44)
- 16. Open the world map (132x132)
- 17. Alerts (40x40) -- 40x40 px, under the 44 px touch guide

#### About & privacy -- [tablet/134-more-about.jpg](tablet/134-more-about.jpg) ([with numbered boxes](tablet/134-more-about.labels.jpg))

About the game, privacy, rules and credits.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The More page and its pages](DESIGN-NOTES.md#the-more-page-and-its-pages)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Back from About & privacy (820x32) -- 820x32 px, under the 44 px touch guide
- 8. Close (56x44)
- 9. Bro (120x44)
- 10. Points (120x44)
- 11. Quests (120x44)
- 12. Leaderboards (120x44)
- 13. Codex (120x44)
- 14. More (122x44)
- 15. Open the world map (132x132)
- 16. Alerts (40x40) -- 40x40 px, under the 44 px touch guide

#### Feedback -- [tablet/135-more-feedback.jpg](tablet/135-more-feedback.jpg) ([with numbered boxes](tablet/135-more-feedback.labels.jpg))

Sending feedback to the developer.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The More page and its pages](DESIGN-NOTES.md#the-more-page-and-its-pages)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Back from Feedback (820x32) -- 820x32 px, under the 44 px touch guide
- 8. Submit (400x44)
- 9. Browse (400x44)
- 10. field: Tell us what's working or broken… (808x72)
- 11. Bug (42x32) -- 42x32 px, under the 44 px touch guide
- 12. Balance (64x32) -- 64x32 px, under the 44 px touch guide
- 13. Remove (65x32) -- 65x32 px, under the 44 px touch guide
- 14. Add (43x32) -- 43x32 px, under the 44 px touch guide
- 15. Improve (66x32) -- 66x32 px, under the 44 px touch guide
- 16. Praise (55x32) -- 55x32 px, under the 44 px touch guide
- 17. Close (56x44)
- 18. Bro (120x44)
- 19. Points (120x44)
- 20. Quests (120x44)
- 21. Leaderboards (120x44)
- 22. Codex (120x44)
- 23. More (122x44)
- 24. Open the world map (132x132)
- 25. Alerts (40x40) -- 40x40 px, under the 44 px touch guide

### Dashboard

#### Bag -- [tablet/136-dash-bag.jpg](tablet/136-dash-bag.jpg) ([with numbered boxes](tablet/136-dash-bag.labels.jpg))

The bag: everything you carry, filtered by kind; a tap on an item opens its card.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [The bag and item cards](DESIGN-NOTES.md#the-bag-and-item-cards)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Minimize dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Filter: All Items (128x32) -- 128x32 px, under the 44 px touch guide
- 15. 2,550 coins (34x32) -- 34x32 px, under the 44 px touch guide
- 16. slime-remnants (53x53)
- 17. Pine Shield (53x53)
- 18. Copper Great Sword (53x53)
- 19. Iron Greaves (53x53)
- 20. Copper Greaves (53x53)
- 21. Iron Torso (53x53)
- 22. Copper Torso (53x53)
- 23. meal_garden_stew (53x53)
- 24. bar_copper (53x53)
- 25. Info (127x18) -- small for a finger: 127x18 px (aim for 44)
- 26. Skills (127x18) -- small for a finger: 127x18 px (aim for 44)
- 27. Sword, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 28. Bow, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 29. Staff, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 30. Sword, empty (53x53)
- 31. Bow: Pine Bow (53x53)
- 32. Staff: Pine Staff (53x53)
- 33. Chest, empty (53x53)
- 34. Legs, empty (53x53)
- 35. Cape, empty (53x53)
- 36. Shield, empty (53x53)
- 37. Amulet, empty (53x53)
- 38. Gem, empty (53x53)
- 39. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)
- 40. Open the world map (132x132)
- 41. Alerts (40x40) -- 40x40 px, under the 44 px touch guide

#### An item card -- [tablet/137-item-card.jpg](tablet/137-item-card.jpg) ([with numbered boxes](tablet/137-item-card.labels.jpg))

The item card on its sell sheet: the item's picture and name over the Auction House's price sheet (how many, your price, Put it up / Back). The Gear tab offers no Sell (v2.3.4191); the card keeps its own.

Design notes: [The bag and item cards](DESIGN-NOTES.md#the-bag-and-item-cards)

Controls (numbers as in the .labels picture):

- 1. Pin to the top of the bag (26x26) -- drawn 26x26, touch area 42x42 px, under the 44 px touch guide
- 2. Woodcutting Axe (80x80)
- 3. X (218x44)
- 4. field: 0 (84x36) -- 84x36 px, under the 44 px touch guide
- 5. Put it up (97x44)
- 6. Back (97x44)

#### The Gear tab -- [tablet/138-gear-tab.jpg](tablet/138-gear-tab.jpg) ([with numbered boxes](tablet/138-gear-tab.labels.jpg))

The resting dashboard as the owner's second mockup and notes (v2.3.4151, A4 v2.3.4191): the bag ("All Items" with a funnel and a chevron, the coins beside it -- the coin picture with the amount as a count badge, as on a bag slot -- three square slots a row and three rows in view, the rest by scrolling) | ONE card, no tabs, which never scrolls: "<name> Lv N" on top, your bro full-body in the middle wearing what is equipped (the Character page's own figure, facing southwest), the HP, MP and EN bars below (stamina is the game's energy: one bar) -- no skill tiles (they are on the Bro page) and no headshot | "Equipped" over Sword, Bow, Staff / Chest, Legs, Cape / Shield, Amulet, Gem, its cells the bag's squares' size (the weapon in hand gold). In the sideways one band the three sit in one short row (the figure at the card's left, the name and bars beside it); a computer switches weapons with its keys 1 2 3 (no weapon bar in the tab).

Design notes: [The Gear tab](DESIGN-NOTES.md#the-gear-tab)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Minimize dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Filter: All Items (128x32) -- 128x32 px, under the 44 px touch guide
- 15. 2,550 coins (34x32) -- 34x32 px, under the 44 px touch guide
- 16. Test Staff (53x53)
- 17. Test Bow (53x53)
- 18. Test Great Sword (53x53)
- 19. Copper Great Sword (53x53)
- 20. slime-remnants (53x53)
- 21. Pine Shield (53x53)
- 22. Iron Greaves (53x53)
- 23. Copper Greaves (53x53)
- 24. Iron Torso (53x53)
- 25. Info (127x18) -- small for a finger: 127x18 px (aim for 44)
- 26. Skills (127x18) -- small for a finger: 127x18 px (aim for 44)
- 27. Sword, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 28. Bow, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 29. Staff, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 30. Sword, empty (53x53)
- 31. Bow: Pine Bow (53x53)
- 32. Staff: Pine Staff (53x53)
- 33. Chest, empty (53x53)
- 34. Legs, empty (53x53)
- 35. Cape, empty (53x53)
- 36. Shield, empty (53x53)
- 37. Amulet, empty (53x53)
- 38. Gem, empty (53x53)
- 39. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)
- 40. Open the world map (132x132)
- 41. Alerts (40x40) -- 40x40 px, under the 44 px touch guide

#### Gear tab: a slot tapped -- [tablet/139-gear-slot-selected.jpg](tablet/139-gear-slot-selected.jpg) ([with numbered boxes](tablet/139-gear-slot-selected.labels.jpg))

The Sword slot tapped: its bright blue ring (3 px, a dark gap and a glow, unlike a rare piece's thin edge), the bag filtered to swords (the pill reads "Swords" with an × beside it that clears it), and the card, wearing the same blue, showing the sword: its framed picture beside its name in its grade's colour, the grade's stars under it (one white for normal, two blue rare, three orange elite, four gold godly), "Hardness N/5" as a number line of five marks, its numbers as four large pills two to a row (each its picture: DMG, DPS, SPD, RNG), and one gold button, Unequip, at the card's foot.

Design notes: [The Gear tab](DESIGN-NOTES.md#the-gear-tab)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Minimize dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Filter: Swords (99x32) -- 99x32 px, under the 44 px touch guide
- 15. Clear the filter (26x32) -- small for a finger: 26x32 px (aim for 44)
- 16. 2,550 coins (34x32) -- 34x32 px, under the 44 px touch guide
- 17. Test Great Sword (53x53)
- 18. Copper Great Sword (53x53)
- 19. Close the details (36x36) -- 36x36 px, under the 44 px touch guide
- 20. Sword, empty (53x53)
- 21. Bow: Pine Bow (53x53)
- 22. Staff: Pine Staff (53x53)
- 23. Chest, empty (53x53)
- 24. Legs, empty (53x53)
- 25. Cape, empty (53x53)
- 26. Shield, empty (53x53)
- 27. Amulet, empty (53x53)
- 28. Gem, empty (53x53)
- 29. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)
- 30. Open the world map (132x132)
- 31. Alerts (40x40) -- 40x40 px, under the 44 px touch guide

#### Gear tab: a bag weapon compared -- [tablet/140-gear-compare.jpg](tablet/140-gear-compare.jpg) ([with numbered boxes](tablet/140-gear-compare.labels.jpg))

With the bag filtered to swords, a spare sword in the bag tapped: its blue ring, and the card (wearing the same blue) showing it -- its framed picture, its name in its grade's colour, its stars and "Hardness N/5" (no "Copper · Greatsword" subtitle), then its numbers as large pills two to a row, each with the change against the sword in its slot inside it (a green ▲ +N, a red ▼ -N, or "--" for the same), ONE gold button at its foot (Equip) with a "⋯" beside it for the rest (Drop, Pin, Inspect where they apply); the name always whole (smaller rather than cut) -- no Sell in the Gear tab. Tapping it again, or the bag's empty space, brings the overview back.

Design notes: [The Gear tab](DESIGN-NOTES.md#the-gear-tab)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Minimize dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Filter: Swords (99x32) -- 99x32 px, under the 44 px touch guide
- 15. Clear the filter (26x32) -- small for a finger: 26x32 px (aim for 44)
- 16. 2,550 coins (34x32) -- 34x32 px, under the 44 px touch guide
- 17. Test Great Sword (53x53)
- 18. Copper Great Sword (53x53)
- 19. Close the details (36x36) -- 36x36 px, under the 44 px touch guide
- 20. Equip (262x32) -- 262x32 px, under the 44 px touch guide
- 21. Sword, empty (53x53)
- 22. Bow: Pine Bow (53x53)
- 23. Staff: Pine Staff (53x53)
- 24. Chest, empty (53x53)
- 25. Legs, empty (53x53)
- 26. Cape, empty (53x53)
- 27. Shield, empty (53x53)
- 28. Amulet, empty (53x53)
- 29. Gem, empty (53x53)
- 30. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)
- 31. Open the world map (132x132)
- 32. Alerts (40x40) -- 40x40 px, under the 44 px touch guide

#### Gear tab: the card's "⋯" open -- [tablet/141-gear-more.jpg](tablet/141-gear-more.jpg) ([with numbered boxes](tablet/141-gear-more.labels.jpg))

A material in the bag picked, then the card's "⋯" (at its foot) tapped: a list over the card, never beside it, of what the piece can do besides its gold button -- Pin, Drop, Inspect where it has them, never Sell -- with a ✕ (Esc) that shuts it and keeps the pick.  A piece you can wear has no "⋯" (v2.3.4191, the owner): its gold Equip alone.

Design notes: [The Gear tab](DESIGN-NOTES.md#the-gear-tab)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Minimize dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Filter: All Items (128x32) -- 128x32 px, under the 44 px touch guide
- 15. 2,550 coins (34x32) -- 34x32 px, under the 44 px touch guide
- 16. Test Staff (53x53)
- 17. Test Bow (53x53)
- 18. Test Great Sword (53x53)
- 19. Copper Great Sword (53x53)
- 20. slime-remnants (53x53)
- 21. Pine Shield (53x53)
- 22. Iron Greaves (53x53)
- 23. Copper Greaves (53x53)
- 24. Iron Torso (53x53)
- 25. Close the details (36x36) -- covered by button[data-esc] "Close"; 36x36 px, under the 44 px touch guide
- 26. More actions (40x32) -- covered by div[data-gear-more-menu] "MORE ✕ Drop Pin"; 40x32 px, under the 44 px touch guide
- 27. Close (28x26) -- small for a finger: 28x26 px (aim for 44)
- 28. Drop (254x30) -- small for a finger: 254x30 px (aim for 44)
- 29. Pin (254x30) -- small for a finger: 254x30 px (aim for 44)
- 30. Sword, empty (53x53)
- 31. Bow: Pine Bow (53x53)
- 32. Staff: Pine Staff (53x53)
- 33. Chest, empty (53x53)
- 34. Legs, empty (53x53)
- 35. Cape, empty (53x53)
- 36. Shield, empty (53x53)
- 37. Amulet, empty (53x53)
- 38. Gem, empty (53x53)
- 39. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)
- 40. Open the world map (132x132)
- 41. Alerts (40x40) -- 40x40 px, under the 44 px touch guide

#### Gear tab: a material picked -- [tablet/142-gear-material.jpg](tablet/142-gear-material.jpg) ([with numbered boxes](tablet/142-gear-material.labels.jpg))

A stack in the bag (an ore, a fish, a log) picked: the card shows its framed picture, its name, one white star, "Qty N", and at most two lines of what it is for ("Smelt 1 into a Copper Bar at the Blacksmith"); its main action gold at the foot where it has one (Light fire, Eat, Drink), and Drop and Pin behind "⋯".

Design notes: [The Gear tab](DESIGN-NOTES.md#the-gear-tab)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Minimize dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Filter: All Items (128x32) -- 128x32 px, under the 44 px touch guide
- 15. 2,550 coins (34x32) -- 34x32 px, under the 44 px touch guide
- 16. Test Staff (53x53)
- 17. Test Bow (53x53)
- 18. Test Great Sword (53x53)
- 19. Copper Great Sword (53x53)
- 20. slime-remnants (53x53)
- 21. Pine Shield (53x53)
- 22. Iron Greaves (53x53)
- 23. Copper Greaves (53x53)
- 24. Iron Torso (53x53)
- 25. Close the details (36x36) -- 36x36 px, under the 44 px touch guide
- 26. More actions (40x32) -- 40x32 px, under the 44 px touch guide
- 27. Sword, empty (53x53)
- 28. Bow: Pine Bow (53x53)
- 29. Staff: Pine Staff (53x53)
- 30. Chest, empty (53x53)
- 31. Legs, empty (53x53)
- 32. Cape, empty (53x53)
- 33. Shield, empty (53x53)
- 34. Amulet, empty (53x53)
- 35. Gem, empty (53x53)
- 36. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)
- 37. Open the world map (132x132)
- 38. Alerts (40x40) -- 40x40 px, under the 44 px touch guide

#### Gear tab: the filter menu -- [tablet/143-gear-filter-open.jpg](tablet/143-gear-filter-open.jpg) ([with numbered boxes](tablet/143-gear-filter-open.labels.jpg))

The filter pill tapped: a menu drops down over the bag panel only (the other two panels stay put), its rows in groups (Weapons: Swords, Bows, Staffs; Armour: Chest, Legs, Capes, Shields, Amulets; Gems & shards, Ore & bars, Wood, Crops & seeds, Fish, Food & drinks, Potions, Quest items, Other), each with its count, a group you hold nothing of greyed; its ✕ (Esc) closes it.

Design notes: [The Gear tab](DESIGN-NOTES.md#the-gear-tab)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Minimize dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Filter: All Items (128x32) -- 128x32 px, under the 44 px touch guide
- 15. 2,550 coins (34x32) -- 34x32 px, under the 44 px touch guide
- 16. Test Staff (53x53) -- covered by button[data-gear-filter-row=all] "All items 18"
- 17. Test Bow (53x53) -- covered by button[data-gear-filter-row=all] "All items 18"
- 18. Test Great Sword (53x53) -- covered by button[data-gear-filter-row=all] "All items 18"
- 19. Copper Great Sword (53x53) -- covered by button[data-gear-group=armour] "Armour 5 ›"
- 20. slime-remnants (53x53) -- covered by button[data-gear-group=armour] "Armour 5 ›"
- 21. Pine Shield (53x53) -- covered by button[data-gear-group=armour] "Armour 5 ›"
- 22. Iron Greaves (53x53) -- covered by button[data-gear-group=supplies] "Supplies 5 ›"
- 23. Copper Greaves (53x53) -- covered by button[data-gear-group=supplies] "Supplies 5 ›"
- 24. Iron Torso (53x53) -- covered by button[data-gear-group=supplies] "Supplies 5 ›"
- 25. Close the filter menu (24x27) -- small for a finger: 24x27 px (aim for 44)
- 26. All items 18 (159x26) -- small for a finger: 159x26 px (aim for 44)
- 27. Weapons 4 › (159x26) -- small for a finger: 159x26 px (aim for 44)
- 28. Armour 5 › (159x26) -- small for a finger: 159x26 px (aim for 44)
- 29. Materials 4 › (159x26) -- small for a finger: 159x26 px (aim for 44)
- 30. Supplies 5 › (159x26) -- small for a finger: 159x26 px (aim for 44)
- 31. Info (127x18) -- small for a finger: 127x18 px (aim for 44)
- 32. Skills (127x18) -- small for a finger: 127x18 px (aim for 44)
- 33. Sword, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 34. Bow, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 35. Staff, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 36. Sword, empty (53x53)
- 37. Bow: Pine Bow (53x53)
- 38. Staff: Pine Staff (53x53)
- 39. Chest, empty (53x53)
- 40. Legs, empty (53x53)
- 41. Cape, empty (53x53)
- 42. Shield, empty (53x53)
- 43. Amulet, empty (53x53)
- 44. Gem, empty (53x53)
- 45. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)
- 46. Open the world map (132x132)
- 47. Alerts (40x40) -- 40x40 px, under the 44 px touch guide

#### Gear tab: a filter with nothing in it -- [tablet/144-gear-filter-empty.jpg](tablet/144-gear-filter-empty.jpg) ([with numbered boxes](tablet/144-gear-filter-empty.labels.jpg))

Potions picked from the menu with none in the bag: never a mysterious empty bag -- "No potions in your bag" and a Show all button; the pill reads "Filter: Potions" with its ×.

Design notes: [The Gear tab](DESIGN-NOTES.md#the-gear-tab)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Minimize dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Filter: Potions (99x32) -- 99x32 px, under the 44 px touch guide
- 15. Clear the filter (26x32) -- small for a finger: 26x32 px (aim for 44)
- 16. 2,550 coins (34x32) -- 34x32 px, under the 44 px touch guide
- 17. Show all (75x32) -- 75x32 px, under the 44 px touch guide
- 18. Info (127x18) -- small for a finger: 127x18 px (aim for 44)
- 19. Skills (127x18) -- small for a finger: 127x18 px (aim for 44)
- 20. Sword, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 21. Bow, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 22. Staff, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 23. Sword, empty (53x53)
- 24. Bow: Pine Bow (53x53)
- 25. Staff: Pine Staff (53x53)
- 26. Chest, empty (53x53)
- 27. Legs, empty (53x53)
- 28. Cape, empty (53x53)
- 29. Shield, empty (53x53)
- 30. Amulet, empty (53x53)
- 31. Gem, empty (53x53)
- 32. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)
- 33. Open the world map (132x132)
- 34. Alerts (40x40) -- 40x40 px, under the 44 px touch guide

#### A fish weighed (the weigh-in card) -- [tablet/145-fish-weigh.jpg](tablet/145-fish-weigh.jpg) ([with numbered boxes](tablet/145-fish-weigh.labels.jpg))

Inspect on a fish in the bag: the server weighs one catch of it, and this card says the weight, your best of that kind, a place on its board and how many more you have to weigh, with Records for the boards.

Design notes: [Rare fish: the weigh-in card and Biggest fish](DESIGN-NOTES.md#rare-fish-the-weigh-in-card-and-biggest-fish)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Close (44x40) -- 44x40 px, under the 44 px touch guide
- 8. Records (64x44)
- 9. Minimize dashboard (56x44)
- 10. Bro (122x44)
- 11. Points (120x44)
- 12. Quests (120x44)
- 13. Leaderboards (120x44)
- 14. Codex (120x44)
- 15. More (120x44)
- 16. Filter: All Items (128x32) -- 128x32 px, under the 44 px touch guide
- 17. 2,550 coins (34x32) -- 34x32 px, under the 44 px touch guide
- 18. fish_trout_albino (53x53)
- 19. Test Staff (53x53)
- 20. Test Bow (53x53)
- 21. Test Great Sword (53x53)
- 22. Copper Great Sword (53x53)
- 23. slime-remnants (53x53)
- 24. Pine Shield (53x53)
- 25. Iron Greaves (53x53)
- 26. Copper Greaves (53x53)
- 27. Info (127x18) -- small for a finger: 127x18 px (aim for 44)
- 28. Skills (127x18) -- small for a finger: 127x18 px (aim for 44)
- 29. Sword, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 30. Bow, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 31. Staff, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 32. Sword, empty (53x53)
- 33. Bow: Pine Bow (53x53)
- 34. Staff: Pine Staff (53x53)
- 35. Chest, empty (53x53)
- 36. Legs, empty (53x53)
- 37. Cape, empty (53x53)
- 38. Shield, empty (53x53)
- 39. Amulet, empty (53x53)
- 40. Gem, empty (53x53)
- 41. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)
- 42. Open the world map (132x132)
- 43. Alerts (40x40) -- 40x40 px, under the 44 px touch guide

#### Leaderboards: Biggest fish -- [tablet/146-fish-board.jpg](tablet/146-fish-board.jpg) ([with numbered boxes](tablet/146-fish-board.labels.jpg))

Leaderboards, Records, Biggest fish: the ten heaviest of each kind of fish weighed, one row a player, the face, the name and level, and the kilos (an albino or a large one says so).

Design notes: [Rare fish: the weigh-in card and Biggest fish](DESIGN-NOTES.md#rare-fish-the-weigh-in-card-and-biggest-fish)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Show the next fish (142x20) -- small for a finger: 142x20 px (aim for 44)
- 8. All Ranks (97x35) -- 97x35 px, under the 44 px touch guide
- 9. Close (56x44)
- 10. Bro (120x44)
- 11. Points (120x44)
- 12. Quests (120x44)
- 13. Leaderboards (122x44)
- 14. Codex (120x44)
- 15. More (120x44)
- 16. Open the world map (132x132)
- 17. Alerts (40x40) -- 40x40 px, under the 44 px touch guide

#### A mystery piece in the bag -- [tablet/147-bag-unrevealed.jpg](tablet/147-bag-unrevealed.jpg) ([with numbered boxes](tablet/147-bag-unrevealed.labels.jpg))

A rare-or-better drop waiting in the bag as a "?": its silhouette on the rare-blue edge, and its card with Reveal and Equip.

Design notes: [A mystery piece in the bag](DESIGN-NOTES.md#a-mystery-piece-in-the-bag)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Minimize dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Filter: All Items (128x32) -- 128x32 px, under the 44 px touch guide
- 15. 2,550 coins (34x32) -- 34x32 px, under the 44 px touch guide
- 16. Iron Torso (53x53)
- 17. fish_trout_albino (53x53)
- 18. Test Staff (53x53)
- 19. Test Bow (53x53)
- 20. Test Great Sword (53x53)
- 21. Copper Great Sword (53x53)
- 22. slime-remnants (53x53)
- 23. Pine Shield (53x53)
- 24. Iron Greaves (53x53)
- 25. Close the details (36x36) -- 36x36 px, under the 44 px touch guide
- 26. Reveal (218x32) -- 218x32 px, under the 44 px touch guide
- 27. More actions (40x32) -- 40x32 px, under the 44 px touch guide
- 28. Sword, empty (53x53)
- 29. Bow: Pine Bow (53x53)
- 30. Staff: Pine Staff (53x53)
- 31. Chest, empty (53x53)
- 32. Legs, empty (53x53)
- 33. Cape, empty (53x53)
- 34. Shield, empty (53x53)
- 35. Amulet, empty (53x53)
- 36. Gem, empty (53x53)
- 37. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)
- 38. Open the world map (132x132)
- 39. Alerts (40x40) -- 40x40 px, under the 44 px touch guide

### Buildings (BroTown)

#### At a building's door -- [tablet/148-near-door.jpg](tablet/148-near-door.jpg) ([with numbered boxes](tablet/148-near-door.labels.jpg))

Standing at the foot of a building's steps: the Enter button over the name on its sign (a phone) -- E does the same on a computer.

Design notes: [Building doors and the Enter button](DESIGN-NOTES.md#building-doors-and-the-enter-button)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. E ENTER BANK (109x39) -- 109x39 px, under the 44 px touch guide
- 3. Ride the skateboard (44x44)
- 4. Jump (65x65)
- 5. Switch to Fists (44x44)
- 6. Weapon in hand: Pine Bow (44x44)
- 7. Switch to Pine Staff (44x44)
- 8. Expand dashboard (56x44)
- 9. Bro (122x44)
- 10. Points (120x44)
- 11. Quests (120x44)
- 12. Leaderboards (120x44)
- 13. Codex (120x44)
- 14. More (120x44)
- 15. Open the world map (132x132)
- 16. Alerts (40x40) -- 40x40 px, under the 44 px touch guide

#### Digging a plot in town -- [tablet/149-town-plot.jpg](tablet/149-town-plot.jpg) ([with numbered boxes](tablet/149-town-plot.labels.jpg))

Standing on open grass in BroTown with a shovel in the bag: a faint square on the ground just in front of you where a plot can go, and the Dig button (E on a computer). On a plot of yours the same button takes its next step (Plant, Water, Fertilize, Harvest), with Fill in beside it on one not planted.

Design notes: [Digging and working a plot in town (v2.3.7005, card FRM PR 5)](DESIGN-NOTES.md#digging-and-working-a-plot-in-town-v237005-card-frm-pr-5)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Dig (73x38) -- 73x38 px, under the 44 px touch guide
- 3. Ride the skateboard (44x44)
- 4. Jump (65x65)
- 5. Switch to Fists (44x44)
- 6. Weapon in hand: Pine Bow (44x44)
- 7. Expand dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Open the world map (132x132)
- 15. Alerts (40x40) -- 40x40 px, under the 44 px touch guide

#### Digging in town with no shovel -- [tablet/150-town-plot-noshovel.jpg](tablet/150-town-plot-noshovel.jpg) ([with numbered boxes](tablet/150-town-plot-noshovel.labels.jpg))

On open grass in BroTown with no shovel in the bag: no square on the ground, and the farm's button says "Dig: needs a shovel"; a press says where to get one (Farmer Bro gives one, the Feed & Seed sells one).

Design notes: [Digging and working a plot in town (v2.3.7005, card FRM PR 5)](DESIGN-NOTES.md#digging-and-working-a-plot-in-town-v237005-card-frm-pr-5)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Dig: needs a shovel (157x38) -- 157x38 px, under the 44 px touch guide
- 3. Ride the skateboard (44x44)
- 4. Jump (65x65)
- 5. Switch to Fists (44x44)
- 6. Expand dashboard (56x44)
- 7. Bro (122x44)
- 8. Points (120x44)
- 9. Quests (120x44)
- 10. Leaderboards (120x44)
- 11. Codex (120x44)
- 12. More (120x44)
- 13. Open the world map (132x132)
- 14. Alerts (40x40) -- 40x40 px, under the 44 px touch guide

#### A plot of yours in town, just dug -- [tablet/151-town-plot-mine.jpg](tablet/151-town-plot-mine.jpg) ([with numbered boxes](tablet/151-town-plot-mine.labels.jpg))

A plot you have just dug in BroTown: dug soil with "Your plot (1 of 6)" and "Needs Planting" over it, and the farm's button on its next step, Plant (the seed picker with more than one kind of seed), with Fill in beside it to give the plot back to grass.

Design notes: [Digging and working a plot in town (v2.3.7005, card FRM PR 5)](DESIGN-NOTES.md#digging-and-working-a-plot-in-town-v237005-card-frm-pr-5)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Plant Carrot (120x38) -- 120x38 px, under the 44 px touch guide
- 3. Fill in (85x38) -- 85x38 px, under the 44 px touch guide
- 4. Ride the skateboard (44x44)
- 5. Jump (65x65)
- 6. Expand dashboard (56x44)
- 7. Bro (122x44)
- 8. Points (120x44)
- 9. Quests (120x44)
- 10. Leaderboards (120x44)
- 11. Codex (120x44)
- 12. More (120x44)
- 13. Open the world map (132x132)
- 14. Alerts: 2 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Blacksmith (forge) -- [tablet/152-building-forge.jpg](tablet/152-building-forge.jpg) ([with numbered boxes](tablet/152-building-forge.labels.jpg))

The Blacksmith: smithing weapons and armour, hardening, smelting and salvage, its room behind the menu.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The Blacksmith (forge)](DESIGN-NOTES.md#the-blacksmith-forge)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. Smelt (63x48)
- 3. Forge (63x48)
- 4. Armor (63x48)
- 5. Upgrade (63x48)
- 6. Salvage (63x48)
- 7. Smelt (84x44)
- 8. All (9) (84x44)
- 9. Expand dashboard (56x44)
- 10. Bro (122x44)
- 11. Points (120x44)
- 12. Quests (120x44)
- 13. Leaderboards (120x44)
- 14. Codex (120x44)
- 15. More (120x44)
- 16. Alerts: 2 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Woodworker -- [tablet/153-building-woodwork.jpg](tablet/153-building-woodwork.jpg) ([with numbered boxes](tablet/153-building-woodwork.labels.jpg))

The Woodworker: bows, staffs, traps and hardened wood.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The Woodworker](DESIGN-NOTES.md#the-woodworker)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. Bow (63x48)
- 3. Staff (63x48)
- 4. Hardened (63x48)
- 5. Upgrade (63x48)
- 6. Traps (63x48)
- 7. Expand dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Alerts: 2 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Gem Works: cut gems -- [tablet/154-building-gemcut.jpg](tablet/154-building-gemcut.jpg) ([with numbered boxes](tablet/154-building-gemcut.labels.jpg))

The Gem Works on its Cut gems tab: shards to gems -- a row a land to crack its shards for raw gems, three raw gems combined into an elemental gem, the Rare Gem cut into any.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The Gem Works (cut gems, set gems)](DESIGN-NOTES.md#the-gem-works-cut-gems-set-gems)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. Cut gems Shards to gems (162x49)
- 3. Set gems Gems into gear (162x49)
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
- 16. Crack (58x44)
- 17. All 12 (58x44)
- 18. Crack (58x44)
- 19. All 12 (58x44)
- 20. Combine (73x44)
- 21. Combine (73x44)
- 22. Expand dashboard (56x44)
- 23. Bro (122x44)
- 24. Points (120x44)
- 25. Quests (120x44)
- 26. Leaderboards (120x44)
- 27. Codex (120x44)
- 28. More (120x44)
- 29. Alerts: 2 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Gem Works: set gems -- [tablet/155-building-enchant.jpg](tablet/155-building-enchant.jpg) ([with numbered boxes](tablet/155-building-enchant.labels.jpg))

The Gem Works on its Set gems tab (the enchanter).

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The Gem Works (cut gems, set gems)](DESIGN-NOTES.md#the-gem-works-cut-gems-set-gems)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. Cut gems Shards to gems (162x49)
- 3. Set gems Gems into gear (162x49)
- 4. Expand dashboard (56x44)
- 5. Bro (122x44)
- 6. Points (120x44)
- 7. Quests (120x44)
- 8. Leaderboards (120x44)
- 9. Codex (120x44)
- 10. More (120x44)
- 11. Alerts: 2 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Cookhouse -- [tablet/156-building-cook.jpg](tablet/156-building-cook.jpg) ([with numbered boxes](tablet/156-building-cook.labels.jpg))

The Cookhouse: recipes to cook from what you carry.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The Cookhouse](DESIGN-NOTES.md#the-cookhouse)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. Expand dashboard (56x44)
- 3. Bro (122x44)
- 4. Points (120x44)
- 5. Quests (120x44)
- 6. Leaderboards (120x44)
- 7. Codex (120x44)
- 8. More (120x44)
- 9. Alerts: 2 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Gambling Den -- [tablet/157-building-gamble.jpg](tablet/157-building-gamble.jpg) ([with numbered boxes](tablet/157-building-gamble.labels.jpg))

The Gambling Den: the free daily spin and the games.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The Gambling Den and daily rewards](DESIGN-NOTES.md#the-gambling-den-and-daily-rewards)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. 10g (45x44)
- 3. 50g (45x44)
- 4. 100g (51x44)
- 5. 500g (51x44)
- 6. 1000g (58x44)
- 7. Deposit 50G (78x44)
- 8. Deposit 100G (78x44)
- 9. Deposit 500G (78x44)
- 10. Deposit 1000G (78x44)
- 11. Expand dashboard (56x44)
- 12. Bro (122x44)
- 13. Points (120x44)
- 14. Quests (120x44)
- 15. Leaderboards (120x44)
- 16. Codex (120x44)
- 17. More (120x44)
- 18. Alerts: 2 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Daily rewards -- [tablet/158-daily-rewards.jpg](tablet/158-daily-rewards.jpg) ([with numbered boxes](tablet/158-daily-rewards.labels.jpg))

The Daily Rewards window (from the Gambling Den, or the "Daily rewards" card on the Quests page): the login streak and the free daily spin.

Design notes: [The Gambling Den and daily rewards](DESIGN-NOTES.md#the-gambling-den-and-daily-rewards)

Controls (numbers as in the .labels picture):

- 1. Close (44x36) -- 44x36 px, under the 44 px touch guide

#### Free daily spin (login wheel) -- [tablet/159-login-spin.jpg](tablet/159-login-spin.jpg) ([with numbered boxes](tablet/159-login-spin.labels.jpg))

The login wheel: the green FREE DAILY SPIN plate, the wheel with its gold amounts (100 about half of it, a thin 10K), the fixed pointer at the top and one big SPIN button.  It opens by itself once the loading screen and a new character's first steps are over, once a day per account; this picture opens it by hand.

Design notes: [The login wheel (free daily spin)](DESIGN-NOTES.md#the-login-wheel-free-daily-spin)

Controls (numbers as in the .labels picture):

- 1. Close (44x44)
- 2. SPIN (300x56)

#### Feed & Seed -- [tablet/160-building-farm.jpg](tablet/160-building-farm.jpg) ([with numbered boxes](tablet/160-building-farm.labels.jpg))

The Feed & Seed: visit your farm, buy seeds, the order board.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The Feed & Seed and the Land Office](DESIGN-NOTES.md#the-feed--seed-and-the-land-office)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. VISIT YOUR FARM (334x60)
- 3. 🌱 Buy (163x44)
- 4. 📜 Deliver (163x44)
- 5. +1 2 (68x44)
- 6. +5 10 (68x44)
- 7. +1 3 (68x44)
- 8. +5 15 (68x44)
- 9. +1 5 (68x44)
- 10. +5 25 (68x44)
- 11. +1 4 (68x44)
- 12. +5 20 (68x44)
- 13. +1 4 (68x44)
- 14. +5 20 (68x44)
- 15. Expand dashboard (56x44)
- 16. Bro (122x44)
- 17. Points (120x44)
- 18. Quests (120x44)
- 19. Leaderboards (120x44)
- 20. Codex (120x44)
- 21. More (120x44)
- 22. Alerts: 2 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Land Office -- [tablet/161-building-farmhome.jpg](tablet/161-building-farmhome.jpg) ([with numbered boxes](tablet/161-building-farmhome.labels.jpg))

The Land Office: the trip to your own farm.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The Feed & Seed and the Land Office](DESIGN-NOTES.md#the-feed--seed-and-the-land-office)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. 🚶 TRAVEL TO FARM (330x48)
- 3. Cancel (330x40) -- 330x40 px, under the 44 px touch guide
- 4. Expand dashboard (56x44)
- 5. Bro (122x44)
- 6. Points (120x44)
- 7. Quests (120x44)
- 8. Leaderboards (120x44)
- 9. Codex (120x44)
- 10. More (120x44)
- 11. Alerts: 2 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Bank -- [tablet/162-building-bank.jpg](tablet/162-building-bank.jpg) ([with numbered boxes](tablet/162-building-bank.labels.jpg))

The Bank's vault: your gold and the vault's, put in and taken out by 10, 100, All or a typed amount; the vault (48 kinds) and your bag, a tap moving an item, a stack asking how many.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The Bank, the market and the Auction House](DESIGN-NOTES.md#the-bank-the-market-and-the-auction-house)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. 10 (36x34) -- 36x34 px, under the 44 px touch guide
- 3. 100 (43x34) -- 43x34 px, under the 44 px touch guide
- 4. All (37x34) -- 37x34 px, under the 44 px touch guide
- 5. Put in amount (134x34) -- 134x34 px, under the 44 px touch guide
- 6. Take out amount (134x34) -- 134x34 px, under the 44 px touch guide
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
- 31. Raw Storm Gem x4 (48x48)
- 32. Raw Stone Gem x4 (48x48)
- 33. Raw Wind Gem x4 (48x48)
- 34. Raw Dark Gem x4 (48x48)
- 35. Raw Light Gem x4 (48x48)
- 36. Raw Flora Gem x4 (48x48)
- 37. Oak x12 (48x48)
- 38. Expand dashboard (56x44)
- 39. Bro (122x44)
- 40. Points (120x44)
- 41. Quests (120x44)
- 42. Leaderboards (120x44)
- 43. Codex (120x44)
- 44. More (120x44)
- 45. Alerts: 4 new (40x40) -- 40x40 px, under the 44 px touch guide

#### General Store (market) -- [tablet/163-building-exchange.jpg](tablet/163-building-exchange.jpg) ([with numbered boxes](tablet/163-building-exchange.labels.jpg))

The General Store's Marketplace: an order book where players post buy and sell orders for kinds of gear, with a way to the Auction House at its top.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The Bank, the market and the Auction House](DESIGN-NOTES.md#the-bank-the-market-and-the-auction-house)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. AUCTION HOUSE Buy now or bid › (330x44)
- 3. Buy (107x44)
- 4. Sell (107x44)
- 5. My Orders (107x44)
- 6. Weapons (80x44)
- 7. Armor (80x44)
- 8. Shields (80x44)
- 9. Amulets (80x44)
- 10. Great Sword (107x44)
- 11. Bow (107x44)
- 12. Staff (107x44)
- 13. FILTERS: Iron · Any element › (330x44)
- 14. field: 100 (84x44)
- 15. Place Buy Order (100G) (330x44)
- 16. ↻ (44x44)
- 17. Expand dashboard (56x44)
- 18. Bro (122x44)
- 19. Points (120x44)
- 20. Quests (120x44)
- 21. Leaderboards (120x44)
- 22. Codex (120x44)
- 23. More (120x44)
- 24. Alerts: 4 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Auction House -- [tablet/164-building-auctionhouse.jpg](tablet/164-building-auctionhouse.jpg) ([with numbered boxes](tablet/164-building-auctionhouse.labels.jpg))

The Auction House: its clerk behind the counter and its one button, Market, which opens the players' listings and bids.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The Bank, the market and the Auction House](DESIGN-NOTES.md#the-bank-the-market-and-the-auction-house)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. MARKET Buy, sell, and bid with players (330x72)
- 3. Expand dashboard (56x44)
- 4. Bro (122x44)
- 5. Points (120x44)
- 6. Quests (120x44)
- 7. Leaderboards (120x44)
- 8. Codex (120x44)
- 9. More (120x44)
- 10. Alerts: 4 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Saloon -- [tablet/165-building-party.jpg](tablet/165-building-party.jpg) ([with numbered boxes](tablet/165-building-party.labels.jpg))

The Saloon: your party and finding one.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The halls: Saloon, Post Office, Sheriff, Guild Hall, Town Hall, Hotel, arena](DESIGN-NOTES.md#the-halls-saloon-post-office-sheriff-guild-hall-town-hall-hotel-arena)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. Alliance board › (330x40) -- 330x40 px, under the 44 px touch guide
- 3. Invite a player Pick a player, then tap Invite to Party on t (330x77)
- 4. Expand dashboard (56x44)
- 5. Bro (122x44)
- 6. Points (120x44)
- 7. Quests (120x44)
- 8. Leaderboards (120x44)
- 9. Codex (120x44)
- 10. More (120x44)
- 11. Alerts: 4 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Post Office -- [tablet/166-building-post.jpg](tablet/166-building-post.jpg) ([with numbered boxes](tablet/166-building-post.labels.jpg))

The Post Office: your mail and friends' messages.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The halls: Saloon, Post Office, Sheriff, Guild Hall, Town Hall, Hotel, arena](DESIGN-NOTES.md#the-halls-saloon-post-office-sheriff-guild-hall-town-hall-hotel-arena)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. Messages from friends Write to a friend. They read it when t (330x77)
- 3. Expand dashboard (56x44)
- 4. Bro (122x44)
- 5. Points (120x44)
- 6. Quests (120x44)
- 7. Leaderboards (120x44)
- 8. Codex (120x44)
- 9. More (120x44)
- 10. Alerts: 4 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Sheriff's Office -- [tablet/167-building-sheriff.jpg](tablet/167-building-sheriff.jpg) ([with numbered boxes](tablet/167-building-sheriff.labels.jpg))

The Sheriff's Office: the player list (duels start from a player's card) and the arena sign-up.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The halls: Saloon, Post Office, Sheriff, Guild Hall, Town Hall, Hotel, arena](DESIGN-NOTES.md#the-halls-saloon-post-office-sheriff-guild-hall-town-hall-hotel-arena)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. Duel a player Pick a player, then tap Duel on their card › (330x61)
- 3. The arena Sign up for the gladiator arena › (330x61)
- 4. Expand dashboard (56x44)
- 5. Bro (122x44)
- 6. Points (120x44)
- 7. Quests (120x44)
- 8. Leaderboards (120x44)
- 9. Codex (120x44)
- 10. More (120x44)
- 11. Alerts: 4 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Guild Hall -- [tablet/168-building-guildhall.jpg](tablet/168-building-guildhall.jpg) ([with numbered boxes](tablet/168-building-guildhall.labels.jpg))

The Guild Hall: a row saying clans are parties now (made in the Saloon), and the skill guilds.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The halls: Saloon, Post Office, Sheriff, Guild Hall, Town Hall, Hotel, arena](DESIGN-NOTES.md#the-halls-saloon-post-office-sheriff-guild-hall-town-hall-hotel-arena)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. Party Make a party in the Tavern; at 20 active members it is (330x77)
- 3. Skill guilds Your rank in each life skill’s guild, and its q (330x61)
- 4. Expand dashboard (56x44)
- 5. Bro (122x44)
- 6. Points (120x44)
- 7. Quests (120x44)
- 8. Leaderboards (120x44)
- 9. Codex (120x44)
- 10. More (120x44)
- 11. Alerts: 4 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Town Board -- [tablet/169-building-townhall.jpg](tablet/169-building-townhall.jpg) ([with numbered boxes](tablet/169-building-townhall.labels.jpg))

The town board (v2.3.3766; on the square's noticeboard since v2.3.3899, the Town Hall's door opens nothing): the board of everything to do in the world, under eight headings (v2.3.3801: the owner's review's), a line under every tile, the leaderboard, the world map, the Codex and Journey at its foot.

Design notes: [The Town Hall's board and the map pins](DESIGN-NOTES.md#the-town-halls-board-and-the-map-pins), [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. Quests (62x32) -- 62x32 px, under the 44 px touch guide
- 3. Explore the Lands (120x32) -- 120x32 px, under the 44 px touch guide
- 4. Dungeons (79x32) -- 79x32 px, under the 44 px touch guide
- 5. Fight (53x32) -- 53x32 px, under the 44 px touch guide
- 6. Craft & Grow (93x32) -- 93x32 px, under the 44 px touch guide
- 7. Trade & Bank (96x32) -- 96x32 px, under the 44 px touch guide
- 8. Gambling (77x32) -- 77x32 px, under the 44 px touch guide
- 9. Town Life (77x32) -- 77x32 px, under the 44 px touch guide
- 10. Mayor’s Story Main story quests (147x110)
- 11. Town Quests Help the townsfolk (147x110)
- 12. Guild Hall 10 skill guilds (147x110)
- 13. Earth Forest West · Flora (147x110)
- 14. Flame Fields North · Fire (147x110)
- 15. Frost Ridge NW · Frost (147x110)
- 16. Wind Dunes NE · Wind (147x110)
- 17. Stone Hollows East · Stone (147x110)
- 18. Electric Foundry SE · Storm (147x110)
- 19. Water Caves South · Water (147x110)
- 20. Poison Forest SW · Venom (147x110)
- 21. Goo Grotto Lv 10+ · party of 2–3 (147x110)
- 22. Great Cave Lv 26+ (147x110)
- 23. Foundry Dome Lv 26+ (147x110)
- 24. Buried City Lv 41+ (147x110)
- 25. The Arena Entry: 100 gold (147x110)
- 26. No man’s land PvP · Loot at risk (147x110)
- 27. Duels Friendly · No loss (147x110)
- 28. Expand dashboard (56x44)
- 29. Bro (122x44)
- 30. Points (120x44)
- 31. Quests (120x44)
- 32. Leaderboards (120x44)
- 33. Codex (120x44)
- 34. More (120x44)
- 35. Alerts: 4 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Town Board: a page -- [tablet/170-building-townhall-page.jpg](tablet/170-building-townhall-page.jpg) ([with numbered boxes](tablet/170-building-townhall-page.labels.jpg))

A page of the town board (v2.3.3766): what the arena is, where it is, and the Red pin and Blue pin buttons.

Design notes: [The Town Hall's board and the map pins](DESIGN-NOTES.md#the-town-halls-board-and-the-map-pins), [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. ‹ All things to do (114x36) -- 114x36 px, under the 44 px touch guide
- 3. Red pin (379x48)
- 4. Blue pin (379x48)
- 5. Expand dashboard (56x44)
- 6. Bro (122x44)
- 7. Points (120x44)
- 8. Quests (120x44)
- 9. Leaderboards (120x44)
- 10. Codex (120x44)
- 11. More (120x44)
- 12. Alerts: 4 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Town Board: a page with one action -- [tablet/171-building-townhall-action.jpg](tablet/171-building-townhall-action.jpg) ([with numbered boxes](tablet/171-building-townhall-action.labels.jpg))

A page of the town board with no one place (v2.3.3801): Town Quests -- what they are, look for the gold "!", and one button, Open Quests, in place of the pins.

Design notes: [The Town Hall's board and the map pins](DESIGN-NOTES.md#the-town-halls-board-and-the-map-pins), [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. ‹ All things to do (114x36) -- 114x36 px, under the 44 px touch guide
- 3. Open Quests (766x48)
- 4. Expand dashboard (56x44)
- 5. Bro (122x44)
- 6. Points (120x44)
- 7. Quests (120x44)
- 8. Leaderboards (120x44)
- 9. Codex (120x44)
- 10. More (120x44)
- 11. Alerts: 4 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Hotel -- [tablet/172-building-hotel.jpg](tablet/172-building-hotel.jpg) ([with numbered boxes](tablet/172-building-hotel.labels.jpg))

The Hotel (v2.3.3539): a free rest -- full health, stamina and mana, and Well Rested, +10% combat XP for 30 minutes -- paid by the server.

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The halls: Saloon, Post Office, Sheriff, Guild Hall, Town Hall, Hotel, arena](DESIGN-NOTES.md#the-halls-saloon-post-office-sheriff-guild-hall-town-hall-hotel-arena)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. Rest Full health, stamina and mana, then Well Rested › (330x61)
- 3. Expand dashboard (56x44)
- 4. Bro (122x44)
- 5. Points (120x44)
- 6. Quests (120x44)
- 7. Leaderboards (120x44)
- 8. Codex (120x44)
- 9. More (120x44)
- 10. Alerts: 4 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Gladiator Arena -- [tablet/173-building-arena.jpg](tablet/173-building-arena.jpg) ([with numbered boxes](tablet/173-building-arena.labels.jpg))

The arena window (from the Sheriff's Office).

Design notes: [Building windows: the room behind the menu](DESIGN-NOTES.md#building-windows-the-room-behind-the-menu), [The halls: Saloon, Post Office, Sheriff, Guild Hall, Town Hall, Hotel, arena](DESIGN-NOTES.md#the-halls-saloon-post-office-sheriff-guild-hall-town-hall-hotel-arena)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. Enter Arena · 100G (330x44)
- 3. Expand dashboard (56x44)
- 4. Bro (122x44)
- 5. Points (120x44)
- 6. Quests (120x44)
- 7. Leaderboards (120x44)
- 8. Codex (120x44)
- 9. More (120x44)
- 10. Alerts: 4 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Diego's shop -- [tablet/174-shop-diego.jpg](tablet/174-shop-diego.jpg) ([with numbered boxes](tablet/174-shop-diego.labels.jpg))

Diego, the shopkeeper standing outside the General Store: his shop window, buying and selling.

Design notes: [Diego's shop](DESIGN-NOTES.md#diegos-shop)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Dig (73x38) -- covered by div[data-shop-deal] "Tap his shelf to buy · tap you"; 73x38 px, under the 44 px touch guide
- 3. Ride the skateboard (44x44) -- covered by div[data-shop-shelf] "100g 100g 100g"
- 4. Jump (65x65) -- covered by div[data-shop-deal] "Tap his shelf to buy · tap you"
- 5. Switch to Fists (44x44) -- covered by div "Tap his shelf to buy · tap you"
- 6. Weapon in hand: Pine Bow (44x44) -- covered by div "Tap his shelf to buy · tap you"
- 7. Switch to Pine Staff (44x44) -- covered by div "Tap his shelf to buy · tap you"
- 8. Minimize dashboard (56x44)
- 9. Bro (122x44)
- 10. Points (120x44)
- 11. Quests (120x44)
- 12. Leaderboards (120x44)
- 13. Codex (120x44)
- 14. More (120x44)
- 15. Filter: All Items (128x32) -- 128x32 px, under the 44 px touch guide
- 16. 2,550 coins (34x32) -- 34x32 px, under the 44 px touch guide
- 17. wood_oak (53x53)
- 18. fish_minnow (53x53)
- 19. gem_raw_flora (53x53)
- 20. gem_raw_light (53x53)
- 21. gem_raw_dark (53x53)
- 22. gem_raw_wind (53x53)
- 23. gem_raw_stone (53x53)
- 24. gem_raw_storm (53x53)
- 25. gem_raw_venom (53x53)
- 26. Info (127x18) -- small for a finger: 127x18 px (aim for 44)
- 27. Skills (127x18) -- small for a finger: 127x18 px (aim for 44)
- 28. Sword, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 29. Bow, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 30. Staff, level 1: its stats and points (85x37) -- 85x37 px, under the 44 px touch guide
- 31. Sword, empty (53x53)
- 32. Bow: Pine Bow (53x53)
- 33. Staff: Pine Staff (53x53)
- 34. Chest, empty (53x53)
- 35. Legs, empty (53x53)
- 36. Cape, empty (53x53)
- 37. Shield, empty (53x53)
- 38. Amulet, empty (53x53)
- 39. Gem, empty (53x53)
- 40. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)
- 41. Close (40x40)
- 42. Fishing Pole (68x68)
- 43. Mining Pickaxe (68x68)
- 44. Woodcutting Axe (68x68)

#### Ace's coin flip -- [tablet/175-ace-flip.jpg](tablet/175-ace-flip.jpg) ([with numbered boxes](tablet/175-ace-flip.labels.jpg))

Ace, outside the Gambling Den: his coin flip game.

Design notes: [Ace's coin flip](DESIGN-NOTES.md#aces-coin-flip)

Controls (numbers as in the .labels picture):

- 1. Close (40x40)
- 2. GOLD (136x39) -- 136x39 px, under the 44 px touch guide
- 3. ITEMS (136x39) -- 136x39 px, under the 44 px touch guide
- 4. RECORDS (136x39) -- 136x39 px, under the 44 px touch guide
- 5. 10 (91x40) -- 91x40 px, under the 44 px touch guide
- 6. 212 (91x40) -- 91x40 px, under the 44 px touch guide
- 7. 425 (91x40) -- 91x40 px, under the 44 px touch guide
- 8. Max 850 (91x40) -- 91x40 px, under the 44 px touch guide

### Maps and chat

#### World map -- [tablet/176-world-map.jpg](tablet/176-world-map.jpg) ([with numbered boxes](tablet/176-world-map.labels.jpg))

The world map (a tap on the minimap; on a phone a FRAME in the middle of the play area, the game dimmed round it, v2.3.7101): the Wheel, its eight lands, where you are, the quest's road, zoom buttons and the compass, and the key bottom left -- its marks little pictures of what they mark (a house, a tent, two peaks, an arch, a flag; zoomed in a horned head for a monster, a fish, a tree, a rock with metal, a person), drawn the same on the map.

Design notes: [The minimap and the world map](DESIGN-NOTES.md#the-minimap-and-the-world-map)

Controls (numbers as in the .labels picture):

- 1. Expand dashboard (56x44)
- 2. Bro (122x44)
- 3. Points (120x44)
- 4. Quests (120x44)
- 5. Leaderboards (120x44)
- 6. Codex (120x44)
- 7. More (120x44)
- 8. Close the map (46x46)
- 9. Zoom in (46x46)
- 10. Zoom out (46x46)
- 11. Back to you (46x46)
- 12. Key (46x36) -- 46x36 px, under the 44 px touch guide

#### World map, your pins -- [tablet/177-world-map-pin.jpg](tablet/177-world-map-pin.jpg) ([with numbered boxes](tablet/177-world-map-pin.labels.jpg))

The world map with both your pins up (a tap on open ground drops one, blue then red; a tap on one lifts it): the blue and the red pin on the map, a dashed line from you to each in its colour, "Remove blue" and "Remove red" at the top, "your pins" in the key; the minimap shows them too, with a solid line to each (v2.3.3879, v2.3.4045).

Design notes: [The minimap and the world map](DESIGN-NOTES.md#the-minimap-and-the-world-map)

Controls (numbers as in the .labels picture):

- 1. Expand dashboard (56x44)
- 2. Bro (122x44)
- 3. Points (120x44)
- 4. Quests (120x44)
- 5. Leaderboards (120x44)
- 6. Codex (120x44)
- 7. More (120x44)
- 8. Close the map (46x46)
- 9. Zoom in (46x46)
- 10. Zoom out (46x46)
- 11. Back to you (46x46)
- 12. Remove blue (134x44)
- 13. Remove red (127x44)
- 14. Key (46x36) -- 46x36 px, under the 44 px touch guide

#### World map, replace which pin? -- [tablet/178-map-pin-replace.jpg](tablet/178-map-pin-replace.jpg) ([with numbered boxes](tablet/178-map-pin-replace.labels.jpg))

Both pins are up and you tap open ground on the world map: a small card under the top chips asks "Replace which pin?" with Blue, Red and Cancel (and a ✕), and a white ghost pin stands where you tapped (v2.3.4045).

Design notes: [The map pins' cards](DESIGN-NOTES.md#the-map-pins-cards)

Controls (numbers as in the .labels picture):

- 1. Expand dashboard (56x44)
- 2. Bro (122x44)
- 3. Points (120x44)
- 4. Quests (120x44)
- 5. Leaderboards (120x44)
- 6. Codex (120x44)
- 7. More (120x44)
- 8. Close the map (46x46)
- 9. Zoom in (46x46)
- 10. Zoom out (46x46)
- 11. Back to you (46x46)
- 12. Remove blue (134x44)
- 13. Remove red (127x44)
- 14. Cancel (44x44)
- 15. Blue (77x44)
- 16. Red (77x44)
- 17. Cancel (77x44)
- 18. Key (46x36) -- 46x36 px, under the 44 px touch guide

#### You reached a pin -- [tablet/179-map-pin-arrive.jpg](tablet/179-map-pin-arrive.jpg) ([with numbered boxes](tablet/179-map-pin-arrive.labels.jpg))

Walking up to one of your pins (within about 160 game px), out of a fight and with no other card up: a small card beside or under the minimap, "You reached the blue pin. Remove it?" with Remove and Keep (and a ✕, which keeps it). Keep leaves the pin up and it never asks again (v2.3.4045).

Design notes: [The map pins' cards](DESIGN-NOTES.md#the-map-pins-cards)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144) -- partly covered by div[data-pin-ask-title] "You reached the blue pin. Remo"
- 2. Dig (73x38) -- 73x38 px, under the 44 px touch guide
- 3. Ride the skateboard (44x44)
- 4. Jump (65x65)
- 5. Switch to Fists (44x44)
- 6. Weapon in hand: Pine Bow (44x44)
- 7. Expand dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Open the world map (132x132)
- 15. Alerts: 4 new (40x40) -- 40x40 px, under the 44 px touch guide
- 16. Keep the pin (44x44)
- 17. Remove (119x44)
- 18. Keep (119x44)

#### Remove a pin (from the minimap) -- [tablet/180-map-pin-remove.jpg](tablet/180-map-pin-remove.jpg) ([with numbered boxes](tablet/180-map-pin-remove.labels.jpg))

A tap on one of your pins on the minimap: instead of opening the world map, a small card beside or under the minimap asks "Remove the red pin?" with Remove and Cancel (and a ✕). A tap anywhere else on the minimap still opens the map (v2.3.4045).

Design notes: [The map pins' cards](DESIGN-NOTES.md#the-map-pins-cards)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144) -- partly covered by div "Remove the red pin? ×"
- 2. Dig (73x38) -- 73x38 px, under the 44 px touch guide
- 3. Ride the skateboard (44x44)
- 4. Jump (65x65)
- 5. Switch to Fists (44x44)
- 6. Weapon in hand: Pine Bow (44x44)
- 7. Expand dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Open the world map (132x132)
- 15. Alerts: 4 new (40x40) -- 40x40 px, under the 44 px touch guide
- 16. Cancel (44x44)
- 17. Remove (119x44)
- 18. Cancel (119x44)

#### Chat -- [tablet/181-chat.jpg](tablet/181-chat.jpg) ([with numbered boxes](tablet/181-chat.labels.jpg))

Writing in the chat.  On a phone a tap on your own bro opens the chat box high over him, its tail pointing down at him (no Send button: the keyboard's own key sends; the smiley opens the emotes, the mic types by voice); on a computer C opens the chat bar at the top (All / Area / Whisper, the line and Send).

Design notes: [Chat, the bell and emotes](DESIGN-NOTES.md#chat-the-bell-and-emotes)

Controls (numbers as in the .labels picture):

- 1. Expand dashboard (56x44)
- 2. Bro (122x44)
- 3. Points (120x44)
- 4. Quests (120x44)
- 5. Leaderboards (120x44)
- 6. Codex (120x44)
- 7. More (120x44)
- 8. Everyone in the world (40x32) -- 40x32 px, under the 44 px touch guide
- 9. Everyone in this zone (50x32) -- 50x32 px, under the 44 px touch guide
- 10. One player, by name (69x32) -- 69x32 px, under the 44 px touch guide
- 11. field: Say something… (438x44)
- 12. Emotes (44x44)
- 13. Speak your message (44x44)

### Other players

#### Player list -- [tablet/182-player-list.jpg](tablet/182-player-list.jpg) ([with numbered boxes](tablet/182-player-list.labels.jpg))

Everyone in the game: the list a party or a duel starts from.

Design notes: [Other players: the list, player cards, trades and duels](DESIGN-NOTES.md#other-players-the-list-player-cards-trades-and-duels)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144) -- partly covered by div "No other players nearby"
- 2. Close (28x28)
- 3. Dig (73x38) -- 73x38 px, under the 44 px touch guide
- 4. Ride the skateboard (44x44)
- 5. Jump (65x65)
- 6. Switch to Fists (44x44)
- 7. Weapon in hand: Pine Bow (44x44)
- 8. Expand dashboard (56x44)
- 9. Bro (122x44)
- 10. Points (120x44)
- 11. Quests (120x44)
- 12. Leaderboards (120x44)
- 13. Codex (120x44)
- 14. More (120x44)
- 15. Open the world map (132x132)
- 16. Alerts: 4 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Another player's card -- [tablet/183-player-card.jpg](tablet/183-player-card.jpg) ([with numbered boxes](tablet/183-player-card.labels.jpg))

What a tap on another player opens: their portrait (a tap on it opens their Inspect card), name and level, the buttons to party, trade, add a friend and duel, and Mute, Block and Report.  The player here is a sparring clone of you from the test panel, standing still.

Design notes: [Other players: the list, player cards, trades and duels](DESIGN-NOTES.md#other-players-the-list-player-cards-trades-and-duels)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Dig (73x38) -- 73x38 px, under the 44 px touch guide
- 3. Ride the skateboard (44x44)
- 4. Jump (65x65)
- 5. Switch to Fists (44x44)
- 6. Weapon in hand: Pine Bow (44x44)
- 7. Minimize dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Party (81x30) -- small for a finger: 81x30 px (aim for 44)
- 15. Trade (81x30) -- small for a finger: 81x30 px (aim for 44)
- 16. Duel (81x30) -- small for a finger: 81x30 px (aim for 44)
- 17. Add friend (81x30) -- small for a finger: 81x30 px (aim for 44)
- 18. More for Sword Clone: clan, mute, block, report (40x30) -- small for a finger: 40x30 px (aim for 44)
- 19. Back to your Bro (122x30) -- small for a finger: 122x30 px (aim for 44)
- 20. Sword: Copper Great Sword (53x53)
- 21. Chest: Chest (53x53)
- 22. Open the world map (132x132)
- 23. Alerts: 5 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Another player, in the dashboard -- [tablet/184-dash-inspect.jpg](tablet/184-dash-inspect.jpg) ([with numbered boxes](tablet/184-dash-inspect.labels.jpg))

What a tap on another player (or inspect from Friends) shows: no window over the world, the band shows THEIR three panels in the Bro tab's place (the owner, 2026-12-01: ""inspect" players just changes the dashboard instead of a new overlay menu").  Left: their Sword, Bow and Staff levels, Party, Trade, Duel and Add friend, "..." (the whole player card: clan, mute, block, report) and Back to Bro.  Middle: their name, Lv and full-body bro, their title, clan and AP where they fit.  Right: Equipped, the pieces the phone knows of them at their cells, the rest plain.  With the worker's sheet of a real player (v2.3.6933, card OG part 13): their ELO, ATK and DEF of their best weapon under the name, an Info | Skills pair of tabs (their ten life skills, the level on each), and all nine of their cells.  The player here is a sparring clone of you (no sheet: the panels as before).  ?dashinspect=0 the card instead.

Design notes: [Another player, inside the dashboard (v2.3.6926, card OG part 5)](DESIGN-NOTES.md#another-player-inside-the-dashboard-v236926-card-og-part-5), [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Dig (73x38) -- 73x38 px, under the 44 px touch guide
- 3. Ride the skateboard (44x44)
- 4. Jump (65x65)
- 5. Switch to Fists (44x44)
- 6. Weapon in hand: Pine Bow (44x44)
- 7. Minimize dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Party (81x30) -- small for a finger: 81x30 px (aim for 44)
- 15. Trade (81x30) -- small for a finger: 81x30 px (aim for 44)
- 16. Duel (81x30) -- small for a finger: 81x30 px (aim for 44)
- 17. Add friend (81x30) -- small for a finger: 81x30 px (aim for 44)
- 18. More for Sword Clone: clan, mute, block, report (40x30) -- small for a finger: 40x30 px (aim for 44)
- 19. Back to your Bro (122x30) -- small for a finger: 122x30 px (aim for 44)
- 20. Sword: Copper Great Sword (53x53)
- 21. Chest: Chest (53x53)
- 22. Open the world map (132x132)
- 23. Alerts: 6 new (40x40) -- 40x40 px, under the 44 px touch guide

#### A tap on a player in No man's land -- [tablet/185-nml-ask-tap.jpg](tablet/185-nml-ask-tap.jpg) ([with numbered boxes](tablet/185-nml-ask-tap.labels.jpg))

Out of town (No man's land begins just outside BroTown) a tap on another player opens this small window at the top instead of the player card: "Attack <name>?" with their level, the red skull and its (i), and Attack, Party, Trade and Ignore (Trade since v2.3.4988: the owner, "add trading to the character menu when you tap another player"). Shown with a stand-in player.

Design notes: [Other players: the list, player cards, trades and duels](DESIGN-NOTES.md#other-players-the-list-player-cards-trades-and-duels)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144) -- partly covered by div "Attack Rival Bro? Lv 3"
- 2. Dig (73x38) -- 73x38 px, under the 44 px touch guide
- 3. Ride the skateboard (44x44)
- 4. Jump (65x65)
- 5. Switch to Fists (44x44)
- 6. Weapon in hand: Pine Bow (44x44)
- 7. Expand dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Open the world map (132x132)
- 15. Alerts: 6 new (40x40) -- 40x40 px, under the 44 px touch guide
- 16. Attacking a player gives you a red skull. Tap for what No ma (40x36) -- 40x36 px, under the 44 px touch guide
- 17. Attack (57x40) -- 57x40 px, under the 44 px touch guide
- 18. Party (57x40) -- 57x40 px, under the 44 px touch guide
- 19. Trade (57x40) -- 57x40 px, under the 44 px touch guide
- 20. Ignore (57x40) -- 57x40 px, under the 44 px touch guide
- 21. No man's land 1: players can attack you here. Tap for what i (126x29) -- small for a finger: 126x29 px (aim for 44)

#### In a party: the chip -- [tablet/186-party-hud.jpg](tablet/186-party-hud.jpg) ([with numbered boxes](tablet/186-party-hud.labels.jpg))

In a party of four (shown with stand-in friends): the party chip at the top left -- the party mark, 4/4 and a pip a friend, coloured as their health bar (one friend low, in red).  A tap opens the list.

Design notes: [Your party on the screen: the chip and its list](DESIGN-NOTES.md#your-party-on-the-screen-the-chip-and-its-list)

Controls (numbers as in the .labels picture):

- 1. Party, 4 of 4: tap to see who (92x32) -- 92x32 px, under the 44 px touch guide
- 2. Hide party (28x28) -- small for a finger: 28x28 px (aim for 44)
- 3. Reviewer, level 1: open Bro (418x144)
- 4. Dig (73x38) -- 73x38 px, under the 44 px touch guide
- 5. Ride the skateboard (44x44)
- 6. Jump (65x65)
- 7. Switch to Fists (44x44)
- 8. Weapon in hand: Pine Bow (44x44)
- 9. Expand dashboard (56x44)
- 10. Bro (122x44)
- 11. Points (120x44)
- 12. Quests (120x44)
- 13. Leaderboards (120x44)
- 14. Codex (120x44)
- 15. More (120x44)
- 16. Open the world map (132x132)
- 17. Alerts: 6 new (40x40) -- 40x40 px, under the 44 px touch guide

#### In a party: the list opened -- [tablet/187-party-hud-open.jpg](tablet/187-party-hud-open.jpg) ([with numbered boxes](tablet/187-party-hud-open.labels.jpg))

The same party with its list opened by a tap: each member's name, level and health bar, the leader's crown, a kick (two taps) on each friend for the leader, and ✖ to leave (two taps).  A tap on its head folds it back to the chip.

Design notes: [Your party on the screen: the chip and its list](DESIGN-NOTES.md#your-party-on-the-screen-the-chip-and-its-list)

Controls (numbers as in the .labels picture):

- 1. Fold the party list (97x32) -- 97x32 px, under the 44 px touch guide
- 2. Leave party (24x24) -- small for a finger: 24x24 px (aim for 44)
- 3. Kick (24x24) -- small for a finger: 24x24 px (aim for 44)
- 4. Kick (24x24) -- small for a finger: 24x24 px (aim for 44)
- 5. Kick (24x24) -- small for a finger: 24x24 px (aim for 44)
- 6. Hide party (28x28) -- small for a finger: 28x28 px (aim for 44)
- 7. Reviewer, level 1: open Bro (418x144)
- 8. Dig (73x38) -- 73x38 px, under the 44 px touch guide
- 9. Ride the skateboard (44x44)
- 10. Jump (65x65)
- 11. Switch to Fists (44x44)
- 12. Weapon in hand: Pine Bow (44x44)
- 13. Expand dashboard (56x44)
- 14. Bro (122x44)
- 15. Points (120x44)
- 16. Quests (120x44)
- 17. Leaderboards (120x44)
- 18. Codex (120x44)
- 19. More (120x44)
- 20. Open the world map (132x132)
- 21. Alerts: 6 new (40x40) -- 40x40 px, under the 44 px touch guide

#### An Inspect card (your own) -- [tablet/188-inspect-self.jpg](tablet/188-inspect-self.jpg) ([with numbered boxes](tablet/188-inspect-self.labels.jpg))

The Inspect card, a player's profile (level, achievement points, the title they chose and their rarest achievement, the three combat levels, what they wear, kills), here your own -- the one way to show it without a second player.  For another player it opens from the portrait on their card, with Invite to Party, Trade and Duel at its foot; nothing in the game opens your own yet (where its button goes is the owner's call).

Design notes: [Other players: the list, player cards, trades and duels](DESIGN-NOTES.md#other-players-the-list-player-cards-trades-and-duels)

Controls (numbers as in the .labels picture):

- 1. Close (34x34)
- 2. Leaderboard (38x30) -- drawn 38x30, touch area 42x42 px, under the 44 px touch guide
- 3. Pine Bow (56x56)
- 4. Chest (56x56)
- 5. Rarest achievement: Blooded (170x97)
- 6. Dig (73x38) -- 73x38 px, under the 44 px touch guide
- 7. Expand dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)

#### A trade request -- [tablet/189-trade-request.jpg](tablet/189-trade-request.jpg) ([with numbered boxes](tablet/189-trade-request.labels.jpg))

Another player asking to trade with you (shown with a stand-in player): the trade drawer over the dashboard, "Open trade" or "Decline". Opened, the trade is a drawer joined to the top of your bag.

Design notes: [Other players: the list, player cards, trades and duels](DESIGN-NOTES.md#other-players-the-list-player-cards-trades-and-duels)

Controls (numbers as in the .labels picture):

- 1. Open trade (390x46)
- 2. Decline (390x46)
- 3. Reviewer, level 1: open Bro (418x144)
- 4. Dig (73x38) -- covered by button[data-ui-review-n=2] "Decline"; 73x38 px, under the 44 px touch guide
- 5. Expand dashboard (56x44)
- 6. Bro (122x44)
- 7. Points (120x44)
- 8. Quests (120x44)
- 9. Leaderboards (120x44)
- 10. Codex (120x44)
- 11. More (120x44)
- 12. Open the world map (132x132)

#### A duel challenge -- [tablet/190-duel-request.jpg](tablet/190-duel-request.jpg) ([with numbered boxes](tablet/190-duel-request.labels.jpg))

Another player challenging you to a duel (shown with a stand-in player): Accept or Decline.  A challenge from a player's card carries no stake, so there is no wager line.

Design notes: [Other players: the list, player cards, trades and duels](DESIGN-NOTES.md#other-players-the-list-player-cards-trades-and-duels)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Dig (73x38) -- 73x38 px, under the 44 px touch guide
- 3. Ride the skateboard (44x44)
- 4. Jump (65x65)
- 5. Switch to Fists (44x44)
- 6. Weapon in hand: Pine Bow (44x44)
- 7. Expand dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Open the world map (132x132)
- 15. Alerts: 6 new (40x40) -- 40x40 px, under the 44 px touch guide

### Harvesting (life skills)

#### At a tree, with an axe -- [tablet/191-harvest-near.jpg](tablet/191-harvest-near.jpg) ([with numbered boxes](tablet/191-harvest-near.labels.jpg))

Standing at a resource you hold the tool for: its name over it, and on a phone the right button showing the tool (a word -- WAIT, then CHOP, PUMP, REEL or FLIP -- comes only once the harvest has started).  A tap (phone), E or a click (computer) starts the harvest.

Design notes: [Harvesting (woodcutting, mining, fishing)](DESIGN-NOTES.md#harvesting-woodcutting-mining-fishing)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. HARVEST (67x67)
- 5. Switch to Fists (44x44)
- 6. Weapon in hand: Pine Bow (44x44)
- 7. Switch to Pine Staff (44x44)
- 8. Expand dashboard (56x44)
- 9. Bro (122x44)
- 10. Points (120x44)
- 11. Quests (120x44)
- 12. Leaderboards (120x44)
- 13. Codex (120x44)
- 14. More (120x44)
- 15. Open the world map (132x132)
- 16. Alerts: 6 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Chopping: the hits land -- [tablet/192-harvest-windup.jpg](tablet/192-harvest-windup.jpg) ([with numbered boxes](tablet/192-harvest-windup.labels.jpg))

The harvest under way: the character chops, each hit a number off the tree, the green bar over the tree counting its HP down ("7/10"), the button's ring filling.

Design notes: [Harvesting (woodcutting, mining, fishing)](DESIGN-NOTES.md#harvesting-woodcutting-mining-fishing)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. WAIT (67x67)
- 5. Switch to Fists (44x44)
- 6. Weapon in hand: Pine Bow (44x44)
- 7. Switch to Pine Staff (44x44)
- 8. Expand dashboard (56x44)
- 9. Bro (122x44)
- 10. Points (120x44)
- 11. Quests (120x44)
- 12. Leaderboards (120x44)
- 13. Codex (120x44)
- 14. More (120x44)
- 15. Open the world map (132x132)
- 16. Alerts: 6 new (40x40) -- 40x40 px, under the 44 px touch guide

#### Chopping: the gesture -- [tablet/193-harvest-ready.jpg](tablet/193-harvest-ready.jpg) ([with numbered boxes](tablet/193-harvest-ready.labels.jpg))

The tree is down to 0 and the game asks for the gesture: on a phone, chop side to side on the right button (the axe and arrows show how); on a computer, drag the mouse side to side or hold E (the line over the button says so).

Design notes: [Harvesting (woodcutting, mining, fishing)](DESIGN-NOTES.md#harvesting-woodcutting-mining-fishing)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. CHOP (67x67)
- 5. Switch to Fists (44x44)
- 6. Weapon in hand: Pine Bow (44x44)
- 7. Switch to Pine Staff (44x44)
- 8. Expand dashboard (56x44)
- 9. Bro (122x44)
- 10. Points (120x44)
- 11. Quests (120x44)
- 12. Leaderboards (120x44)
- 13. Codex (120x44)
- 14. More (120x44)
- 15. Open the world map (132x132)
- 16. Alerts: 6 new (40x40) -- 40x40 px, under the 44 px touch guide

#### A fish caught: its weight on the card -- [tablet/194-fish-card.jpg](tablet/194-fish-card.jpg) ([with numbered boxes](tablet/194-fish-card.labels.jpg))

A fish caught: the server weighs it at the catch, and a card in the quest card's form says it over your bro. An ordinary catch is one short line ("Minnow · 0.12 kg") for 4 s; your personal best of that fish is the big card for 8 s: "NEW PERSONAL BEST", the fish and its weight, "Your heaviest Minnow yet!" (the first of a kind is always one). An albino or a large one says so in its name. A tap puts it away; a new catch replaces it. ?fishcard=0: only an albino's or a large one's floating words, as before.

Design notes: [A fish caught: its weight on the card (v2.3.6958, card OG part 37)](DESIGN-NOTES.md#a-fish-caught-its-weight-on-the-card-v236958-card-og-part-37)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Ride the skateboard (44x44)
- 3. Jump (65x65)
- 4. Switch to Fists (44x44)
- 5. Weapon in hand: Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Expand dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Open the world map (132x132)
- 15. Alerts: 7 new (40x40) -- 40x40 px, under the 44 px touch guide

### Fighting

#### A fight (sparring clone) -- [tablet/195-spar-fight.jpg](tablet/195-spar-fight.jpg) ([with numbered boxes](tablet/195-spar-fight.labels.jpg))

Fighting: your target's HP bar and name plate, damage numbers, and on a phone the shield, special and attack buttons that come up in a fight.  The opponent is a sparring clone from the test panel.

Design notes: [Fighting](DESIGN-NOTES.md#fighting)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Jump (44x44)
- 3. ATTACK (67x67)
- 4. Weapon in hand: Fists (44x44)
- 5. Switch to Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Expand dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Open the world map (132x132)
- 15. Alerts: 8 new (40x40) -- 40x40 px, under the 44 px touch guide

#### A monster you locked on -- [tablet/196-lock-reticle.jpg](tablet/196-lock-reticle.jpg) ([with numbered boxes](tablet/196-lock-reticle.labels.jpg))

A snowman you clicked or tapped to lock on: four thin orange corner lines round it, slowly growing and shrinking, with the orange chip over its head.  With a sword in hand and no lock, the same lines, softer, come up on a monster as soon as it is inside your swing's reach.

Design notes: [Fighting](DESIGN-NOTES.md#fighting)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Jump (44x44)
- 3. ATTACK (67x67)
- 4. Weapon in hand: Fists (44x44)
- 5. Switch to Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Expand dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Open the world map (132x132)
- 15. Alerts: 8 new (40x40) -- 40x40 px, under the 44 px touch guide
- 16. No man's land 3: players can attack you here. Tap for what i (126x29) -- small for a finger: 126x29 px (aim for 44)

#### You died (the death card) -- [tablet/204-death-card.jpg](tablet/204-death-card.jpg) ([with numbered boxes](tablet/204-death-card.labels.jpg))

The card over the scene for the five seconds between a death and coming back: "You died", what killed you, and "Back in BroTown in N" counting down. It never takes a tap or a click. Once you are back, one line in the chat says what happened.

Design notes: [Dying: the death card](DESIGN-NOTES.md#dying-the-death-card)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Jump (44x44)
- 3. ATTACK (67x67)
- 4. Weapon in hand: Fists (44x44)
- 5. Switch to Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. Expand dashboard (56x44)
- 8. Bro (122x44)
- 9. Points (120x44)
- 10. Quests (120x44)
- 11. Leaderboards (120x44)
- 12. Codex (120x44)
- 13. More (120x44)
- 14. Open the world map (132x132)
- 15. Alerts: 8 new (40x40) -- 40x40 px, under the 44 px touch guide
- 16. No man's land 3: players can attack you here. Tap for what i (126x29) -- small for a finger: 126x29 px (aim for 44)

### The owner's Test panel

#### The owner's card: the economy -- [tablet/205-dev-econ-card.jpg](tablet/205-dev-econ-card.jpg) ([with numbered boxes](tablet/205-dev-econ-card.labels.jpg))

The owner's Test panel, its economy box: the five numbers (those nothing counts yet say so), then each day of the book: gold and items the game made and destroyed, and the room's own counts.

Design notes: [The owner's card: the economy (the Test panel)](DESIGN-NOTES.md#the-owners-card-the-economy-the-test-panel)

Controls (numbers as in the .labels picture):

- 1. Today Last 7 days Last 30 days (98x32) -- 98x32 px, under the 44 px touch guide
- 2. Show table (350x44)
- 3. Today Last 7 days Last 30 days (98x32) -- 98x32 px, under the 44 px touch guide
- 4. Reload the economy (350x44)
- 5. Show usage (350x44)
- 6. Forget key on this device (350x44)

#### The usage meter -- [tablet/206-dev-usage-meter.jpg](tablet/206-dev-usage-meter.jpg) ([with numbered boxes](tablet/206-dev-usage-meter.labels.jpg))

The owner's Test panel, its Usage box: today's rows written with the estimate against the free and paid plans (or "Too early"), Cloudflare's page named as the truth, today and since the server started (rows written, read, messages, the biggest kinds), and the six cost switches each with its rows.

Design notes: [The usage meter (the Test panel)](DESIGN-NOTES.md#the-usage-meter-the-test-panel)

Controls (numbers as in the .labels picture):

- 1. Reload usage (350x44)
- 2. Forget key on this device (350x44)

#### The Test panel sets a switch -- [tablet/207-dev-set-switch.jpg](tablet/207-dev-set-switch.jpg) ([with numbered boxes](tablet/207-dev-set-switch.labels.jpg))

The owner's Test panel, its "Set a switch" row: the usual switches as chips, a name, on/off or a number, and Set, which asks once with what it will do before it sends.

Design notes: [The Test panel sets a switch](DESIGN-NOTES.md#the-test-panel-sets-a-switch)

Controls (numbers as in the .labels picture):

- 1. Only ?diet=1 phones (350x44)
- 2. Off for everyone (350x44)
- 3. Expo: let everyone on one Wi-Fi in (350x44)
- 4. Back to normal (350x44)
- 5. Show live flags (350x44)
- 6. newersave (90x40) -- 90x40 px, under the 44 px touch guide
- 7. max_players (101x40) -- 101x40 px, under the 44 px touch guide
- 8. ip_sockets (89x40) -- 89x40 px, under the 44 px touch guide
- 9. ip_joins_min (100x40) -- 100x40 px, under the 44 px touch guide
- 10. roomrewind (97x40) -- 97x40 px, under the 44 px touch guide
- 11. field: switch name (like newersave) (350x44)
- 12. on (172x40) -- 172x40 px, under the 44 px touch guide
- 13. off (172x40) -- 172x40 px, under the 44 px touch guide
- 14. Sure? Set newersave (350x44)
- 15. Show the newest posts (350x44)
- 16. Sweep the feedback board (350x44)
- 17. field: the player's code (bp_…) (350x44)

#### The Test panel renames a character -- [tablet/208-dev-rename.jpg](tablet/208-dev-rename.jpg) ([with numbered boxes](tablet/208-dev-rename.labels.jpg))

The owner's Test panel, the Character section's "Rename my character": a new name, the Staff word chip (a name only the owner may take), and Rename, which asks once with what it will do before it sends.

Design notes: [The Test panel renames a character](DESIGN-NOTES.md#the-test-panel-renames-a-character)

Controls (numbers as in the .labels picture):

- 1. Give weapons + armor + levels (350x44)
- 2. Rare armor (112x40) -- 112x40 px, under the 44 px touch guide
- 3. Elite armor (112x40) -- 112x40 px, under the 44 px touch guide
- 4. Godly armor (112x40) -- 112x40 px, under the 44 px touch guide
- 5. 20 shards each (172x40) -- 172x40 px, under the 44 px touch guide
- 6. 3 raw gems each (172x40) -- 172x40 px, under the 44 px touch guide
- 7. Heal / refill (350x44)
- 8. God mode ON — 29 min left (tap to stop) (350x44)
- 9. Ripen my farm now (350x44)
- 10. 1 (53x36) -- 53x36 px, under the 44 px touch guide
- 11. 3 (53x36) -- 53x36 px, under the 44 px touch guide
- 12. 5 (53x36) -- 53x36 px, under the 44 px touch guide
- 13. 10 (53x36) -- 53x36 px, under the 44 px touch guide
- 14. 11 (53x36) -- 53x36 px, under the 44 px touch guide
- 15. 20 (53x36) -- 53x36 px, under the 44 px touch guide
- 16. Golden (83x36) -- 83x36 px, under the 44 px touch guide
- 17. Big (83x36) -- 83x36 px, under the 44 px touch guide
- 18. Lv 1 (83x36) -- 83x36 px, under the 44 px touch guide
- 19. Lv 21 (83x36) -- 83x36 px, under the 44 px touch guide
- 20. Frost (83x36) -- 83x36 px, under the 44 px touch guide
- 21. Flame (83x36) -- 83x36 px, under the 44 px touch guide
- 22. Dunes (83x36) -- 83x36 px, under the 44 px touch guide
- 23. Hollows (83x36) -- 83x36 px, under the 44 px touch guide
- 24. Foundry (83x52)
- 25. Water (83x52)
- 26. Poison (83x52)
- 27. Earth Forest (83x52)
- 28. field: new name (20 letters at most) (227x34) -- 227x34 px, under the 44 px touch guide
- 29. Staff word: yes (117x36) -- 117x36 px, under the 44 px touch guide
- 30. Sure? Rename (112x36) -- 112x36 px, under the 44 px touch guide
- 31. Cancel (66x36) -- 66x36 px, under the 44 px touch guide
- 32. Light them all (172x40) -- 172x40 px, under the 44 px touch guide
- 33. Forget them all (172x40) -- 172x40 px, under the 44 px touch guide
- 34. Show a banner (Gladiator, no points) (350x44)
- 35. Next fish: albino (172x40) -- 172x40 px, under the 44 px touch guide
- 36. Next fish: large (172x40) -- 172x40 px, under the 44 px touch guide
- 37. Cooked albino trout (172x40) -- 172x40 px, under the 44 px touch guide
- 38. Cooked large trout (172x40) -- 172x40 px, under the 44 px touch guide
- 39. Albino trout (to weigh) (172x40) -- 172x40 px, under the 44 px touch guide
- 40. Large pike (to weigh) (172x40) -- 172x40 px, under the 44 px touch guide
- 41. Test mode (anti-cheat off for this character) (350x44)

#### The Test panel looks after the feedback board -- [tablet/209-dev-feedback-owner.jpg](tablet/209-dev-feedback-owner.jpg) ([with numbered boxes](tablet/209-dev-feedback-owner.labels.jpg))

The owner's Test panel, its feedback rows: the board's newest posts, each with a Take down that asks once more, and Sweep the feedback board.

Design notes: [The Test panel looks after the feedback board](DESIGN-NOTES.md#the-test-panel-looks-after-the-feedback-board), [The Test panel silences from a chat report](DESIGN-NOTES.md#the-test-panel-silences-from-a-chat-report)

Controls (numbers as in the .labels picture):

- 1. Show the newest posts again (350x44)
- 2. Sweep the feedback board (350x44)
- 3. field: the player's code (bp_…) (350x44)
- 4. field: player name (350x44)
- 5. Show where their AP came from (350x44)
- 6. Show flagged players (350x44)
- 7. Show hidden settings (350x44)
- 8. Show chat reports (350x44)
- 9. Show player drawings (350x44)
- 10. Show accuracy (350x44)

### Dashboard

#### Pets: with two pets -- [tablet/212-dash-pets-companion.jpg](tablet/212-dash-pets-companion.jpg) ([with numbered boxes](tablet/212-dash-pets-companion.labels.jpg))

The Pets page with two pets caught (a frost pet at level 20 out with you, an ember one at 35): "2/30 in your collection" and the one out with you, the Pet House's room and its More room button (its price), then each pet a card -- its picture, name, level and "With you" on the one out, its XP -- on one page that scrolls. More, Pets with no pets is its empty state.

Design notes: [The dashboard: band, five buttons and pages](DESIGN-NOTES.md#the-dashboard-band-five-buttons-and-pages), [Pets (v2.3.6696, card UI2-pets)](DESIGN-NOTES.md#pets-v236696-card-ui2-pets)

Controls (numbers as in the .labels picture):

- 1. Reviewer, level 1: open Bro (418x144)
- 2. Jump (44x44)
- 3. ATTACK (67x67)
- 4. Weapon in hand: Fists (44x44)
- 5. Switch to Pine Bow (44x44)
- 6. Switch to Pine Staff (44x44)
- 7. More room (375x40) -- 375x40 px, under the 44 px touch guide
- 8. Close (56x44)
- 9. Bro (120x44)
- 10. Points (120x44)
- 11. Quests (120x44)
- 12. Leaderboards (120x44)
- 13. Codex (120x44)
- 14. More (122x44)
- 15. Open the world map (132x132)
- 16. Alerts: 8 new (40x40) -- 40x40 px, under the 44 px touch guide
- 17. No man's land 3: players can attack you here. Tap for what i (126x29) -- small for a finger: 126x29 px (aim for 44)
