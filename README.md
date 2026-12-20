[![Twelve O’Clock — How long can you hold it?](./banner.svg)](https://raw.githack.com/salmanoo0/twelve-oclock/main/index.html)

[![Play in browser](https://img.shields.io/badge/PLAY_IN_BROWSER-EEFF47?style=for-the-badge)](https://raw.githack.com/salmanoo0/twelve-oclock/main/index.html) ![19 rides](https://img.shields.io/badge/19_RIDES-24213D?style=for-the-badge) ![Up to 8 players](https://img.shields.io/badge/UP_TO_8_PLAYERS-24213D?style=for-the-badge) [![MIT code](https://img.shields.io/badge/CODE-MIT-AD4676?style=for-the-badge)](./LICENSE)

# Twelve O'Clock

A free 3D wheelie game for desktop and mobile. Chase a new record, outrun the police or open a room for friends. No install or account needed.

**[▶ Play it here](https://raw.githack.com/salmanoo0/twelve-oclock/main/index.html)** · [Controls](#controls) · [v1.0 notes](./RELEASE-NOTES.md) · [Report a bug](https://github.com/salmanoo0/twelve-oclock/issues/new)

If raw.githack.com shows an external content notice, select **Open the page** to start the game.

![Wheelies, police chases, sand dunes and crashes](./play.gif)

You start with a bicycle and $0. Ride on your back wheel to earn cash, then buy something faster.

| | |
|---|---|
| ![Villa street at night](./villas.jpg) | ![Police chase](./cops.jpg) |
| ![Desert jump](./dunes.jpg) | ![Menu](./menu.jpg) |

## What's in it

- 19 bikes, from a bicycle to a superbike, with upgrades and paint
- **Free ride:** four roads, made for long wheelies
- **Traffic:** ride between cars, close passes pay extra
- **Freeroam:** an open city with mountains, deliveries, races and police
- **Desert:** 8 km of dunes
- Online rooms for up to 8 friends
- Tricks, combos, missions, bending fenders and painful crashes

## Controls

| | Keyboard | Controller |
|---|---|---|
| Gas | D | R2 |
| Rear brake | A | L2 |
| Lean back / forward | ← / → | Left stick |

In Traffic, W is gas, S is brake, A and D steer, and the mouse moves the camera. On a phone, use the pads on the screen. The full list is in the game under Controls.

**Can't hold a wheelie?** Turn on Loop guard in Settings, under Riding assist.

## Run it yourself

Download `index.html` and open it. That one file is the whole game. You need internet the first time, because it loads three.js, PeerJS and the fonts from the web.

## Build on it

You're welcome to change it, add to it or make your own game from it. Fork the repo, edit `index.html` and refresh the page. There is nothing to install or build. Search for these names to find your way around:

| Search for | What it is |
|---|---|
| `PHYS-START` | The wheelie physics |
| `const SPEC` | Weight, size and power of each bike |
| `const PRICE=` | What each bike costs |
| `function recordedMotor` | How the engine sounds are played |
| `const MAPN` | The list of Free ride roads |
| `function buildVillas` | How the villa street is built, a good example for a new road |
| `const RACES` | The race routes |

Ideas to start with: a new road, a new bike, or a new language. Made something good? Open a pull request.

## How it was made

I built this with AI: I described what I wanted, tested it, and asked for changes until it felt right.

Made with [three.js](https://threejs.org) and [PeerJS](https://peerjs.com), both under the MIT license.

## Sound credits

Some engine sounds use short samples from other people's videos:

- Reunion Rider: [Kawasaki Ninja H2R on the dyno](https://www.youtube.com/watch?v=q0XZx167lNo)
- Dirt Rider: [2023 KTM 125 SX dyno test](https://www.youtube.com/watch?v=GqxQYkSFXes)
- Light Bee X: [video](https://www.youtube.com/watch?v=eMgsnXKOaMU)
- G4 scooter: [video](https://www.youtube.com/watch?v=PGE7HpawTO4)
- Raptor quad: [idle](https://www.youtube.com/watch?v=geSAxgRkbg4) and [dyno](https://www.youtube.com/watch?v=u1lIg54RGW0)
- KUGOO WISH 02 PRO: @pinky_dell on TikTok

The sounds belong to the people who recorded them. Is one of them yours and you want it removed? Open an [issue](https://github.com/salmanoo0/twelve-oclock/issues) and I'll take it out.

## Found a bug or have an idea?

Open an [issue](https://github.com/salmanoo0/twelve-oclock/issues) and say which device and browser you used.

## Good to know

Your progress is saved in your own browser. Bike names belong to their owners. This is a free fan project and isn't connected to or approved by any of those brands.

## License

[MIT](LICENSE). Use it, change it and share it, as long as you keep the license text with it. The license covers the code in this repo. It doesn't cover the engine sound samples or the brand names of the bikes.
