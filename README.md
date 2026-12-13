# Critter Dash

A cute top-down racing game for the iPad (it also works on a computer). Pick a critter, pick a place, race the other critters to the finish, and save up points to open Wish Balls and meet new friends. Everything looks like it was colored by hand with markers and crayons.

**Play it:** https://bacipperly.github.io/critter-dash/

Designed by a young game designer, built with Dad.

## How to play

1. **Pick your critter.** You start with Sparky. The other fourteen are hiding in Wish Balls.
2. **Pick a place:** the Maze, the Race Track, or Rocks & Water.
3. **Race!** Grab **?** mystery boxes to get a water balloon, a bouncy ball or a pie, then throw it at the other racers to make them wobble.
4. **Collect points** and open a Wish Ball every 200 points. You pick which ball to open.

| How you earn it | Points |
| --- | --- |
| Finish the race | 100 |
| Hit another racer with a mystery box item | 10 |

Points and critters are saved on the device, even after closing the game. Falling behind or getting stuck is never game over: you always get to finish.

## The places

| Place | What you do |
| --- | --- |
| Maze | Find your way to the flag before the other racers. A new maze every time. If you're lost for a while, a pink arrow shows the way. |
| Race Track | Two laps around the track. Stay on the dirt: the grass slows you down. |
| Rocks & Water | Jump over rocks or go around them. Water is slippy and slow. |

## The critters

Every critter has the same top speed. Each one has its own special trick.

| Critter | Special thing |
| --- | --- |
| Sparky | Great all-around racer |
| Splash | Swims right through water |
| Sprout | Super quick start |
| Ember | Throws extra far |
| Planny | Shakes off hits fast |
| Chirp | Jumps SO high |
| Frosty | Bouncy jumper |
| Zigzag | Throws 3 at once |
| Penguin | Slides fast on water |
| Wiggles | Gets 2 throws per box |
| Midnight | Dodges half the hits |
| Growler | Makes racers extra dizzy |
| Lilac | Mind power grabs boxes from far away |
| Ironwing | Glides on big wings |
| Leafy | Fast on the grass |

## Controls

| Action | iPad | Computer |
| --- | --- | --- |
| Move | Drag your thumb on the left side | Arrow keys or W A S D |
| Jump | Big blue **Jump** button | Space |
| Throw an item | Orange button above Jump | E |
| Pause | Pause button, top left | Esc or P |
| Menus | Tap | Click, or arrow keys + Enter/Space |

The on-screen buttons only show up on a touch screen. Touch the screen and they appear; press a key or move the mouse and they hide. On an iPad, open the link in Safari and choose **Share → Add to Home Screen** to play full screen. If there's no sound, check that the iPad isn't on silent.

**Start over:** on the title screen, tap the big CRITTER DASH title 5 times quickly.

## Adding hand-drawn critters

Each critter uses placeholder art drawn in code. To use a scanned drawing instead:

1. Save a PNG with a transparent (or white) background, named after the critter, for example `art/sparky.png`.
2. Add the file name to `art/manifest.json`, for example `["sparky.png"]`.

The game uses the drawing wherever that critter appears.

## How it's built

One `index.html` with plain JavaScript and an HTML canvas: no libraries and no build step. All art is drawn in code with wobbly marker outlines and crayon scribbles, and all sounds are made with the Web Audio API. Serve the folder with any static web server to run it locally, for example:

```bash
python3 -m http.server 8000
```
