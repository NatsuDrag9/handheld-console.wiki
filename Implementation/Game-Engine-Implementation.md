### Game Engine Module

#### GameEngine Struct

```C
typedef struct {
    void (*init)(void);              // Initialize game state
    void (*render)(void);            // Draw game state
    void (*cleanup)(void);           // Cleanup resources
    void (*show_game_over_message)(void); // Displays a custom game over message

    // Union for different update function signatures
    union {
        UpdateWithJoystick update_joystick;
        UpdateWithDPad update_dpad;
    } update_func;  // Game logic update

    struct {
        uint32_t score;
        uint8_t lives;
        bool paused;
        bool game_over;
        bool is_reset;
    } base_state;

    void* game_data;  // Game-specific data
    bool countdown_over;
    bool return_to_main_menu;
    bool is_d_pad_game;  // Flag to determine input type
} GameEngine;
```

#### Function Pointer Implementation

The GameEngine uses function pointers to provide a common interface for different games:

```c
// Game registration example (from snake.c)
GameEngine snake_game_engine = {
    .init = snake_init,
    .update_func.update_dpad = snake_update_dpad,  // Snake uses D-pad
    .render = snake_render,
    .cleanup = snake_cleanup,
    .show_game_over_message = snake_show_game_over_message,
    .is_d_pad_game = true,
    .game_data = &snake_state
};

// Game registration example (from pacman.c)
GameEngine pacman_game_engine = {
    .init = pacman_init,
    .update_func.update_joystick = pacman_update_joystick,  // Pacman uses joystick
    .render = pacman_render,
    .cleanup = pacman_cleanup,
    .show_game_over_message = pacman_show_game_over_message,
    .is_d_pad_game = false,
    .game_data = &pacman_state
};
```

#### Common Game State Management

The `base_state` struct contains fields common to all games:

```c
struct {
    uint32_t score;      // Player's current score
    uint8_t lives;       // Remaining lives (initialized to DEFAULT_LIVES)
    bool paused;         // Game pause state
    bool game_over;      // Game over condition
    bool is_reset;       // Reset request flag
} base_state;
```

**Implementation Details:**

- **Score Management**: Updated by individual games via `engine->base_state.score += points`
- **Lives System**: Decremented on collision/failure, game over at 0
- **Pause State**: Toggled by Button1, prevents game logic updates
- **Reset Flag**: Set by short Button2 press, triggers `game_engine_init()`

#### Input System Implementation

The union-based approach allows different input methods per game:

```c
// In game_engine_update()
if (engine->is_d_pad_game) {
    DPAD_STATUS* dpad_status = (DPAD_STATUS*)input_data;
    if (engine->update_func.update_dpad != NULL) {
        engine->update_func.update_dpad(*dpad_status);
    }
} else {
    JoystickStatus* js_status = (JoystickStatus*)input_data;
    if (engine->update_func.update_joystick != NULL) {
        engine->update_func.update_joystick(*js_status);
    }
}
```

**Why Union Instead of Separate Function Pointers:**

- Memory efficient (only stores one function pointer)
- Type safety through `is_d_pad_game` flag
- Clear indication of input method per game

#### Static Variable Management

The implementation uses static variables for engine-wide state:

```c
static uint32_t game_over_start_time = 0;
static uint32_t button2_press_start_time = 0;
static bool button2_being_held = false;
static bool require_full_refresh = true;
```

**State Persistence Across Calls:**

- `game_over_start_time`: Tracks game over countdown timer
- `button2_press_start_time`: Measures button hold duration
- `button2_being_held`: Prevents multiple timer starts
- `require_full_refresh`: Forces full screen redraw when needed

#### Button Implementation Details

**Button1 (Pause/Resume):**

```c
if (pb1_state && !engine->base_state.game_over) {
    engine->base_state.paused = !engine->base_state.paused;
    require_full_refresh = true;
}
```

**Button2 (Reset/Menu) with Timing:**

```c
// Start timing on press
if (PB_Driver_ReadPin2() && !button2_being_held) {
    button2_being_held = true;
    button2_press_start_time = current_time;
}

// Process on release
if (!PB_Driver_ReadPin2() && button2_being_held) {
    uint32_t hold_duration = current_time - button2_press_start_time;

    if (hold_duration <= BUTTON_RESTART_MAX_DURATION) {  // ≤ 1.2s
        if (!engine->base_state.game_over) {
            engine->base_state.is_reset = true;  // Short press: Reset
            require_full_refresh = true;
            game_engine_network_cleanup();  // Clear network errors on reset
        }
    } else if (hold_duration >= BUTTON_MENU_MIN_DURATION) {  // ≥ 2.0s
        engine->return_to_main_menu = true;  // Long press: Menu
        require_full_refresh = true;
    }
    button2_being_held = false;
}
```

**Implementation Note:** Uses raw pin reading (`PB_Driver_ReadPin2()`) instead of debounced state to get precise timing measurements.

#### Game Over Countdown Implementation

```c
void game_engine_render_countdown(GameEngine* engine) {
    // ... timer logic ...

    // Only update text when second changes (optimization)
    if (current_second != last_second) {
        // Only show countdown message between 5-10 seconds
        if (elapsed_time >= RETURN_MESSAGE_START_TIME &&
            elapsed_time < GAME_OVER_MESSAGE_TIME) {

            uint32_t remaining_secs = (GAME_OVER_MESSAGE_TIME - elapsed_time) / 1000;
            char countdown_msg[64];
            snprintf(countdown_msg, sizeof(countdown_msg),
                "Returning to main menu in: %lu", remaining_secs + 1);

            display_manager_show_centered_message(countdown_msg, 45);
        }
        last_second = current_second;
    }

    if (elapsed_time >= GAME_OVER_MESSAGE_TIME) {
        engine->countdown_over = true;  // Set true when countdown is complete
        return;
    }
}
```

**Optimization:** Only redraws countdown text when the second value changes, not every frame.

#### Rendering Optimization Implementation

```c
void game_engine_render(GameEngine* engine) {
    // Track state changes for optimization
    static bool was_paused = false;
    static bool was_game_over = false;
    static bool was_network_error = false;

    bool current_network_error = game_engine_network_has_error();
    bool state_changed = (was_paused != engine->base_state.paused) ||
                        (was_game_over != engine->base_state.game_over) ||
                        (was_network_error != current_network_error);

    // Only clear screen when necessary
    if (state_changed || require_full_refresh) {
        display_manager_clear_screen();
        require_full_refresh = false;
    }

    // Call game-specific render (uses dirty rectangles internally)
    engine->render();

    // Render network error if present
    if (current_network_error) {
        game_engine_network_render_error();
    }

    // Render paused message if game is paused
    if (engine->base_state.paused) {
        game_engine_render_paused_message();
    }

    // Show custom game over message only once when state first changes
    if (engine->base_state.game_over && !was_game_over) {
        if (engine->show_game_over_message) {
            engine->show_game_over_message();
        }
    }

    // Render countdown if in game over state
    if (engine->base_state.game_over) {
        game_engine_render_countdown(engine);
    }

    // Update state tracking
    was_paused = engine->base_state.paused;
    was_game_over = engine->base_state.game_over;
    was_network_error = current_network_error;

    display_manager_update();
}
```

**Key Optimizations:**

1. **Conditional Screen Clear**: Only clears when state changes
2. **Static State Tracking**: Compares current vs previous states
3. **Force Refresh Flag**: Ensures clean display after major transitions
4. **Network Error Tracking**: Includes network state in change detection
5. **Dirty Rectangle Support**: Game-specific renders only update changed areas

#### Network Error Handling Implementation

The game engine includes integrated network error handling for multiplayer games through the `game_engine_network` module:

```c
// Static variables for network error state
static bool network_error_displayed = false;
static uint32_t network_error_start_time = 0;
static uint32_t last_network_error_check = 0;

// Configuration constants
static const uint32_t NETWORK_ERROR_CHECK_INTERVAL_MS = 1000; // Check every second
static const uint32_t NETWORK_ERROR_EXIT_DELAY_MS = 3000; // Exit after 3 seconds
```

**Network Error Detection:**

```c
void game_engine_network_check_errors(GameEngine* engine) {
    uint32_t current_time = get_current_ms();

    // Don't check too frequently
    if (current_time - last_network_error_check < NETWORK_ERROR_CHECK_INTERVAL_MS) {
        return;
    }
    last_network_error_check = current_time;

    // Check if serial_comm has detected a network error
    if (serial_comm_has_network_error()) {
        if (!network_error_displayed) {
            // Start error display timer
            network_error_displayed = true;
            network_error_start_time = current_time;
        } else {
            // Check if we should exit the game
            uint32_t error_duration = current_time - network_error_start_time;
            if (error_duration >= NETWORK_ERROR_EXIT_DELAY_MS) {
                engine->return_to_main_menu = true;
            }
        }
    } else {
        // Network error cleared
        if (network_error_displayed) {
            clear_network_error_display();
        }
    }
}
```

**Network Error Rendering:**

```c
void game_engine_network_render_error(void) {
    if (!network_error_displayed) return;

    uint32_t current_time = get_current_ms();
    uint32_t error_duration = current_time - network_error_start_time;

    if (error_duration < NETWORK_ERROR_EXIT_DELAY_MS) {
        // Get error message from serial communication module
        const char* error_message = serial_comm_get_error_message();

        // Show connection lost message for first 2 seconds
        if (error_duration < 2000) {
            if(error_message) {
                display_manager_show_centered_message(error_message, DISPLAY_HEIGHT/2 - 20);
            }
        } else {
            // Show exit countdown for remaining time
            uint32_t remaining_ms = NETWORK_ERROR_EXIT_DELAY_MS - error_duration;
            uint32_t remaining_seconds = (remaining_ms / 1000) + 1;

            char exit_msg[64];
            snprintf(exit_msg, sizeof(exit_msg), "Returning to menu in %lu...", remaining_seconds);

            if(error_message) {
                display_manager_show_centered_message(error_message, DISPLAY_HEIGHT/2 - 20);
            }
            display_manager_show_centered_message(exit_msg, DISPLAY_HEIGHT/2);
        }
    }
}
```

**Network Integration in Game Lifecycle:**

```c
// Initialize network handling
void game_engine_init(GameEngine* engine) {
    // ... other initialization ...
    game_engine_network_init();
    // ... continue initialization ...
}

// Check for network errors every update
void game_engine_update(GameEngine* engine, void* input_data) {
    // ... handle buttons ...
    game_engine_network_check_errors(engine);
    // ... continue update logic ...
}

// Clean up network resources
void game_engine_cleanup(GameEngine* engine) {
    // ... other cleanup ...
    game_engine_network_cleanup();
    // ... continue cleanup ...
}
```

**Key Network Features:**

1. **Non-blocking Error Detection**: Checks every 1000ms to avoid performance impact
2. **Graceful Error Display**: Shows connection lost message before forcing exit
3. **Automatic Recovery**: Clears error state when connection restored
4. **User Feedback**: Clear countdown messaging with remaining time
5. **Integration with Reset**: Network errors are cleared on game reset

#### Memory Management

**Static Allocation Strategy:**

```c
// Game-specific data stored separately
extern SnakeGame snake_state;
extern PacmanGame pacman_state;

// Engines reference game data via void pointer
.game_data = &snake_state
```

**Benefits:**

- No dynamic allocation (no malloc/free)
- Predictable memory usage
- No memory fragmentation
- Suitable for resource-constrained embedded systems

#### Error Handling

**Defensive Programming Practices:**

```c
// Always check function pointers before calling
if (engine && engine->init) {
    engine->init();
}

// Validate union function pointers
if (engine->update_func.update_dpad != NULL) {
    engine->update_func.update_dpad(*dpad_status);
}

// Check for custom game over message function
if (engine->show_game_over_message) {
    engine->show_game_over_message();
}
```

#### Threading Considerations

- Follows a single threaded design as all game engine functions called from main thread
- Button state tracking uses simple flags and timestamps
- Network error checking uses time-based intervals to prevent blocking

This implementation provides a robust, efficient game engine suitable for embedded systems while maintaining clean separation between common functionality and game-specific logic. The integrated network error handling ensures reliable multiplayer game operation with graceful error recovery.
