# Master Shifu — Three people, one elephant

**Team Master Shifu:** Leta Wang, Helen Chen and Xinyue Ren

Three performers help an apprentice kung fu elephant pass his mountain trials. They share one webcam and one character: one player drives, one performs the moves, and one steers.

[Watch the performance](https://youtu.be/uxwwsOSnuXU) · [Presentation and portfolio spread](https://www.figma.com/deck/Nh1ludVsvpsubRU6bkdAWd) · [FigJam concept board](https://www.figma.com/board/stpZxFNnDMo9g62LxjnN5n/plan?node-id=0-1&t=ugNZKCC7GBYNhRjG-1) · [Design journal, Weeks 13–14](https://nap-stock-87188282.figma.site)

[Team Google Drive — performance video and demonstration document](https://drive.google.com/drive/folders/1EUl3Fm9mhafsZY2InIUC94jzJfyBP5CR?usp=sharing)

## From a movement sketch to a shared character

We started on FigJam with three movement studies: a quick sidestep, a front-foot kick and a shake that travelled through the elephant’s shoulders, ears and trunk. The kick gave us a simple design question. If someone in front of a webcam made a gesture, could another person tell from the elephant and its target that the kick had landed?

![Elephant on the plain Unity reference grid](Docs/Journal/solo-grid.jpg)

*Week 13. The reconstructed reference stage gave us grid lines to measure how far the elephant moved.*

On the original Unity grid, one performer opened a palm to walk and turned their head to steer. The grid let us see whether the elephant actually crossed the floor. In the mountain courtyard, wooden posts, a raised platform and kick targets gave those movements a purpose. During an early three-person rehearsal, the elephant changed direction near the posts while the checkpoint stayed at 2/7. We could see bodies moving in both worlds, but reaching the marker also required the players to coordinate their timing.

![Three people in the live camera preview beside the wooden dummy course](Docs/Journal/team-rehearsal.jpg)

*December 1 rehearsal. The preview shows three performers while the course counter stays at 2/7.*

In the final performance, we divided travel, actions and heading across three camera zones. P2’s two-fist kick brought the input into the upper-body camera frame. After the fourth target fell, the performers flew to the temple together. P2 offered a fist-and-palm salute, and the elephant lifted its trunk in reply.

The default branch preserves the early solo prototype. Open the [three-person performance branch](https://github.com/XinyueRen77/MasterShifu_Digiphant/tree/codex/mountain-gate-trials) for the final scene and controls.

[![The three performers raise their arms as the elephant flies toward the temple](Docs/Journal/final-flight.jpg)](https://youtu.be/uxwwsOSnuXU)

*Final performance. The ambush counter reads 4/4 as the team flies to the temple.* [Watch the film on YouTube](https://youtu.be/uxwwsOSnuXU) or [open the video folder on Google Drive](https://drive.google.com/drive/folders/15_TGJDhFeNMotfrPn9UKqOZmD5xsDz67).

## Play the final three-person version

Follow the [setup and camera instructions](https://github.com/XinyueRen77/MasterShifu_Digiphant/blob/codex/mountain-gate-trials/DIGIPHANT_SETUP.md), then open **Assets/StudentWork/Scenes/DigiPhant_KungFu.unity** in Unity. Use the colored zones in the camera preview to find your role.

| Camera zone | Your movement | Elephant response |
| --- | --- | --- |
| P1 · Green · Left | Open a palm / close a fist | Walk forward / backward |
| P2 · Blue · Middle | Point up / point down | Jump / crouch |
| P2 · Blue · Middle | Make two fists while facing a target with the elephant | Kick with the elephant’s front foot |
| P3 · Orange · Right | Aim an open palm left or right | Steer in the direction of the palm |
| All three | Raise both arms overhead together | Take flight |
| P2 · At the temple | Bring a fist and an open palm together at chest height | The elephant returns the salute |

For the platform, release the jump gesture before pointing up again. For a kick to count, bring the elephant within reach of the active target and face it. The trial counter records successful hits.

## How the webcam drives the rig

The Python bridge reads one camera frame and evaluates the three player zones. MediaPipe hand and pose landmarks supply travel, steering, special actions and the group flight signal. The bridge sends the commands to Unity, where the locomotion controller animates the elephant and the trial script checks position, height and facing.

[Python bridge](https://github.com/XinyueRen77/MasterShifu_Digiphant/blob/codex/mountain-gate-trials/Tracking/bridge.py) · [Gesture mappings](https://github.com/XinyueRen77/MasterShifu_Digiphant/blob/codex/mountain-gate-trials/Tracking/hand_gestures.py) · [Unity locomotion](https://github.com/XinyueRen77/MasterShifu_Digiphant/blob/codex/mountain-gate-trials/Assets/DigiPhant/Runtime/DigiPhantLocomotion.cs) · [Trial logic](https://github.com/XinyueRen77/MasterShifu_Digiphant/blob/codex/mountain-gate-trials/Assets/StudentWork/KungFuDojo/WoodenDummyTrial.cs) · [Temple finale](https://github.com/XinyueRen77/MasterShifu_Digiphant/blob/codex/mountain-gate-trials/Assets/StudentWork/KungFuDojo/DigiPhantFinale.cs)

The [performance snapshot](https://github.com/XinyueRen77/MasterShifu_Digiphant/tree/6656eb719be26e0e32f5a8ad3661d1fe33096a40) preserves the code used for this version. Recover the supplied elephant assets and pose model from the pinned starter using the setup guide.

## Group reflection


**Tested improvement.** We changed P2’s kick from a leg gesture to two fists, so the camera could capture the input with the player’s upper body in frame. In the final recorded run, the team cleared all four targets.

**Remaining limitation.** During rehearsal, the elephant moved near the wooden posts while the checkpoint stayed at 2/7. The players could see their tracking preview, but could not tell whether to repeat the gesture or reposition the elephant. We would display the recognized command beside the condition needed to advance.

## Early solo prototype on main

Open `Assets/DigiPhant/Scenes/DigiPhant.unity` for the original grid experiment. In solo mode an open palm moved the elephant forward and a fist reversed it. Turning the head while holding a travel gesture steered the elephant. Pointing up triggered a jump; pointing down lowered the elephant. See the [setup notes](DIGIPHANT_SETUP.md) for calibration and recording.
