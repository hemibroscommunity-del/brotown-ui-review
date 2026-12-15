# BroTown UI review: problems found automatically

Made 2026-12-15 14:31 UTC from game version 2.3.7260 (ac573a2).

Each line is a control (button, tab, link, field) on one screen, with what the audit found:

- **cut off**: part of it lies past the edge of the screen (or the game's column on a computer)
- **covered**: the middle of it is under something else, so a tap or click there reaches that instead
- **small**: under 32 CSS px on a touch screen (44 px is Apple's guideline; "under the 44 px touch guide" is noted separately)
- **words cut off**: its label runs past its own edge
- **drawn over**: another control is drawn on top of it -- it lets the press through, but it hides part of this one

Some of these are known and on purpose: DESIGN-NOTES.md says why each screen is the way it is.

## Computer (mouse and keyboard)

### Character creator (`desktop/02-creator.jpg`)

- 1. field: Type a name (202x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: Bro type tab (`desktop/03-creator-tab-species.jpg`)

- 1. field: Type a name (202x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: hair tab (`desktop/04-creator-tab-hair.jpg`)

- 1. field: Type a name (202x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: hat tab (`desktop/05-creator-tab-hat.jpg`)

- 1. field: Type a name (202x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: skin tab (`desktop/06-creator-tab-skin.jpg`)

- 1. field: Type a name (202x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: eyes tab (`desktop/07-creator-tab-eyes.jpg`)

- 1. field: Type a name (202x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: eyewear tab (`desktop/08-creator-tab-eyewear.jpg`)

- 1. field: Type a name (202x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: beard tab (`desktop/09-creator-tab-beard.jpg`)

- 1. field: Type a name (202x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: shirt tab (`desktop/10-creator-tab-shirt.jpg`)

- 1. field: Type a name (202x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: pants tab (`desktop/11-creator-tab-pants.jpg`)

- 1. field: Type a name (202x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: shoes tab (`desktop/12-creator-tab-shoes.jpg`)

- 1. field: Type a name (202x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: the drawing editor (`desktop/13-creator-paint.jpg`)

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
- 24. Fair (54x54) -- covered by div.bt-paint-note "Draw on the chest or the arms."
- 25. Sand (54x54) -- covered by div.bt-paint "TATTOOS Front • Chest + Arms C"
- 26. Honey (54x54) -- covered by div.bt-paint "TATTOOS Front • Chest + Arms C"
- 27. Tan (54x54) -- covered by div.bt-paint "TATTOOS Front • Chest + Arms C"
- 28. Olive (54x54) -- covered by div.bt-paint "TATTOOS Front • Chest + Arms C"
- 29. Brown (54x54) -- covered by div.bt-modal-scrim "Draw your tattoo"
- 31. Ebony (54x54) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 32. Monkey Brown (54x54) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 33. Purple (54x54) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 34. Yellow (54x54) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 35. Red (54x54) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 36. Orange (54x54) -- covered by div.bt-modal-scrim "Draw your tattoo"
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
- 56. Colour 12, and open the editor (29x29) -- covered by button.bt-cc-tab "Nothing to redo"
- 57. Colour 13, and open the editor (29x29) -- covered by button.bt-cc-tab "Nothing to redo"
- 58. Colour 14, and open the editor (29x29) -- covered by button.bt-cc-tab "Nothing to redo"
- 59. Colour 15, and open the editor (29x29) -- covered by button.bt-cc-tab "Erase the whole tattoo"
- 60. Brush 1 wide, and open the editor (137x34) -- covered by div.bt-modal-scrim "Draw your tattoo"
- 61. Brush 2 wide, and open the editor (137x34) -- covered by div.bt-modal-scrim "Draw your tattoo"
- 62. Brush 3 wide, and open the editor (137x34) -- partly covered by div.bt-modal-scrim "Draw your tattoo"

### Creator: two designs on the pants (`desktop/14-creator-paint-designs.jpg`)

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
- 42. Colour 12, and open the editor (29x29) -- covered by button.bt-cc-tab "Nothing to redo"
- 43. Colour 13, and open the editor (29x29) -- covered by button.bt-cc-tab "Nothing to redo"
- 44. Colour 14, and open the editor (29x29) -- covered by button.bt-cc-tab "Nothing to redo"
- 45. Colour 15, and open the editor (29x29) -- covered by button.bt-cc-tab "Erase the whole pants"
- 46. Brush 1 wide, and open the editor (137x34) -- covered by div.bt-modal-scrim "Draw your pants"
- 47. Brush 2 wide, and open the editor (137x34) -- covered by div.bt-modal-scrim "Draw your pants"
- 48. Brush 3 wide, and open the editor (137x34) -- partly covered by div.bt-modal-scrim "Draw your pants"

### Bro: the Overview (`desktop/38-dash-bro.jpg`)

- 8. No title. Choose one (56x14) -- small for a mouse: 56x14 px

### Bro: Combat stats (`desktop/39-dash-bro-combat.jpg`)

- 8. No title. Choose one (56x14) -- small for a mouse: 56x14 px

### Bro: the Bow's combat stats (`desktop/40-dash-bro-bow.jpg`)

- 8. No title. Choose one (56x14) -- small for a mouse: 56x14 px

### Bro: Progress (`desktop/41-dash-bro-progress.jpg`)

- 8. No title. Choose one (56x14) -- small for a mouse: 56x14 px

### Gear tab: the card's "⋯" open (`desktop/141-gear-more.jpg`)

- 26. Close the details (36x36) -- covered by button[data-esc] "Close"
- 27. More actions (40x32) -- covered by div[data-gear-more-menu] "MORE ✕ Drop Pin"

### Gear tab: the filter menu (`desktop/143-gear-filter-open.jpg`)

- 17. Test Staff (44x44) -- covered by span "All items"
- 18. Test Bow (44x44) -- covered by span "All items"
- 19. Test Great Sword (44x44) -- covered by button[data-gear-filter-row=all] "All items 18"
- 20. Copper Great Sword (44x44) -- covered by span "Armour"
- 21. slime-remnants (44x44) -- covered by span "Armour"
- 22. Pine Shield (44x44) -- covered by button[data-gear-group=armour] "Armour 5 ›"
- 23. Iron Greaves (44x44) -- covered by button[data-gear-group=supplies] "Supplies 5 ›"
- 24. Copper Greaves (44x44) -- covered by button[data-gear-group=supplies] "Supplies 5 ›"
- 25. Iron Torso (44x44) -- covered by button[data-gear-group=supplies] "Supplies 5 ›"

### A plot of yours in town, just dug (`desktop/151-town-plot-mine.jpg`)

- 5. Switch to Pine Staff (40x40) -- partly covered by button[data-farm-step=plant] "Plant Carrot"

### Diego's shop (`desktop/174-shop-diego.jpg`)

- 2. Dig (73x38) -- covered by div[data-shop-deal] "Click his shelf to buy · click"
- 3. Switch to Fists (40x40) -- covered by div "Click his shelf to buy · click"
- 4. Weapon in hand: Pine Bow (40x40) -- covered by div "Click his shelf to buy · click"
- 5. Switch to Pine Staff (40x40) -- covered by div "Click his shelf to buy · click"

### A trade request (`desktop/189-trade-request.jpg`)

- 4. Dig (73x38) -- covered by button[data-ui-review-n=2] "Decline"

Screens not captured in this view:

- The one Bro tab: ATK lit: nothing to press at button[data-stat-badge="atk"]
