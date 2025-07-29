# Games Implementation

This document provides implementation details for the games subsystem, covering both single-player and multiplayer game implementations, helper functions, and integration patterns.

## Implementation Structure

### File Organization

```
Game_Engine/Games/
├── Helpers/
│   ├── snake_game_helpers.h/.c
│   └── [other game helpers...]
├── Single_Player/
│   ├── snake_game.h/.c
│   └── [other single player games...]
└── Multi_Player/
    ├── Snake_Game/
    │   ├── mp_snake_main.h/.c
    │   ├── mp_snake_core.h/.c
    │   ├── mp_snake_network.h/.c
    │   └── mp_snake_render.h/.c
    └── [other multiplayer games...]
```

## Common Data Structures

### Core Game Types

From `game_types.h`:

```c
typedef struct {
    coord_t x;
    coord_t y;
} Position;
```

This fundamental structure provides consistent coordinate handling throughout all games.

### Game Engine Integration

All games implement the `GameEngine` interface:

```c
GameEngine snake_game_engine = {
    .init = snake_init,
    .render = snake_render,
    .cleanup = snake_cleanup,
    .update_func = {
        .update_dpad = snake_update_dpad
    },
    .show_game_over_message = snake_show_game_over_message,
    .game_data = &snake_data,
    .base_state = {
        .score = 0,
        .lives = 1,
        .paused = false,
        .game_over = false,
        .is_reset = false
    },
    .is_d_pad_game = true
};
```

## Helper Functions Implementation

### Design Philosophy

Each game implements its own set of helper functions that contain pure game logic without hardware dependencies, enabling maximum reusability between single and multiplayer versions of the same game.

**Example Implementation Pattern from Snake Game:**

```c
// From snake_game_helpers.c
void snake_helper_move_snake(SnakeState* snake) {
    coord_t prev_x = snake->head_x;
    coord_t prev_y = snake->head_y;

    // Update head position based on direction
    switch(snake->direction) {
        case DPAD_DIR_RIGHT: snake->head_x += SPRITE_SIZE; break;
        case DPAD_DIR_LEFT:  snake->head_x -= SPRITE_SIZE; break;
        case DPAD_DIR_UP:    snake->head_y -= SPRITE_SIZE; break;
        case DPAD_DIR_DOWN:  snake->head_y += SPRITE_SIZE; break;
    }

    // Handle screen wrapping
    snake_helper_wrap_coordinates(&snake->head_x, &snake->head_y);

    // Update body segments
    for(uint8_t i = 0; i < snake->length; i++) {
        coord_t temp_x = snake->body[i].x;
        coord_t temp_y = snake->body[i].y;

        snake->body[i].x = prev_x;
        snake->body[i].y = prev_y;

        prev_x = temp_x;
        prev_y = temp_y;
    }
}
```

### Game-Specific Helper Categories

**Snake Game Helper Functions:**

- Movement and coordinate wrapping
- Collision detection (self and food)
- Snake growth and initialization
- Direction validation and sprite rendering

Each game would have its own helper file with game-specific algorithms and utilities.

## Single Player Implementation Pattern

### Core Implementation Structure

Single player games follow a direct implementation approach with static allocation:

```c
// Game data structure from snake_game.c
typedef struct {
    SnakeState snake;
    Position food;
} SnakeGameData;

// Static game instance
static SnakeGameData snake_data = {
    .snake = {
        .head_x = 0,
        .head_y = 0,
        .direction = DPAD_DIR_RIGHT,
        .length = DEFAULT_LIVES,
        .body = {{0}}
    },
    .food = {
        .x = 0,
        .y = 0
    }
};

// Game engine instance
GameEngine snake_game_engine = {
    .init = snake_init,
    .render = snake_render,
    .cleanup = snake_cleanup,
    .update_func = {.update_dpad = snake_update_dpad},
    .game_data = &snake_data,
    .is_d_pad_game = true
};
```

### Update Cycle Implementation

```c
static void snake_update_dpad(DPAD_STATUS dpad_status) {
    SnakeGameData* data = (SnakeGameData*)snake_game_engine.game_data;
    uint32_t current_time = get_current_ms();

    // Handle input with validation
    handle_direction_change(data, dpad_status);

    // Time-based updates with dynamic timing
    uint16_t current_speed = snake_helper_calculate_speed(snake_game_engine.base_state.score);
    if (current_time - last_move_time >= current_speed) {
        // Store previous positions for rendering optimization
        previous_head_x = data->snake.head_x;
        previous_head_y = data->snake.head_y;
        if (data->snake.length > 0) {
            previous_tail_x = data->snake.body[data->snake.length - 1].x;
            previous_tail_y = data->snake.body[data->snake.length - 1].y;
        }

        // Update game state
        snake_helper_move_snake(&data->snake);

        // Check collisions and handle events
        handle_food_collision(data);
        handle_collision(data);

        last_move_time = current_time;
    }

    // Update animations independently of game logic
    animated_sprite_update(&snake_head_animated);
}
```

### Rendering Implementation

Single player games implement game-specific rendering optimizations. Each game creates its own rendering functions tailored to its specific needs. For detailed rendering implementation, see the specific game implementation files.

### Example: Snake Game Implementation

For detailed single player implementation, see [Snake Game Implementation](SP-Snake-Game-Implementation).

## Multiplayer Implementation Pattern

This implementation follows the 4-file layered architecture implementation:

**Main File Implementation (`mp_<game>_game_main.c`):**

Provides the public interface and GameEngine integration for multiplayer snake. Coordinates between core game logic, network communication, and rendering subsystems. Implements the standard GameEngine interface functions (init, update_dpad, render, cleanup) while managing game phase transitions, player communication, and exposing game state queries. Acts as the central orchestrator connecting the three specialized modules for complete multiplayer functionality.

**Core File Implementation (`mp_<game>_game_core.c`):**

Contains pure game logic and state management without network dependencies. Manages two-player states using shared helper functions (also used by the corresponding single-player game). Handles movement simulation, player state queries, input validation, and server state reconciliation. Defines game phases (waiting, playing, ended), player identification, and game results while maintaining authoritative server state synchronization.

**Network File Implementation (`mp_<game>_game_network.c`):**

Handles all network communication and message parsing for multiplayer gameplay. Implements message sending functions for player input and ready signals, plus parsing functions for player updates, game events, and state synchronization. Registers callbacks with the serial communication system to process incoming game data and connection status changes. Manages protocol-specific message formatting and parsing for seamless server communication.

**Render File Implementation (`mp_<game>_game_render.c`):**

Manages multiplayer-specific rendering including dual-player visualization, game phase displays, and connection status indicators. Renders both player sprites with distinct visual identification, displays multiplayer-specific UI elements like opponent scores and connection status. Adapts single-player rendering concepts for competitive multiplayer gameplay game phase transitions. Provides initialization and cleanup for rendering resources.

## Integration Patterns

### Game Registration and Lifecycle

Games integrate with the console system through the GameEngine interface and are registered in the menu system through screen identifiers:

```c
// Example GameEngine registration (single player)
GameEngine snake_game_engine = {
    .init = snake_init,
    .render = snake_render,
    .cleanup = snake_cleanup,
    .update_func = {.update_dpad = snake_update_dpad},
    .show_game_over_message = snake_show_game_over_message,
    .game_data = &snake_data,
    .base_state = {
        .score = 0,
        .lives = 1,
        .paused = false,
        .game_over = false,
        .is_reset = false
    },
    .is_d_pad_game = true
};

// Example GameEngine registration (multiplayer)
GameEngine mp_snake_game_engine = {
    .init = mp_snake_init,
    .render = mp_snake_render,
    .cleanup = mp_snake_cleanup,
    .update_func = {.update_dpad = mp_snake_update_dpad},
    .show_game_over_message = mp_snake_show_game_over_message,
    .game_data = &mp_snake_data,
    .base_state = {/* initial state */},
    .is_d_pad_game = true
};
```

The **Game LifeCycle Management** in [game controller](System-Coordinator-Implementation#game-controller-implementation) manages the complete lifecycle through the GameEngine interface assigned to the `current_engine` variable.

### Screen Identifier Mapping

Games are identified by unique screen IDs that map to specific GameEngine as mentioned in **Game Engine Resolution** in [game controller](System-Coordinator-Implementation#game-controller-implementation).

### Communication Integration (Multiplayer)

Multiplayer games integrate with the communication system through callback registration:

```c
// Network callback registration for multiplayer games
void register_multiplayer_game_callbacks(void) {
    serial_comm_register_game_data_callback(mp_snake_on_game_data_received);
    serial_comm_register_connection_callback(mp_snake_on_connection_received);
}

// Game-specific network callbacks
void mp_snake_on_game_data_received(const uart_game_data_t* game_data) {
    // Parse and process game data
    mp_snake_parse_game_state(game_data->data);
}

void mp_snake_on_connection_received(const uart_connection_message_t* message) {
    // Handle connection state changes
    mp_snake_handle_connection_change(message);
}
```

This integration pattern ensures games can be easily added to the system by implementing the GameEngine interface and registering appropriate screen identifiers, with automatic lifecycle management and communication handling for multiplayer games.

<!-- To Do: Add testing and debugging later -->

<!-- ## Testing and Debugging Implementation -->

## Game-Specific Implementation Details

For detailed implementation of specific games:

- [Snake Game Implementation](SP-Snake-Game-Implementation) - Complete single player snake game walkthrough
- [Multiplayer Snake Game Implementation](MP-Snake-Game-Implementation) - Network-enabled snake game (when implemented)
- [Additional games as implemented...]
