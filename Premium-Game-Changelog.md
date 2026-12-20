## Version 1.7.0

Requires Dolmenwood system 2.7.0 or later.

### New
- **Items cast spells:** added spells to the Helm of Teleportation and the Amulet of Refraction. Each is configured with 1 charge (for their once-a-day or once-a-week use). Reset the charge manually when appropriate.

### Changed
- **[Player's Book errata](https://necroticgnome.com/pages/product-errata) (September 2026 printing):** content has been updated to reflect the updated Player's Book. The included Player's Book PDF is also updated to the September 2026 version.

## Version 1.6.1

### Fixes

-  Selected Hex: when it follows a token on one hex map, the other hex map now keeps up with the token instead of lagging one hex behind.

## Version 1.6.0

### New
- **Vehicles:** Cart, Wagon, Barge, Canoe, Fishing Boat, Rowing Boat, Raft and Makeshift Raft have been added.
- **Horse gear:** Horse Barding (+2 AC), Riding Saddle and Bridle, Pack Saddle and Bridle, and Riding Saddle Bags (holds 500 coins of weight), plus an Unarmoured armour item have been added.
- **Linked journals:** items and actors named in the book journals now link to their compendium entries.

### Fixes
- **Roll tables on Foundry v13:** results that contain a table now show their details instead of a blank row. Affected tables include the name tables, Moon Signs, trade goods, beverages, Treasure Hoard and the magic item tables. V14 was not impacted.

## Version 1.5.0

Requires Dolmenwood system 2.3.0 or later.

### New
- **Rollable treasure for every creature:** Monster Book and Campaign Book creatures now come with their hoards set up. Roll one from the dice button beside *Hoard* on the creature's Notes tab.
- **Treasure codes everywhere:** C1–C12, R1–R12 and M1–M12 in the books' tables and journals are now links that roll that treasure.
- **Scrolls and books:** protection, control, cursed and spell scrolls and spell books rolled as treasure link to their items.
- **Trinkets and comestibles** (optional, Monster Book rule): turn on the setting to get a button beside a sentient creature's *Possessions* for its 2-in-6 chance of a trinket, pipeleaf or herb.
- **Linked roll tables:** table results that say to roll on another table now roll it for you (Nyfward special encounters, the Barrow Bog crypts, Odd Encounters at night).

### Fixes
- **Settlement Maps** have their notes placement fixed.

### Upgrading / Migration
- Settlement maps need to be reimported to apply the note placement change.
- Your existing world Actors will automatically be migrated to include their treasure data.

<img alt="image" src="https://github.com/user-attachments/assets/a2034b52-c7db-4004-bc55-a53ef8177e0f" />

## Version 1.4.0
- **Containers and consumables:** backpacks, sacks, belt pouches, chests and caskets are Container items. Rations, oil flasks, holy water and firewood are Consumables.
- **Bundles:** arrows, candles, torches and other bundled items store their weight per unit, so a stack weighs the right amount.
- **Monster Book:** added the missing powers of the Sprites, Witches and frost elves, the lost morale, lair and encounter qualifiers, and the Nutcap's dart ranges. Creatures use the book's alignments (*Any*, *Neutral or Chaotic*, *By Season*).
- **New actors:** the Kilnling, Bloblet, Animated Tree, Everyday Mortal and the 27 sample adventurers (Levels 1, 3 and 5 of each class), in a new Adventurers folder.
- **Campaign Book NPCs:** gear, spells, stats and powers now follow the Campaign Book instead of the Monster Book's sample adventurers. Includes King Capricorn, the Witches, the Audrunes, Celenia, Red Gwen, Sir Tegwyn and many others.
- **Items:** gear slots, costs and weights corrected (heavy armour, longbow, staff, sling stones, torches, crystal ball). New items: the 10 named spell books, 33 beverages, horse and hound feed, and dog armour.
- **Roll tables:** new Trade Goods, Nyfward Monster Activities, Mossling Knacks, Moon Signs and other missing tables. Fixed links and weights. Removed the duplicate Human Beliefs table.
- **Wilderness encounters:** creatures the book lists with no lair no longer roll for one.
- **Requires** system 2.2.0.

## Version 1.3.3
- **Horses:** the six Player's Book breeds are now Horse actors using the horse token: Charger, Dapple-Doff, Hop-Clopper, Mule, Prigwort Prancer and Yellow-Flank.
- **Folders:** hounds and horses sit in their own subfolders of the Monster Book actors.
- **Links:** hounds and horses link to their actors in the Player's Book, Campaign Book, Monster Book and the Referee map.
- **Ammunition:** arrows, quarrels and sling stones are marked as ammunition, for the system's ammunition use.
- **Player View:** stays on through scene changes and reloads, and applies only to the Player Hex Map.
- **Wilderness encounter for the system:** the module fills the system's encounter slot with its roll and the selected hex's chance.
- **Requires** system 2.1.5 (NecroticGnome/dolmenwood-foundry-system#135).

## Version 1.3.2
  - Replaced the *Player Map Tools* and *Referee Map Tools* buttons with a single *Map Tools* toggle.
  - *Select Hex* tool is now also available from the *Referee Hex Map* (selection is shared between maps).
  - *Move Map* and the nine reveal tools for the *Player Hex Map* are now one *Selected Mode* tool.
  - **Fix:** *Standing Stones* filter option now also hides the ley lines and the Ring of Chell.
  - **Fix:** Added in the missing *Fairy Roads* filter option which hides the fairy roads and their doors.
  - **Fix:** Selected hex now reads the data correctly (removed selected/active hex mismatch).

## Version 1.3.1 (First Release)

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
