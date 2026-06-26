We have some test applications/demos, this section is about them.
For each, when we publically release them, we will provide some details about the intended purpose of the demo, and how to use it (if appropriate).


# Swarm

## Purpose of SwarmDemo

SwarmDemo is an internal experimentation tool that is shipped with Preface to showcase and test our large scale simulation technology.

SwarmDemo is an auto-battler like tech demo where we are experimenting with large scale battles.

With a few clicks you can quickly set up melee combat scenarios involving thousands of units, at any point on the planet's surface. Once you're happy with your setup you can save it and share it with others on Discord.

SwarmDemo is in a very early stage, so stability issues and missing features are to be expected. Our goal is to update it frequently with fixes, improvements, and new simulations.

---

## How to Start SwarmDemo

1. Install our tech demo ([Preface: Undiscovered World](https://store.steampowered.com/app/2820060/Preface_Undiscovered_World/)) on Steam
2. Start the tech demo
3. In the launch options popup window, select `SwarmDemo`.
4. Click `Play`.

---

## Camera controls

- `F2`: switch between mouse cursor and free camera
- `W`, `A`, `S`, `D`: move camera
- `Q`, `E`: move camera down / up
- `Left Shift`: move faster

## Placing units

- In the `Battle simulator` panel, click `Add unit` or `Add squad`
- Left-click on the terrain to place the pending unit/squad
- You can save your battle setups for easy sharing

## Controlling the simulation

- `Sandbox mode`: switch to our new framework, select behaviour from the dropdown list (see below)
- `Play` / `Pause`: run or pause simulation
- `Step`: advance one simulation step while paused
- `Reset`: restore all units to initial setup state

---

## Example 1: Start a fight

1. Choose a prefab:
    - a prefab contains a unit model and some settings
    - factions 0 and 1 use sphere prefabs by default
2. Spawn squad:
   - click `Add squad` in the `Army composition` section
   - left-click terrain to place the first squad
   - if you don't see your army, move the camera closer
3. Spawn opposing squad:
   - change `Faction` to `1`
   - add another squad close to the first one

The opposing armies should start moving towards each other and they should start fighthing when they are close.
Dead units sink into the ground.

## Example 2: Superhero unit

You can change some attributes of the units using the controls in the `Unit type` section.

The input fields only affect the upcoming spawns, so make sure you do the following steps in the right order.

1. Add a 10x10 squad (faction 0)
2. In the `Attributes` section change the `HP` fields (both min/max) to 10000
3. Change the `Attack` fields (min/max) to 10000
4. Change the `Faction` to 1
5. Add a single unit close to the 10x10 squad

The single unit should give the entire opposing squad a hard time.

---

## Sandbox mode

Our current simulation framework is stable but it is not fast enough for the scale we aim to achieve. So recently we started working on a new multithreaded framework, called "Sandbox", which can already handle several thousands of units.

In Sandbox mode you can select different simulations. Some of these are meant to be simple tests, while others provide a combat-like experience.

If you are patient enough, you can even create pixel art in SandBox mode!

Try these:
- Input simulation: RTS-like point&click controls
- Combat simulation: this should be the same as non-sandbox mode
- Collide & Slide buffered simulation: collision avoidance

---

## Troubleshooting

- If camera/input behaves unexpectedly: press `F2` once.
- If placement does not happen:
  - make sure `Faction` is valid
  - for `Add squad`, ensure formation dimensions are greater than 0
  - left-click on visible terrain, not UI
  - go closer to the ground
- If nothing moves:
  - simulation is likely paused; click `Play`.
  - you are in sandbox mode and the selected simulation mode doesn't move the units at all
- You can change the display resolution or switch to windowed mode in `Rendering/Display Settings`

---

## Tips & tricks

- There is no Quit button - just use Alt+F4
- You can change the display mode and resolution in `Rendering/Display Settings`
- There are 6 factions so you can create a free-for-all battle
- Use the `Reset` button to return each unit to its starting position
- You can pause the simulation before placing units
- Try creating some art using the factions 0 & 1 :)

---

## Known issues

- Camera controls may stop working when a dev UI window covers the center of the screen. Workaround: move the window away from the center of the screen.
- SwarmDemo is an active development tool. Crashes, unfinished features and unexpected behaviour may occasionally occur.


# Orb

## Purpose of OrbDemo

OrbDemo is a tech demo where we are experimenting with new data-driven workflows for creating large-scale worlds.

The goal is to explore new pipelines and tools for building environments at scale, while keeping the workflow manageable for artists and designers.

Instead of manually defining every possible biome combination, OrbDemo uses environmental factors such as precipitation, soil quality, and stand density to help drive what appears in the world and how it varies across the planet.

The version you’ll get to experience takes place on a small planet inspired by the biomes around Mount Rainier, with a deliberately minimalist art style that makes the underlying data and workflows easier to see.

OrbDemo is still in an early stage, so there is plenty of work ahead as we continue to improve the technology.

---

## How to Start OrbDemo

1. Install our techdemo ([Preface: Undiscovered World](https://store.steampowered.com/app/2820060/Preface_Undiscovered_World/)) on Steam
2. Start the techdemo
3. In the launch options popup window, select `Orb Demo`.
4. Click `Play`.

---

## Camera controls

- `F2`: switch between mouse cursor and free camera
- `W`, `A`, `S`, `D`: move camera
- `Q`, `E`: move camera down / up
- `Left Shift`: move faster


## Troubleshooting

- If camera/input behaves unexpectedly: press `F2` once.
- You can change the display resolution or switch to windowed mode in `Rendering/Display Settings`

---

## Tips & tricks

- There is a Quit button in the top bar. Press `F2` in case the bar is not visible.
- You can change the display mode and resolution in `Rendering/Display Settings`

---

## Known issues

- Camera controls may stop working when a dev UI window covers the center of the screen. Workaround: move the window away from the center of the screen.


