# Physical controllers and local multiplayer

The player overview is in the [README](../README.md). The exact hardware gate
is in [physical-device acceptance](HARDWARE_ACCEPTANCE.md).

## Controller ownership

SpaghettiPad uses libultraship's engine-managed SDL2 game-controller layer and
a pinned controller mapping database. The engine owns `SDL_GameController`
handles by SDL joystick instance ID. The iOS integration installs default SDL
mappings for all four N64 ports. Reconciliation keeps valid ownership stable,
closes detached or identity-mismatched handles, and assigns newly available
controllers to the first free player slot. A sole returning controller therefore
reclaims player 1, while a genuinely additional controller takes player 2 or
the next free slot without moving player 1.

Reconciliation runs at startup, controller add/remove/remap events, foreground
resume, and a bounded active check. Gameplay receives only attached,
identity-matching handles. Releasing stale ownership leaves neutral input. When
a usable controller (left stick plus A, B and Start) owns player 1 and
**Settings › Controls › Auto-hide Touch Controls with Controller** is on (the
default until you change it), the touch overlay and its virtual controller park.
They return when player 1's controller disconnects. **Show Touch Controls** in
the same panel re-attaches the virtual controller and restores the overlay with
the controller still connected. Touch then feeds player 1 alongside it without
taking a player slot, and auto-hide stays off until you turn it back on.
Existing mappings and preferences are not reset, and SDL is not blindly
restarted.

## Default layout

| Physical control | Mario Kart 64 input |
|---|---|
| Left stick | Analog stick / steering |
| South face button (`A` on Xbox) | A / accelerate |
| West face button (`X` on Xbox) | B / brake and reverse |
| Left trigger | Z / use or hold item |
| Right shoulder or trigger | R / hop and drift |
| Left shoulder | L |
| Menu/Start | Start |
| Right stick up/right | C-up/C-right |
| North/east face buttons | C-left/C-down |
| D-pad | N64 D-pad |

That describes the implemented path, not a blanket hardware certification.
Deterministic tests cover missed removal with held input, neutral release,
player-1 reclaim, additional-player assignment, two-controller preservation,
and foreground reconciliation. Automatic button mapping, Bluetooth/wired
sleep and reconnect, rumble, and sustained one-to-four-player sessions still
require physical testing across Xbox, PlayStation, Nintendo, and MFi controller
models.

## Local multiplayer

SpaghettiPad carries four N64 controller ports, deterministic connection-order
assignment, and SpaghettiKart's split-screen modes into the native iOS build.
The touch controller parks itself while a usable hardware controller owns
player 1 and returns when player 1's controller disconnects. A controller on
another player never hides player 1's touch controls.

Four-player selection is working, and two-player split-screen rendering has
been exercised. Full physical-controller Grand Prix, VS, battle, reconnect,
and sustained three/four-player performance remain documented hardware gates.
