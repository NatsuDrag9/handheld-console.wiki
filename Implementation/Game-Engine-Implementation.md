### Game Engine Module

#### GameEngine Struct

```C
typedef struct {
    void (*init)(void);              // Initialize game state
    void (*render)(void);            // Draw game state
    void (*cleanup)(void);           // Cleanup resources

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
    .is_d_pad_game = true,
    .game_data = &snake_state
};

// Game registration example (from pacman.c)
GameEngine pacman_game_engine = {
    .init = pacman_init,
    .update_func.update_joystick = pacman_update_joystick,  // Pacman uses joystick
    .render = pacman_render,
    .cleanup = pacman_cleanup,
    .is_d_pad_game = false,
    .game_data = &pacman_state
};
```

#### Common Game State Management

The `base_state` struct contains fields common to all games:

```c
struct {
    uint32_t score;      // Player's current score
    uint8_t lives;       // Remaining lives (initialized to 3)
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

    if (hold_duration <= BUTTON_RESTART_MAX_DURATION) {
        engine->base_state.is_reset = true;  // Short press: Reset
    } else if (hold_duration >= BUTTON_MENU_MIN_DURATION) {
        engine->return_to_main_menu = true;  // Long press: Menu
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
        if (elapsed_time >= RETURN_MESSAGE_START_TIME &&
            elapsed_time < GAME_OVER_MESSAGE_TIME) {

            uint32_t remaining_secs = (GAME_OVER_MESSAGE_TIME - elapsed_time) / 1000;
            char countdown_msg[32];
            snprintf(countdown_msg, sizeof(countdown_msg),
                "Returning to main\n menu in: %lu", remaining_secs + 1);

            // Display with appropriate font for LCD/OLED
            #ifdef DISPLAY_MODULE_LCD
                display_write_string_centered(countdown_msg, Font_11x18, 45, DISPLAY_WHITE);
            #else
                display_write_string_centered(countdown_msg, Font_7x10, 45, DISPLAY_WHITE);
            #endif
        }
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

    bool state_changed = (was_paused != engine->base_state.paused) ||
                        (was_game_over != engine->base_state.game_over);

    // Only clear screen when necessary
    if (state_changed || require_full_refresh) {
        display_clear();
        require_full_refresh = false;
    }

    // Call game-specific render (uses dirty rectangles internally)
    engine->render();

    // ... overlay pause/game over text ...

    display_update();
}
```

**Key Optimizations:**

1. **Conditional Screen Clear**: Only clears when state changes
2. **Static State Tracking**: Compares current vs previous states
3. **Force Refresh Flag**: Ensures clean display after major transitions
4. **Dirty Rectangle Support**: Game-specific renders only update changed areas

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
```

#### Threading Considerations

- Follows a single threaded design as all game engine functions called from main thread
- Button state tracking uses simple flags and timestamps

This implementation provides a robust, efficient game engine suitable for embedded systems while maintaining clean separation between common functionality and game-specific logic.
