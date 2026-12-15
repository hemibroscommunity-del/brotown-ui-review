# BroTown UI review: problems found automatically

Made 2026-12-15 13:51 UTC from game version 2.3.7260 (2d122e6).

Each line is a control (button, tab, link, field) on one screen, with what the audit found:

- **cut off**: part of it lies past the edge of the screen (or the game's column on a computer)
- **covered**: the middle of it is under something else, so a tap or click there reaches that instead
- **small**: under 32 CSS px on a touch screen (44 px is Apple's guideline; "under the 44 px touch guide" is noted separately)
- **words cut off**: its label runs past its own edge
- **drawn over**: another control is drawn on top of it -- it lets the press through, but it hides part of this one

Some of these are known and on purpose: DESIGN-NOTES.md says why each screen is the way it is.

## Phone, sideways (landscape)

### Character creator (`landscape/02-creator.jpg`)

- 1. field: Tap to name (171x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: Bro type tab (`landscape/03-creator-tab-species.jpg`)

- 1. field: Tap to name (171x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: hair tab (`landscape/04-creator-tab-hair.jpg`)

- 1. field: Tap to name (171x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: hat tab (`landscape/05-creator-tab-hat.jpg`)

- 1. field: Tap to name (171x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: skin tab (`landscape/06-creator-tab-skin.jpg`)

- 1. field: Tap to name (171x56) -- partly covered by button.bt-cc-btn "Generate a random name"
- 17. Original color (31x31) -- small for a finger: 31x31 px (aim for 44)
- 18. Alabaster (31x31) -- small for a finger: 31x31 px (aim for 44)
- 19. Porcelain (31x31) -- small for a finger: 31x31 px (aim for 44)
- 20. Ivory (31x31) -- small for a finger: 31x31 px (aim for 44)
- 21. Alien Cyan (31x31) -- small for a finger: 31x31 px (aim for 44)
- 22. Rosy (31x31) -- small for a finger: 31x31 px (aim for 44)
- 23. Pale (31x31) -- small for a finger: 31x31 px (aim for 44)
- 24. Fair (31x31) -- small for a finger: 31x31 px (aim for 44)
- 25. Sand (31x31) -- small for a finger: 31x31 px (aim for 44)
- 26. Honey (31x31) -- small for a finger: 31x31 px (aim for 44)
- 27. Tan (31x31) -- small for a finger: 31x31 px (aim for 44)
- 28. Olive (31x31) -- small for a finger: 31x31 px (aim for 44)
- 29. Brown (31x31) -- small for a finger: 31x31 px (aim for 44)
- 30. Deep (31x31) -- small for a finger: 31x31 px (aim for 44)
- 31. Ebony (31x31) -- small for a finger: 31x31 px (aim for 44)
- 32. Monkey Brown (31x31) -- small for a finger: 31x31 px (aim for 44)
- 33. Purple (31x31) -- small for a finger: 31x31 px (aim for 44)
- 34. Yellow (31x31) -- small for a finger: 31x31 px (aim for 44)
- 35. Red (31x31) -- small for a finger: 31x31 px (aim for 44)
- 36. Orange (31x31) -- small for a finger: 31x31 px (aim for 44)
- 37. Green (31x31) -- small for a finger: 31x31 px (aim for 44)
- 38. Blue (31x31) -- small for a finger: 31x31 px (aim for 44)
- 39. Pink (31x31) -- small for a finger: 31x31 px (aim for 44)
- 40. Gray (31x31) -- small for a finger: 31x31 px (aim for 44)
- 41. Charcoal (31x31) -- small for a finger: 31x31 px (aim for 44)
- 42. Snow (31x31) -- small for a finger: 31x31 px (aim for 44)
- 44. Eraser, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 45. Colour 1, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 46. Colour 2, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 47. Colour 3, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 48. Colour 4, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 49. Colour 5, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 50. Colour 6, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 51. Colour 7, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 52. Colour 8, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 53. Colour 9, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)

### Creator: eyes tab (`landscape/07-creator-tab-eyes.jpg`)

- 1. field: Tap to name (171x56) -- partly covered by button.bt-cc-btn "Generate a random name"
- 23. DEFAULT (87x22) -- small for a finger: drawn 87x22, touch area 97x30 px (aim for 44)

### Creator: eyewear tab (`landscape/08-creator-tab-eyewear.jpg`)

- 1. field: Tap to name (171x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: beard tab (`landscape/09-creator-tab-beard.jpg`)

- 1. field: Tap to name (171x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: shirt tab (`landscape/10-creator-tab-shirt.jpg`)

- 1. field: Tap to name (171x56) -- partly covered by button.bt-cc-btn "Generate a random name"
- 20. Eraser, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 21. Colour 1, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 22. Colour 2, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 23. Colour 3, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 24. Colour 4, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 25. Colour 5, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 26. Colour 6, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 27. Colour 7, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 28. Colour 8, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 29. Colour 9, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)

### Creator: pants tab (`landscape/11-creator-tab-pants.jpg`)

- 1. field: Tap to name (171x56) -- partly covered by button.bt-cc-btn "Generate a random name"
- 32. Eraser, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 33. Colour 1, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 34. Colour 2, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 35. Colour 3, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 36. Colour 4, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x22 px (aim for 44)
- 37. Colour 5, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 38. Colour 6, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 39. Colour 7, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 40. Colour 8, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)
- 41. Colour 9, and open the editor (22x22) -- small for a finger: drawn 22x22, touch area 24x23 px (aim for 44)

### Creator: shoes tab (`landscape/12-creator-tab-shoes.jpg`)

- 1. field: Tap to name (171x56) -- partly covered by button.bt-cc-btn "Generate a random name"
- 26. Plain (23x23) -- small for a finger: 23x23 px (aim for 44)
- 27. Stripes (23x23) -- small for a finger: 23x23 px (aim for 44)
- 28. Bands (23x23) -- small for a finger: 23x23 px (aim for 44)
- 29. Checks (23x23) -- small for a finger: 23x23 px (aim for 44)
- 30. Diagonal (23x23) -- small for a finger: 23x23 px (aim for 44)

### Creator: the drawing editor (`landscape/13-creator-paint.jpg`)

- 20. Eraser (30x30) -- small for a finger: 30x30 px (aim for 44)
- 21. Colour 1 (30x30) -- small for a finger: 30x30 px (aim for 44)
- 22. Colour 2 (30x30) -- small for a finger: 30x30 px (aim for 44)
- 23. Colour 3 (30x30) -- small for a finger: 30x30 px (aim for 44)
- 24. Colour 4 (30x30) -- small for a finger: 30x30 px (aim for 44)
- 25. Colour 5 (30x30) -- small for a finger: 30x30 px (aim for 44)
- 26. Colour 6 (30x30) -- small for a finger: 30x30 px (aim for 44)
- 27. Colour 7 (30x30) -- small for a finger: 30x30 px (aim for 44)
- 28. Colour 8 (30x30) -- small for a finger: 30x30 px (aim for 44)
- 29. Colour 9 (30x30) -- small for a finger: 30x30 px (aim for 44)
- 30. Colour 10 (30x30) -- small for a finger: 30x30 px (aim for 44)
- 31. Colour 11 (30x30) -- small for a finger: 30x30 px (aim for 44)
- 32. Colour 12 (30x30) -- small for a finger: 30x30 px (aim for 44)
- 33. Colour 13 (30x30) -- small for a finger: 30x30 px (aim for 44)
- 34. Colour 14 (30x30) -- small for a finger: 30x30 px (aim for 44)
- 35. Colour 15 (30x30) -- small for a finger: 30x30 px (aim for 44)

### Creator: two designs on the pants (`landscape/14-creator-paint-designs.jpg`)

- 25. Eraser (30x30) -- small for a finger: 30x30 px (aim for 44)
- 26. Colour 1 (30x30) -- small for a finger: 30x30 px (aim for 44)
- 27. Colour 2 (30x30) -- small for a finger: 30x30 px (aim for 44)
- 28. Colour 3 (30x30) -- small for a finger: 30x30 px (aim for 44)
- 29. Colour 4 (30x30) -- small for a finger: 30x30 px (aim for 44)
- 30. Colour 5 (30x30) -- small for a finger: 30x30 px (aim for 44)
- 31. Colour 6 (30x30) -- small for a finger: 30x30 px (aim for 44)
- 32. Colour 7 (30x30) -- small for a finger: 30x30 px (aim for 44)
- 33. Colour 8 (30x30) -- small for a finger: 30x30 px (aim for 44)
- 34. Colour 9 (30x30) -- small for a finger: 30x30 px (aim for 44)
- 35. Colour 10 (30x30) -- small for a finger: 30x30 px (aim for 44)
- 36. Colour 11 (30x30) -- small for a finger: 30x30 px (aim for 44)
- 37. Colour 12 (30x30) -- small for a finger: 30x30 px (aim for 44)
- 38. Colour 13 (30x30) -- small for a finger: 30x30 px (aim for 44)
- 39. Colour 14 (30x30) -- small for a finger: 30x30 px (aim for 44)
- 40. Colour 15 (30x30) -- small for a finger: 30x30 px (aim for 44)

### No man's land on the minimap (`landscape/25-hud-pvp.jpg`)

- 16. No man's land 1: players can attack you here. Tap for what i (126x29) -- small for a finger: 126x29 px (aim for 44)

### The minimap plate's window (No man's land) (`landscape/26-nml-popup.jpg`)

- 1. Close (30x30) -- small for a finger: 30x30 px (aim for 44)

### Outlaw, on the minimap (`landscape/27-hud-outlaw.jpg`)

- 16. Outlaw: you attacked a player first, 18 minutes left. Tap fo (126x29) -- small for a finger: 126x29 px (aim for 44)

### BroTown, dashboard band open (`landscape/28-hud-band.jpg`)

- 8. Filter: All Items (150x26) -- small for a finger: 150x26 px (aim for 44)
- 9. 2,550 coins (28x26) -- small for a finger: 28x26 px (aim for 44)
- 30. Info (56x18) -- small for a finger: 56x18 px (aim for 44)
- 31. Skills (56x18) -- small for a finger: 56x18 px (aim for 44)
- 32. Sword, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 33. Bow, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 34. Staff, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)

### Bro: the Overview (`landscape/38-dash-bro.jpg`)

- 2. Gear 2/6 (36x14) -- small for a finger: 36x14 px (aim for 44)
- 3. Combat stats: details (175x29) -- small for a finger: 175x29 px (aim for 44)
- 7. Sword (64x22) -- small for a finger: 64x22 px (aim for 44)
- 8. Bow (64x22) -- small for a finger: 64x22 px (aim for 44)
- 9. Staff (64x22) -- small for a finger: 64x22 px (aim for 44)
- 10. Survival (68x22) -- small for a finger: 68x22 px (aim for 44)
- 11. Dmg 2 (67x26) -- small for a finger: 67x26 px (aim for 44)
- 12. DPS 4.1 (67x26) -- small for a finger: 67x26 px (aim for 44)
- 13. Speed 2.02 /s (67x26) -- small for a finger: 67x26 px (aim for 44)
- 14. Range 9.4 (67x26) -- small for a finger: 67x26 px (aim for 44)
- 15. Crit 1.0% (67x26) -- small for a finger: 67x26 px (aim for 44)
- 16. Crit dmg +0% (67x26) -- small for a finger: 67x26 px (aim for 44)
- 17. Special +0% (67x26) -- small for a finger: 67x26 px (aim for 44)
- 18. Element +0 (67x26) -- small for a finger: 67x26 px (aim for 44)
- 19. Achievements 0 of 33, lifetime kills 0, achievement points 0 (275x21) -- small for a finger: 275x21 px (aim for 44)
- 20. Life Skills: Total level 10 (90x17) -- small for a finger: 90x17 px (aim for 44)
- 21. Titles: 0 unlocked (90x17) -- small for a finger: 90x17 px (aim for 44)
- 22. Homestead: Nothing ready (90x17) -- small for a finger: 90x17 px (aim for 44)
- 23. Pet: No pet (90x17) -- small for a finger: 90x17 px (aim for 44)
- 24. Party: No party (90x17) -- small for a finger: 90x17 px (aim for 44)
- 25. Points: All spent (90x17) -- small for a finger: 90x17 px (aim for 44)
- 26. Achievements: 0 of 33 (90x17) -- small for a finger: 90x17 px (aim for 44)
- 27. Equipment: 2 of 6 worn (90x17) -- small for a finger: 90x17 px (aim for 44)

### Bro: Combat stats (`landscape/39-dash-bro-combat.jpg`)

- 2. Gear 2/6 (36x14) -- small for a finger: 36x14 px (aim for 44)
- 3. Combat stats: details (175x29) -- small for a finger: 175x29 px (aim for 44)
- 7. Sword (64x22) -- small for a finger: 64x22 px (aim for 44)
- 8. Bow (64x22) -- small for a finger: 64x22 px (aim for 44)
- 9. Staff (64x22) -- small for a finger: 64x22 px (aim for 44)
- 10. Survival (68x22) -- small for a finger: 68x22 px (aim for 44)
- 11. Dmg 2 (67x26) -- small for a finger: 67x26 px (aim for 44)
- 12. DPS 4.1 (67x26) -- small for a finger: 67x26 px (aim for 44)
- 13. Speed 2.02 /s (67x26) -- small for a finger: 67x26 px (aim for 44)
- 14. Range 9.4 (67x26) -- small for a finger: 67x26 px (aim for 44)
- 15. Crit 1.0% (67x26) -- small for a finger: 67x26 px (aim for 44)
- 16. Crit dmg +0% (67x26) -- small for a finger: 67x26 px (aim for 44)
- 17. Special +0% (67x26) -- small for a finger: 67x26 px (aim for 44)
- 18. Element +0 (67x26) -- small for a finger: 67x26 px (aim for 44)
- 19. Achievements 0 of 33, lifetime kills 0, achievement points 0 (275x21) -- small for a finger: 275x21 px (aim for 44)
- 20. Life Skills: Total level 10 (90x17) -- small for a finger: 90x17 px (aim for 44)
- 21. Titles: 0 unlocked (90x17) -- small for a finger: 90x17 px (aim for 44)
- 22. Homestead: Nothing ready (90x17) -- small for a finger: 90x17 px (aim for 44)
- 23. Pet: No pet (90x17) -- small for a finger: 90x17 px (aim for 44)
- 24. Party: No party (90x17) -- small for a finger: 90x17 px (aim for 44)
- 25. Points: All spent (90x17) -- small for a finger: 90x17 px (aim for 44)
- 26. Achievements: 0 of 33 (90x17) -- small for a finger: 90x17 px (aim for 44)
- 27. Equipment: 2 of 6 worn (90x17) -- small for a finger: 90x17 px (aim for 44)

### Bro: the Bow's combat stats (`landscape/40-dash-bro-bow.jpg`)

- 2. Gear 2/6 (36x14) -- small for a finger: 36x14 px (aim for 44)
- 3. Combat stats: details (175x29) -- small for a finger: 175x29 px (aim for 44)
- 7. Sword (64x22) -- small for a finger: 64x22 px (aim for 44)
- 8. Bow (64x22) -- small for a finger: 64x22 px (aim for 44)
- 9. Staff (64x22) -- small for a finger: 64x22 px (aim for 44)
- 10. Survival (68x22) -- small for a finger: 68x22 px (aim for 44)
- 11. Dmg 2 (67x26) -- small for a finger: 67x26 px (aim for 44)
- 12. DPS 4.1 (67x26) -- small for a finger: 67x26 px (aim for 44)
- 13. Speed 2.02 /s (67x26) -- small for a finger: 67x26 px (aim for 44)
- 14. Range 9.4 (67x26) -- small for a finger: 67x26 px (aim for 44)
- 15. Crit 1.0% (67x26) -- small for a finger: 67x26 px (aim for 44)
- 16. Crit dmg +0% (67x26) -- small for a finger: 67x26 px (aim for 44)
- 17. Special +0% (67x26) -- small for a finger: 67x26 px (aim for 44)
- 18. Element +0 (67x26) -- small for a finger: 67x26 px (aim for 44)
- 19. Achievements 0 of 33, lifetime kills 0, achievement points 0 (275x21) -- small for a finger: 275x21 px (aim for 44)
- 20. Life Skills: Total level 10 (90x17) -- small for a finger: 90x17 px (aim for 44)
- 21. Titles: 0 unlocked (90x17) -- small for a finger: 90x17 px (aim for 44)
- 22. Homestead: Nothing ready (90x17) -- small for a finger: 90x17 px (aim for 44)
- 23. Pet: No pet (90x17) -- small for a finger: 90x17 px (aim for 44)
- 24. Party: No party (90x17) -- small for a finger: 90x17 px (aim for 44)
- 25. Points: All spent (90x17) -- small for a finger: 90x17 px (aim for 44)
- 26. Achievements: 0 of 33 (90x17) -- small for a finger: 90x17 px (aim for 44)
- 27. Equipment: 2 of 6 worn (90x17) -- small for a finger: 90x17 px (aim for 44)

### Bro: Equipment (a window, reached by name) (`landscape/42-dash-bro-equipment.jpg`)

- 2. Close Equipment (44x28) -- small for a finger: 44x28 px (aim for 44)
- 5. HP 50 of 50: what it is made of (642x22) -- small for a finger: 642x22 px (aim for 44)
- 6. EN 100 of 100: what it is made of (642x22) -- small for a finger: 642x22 px (aim for 44)

### Bro: Points in the dashboard (`landscape/43-dash-bro-points.jpg`)

- 2. Close (28x32) -- small for a finger: 28x32 px (aim for 44)

### Bro: a life skill in detail (`landscape/49-dash-bro-skill-detail.jpg`)

- 3. ‹ All skills (53x25) -- small for a finger: drawn 53x25, touch area 95x25 px (aim for 44)

### Codex: a monster (`landscape/51-dash-codex-monster.jpg`)

- 8. Open its full page: what it does, its fight, where it lives  (48x26) -- small for a finger: 48x26 px (aim for 44)

### More (`landscape/55-dash-more.jpg`)

- 2. Daily spin (163x22) -- small for a finger: 163x22 px (aim for 44)
- 3. Achievements (247x22) -- small for a finger: 247x22 px (aim for 44)
- 4. Homestead (247x22) -- small for a finger: 247x22 px (aim for 44)
- 5. Notifications (163x22) -- small for a finger: 163x22 px (aim for 44)
- 6. Map (163x22) -- small for a finger: 163x22 px (aim for 44)
- 7. Social (163x22) -- small for a finger: 163x22 px (aim for 44)
- 8. Party (163x22) -- small for a finger: 163x22 px (aim for 44)
- 9. Guild (163x22) -- small for a finger: 163x22 px (aim for 44)
- 10. Pets (163x22) -- small for a finger: 163x22 px (aim for 44)
- 11. Journey (163x22) -- small for a finger: 163x22 px (aim for 44)
- 12. Settings (163x22) -- small for a finger: 163x22 px (aim for 44)
- 13. Account (163x22) -- small for a finger: 163x22 px (aim for 44)
- 14. Feedback (163x22) -- small for a finger: 163x22 px (aim for 44)
- 15. About (163x22) -- small for a finger: 163x22 px (aim for 44)

### Sideways, the band open: the two side panels (`landscape/64-side-panels.jpg`)

- 1. Filter: All Items (150x26) -- small for a finger: 150x26 px (aim for 44)
- 2. 2,550 coins (28x26) -- small for a finger: 28x26 px (aim for 44)
- 30. Info (56x18) -- small for a finger: 56x18 px (aim for 44)
- 31. Skills (56x18) -- small for a finger: 56x18 px (aim for 44)
- 32. Sword, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 33. Bow, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 34. Staff, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)

### The one Bro tab: Info (`landscape/66-one-bro.jpg`)

- 8. Filter: All Items (150x26) -- small for a finger: 150x26 px (aim for 44)
- 9. 2,550 coins (28x26) -- small for a finger: 28x26 px (aim for 44)
- 30. Info (56x18) -- small for a finger: 56x18 px (aim for 44)
- 31. Skills (56x18) -- small for a finger: 56x18 px (aim for 44)
- 32. Sword, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 33. Bow, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 34. Staff, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)

### The one Bro tab: Skills (`landscape/67-one-bro-skills.jpg`)

- 8. Filter: All Items (150x26) -- small for a finger: 150x26 px (aim for 44)
- 9. 2,550 coins (28x26) -- small for a finger: 28x26 px (aim for 44)
- 30. Info (56x18) -- small for a finger: 56x18 px (aim for 44)
- 31. Skills (56x18) -- small for a finger: 56x18 px (aim for 44)

### The one Bro tab: Character (`landscape/68-one-bro-character.jpg`)

- 8. Filter: All Items (150x26) -- small for a finger: 150x26 px (aim for 44)
- 9. 2,550 coins (28x26) -- small for a finger: 28x26 px (aim for 44)
- 30. Info (56x18) -- small for a finger: 56x18 px (aim for 44)
- 31. Skills (56x18) -- small for a finger: 56x18 px (aim for 44)
- 32. Back (28x24) -- small for a finger: 28x24 px (aim for 44)
- 33. Points › (116x26) -- small for a finger: 116x26 px (aim for 44)

### The one Bro tab: worn slots filled green (`landscape/69-one-bro-worn.jpg`)

- 8. Filter: All Items (150x26) -- small for a finger: 150x26 px (aim for 44)
- 9. 2,550 coins (28x26) -- small for a finger: 28x26 px (aim for 44)
- 30. Info (56x18) -- small for a finger: 56x18 px (aim for 44)
- 31. Skills (56x18) -- small for a finger: 56x18 px (aim for 44)
- 32. Sword, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 33. Bow, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 34. Staff, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)

### Ranks and your place (`landscape/73-og-ranks-drum.jpg`)

- 2. All Ranks (97x21) -- small for a finger: 97x21 px (aim for 44)

### All Ranks (`landscape/74-og-ranks-dir.jpg`)

- 2. Core (199x21) -- small for a finger: 199x21 px (aim for 44)
- 3. Fun (199x21) -- small for a finger: 199x21 px (aim for 44)
- 4. Stats (199x21) -- small for a finger: 199x21 px (aim for 44)
- 5. Skills (199x21) -- small for a finger: drawn 199x21, touch area 199x24 px (aim for 44)
- 6. Close (26x21) -- small for a finger: 26x21 px (aim for 44)
- 7. Mining (164x20) -- small for a finger: 164x20 px (aim for 44)
- 8. Woodcutting (164x20) -- small for a finger: 164x20 px (aim for 44)
- 9. Fishing (164x20) -- small for a finger: 164x20 px (aim for 44)
- 10. Farming (164x20) -- small for a finger: 164x20 px (aim for 44)
- 11. Cooking (164x20) -- small for a finger: 164x20 px (aim for 44)
- 12. Blacksmithing (164x20) -- small for a finger: 164x20 px (aim for 44)
- 13. Woodworking (164x20) -- small for a finger: 164x20 px (aim for 44)
- 14. Gem Cutting (164x20) -- small for a finger: 164x20 px (aim for 44)
- 15. Trapping (164x20) -- small for a finger: 164x20 px (aim for 44)
- 16. Enchanting (164x20) -- small for a finger: 164x20 px (aim for 44)

### Bag (`landscape/136-dash-bag.jpg`)

- 8. Filter: All Items (150x26) -- small for a finger: 150x26 px (aim for 44)
- 9. 2,550 coins (28x26) -- small for a finger: 28x26 px (aim for 44)
- 30. Info (56x18) -- small for a finger: 56x18 px (aim for 44)
- 31. Skills (56x18) -- small for a finger: 56x18 px (aim for 44)
- 32. Sword, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 33. Bow, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 34. Staff, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)

### An item card (`landscape/137-item-card.jpg`)

- 4. field: 0 (84x36) -- cut off at the bottom edge of the screen

### The Gear tab (`landscape/138-gear-tab.jpg`)

- 8. Filter: All Items (150x26) -- small for a finger: 150x26 px (aim for 44)
- 9. 2,550 coins (28x26) -- small for a finger: 28x26 px (aim for 44)
- 30. Info (56x18) -- small for a finger: 56x18 px (aim for 44)
- 31. Skills (56x18) -- small for a finger: 56x18 px (aim for 44)
- 32. Sword, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 33. Bow, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 34. Staff, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)

### Gear tab: a slot tapped (`landscape/139-gear-slot-selected.jpg`)

- 1. Minimize dashboard (56x40) -- covered by button.bt-chisel.bt-chisel--chip[data-gear-card-close] "Close the details"
- 2. Bro (126x40) -- covered by div "Sword Empty"
- 3. Points (124x40) -- covered by div[data-gear-info] "No sword yet. Pick one from yo"
- 4. Quests (124x40) -- covered by div[data-gear-info] "No sword yet. Pick one from yo"
- 5. Leaderboards (124x40) -- covered by div[data-gear-info] "No sword yet. Pick one from yo"
- 6. Codex (124x40) -- covered by div[data-gear-info] "No sword yet. Pick one from yo"
- 7. More (124x40) -- covered by div[data-gear-info] "No sword yet. Pick one from yo"
- 8. Filter: Swords (150x26) -- small for a finger: 150x26 px (aim for 44)
- 9. Clear the filter (26x26) -- small for a finger: 26x26 px (aim for 44)
- 10. 2,550 coins (28x26) -- small for a finger: 28x26 px (aim for 44)
- 24. Info (56x18) -- small for a finger: 56x18 px (aim for 44)
- 25. Skills (56x18) -- small for a finger: 56x18 px (aim for 44)
- 26. Sword, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 27. Bow, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 28. Staff, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)

### Gear tab: a bag weapon compared (`landscape/140-gear-compare.jpg`)

- 1. Minimize dashboard (56x40) -- covered by button.bt-chisel.bt-chisel--chip[data-gear-card-close] "Close the details"
- 2. Bro (126x40) -- covered by div[data-gear-name=Copper Greatswor] "Copper Greatsword"
- 3. Points (124x40) -- covered by span "Damage"
- 4. Quests (124x40) -- covered by span "→ 4.6"
- 5. Leaderboards (124x40) -- covered by span "→ 1.7/s"
- 6. Codex (124x40) -- covered by div[data-gear-stats=bag] "Copper Greatsword ★ Damage 0 →"
- 7. More (124x40) -- covered by button[data-gear-act=equip] "Equip"
- 8. Filter: Swords (150x26) -- small for a finger: 150x26 px (aim for 44)
- 9. Clear the filter (26x26) -- small for a finger: 26x26 px (aim for 44)
- 10. 2,550 coins (28x26) -- small for a finger: 28x26 px (aim for 44)
- 24. Info (56x18) -- small for a finger: 56x18 px (aim for 44)
- 25. Skills (56x18) -- small for a finger: 56x18 px (aim for 44)
- 26. Sword, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 27. Bow, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 28. Staff, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)

### Gear tab: the card's "⋯" open (`landscape/141-gear-more.jpg`)

- 1. Minimize dashboard (56x40) -- covered by button.bt-chisel.bt-chisel--chip[data-gear-card-close] "Close the details"
- 2. Bro (126x40) -- covered by button[data-gear-act=drop] "Drop"
- 3. Points (124x40) -- covered by button[data-gear-act=drop] "Drop"
- 4. Quests (124x40) -- covered by button[data-gear-act=drop] "Drop"
- 5. Leaderboards (124x40) -- covered by button[data-gear-act=lock] "Pin"
- 6. Codex (124x40) -- covered by button[data-gear-act=lock] "Pin"
- 7. More (124x40) -- covered by button[data-gear-act=lock] "Pin"
- 8. Filter: All Items (150x26) -- small for a finger: 150x26 px (aim for 44)
- 9. 2,550 coins (28x26) -- small for a finger: 28x26 px (aim for 44)
- 30. Info (56x18) -- small for a finger: 56x18 px (aim for 44)
- 31. Skills (56x18) -- small for a finger: 56x18 px (aim for 44)
- 32. Sword, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 33. Bow, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 34. Staff, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 37. More actions (30x34) -- covered by button[data-gear-act=lock] "Pin"; small for a finger: 30x34 px (aim for 44)
- 38. Close (24x22) -- covered by button.bt-chisel.bt-chisel--chip[data-gear-card-close] "Close the details"; small for a finger: 24x22 px (aim for 44)
- 39. Drop (401x22) -- small for a finger: 401x22 px (aim for 44)
- 40. Pin (401x22) -- small for a finger: 401x22 px (aim for 44)

### Gear tab: a material picked (`landscape/142-gear-material.jpg`)

- 1. Minimize dashboard (56x40) -- covered by button.bt-chisel.bt-chisel--chip[data-gear-card-close] "Close the details"
- 2. Bro (126x40) -- covered by div "Slime Remains ★ Qty 4"
- 3. Points (124x40) -- covered by div[data-gear-stats=bag] "Slime Remains ★ Qty 4"
- 4. Quests (124x40) -- covered by div[data-gear-stats=bag] "Slime Remains ★ Qty 4"
- 5. Leaderboards (124x40) -- covered by div[data-gear-stats=bag] "Slime Remains ★ Qty 4"
- 6. Codex (124x40) -- covered by div[data-gear-stats=bag] "Slime Remains ★ Qty 4"
- 7. More (124x40) -- covered by span in div[data-gear-foot] "⋯"
- 8. Filter: All Items (150x26) -- small for a finger: 150x26 px (aim for 44)
- 9. 2,550 coins (28x26) -- small for a finger: 28x26 px (aim for 44)
- 30. Info (56x18) -- small for a finger: 56x18 px (aim for 44)
- 31. Skills (56x18) -- small for a finger: 56x18 px (aim for 44)
- 32. Sword, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 33. Bow, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 34. Staff, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 37. More actions (30x34) -- small for a finger: 30x34 px (aim for 44)

### Gear tab: the filter menu (`landscape/143-gear-filter-open.jpg`)

- 8. Filter: All Items (150x26) -- small for a finger: 150x26 px (aim for 44)
- 9. 2,550 coins (28x26) -- small for a finger: 28x26 px (aim for 44)
- 10. Test Staff (40x40) -- covered by span "All items"
- 11. Test Bow (40x40) -- covered by span "All items"
- 12. Test Great Sword (40x40) -- covered by span "All items"
- 13. Copper Great Sword (40x40) -- covered by span "All items"
- 14. slime-remnants (40x40) -- covered by span "All items"
- 15. Pine Shield (40x40) -- covered by span "All items"
- 16. Iron Greaves (40x40) -- covered by span "All items"
- 17. Copper Greaves (40x40) -- covered by span "All items"
- 18. Iron Torso (40x40) -- covered by b "18"
- 19. Close the filter menu (24x20) -- small for a finger: 24x20 px (aim for 44)
- 20. All items 18 (370x21) -- small for a finger: 370x21 px (aim for 44)
- 32. Info (56x18) -- small for a finger: 56x18 px (aim for 44)
- 33. Skills (56x18) -- small for a finger: 56x18 px (aim for 44)
- 34. Sword, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 35. Bow, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 36. Staff, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)

### Gear tab: a filter with nothing in it (`landscape/144-gear-filter-empty.jpg`)

- 8. Filter: Potions (150x26) -- partly covered by span "No potions in your bag"; small for a finger: 150x26 px (aim for 44)
- 9. Clear the filter (26x26) -- small for a finger: 26x26 px (aim for 44)
- 10. 2,550 coins (28x26) -- small for a finger: 28x26 px (aim for 44)
- 23. Info (56x18) -- small for a finger: 56x18 px (aim for 44)
- 24. Skills (56x18) -- small for a finger: 56x18 px (aim for 44)
- 25. Sword, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 26. Bow, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 27. Staff, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)

### A fish weighed (the weigh-in card) (`landscape/145-fish-weigh.jpg`)

- 30. Info (56x18) -- small for a finger: 56x18 px (aim for 44)
- 31. Skills (56x18) -- small for a finger: 56x18 px (aim for 44)
- 32. Sword, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 33. Bow, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 34. Staff, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)

### Leaderboards: Biggest fish (`landscape/146-fish-board.jpg`)

- 2. Show the next fish (119x17) -- small for a finger: 119x17 px (aim for 44)
- 3. All Ranks (97x21) -- small for a finger: 97x21 px (aim for 44)

### A mystery piece in the bag (`landscape/147-bag-unrevealed.jpg`)

- 1. Minimize dashboard (56x40) -- covered by button.bt-chisel.bt-chisel--chip[data-gear-card-close] "Close the details"
- 2. Bro (126x40) -- covered by div "Iron Torso Rare or better"
- 3. Points (124x40) -- covered by div[data-gear-stats=bag] "? Iron Torso Rare or better"
- 4. Quests (124x40) -- covered by div[data-gear-stats=bag] "? Iron Torso Rare or better"
- 5. Leaderboards (124x40) -- covered by div[data-gear-stats=bag] "? Iron Torso Rare or better"
- 6. Codex (124x40) -- covered by div[data-gear-stats=bag] "? Iron Torso Rare or better"
- 7. More (124x40) -- covered by button[data-gear-act=reveal] "Reveal"
- 8. Filter: All Items (150x26) -- small for a finger: 150x26 px (aim for 44)
- 9. 2,550 coins (28x26) -- small for a finger: 28x26 px (aim for 44)
- 30. Info (56x18) -- small for a finger: 56x18 px (aim for 44)
- 31. Skills (56x18) -- small for a finger: 56x18 px (aim for 44)
- 32. Sword, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 33. Bow, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 34. Staff, level 1: its stats and points (38x30) -- small for a finger: 38x30 px (aim for 44)
- 38. More actions (30x34) -- small for a finger: 30x34 px (aim for 44)

### Diego's shop (`landscape/174-shop-diego.jpg`)

- 8. Filter: All Items (150x26) -- small for a finger: 150x26 px (aim for 44)
- 9. 2,550 coins (28x26) -- small for a finger: 28x26 px (aim for 44)
- 32. Info (56x18) -- small for a finger: 56x18 px (aim for 44)
- 33. Skills (56x18) -- small for a finger: 56x18 px (aim for 44)

### World map, your pins (`landscape/177-world-map-pin.jpg`)

- 9. Zoom in (46x46) -- covered by button[data-world-map-unpin=red] "Remove red"

### World map, replace which pin? (`landscape/178-map-pin-replace.jpg`)

- 9. Zoom in (46x46) -- covered by button[data-world-map-unpin=red] "Remove red"
- 10. Zoom out (46x46) -- covered by button[data-pin-replace-x] "Cancel"
- 11. Back to you (46x46) -- covered by div[data-pin-replace] "Replace which pin?"
- 18. Key (46x36) -- covered by div[data-pin-replace] "Replace which pin?"

### You reached a pin (`landscape/179-map-pin-arrive.jpg`)

- 1. Reviewer, level 1: open Bro (384x132) -- covered by button[data-pin-ask-remove] "Remove"

### Remove a pin (from the minimap) (`landscape/180-map-pin-remove.jpg`)

- 1. Reviewer, level 1: open Bro (384x132) -- covered by button[data-pin-ask-remove] "Remove"

### Chat (`landscape/181-chat.jpg`)

- 1. Reviewer, level 1: open Bro (384x132) -- covered by textarea[data-chat-input]
- 15. Alerts: 4 new (40x40) -- covered by button[data-chat-mic=idle] "Speak your message"

### Player list (`landscape/182-player-list.jpg`)

- 1. Reviewer, level 1: open Bro (384x132) -- covered by button.bt-inspect-close[data-esc] "Close"

### Another player's card (`landscape/183-player-card.jpg`)

- 5. Add friend (118x61) -- partly covered by button[data-farm-step=dig] "Dig"

### A tap on a player in No man's land (`landscape/185-nml-ask-tap.jpg`)

- 1. Reviewer, level 1: open Bro (384x132) -- covered by button[data-nml-ask-attack] "Attack"
- 21. No man's land 1: players can attack you here. Tap for what i (126x29) -- small for a finger: 126x29 px (aim for 44)

### In a party: the chip (`landscape/186-party-hud.jpg`)

- 2. Hide party (28x28) -- small for a finger: 28x28 px (aim for 44)

### In a party: the list opened (`landscape/187-party-hud-open.jpg`)

- 2. Leave party (24x24) -- small for a finger: 24x24 px (aim for 44)
- 3. Kick (24x24) -- small for a finger: 24x24 px (aim for 44)
- 4. Kick (24x24) -- small for a finger: 24x24 px (aim for 44)
- 5. Kick (24x24) -- small for a finger: 24x24 px (aim for 44)
- 6. Hide party (28x28) -- small for a finger: 28x28 px (aim for 44)

### A trade request (`landscape/189-trade-request.jpg`)

- 4. Dig (73x38) -- covered by button[data-ui-review-n=2] "Decline"

### A monster you locked on (`landscape/196-lock-reticle.jpg`)

- 16. No man's land 3: players can attack you here. Tap for what i (126x29) -- small for a finger: 126x29 px (aim for 44)

### The controller: one shell on the band, every control in its well (`landscape/197-pad-controller.jpg`)

- 16. No man's land 3: players can attack you here. Tap for what i (126x29) -- small for a finger: 126x29 px (aim for 44)

### The two buttons, nothing in sight (`landscape/198-two-buttons.jpg`)

- 17. No man's land 3: players can attack you here. Tap for what i (126x29) -- small for a finger: 126x29 px (aim for 44)

### The two buttons, a monster in sight (`landscape/199-two-buttons-sighted.jpg`)

- 17. No man's land 3: players can attack you here. Tap for what i (126x29) -- small for a finger: 126x29 px (aim for 44)

### The two buttons, a monster in reach (`landscape/200-two-buttons-reach.jpg`)

- 16. No man's land 3: players can attack you here. Tap for what i (126x29) -- small for a finger: 126x29 px (aim for 44)

### The two buttons, Attack held: the ring filling (`landscape/201-two-buttons-hold.jpg`)

- 17. No man's land 3: players can attack you here. Tap for what i (126x29) -- small for a finger: 126x29 px (aim for 44)

Screens not captured in this view:

- Bro: Progress: nothing to press at [data-bro-progress]
- Codex: an item and its sources: nothing to press at [data-cx-chip-pager] button:last-of-type
- Sideways, the band open: a bag item picked: no item bar (a narrow phone, or ?sidepanels=0)
- The one Bro tab: ATK lit: nothing to press at button[data-stat-badge="atk"]
