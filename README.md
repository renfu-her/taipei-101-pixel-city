# Taipei 101 Pixel City

[繁體中文說明](README.zh-TW.md)

A 2D 45-degree (isometric-style) pixel open-city driving game around
**Taipei 101**, built with the
[pixelcore](https://github.com/xikhar/pixelcore) skill. Neon-sunset
open-world city vibes, all original artwork and code — no GTA trademarks
or assets.

Play in the browser: https://renfu-her.github.io/taipei-101-pixel-city/

Current version: **v0.1.0** (2026-12-14)

Companion games:
[Taiwan Night Market Snacks](https://github.com/renfu-her/taiwan-night-market-snacks)
(side-scroller) and
[Taiwan Night Market FPS](https://github.com/renfu-her/taiwan-night-market-fps)
(first-person shooter). Each game lives in its own repo and they link to
each other.

## Demo screenshots

![Main menu](screenshots/demo-menu.jpg)

![Gameplay](screenshots/demo-gameplay.jpg)

Browser screenshots of the hosted game: main menu, then gameplay at the
Taipei 101 observatory entrance with the golden route to the bubble-tea
shop, minimap, route-planning panel and condition HUD 50/50.

## Concept art

![Concept art](screenshots/concept.webp)

The concept image that started this game: Taipei 101 in the centre,
surrounding shops and merchandise, a route-planning panel, a minimap with
the planned route, and the red sports car.

## The route

Taipei 101 stands in the centre of the map as the landmark. Your route
planning mission is to drive around the surrounding streets and collect
six pieces of local merchandise in order, following the golden dashed
route line:

1. Bubble tea （珍珠奶茶）
2. Pineapple cake gift box （鳳梨酥禮盒）
3. Trendy keychain （潮流鑰匙圈）
4. Camera trinket （相機小物）
5. Taipei 101 postcard (101 明信片）
6. Neon umbrella （霓虹雨傘）

The right-side mission panel lists the route, the bottom-left minimap
shows Taipei 101, your car, the merchandise markers and the route, and
the HUD tracks collection progress, money and score. After collecting
everything, the route leads back to the **Taipei 101 observatory**;
arriving pops up **Congratulations!** from the centre of the screen,
then **Winner** and your collection list.

Shops around the tower include bubble-tea, pineapple-cake, trendy-goods,
cultural-creative and 24-hour convenience stores with Traditional Chinese
neon signs, plus traffic and pedestrians.

## Driving, collisions and police

- The city is drawn at a **2D 45-degree angle**: buildings show roof,
  front and side, streets run diagonally, Taipei 101 is a tiered tower,
  and foreground buildings turn translucent so they never hide your car.
- Cars and pedestrians can be hit. Traffic cars get pushed, spin and
  smoke; pedestrians jump away in fright or fall over (no gore). Impacts
  have sound, screen shake and car damage.
- Causing incidents builds **wanted stars ★**. A police car appears from
  a nearby street with flashing red-blue lights and a siren and chases
  you. More stars make the police faster and more aggressive.
- **Police cars come one at a time.** Only one police car chases you at
  once. When it is damaged and stops, the next one arrives after a short
  gap. When your stars decay to zero, no more police are dispatched and
  the current one leaves.
- **A police car stops after 3 hits.** Each police car has 3 durability
  pips shown above it; it smokes more with each hit, and on the third hit
  it is disabled, its lights go out and it stops chasing.
- **Your car can take 50 hits.** The HUD shows condition as 50/50 with a
  durability bar. Hitting a car, hitting a police car, being rammed by
  police, or hitting a building costs 1 (hitting a pedestrian does not
  damage your car), with a short cooldown so one crash is not counted
  repeatedly. At 10 or below your car smokes with a warning, and at
  **0/50 the mission fails** with a "mission failed, your car is wrecked"
  screen where you can retry or return to the main menu.
- Vehicles are drawn as proper 45-degree pixel cars: your red sports car
  has a hood, windshield, roof, doors, rear spoiler, four wheels with
  rims, headlights and taillights; police cars are white with a blue
  stripe, 「警察」 on the black doors and a red-blue light bar; traffic
  includes sedans, SUVs, yellow taxis and trucks. Cars turn to face
  their driving direction without distorting.

## Controls

| Action | Input |
| --- | --- |
| Drive | WASD or arrow keys |
| Boost | Shift |
| Pause | Space or Esc (continue / restart / main menu) |
| Mobile | Virtual joystick |

The game fills about 80% of the browser width at 16:9, centred, and
scales down proportionally on phones. Music and sound effects (engine,
collection, impacts, siren, completion) are synthesized with Web Audio.

## How to run

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/
```

Or just play the hosted version:
https://renfu-her.github.io/taipei-101-pixel-city/

## Changelog

- **2026-12-14 — v0.1.0**: first release. Concept art first, then a
  playable game: 45-degree pixel city around Taipei 101, route-planning
  collection of six surrounding merchandise items, mission panel,
  minimap and golden route line, traffic and pedestrians that can be
  hit, wanted stars with police pursuit **one car at a time** (the next
  arrives only after the current one is damaged), **police cars disabled
  after 3 hits**, **player car condition 50/50 with mission failure at
  zero**, detailed pixel cars (sports car, police car, sedan, SUV, taxi,
  truck), pause menu, mobile joystick, and the Congratulations / Winner
  ending at the Taipei 101 observatory.

## How it was built

Ren asked what a GTA6-style open world would look like combined with the
[pixelcore](https://github.com/xikhar/pixelcore) skill, with a route
planned around Taipei 101 and its surrounding merchandise. A concept
image was generated first, then the playable game was built as a single
HTML file with plain Canvas 2D (no WebGL import maps, after an earlier
night-market prototype showed a black screen that way). The view was
then changed to 2D 45-degree, collisions with cars and pedestrians were
added, then wanted stars and police pursuit, then the exact durability
rules Ren specified: police disabled after 3 hits, player car 50 hits
with failure at zero, police arriving one at a time, and vehicles
redrawn to look like real cars.

Verified with screenshots of the menu and gameplay (Taipei 101, shop
signs, route line, minimap, mission panel, condition HUD) and automated
logic tests covering collecting all six items and finishing at Taipei
101, hitting pedestrians and traffic, stars rising, one police car at a
time, the next police car arriving only after the current one is
disabled, police disabled on the third hit, player condition counting
down with cooldown, mission failure at zero and retry resetting to
50/50, star decay, and pause/resume. Driving feel, mobile joystick feel
and sound feel were not hand-tested.

## Credits

- Game Design / Director — Ren
- Programming / Pixel Art / Music — 阿晶 (Muse)
- Engine / Skill — [pixelcore](https://github.com/xikhar/pixelcore)
