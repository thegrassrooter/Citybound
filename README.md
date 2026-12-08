# Citybound

**Citybound — by grassrooter Studios** is a top-down city adventure, published as a static GitHub Pages site. There is no build step or dependency installation.

## Play

- **WASD / arrow keys:** walk or drive
- **Shift:** run on foot
- **W / S:** accelerate / reverse when driving
- **A / D:** steer when driving
- **E:** interact with a neighbor, enter a building, or get in a vehicle
- **Esc / pause button:** pause
- **Phone:** open the journal, map, contacts, messages, calendar, banking, career information, and garage

Explore Westward Bay’s six original districts and the new Northgate and Riverside expansion, then play through a 20-mission story with relationship choices, a neighborhood project, career selection, interactive work tasks, deliveries, home furnishing, direct-deposit pay, and an ending shaped by the decisions you made. Progress is compressed into a portable save code. The game does not store progress in browser storage; copy the code and paste it on any device to resume.

## Save codes

Save codes are self-contained compressed snapshots of the current game state. They can be copied and restored on another device without local storage or an account. The code contains its save data, so anyone who has it can restore that journey. A checksum catches common typing mistakes; it is not encryption or tamper-proof security. No progress is sent to a server.

## Current scope

The twenty-mission campaign is implemented as the first full playable story arc. The current build has a wallet and bank account with transfers and daily rent, six selectable vehicle types, traffic on horizontal and vertical road lanes that responds to opposing intersection signals, NPCs who walk between daily destinations, a 20-mission choice-driven campaign, repeatable career tasks with pay and experience, two optional multi-stop errands, a contacts/messages/calendar phone, and a saved day-and-night cycle with street lighting that follows the in-game clock. The Corner Market catalog stays open after the story mission; four home items can be bought and arranged at the Apartment 8 design table, six outfit colors can be chosen at the home wardrobe, and community and waterfront choices change the city artwork. Save-code validation rejects malformed or out-of-bounds data, and compressed input is size-limited. Versions 2, 3, and 4 portable codes are migrated when loaded; older codes receive the default outfit. NPC positions and walking route progress are saved. Interiors now use a compact, furnished room footprint; the lower civic road was moved clear of the buildings it crossed. Separate persistent vehicle slots, deeper relationship arcs, a backend account service, and a full authored soundtrack remain future work.

City artwork is drawn at runtime in Canvas and CSS; Google Fonts are an optional network-loaded enhancement. The game remains playable without the font service.
