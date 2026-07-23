# Hockey Game 2D

`Hockey Game 2D` is a Unity-based arcade-style air hockey project with touch controls, single-player and local multiplayer support, AI difficulty levels, score tracking, and scene-based game flow.

## Project Overview

The project is organized into two core scenes:

- **Menu scene**: mode and difficulty selection
- **Main scene**: gameplay, scoring, UI, and restart flow

Key gameplay systems include:

- Touch-driven paddle control
- AI opponent behavior for single-player mode
- Local multiplayer support using two player paddles
- Goal detection and score updates
- Win/lose restart canvas when max score is reached

## Tech Stack

- **Engine**: Unity `2021.3.4f1`
- **Language**: C#
- **Packages**: Unity 2D, UI, TextMeshPro, Unity Ads, Unity Test Framework (installed)

## Getting Started

### Prerequisites

- Unity Hub
- Unity Editor `2021.3.4f1` (project version from `ProjectSettings/ProjectVersion.txt`)

### Open the Project

1. Open Unity Hub.
2. Select **Open** and choose the cloned repository root directory.
3. Open the project with Unity `2021.3.4f1`.

### Run the Game

1. Open `Assets/Scenes/Menu.unity`.
2. Press **Play** in the Unity Editor.
3. Choose:
   - Multiplayer toggle (single-player or local multiplayer)
   - AI difficulty (Easy / Medium / Hard) when single-player is selected
4. Start the match from the menu.

## Controls

Gameplay input is touch-based:

- Touch and drag a paddle to move it within its allowed boundary.
- In multiplayer mode, each player controls one paddle independently.

If testing in-editor without touch hardware, use Unity Remote or a touch-enabled device build.

## Gameplay Rules

- A goal increments the opponent's score.
- The puck resets after a short delay following each goal.
- A restart/win-lose UI appears when either side reaches the configured max score.
- The menu allows returning to game setup and restarting play.

## Ads Behavior

The project includes an interstitial ad script (`InterstitialAdsScript`) that:

- Initializes Unity Ads in test mode
- Attempts to show an ad before loading the gameplay scene
- Loads the gameplay scene even if ad display is skipped or unavailable

## Project Structure

Top-level directories:

- `Assets/` - scenes, scripts, art, sounds, resources, plugins
- `Packages/` - Unity package manifest and lock data
- `ProjectSettings/` - Unity editor and project configuration

Script layout:

- `Assets/Scripts/MenuScene/`
  - `MenuManager.cs` - menu UI logic and game option selection
  - `GameValues.cs` - static game mode and difficulty values
- `Assets/Scripts/MainScene/`
  - `PlayerController.cs` / `PlayerMovement.cs` - player input and movement
  - `AiScript.cs` - AI paddle behavior and difficulty speed
  - `PuckScript.cs` - puck collisions, goal handling, reset
  - `ScoreScript.cs` - score tracking and win condition checks
  - `UiManager.cs` / `AudioManager.cs` - UI transitions and audio playback
  - `Types/` - shared gameplay types/interfaces
- `Assets/Scripts/InterstitialAdsScript.cs` - ad handling and scene transition

## Testing and Validation

There are currently no repository-level automated test scripts or CI test commands defined in this clone. Validation is primarily done by running scenes in the Unity Editor and verifying:

- Menu selections correctly affect gameplay mode/difficulty
- Paddle movement and puck physics behave as expected
- Goals update score and trigger restart UI at max score

## Notes

- This repository is focused on a Unity Editor workflow rather than command-line build scripts.
- Keep Unity version aligned with project settings to avoid serialization and import issues.
