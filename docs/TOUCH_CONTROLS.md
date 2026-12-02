# Touch controls

The customizable touch controller is SpaghettiPad's default on iPhone and
iPad. The original fixed overlay remains available through **Settings >
Controls > Legacy Touch Controls**.

## Layout and mapping

The current controller is arranged for landscape play:

- **Left:** L and Z above the full-analog control stick.
- **Right:** Z and R above A and B, plus Start and the four C buttons.
- **Menu:** the persistent `•••` button opens settings and stays reachable
  when gameplay controls are hidden.
- **Layout editor:** use **Settings → Controls → Customize Touch Layout** to
  move controls, resize them from 70% to 150%, or hide unused buttons.
- **Touch toggle:** use **Settings → Controls → Touch Controls** to hide or
  restore the gameplay overlay.
- **Legacy toggle:** use **Settings → Controls → Legacy Touch Controls** to
  restore the original fixed layout without customization or A hold assist.
- **Tilt:** opt-in steering, sensitivity, and recenter controls are under
  **Settings → Controls**.

Touch is not painted over the whole display. Empty space still belongs to the
game, and Start is deliberately separated from the action controls. The touch
D-pad is intentionally omitted because Mario Kart 64's normal racing controls
do not use it. Opening the menu releases held input and hides the gameplay
controls. Closing it restores them only when Touch Controls is enabled.

| Touch control | Mario Kart 64 action |
|---|---|
| Analog stick | Steer and navigate |
| A | Accelerate / confirm; race-only hold assist |
| B | Brake, reverse / cancel |
| Z | Use or hold an item |
| R | Hop, drift, and powerslide |
| L | Cycle the race display |
| Start | Pause / start |
| C buttons | Camera and display controls used by the game |
| `•••` | Open or close the SpaghettiKart menu |

## Floating steering stick

During normal play, the steering stick is invisible until touched. Touch down
in the generous zone around its saved left-side position to place the stick
under your thumb, then drag to steer. Touch-down is neutral; lifting or
cancelling releases steering and hides the stick. Nearby buttons keep priority
and a second finger cannot take over an active steering touch.

The layout editor still shows the resting stick. Moving it changes the pickup
zone; resizing it changes steering travel. Legacy Touch Controls retains the
original visible, fixed-center stick.

## Customize the layout

1. Open **Settings > Controls**.
2. Leave **Touch Controls** enabled.
3. Leave **Legacy Touch Controls** disabled.
4. Select **Customize Touch Layout**.

The native editor closes Settings and shows every control over the game:

- drag a control to move it;
- select a control and use **Size** to scale it from 70% to 150%;
- use **Hide** for controls that are not needed;
- use **Reset** to restore the default layout;
- use **Done** to save and return to play.

Phone and tablet layouts are stored separately in the app container. Layouts
saved by the earlier experimental build migrate automatically. Hidden controls
remain faintly visible in the editor so they can always be selected and
restored. Steering cannot be hidden, and the menu button remains fixed so the
layout cannot strand the user outside Settings.

The tablet defaults use the layout physically accepted on a 12.9-inch iPad
Pro: A is 111%, the steering-side Z is 124%, the left cluster follows the
steering grip, and the right face/shoulder controls are grouped for racing.
Normalized positions adapt that arrangement to other iPad sizes.

The phone defaults use the layout physically tuned during a Grand Prix on an
iPhone 14: the steering-side L/Z pair and stick are enlarged, the racing
buttons form a lower-right thumb cluster, and the C controls remain above that
cluster. The fixed menu respects the landscape safe area, with Start directly
underneath it.

## A hold assist

During a race, hold **A** for 0.65 seconds and then lift your finger to keep
accelerating. A short haptic and the `A •` label indicate that it is held.
Tap A again to release it.

The assist is intentionally limited to A:

- **Z always remains momentary** because it uses items;
- **R always remains momentary** because it jumps and power-slides;
- all other buttons retain their existing press/release behavior.

A is force-released when the race ends, Settings opens, the app backgrounds,
a physical controller takes over, touch controls are disabled, or Legacy
Touch Controls is enabled.

## Legacy controls

Enable **Legacy Touch Controls** to restore the original fixed overlay.
Customization and A hold assist are unavailable in legacy mode. Disabling the
toggle returns to the saved customizable layout.

## Validation boundary

- Compact-phone and 11-inch iPad layouts have been inspected at full
  screenshot resolution, including visible gaps between adjacent controls.
- The editor's Hide, Reset, and Done behavior has been exercised in the iPad
  Simulator.
- On a physical 12.9-inch iPad Pro, layout movement, A and Z resizing, hiding
  controls, returning to a live race, engaging A hold assist, and tapping A to
  release it were exercised successfully on 2026-07-29.
- On a physical iPhone 14, the customizable controls, A hold assist, texture
  pack, Grand Prix play, safe-area menu placement, Start alignment, and the
  promoted phone default were exercised and accepted on 2026-07-29.
- A full touch-only Grand Prix remains open.

The floating-stick UIKit regression runs with `scripts/test-floating-stick.py`
on a booted iOS Simulator (select one with `SIMULATOR_DEVICE`). It covers
pickup, centering, clamping, touch ownership, release/cancellation, editing,
resizing, button priority and legacy steering. Physical feel remains an
owner acceptance check for the new candidate.
