# Beep Beep City — Street Grand Prix

An arcade-style 3D racing game built with [Three.js](https://threejs.org/) for rendering and [cannon-es](https://github.com/pmndrs/cannon-es) for physics.

## Features

- Real-time 3D racing with realistic vehicle physics (suspension, drift, nitro boost)
- AI-controlled opponents with configurable difficulty and racing lines
- Full race management (laps, checkpoints, positions)
- Keyboard, touch, and gamepad input support
- Dynamic camera system with multiple views
- In-game audio and visual effects (VFX)

## Tech Stack

- [Three.js](https://threejs.org/) — 3D rendering
- [cannon-es](https://github.com/pmndrs/cannon-es) — physics engine
- [Vite](https://vitejs.dev/) — dev server and build tool

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (includes npm) — v18 or later recommended

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   cd <your-repo>
   ```
2. Install dependencies:
   ```bash
   npm install
   ```

### Running the Game

1. Start the development server:
   ```bash
   npm run dev
   ```
2. Open the local URL shown in the terminal (usually [http://localhost:5173](http://localhost:5173)) in your browser.
3. Use the controls below to drive and race.

### Building for Production

1. Create an optimized production build:
   ```bash
   npm run build
   ```
   The output is generated in the `dist/` folder.
2. Preview the production build locally:
   ```bash
   npm run preview
   ```

## Controls

| Action        | Keyboard              | Gamepad          |
|---------------|------------------------|-------------------|
| Throttle      | `W` / `Arrow Up`       | Right trigger     |
| Brake         | `S` / `Arrow Down`     | Left trigger      |
| Steer         | `A`/`D` or Arrow keys  | Left stick        |
| Handbrake     | `Space`                | —                 |
| Nitro Boost   | `Shift`                | A / Cross button  |
| Pause         | `Esc`                  | —                 |
| Cycle Camera  | `C`                    | —                 |
| Mute Audio    | `M`                    | —                 |
| Horn          | `H`                    | —                 |

Touch controls are also available for mobile/tablet play.

## Project Structure

```
src/
├── ai/            # AI driver logic, difficulty, racing line
├── audio/         # Sound effects and music
├── camera/        # Camera rigs and behavior
├── components/    # Shared building blocks (event bus, state machine)
├── environment/   # Scenery and world elements
├── managers/      # Input and settings management
├── physics/       # Physics world setup
├── race/          # Race flow (laps, checkpoints, results)
├── scenes/        # Main menu and race scenes
├── styles/        # Global CSS
├── track/         # Track geometry and road markings
├── ui/            # HUD and menus
├── utils/         # Helper utilities
├── vehicles/      # Vehicle models, factory, and tuning
├── vfx/           # Visual effects
├── Game.js        # Top-level app orchestrator
└── main.js        # Entry point
```

## License

This project is currently unlicensed. Add a license file if you plan to share or open-source this project.

