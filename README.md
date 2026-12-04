# AFTERCLOCK

A first-person basketball trainer built with Codex, Unreal Engine 5.6 and Blender 4.5. Walk around a half-court, aim with the mouse and release a shot in the green timing window.

![The shooting grip in the final Windows build](AFTERCLOCK-grip.png)

**[Watch the gameplay clip](AFTERCLOCK.mp4)** · **[Download the Windows build or the complete Unreal project](https://github.com/bl6ser/afterclock/releases/tag/v1.0.0)**

## Play on Windows

Unzip `AFTERCLOCK-Windows.zip` and open `AfterclockTrainer.exe` inside the extracted folder.

| Input | Action |
| --- | --- |
| WASD | Move |
| Mouse | Aim |
| Space | Hold to raise the ball, release to shoot |
| Space during replay | Skip |
| Esc | Pause or resume |
| Q while paused | Quit |

Two consecutive Perfect makes give the ball blue fire. Four give it amber fire. The slow-motion camera replays the recorded flight after a make or a flame shot.

## How I built it

I wrote the brief, tried a browser prototype and moved the project to Unreal for the first-person animation and presentation. I used Codex to implement the game and generate the Blender and Unreal asset pipeline. I played the Windows builds, gave feedback with screenshots and used real shooting poses to refine the grip and release.

The project uses C++ for fixed-step ball motion, contact handling, scoring and replay playback. Python scripts build and import the models and materials. The packaged input test recorded 10 makes in 12 shots and checked a corner shot, a shot from under the rim, replay skipping and return to the same aim.

## Source and credits

The release includes the C++ code, asset scripts, Unreal assets and editable Blender scene in `AFTERCLOCK-Unreal-source.zip`. Extract it and open `AfterclockTrainer.uproject` with Unreal Engine 5.6.

Hand geometry, rig and weights are adapted from [MakeHuman CC0 graphical assets](https://github.com/makehumancommunity/makehuman/tree/a8bc2d54ff0ac92e78ff71431b1023eda42bf482). The project also uses Unreal Engine's Niagara content. Shooting technique reference is from [Jr. NBA](https://jr.nba.com/shooting/).

