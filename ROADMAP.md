# OpenMuscle-AR Roadmap

Phased plan for the AR/VR side of OpenMuscle. The further out a phase, the more speculative — earlier phases (v1, v2) have been scoped in detail; later phases (v3+) are sketches that get sharpened as they approach.

## v1 — WebXR client (current, lives in OpenMuscle-Software) ✅

**Status:** shipped on `feat/quest-vr-v1`, PR open at [Open-Muscle/OpenMuscle-Software#1](https://github.com/Open-Muscle/OpenMuscle-Software/pull/1).

WebXR app served by `openmuscle web` (Python FastAPI). Runs in Quest Browser. Two modes:

- **VR mode** (`?mode=vr`): fully immersive, black background, deliberate gesture training in a controlled space
- **AR mode** (`?mode=ar`): passthrough, real workspace visible, field-capture during natural activities (cooking, typing, woodworking, …)

Quest hand tracking → ML ground-truth labels via `/ws/quest` WebSocket → synthesized into `device_type: "quest_hand"` packets on the server → paired with FlexGrid frames in the existing recorder.

**Includes**: heatmap panel, ghost predicted hand, REAL vs PRED bars, drag-movable panels, collapse-to-STOP while recording, sync slate for video pairing, 6-button menu (REC / SESSION / PREDICT / TRAIN / RECENTER / EXIT VR), one-click launcher (`start-vr.bat`), full operator docs.

**Constraints**: requires a PC on the LAN (server). Quest connects via Wi-Fi (HTTPS via mkcert) or USB (`adb reverse` + plain HTTP).

---

## v2 — Native Quest APK (next, planned in this repo)

**Status:** scoped, not started. Triggered by either: (a) WebXR limitations bite (Web Bluetooth still disabled on Quest Browser, screen-record sync drift becomes a problem, etc.) or (b) someone wants to leave Wi-Fi range during capture.

Unity + Meta XR Core SDK project. Major surface:

- **Native passthrough** via `OVRPassthroughLayer` (Meta XR SDK)
- **BLE direct from FlexGrid** via Android `BluetoothGatt` API (eliminates the PC bridge — bracelet → headset directly)
  - Requires FlexGridV3-Firmware to add a BLE GATT service exposing the sensor matrix as a characteristic
- **On-device sensor logger** writing CSV to headset storage (no PC needed for capture)
- **On-device video recording** via Unity Recorder package or Meta's screen-capture API
- **Sync between sensor + video built into the app** rather than relying on Quest's built-in screen recorder + post-hoc clock pairing
- **Standalone APK** that can be deployed via ADB or eventually the Meta Store

**Estimated effort:** 2-3 weeks of focused Unity + Meta XR work, plus a companion desktop labeling tool to scrub video and tag time ranges.

Design exploration: see [docs/design-explorations/v2-native-apk.md](docs/design-explorations/v2-native-apk.md) (TBD — port from scoping doc).

---

## v3 — Companion labeling tool

**Status:** identified, not designed.

Desktop app (likely Electron or web-based) that takes a `(MP4, CSV)` pair from a v2 capture, lets the operator scrub the video and tag time ranges with gesture labels (`typing`, `stirring`, `idle`, etc.), and exports to the existing training-pipeline CSV format. Fills the gap where Quest hand-tracking couldn't see the hands (occlusion, out-of-FOV) and the operator needs to add coarse-grained labels for those frames.

---

## v4 — Cross-platform AR (speculative)

**Status:** distant.

Apple Vision Pro support (visionOS), HoloLens (now discontinued but research-relevant), Android XR. Same OpenMuscle protocol (or its successor) ingested by whatever platform-native equivalent of the WebXR client exists.

---

## v5+ — Things we haven't thought through yet

- Two-handed FlexGrid setups (separate bracelets per arm, both predicted)
- Body-tracking as additional ML labels (not just hands)
- Eye-gaze for menu interaction (Quest 3 has eye tracking in Pro)
- Multi-user shared capture sessions (operator + observer)

---

## How to add something to the roadmap

Open an issue in this repo with the `roadmap` label, sketch the use case, link relevant prior art, and tag the relevant phase if it's an extension of an existing one. PRs to ROADMAP.md welcome for items that have been discussed.
