# Citybound

**Citybound — by grassrooter Studios** is a small, self-contained top-down city adventure, published as a static GitHub Pages site. There is no build step or dependency installation.

## Play

- **WASD / arrow keys:** walk or drive
- **Shift:** run
- **E:** interact with a neighbor, enter a building, or get in your car
- **Esc / pause button:** pause
- **Phone:** open the journal and city shortcuts

Explore Westward Bay, find Apartment 8, meet Mara, choose whether to help Theo, visit the shops and public spaces, and drive around the neighborhood. Progress can be saved and resumed in the same browser with a save code.

## Save limitations

Saves use this browser's local storage. A code identifies the save in that browser; it does not contain the save data and cannot transfer a save to another browser or device. Cross-device save codes require a hosted backend and account/security design, which this static GitHub Pages project does not include. Clearing browser data removes local saves.

## Current scope

This is the first playable chapter, not the full 20-mission game described in the master specification. It includes an explorable multi-district map, walking and running, a driveable player car and ambient traffic, enterable building interiors, named NPC conversations, a branching response, an opening objective chain, a wallet, phone/journal, and local save/load. Mission branches currently lead into a short opening chapter. Settings, a full career/job mini-game, broad vehicle selection, deep NPC schedules, the full campaign, sound, and server-backed cross-device persistence remain future work.

City artwork is drawn at runtime in Canvas and CSS; Google Fonts are an optional network-loaded enhancement. The game remains playable without the font service.
