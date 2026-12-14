# 21 — Fuzzy Canyon Chase Demo

*🇬🇧 English | [🇺🇦 Українська](../uk/21-Canyon-Chase-Demo.md)*

Open **Plugins → Fuzzy Logic Content → Demo → FuzzyCanyonChase → Maps → FuzzyCanyonChase** and press **Play**. Six drones take off one after another onto a closed track about 891 m long. Watch the first drone descend before a portal, take a bend under a roof, fly around a rock pillar and dive under a bridge. Before the finish the track runs through a narrow vertical cleft about 27 m long. The cleft is narrower than the wingspan, so the drone rolls onto its side and flies through with one wing up and the other down.

| Control | Action |
| --- | --- |
| Right mouse button and mouse movement | Look around the drone. The camera returns behind it on release |
| Mouse wheel | Change the distance to the drone |
| `C` | Switch to the next drone |
| `F` | Toggle between follow and free camera |
| `R` | Show or hide the radar checks of the selected drone |

Click inside the game window to give it focus. The yellow outline shows the body bounds, a green segment a clear path, a red one an obstacle, and a cyan one the chosen aim point.

## Changing The Track

Select **BP_SplineOfCanyon** in the Outliner. Its **Spline** component sets the track line at ground level. Move its points; walls and roofs rebuild in the editor. **Rebuild Canyon** rebuilds by hand. Keep the same **Seed** for a repeatable result.

- **Corridor Half Width** sets the distance from the centreline to each wall. **Width Modifiers** change it smoothly over parts of the track.
- Add an element to **Tunnels**. **Start Ratio** and **Length Ratio** are fractions of the spline length. On this track, for example, 0.43 and 0.019 make a bridge about 17 m long. **Clearance** sets the height of the passage in centimetres, **Thickness** the depth of the roof. On a closed track a section may cross the start.
- **Slots** add a vertical cleft under a solid roof. **Start Ratio** and **Length Ratio** work as for a tunnel. **Width** is the width of the opening in centimetres, **Clearance** its height above the spline, **Thickness** the depth of rock above it, and **Lateral Offset** its offset from the centreline. When **Width** is less than the wingspan, the drone passes the cleft on its side. Place a cleft on a straight.
- **Pillars** place a column with **Distance Ratio**, shift it right or left with **Lateral Offset**, and size it with **Size**. Leave room for the body width and the turn.
- **Block Mesh** sets the shape of the blocks. For a new mesh, check its collision and enable **Used with Instanced Static Meshes** on the material. The scene materials are instances of **M_CanyonRace**.
- **FuzzyDroneRaceDirector** sets the **Route Actor**, the number of vehicles and the intervals between starts. For another track, point it at an actor with a **Spline** component. Vehicles start near the first point. On an open track the radar limits speed before the end of the route.

## How The Radar Chooses A Way Through

`UFuzzyDroneRadarComponent` takes the size and offset of the body from the owner's colliding components in local space. It sweeps an oriented box along the path in successive segments, so it notices an obstacle that would catch only a wing. A separate downward query measures the floor height. No extra sensor sockets are needed.

The spline gives the horizontal direction. When the straight way is blocked, the radar tests several options from the vehicle's current position: down, up, around the side and on the side. The cheapest options are tested first. An option that changes a manoeuvre already chosen costs more (**Commitment Cost**), so a drone does not flip between two detours. The radar measures the height of an obstacle instead of guessing it: it lowers the body onto its top from above. A climb higher than **Max Climb** is not considered; the drone passes such an obstacle beside or beneath it. A check of the higher path holds the climb back under a low roof. Past it the controller returns to cruise height. When room runs short, speed is limited by braking and by the time needed to climb (**Climb Rate**) and to roll onto the side (**Roll Rate**). Along a verified path the vehicle never stops completely and keeps at least **Creep Speed**.

A pass on the side is checked with the roll **Knife Edge Roll**, and the width of a passage with the span the body has at its current roll. Before rolling onto its side, the radar checks that there is room for the roll right where the vehicle is. A pass on the side costs **Knife Edge Cost** more, so the drone chooses it only when the level body does not fit.

When no option along the route is clear, the radar does not wait. It switches to escape mode (`bEscaping`). First it searches above and below the vehicle for a height at which the route ahead is open, such as a low tunnel mouth or the top of a block, and moves the drone there almost in place. When there is no such height, the drone turns to the most open heading and holds it for **Escape Hold Time** seconds. When every heading is closed, the drone rises in place under open sky. A separate watchdog follows actual movement. When the vehicle has not moved for longer than **Stall Timeout**, and traffic ahead is not the reason, the radar forces it up or down until the route opens again.

The Pawn moves itself and also keeps the vehicle from getting stuck. When a step runs into rock, the body slides along it and keeps a gap of a few centimetres. When sliding gets nowhere, the drone performs only the vertical part of the command or steps back from the rock. A new attitude or heading that would swing a wing into rock is accepted together with a small step away from the contact, if that spot is free.

Among neighbours on a shared spline, the one further along the route has right of way. The vehicle behind yields, so two vehicles that end up facing each other after a detour do not wait for each other.

The controller `AFuzzyDroneRacerController` makes four fuzzy decisions. In a Blueprint subclass you can assign your own **Fuzzy System Assets** and select that class in the director's **Controller Class**.

| System | Inputs | Output |
| --- | --- | --- |
| Steering | `OpenBearing`, `SideBalance`, `Front`, `OpenHeight` | `Turn` from −1 to 1 |
| Speed | `Clearance`, `Bend`, `Room` | `Speed` from 0 to 1 |
| Altitude | `HeightError`, `OpenHeight`, `Ceiling`, `Headroom` | `Climb` from −1 to 1 |
| Roll | `Passage` — the narrowest place around and ahead on the chosen path, in wingspans | `Bank` from 0 to 1 |

Empty fields use the built-in rules. The speed command is capped by `SpeedLimit` in cm/s. Under a low roof the controller also limits the roll. The drone checks each actual movement step with its new attitude.

## Connecting Another Vehicle

1. Add **Fuzzy Drone Radar** to the actor. Local X points forward, world Z up. If needed, disable **Auto Size** and set **Manual Half Size** and **Manual Centre** in local centimetres. Call **Refresh Bounds** after the body changes.
2. Check **Trace Channel**. The geometry must block this channel, **Visibility** by default. For a baked track with triangle collision only, enable **Trace Complex**. Set **Braking** to the vehicle's deceleration in cm/s².
3. Pass the route component to **Set Route**. Without it the radar looks for a local way ahead. For a hovercar, disable **Allow Vertical** and handle the suspension separately.
4. In Blueprint, call **Scan** on a timer. In C++, use `Sense(DeltaSeconds, bFresh)` at **Scan Rate Hz**. Apply `OpenBearing`, `OpenHeightOffset` and `SpeedLimit` in your own controller, or implement `IFuzzyDroneRacerAgent` on a Pawn to use the ready-made controller.
5. For group behaviour, use the **Pawn** or **Vehicle** object type and return a correct world velocity from `GetVelocity()`. **Traffic Horizon** sets the prediction horizon in seconds, **Separation** an extra gap in centimetres. On a shared track, the distance along the spline and the leader's braking distance are taken into account.

This is local control. When a passage is closed completely, the vehicle does not stand still: it looks for another height, turns, or rises. It does not, however, find another road to its goal. Global detour planning and priorities at junctions need separate route logic.
