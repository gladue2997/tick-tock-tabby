# Tick Tock Tabby

A first-person, Doom-style shop game that runs in the browser. You are a cat who buys and sells cat eye clocks. Haggle with odd customers, fix up stock, and blast the rats that come out after closing.

**Play:** https://gladue2997.github.io/tick-tock-tabby/

You can also download `index.html` and open it in a browser. There is nothing to install or build.

## How to win

Make the rent each day and save $2,500 to buy the building.

- Ring the counter bell to open, then talk to whoever walks in.
- Name a price, or use a haggling move: tap when the swinging cat eyes are centred.
- Each customer falls for one move and hates another. The line under their name is the hint.
- Inspect clocks before you buy. Some are fakes.
- Repair clocks at the workbench, through the arch behind the counter.

## Controls

| Action | Touch | Keyboard and mouse |
| --- | --- | --- |
| Walk | Left thumb | WASD, or up and down arrows |
| Look | Right thumb | Left and right arrows, or drag |
| Use or talk | Green button | E |
| Fire yarn | Red button | Space |

The game saves on your device at the start of each day.

## How it works

Everything is in `index.html`. The 3D engine is original JavaScript in the style of Doom, not the Doom engine itself: rooms are sectors with their own floor height, ceiling height and light, drawn through portals into a low-resolution frame. All the art and sound is generated in code. The page loads its font from Google Fonts and falls back to a system font offline.
