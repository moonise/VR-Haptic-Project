# VR Haptic Feedback in Unity

An individual university VR project by **Munise Aydogdu**, developed during the FH Aachen VR/AR practical course using the university's haptic equipment.

The project connects virtual interactions to physical feedback through **bHaptics**. Grabbing an object triggers a left- or right-hand haptic event. Virtual explosions trigger a vest effect whose intensity and position depend on the explosion's location relative to the player.

## Features

- **Hand-specific grab feedback:** `HapticGrab` handles XR selection events and plays `grab_left` or `grab_right` according to the interactor's handedness, with an object-name fallback.
- **Spatial explosion feedback:** `HapticExplosion` calculates a horizontal angle, a clamped vertical offset and a distance-based intensity before playing `impact_vest`.
- **Distance attenuation:** explosion intensity decreases linearly to zero at 5 metres.
- **Repeated explosion events:** `ExplosionSpawner` creates explosions every two seconds at random horizontal distances of 1–3 metres from the main camera, with randomized world-space heights between 0 and 2 metres.

## Technologies

Unity, C#, XR Interaction Toolkit, OpenXR and the bHaptics SDK2.

Recorded project versions:

| Dependency | Version |
| --- | --- |
| Unity Editor | 6000.6.2f1 |
| XR Interaction Toolkit | 3.6.0 |
| OpenXR Plugin | 1.18.0 |
| XR Hands | 1.9.0 |
| Input System | 1.20.0 |

## Open and inspect

1. Clone or download the repository.
2. Add the **repository root** to Unity Hub: it contains `Assets`, `Packages` and `ProjectSettings`.
3. Open it with the editor version recorded in `ProjectSettings/ProjectVersion.txt` and let Unity restore packages.
4. Open **`Assets/Scenes/VR.unity`**, which is enabled in the committed build settings.
5. Inspect the scripts in **`Assets/Scripts`** and the bHaptics configuration under **`Assets/Bhaptics`**.

## Hardware and setup

Physical feedback requires compatible bHaptics equipment, the appropriate bHaptics runtime/player setup and the corresponding event configuration. A VR headset/runtime and correctly configured XR input are also required for the intended VR interaction flow.

When configuring the project, check that:

- The XR grab interactable's **Select Entered** event is connected to `HapticGrab.OnGrab`.
- The bHaptics event configuration contains `grab_left`, `grab_right` and `impact_vest`.
- An explosion prefab is assigned to `ExplosionSpawner` and contains `HapticExplosion`.
- An active camera is tagged **MainCamera**; the explosion scripts use `Camera.main`.
- The XR provider and target platform match the available hardware.

The exact tested headset and haptic-device models have not yet been documented. No new headset test, hardware validation or Unity build was performed while preparing this README. Physical haptic feedback cannot be demonstrated by running the scene in the editor without the required equipment.

## Application scripts

| File | Purpose |
| --- | --- |
| `Assets/Scripts/HapticGrab.cs` | Hand-specific feedback on XR grabbing. |
| `Assets/Scripts/HapticExplosion.cs` | Distance-, direction- and height-dependent vest feedback. |
| `Assets/Scripts/Explosionspawner.cs` | Periodic creation of virtual explosions near the player. |

## Project context

This is a university learning prototype built with Unity/XR template content and the bHaptics SDK. The application-specific work focuses on connecting XR events to haptic effects and calculating spatial feedback parameters. Unity samples, template scripts and the bHaptics SDK retain their respective authorship.

Related work:

- [Unity VR Interaction Lab](https://github.com/moonise/VR-AR-Projects): basic grabbing and teleportation exercise.
- [Unity Powerwall](https://github.com/moonise/Unity-Powerwall): interactive target placement and colour-change exercise.
- [Unity AR Prototype](https://github.com/moonise/Unity-AR-Prototype): AR surface placement and work-in-progress QR/video scripts.
