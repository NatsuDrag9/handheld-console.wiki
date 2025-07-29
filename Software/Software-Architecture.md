## Handheld Console Software Architecture

This page describes the software architecture with flow diagrams wherever applicable.

### System Overview

The handheld console software follows a **modular architecture** with clear separation of concerns between different functional modules. The design emphasizes modularity, reusability, and maintainability.

### Modular Design

The system comprises of the following modules:

- **System Initialization Module** - Initializes the core system peripherals to run the application as well as the console peripherals that interact with the user
- **System Coordinator and Application Entry Point** - The high-level application modules (`console_ui`, `game_controller`, `menu_system`) that coordinate system behavior and manage application state
- **Game Engine Module** - Provides unified interface for games through function pointers, manages common game state, and handles network error recovery
- **Display & Menu Management Module** - Handles display updates, menu navigation, and user interface
- **Input System Module** - Manages joystick, D-pad, and button inputs with debouncing
- **Audio System Module** - Handles sound effects and audio output
- **Communication Module** - Manages distributed STM32-ESP32 communication for WiFi connectivity and multiplayer gaming
- **Driver Abstraction Layer** - An abstraction layer over HAL and 3rd party firmware to ensure testability. The game engine core logic uses this layer to interact with the hardware

### Module Interaction Architecture

```mermaid
graph TD
    subgraph "Application Entry Point"
        Main[main.c]
        ConsoleUI[console_ui]
        GameController[game_controller]
        MenuSystem[menu_system]
    end

    subgraph "Core Modules"
        GE[Game Engine]
        GEN[Game Engine Network]
        DM[Display Manager]
        IM[Input System]
        AM[Audio System]
        CM[Communication Module]
    end

    subgraph "Abstraction Layer"
        DAL[Driver Abstraction Layer]
    end

    subgraph "Hardware Layer"
        HAL[STM32 HAL]
        ThirdParty[3rd Party Firmware]
    end

    Main <--> ConsoleUI
    ConsoleUI <--> GameController
    GameController <--> MenuSystem
    GameController <--> GE
    MenuSystem <--> DM
    MenuSystem <--> CM

    GE <--> GEN
    GE <--> DM
    GE <--> IM
    GE <--> AM
    GEN <--> CM

    GE --> DAL
    DM --> DAL
    IM --> DAL
    AM --> DAL
    CM --> DAL

    DAL --> HAL
    DAL --> ThirdParty
```

### Games Architecture Overview

The console supports two categories of games with distinct architectural patterns:

#### Single Player Games

- **Architecture**: Direct GameEngine interface implementation with helper function support
- **Execution**: Offline operation with immediate input response and local state management
- **File Structure**: Single game file (`<game>_game.h/.c`) plus shared helper functions

#### Multiplayer Games

- **Architecture**: Modular 4-file structure for separation of concerns
- **Execution**: Network-dependent with client-server state synchronization
- **File Structure**:
  - `<game>_main.h/.c` - Game engine integration and lifecycle
  - `<game>_core.h/.c` - Core game logic and state management
  - `<game>_network.h/.c` - Network protocol and synchronization
  - `<game>_render.h/.c` - Rendering pipeline and visual effects

#### Helper Functions Architecture

- **Location**: `Game_Engine/Games/Helpers/`
- **Purpose**: Shared game mechanics and utilities across single/multiplayer implementations
- **Design**: Stateless, hardware-independent functions for maximum reusability
- **Examples**: Movement algorithms, collision detection, sprite rendering, coordinate utilities

For detailed games architecture and implementation, see [Games Design](Games-Design).

### System Coordinator Architecture

The application entry point follows a layered coordination pattern:

```mermaid
flowchart TD
    A[console_ui] --> B[game_controller]
    B --> C[menu_system]
    B --> D[game_engine]
    D --> E[game_engine_network]
    C --> F[display_manager]
    D --> F
    E --> F
    B --> G[Hardware Peripherals]
    C --> H[serial_comm]
    E --> H

    subgraph "Application Layer"
        A
        B
    end

    subgraph "UI Abstraction Layer"
        C
    end

    subgraph "Game Logic Layer"
        D
        E
    end

    subgraph "Peripherals Layer"
        F
        G
        H
    end
```

### Full System Flow

```mermaid
flowchart TD
    subgraph "System Initialization"
        A[System_Init] --> B[HAL_Init]
        B --> C[console_peripherals_init]
        C --> D[display_manager_init]
        C --> E[joystick_init]
        C --> F[d_pad_init]
        C --> G[push_button_init]
        C --> H[audio_init]
        C --> I[serial_comm_init]
    end

    subgraph "Application Entry Point"
        M[main.c] --> CUI[console_ui_init_with_default_menu]
        CUI --> GC[game_controller_init]
        GC --> MS[menu_system_init]
        GC --> N[Welcome Screen]
        N --> O[Hierarchical Menu System]
    end

    subgraph "Hierarchical Menu Navigation"
        O --> O1[Main Menu: Single/Multiplayer]
        O1 --> |"Single Player"| O2[Single Player Games Menu]
        O1 --> |"Multiplayer"| O3{WiFi Connected?}
        O3 --> |"Yes"| O4[Multiplayer Games Menu]
        O3 --> |"No"| O5[WiFi Error State]
        O2 --> |"Select Game"| P[Game Loop]
        O4 --> |"Select Game"| P
        O5 --> |"Button2"| O1
    end

    subgraph "Game Engine Integration"
        P --> G1[game_engine_init]
        G1 --> G1N[game_engine_network_init]
        G1 --> G2[Game Loop Processing]
        G2 --> G3[game_engine_handle_buttons]
        G3 --> G4[game_engine_update]
        G4 --> G4N[game_engine_network_check_errors]
        G4 --> G5[game_engine_render]
        G5 --> G5N[game_engine_network_render_error]
        G5 --> |"Continue"| G2
        G5 --> |"Game Over"| G6[game_engine_render_countdown]
        G6 --> |"Countdown Complete"| G7[game_engine_cleanup]
        G7 --> G7N[game_engine_network_cleanup]
        G7 --> O
        G4N --> |"Network Error Timeout"| G7
    end

    subgraph "Display System"
        G5 --> D1[display_manager_draw_status_bar]
        G5 --> D2[game-specific render]
        G5 --> D3[display_manager_update]
        MS --> D4[menu_system_render]
        D4 --> D1
        D4 --> D3
    end

    subgraph "Input Handling"
        I1[joystick_get_status] --> G4
        I2[d_pad_get_status] --> G4
        I3[push_button_get_state] --> G3
        I4[menu input] --> MS
    end

    subgraph "Network Error Handling"
        W1[serial_comm_has_network_error] --> G4N
        W2[serial_comm_get_error_message] --> G5N
        G4N --> |"Error Detected"| G5N
    end

    subgraph "Networking"
        W3[serial_comm_process_messages] --> W4[serial_comm_is_wifi_connected]
        W4 --> W5[serial_comm_send_at_command]
        W4 --> O3
    end
```

### System State Machine

The application follows a hierarchical state machine:

```mermaid
stateDiagram-v2
    [*] --> Welcome
    Welcome --> Menu : Any Input

    state Menu {
        [*] --> MainMenu
        MainMenu --> SinglePlayerMenu : Select Single Player
        MainMenu --> MultiplayerMenu : Select Multiplayer (WiFi Check)
        SinglePlayerMenu --> MainMenu : Back Navigation (Button2)
        MultiplayerMenu --> MainMenu : Back Navigation (Button2)
        MultiplayerMenu --> WiFiError : WiFi Connection Failed
    }

    Menu --> GameActive : Select Game
    GameActive --> GameOver : Lives = 0
    GameOver --> Menu : Auto Return (10s countdown)
    GameActive --> Menu : Long Press Button2 (≥2s)
    GameActive --> GameActive : Short Press Button2 (≤1.2s, Reset)
    GameActive --> Menu : Network Error Timeout (3s)

    Menu --> WiFiError : WiFi Check Failed
    WiFiError --> Menu : Button2 Press

    state Error {
        WiFiError
        MenuError
        SystemError
    }
    Error --> Menu : Button2 Press
```

### Communication Architecture

The system implements a distributed communication architecture spanning STM32 and ESP32 microcontrollers:

```mermaid
flowchart TD
    subgraph "STM32 Gaming Console"
        A[Game Engine] --> B[serial_comm API]
        B --> C[Protocol Management]
        C --> D[UART Hardware]
    end

    subgraph "ESP32 WiFi Module"
        E[UART Interface] --> F[Protocol Translation]
        F --> G[WebSocket Client]
        G --> H[WiFi Management]
    end

    subgraph "Network Infrastructure"
        I[WiFi Access Point]
        J[Game Server]
        K[Web Clients]
    end

    D -.->|Binary Protocol| E
    H --> I
    G --> J
    J --> K

    style A fill:#e8f5e8
    style H fill:#fff3e0
    style J fill:#e1f5fe
```

The communication module enables:

- **WiFi Connectivity**: ESP32 manages WiFi connection with automatic reconnection
- **Multiplayer Gaming**: Real-time game data exchange with web-based players
- **Protocol Translation**: Seamless conversion between UART binary and WebSocket MessagePack protocols
- **Distributed Error Handling**: Coordinated error detection and recovery across both microcontrollers

For detailed communication system design and implementation, see [Communication Layer](Communication-Layer-Design).

### Memory Management Architecture

The system uses a **static allocation strategy** for predictable memory usage:

- **No Dynamic Allocation**: No malloc/free usage prevents fragmentation
- **Static State Variables**: Module state stored in static variables
- **Stack-Based Operations**: Temporary data uses stack allocation
- **Fixed-Size Buffers**: Menu arrays, status variables use compile-time sizing

Example from the codebase:

```c
// Menu system static allocation
static MenuItem main_menu[] = { /* ... */ };
static MenuItem single_player_menu[] = { /* ... */ };
static MenuState main_menu_state;

// Game engine static variables
static uint32_t game_over_start_time = 0;
static bool require_full_refresh = true;

// Network error handling static state
static bool network_error_displayed = false;
static uint32_t network_error_start_time = 0;
```

This approach ensures:

- Predictable memory usage
- No memory leaks or fragmentation
- Deterministic performance
- Suitable for real-time embedded operation

### Key Architectural Features

**1. Layered Application Coordination**

- `console_ui` provides clean API facade for main.c integration
- `game_controller` manages application state and coordinates between modules
- `menu_system` handles hierarchical navigation with WiFi-aware multiplayer support
- Clear separation between application logic, UI abstraction, and hardware

**2. Hierarchical Menu System**

- Three-tier menu structure: Main → Game Mode → Specific Games
- WiFi connection checking before multiplayer menu access
- Back navigation support with proper state management
- Error states with graceful recovery

**3. Enhanced Game Engine Architecture**

- Function pointer interface for pluggable games (joystick and D-pad support)
- Integrated network error handling through `game_engine_network` module
- Automatic error recovery and timeout-based menu return
- Common game state management with proper lifecycle control

**4. Priority-Based Input Handling**

- Hardware buttons take precedence over joystick/D-pad inputs
- Context-sensitive input routing based on application state
- Input throttling to prevent UI spam and improve responsiveness

**5. Comprehensive Error Management**

- Multiple error types: WiFi, Menu, System errors
- User feedback during error conditions with clear messaging
- Automatic recovery to known good states (main menu)
- Network error detection with configurable timeouts

**6. Performance Optimizations**

- **Frame Rate Control**: Consistent game timing through FRAME_RATE configuration
- **Input Throttling**: Menu updates throttled to 100ms intervals
- **Selective Rendering**: Full screen refresh only on state changes
- **Status Bar Updates**: Periodic updates (1000ms) to reduce overhead
- **Partial Menu Updates**: Only redraw changed menu items when possible

### Hardware Abstraction Benefits

- **Display Agnostic**: Works with OLED/LCD through display_manager abstraction
- **Input Method Flexible**: Supports joystick, D-pad, and button combinations
- **Network Module Independent**: ESP32 communication abstracted through serial_comm
- **Testable Design**: Driver abstraction layer enables unit testing

### Future Extensibility

The modular architecture supports:

- **Easy Game Addition**: New games implement GameEngine interface with network support
- **Input Device Expansion**: New input devices through input abstraction layer
- **Display Technology Changes**: Different displays through display_manager abstraction
- **Enhanced Networking**: Extended multiplayer features through communication module
- **Independent Module Testing**: Each module can be tested in isolation

This architecture provides a robust, maintainable, and extensible foundation for the gaming console while supporting both single-player and networked multiplayer gaming scenarios.
