# Version 1.3.2
## Map Tools 
  - Replaced the **Player Map Tools** and **Referee Map Tools** buttons with a single **Map Tools** toggle.
  - Referee/Player tools show below the new toggle, after a separator.
  - The available tools depend on the scene being viewed.
  - On any other scene the toggle shows a warning and stays off.
### Player Hex Map Tool Changes 
  - Move Map and the nine reveal tools are now one **Selected Mode** tool.
  - Clicking it opens a list to pick from: Move first, then the reveal tools.
  - Standing Stones filter now also hides the ley lines and the Ring of Chell.
  - A new Fairy Roads filter option hides the fairy roads and their doors.
  - Player Hex Map Tour matches the new layout.
### Referee Hex Map Tool Changes
  - Tool to select the active hex is now available from the Referee Hex Map.
  - The selection is shared between both maps.
  - Referee Hex Map Tour matches the new layout.
  - **Fix:** Selected hex now reads the data correctly (removed selected/active hex mismatch).
## Localisation
  - New en/pl keys: `HexReveal.MapTools`, `NoMap`, `ModeTool`, `FairyGroup`, `TourReveal`, `MapLayers.TourOpen`, `FilterHint`.
  - Removed: `HexReveal.Back`, `TourMove` and the per-tool `Tour*` strings.