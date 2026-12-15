# BroTown UI review: problems found automatically

Made 2026-12-15 13:31 UTC from game version 2.3.7260 (b912d3d).

Each line is a control (button, tab, link, field) on one screen, with what the audit found:

- **cut off**: part of it lies past the edge of the screen (or the game's column on a computer)
- **covered**: the middle of it is under something else, so a tap or click there reaches that instead
- **small**: under 32 CSS px on a touch screen (44 px is Apple's guideline; "under the 44 px touch guide" is noted separately)
- **words cut off**: its label runs past its own edge
- **drawn over**: another control is drawn on top of it -- it lets the press through, but it hides part of this one

Some of these are known and on purpose: DESIGN-NOTES.md says why each screen is the way it is.

## Phone, upright (portrait)

### Character creator (`portrait/02-creator.jpg`)

- 1. field: Tap to name (161x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: Bro type tab (`portrait/03-creator-tab-species.jpg`)

- 1. field: Tap to name (161x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: hair tab (`portrait/04-creator-tab-hair.jpg`)

- 1. field: Tap to name (161x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: hat tab (`portrait/05-creator-tab-hat.jpg`)

- 1. field: Tap to name (161x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: skin tab (`portrait/06-creator-tab-skin.jpg`)

- 1. field: Tap to name (161x56) -- partly covered by button.bt-cc-btn "Generate a random name"
- 44. Eraser, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 45. Colour 1, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 46. Colour 2, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 47. Colour 3, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 48. Colour 4, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 49. Colour 5, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 50. Colour 6, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 51. Colour 7, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 52. Colour 8, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 53. Colour 9, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 54. Colour 10, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 55. Colour 11, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 56. Colour 12, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 57. Colour 13, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 58. Colour 14, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 59. Colour 15, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)

### Creator: eyes tab (`portrait/07-creator-tab-eyes.jpg`)

- 1. field: Tap to name (161x56) -- partly covered by button.bt-cc-btn "Generate a random name"
- 23. DEFAULT (87x22) -- small for a finger: drawn 87x22, touch area 97x30 px (aim for 44)

### Creator: eyewear tab (`portrait/08-creator-tab-eyewear.jpg`)

- 1. field: Tap to name (161x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: beard tab (`portrait/09-creator-tab-beard.jpg`)

- 1. field: Tap to name (161x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: shirt tab (`portrait/10-creator-tab-shirt.jpg`)

- 1. field: Tap to name (161x56) -- partly covered by button.bt-cc-btn "Generate a random name"
- 20. Eraser, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 21. Colour 1, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 22. Colour 2, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 23. Colour 3, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 24. Colour 4, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 25. Colour 5, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 26. Colour 6, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 27. Colour 7, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 28. Colour 8, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 29. Colour 9, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 30. Colour 10, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 31. Colour 11, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 32. Colour 12, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 33. Colour 13, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 34. Colour 14, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 35. Colour 15, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)

### Creator: pants tab (`portrait/11-creator-tab-pants.jpg`)

- 1. field: Tap to name (161x56) -- partly covered by button.bt-cc-btn "Generate a random name"
- 32. Eraser, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 33. Colour 1, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 34. Colour 2, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 35. Colour 3, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 36. Colour 4, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 37. Colour 5, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 38. Colour 6, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 39. Colour 7, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 40. Colour 8, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 41. Colour 9, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 42. Colour 10, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 43. Colour 11, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 44. Colour 12, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 45. Colour 13, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 46. Colour 14, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 47. Colour 15, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)

### Creator: shoes tab (`portrait/12-creator-tab-shoes.jpg`)

- 1. field: Tap to name (161x56) -- partly covered by button.bt-cc-btn "Generate a random name"
- 26. Plain (28x28) -- small for a finger: 28x28 px (aim for 44)
- 27. Stripes (28x28) -- small for a finger: 28x28 px (aim for 44)
- 28. Bands (28x28) -- small for a finger: 28x28 px (aim for 44)
- 29. Checks (28x28) -- small for a finger: 28x28 px (aim for 44)
- 30. Diagonal (28x28) -- small for a finger: 28x28 px (aim for 44)

### Creator: the drawing editor (`portrait/13-creator-paint.jpg`)

- 2. Edit Chest + Arms (front) (57x52) -- partly covered by button.bt-zone-flip[data-zone-flip=front] "Turn round to the back"

### Welcome, first seconds in the world (`portrait/15-welcome.jpg`)

- 29. Info (59x18) -- small for a finger: 59x18 px (aim for 44)
- 30. Skills (59x18) -- small for a finger: 59x18 px (aim for 44)
- 43. Pet: No pet (114x26) -- small for a finger: 114x26 px (aim for 44)

### No man's land on the minimap (`portrait/25-hud-pvp.jpg`)

- 16. No man's land 1: players can attack you here. Tap for what i (126x29) -- small for a finger: 126x29 px (aim for 44)

### The minimap plate's window (No man's land) (`portrait/26-nml-popup.jpg`)

- 1. Close (30x30) -- small for a finger: 30x30 px (aim for 44)

### Outlaw, on the minimap (`portrait/27-hud-outlaw.jpg`)

- 16. Outlaw: you attacked a player first, 18 minutes left. Tap fo (126x29) -- small for a finger: 126x29 px (aim for 44)

### BroTown, dashboard band open (`portrait/28-hud-band.jpg`)

- 28. Info (59x18) -- small for a finger: 59x18 px (aim for 44)
- 29. Skills (59x18) -- small for a finger: 59x18 px (aim for 44)
- 42. Pet: No pet (114x26) -- small for a finger: 114x26 px (aim for 44)

### Bro: the Overview (`portrait/38-dash-bro.jpg`)

- 7. Overview (125x26) -- small for a finger: 125x26 px (aim for 44)
- 8. Combat (125x26) -- small for a finger: 125x26 px (aim for 44)
- 9. Progress (125x26) -- small for a finger: 125x26 px (aim for 44)
- 10. No title. Choose one (81x14) -- small for a finger: 81x14 px (aim for 44)
- 11. Gear worn 2/6 (128x24) -- small for a finger: 128x24 px (aim for 44)

### Bro: Combat stats (`portrait/39-dash-bro-combat.jpg`)

- 7. Back to the Overview (125x26) -- small for a finger: 125x26 px (aim for 44)
- 8. Combat (125x26) -- small for a finger: 125x26 px (aim for 44)
- 9. Progress (125x26) -- small for a finger: 125x26 px (aim for 44)

### Bro: the Bow's combat stats (`portrait/40-dash-bro-bow.jpg`)

- 7. Back to the Overview (125x26) -- small for a finger: 125x26 px (aim for 44)
- 8. Combat (125x26) -- small for a finger: 125x26 px (aim for 44)
- 9. Progress (125x26) -- small for a finger: 125x26 px (aim for 44)

### Bro: Progress (`portrait/41-dash-bro-progress.jpg`)

- 7. Back to the Overview (125x26) -- small for a finger: 125x26 px (aim for 44)
- 8. Combat (125x26) -- small for a finger: 125x26 px (aim for 44)
- 9. Progress (125x26) -- small for a finger: 125x26 px (aim for 44)
- 11. Life Skills: Total level 10 (190x26) -- small for a finger: 190x26 px (aim for 44)
- 12. Titles: 0 unlocked (190x26) -- small for a finger: 190x26 px (aim for 44)
- 13. Homestead: Nothing ready (190x26) -- small for a finger: 190x26 px (aim for 44)
- 14. Pet: No pet (190x26) -- small for a finger: 190x26 px (aim for 44)
- 15. Party: No party (190x26) -- small for a finger: 190x26 px (aim for 44)
- 16. Points: All spent (190x26) -- small for a finger: 190x26 px (aim for 44)
- 17. Achievements: 0 of 33 (190x26) -- small for a finger: 190x26 px (aim for 44)
- 18. Equipment: 2 of 6 worn (190x26) -- small for a finger: 190x26 px (aim for 44)

### Bro: Equipment (a window, reached by name) (`portrait/42-dash-bro-equipment.jpg`)

- 7. Close Equipment (44x28) -- small for a finger: 44x28 px (aim for 44)
- 14. HP 50 of 50: what it is made of (188x22) -- small for a finger: 188x22 px (aim for 44)
- 15. EN 100 of 100: what it is made of (188x22) -- small for a finger: 188x22 px (aim for 44)
- 16. MP 102 of 102: what it is made of (188x22) -- small for a finger: 188x22 px (aim for 44)
- 17. DAMAGE 4.09 DPS ▶ (188x22) -- small for a finger: 188x22 px (aim for 44)
- 18. DEFENSE 0% damage ▶ (188x22) -- small for a finger: 188x22 px (aim for 44)

### Codex (`portrait/50-dash-encyclopedia.jpg`)

- 7. Monsters (98x26) -- small for a finger: 98x26 px (aim for 44)
- 8. Townsfolk (98x26) -- small for a finger: 98x26 px (aim for 44)
- 9. Gather (98x26) -- small for a finger: 98x26 px (aim for 44)
- 10. Items (98x26) -- small for a finger: 98x26 px (aim for 44)
- 17. Next page (30x26) -- small for a finger: 30x26 px (aim for 44)

### Codex: a monster (`portrait/51-dash-codex-monster.jpg`)

- 7. Monsters (98x26) -- small for a finger: 98x26 px (aim for 44)
- 8. Townsfolk (98x26) -- small for a finger: 98x26 px (aim for 44)
- 9. Gather (98x26) -- small for a finger: 98x26 px (aim for 44)
- 10. Items (98x26) -- small for a finger: 98x26 px (aim for 44)
- 17. Next page (30x26) -- small for a finger: 30x26 px (aim for 44)
- 18. Open its full page: what it does, its fight, where it lives  (48x26) -- small for a finger: 48x26 px (aim for 44)
- 19. Next page (24x22) -- small for a finger: 24x22 px (aim for 44)
- 20. Gold, Every kill (263x22) -- small for a finger: 263x22 px (aim for 44)
- 21. Fire Goblin Remains, Every kill (263x22) -- small for a finger: 263x22 px (aim for 44)
- 22. Lava Shard, 10% (263x22) -- small for a finger: 263x22 px (aim for 44)
- 23. Rare Gem, 0.5% (263x22) -- small for a finger: 263x22 px (aim for 44)

### Codex: Townsfolk (`portrait/52-dash-codex-grid-folk.jpg`)

- 7. Monsters (98x26) -- small for a finger: 98x26 px (aim for 44)
- 8. Townsfolk (98x26) -- small for a finger: 98x26 px (aim for 44)
- 9. Gather (98x26) -- small for a finger: 98x26 px (aim for 44)
- 10. Items (98x26) -- small for a finger: 98x26 px (aim for 44)
- 17. Next page (30x26) -- small for a finger: 30x26 px (aim for 44)

### Codex: Gather (`portrait/53-dash-codex-grid-gather.jpg`)

- 7. Monsters (98x26) -- small for a finger: 98x26 px (aim for 44)
- 8. Townsfolk (98x26) -- small for a finger: 98x26 px (aim for 44)
- 9. Gather (98x26) -- small for a finger: 98x26 px (aim for 44)
- 10. Items (98x26) -- small for a finger: 98x26 px (aim for 44)
- 17. Next page (30x26) -- small for a finger: 30x26 px (aim for 44)
- 18. Copper Ore, Every harvest (257x18) -- small for a finger: 257x18 px (aim for 44)

### Codex: an item and its sources (`portrait/54-dash-codex-grid-item.jpg`)

- 7. Monsters (98x26) -- small for a finger: 98x26 px (aim for 44)
- 8. Townsfolk (98x26) -- small for a finger: 98x26 px (aim for 44)
- 9. Gather (98x26) -- small for a finger: 98x26 px (aim for 44)
- 10. Items (98x26) -- small for a finger: 98x26 px (aim for 44)
- 17. Previous page (30x26) -- small for a finger: 30x26 px (aim for 44)
- 18. Next page (30x26) -- small for a finger: 30x26 px (aim for 44)
- 19. ‹ Back (47x28) -- small for a finger: 47x28 px (aim for 44)
- 20. Next page (24x22) -- small for a finger: 24x22 px (aim for 44)
- 21. Snowman, 0.2% (127x16) -- small for a finger: 127x16 px (aim for 44)
- 22. Fire Goblin, 0.2% (127x16) -- small for a finger: 127x16 px (aim for 44)
- 23. Mummy, 0.2% (127x16) -- small for a finger: 127x16 px (aim for 44)
- 24. Rock Golem, 0.2% (127x16) -- small for a finger: 127x16 px (aim for 44)

### The one Bro tab: Info (`portrait/66-one-bro.jpg`)

- 28. Info (59x18) -- small for a finger: 59x18 px (aim for 44)
- 29. Skills (59x18) -- small for a finger: 59x18 px (aim for 44)
- 42. Pet: No pet (114x26) -- small for a finger: 114x26 px (aim for 44)

### The one Bro tab: Skills (`portrait/67-one-bro-skills.jpg`)

- 28. Info (59x18) -- small for a finger: 59x18 px (aim for 44)
- 29. Skills (59x18) -- small for a finger: 59x18 px (aim for 44)
- 30. Character: your defense stats and points (122x28) -- small for a finger: 122x28 px (aim for 44)
- 31. Sword, level 1: its stats and points (122x28) -- small for a finger: 122x28 px (aim for 44)
- 32. Bow, level 1: its stats and points (122x28) -- small for a finger: 122x28 px (aim for 44)
- 33. Staff, level 1: its stats and points (122x28) -- small for a finger: 122x28 px (aim for 44)
- 34. Life skills: the ten skills (122x28) -- small for a finger: 122x28 px (aim for 44)
- 44. Pet: No pet (114x26) -- small for a finger: 114x26 px (aim for 44)

### The one Bro tab: Character (`portrait/68-one-bro-character.jpg`)

- 28. Info (59x18) -- small for a finger: 59x18 px (aim for 44)
- 29. Skills (59x18) -- small for a finger: 59x18 px (aim for 44)
- 30. Back (28x24) -- small for a finger: 28x24 px (aim for 44)
- 31. Points › (122x26) -- small for a finger: 122x26 px (aim for 44)
- 41. Pet: No pet (114x26) -- small for a finger: 114x26 px (aim for 44)

### The one Bro tab: worn slots filled green (`portrait/69-one-bro-worn.jpg`)

- 28. Info (59x18) -- small for a finger: 59x18 px (aim for 44)
- 29. Skills (59x18) -- small for a finger: 59x18 px (aim for 44)
- 42. Pet: No pet (114x26) -- small for a finger: 114x26 px (aim for 44)

### Ranks and your place (`portrait/73-og-ranks-drum.jpg`)

- 7. All Ranks (97x30) -- small for a finger: 97x30 px (aim for 44)

### All Ranks (`portrait/74-og-ranks-dir.jpg`)

- 7. Core (82x30) -- small for a finger: 82x30 px (aim for 44)
- 8. Fun (82x30) -- small for a finger: 82x30 px (aim for 44)
- 9. Stats (82x30) -- small for a finger: 82x30 px (aim for 44)
- 11. Close (35x30) -- small for a finger: 35x30 px (aim for 44)

### Bag (`portrait/136-dash-bag.jpg`)

- 28. Info (59x18) -- small for a finger: 59x18 px (aim for 44)
- 29. Skills (59x18) -- small for a finger: 59x18 px (aim for 44)
- 42. Pet: No pet (114x26) -- small for a finger: 114x26 px (aim for 44)

### The Gear tab (`portrait/138-gear-tab.jpg`)

- 28. Info (59x18) -- small for a finger: 59x18 px (aim for 44)
- 29. Skills (59x18) -- small for a finger: 59x18 px (aim for 44)
- 42. Pet: No pet (114x26) -- small for a finger: 114x26 px (aim for 44)

### Gear tab: a slot tapped (`portrait/139-gear-slot-selected.jpg`)

- 15. Clear the filter (26x32) -- small for a finger: 26x32 px (aim for 44)
- 19. Close the details (28x28) -- small for a finger: 28x28 px (aim for 44)
- 29. Pet: No pet (114x26) -- small for a finger: 114x26 px (aim for 44)

### Gear tab: a bag weapon compared (`portrait/140-gear-compare.jpg`)

- 15. Clear the filter (26x32) -- small for a finger: 26x32 px (aim for 44)
- 19. Close the details (28x28) -- small for a finger: 28x28 px (aim for 44)
- 30. Pet: No pet (114x26) -- small for a finger: 114x26 px (aim for 44)

### Gear tab: the card's "⋯" open (`portrait/141-gear-more.jpg`)

- 28. Close the details (28x28) -- covered by button[data-esc] "Close"; small for a finger: 28x28 px (aim for 44)
- 29. More actions (40x32) -- covered by div[data-gear-more-menu] "MORE ✕ Drop Pin"
- 30. Close (28x26) -- small for a finger: 28x26 px (aim for 44)
- 31. Drop (118x30) -- small for a finger: 118x30 px (aim for 44)
- 32. Pin (118x30) -- small for a finger: 118x30 px (aim for 44)
- 42. Pet: No pet (114x26) -- small for a finger: 114x26 px (aim for 44)

### Gear tab: a material picked (`portrait/142-gear-material.jpg`)

- 28. Close the details (28x28) -- small for a finger: 28x28 px (aim for 44)
- 39. Pet: No pet (114x26) -- small for a finger: 114x26 px (aim for 44)

### Gear tab: the filter menu (`portrait/143-gear-filter-open.jpg`)

- 16. Test Staff (36x36) -- covered by div.bt-filter-head "Show ✕"
- 17. Test Bow (36x36) -- covered by div.bt-filter-head "Show ✕"
- 18. Test Great Sword (36x36) -- covered by button[data-esc] "Close the filter menu"
- 19. Copper Great Sword (36x36) -- covered by span "Weapons"
- 20. slime-remnants (36x36) -- covered by span "Weapons"
- 21. Pine Shield (36x36) -- covered by b "4"
- 22. Iron Greaves (36x36) -- covered by span "Materials"
- 23. Copper Greaves (36x36) -- covered by span "Materials"
- 24. Iron Torso (36x36) -- covered by b "4"
- 25. Copper Torso (36x36) -- covered by span "Supplies"
- 26. meal_garden_stew (36x36) -- covered by span "Supplies"
- 27. bar_copper (36x36) -- covered by b "5"
- 28. Close the filter menu (24x23) -- small for a finger: 24x23 px (aim for 44)
- 29. All items 18 (108x22) -- small for a finger: 108x22 px (aim for 44)
- 30. Weapons 4 › (108x22) -- small for a finger: 108x22 px (aim for 44)
- 31. Armour 5 › (108x22) -- small for a finger: 108x22 px (aim for 44)
- 32. Materials 4 › (108x22) -- small for a finger: 108x22 px (aim for 44)
- 33. Supplies 5 › (108x22) -- small for a finger: 108x22 px (aim for 44)
- 34. Info (59x18) -- small for a finger: 59x18 px (aim for 44)
- 35. Skills (59x18) -- small for a finger: 59x18 px (aim for 44)
- 48. Pet: No pet (114x26) -- small for a finger: 114x26 px (aim for 44)

### Gear tab: a filter with nothing in it (`portrait/144-gear-filter-empty.jpg`)

- 15. Clear the filter (26x32) -- small for a finger: 26x32 px (aim for 44)
- 18. Info (59x18) -- small for a finger: 59x18 px (aim for 44)
- 19. Skills (59x18) -- small for a finger: 59x18 px (aim for 44)
- 32. Pet: No pet (114x26) -- small for a finger: 114x26 px (aim for 44)

### A fish weighed (the weigh-in card) (`portrait/145-fish-weigh.jpg`)

- 30. Info (59x18) -- small for a finger: 59x18 px (aim for 44)
- 31. Skills (59x18) -- small for a finger: 59x18 px (aim for 44)
- 44. Pet: No pet (114x26) -- small for a finger: 114x26 px (aim for 44)

### Leaderboards: Biggest fish (`portrait/146-fish-board.jpg`)

- 7. Show the next fish (142x20) -- small for a finger: 142x20 px (aim for 44)
- 8. All Ranks (97x30) -- small for a finger: 97x30 px (aim for 44)

### A mystery piece in the bag (`portrait/147-bag-unrevealed.jpg`)

- 28. Close the details (28x28) -- small for a finger: 28x28 px (aim for 44)
- 40. Pet: No pet (114x26) -- small for a finger: 114x26 px (aim for 44)

### Saloon (`portrait/165-building-party.jpg`)

- 1. Close (40x40) -- partly covered by button[data-alerts-bell=1] "Alerts: 4 new"

### Post Office (`portrait/166-building-post.jpg`)

- 1. Close (40x40) -- partly covered by button[data-alerts-bell=1] "Alerts: 4 new"

### Town Board: a page (`portrait/170-building-townhall-page.jpg`)

- 1. Close (40x40) -- partly covered by svg in button[data-alerts-bell=1] "Alerts: 4 new"

### Town Board: a page with one action (`portrait/171-building-townhall-action.jpg`)

- 1. Close (40x40) -- partly covered by svg in button[data-alerts-bell=1] "Alerts: 4 new"

### Diego's shop (`portrait/174-shop-diego.jpg`)

- 2. Dig (73x38) -- covered by div[data-shop-deal] "Tap his shelf to buy · tap you"
- 3. Ride the skateboard (44x44) -- covered by div in div[data-shop-shelf] "100g 100g 100g"
- 4. Jump (59x59) -- covered by div[data-shop-deal] "Tap his shelf to buy · tap you"
- 5. Switch to Fists (44x44) -- covered by div "Tap his shelf to buy · tap you"
- 6. Weapon in hand: Pine Bow (44x44) -- covered by div "Tap his shelf to buy · tap you"
- 7. Switch to Pine Staff (44x44) -- covered by div "Tap his shelf to buy · tap you"
- 29. Info (59x18) -- small for a finger: 59x18 px (aim for 44)
- 30. Skills (59x18) -- small for a finger: 59x18 px (aim for 44)
- 43. Pet: No pet (114x26) -- small for a finger: 114x26 px (aim for 44)

### World map, replace which pin? (`portrait/178-map-pin-replace.jpg`)

- 9. Zoom in (46x46) -- covered by div[data-pin-replace] "Replace which pin?"
- 10. Zoom out (46x46) -- partly covered by div[data-pin-replace] "Replace which pin?"

### Chat (`portrait/181-chat.jpg`)

- 14. Open the world map (132x132) -- covered by div.bt-chat-noselect "All Area Whisper Everyone in t"
- 15. Alerts: 4 new (40x40) -- covered by div.bt-chat-noselect "All Area Whisper Everyone in t"

### Player list (`portrait/182-player-list.jpg`)

- 1. Reviewer, level 1: open Bro (180x72) -- partly covered by div.bt-plist "✕ No other players nearby"

### Another player's card (`portrait/183-player-card.jpg`)

- 18. Party (56x30) -- small for a finger: 56x30 px (aim for 44)
- 19. Trade (56x30) -- small for a finger: 56x30 px (aim for 44)
- 20. Duel (56x30) -- small for a finger: 56x30 px (aim for 44)
- 21. Add friend (56x30) -- small for a finger: 56x30 px (aim for 44)
- 22. More for Sword Clone: clan, mute, block, report (40x30) -- small for a finger: 40x30 px (aim for 44)
- 23. Back to your Bro (71x30) -- small for a finger: 71x30 px (aim for 44)

### Another player, in the dashboard (`portrait/184-dash-inspect.jpg`)

- 14. Party (56x30) -- small for a finger: 56x30 px (aim for 44)
- 15. Trade (56x30) -- small for a finger: 56x30 px (aim for 44)
- 16. Duel (56x30) -- small for a finger: 56x30 px (aim for 44)
- 17. Add friend (56x30) -- small for a finger: 56x30 px (aim for 44)
- 18. More for Sword Clone: clan, mute, block, report (40x30) -- small for a finger: 40x30 px (aim for 44)
- 19. Back to your Bro (71x30) -- small for a finger: 71x30 px (aim for 44)

### A tap on a player in No man's land (`portrait/185-nml-ask-tap.jpg`)

- 21. No man's land 1: players can attack you here. Tap for what i (126x29) -- small for a finger: 126x29 px (aim for 44)

### In a party: the chip (`portrait/186-party-hud.jpg`)

- 2. Hide party (28x28) -- small for a finger: 28x28 px (aim for 44)

### In a party: the list opened (`portrait/187-party-hud-open.jpg`)

- 2. Leave party (24x24) -- small for a finger: 24x24 px (aim for 44)
- 3. Kick (24x24) -- small for a finger: 24x24 px (aim for 44)
- 4. Kick (24x24) -- small for a finger: 24x24 px (aim for 44)
- 5. Kick (24x24) -- small for a finger: 24x24 px (aim for 44)
- 6. Hide party (28x28) -- small for a finger: 28x28 px (aim for 44)

### A trade request (`portrait/189-trade-request.jpg`)

- 4. Dig (73x38) -- covered by button[data-ui-review-n=2] "Decline"

### A monster you locked on (`portrait/196-lock-reticle.jpg`)

- 16. No man's land 3: players can attack you here. Tap for what i (126x29) -- small for a finger: 126x29 px (aim for 44)

### The controller: one shell on the band, every control in its well (`portrait/197-pad-controller.jpg`)

- 16. No man's land 3: players can attack you here. Tap for what i (126x29) -- small for a finger: 126x29 px (aim for 44)

### The two buttons, nothing in sight (`portrait/198-two-buttons.jpg`)

- 16. No man's land 3: players can attack you here. Tap for what i (126x29) -- small for a finger: 126x29 px (aim for 44)

### The two buttons, a monster in sight (`portrait/199-two-buttons-sighted.jpg`)

- 16. No man's land 3: players can attack you here. Tap for what i (126x29) -- small for a finger: 126x29 px (aim for 44)

### The two buttons, a monster in reach (`portrait/200-two-buttons-reach.jpg`)

- 16. No man's land 3: players can attack you here. Tap for what i (126x29) -- small for a finger: 126x29 px (aim for 44)

### The two buttons, Attack held: the ring filling (`portrait/201-two-buttons-hold.jpg`)

- 16. No man's land 3: players can attack you here. Tap for what i (126x29) -- small for a finger: 126x29 px (aim for 44)

Screens not captured in this view:

- The one Bro tab: ATK lit: nothing to press at button[data-stat-badge="atk"]
