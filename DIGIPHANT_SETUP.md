# DigiPhant setup on main

For the finished performance, use the [three-player scene and setup guide](https://github.com/XinyueRen77/MasterShifu_Digiphant/blob/codex/mountain-gate-trials/DIGIPHANT_SETUP.md). This branch contains the earlier solo grid scene.

## Restore the solo project

The prototype used Unity 6000.6.10f1, URP 17.6.0 and Python 3.13 on an Apple Silicon Mac. Start from a clean checkout:

```sh
git clone https://github.com/XinyueRen77/MasterShifu_Digiphant.git
cd MasterShifu_Digiphant
git clone https://github.com/kommanderpi/studentstarter.git DigiPhantStarter
git -C DigiPhantStarter checkout --detach 4e6dab5271c618d1c0bfb2022c41c0d37cd8d69f
cp -R DigiPhantStarter/Elephant Assets/Elephant
cp DigiPhantStarter/Elephant.meta Assets/Elephant.meta
python3.13 -m venv DigiPhantStarter/Tracking/.venv
DigiPhantStarter/Tracking/.venv/bin/python -m pip install -r DigiPhantStarter/Tracking/requirements.txt
curl -fL https://storage.googleapis.com/mediapipe-models/gesture_recognizer/gesture_recognizer/float16/1/gesture_recognizer.task -o DigiPhantStarter/Tracking/gesture_recognizer.task
```

Open `Assets/DigiPhant/Scenes/DigiPhant.unity`, press Play, select one performer and enable Camera and P1 right-hand driving. For seated tracking, keep shoulders and hands visible. Allow camera access in macOS and select Retry if the preview stalls.

## Calibration and tracking

For body controls, stand in the assigned camera slot and hold a comfortable neutral pose for the ten-second calibration. Use Test sliders to check the rig independently. If slots swap after players cross, select Reassign people and recalibrate. The original collective rig assigns front legs to P1, hind legs and tail to P2, and head, trunk and ears to P3.

OpenCV captures frames. MediaPipe estimates landmarks locally. The bridge sends movement signals to UDP port 5055 and preview frames to 5057. Unity sends configuration and reset commands to 5056. The reference configuration uses a confidence threshold of 0.5 and a tracking timeout of 0.5 seconds.

## Recording and validation

Keep the Game view visible, select Record performance, then Stop recording and save. The silent camera-and-game recording is written to `Recordings/<session>/performance.mp4`. The starter’s RECORDING.md describes recovery from intermediate frames.

Early checks covered model checksums, Python dependencies, the rig, seated mode, calibration, simulated UDP input, tracking timeout and gait. The solo camera test tracked P1 on camera index 0. The hand-driving extension added three gesture tests alongside the starter’s eleven tests.
