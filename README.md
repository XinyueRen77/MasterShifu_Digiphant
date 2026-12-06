# Master Shifu: DigiPhant

Three performers use one webcam to guide an elephant through a kung fu obstacle course in Unity. Leta controls forward and backward travel, Xinyue Ren triggers jumps, lying down, and kicks, and Helen steers. All three can raise their arms together to send the elephant flying to the temple.

- **Team:** Master Shifu
- **Performers:** Leta (P1), Xinyue Ren (P2), and Helen (P3)

## Run the performance scene

Use Unity Personal with Unity **6000.6.10f1**. Follow [DIGIPHANT_SETUP.md](DIGIPHANT_SETUP.md) to restore the pinned starter assets and set up the camera bridge. Then open `Assets/StudentWork/Scenes/DigiPhant_KungFu.unity` and press Play. The camera bridge starts from the Unity Editor.

## Demo and documentation

- **Performance recording:** `Demo_VIdeo.mp4`, distributed separately through the team Google Drive. The shared recording URL has not been added here yet.
- [Demonstration and performer mappings](https://docs.google.com/document/d/1ED4diLD3eeTfjPX1OaHNDFHISm7QejqljIzKeCRxeIE/edit)
- [Portfolio spread and system diagram](https://www.figma.com/design/m7uHZCaN1BfqYVwvBomvPe/DigitalTwin-Present?node-id=3-17)
- [Process journal](https://www.figma.com/board/lusHFv9tcDGrYukXlxgpMi/TDF-Weekly-Journal?node-id=356-532)

## Group reflection

**Tested improvement.** With three people moving in a single camera image, gestures could be attributed to the wrong player. We split the preview into fixed player zones and assigned each zone its own commands. In the team recording, the green and orange inputs can work together to move and steer the elephant through the course while Xinyue uses the blue zone for action cues.

**Remaining limitation.** The fixed zones depend on the performers holding their positions. If a hand crosses into a neighbor's zone or is blocked from view, recognition can drop or be assigned to the wrong zone. This is especially noticeable when several people raise their hands at once.
