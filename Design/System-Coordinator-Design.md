### System Coordinator and Application Entry Point

The System Coordinator module serves as the primary orchestrator for the gaming console application, providing a clean separation between application logic and hardware abstraction while managing the complete system lifecycle.

#### System State Machine

The system follows a hierarchical state machine with clear transitions:

```mermaid
stateDiagram-v2
    [*] --> Welcome
    Welcome --> Menu : Any Input

    state Menu {
        [*] --> MainMenu
        MainMenu --> SinglePlayerMenu : Select Single Player
        MainMenu --> MultiplayerMenu : Select Multiplayer (WiFi Check)
        SinglePlayerMenu --> MainMenu : Back Navigation
        MultiplayerMenu --> MainMenu : Back Navigation
        MultiplayerMenu --> WiFiError : WiFi Connection Failed
    }

    Menu --> GameActive : Select Game
    GameActive --> GameOver : Lives = 0
    GameOver --> Menu : Auto Return
    GameActive --> Menu : Long Press Button2
    GameActive --> GameActive : Short Press Button2 (Reset)

    Menu --> WiFiError : WiFi Check Failed
    WiFiError --> Menu : Button2 Press

    state Error {
        WiFiError
        MenuError
        SystemError
    }
    Error --> Menu : Button2 Press
```

#### Hierarchical Menu System

The menu system supports a three-tier hierarchy:

```mermaid
flowchart TD
    A[Main Menu] --> B[Single Player]
    A --> C[Multiplayer]

    B --> D[Snake Game]
    B --> E[Pacman Game]
    B --> F[Game 3]
    B --> G[Game 4]
    B --> H[Game 5]

    C --> I[MP Snake Game]
    C --> J[MP Pacman Game]
    C --> K[MP Game 3]
    C --> L[MP Game 4]
    C --> M[MP Game 5]

    C -.-> N[WiFi Error]
    N -.-> A

    style A fill:#e1f5fe
    style B fill:#f3e5f5
    style C fill:#f3e5f5
    style N fill:#ffebee
```

#### Input Processing Flow

The system processes input through a priority-based hierarchy:

```mermaid
flowchart TD
    A[Input Received] --> B{Current State?}

    B -->|Welcome| C[Any Input → Menu]
    B -->|Menu| D[Menu Input Processing]
    B -->|Game Active| E[Game Input Processing]
    B -->|Error| F[Error Input Processing]

    D --> G{Input Type?}
    G -->|Button2| H[Back Navigation]
    G -->|Button1/JS Button| I[Menu Selection]
    G -->|Joystick/D-Pad| J[Menu Navigation]

    E --> K[Delegate to Game Engine]

    F --> L[Button2 → Return to Menu]

    H --> M[Navigate Back in Hierarchy]
    I --> N[Execute Selection]
    J --> O[Update Menu Position]

    N --> P{Selection Type?}
    P -->|Game| Q[Start Game]
    P -->|Submenu| R[Navigate to Submenu]
    P -->|Multiplayer| S[WiFi Check]

    S --> T{WiFi Connected?}
    T -->|Yes| U[Show Multiplayer Menu]
    T -->|No| V[Show WiFi Error]
```

#### Game Lifecycle Management

The system manages complete game lifecycle with proper resource handling:

```mermaid
sequenceDiagram
    participant Main as main.c
    participant UI as console_ui
    participant Controller as game_controller
    participant Engine as game_engine
    participant Menu as menu_system

    Main->>UI: console_ui_init_with_default_menu()
    UI->>Controller: game_controller_init_with_default_menu()
    Controller->>Menu: menu_system_init()
    Controller->>Controller: Show welcome screen

    loop Main Loop
        Main->>UI: console_ui_is_game_active()
        alt Game Active
            Main->>UI: console_ui_run_game()
            UI->>Controller: game_controller_update()
            Controller->>Engine: game_engine_update/render()
        else Menu/Navigation
            Main->>UI: console_ui_handle_input(js_status)
            UI->>Controller: game_controller_handle_input()
            Controller->>Menu: menu_system_handle_navigation()
        end
    end

    Note over Controller: Game Selection
    Controller->>Engine: game_engine_init()
    Controller->>Engine: Start game loop

    Note over Engine: Game Over
    Engine->>Controller: countdown_over = true
    Controller->>Engine: game_engine_cleanup()
    Controller->>Menu: Return to menu
```

#### Error Handling Strategy

The system implements comprehensive error handling with graceful recovery:

```mermaid
flowchart TD
    A[Error Detected] --> B{Error Type?}

    B -->|WiFi Connection| C[WiFi Error State]
    B -->|Menu Navigation| D[Menu Error State]
    B -->|System Error| E[System Error State]

    C --> F[Display WiFi Error Message]
    D --> G[Display Menu Error Message]
    E --> H[Display System Error Message]

    F --> I[Wait for Button2 Input]
    G --> I
    H --> I

    I --> J[Return to Main Menu]
    J --> K[Reset System State]

    style C fill:#ffcdd2
    style D fill:#ffcdd2
    style E fill:#ffcdd2
```

#### Key Design Principles

**1. Layered Architecture**

- Clean separation between application logic, UI abstraction, and hardware
- Each layer has well-defined responsibilities and interfaces

**2. State-Driven Design**

- All system behavior controlled by explicit state machines
- Clear state transitions with proper cleanup

**3. Input Priority System**

- Hardware buttons take precedence over joystick/D-pad
- Context-sensitive input handling based on current state

**4. Resource Management**

- Automatic cleanup on state transitions
- Proper initialization and teardown sequences

**5. Error Recovery**

- Graceful error handling with user feedback
- Automatic recovery to known good states

**6. Modular Game Integration**

- Games plug into the system through the GameEngine interface
- Support for both single-player and multiplayer games

**7. Hardware Abstraction**

- System works with different input methods (joystick, D-pad)
- Display-agnostic through display_manager abstraction

This design provides a robust, maintainable foundation for the gaming console while supporting future expansion and different hardware configurations.
