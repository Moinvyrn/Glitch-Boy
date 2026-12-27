# Glitch Boy (PixelKid: Lost Bits)

A 2D pixel-art platformer made in Unity 6 with C#. A young boy is trapped in a strange pixelated world and has to find his way back home.

![Unity](https://img.shields.io/badge/Unity-6000.1.1f1-000000?logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![Render pipeline](https://img.shields.io/badge/render%20pipeline-URP%202D-blue)
![License](https://img.shields.io/badge/license-MIT%20(code)-green)

> Early, work-in-progress game project. There is one playable level so far. The wider story (puzzles and portals on the way home) is the plan for later levels and is not in the code yet.

## Gameplay (current build)

- **Main menu** with Play, Options (volume slider) and Quit, fading between panels.
- **Level 1**: run and jump across a tilemap level to reach the house at the end, which shows "YOU WON", fades to black and returns to the main menu.
- **Player**: walk, hold Shift to run, double jump, with idle/run/jump/death animations and sound effects.
- **Health and death**: health bar with a colour gradient; spikes and falling off the map kill the player, and the Restart screen respawns you at the respawn point.
- **Enemies**: a patrolling enemy that detects the player with raycasts, chases, and deals damage on contact at an interval (idle / patrol / chase / attack / return states).
- **Moving platforms** that carry the player, and a parallax background that follows the camera.
- **Pause menu** (Esc) with Resume, Options and Quit; the volume setting is saved with `PlayerPrefs`.
- Background music with fade-out on death and at the end of the level, and a Cinemachine camera.

### Controls

| Action | Key |
|---|---|
| Move | A / D or Left / Right arrows |
| Run | Hold Left Shift while moving |
| Jump / double jump | Space |
| Pause | Esc |

## Scripts

All game code is in `Assets/Scripts/`:

| Script | What it does |
|---|---|
| `MainPlayer.cs` | Movement, running, double jump with a ground raycast, health, death, respawn, music |
| `EnemyAI.cs` | `SmartEnemy2DAI`: state machine for patrol, edge checks, player detection, chase and contact damage |
| `HouseCollider.cs` | Level goal: "You won" UI, sound, fade to black, load the menu |
| `Moving Platform.cs` | Platform that moves back and forth and parents the player while standing on it |
| `Falling Platform.cs` | Platforms that drop a moment after the player lands and reset afterwards (not placed in a level yet) |
| `Enemy 2.cs`, `AI.cs` | Alternative enemy behaviours (horizontal chaser; NavMesh enemy with a field-of-view check), not placed in a level yet |
| `HealBar.cs` | Slider-based health bar with gradient colour |
| `Restart.cs` | Restart screen and respawn |
| `Script.cs` | Pause menu, options panel and saved volume |
| `Main Menu.cs`, `UiManager.cs`, `FadeAnimation.cs` | Main menu actions, panel switching and UI fades |
| `ParallexBackround.cs` | Parallax scrolling that follows the camera |

## Project structure

The Unity project is in `Downloads/Glitch-Boy-main/`:

```
Downloads/Glitch-Boy-main/
├── Assets/
│   ├── Scenes/          # MineMenu (main menu), SampleScene (level 1), Level 2 (empty placeholder)
│   ├── Scripts/         # game code (see table above)
│   ├── Animations/      # player animator controller and clips
│   ├── Sounds/          # music and sound effects
│   ├── Tilpalete/       # tile palette for the level tilemap
│   └── ...              # third-party art packs (see Credits)
├── Packages/            # Unity package manifest (URP, 2D feature set, Cinemachine, Input System)
└── ProjectSettings/
```

## Getting started

1. Install **Unity 6000.1.1f1** (Unity 6) through Unity Hub. A newer Unity 6 version should also open it after an upgrade prompt.
2. Clone the repo:
   ```bash
   git clone https://github.com/Moinvyrn/Glitch-Boy.git
   ```
3. In Unity Hub choose **Add project from disk** and select the `Downloads/Glitch-Boy-main` folder.
4. Open `Assets/Scenes/MineMenu.unity` and press Play. The build settings list `MineMenu` then `SampleScene`, so **Play** in the menu loads level 1.

## Credits

The game code in `Assets/Scripts/` is original. The project also includes third-party assets that keep their own licenses and are not covered by this repo's license:

- *SunnyLand Artwork* environment and sprite pack
- *Main menu with parallax FREE* (Unity Asset Store)
- *Hand-Drawn Line Art Character Animations Pack* (`Assets/Character_v1`, Unity Asset Store)
- TextMesh Pro and its examples (Unity)
- Sound effects and music clips in `Assets/Sounds/`

## About

Built by Mueen Aly, a mobile developer working with Flutter, Swift and Kotlin.
Portfolio: https://portfolio.mwien.com · GitHub: https://github.com/Moinvyrn

## License

The original code is released under the [MIT License](LICENSE). Third-party assets listed under Credits are excluded.
