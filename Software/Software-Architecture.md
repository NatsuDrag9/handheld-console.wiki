<!-- Complete Game Architecture Description
System Initialization

System Configuration

HAL_Init() initializes the hardware abstraction layer
System_Init() configures core system components (clock, flash, etc.)
console_peripherals_init() initializes all hardware peripherals


Peripheral Initialization

Display (OLED/LCD)
Input devices (Joystick, D-pad, Push buttons)
Audio system
Communication interfaces (Serial/UART for WiFi)



User Interface Flow

Welcome Sequence

oled_show_screen(SCREEN_WELCOME) displays welcome message
Short delay for user to see welcome screen


Menu System

oled_show_screen(SCREEN_MENU) displays the main menu
Menu items stored in current_menu array with title and screen type
Display shows scrollable menu with cursor selection


Input Handling in Menu

oled_menu_handle_input() polls for joystick/D-pad input
Up/down navigation handled by handle_menu_navigation()
Selection handled by handle_menu_selection()
Status bar with WiFi connection indicator updated periodically



Game Engine Architecture

Game Engine Initialization

When a game is selected, game_engine_init() is called
Initializes base game state (score, lives, pause state)
Calls game-specific initialization function through function pointer


Game Loop (Complete)

Input Processing

joystick_get_status() or d_pad_get_status() based on game type
pb1_get_state() and PB_Driver_ReadPin2() for button controls
Button 1 toggles pause state
Button 2 (short press) resets game
Button 2 (long press) returns to main menu


State Update

game_engine_update() updates game state based on input
Calls game-specific update function through function pointer
Updates only when game is not paused and not in game over state


Rendering

game_engine_render() handles display updates
Uses dirty rectangle optimization (only redraws changed areas)
Forces full refresh on state changes (pause, game over)
Draws status bar with score and lives
Calls game-specific render function
Overlays pause or game over messages when needed


Game Over Handling

game_engine_render_countdown() displays countdown after game over
Automatically returns to main menu after countdown expires
game_engine_cleanup() releases resources




Game Engine Cleanup

Called when exiting a game
Calls game-specific cleanup function



Display System

Rendering Optimization

Uses dirty rectangle rendering instead of double-buffering
Only redraws changed areas of the screen for better performance
Forces full screen refresh on major state changes


Status Bar

Shows WiFi connection status
Displays game score and lives during gameplay
Updated at regular intervals



WiFi Communication

Serial Communication

Uses UART to communicate with ESP32 module
Periodically scans for WiFi networks when not connected
Connection status displayed in status bar


AT Command Processing

State machine for AT command handling
Processes responses asynchronously -->

<!-- Game Loop Flow in Detail
1. Main Loop Entry (in main.c)
   - Check if game is active with oled_is_game_active()
   - If active, call oled_run_game()
   - If not active, handle menu input

2. Game Loop (in oled_run_game())
   - Throttle game updates using FRAME_RATE constant
   - Get current game engine based on selected menu item
   - Process in following sequence:

3. Button Action Handling (handle_game_button_actions())
   - Check for reset request (short Button 2 press)
   - Check for return to menu request (long Button 2 press)
   - Exit early if returning to menu

4. Game State Processing (process_game_loop())
   - Get input from appropriate controller (joystick or D-pad)
   - Update game state with controller input
   - Update status bar with score/lives
   - Render the game with optimizations

5. Game Over Handling (handle_game_over())
   - If game over and countdown finished, clean up and return to menu
   - Otherwise continue game loop

6. Frame Rate Control
   - Track last frame time to maintain consistent game speed

 -->

## Handheld Console Software Architecture

This page describe the software architecture with flow diagrams wherever applicable.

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

## Game State Machine

```mermaid
stateDiagram-v2
    [*] --> Menu
    Menu --> GameInit: Game Selected
    GameInit --> GameRunning: Initialization Complete
    GameRunning --> GamePaused: Button1 Press
    GamePaused --> GameRunning: Button1 Press
    GameRunning --> GameOver: Lives = 0
    GameOver --> Menu: Countdown Complete
    GameRunning --> GameReset: Button2 Short Press
    GameReset --> GameInit
    GameRunning --> Menu: Button2 Long Press
    GamePaused --> Menu: Button2 Long Press
```

## Display Update Process

```mermaid
flowchart LR
    subgraph "Standard Rendering"
        A[Clear Screen] --> B[Draw All Elements]
        B --> C[Update Display]
    end

    subgraph "Dirty Rectangle Optimization"
        D[Identify Changed Areas] --> E[Clear Only Changed Regions]
        E --> F[Redraw Only Changed Elements]
        F --> G[Update Display]
    end

    subgraph "Conditions for Full Refresh"
        H[State Changes] --> I[Pause/Unpause]
        H --> J[Game Over]
        H --> K[Reset Game]
        H --> L[Menu Transition]
    end
```

## Communication Architecture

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

## Function Call Hierarchy

```mermaid
flowchart TD
    Main[main.c] --> OLED[oled_run_game]
    OLED --> Engine[game_engine_update/render]
    Engine --> EngineFunc[game-specific function pointers]

    subgraph "Input Path"
        JS[joystick_get_status] --> GameInput[game_engine_update]
        DP[d_pad_get_status] --> GameInput
        PB[push_button_get_state] --> ButtonHandling[game_engine_handle_buttons]
    end

    subgraph "Render Path"
        GameRender[game_engine_render] --> GameSpecificRender[game-specific render function]
        GameRender --> DisplayAPI[display_update]
    end
```
