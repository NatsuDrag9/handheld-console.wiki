# Games Implementation

This document provides implementation details for the games subsystem, covering both single-player and multiplayer game implementations, helper functions, and integration patterns.

## Implementation Structure

### File Organization

```
Game_Engine/Games/
├── Helpers/
│ ├── snake_game_helpers.h/.c
│ └── [other game helpers...]
├── Single_Player/
│ ├── snake_game.h/.c
│ └── [other single player games...]
├── Multi_Player/
│ ├── Snake_Game/
│ │ ├── mp_snake_main.h/.c
│ │ ├── mp_snake_core.h/.c
│ │ ├── mp_snake_network.h/.c
│ │ └── mp_snake_render.h/.c
│ └── [other multiplayer games...]
└── Sprites/
    ├── sprite.h/.c # Core sprite system
    └── snake_sprite.h/.c # Game-specific sprites
```

## Sprite System Implementation

The sprite system provides the foundational rendering capabilities for all games in the console, offering both static and animated sprite support with hardware abstraction.

### Core Data Structures

**Basic Sprite Structure:**

```c
typedef struct {
    const uint8_t* bitmap;    // Bitmap data
    uint8_t width;           // Sprite width
    uint8_t height;          // Sprite height
} Sprite;
```

**Animated Sprite Structure:**

```c
typedef struct {
    const Sprite* frames;     // Array of sprite frames
    uint8_t num_frames;       // Number of frames
    uint8_t current_frame;    // Current frame index
    uint32_t frame_delay;     // Delay between frames
    uint32_t last_update;     // Time of last frame update
} AnimatedSprite;
```

### Hardware Adaptation

The sprite system automatically configures itself based on the target display hardware:

```c
#ifdef DISPLAY_MODULE_LCD
#define STATUS_START_Y 19 // Font_11X18's height + 1
#define SPRITE_SIZE  16    // Size of sprites in pixels
#define TILE_SIZE 16
#else
#define STATUS_START_Y 11 // Font_7X10's height + 1
#define SPRITE_SIZE  8    // Size of sprites in pixels
#define TILE_SIZE 8
#endif

// Game area definitions
#define BORDER_OFFSET     8    // Offset from screen border
#define GAME_AREA_TOP (STATUS_START_Y+1)       // Offset from top for UI elements
```

### Core Sprite Operations

**Basic Sprite Rendering:**

```c
void sprite_draw(const Sprite* sprite, uint16_t x, uint16_t y, DisplayColor color) {
    display_draw_bitmap(x, y, sprite->bitmap, sprite->width, sprite->height, color);
}
```

**Rotated Sprite Rendering:**

```c
void sprite_draw_rotated(const Sprite* sprite, uint16_t x, uint16_t y, uint16_t angle, DisplayColor color) {
    float rad = angle * 3.14159f / 180.0f;
    float sin_a = sinf(rad);
    float cos_a = cosf(rad);

    for(uint16_t sy = 0; sy < sprite->height; sy++) {
        for(uint16_t sx = 0; sx < sprite->width; sx++) {
            uint8_t byte_idx = sy * ((sprite->width + 7) / 8) + sx / 8;
            uint8_t bit_idx = 7 - (sx % 8);

            if(sprite->bitmap[byte_idx] & (1 << bit_idx)) {
                float dx = (float)(sx - sprite->width/2);
                float dy = (float)(sy - sprite->height/2);
                int16_t rx = x + (int16_t)(dx * cos_a - dy * sin_a + sprite->width/2);
                int16_t ry = y + (int16_t)(dx * sin_a + dy * cos_a + sprite->height/2);

                if(rx >= 0 && rx < DISPLAY_WIDTH && ry >= 0 && ry < DISPLAY_HEIGHT) {
                    display_draw_pixel(rx, ry, color);
                }
            }
        }
    }
}
```

**Scaled Sprite Rendering:**

```c
void sprite_draw_scaled(const Sprite* sprite, uint16_t x, uint16_t y, float scale, DisplayColor color) {
    uint16_t scaled_width = (uint16_t)(sprite->width * scale);
    uint16_t scaled_height = (uint16_t)(sprite->height * scale);

    for(uint16_t dy = 0; dy < scaled_height; dy++) {
        for(uint16_t dx = 0; dx < scaled_width; dx++) {
            uint16_t sx = (uint16_t)(dx / scale);
            uint16_t sy = (uint16_t)(dy / scale);

            uint8_t byte_idx = sy * ((sprite->width + 7) / 8) + sx / 8;
            uint8_t bit_idx = 7 - (sx % 8);

            if(sprite->bitmap[byte_idx] & (1 << bit_idx)) {
                uint16_t px = x + dx;
                uint16_t py = y + dy;
                if(px < DISPLAY_WIDTH && py < DISPLAY_HEIGHT) {
                    display_draw_pixel(px, py, color);
                }
            }
        }
    }
}
```

### Animation System Implementation

**Animation Update Function:**

```c
void animated_sprite_update(AnimatedSprite* sprite) {
    uint32_t current_time = get_current_ms();
    if(current_time - sprite->last_update >= sprite->frame_delay) {
        sprite->current_frame = (sprite->current_frame + 1) % sprite->num_frames;
        sprite->last_update = current_time;
    }
}
```

**Animated Sprite Rendering:**

```c
void animated_sprite_draw(const AnimatedSprite* sprite, uint16_t x, uint16_t y, DisplayColor color) {
    sprite_draw(&sprite->frames[sprite->current_frame], x, y, color);
}
```

### Sprite Usage Patterns

**Static Sprite Implementation:**

```c
// Define sprite bitmap data
static const uint8_t food_bitmap[] = {
    0xFF, 0xFF,
    0xFF, 0xFF,
    // ... bitmap data
};

// Create sprite instance
static const Sprite food_sprite = {
    .bitmap = food_bitmap,
    .width = SPRITE_SIZE,
    .height = SPRITE_SIZE
};

// Usage in game rendering
sprite_draw(&food_sprite, food_x, food_y, DISPLAY_COLOR_WHITE);
```

**Animated Sprite Implementation:**

```c
// Define animation frames
static const Sprite snake_head_frames[] = {
    {.bitmap = snake_head_frame1, .width = SPRITE_SIZE, .height = SPRITE_SIZE},
    {.bitmap = snake_head_frame2, .width = SPRITE_SIZE, .height = SPRITE_SIZE},
    // ... more frames
};

// Create animated sprite
static AnimatedSprite snake_head_animated = {
    .frames = snake_head_frames,
    .num_frames = 2,
    .current_frame = 0,
    .frame_delay = 500,  // 500ms between frames
    .last_update = 0
};

// Usage in game update cycle
animated_sprite_update(&snake_head_animated);
animated_sprite_draw(&snake_head_animated, head_x, head_y, DISPLAY_COLOR_WHITE);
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

Note: Sprite instances are defined in the dedicated game sprite module and accessed through extern declarations in the main game files.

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

Single player games implement game-specific rendering optimizations using the sprite system for consistent visual output. Each game creates its own rendering functions tailored to its specific needs. For detailed rendering implementation, see the specific game implementation files - for example, read [Snake Game Implementation](Sp-Snake-Game-Implementation).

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

### Sprite System Integration Patterns

**Sprite Resource Management:**

```c
// Game initialization with sprite setup
static void game_init(void) {
    // Initialize static sprites
    food_sprite.bitmap = food_bitmap_data;
    food_sprite.width = SPRITE_SIZE;
    food_sprite.height = SPRITE_SIZE;

    // Initialize animated sprites
    player_head_animated.frames = head_animation_frames;
    player_head_animated.num_frames = HEAD_FRAME_COUNT;
    player_head_animated.frame_delay = ANIMATION_SPEED;
    player_head_animated.current_frame = 0;
    player_head_animated.last_update = get_current_ms();
}

// Game cleanup with sprite resource release
static void game_cleanup(void) {
    // Reset animation states
    player_head_animated.current_frame = 0;
    player_head_animated.last_update = 0;

    // Clear any cached sprite data if needed
    // (Most sprites use static data, so minimal cleanup required)
}
```

This integration pattern ensures games can be easily added to the system by implementing the GameEngine interface, utilizing the sprite system for consistent rendering, and registering appropriate screen identifiers, with automatic lifecycle management and communication handling for multiplayer games.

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

- [Snake Game Implementation](Sp-Snake-Game-Implementation) - Complete single player snake game walkthrough
- [Multiplayer Snake Game Implementation](Mp-Snake-Game-Implementation) - Network-enabled snake game (when implemented)
<!-- - [Additional games as implemented...] -->
