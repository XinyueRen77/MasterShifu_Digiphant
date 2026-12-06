# Master Shifu — Three people, one elephant

**Team Master Shifu:** Leta Wang, Helen Chen and Xinyue Ren

Three performers help an apprentice kung fu elephant pass his mountain trials. They share one webcam and one character: one player drives, one performs the moves, and one steers.

[Watch the performance](https://youtu.be/uxwwsOSnuXU) · [Presentation and portfolio spread](https://www.figma.com/deck/Nh1ludVsvpsubRU6bkdAWd) · [FigJam concept board](https://www.figma.com/board/stpZxFNnDMo9g62LxjnN5n/plan?node-id=0-1&t=ugNZKCC7GBYNhRjG-1) · [Design journal, Weeks 13–14](https://nap-stock-87188282.figma.site)

[Team Google Drive — performance video and demonstration document](https://drive.google.com/drive/folders/1EUl3Fm9mhafsZY2InIUC94jzJfyBP5CR?usp=sharing)

## From a movement sketch to a shared character

We started on FigJam with three movement studies: a quick sidestep, a front-foot kick and a shake that travelled through the elephant’s shoulders, ears and trunk. The kick gave us a simple design question. If someone in front of a webcam made a gesture, could another person tell from the elephant and its target that the kick had landed?

On the original Unity grid, one performer opened a palm to walk and turned their head to steer. The grid let us see whether the elephant actually crossed the floor. In the mountain courtyard, wooden posts, a raised platform and kick targets gave those movements a purpose. During an early three-person rehearsal, the elephant changed direction near the posts while the checkpoint stayed at 2/7. We could see bodies moving in both worlds, but reaching the marker also required the players to coordinate their timing.

In the final performance, we divided travel, actions and heading across three camera zones. P2’s two-fist kick brought the input into the upper-body camera frame. After the fourth target fell, the performers flew to the temple together. P2 offered a fist-and-palm salute, and the elephant lifted its trunk in reply.

The default branch preserves the early solo prototype. Open the [three-person performance branch](https://github.com/XinyueRen77/MasterShifu_Digiphant/tree/codex/mountain-gate-trials) for the final scene and controls.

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

---

## Early solo prototype on main

# DigitalTwin · DigiPhant

Unity 6000.6.10f1（URP 17.6.0）。打开 `Assets/DigiPhant/Scenes/DigiPhant.unity`。
运行、校准、录制和验证记录见 [DIGIPHANT_SETUP.md](DIGIPHANT_SETUP.md)。

## 从干净检出恢复资源

在项目根目录运行以下命令。使用 Apple Silicon Mac 上的 Python 3.13 或兼容版本。
这些命令面向干净检出，若本地已有资源，先检查差异并保留本地修改。

```sh
git clone https://github.com/kommanderpi/studentstarter.git DigiPhantStarter
git -C DigiPhantStarter checkout --detach 4e6dab5271c618d1c0bfb2022c41c0d37cd8d69f
cp -R DigiPhantStarter/Elephant Assets/Elephant
cp DigiPhantStarter/Elephant.meta Assets/Elephant.meta
python3 -m venv DigiPhantStarter/Tracking/.venv
DigiPhantStarter/Tracking/.venv/bin/python -m pip install -r DigiPhantStarter/Tracking/requirements.txt
```

姿态模型随 starter 位于 `DigiPhantStarter/Tracking/pose_landmarker_full.task`。
然后在 Unity 中打开项目和上述场景。场景、DigiPhant 脚本和元数据已纳入本仓库。
团队版演出视频验收并上传 Drive 后，将观看链接添加到此处。

## MediaPipe 手势驾驶

在项目根目录运行一次，下载 Google 的 Gesture Recognizer 模型：

```sh
curl -fL https://storage.googleapis.com/mediapipe-models/gesture_recognizer/gesture_recognizer/float16/1/gesture_recognizer.task -o DigiPhantStarter/Tracking/gesture_recognizer.task
```

打开 DigiPhant 场景，按 **Play**，选人数、追踪模式和 **Camera**，
勾选 **P1 right-hand driving**。手势驾驶在识别到 P1 后即可使用。身体骨骼控制与录制仍需设定 10 秒中立姿势。单人试玩可选 **1 → Seated / upper body**。
右手保持在画面内，正对镜头。三人模式下只有 P1 的右手负责驾驶，其他身体动作仍按原分工控制骨骼。

| P1 右手 | 大象 |
| --- | --- |
| 张掌 | 前行，播放走路动画 |
| 握拳 | 后退，播放倒退动画 |
| 张掌或握拳，同时向自己的左边或右边转头 | 按转头幅度向同一侧转向 |
| 只伸食指朝上 | 跳一次。手势释放后可再跳 |
| 只伸食指朝下 | 播放 `lay` 下蹲，松开回到站姿 |
| 其它手势或手离开画面 | 停止移动 |

头朝正前方时沿直线行进。方向以 P1 自己的左右为准。转向由鼻尖相对双眼的位置估计，脸部关键点不可见时回到直行。
跳跃使用运行时抛物线和已有的跑步姿态，前进中起跳可保留起跳时的前进速度。
取消勾选可恢复原来的身体驾驶。若刚下载完模型，重新进入 Play 或点击预览的 **Retry**。

Unity 编辑器自动运行本仓库的 `Tracking/bridge.py`，继续使用 starter 的环境和姿态模型。
Gesture Recognizer 复用同一张相机帧，使用姿态追踪的 P1 右腕定位驾驶者。
官方模型 SHA-256 为 `97952348cf6a6a4915c2ea1496b4b37ebabc50cbbf80571435643c455f2b0482`。
