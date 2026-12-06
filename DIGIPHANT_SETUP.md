# DigiPhant setup

## 1. Restore the starter assets

Use Unity Personal with Unity **6000.6.10f1** and Python **3.13**. The submitted project includes its Unity packages and project settings. Run these commands from the root of a clean checkout before opening Unity. If you already have a starter checkout or restored Elephant assets, check their version and preserve any local changes.

```sh
git clone https://github.com/kommanderpi/studentstarter.git DigiPhantStarter
git -C DigiPhantStarter checkout --detach 4e6dab5271c618d1c0bfb2022c41c0d37cd8d69f
cp -R DigiPhantStarter/Elephant Assets/Elephant
cp DigiPhantStarter/Elephant.meta Assets/Elephant.meta
python3.13 -m venv DigiPhantStarter/Tracking/.venv
DigiPhantStarter/Tracking/.venv/bin/python -m pip install -r Tracking/requirements.txt
curl --fail --location \
  https://storage.googleapis.com/mediapipe-models/gesture_recognizer/gesture_recognizer/float16/1/gesture_recognizer.task \
  --output DigiPhantStarter/Tracking/gesture_recognizer.task
```

Copy the Elephant folder with its original Unity `.meta` files so the scene's references resolve. The pinned starter also supplies `DigiPhantStarter/Tracking/pose_landmarker_full.task` and the recording tools. The additional Gesture Recognizer model is Google's float16 version 1. Its SHA-256 is `97952348cf6a6a4915c2ea1496b4b37ebabc50cbbf80571435643c455f2b0482`.

## 2. Open the performance scene

1. Add the repository root as a project in Unity Hub.
2. Open `Assets/StudentWork/Scenes/DigiPhant_KungFu.unity` and press **Play**. The scene is configured for three performers. The Editor launches this repository's `Tracking/bridge.py` with the starter-folder Python environment.
3. Allow camera access. On macOS, check **System Settings → Privacy & Security → Camera** if capture fails. Confirm the camera is available, then retry or restart Play. Camera index 0 is the default.
4. Face one camera and stand side by side in the preview. Keep shoulders and hands visible, and keep gestures within each colored zone. Rest hands between commands.

| Performer | Gesture | Unity action |
| --- | --- | --- |
| P1 Leta, green, left | Open palm or one fist | Walk forward or backward |
| P2 Xinyue Ren, blue, center | Index finger up, index finger down, or two fists held in front of the chest | Jump, lie down, or kick |
| P3 Helen, orange, right | Angle an open palm left or right | Steer left or right |
| All three | Raise both arms together | Trigger the flight to the temple |
| P2 at the temple | Bring one fist and one open palm together at chest height | Return the salute and trigger the ending |

OpenCV captures the image. MediaPipe Gesture Recognizer supplies hand landmarks and gesture labels. Pose Landmarker tracks body landmarks, including the raised-arm pose. The Python bridge sends signals to Unity over local UDP. The P3 steering dead zone ignores small palm tilts. A ready flight pose suppresses normal hand inputs, and the game checks whether all three players are ready within a short window.

When P3 steers with an open palm and P1 supplies no travel gesture, the bridge also requests forward movement. Lower the steering hand and release the travel gesture to stop. The kick trial checks whether the elephant is facing an active target within reach.

## 3. Recording and repository layout

Keep the Unity Game view and player preview visible when recording. Show each role on its own before the group obstacle-course run. Store the video in the team Drive outside this repository. The starter's `RECORDING.md` documents its capture utility.

- `Assets/StudentWork/Scenes/DigiPhant_KungFu.unity` is the performance scene.
- `Assets/StudentWork/` contains the trials, dojo, and supporting assets.
- `Assets/DigiPhant/` contains the adapted Unity controls and camera bridge launcher.
- `Tracking/` contains the modified Python bridge, hand-gesture logic, tests, and dependency pins.
- `Packages/` and `ProjectSettings/` preserve the Unity project configuration.

Do not commit Unity caches, builds, local Python environments, model downloads, recordings, or intermediate capture frames.
