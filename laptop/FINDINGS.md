# BroTown UI review: problems found automatically

Made 2026-12-15 14:52 UTC from game version 2.3.7260 (ac573a2).

Each line is a control (button, tab, link, field) on one screen, with what the audit found:

- **cut off**: part of it lies past the edge of the screen (or the game's column on a computer)
- **covered**: the middle of it is under something else, so a tap or click there reaches that instead
- **small**: under 32 CSS px on a touch screen (44 px is Apple's guideline; "under the 44 px touch guide" is noted separately)
- **words cut off**: its label runs past its own edge
- **drawn over**: another control is drawn on top of it -- it lets the press through, but it hides part of this one

Some of these are known and on purpose: DESIGN-NOTES.md says why each screen is the way it is.

## Laptop (a short computer window)

### Character creator (`laptop/02-creator.jpg`)

- 1. field: Type a name (172x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: Bro type tab (`laptop/03-creator-tab-species.jpg`)

- 1. field: Type a name (172x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: hair tab (`laptop/04-creator-tab-hair.jpg`)

- 1. field: Type a name (172x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: hat tab (`laptop/05-creator-tab-hat.jpg`)

- 1. field: Type a name (172x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: skin tab (`laptop/06-creator-tab-skin.jpg`)

- 1. field: Type a name (172x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: eyes tab (`laptop/07-creator-tab-eyes.jpg`)

- 1. field: Type a name (172x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: eyewear tab (`laptop/08-creator-tab-eyewear.jpg`)

- 1. field: Type a name (172x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: beard tab (`laptop/09-creator-tab-beard.jpg`)

- 1. field: Type a name (172x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: shirt tab (`laptop/10-creator-tab-shirt.jpg`)

- 1. field: Type a name (172x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: pants tab (`laptop/11-creator-tab-pants.jpg`)

- 1. field: Type a name (172x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: shoes tab (`laptop/12-creator-tab-shoes.jpg`)

- 1. field: Type a name (172x56) -- partly covered by button.bt-cc-btn "Generate a random name"

### Creator: the drawing editor (`laptop/13-creator-paint.jpg`)

- 1. field: Type a name (172x56) -- covered by div.bt-modal-scrim "Draw your tattoo"
- 2. Generate a random name (50x50) -- covered by button.bt-paint-tool.bt-paint-tool--on "Draw freehand"
- 3. Randomize Bro (172x48) -- covered by div.bt-modal-scrim "Draw your tattoo"
- 4. Back to the look you started with (172x48) -- covered by div.bt-modal-scrim "Draw your tattoo"
- 5. Enter BroTown (184x56) -- covered by div.bt-modal-scrim "Draw your tattoo"
- 6. Back to the main menu (30x34) -- covered by div.bt-modal-scrim "Draw your tattoo"
- 7. Bro type (369x68) -- covered by canvas.bt-bodyink-cv "Your character — draw straight"
- 8. Hair (120x69) -- covered by canvas.bt-bodyink-cv "Your character — draw straight"
- 9. Hats (120x69) -- covered by canvas.bt-bodyink-cv "Your character — draw straight"
- 10. Skin (120x69) -- partly covered by div.bt-paint "TATTOOS Front • Chest + Arms C"
- 11. Eyes (120x69) -- covered by canvas.bt-bodyink-cv "Your character — draw straight"
- 12. Eyewear (120x69) -- covered by canvas.bt-bodyink-cv "Your character — draw straight"
- 13. Beard (120x69) -- partly covered by div.bt-paint "TATTOOS Front • Chest + Arms C"
- 14. Shirt (120x69) -- covered by button.bt-paint-size "Drag to move the view"
- 15. Pants (120x69) -- covered by button.bt-paint-size "Zoom in"
- 16. Shoes (120x69) -- partly covered by div.bt-paint "TATTOOS Front • Chest + Arms C"
- 17. Original color (46x46) -- covered by div.bt-paint-note "Draw on the chest or the arms."
- 18. Alabaster (46x46) -- covered by div.bt-paint "TATTOOS Front • Chest + Arms C"
- 19. Porcelain (46x46) -- covered by div.bt-paint "TATTOOS Front • Chest + Arms C"
- 20. Ivory (46x46) -- covered by div.bt-paint "TATTOOS Front • Chest + Arms C"
- 21. Alien Cyan (46x46) -- covered by div.bt-paint "TATTOOS Front • Chest + Arms C"
- 22. Rosy (46x46) -- covered by div.bt-modal-scrim "Draw your tattoo"
- 24. Fair (46x46) -- covered by span.bt-paint-tool-label "Box"
- 25. Sand (46x46) -- covered by span.bt-paint-tool-label "Circle"
- 26. Honey (46x46) -- covered by button.bt-paint-tool "Click an area to flood it — wi"
- 27. Tan (46x46) -- covered by span.bt-paint-tool-label "Letters"
- 28. Olive (46x46) -- covered by span.bt-paint-tool-label "Select"
- 29. Brown (46x46) -- covered by div.bt-modal-scrim "Draw your tattoo"
- 31. Ebony (46x46) -- covered by button.bt-paint-size "Brush 2 wide"
- 32. Monkey Brown (46x46) -- covered by button.bt-paint-size "Brush 2 wide"
- 33. Purple (46x46) -- covered by button.bt-paint-size "Brush 3 wide"
- 34. Yellow (46x46) -- covered by button.bt-paint-size "Brush 3 wide"
- 35. Red (46x46) -- covered by button.bt-paint-size.bt-paint-mirror "Mirror: paint both halves at o"
- 36. Orange (46x46) -- covered by div.bt-modal-scrim "Draw your tattoo"
- 38. Tattoo your body or face (367x98) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 39. Eraser, and open the editor (29x29) -- covered by button "Colour 10"
- 40. Colour 1, and open the editor (29x29) -- covered by button "Colour 11"
- 41. Colour 2, and open the editor (29x29) -- covered by button "Colour 12"
- 42. Colour 3, and open the editor (29x29) -- covered by div.bt-paint-pal
- 43. Colour 4, and open the editor (29x29) -- covered by button "Colour 13"
- 44. Colour 5, and open the editor (29x29) -- covered by button "Colour 14"
- 45. Colour 6, and open the editor (29x29) -- covered by button "Colour 15"
- 46. Colour 7, and open the editor (29x29) -- covered by div.bt-paint "TATTOOS Front • Chest + Arms C"
- 49. Colour 10, and open the editor (29x29) -- covered by button.bt-cc-tab "Nothing to redo"
- 50. Colour 11, and open the editor (29x29) -- covered by button.bt-cc-tab "Nothing to redo"
- 51. Colour 12, and open the editor (29x29) -- covered by button.bt-cc-tab "Erase the whole tattoo"
- 52. Colour 13, and open the editor (29x29) -- covered by button.bt-cc-tab "Erase the whole tattoo"
- 53. Colour 14, and open the editor (29x29) -- covered by button.bt-cc-tab "Erase the whole tattoo"
- 54. Colour 15, and open the editor (29x29) -- covered by button.bt-cc-tab.bt-cc-tab--on "Done"
- 55. Brush 1 wide, and open the editor (114x34) -- covered by div.bt-paint "TATTOOS Front • Chest + Arms C"
- 56. Brush 2 wide, and open the editor (114x34) -- covered by div.bt-paint "TATTOOS Front • Chest + Arms C"
- 57. Brush 3 wide, and open the editor (114x34) -- partly covered by div.bt-paint "TATTOOS Front • Chest + Arms C"
- 59. Edit Chest + Arms (front) (61x56) -- partly covered by button.bt-zone-flip[data-zone-flip=front] "Turn round to the back"

### Creator: two designs on the pants (`laptop/14-creator-paint-designs.jpg`)

- 1. field: Type a name (172x56) -- covered by div.bt-modal-scrim "Draw your pants"
- 2. Generate a random name (50x50) -- covered by svg.bt-paint-tool-icon
- 3. Randomize Bro (172x48) -- covered by div.bt-modal-scrim "Draw your pants"
- 4. Back to the look you started with (172x48) -- covered by div.bt-modal-scrim "Draw your pants"
- 5. Enter BroTown (184x56) -- covered by div.bt-modal-scrim "Draw your pants"
- 6. Back to the main menu (30x34) -- covered by div.bt-modal-scrim "Draw your pants"
- 7. Bro type (369x68) -- covered by div.bt-paint "PANTS DESIGN Pattern Drawing F"
- 8. Hair (120x69) -- covered by canvas.bt-bodyink-cv "Your character — draw straight"
- 9. Hats (120x69) -- covered by canvas.bt-bodyink-cv "Your character — draw straight"
- 10. Skin (120x69) -- partly covered by div.bt-paint "PANTS DESIGN Pattern Drawing F"
- 11. Eyes (120x69) -- covered by canvas.bt-bodyink-cv "Your character — draw straight"
- 12. Eyewear (120x69) -- covered by canvas.bt-bodyink-cv "Your character — draw straight"
- 13. Beard (120x69) -- partly covered by div.bt-paint "PANTS DESIGN Pattern Drawing F"
- 14. Shirt (120x69) -- covered by div.bt-bodyink "− + 100%"
- 15. Pants (120x69) -- covered by div.bt-bodyink "− + 100%"
- 16. Shoes (120x69) -- partly covered by div.bt-paint "PANTS DESIGN Pattern Drawing F"
- 17. Original color (71x71) -- covered by div.bt-paint "PANTS DESIGN Pattern Drawing F"
- 18. Black (71x71) -- covered by div.bt-paint "PANTS DESIGN Pattern Drawing F"
- 19. Gray (71x71) -- covered by div.bt-paint "PANTS DESIGN Pattern Drawing F"
- 20. White (71x71) -- partly covered by div.bt-modal-scrim "Draw your pants"
- 21. Brown (71x71) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 22. Red (71x71) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 23. Orange (71x71) -- covered by div.bt-paint-ctl "Pen Line Box Circle Fill A Let"
- 24. Yellow (71x71) -- partly covered by div.bt-modal-scrim "Draw your pants"
- 25. Pattern or draw on these pants (367x98) -- covered by button.bt-paint-size "Bring it in front of everythin"
- 26. Eraser, and open the editor (29x29) -- covered by button "Colour 10"
- 27. Colour 1, and open the editor (29x29) -- covered by button "Colour 11"
- 28. Colour 2, and open the editor (29x29) -- covered by button "Colour 12"
- 29. Colour 3, and open the editor (29x29) -- covered by div.bt-paint-pal
- 30. Colour 4, and open the editor (29x29) -- covered by button "Colour 13"
- 31. Colour 5, and open the editor (29x29) -- covered by button "Colour 14"
- 32. Colour 6, and open the editor (29x29) -- covered by button "Colour 15"
- 33. Colour 7, and open the editor (29x29) -- covered by div.bt-paint "PANTS DESIGN Pattern Drawing F"
- 36. Colour 10, and open the editor (29x29) -- covered by button "Colour 10"
- 37. Colour 11, and open the editor (29x29) -- covered by button "Colour 11"
- 38. Colour 12, and open the editor (29x29) -- covered by button "Colour 12"
- 39. Colour 13, and open the editor (29x29) -- covered by div.bt-paint-pal
- 40. Colour 14, and open the editor (29x29) -- covered by button "Colour 13"
- 41. Colour 15, and open the editor (29x29) -- covered by button "Colour 14"
- 42. Brush 1 wide, and open the editor (114x34) -- covered by button.bt-cc-tab "Nothing to redo"
- 43. Brush 2 wide, and open the editor (114x34) -- covered by button.bt-cc-tab.bt-cc-tab--on "Done"
- 44. Brush 3 wide, and open the editor (114x34) -- partly covered by div.bt-paint "PANTS DESIGN Pattern Drawing F"

### Bro: the Overview (`laptop/38-dash-bro.jpg`)

- 11. No title. Choose one (97x14) -- small for a mouse: 97x14 px

### Gear tab: the card's "⋯" open (`laptop/141-gear-more.jpg`)

- 26. Close the details (36x36) -- covered by button[data-esc] "Close"
- 27. More actions (40x32) -- covered by div[data-gear-more-menu] "MORE ✕ Drop Pin"

### Gear tab: the filter menu (`laptop/143-gear-filter-open.jpg`)

- 17. Test Staff (44x44) -- covered by span "All items"
- 18. Test Bow (44x44) -- covered by span "All items"
- 19. Test Great Sword (44x44) -- covered by button[data-gear-filter-row=all] "All items 18"
- 20. Copper Great Sword (44x44) -- covered by span "Armour"
- 21. slime-remnants (44x44) -- covered by span "Armour"
- 22. Pine Shield (44x44) -- covered by button[data-gear-group=armour] "Armour 5 ›"
- 23. Iron Greaves (44x44) -- covered by button[data-gear-group=supplies] "Supplies 5 ›"
- 24. Copper Greaves (44x44) -- covered by button[data-gear-group=supplies] "Supplies 5 ›"
- 25. Iron Torso (44x44) -- covered by button[data-gear-group=supplies] "Supplies 5 ›"

### A plot of yours in town, just dug (`laptop/151-town-plot-mine.jpg`)

- 5. Switch to Pine Staff (40x40) -- partly covered by button[data-farm-step=plant] "Plant Carrot"

### Diego's shop (`laptop/174-shop-diego.jpg`)

- 2. Dig (73x38) -- covered by div[data-shop-deal] "Click his shelf to buy · click"
- 3. Switch to Fists (40x40) -- covered by div "Click his shelf to buy · click"
- 4. Weapon in hand: Pine Bow (40x40) -- covered by div "Click his shelf to buy · click"
- 5. Switch to Pine Staff (40x40) -- covered by div "Click his shelf to buy · click"

### A trade request (`laptop/189-trade-request.jpg`)

- 4. Dig (73x38) -- covered by button[data-ui-review-n=2] "Decline"

Screens not captured in this view:

- The one Bro tab: ATK lit: nothing to press at button[data-stat-badge="atk"]
