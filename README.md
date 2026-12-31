# VAKWERK — Arena

A 3D first-person shooter that runs in the browser. The whole game is one file: `index.html`.

## Features

- Free-for-all matches for 2 to 10 players
- Online play with room codes (PeerJS)
- Solo practice mode against 5 AI bots that patrol, strafe, shoot back, die and respawn
- Kill feed and live scoreboard in solo mode too
- Movement: walk, jump, slide, crouch, aim down sights
- Karabijn VW-4 rifle with 30 rounds per magazine
- Damage by body part: head 60, torso 26, limbs 19
- Bullets have gravity (they drop over distance)
- First player to 25 kills wins
- Respawn after 1.5 seconds

## How to play

The UI is in Dutch.

1. Open `index.html` in a modern browser. Serve it over HTTP/HTTPS (for example with a static host or a local server), because the game loads modules from a CDN.
2. Click **Host Match** to create a room. Share the 5-character room code.
3. Other players enter the code and click **Join**.
4. Or click **Oefenen (tegen 5 bots)** to play a full free-for-all against 5 bots. First to 25 kills wins, just like online.

## Controls

| Key | Action |
| --- | --- |
| W A S D | Move |
| Space | Jump |
| Shift | Slide |
| C / Ctrl | Crouch |
| Left mouse button | Shoot |
| Right mouse button | Aim down sights |
| R | Reload |
| Esc | Pause menu |

## Tech

- [Three.js](https://threejs.org/) 0.160.0 for 3D rendering
- [PeerJS](https://peerjs.com/) 1.5.4 for peer-to-peer connections
- Both libraries load from jsDelivr CDN, so the browser needs internet access

Game logic runs at a fixed 60 Hz step. State is sent 30 times per second and smoothed with interpolation on the receiving side.

## Tips

- Use Shift to slide quickly into cover.
- Aim for the head: headshots do more than twice the damage of torso hits.
- Bullets drop, so lead your shots at long range.
