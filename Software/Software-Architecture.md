## Handheld Console Software Architecture

This page describe the software architecture with flow diagrams wherever applicable.

### System Overview

The handheld console software follows a **modular architecture** with clear separation of concerns between different functional modules. The design emphasizes modularity, reusability, and maintainability.

### Modular Design

The system comprises of the following modules:

- **System Initialization Module** - Initializes the core system peripherals to run the application as well as the console peripherals that interact with the user
- **Main Application Module** - The `main.c` file that marks the application entry point and acts as the system coordinator
- **Game Engine Module** - Provides unified interface for games through function pointers, manages common game state
- **Display & Menu Management Module** - Handles display updates, menu navigation, and user interface
- **Input System Module** - Manages joystick, D-pad, and button inputs with debouncing
- **Audio System Module** - Handles sound effects and audio output
- **Communication Module** - Manages ESP32 WiFi communication and networking
- **Driver Abstraction Layer** - An abstraction layer over HAL and 3rd party firmware to ensure testability. The game engine core logic uses this layer to interact with the hardware

### Module Interaction Architecture

```mermaid
graph TD
    subgraph "System Coordinator"
        Main[main.c]
    end

    subgraph "Core Modules"
        GE[Game Engine]
        DM[Display/Menu System]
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

    Main <--> GE
    Main <--> DM
    GE <--> DM
    GE <--> IM
    GE <--> AM
    DM <--> CM

    GE --> DAL
    DM --> DAL
    IM --> DAL
    AM --> DAL
    CM --> DAL

    DAL --> HAL
    DAL --> ThirdParty
```

### Full System Flow

```mermaid
flowchart TD
    subgraph "System Initialization"
        A[System_Init] --> B[HAL_Init]
        B --> C[console_peripherals_init]
        C --> D[display_init]
        C --> E[joystick_init]
        C --> F[d_pad_init]
        C --> G[push_button_init]
        C --> H[audio_init]
        C --> I[serial_comm_init]
    end

    subgraph "Main Application Flow"
        M[main.c] --> N[Welcome Screen]
        N --> O[Main Menu]
        O --> |"Select Game"| P[Game Loop]
        P --> |"Exit or Reset"| O
    end

    subgraph "Menu System"
        O --> M1[oled_show_menu]
        M1 --> M2[oled_menu_handle_input]
        M2 --> |"Joystick/D-Pad Movement"| M3[handle_menu_navigation]
        M2 --> |"Selection Button"| M4[handle_menu_selection]
        M4 --> |"Game Selected"| P
    end

    subgraph "Game Engine"
        P --> G1[game_engine_init]
        G1 --> G2[Game Loop Processing]
        G2 --> G3[game_engine_handle_buttons]
        G3 --> G4[game_engine_update]
        G4 --> G5[game_engine_render]
        G5 --> |"Continue"| G2
        G5 --> |"Game Over"| G6[game_engine_render_countdown]
        G6 --> |"Countdown Complete"| G7[game_engine_cleanup]
        G7 --> O
    end

    subgraph "Display System"
        G5 --> D1[draw_status_bar]
        G5 --> D2[game-specific render]
        G5 --> D3[display_update]
    end

    subgraph "Input Handling"
        I1[joystick_get_status] --> G4
        I2[d_pad_get_status] --> G4
        I3[push_button_get_state] --> G3
    end

    subgraph "Networking"
        W1[serial_comm_process_messages] --> W2[serial_comm_is_wifi_connected]
        W2 --> W3[serial_comm_send_at_command]
    end
```

### Communication Architecture

As shown below, the main system (STM32) checks for a wifi connection after initialization via the ESP32 module. It is responsible to connect to a WiFi access point and a web-socket server, and notify the connection status to STM32.

```mermaid
flowchart TD
    subgraph "Handheld Console"
        A[STM32 MCU] --> B[ESP32 WiFi Module]
        A <--> C[Display]
        A <--> D[Joystick/D-pad]
        A <--> E[Audio]
    end

    subgraph "Network"
        B <--> F[WiFi Access Point]
        F <--> G[Web Server]
    end

    subgraph "Web Application"
        G <--> H[WebSocket Server]
        H <--> I[Game State Manager]
        I <--> J[Browser Client]
    end

    A <-.-> I[Game State Manager]
```

### Power Management Architecture

To be added later

### Memory Management Architecture

The system uses a **static allocation strategy** for predictable memory usage:

- **No Dynamic Allocation**: No malloc/free usage prevents fragmentation
- **Static State Variables**: Module state stored in static variables
- **Stack-Based Operations**: Temporary data uses stack allocation
- **Fixed-Size Buffers**: Menu arrays, status variables use compile-time sizing

Example from the codebase:

```c
static MenuItem current_menu[MAX_MENU_ITEMS] = { 0 };
static bool require_full_refresh = true;
```

This approach ensures:

- Predictable memory usage
- No memory leaks or fragmentation
- Deterministic performance
- Suitable for real-time embedded operation

### Key Architectural Features

**1. Modular Design with Function Pointers**

- Games implement a standard interface through function pointers in the game engine
- Enables easy addition of new games without modifying core engine code
- Clean separation between game-specific logic and common functionality

**2. Central Coordination**

- `main.c` acts as the system coordinator
- Manages transitions between menu and game modes
- Handles overall application flow and state management

**3. Hardware Abstraction**

- Driver abstraction layer ensures testability
- Core game logic interacts with hardware through abstraction layer
- Supports different display types (OLED/LCD) through unified interface

**4. Input System Integration**

- Unified input handling for joystick, D-pad, and buttons
- Debouncing implemented at driver level
- Input routing to appropriate modules based on system state

**5. Communication Module**

- Independent ESP32 handling for WiFi operations
- UART-based communication with main controller
- Periodic network status monitoring and reporting

### Performance Optimizations

- **Frame Rate Throttling**: Consistent game timing through controlled update frequency
- **Menu Refresh Throttling**: Prevents excessive UI updates for better responsiveness
- **Dirty Rectangle Rendering**: Display driver implements optimization internally
- **Selective Screen Updates**: Full refresh only when necessary (state changes, transitions)

<!-- ### Future Extensibility

The modular architecture supports:

- Easy addition of new games through the game engine interface
- New input devices through the input abstraction layer
- Different display technologies through the display abstraction
- Enhanced networking features through the communication module
- Independent testing of individual modules -->
