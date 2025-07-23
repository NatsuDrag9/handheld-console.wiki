### Game Engine

The game engine module is one of the core modules of this project that:

- Exposes the [GameEngine struct](Software-Implementation#gameengine-struct) to the application and initializes it
- Holds function pointers for game-specific user input (supporting both joystick and D-pad games)
- Maintains the base game state (score, lives, paused, etc.)
- Calls game-specific render function and renders game state with optimized dirty rectangle updates
- Handles countdown, game exit signals, and network error recovery
- Manages button timing for restart/menu actions
- Cleans up the initialized GameEngine struct and resets all local flags

#### Game State Machine

Each game follows a standard state machine controlled by the game engine:

```mermaid
stateDiagram-v2

    Menu --> Initializing
    Initializing --> Running : game_engine_init()

    Running --> Paused : Button1 Press
    Paused --> Running : Button1 Press

    Running --> GameOver : Lives = 0
    GameOver --> CountDown : Display game over (5-10s countdown)
    CountDown --> Cleanup : Timer expires (10s total)

    Running --> Reset : Button2 Short Press (≤1.2s)
    Reset --> Initializing : game_engine_init()

    Running --> Cleanup : Button2 Long Press (≥2s)
    Paused --> Cleanup : Button2 Long Press (≥2s)

    Running --> Cleanup : Network Error (3s timeout)
    Paused --> Cleanup : Network Error (3s timeout)

    Cleanup --> [*] : Return to menu
```

#### Input Handling Strategy

The game engine handles different input types based on game requirements using a flexible function pointer system:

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
    H --> J[Button2: Reset/Menu with timing]

    A --> K[game_engine_network_check_errors]
    K --> L[Monitor network status]
```

#### Button Handling Design

The engine implements sophisticated button handling with timing-based actions and raw pin monitoring:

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

#### Rendering Optimization Design

The game engine implements advanced rendering optimization through selective screen updates and dirty rectangle support:

```mermaid
flowchart TD
    A[game_engine_render] --> B{State Changed?}
    B -->|Yes| C[display_manager_clear_screen]
    B -->|No| D[Skip Clear]

    C --> E[Set require_full_refresh = false]
    D --> E
    E --> F[Call game-specific render]

    F --> G{Network Error?}
    G -->|Yes| H[game_engine_network_render_error]
    G -->|No| I[Continue]

    H --> I
    I --> J{Game Paused?}
    J -->|Yes| K[Overlay PAUSED message]
    J -->|No| L[Continue]

    K --> L
    L --> M{Game Over & State Changed?}
    M -->|Yes| N[Show custom game over message]
    M -->|No| O[Continue]

    N --> O
    O --> P{Game Over?}
    P -->|Yes| Q[Render countdown timer]
    P -->|No| R[display_manager_update]

    Q --> R
```

#### Network Error Handling

The game engine includes comprehensive network error handling for multiplayer games:

```mermaid
flowchart TD
    A[game_engine_network_check_errors] --> B{Check Interval Elapsed?}
    B -->|No| C[Return Early]
    B -->|Yes| D{serial_comm_has_network_error?}

    D -->|Yes| E{!network_error_displayed?}
    E -->|Yes| F[Set network_error_displayed = true<br/>Record network_error_start_time]
    E -->|No| G{Timeout Reached?}

    G -->|Yes| H[Set return_to_main_menu = true]
    G -->|No| I[Continue - No Action]

    D -->|No| J{network_error_displayed?}
    J -->|Yes| K[clear_network_error_display]
    J -->|No| L[No Action]
```

#### Lifecycle Management

The game engine manages complete game lifecycle with proper resource management:

```mermaid
sequenceDiagram
    participant Engine as game_engine
    participant Game as game_specific
    participant Display as display_manager
    participant Network as network_module

    Note over Engine: game_engine_init(engine)
    Engine->>Engine: Initialize base_state & static vars
    Engine->>Network: game_engine_network_init()
    Engine->>Game: engine->init()
    Engine->>Engine: Set require_full_refresh = true

    loop Game Running
        Note over Engine: game_engine_update(input)
        Engine->>Engine: game_engine_handle_buttons()
        Engine->>Network: game_engine_network_check_errors()
        alt Game not paused/over
            Engine->>Game: update_func(input) [joystick or dpad]
        end

        Note over Engine: game_engine_render()
        alt State changed or full refresh required
            Engine->>Display: display_manager_clear_screen()
        end
        Engine->>Game: engine->render()
        alt Network error present
            Engine->>Network: game_engine_network_render_error()
        end
        Engine->>Engine: Render paused/game over overlays
        Engine->>Display: display_manager_update()
    end

    Note over Engine: game_engine_cleanup()
    Engine->>Game: engine->cleanup()
    Engine->>Network: game_engine_network_cleanup()
    Engine->>Engine: Reset all static variables
```

#### Key Design Decisions

**1. Flexible Input System**

- Union-based function pointers support both joystick and D-pad games
- Runtime determination via `is_d_pad_game` flag
- Clean abstraction for different input types

**2. Advanced Rendering Optimization**

- State-based rendering with change detection
- Integration with display manager's dirty rectangle optimization
- Conditional screen clearing to address ILI9341 TFT LCD refresh rate limitations
- Selective full refresh only when necessary

**3. Sophisticated Button Handling**

- Raw pin reading for precise timing control
- Dual-function button 2 with configurable timing thresholds
- Comprehensive state tracking with static variables
- Mimics standard retro-console behavior patterns

**4. Robust Network Error Recovery**

- Non-blocking error detection with configurable intervals
- Graceful error messaging with user feedback
- Automatic recovery and cleanup mechanisms
- Timeout-based fallback to prevent indefinite hangs

**5. Comprehensive State Management**

- Centralized game state in `base_state` struct
- Static variable management for persistent engine state
- Proper initialization and cleanup of all components
- Memory leak prevention through systematic resource management

**6. Modular Architecture**

- Separation of concerns between engine, network, and game-specific code
- Function pointer system for extensibility
- Clean interfaces between components
- Support for both single-player and multiplayer game modes

#### Configuration Constants

The engine uses several configurable constants defined in `game_engine_conf.h`:

**Timing Configuration:**

- `BUTTON_RESTART_MAX_DURATION`: 1200ms (short press threshold)
- `BUTTON_MENU_MIN_DURATION`: 2000ms (long press threshold)
- `GAME_OVER_MESSAGE_TIME`: 10000ms (total game over display time)
- `RETURN_MESSAGE_START_TIME`: 5000ms (when countdown begins)

**Frame Rate Options:**

- Configurable frame rates from 5 FPS to 120 FPS
- Display-specific optimization (60 FPS for LCD modules)

**Network Configuration:**

- 1000ms network error check interval
- 3000ms network error exit delay
- Configurable websocket server messages

This design provides a robust, extensible, and performance-optimized framework for implementing different types of games while maintaining consistency in user experience, network reliability, and system behavior. The engine successfully addresses the specific challenges of embedded gaming systems, particularly the refresh rate limitations of TFT LCD displays and the need for reliable network communication in multiplayer scenarios.
