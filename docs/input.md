# Window and input checks on macOS ARM64

The macOS host uses AppKit, GameController and Metal. The [desktop API](../src/desktop.blood) and [input state](../src/input.blood) expose the same session through scoped calls and explicit values. Call the native host on the main thread. The application owns the window handle. Treat it as borrowed until the window closes.

## Frame boundaries

`EndDrawing` submits work, paces the frame and polls the next input snapshot. For a manual loop, `SwapScreenBuffer` submits the recorder and `PollInputEvents` advances input. Avoid polling twice in one frame. `EnableEventWaiting` blocks the first fetch until an event arrives. The rest of the queue drains without blocking.

The high-DPI flag selects the display backing scale. The default scale is one. Resizing updates the logical dimensions and the Metal drawable follows on presentation. Fullscreen covers the current display and auto-hides the menu bar and Dock for the app. Borderless mode preserves the system presentation settings. Neither mode changes the physical display resolution. The host restores the window frame and presentation settings when leaving fullscreen.

## Recording and replay

Supply a fresh list to start a new recording. Stop returns an owned snapshot. The following calls run inside the native window scope.

```blood
bloodray.SetAutomationEventList(bloodray.AutomationEventList {})
bloodray.SetAutomationEventBaseFrame(0)
bloodray.StartAutomationEventRecording()
// Run the application loop here.
let events = bloodray.StopAutomationEventRecording()
let replay = bloodray.Replay.new()
replay.step(events)
let first_frame = replay.input.key_pressed(bloodray.KEY_A)
```

Advance `Replay.step` once per frame, including frames without events. This headless path changes input only. Use `PlayAutomationEvent` in the window scope to dispatch individual events, including window actions. Review external recordings before dispatch. A recording can resize or close the window, change pacing or request a screenshot. The screenshot action uses the last presented scene and skips existing numbered PNG paths. `TakeScreenshot` accepts PNG and TGA paths.

`ExportAutomationEventList` and `LoadAutomationEventList` use the file service. The text format stores raylib events in frame order. Additional text, focus and repeat events use `#bloodray` comments so raylib ignores them. The recorder stops at 16,384 records. The decoder rejects unsorted frames, count mismatches and overflowing numbers. Native playback updates touch positions independently of the number of live contacts.

## Evidence

| Check | Result |
| --- | --- |
| Display comparison | Bloodray and the pinned raylib build both reported 2056 × 1329 logical units, 344 × 222 mm and 120 Hz. The native reference measured 120 pixels for a 120-point window by default and 240 pixels with high DPI. The Blood probe checks both scale modes. |
| Lifecycle | Both scene smoke runs opened, resized and closed three test windows, then rendered, resized, minimized, restored, closed and reopened the scene window. The probes also exercised fullscreen, borderless, maximize, restore and hiding. |
| Keyboard | An application-local AppKit event passed through event waiting, press, hold, release, recording and replay. A text client held marked text and committed Chinese text and a supplementary Unicode scalar. Controlled tests replayed repeats and focus loss and recovery. |
| Data exchange | A private pasteboard preserved Unicode text, PNG and TIFF pixel samples. A synthetic file list went through the drop receiver and was consumed once. The general clipboard was left untouched. |
| Controller and gestures | Reference automation exercised connection, button, axis and disconnection events. Blood tests cover dead zones, remapping, multiple touch contacts, tap, double tap, hold, drag, swipe and pinch. |
| Rendering | Both native smoke scenes passed with Metal validation enabled. All seven offscreen comparisons reported zero mismatches. |

## Qualification limits

One built-in display and zero controllers were reported. Physical gamepad connection and removal, moving between displays, live multitouch and actual Finder drags are untested. Full interactive input method and keyboard layout coverage remains open. Key names use the reference US layout until a printable unmodified event supplies a local label.

The native host tracks up to four extended GameController profiles. Mapping overrides support product-name matches and button assignments on the normalized profile. Raw joystick GUIDs, hats and arbitrary axis remapping are outside that adapter. The pinned macOS build reports vibration as unavailable. The compatibility call issues a warning and the explicit host operation returns false. No hardware vibration was attempted.

Gesture recognition uses normalized contact positions and elapsed time. Exact thresholds across devices remain unqualified. Window icons use the application icon on macOS. MSAA and interlace hints do not select new Metal pipelines. The coverage report counts declarations and reference samples separately from full behavioral qualification.
