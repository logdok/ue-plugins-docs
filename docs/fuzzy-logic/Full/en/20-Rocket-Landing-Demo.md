# 20 — Fuzzy Rocket Landing Demo

*🇬🇧 English | [🇺🇦 Українська](../uk/20-Rocket-Landing-Demo.md)*

A rocket starts at a randomized location above the pad, corrects its lateral error and descent speed, and lands on a small flat cylinder. Another flight begins after touchdown. This demo shows two general-purpose fuzzy systems in a closed control loop: one chooses throttle, the other lateral correction. The motion model is deliberately simplified for a plugin demonstration; it is not suitable for designing a real rocket.

## Launch and camera

The descending engine has a spatial sound attached to the rocket. It fades in at the start of each attempt and fades out at touchdown; moving the camera changes its apparent position and loudness. The supplied stereo recording was converted to mono for spatialization, with a short fade at its end.

Enable **Show Plugin Content** in the Content Browser, open **Plugins → Fuzzy Logic Content → Demo → FuzzyRocketLanding → Maps → FuzzyRocketLanding**, and press **Play**. Hold the **right mouse button** and move the mouse to orbit around the landing. Use the **mouse wheel** to zoom, or **R** to start another randomized flight immediately. **V** shows or hides the plots, **G** cycles through vertical / lateral X / lateral Y guidance, and **P** or **Space** pauses and resumes the flight. If input does not respond in Play In Editor, click inside the viewport to give it focus.

The HUD shows height above the pad, actual and target sink speed, lateral position and velocity error, fuzzy throttle, and actual engine throttle. An amber *Braking Safety Envelope* indicator means the stopping-distance check temporarily raised the requested thrust. Green *Touchdown Confirmed* appears only after position and both impact-speed checks pass.

The **Fuzzy Guidance** panel is visible by default in the bottom-right corner. It plots both input membership functions, amber markers for the current input values, output sets, and the green aggregated surface of the latest inference. Lateral guidance can be inspected separately for X and Y. Pause with the panel button or **P** to study the graphs; panel buttons mirror **V**, **G**, and **P**. The plots reuse the same public `FuzzyLogicUMG` drawing functions as the turret demo.

## Control loop

The active rocket is `AFuzzyRocketLandingVehicle`, a `Pawn` possessed by `AFuzzyLandingAIController`. The controller depends only on `IFuzzyLandingAgent`: each tick it reads a `FFuzzyLandingObservation`, calculates a `FFuzzyLandingCommand`, and sends that command back through the interface. The Pawn maps normalized vertical and lateral commands to its own propulsion, movement, effects, and contact checks. The director supplies the controller class and two fuzzy Data Assets; its camera observes the autonomous flight. For comparison, the original self-contained `Actor` implementation remains as `AFuzzyRocketLandingActorExample` under `FuzzyLogicDemo/Public/Demo/Examples` and `Private/Demo/Examples`; it is compiled but is not spawned by the map.

To use the controller with another rocket, capsule, or lander, implement `IFuzzyLandingAgent` on that **Pawn** (in C++ or Blueprint). Return height above the landing surface, positive downward sink rate, 2D offset toward the target, 2D lateral velocity, and positive maximum net braking acceleration, using Unreal centimetres and seconds. Map the `0…1` vertical command and `-1…1` lateral command to your vehicle’s actuators; report completion and guidance faults through the interface. Supply appropriate fuzzy assets and, if needed, subclass the controller to edit `Profile` (descent targets, safety margins, lateral speed limits, and input/output names). The demo director still spawns its rocket; a different scene can spawn any compatible Pawn. `AAIController` possesses Pawns, not plain Actors. This optional landing example stays in `FuzzyLogicDemo`; the universal fuzzy core has no vehicle dependency.

`DA_VerticalGuidance` reads `Height` and `SinkError`, the difference between actual descent rate and its target profile. Its `Throttle` output is `0…1`. The target profile slows near the surface. A separate safety check compares remaining height with stopping distance and commands braking when the margin is insufficient. Engine throttle has a bounded slew rate.

`DA_LateralGuidance` reads `PositionError` and `VelocityError`; the same asset is evaluated independently for X and Y. Its `LateralCommand` output ranges from `-1` to `1` and drives bounded thrust-vector deflection plus a small trim term. Desired horizontal speed is based on distance to pad center and is further limited near the surface. On contact, the demo checks pad miss, sink speed, and lateral speed. Motion is integrated from acceleration and gravity rather than replayed from a scripted trajectory.

These input and output names belong to the demo assets only. The plugin itself has no rocket-specific assumptions: you can author different systems and connect them to a different process.

## Assets and editing

The scene uses `Audio/S_LandingEngine`. `Tools/prepare_rocket_landing_audio.py` can regenerate its mono WAV source from the supplied recording; the scene generator imports the sound if missing and preserves an existing sound asset or manual assignment.

`Demo/FuzzyRocketLanding` contains `DA_VerticalGuidance`, `DA_LateralGuidance`, their editable `VerticalGuidance.json` and `LateralGuidance.json` presets, the map, and `Materials`. Scene materials follow **`M_RocketDemo` → `MI_*`**. Edit color, glow, metallic, and roughness on the Material Instances. Re-running the [generator](../../../Tools/create_fuzzy_rocket_landing.py) preserves the master material, existing instances, and manual material assignments on the director; it refreshes the Data Assets from JSON and fills only missing references.

After editing JSON, open the corresponding Data Asset, click **Load Preset**, then save it. At runtime the scene uses the Data Asset and does not read JSON from disk. To experiment, adjust a rule such as the transition from `Brake` to `Emergency`, then compare telemetry and landing behavior.

The demo code is isolated in `FuzzyLogicDemo`. [Demo Content](16-Demo-Content.md) explains how to exclude it from your own build.
