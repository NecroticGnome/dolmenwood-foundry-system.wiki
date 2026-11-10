## Version 1.3.2
### Map Tools 
  - Replaced the **Player Map Tools** and **Referee Map Tools** buttons with a single **Map Tools** toggle.
  - Referee/Player tools show below the new toggle, after a separator.
  - The available tools depend on the scene being viewed.
  - On any other scene the toggle shows a warning and stays off.
#### Player Hex Map Tool Changes 
  - Move Map and the nine reveal tools are now one **Selected Mode** tool.
  - Clicking it opens a list to pick from: Move first, then the reveal tools.
  - Standing Stones filter now also hides the ley lines and the Ring of Chell.
  - A new Fairy Roads filter option hides the fairy roads and their doors.
  - Player Hex Map Tour matches the new layout.
#### Referee Hex Map Tool Changes
  - Tool to select the active hex is now available from the Referee Hex Map.
  - The selection is shared between both maps.
  - Referee Hex Map Tour matches the new layout.
  - **Fix:** Selected hex now reads the data correctly (removed selected/active hex mismatch).
### Localisation
  - New en/pl keys: `HexReveal.MapTools`, `NoMap`, `ModeTool`, `FairyGroup`, `TourReveal`, `MapLayers.TourOpen`, `FilterHint`.
  - Removed: `HexReveal.Back`, `TourMove` and the per-tool `Tour*` strings.

## First release

The complete Dolmenwood setting for Foundry VTT: the Player's Book, Campaign Book, Monster Book and Maps Book, linked to an interactive hex map of the wood.

### The books
- **Player's Book:** the rules as journals as well as the book's equipment, magic, and roll tables.
- **Campaign Book:** the setting and all 200 hex descriptions, plus NPC, creatures, and every item and roll table from the book.
- **Monster Book:** every creature as a ready-to-use actor with token artwork.
- **Includes PDFs:** the Player's Book, Campaign Book, Monster Book, Maps Book, and character sheet.

### Adventures and maps
- **Pipes on Droomen Knoll:** a short starter adventure for Level 1–2 characters.
- **Referee Hex Map (Interactive):** the Referee's map of Dolmenwood.
- **Player Hex Map (Interactive):** a blank map for the players that you reveal as they explore.
- **Settlement Maps:** unlabelled maps of all twelve major settlements.

### Referee tools
- **Referee Map Tools:** easily view the location of every major location on the Referee Hex Map.
- **Player Map Tools:** reveal hexes to your players, and individually pick which roads, sites, shrines, standing stones, ley lines, fungi, herbs and fairy roads they find.
- **Wilderness encounters:** roll an encounter for the current hex taking into account its relevant details.
- **Guided tours** of the Player Map Tools and Referee Map Tools, which can be triggered from Tour Management in the sidebar.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/d12be1f9-ce07-4417-be18-c43ef3cd154e" />
