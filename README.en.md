# Server Idle

An idle game about running servers. You start with a small cabinet and a few second-hand parts, and end up with a datacenter cooled by liquid nitrogen.

*Version française : [README.md](README.md)*

## The game

- **4 rack generations**: finishing a rack unlocks the next one, bigger, faster and hungrier.
- **CPU, GPU, NPU and RAM**, each with its own slot and realistic limits: cores, clock, cache, video memory, latency, and its cooling (heatsink, water cooling, immersion, two-phase immersion, cryogenics). Hardware changes look with every upgrade.
- **Rack power and cooling**: 80+ certifications, 48 V then 380 V DC, hydrogen fuel cell; chillers, heat exchanger, nitrogen dewar.
- **Clients**: orders to deliver before their deadline, loyal clients, SLA contracts and a reputation.
- **Electricity**: off-peak and peak hours, solar panels, green contract, load shedding.
- **Failures and incidents**: wear, warranty, heatwaves, power cuts (UPS, generator), DDoS attacks.
- **Staff**: two engineers who service and rebuild hardware on their own, and a marketing agent who brings clients.
- **Research, server room** (hot and cold aisles), **graphs**, **thermal view** and **prestige**: sell your datacenter to start over with a permanent bonus.
- The first rack takes about twenty minutes, the whole game about fifty hours. Earnings continue offline (8 hours at most).

The game's own texts are in French for now.

## Controls

- **Click**: buy, upgrade, open a component's sheet.
- **1**, **2**, **3**, **4**: buy a CPU, GPU, NPU or RAM.
- **U**: the cheapest upgrade of the rack.
- **P** / **C**: power / cooling.
- **Tab**: next rack.
- **R**, **S**, **D**, **G**, **E**: racks, room, research, graphs, staff screens.
- **T**: thermal view. **Esc**: back.

## Saving

The game is kept in the plugin folder every 10 seconds and synced by NeoDex: the device that played last wins.

## Technical

The game is written in Rust (custom renderer, wgpu) and compiled to WebAssembly; it draws with WebGL2 in the plugin's canvas. `index.js` holds the compiled engine and the wasm-bindgen loader. It only asks for the `storage` permission and does not use the Internet.

When NeoDex is in English, the game shows in English: before it starts, the loader replaces each French text of the engine in memory with its translation (table `SI_EN` in `index.js`).
