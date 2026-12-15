# BroTown UI review: problems found automatically

Made 2026-12-15 14:09 UTC from game version 2.3.7260 (2d122e6).

Each line is a control (button, tab, link, field) on one screen, with what the audit found:

- **cut off**: part of it lies past the edge of the screen (or the game's column on a computer)
- **covered**: the middle of it is under something else, so a tap or click there reaches that instead
- **small**: under 32 CSS px on a touch screen (44 px is Apple's guideline; "under the 44 px touch guide" is noted separately)
- **words cut off**: its label runs past its own edge
- **drawn over**: another control is drawn on top of it -- it lets the press through, but it hides part of this one

Some of these are known and on purpose: DESIGN-NOTES.md says why each screen is the way it is.

## Tablet, upright (iPad-sized touch screen)

### Creator: skin tab (`tablet/06-creator-tab-skin.jpg`)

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

### Creator: eyes tab (`tablet/07-creator-tab-eyes.jpg`)

- 23. DEFAULT (87x22) -- small for a finger: drawn 87x22, touch area 97x30 px (aim for 44)

### Creator: shirt tab (`tablet/10-creator-tab-shirt.jpg`)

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

### Creator: pants tab (`tablet/11-creator-tab-pants.jpg`)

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

### Welcome, first seconds in the world (`tablet/15-welcome.jpg`)

- 26. Info (127x18) -- small for a finger: 127x18 px (aim for 44)
- 27. Skills (127x18) -- small for a finger: 127x18 px (aim for 44)
- 40. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)

### No man's land on the minimap (`tablet/25-hud-pvp.jpg`)

- 16. No man's land 1: players can attack you here. Tap for what i (126x29) -- small for a finger: 126x29 px (aim for 44)

### The minimap plate's window (No man's land) (`tablet/26-nml-popup.jpg`)

- 1. Close (30x30) -- small for a finger: 30x30 px (aim for 44)

### Outlaw, on the minimap (`tablet/27-hud-outlaw.jpg`)

- 16. Outlaw: you attacked a player first, 18 minutes left. Tap fo (126x29) -- small for a finger: 126x29 px (aim for 44)

### BroTown, dashboard band open (`tablet/28-hud-band.jpg`)

- 25. Info (127x18) -- small for a finger: 127x18 px (aim for 44)
- 26. Skills (127x18) -- small for a finger: 127x18 px (aim for 44)
- 39. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)

### Bro: the Overview (`tablet/38-dash-bro.jpg`)

- 7. No title. Choose one (55x14) -- small for a finger: 55x14 px (aim for 44)
- 8. Gear worn 2/6 (87x27) -- small for a finger: 87x27 px (aim for 44)

### Bro: Combat stats (`tablet/39-dash-bro-combat.jpg`)

- 7. No title. Choose one (55x14) -- small for a finger: 55x14 px (aim for 44)
- 8. Gear worn 2/6 (87x27) -- small for a finger: 87x27 px (aim for 44)

### Bro: the Bow's combat stats (`tablet/40-dash-bro-bow.jpg`)

- 7. No title. Choose one (55x14) -- small for a finger: 55x14 px (aim for 44)
- 8. Gear worn 2/6 (87x27) -- small for a finger: 87x27 px (aim for 44)

### Bro: Equipment (a window, reached by name) (`tablet/42-dash-bro-equipment.jpg`)

- 7. Close Equipment (44x28) -- small for a finger: 44x28 px (aim for 44)
- 14. HP 50 of 50: what it is made of (618x22) -- small for a finger: 618x22 px (aim for 44)
- 15. EN 100 of 100: what it is made of (618x22) -- small for a finger: 618x22 px (aim for 44)
- 16. MP 102 of 102: what it is made of (618x22) -- small for a finger: 618x22 px (aim for 44)
- 17. DAMAGE 4.09 DPS ▶ (618x22) -- small for a finger: 618x22 px (aim for 44)
- 18. DEFENSE 0% damage ▶ (618x22) -- small for a finger: 618x22 px (aim for 44)

### Codex (`tablet/50-dash-encyclopedia.jpg`)

- 17. Next page (30x26) -- small for a finger: 30x26 px (aim for 44)

### Codex: a monster (`tablet/51-dash-codex-monster.jpg`)

- 17. Next page (30x26) -- small for a finger: 30x26 px (aim for 44)
- 18. Open its full page: what it does, its fight, where it lives  (48x26) -- small for a finger: 48x26 px (aim for 44)
- 19. Next page (24x22) -- small for a finger: 24x22 px (aim for 44)
- 20. Gold, Every kill (660x22) -- small for a finger: 660x22 px (aim for 44)
- 21. Fire Goblin Remains, Every kill (660x22) -- small for a finger: 660x22 px (aim for 44)
- 22. Lava Shard, 10% (660x22) -- small for a finger: 660x22 px (aim for 44)
- 23. Rare Gem, 0.5% (660x22) -- small for a finger: 660x22 px (aim for 44)

### Codex: Townsfolk (`tablet/52-dash-codex-grid-folk.jpg`)

- 17. Next page (30x26) -- small for a finger: 30x26 px (aim for 44)

### Codex: Gather (`tablet/53-dash-codex-grid-gather.jpg`)

- 17. Next page (30x26) -- small for a finger: 30x26 px (aim for 44)
- 18. Copper Ore, Every harvest (654x26) -- small for a finger: 654x26 px (aim for 44)

### Codex: an item and its sources (`tablet/54-dash-codex-grid-item.jpg`)

- 17. Previous page (30x26) -- small for a finger: 30x26 px (aim for 44)
- 18. Next page (30x26) -- small for a finger: 30x26 px (aim for 44)
- 19. ‹ Back (47x28) -- small for a finger: 47x28 px (aim for 44)
- 20. Next page (24x22) -- small for a finger: 24x22 px (aim for 44)
- 21. Snowman, 0.2% (325x31) -- small for a finger: 325x31 px (aim for 44)
- 22. Fire Goblin, 0.2% (325x31) -- small for a finger: 325x31 px (aim for 44)
- 23. Mummy, 0.2% (325x31) -- small for a finger: 325x31 px (aim for 44)
- 24. Rock Golem, 0.2% (325x31) -- small for a finger: 325x31 px (aim for 44)

### The one Bro tab: Info (`tablet/66-one-bro.jpg`)

- 25. Info (127x18) -- small for a finger: 127x18 px (aim for 44)
- 26. Skills (127x18) -- small for a finger: 127x18 px (aim for 44)
- 39. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)

### The one Bro tab: Skills (`tablet/67-one-bro-skills.jpg`)

- 25. Info (127x18) -- small for a finger: 127x18 px (aim for 44)
- 26. Skills (127x18) -- small for a finger: 127x18 px (aim for 44)
- 41. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)

### The one Bro tab: Character (`tablet/68-one-bro-character.jpg`)

- 25. Info (127x18) -- small for a finger: 127x18 px (aim for 44)
- 26. Skills (127x18) -- small for a finger: 127x18 px (aim for 44)
- 27. Back (28x24) -- small for a finger: 28x24 px (aim for 44)
- 28. Points › (258x26) -- small for a finger: 258x26 px (aim for 44)
- 38. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)

### The one Bro tab: worn slots filled green (`tablet/69-one-bro-worn.jpg`)

- 25. Info (127x18) -- small for a finger: 127x18 px (aim for 44)
- 26. Skills (127x18) -- small for a finger: 127x18 px (aim for 44)
- 39. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)

### Bag (`tablet/136-dash-bag.jpg`)

- 25. Info (127x18) -- small for a finger: 127x18 px (aim for 44)
- 26. Skills (127x18) -- small for a finger: 127x18 px (aim for 44)
- 39. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)

### The Gear tab (`tablet/138-gear-tab.jpg`)

- 25. Info (127x18) -- small for a finger: 127x18 px (aim for 44)
- 26. Skills (127x18) -- small for a finger: 127x18 px (aim for 44)
- 39. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)

### Gear tab: a slot tapped (`tablet/139-gear-slot-selected.jpg`)

- 15. Clear the filter (26x32) -- small for a finger: 26x32 px (aim for 44)
- 29. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)

### Gear tab: a bag weapon compared (`tablet/140-gear-compare.jpg`)

- 15. Clear the filter (26x32) -- small for a finger: 26x32 px (aim for 44)
- 30. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)

### Gear tab: the card's "⋯" open (`tablet/141-gear-more.jpg`)

- 25. Close the details (36x36) -- covered by button[data-esc] "Close"
- 26. More actions (40x32) -- covered by div[data-gear-more-menu] "MORE ✕ Drop Pin"
- 27. Close (28x26) -- small for a finger: 28x26 px (aim for 44)
- 28. Drop (254x30) -- small for a finger: 254x30 px (aim for 44)
- 29. Pin (254x30) -- small for a finger: 254x30 px (aim for 44)
- 39. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)

### Gear tab: a material picked (`tablet/142-gear-material.jpg`)

- 36. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)

### Gear tab: the filter menu (`tablet/143-gear-filter-open.jpg`)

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
- 45. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)

### Gear tab: a filter with nothing in it (`tablet/144-gear-filter-empty.jpg`)

- 15. Clear the filter (26x32) -- small for a finger: 26x32 px (aim for 44)
- 18. Info (127x18) -- small for a finger: 127x18 px (aim for 44)
- 19. Skills (127x18) -- small for a finger: 127x18 px (aim for 44)
- 32. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)

### A fish weighed (the weigh-in card) (`tablet/145-fish-weigh.jpg`)

- 27. Info (127x18) -- small for a finger: 127x18 px (aim for 44)
- 28. Skills (127x18) -- small for a finger: 127x18 px (aim for 44)
- 41. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)

### Leaderboards: Biggest fish (`tablet/146-fish-board.jpg`)

- 7. Show the next fish (142x20) -- small for a finger: 142x20 px (aim for 44)

### A mystery piece in the bag (`tablet/147-bag-unrevealed.jpg`)

- 37. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)

### Diego's shop (`tablet/174-shop-diego.jpg`)

- 2. Dig (73x38) -- covered by div[data-shop-deal] "Tap his shelf to buy · tap you"
- 3. Ride the skateboard (44x44) -- covered by div[data-shop-shelf] "100g 100g 100g"
- 4. Jump (65x65) -- covered by div[data-shop-deal] "Tap his shelf to buy · tap you"
- 5. Switch to Fists (44x44) -- covered by div "Tap his shelf to buy · tap you"
- 6. Weapon in hand: Pine Bow (44x44) -- covered by div "Tap his shelf to buy · tap you"
- 7. Switch to Pine Staff (44x44) -- covered by div "Tap his shelf to buy · tap you"
- 26. Info (127x18) -- small for a finger: 127x18 px (aim for 44)
- 27. Skills (127x18) -- small for a finger: 127x18 px (aim for 44)
- 40. Pet: No pet (165x18) -- small for a finger: 165x18 px (aim for 44)

### You reached a pin (`tablet/179-map-pin-arrive.jpg`)

- 1. Reviewer, level 1: open Bro (418x144) -- partly covered by div[data-pin-ask-title] "You reached the blue pin. Remo"

### Remove a pin (from the minimap) (`tablet/180-map-pin-remove.jpg`)

- 1. Reviewer, level 1: open Bro (418x144) -- partly covered by div "Remove the red pin? ×"

### Player list (`tablet/182-player-list.jpg`)

- 1. Reviewer, level 1: open Bro (418x144) -- partly covered by div "No other players nearby"

### Another player's card (`tablet/183-player-card.jpg`)

- 14. Party (81x30) -- small for a finger: 81x30 px (aim for 44)
- 15. Trade (81x30) -- small for a finger: 81x30 px (aim for 44)
- 16. Duel (81x30) -- small for a finger: 81x30 px (aim for 44)
- 17. Add friend (81x30) -- small for a finger: 81x30 px (aim for 44)
- 18. More for Sword Clone: clan, mute, block, report (40x30) -- small for a finger: 40x30 px (aim for 44)
- 19. Back to your Bro (122x30) -- small for a finger: 122x30 px (aim for 44)

### Another player, in the dashboard (`tablet/184-dash-inspect.jpg`)

- 14. Party (81x30) -- small for a finger: 81x30 px (aim for 44)
- 15. Trade (81x30) -- small for a finger: 81x30 px (aim for 44)
- 16. Duel (81x30) -- small for a finger: 81x30 px (aim for 44)
- 17. Add friend (81x30) -- small for a finger: 81x30 px (aim for 44)
- 18. More for Sword Clone: clan, mute, block, report (40x30) -- small for a finger: 40x30 px (aim for 44)
- 19. Back to your Bro (122x30) -- small for a finger: 122x30 px (aim for 44)

### A tap on a player in No man's land (`tablet/185-nml-ask-tap.jpg`)

- 1. Reviewer, level 1: open Bro (418x144) -- partly covered by div "Attack Rival Bro? Lv 3"
- 21. No man's land 1: players can attack you here. Tap for what i (126x29) -- small for a finger: 126x29 px (aim for 44)

### In a party: the chip (`tablet/186-party-hud.jpg`)

- 2. Hide party (28x28) -- small for a finger: 28x28 px (aim for 44)

### In a party: the list opened (`tablet/187-party-hud-open.jpg`)

- 2. Leave party (24x24) -- small for a finger: 24x24 px (aim for 44)
- 3. Kick (24x24) -- small for a finger: 24x24 px (aim for 44)
- 4. Kick (24x24) -- small for a finger: 24x24 px (aim for 44)
- 5. Kick (24x24) -- small for a finger: 24x24 px (aim for 44)
- 6. Hide party (28x28) -- small for a finger: 28x28 px (aim for 44)

### A trade request (`tablet/189-trade-request.jpg`)

- 4. Dig (73x38) -- covered by button[data-ui-review-n=2] "Decline"

### A monster you locked on (`tablet/196-lock-reticle.jpg`)

- 16. No man's land 3: players can attack you here. Tap for what i (126x29) -- small for a finger: 126x29 px (aim for 44)

### You died (the death card) (`tablet/204-death-card.jpg`)

- 16. No man's land 3: players can attack you here. Tap for what i (126x29) -- small for a finger: 126x29 px (aim for 44)

### Pets: with two pets (`tablet/212-dash-pets-companion.jpg`)

- 17. No man's land 3: players can attack you here. Tap for what i (126x29) -- small for a finger: 126x29 px (aim for 44)

Screens not captured in this view:

- Bro: Progress: nothing to press at [data-bro-progress]
- The one Bro tab: ATK lit: nothing to press at button[data-stat-badge="atk"]
