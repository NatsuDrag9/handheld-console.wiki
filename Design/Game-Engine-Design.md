### Game Engine

The game engine module is one of the core modules of this project that:

- Exposes the [GameEngine struct](Software-Implementation#gameengine-struct) to the application and initializes it
- Holds function pointers for game-specific user input
- Maintains the base game state (score, lives, paused, etc.)
- Calls game-specific render function and renders game state on the screen
- Handles countdown and game exit signals
- Cleans up the initialized GameEngine struct and resets other local flags

#### Game State Machine

Each game follows a standard state machine controlled by the game engine:

```mermaid
stateDiagram-v2

    Menu --> Initializing
    Initializing --> Running : game_engine_init()

    Running --> Paused : Button1 Press
    Paused --> Running : Button1 Press

    Running --> GameOver : Lives = 0
    GameOver --> CountDown : Display game over
    CountDown --> Cleanup : Timer expires

    Running --> Reset : Button2 Short Press
    Reset --> Initializing : game_engine_init()

    Running --> Cleanup : Button2 Long Press
    Paused --> Cleanup : Button2 Long Press

    Cleanup --> [*] : Return to menu
```

#### Input Handling Strategy

The game engine handles different input types based on game requirements:

```mermaid
flowchart TD
    A[game_engine_update] --> B{Game Type?}
    B -->|is_d_pad_game = true| C[Cast to DPAD_STATUS]
    B -->|is_d_pad_game = false| D[Cast to JoystickStatus]

    C --> E[update_func.update_dpad]
    D --> F[update_func.update_joystick]

    E --> G[Game-specific logic]
    F --> G[Game-specific logic]

    A --> H[game_engine_handle_buttons]
    H --> I[Button1: Pause/Resume]
    H --> J[Button2: Reset/Menu]
```

#### Button Handling Design

The engine implements button handling with timing-based actions:

```mermaid
flowchart TD
    A[Button2 Pressed] --> B[Start Timer]
    B --> C{Button Released?}
    C -->|Yes| D{Hold Duration?}
    D -->|≤ 1.2s| E[Short Press: Reset Game]
    D -->|≥ 3.0s| F[Long Press: Return to Menu]
    D -->|1.2s < duration < 3.0s| G[No Action]

    C -->|No| H[Continue Timing]
    H --> C

    style E fill:#90EE90
    style F fill:#FFB6C1
    style G fill:#FFFF99
```

#### Rendering Design Pattern

The game engine optimizes rendering through selective screen updates:

```mermaid
flowchart TD
    A[game_engine_render] --> B{State Changed?}
    B -->|Yes| C[display_clear + Full Refresh]
    B -->|No| D[Skip Clear]

    C --> E[Call game-specific render]
    D --> E

    E --> F{Game Paused?}
    F -->|Yes| G[Overlay PAUSED text]
    F -->|No| H[Continue]

    G --> H
    H --> I{Game Over?}
    I -->|Yes| J[Render countdown]
    I -->|No| K[display_update]

    J --> K
```

#### Lifecycle Management

The game engine manages complete game lifecycle:

```mermaid
sequenceDiagram
    participant Main as main.c
    participant Engine as game_engine
    participant Game as game_specific
    participant Display as display

    Main->>Engine: game_engine_init(engine)
    Engine->>Engine: Initialize base_state
    Engine->>Game: engine->init()
    Game-->>Engine: Game initialized

    loop Game Running
        Main->>Engine: game_engine_update(input)
        Engine->>Engine: handle_buttons()
        Engine->>Game: update_func(input)

        Main->>Engine: game_engine_render()
        Engine->>Display: Conditional clear
        Engine->>Game: engine->render()
        Engine->>Display: Overlay UI elements
        Engine->>Display: display_update()
    end

    Engine->>Engine: game_engine_cleanup()
    Engine->>Game: engine->cleanup()
    Engine->>Engine: Reset static variables
```

#### Key Design Decisions

**1. Function Pointers**

- Allows different games to plug into the same engine
- Clean separation of game-specific and common logic

**2. State-Based Rendering Optimization**

- Tracks previous states to minimize screen clears as the display module uses an optimization technique called dirty rectangle
- Forces full refresh only on significant state changes
- Improves performance and reduces flicker

The reason for this is due to the [refresh rate issue](Driver-Abstraction-Layer-Challenges#refresh-rate-issue) faced when rendering data in ILI9341 TFT LCD.

**3. Timing-Based Button Actions**

- Short press vs long press differentiation mimicing standard retro-consoles
- Raw pin reading for precise timing control

**4. Centralized State Management**

- Common game state (score, lives, pause) handled by engine
- Consistent behavior across all games
- Simplified game implementation requirements

**5. Comprehensive Lifecycle Control**

- Conditional display clearing to address the [refresh rate issue](Driver-Abstraction-Layer-Challenges#refresh-rate-issue) faced when rendering data in ILI9341 TFT LCD.
- Automatic cleanup and reset handling
- Graceful transitions between states
- Memory leak prevention through proper cleanup

This design provides a robust, extensible framework for implementing different types of games while maintaining consistency in user experience and system behavior.
