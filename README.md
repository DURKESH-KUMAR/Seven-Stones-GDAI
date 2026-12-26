# Seven Stones

> A 3D digital version of the traditional Indian game Seven Stones (Lagori), built in Unity.

In the traditional game one team knocks down a stack of stones and tries to rebuild it while the other team defends. This version is in development for the Game Development and Artificial Intelligence (GDAI) curriculum. Character movement and object pickup are in place, along with a UI scene and an early networking scene.

## Features

- State-based character with idle, walk, sprint and jump
- Shrink ability
- Picking up objects
- Attacker and Builder team roles defined in the player code
- Cinemachine camera and Input System controls
- Rain effects and a park environment

## Files

- `Assets/Vishal/CharacterController_Vishal.cs` - main character controller
- `Assets/Vishal/Interact.cs` - object pickup
- `Assets/Vishal/TestScene.unity` - gameplay test scene
- `Assets/Scripts/Player/PlayerMovement.cs` - simple movement script
- `Assets/Scenes/` - UI and Network scenes
- `Assets/RainMaker/` - rain effect asset

## Getting started

```bash
git clone https://github.com/DURKESH-KUMAR/Seven-Stones-GDAI.git
cd Seven-Stones-GDAI
```

1. Install Unity **6000.3.21f1** through Unity Hub.
2. In Unity Hub choose **Add project from disk** and select the project folder.
3. Open `Assets/Vishal/TestScene.unity` and press **Play**.

## License

Shared for educational, research and portfolio purposes. Unless otherwise specified, all content remains the property of the repository owner.

## Author

**Durkesh Kumar S** - [GitHub](https://github.com/DURKESH-KUMAR) | [LinkedIn](https://www.linkedin.com/in/durkeshkumar)
