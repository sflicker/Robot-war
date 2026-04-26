# RobotWar Spiritual Successor Plan

This plan is based on the original `docs/Robotwar.pdf` manual. The goal is not to create a literal clone, but to preserve the core programming-game loop while building a modern, polished successor.

## Core Identity

The original game's durable idea is that players do not directly control robots during battle. They write robot programs, assemble/debug them, and then watch autonomous robots fight. The successor should preserve that loop:

1. Write robot code.
2. Compile or validate it.
3. Test and debug it.
4. Send robots into battle.
5. Analyze results and improve the program.

The visual presentation, tooling, and user experience should be modern.

## Recommended Technical Direction

Build a browser-based 2D game in TypeScript.

- App framework: Vite + TypeScript
- Rendering: Phaser or PixiJS
- Editor: Monaco Editor
- Simulation: deterministic engine separated from rendering
- Tests: unit coverage for compiler, VM, radar, movement, scoring, and battle resolution

The simulation should be able to run headlessly so battles, tournaments, and replays do not depend on the renderer.

## Original Mechanics To Preserve

- Square battlefield inspired by the original 256 x 256 coordinate model
- Up to five robots per battle in the initial full version
- Robot programs driven by registers and simple instructions
- Memory registers: `A-W` and `Z`
- Position registers: `X`, `Y`
- I/O registers: `AIM`, `RADAR`, `SHOT`, `DAMAGE`, `SPEEDX`, `SPEEDY`, `RANDOM`
- Indirect register access: `INDEX` and `DATA`
- Instructions: `TO`, arithmetic, `IF`, `GOTO`, `GOSUB`, `ENDSUB`
- Radar behavior:
  - Positive result means wall distance
  - Negative result means enemy robot distance
- Time-fused shells
- Gun cooldown
- Collision damage
- Elimination at zero health
- Survivor-based scoring
- Scheduled multi-battle matches
- Test bench/debugger for inspecting robot behavior

## Modern Successor Features

- Modern top-down arena rendering
- Robot chassis visuals, aim indicators, projectile trails, explosions, and damage effects
- Syntax-highlighted editor
- Inline compile errors
- Register inspector
- Step-through debugger
- Deterministic replay system
- Telemetry overlays for radar hits, shots, damage, and movement
- Match history and tournament summaries
- Import/export of robot source
- Starter robots and challenge scenarios
- Optional later support for a more modern robot language that still compiles to the same VM

## Stage 1: Design Spec And Prototype Scope

Deliverable: short technical and design specification.

Decide:

- Working title and visual tone
- Exact coordinate scale
- Tick rate and instruction budget per tick
- Starting robot count for MVP
- Damage formulas
- Collision rules
- Radar width and raycast behavior
- Shot speed, fuse behavior, cooldown, blast radius, and damage falloff
- Stalemate detection
- Save data format
- Replay seed format

This stage should produce enough detail to prevent the simulation and UI from drifting apart.

## Stage 2: Project Foundation

Deliverable: runnable empty game shell.

Create:

- Vite TypeScript app
- Basic responsive layout
- Game canvas container
- Views for:
  - Robot editor
  - Battle setup
  - Arena
  - Test bench/debugger
  - Tournament results
- Shared simulation module
- Test setup

No real combat is required in this stage. The goal is clean architecture.

## Stage 3: Robot Language Compiler And VM

Deliverable: robot programs can compile and execute in isolation.

Implement:

- Lexer/parser for the RobotWar-inspired language
- Comments beginning with `;`
- Labels
- Register table
- Number validation
- Symbol resolution
- Bytecode or intermediate representation
- VM accumulator
- Program counter
- Subroutine stack for `GOSUB` and `ENDSUB`
- Deterministic instruction budget per simulation tick

Compiler errors should include:

- Missing data field
- Unknown item
- Number out of range
- Program too long
- Invalid syntax
- Store into number
- Reserved label
- No program code

This stage should have strong unit test coverage.

## Stage 4: Deterministic Battle Simulation

Deliverable: headless battles can run without graphics.

Implement:

- Tick-based battle loop
- Robot spawning
- Movement through `SPEEDX` and `SPEEDY`
- Arena boundaries
- Wall collision damage
- Robot collision damage
- Radar raycasting
- Gun aiming via `AIM`
- Firing through `SHOT`
- Shell travel and timed explosion
- Explosion damage falloff
- Robot elimination
- Score updates
- Stalemate detection
- Battle result object

The renderer should consume simulation state, not own gameplay rules.

## Stage 5: Arena Visualization

Deliverable: watchable modern battles.

Add:

- Top-down battlefield
- Animated robots
- Aim indicators
- Radar sweep visualization
- Projectile trails
- Explosion effects
- Damage/status panel
- Battle speed controls
- Pause/resume
- Step controls
- Restart battle
- Replay playback

The arena should be responsive and readable on desktop first, with mobile considered after the main loop works.

## Stage 6: Robot Editor And Test Bench

Deliverable: users can write, debug, and test robots.

Add:

- Monaco editor
- Syntax highlighting
- Compile action
- Inline diagnostics
- Register inspector
- Current instruction display
- Program counter display
- Accumulator display
- Step execution
- Run/pause execution
- Simulated radar input
- Simulated damage input
- Trace selected register
- Save/load robots from browser storage

Starter robots:

- Basic scanner
- Wall avoider
- Random mover
- Simple sniper
- Evasive fighter

## Stage 7: Battle Setup And Tournament Mode

Deliverable: complete playable loop.

Add:

- Robot catalog
- Select two to five robots for battle
- Single battle mode
- Multi-battle match scheduling
- Aggregate scoreboard
- Survival stats
- Win/loss stats
- Source change detection that resets a robot's score
- Import/export robot source

This stage turns the prototype into a real game loop.

## Stage 8: Spiritual Successor Layer

Deliverable: the project gains its own modern identity.

Add:

- Robot skins and chassis styles
- Arena themes
- Optional arena hazards
- Telemetry overlays
- Post-battle analysis
- Deterministic replay sharing via seed and robot source
- Challenge scenarios:
  - Survive for a fixed duration
  - Hit a moving target
  - Defeat sample bots
  - Win a tournament
- Optional modern language mode with clearer syntax and named functions

Classic language mode should come first because it anchors the project in the original idea.

## Stage 9: Polish And Release

Deliverable: playable alpha.

Finish:

- Responsive UI pass
- Keyboard shortcuts
- Audio
- Settings
- Error and empty states
- In-app language reference
- Tutorial flow
- Accessibility pass
- Performance profiling
- Save data versioning
- Build and deployment pipeline

## MVP Target

The first meaningful milestone should prove the full core loop:

1. Write robot source.
2. Compile it.
3. Run two robots in a deterministic arena.
4. Watch the battle.
5. Inspect registers while stepping through one robot.

This validates the central programming-game experience before adding tournaments, polish, and richer presentation.

