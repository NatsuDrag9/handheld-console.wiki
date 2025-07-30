# Single Player Snake Game Implementation

This document provides a detailed walkthrough of the Snake game implementation, demonstrating the practical application of the single-player games architecture and showcasing optimization techniques for embedded gaming.

## Implementation Overview

The Snake game implementation consists of:

- **Main Game File**: `snake_game.c/.h` - Core game logic and GameEngine integration
- **Helper Functions**: `snake_game_helpers.c/.h` - Reusable snake-specific utilities
- **Data Structures**: `game_types.h` - Common position and coordinate types
- **Sprite Integration**: Snake head animation, body segments, and food sprites

## Sprite Implementation Details

The Snake game's sprite system demonstrates the practical implementation of the modular sprite architecture, with `snake_sprite.h/.c` providing all visual elements needed for the game.

### Sprite Module Structure

**Header File (`snake_sprite.h`):**

```c
#ifndef INC_SPRITES_SNAKE_SPRITE_H_
#define INC_SPRITES_SNAKE_SPRITE_H_

#include "Sprites/sprite.h"

// Snake sprites - extern declarations for use in other files
extern const Sprite snake_head_sprite;
extern const Sprite snake_body_sprite;
extern const Sprite snake_head_frames[];
extern const Sprite food_sprite;

// Animated snake head (for tongue flicking animation)
extern AnimatedSprite snake_head_animated;

#endif /* INC_SPRITES_SNAKE_SPRITE_H_ */
```

### Hardware-Adaptive Bitmap Implementation

**LCD Display Bitmaps (16x16 pixels):**

```c
#ifdef DISPLAY_MODULE_LCD
// Snake head bitmap with detailed eyes and features
static const uint8_t snake_head_bitmap[] = {
    0x0F, 0xF0, 0x3F, 0xFC, 0x7F, 0xFE, 0xFF, 0xFF,
    0xFF, 0xFF, 0xFE, 0x7F, 0xF2, 0x7F, 0xF3, 0xFF,
    0xFF, 0xFF, 0xFE, 0x7F, 0xFE, 0x7F, 0xFF, 0xFF,
    0xFF, 0xFF, 0x7F, 0xFE, 0x3F, 0xFC, 0x0F, 0xF0
};

// Snake head with tongue out - second animation frame
static const uint8_t snake_head_tongue_bitmap[] = {
    0x0F, 0xF0, 0x3F, 0xFC, 0x7F, 0xFE, 0xFF, 0xFF,
    0xFF, 0xFF, 0xFE, 0x7F, 0xF2, 0x7F, 0xF3, 0xFF,
    0xFF, 0xFF, 0xFE, 0x7F, 0xFE, 0x7F, 0xFF, 0xFF,
    0xFF, 0xFF, 0x7F, 0xFE, 0x3F, 0xFC, 0x0F, 0xF1  // Tongue bit
};

// Snake body segment - filled rectangle with rounded edges
static const uint8_t snake_body_bitmap[] = {
    0x0F, 0xF0, 0x3F, 0xFC, 0x7F, 0xFE, 0xFF, 0xFF,
    0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF,
    0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF,
    0xFF, 0xFF, 0x7F, 0xFE, 0x3F, 0xFC, 0x0F, 0xF0
};

// Food bitmap - apple shape with stem
static const uint8_t food_bitmap[] = {
    0x00, 0x00, 0x01, 0x80, 0x03, 0xC0, 0x03, 0xC0,
    0x07, 0xE0, 0x0F, 0xF0, 0x1F, 0xF8, 0x3F, 0xFC,
    0x7F, 0xFE, 0x7F, 0xFE, 0x7F, 0xFE, 0x3F, 0xFC,
    0x1F, 0xF8, 0x0F, 0xF0, 0x07, 0xE0, 0x03, 0xC0
};

#else
```

**OLED Display Bitmaps (8x8 pixels):**

```c
// Snake head bitmap with vertically aligned eyes
static const uint8_t snake_head_bitmap[] = {
    0x7E, // 01111110  - Rounded top
    0xFF, // 11111111  - Full width
    0xE7, // 11100111  - Two eyes vertically aligned
    0xFF, // 11111111
    0xFF, // 11111111
    0xE7, // 11100111  - Two eyes vertically aligned
    0xFF, // 11111111
    0x7E  // 01111110  - Rounded bottom
};

// Snake head with tongue out
static const uint8_t snake_head_tongue_bitmap[] = {
    0x7E, // 01111110
    0xFF, // 11111111
    0xE7, // 11100111  - Eyes
    0xFF, // 11111111
    0xFF, // 11111111
    0xE7, // 11100111  - Eyes
    0xFF, // 11111111
    0x7F  // 01111111  - Tongue on right edge
};

// Snake body segment - solid filled square
static const uint8_t snake_body_bitmap[] = {
    0xFF, // 11111111
    0xFF, // 11111111
    0xFF, // 11111111
    0xFF, // 11111111
    0xFF, // 11111111
    0xFF, // 11111111
    0xFF, // 11111111
    0xFF  // 11111111
};

// Food bitmap - apple shape scaled for 8x8
static const uint8_t food_bitmap[] = {
    0x18, // 00011000 - Stem
    0x3C, // 00111100 - Top curve
    0x7E, // 01111110 - Upper body
    0xFF, // 11111111 - Middle
    0xFF, // 11111111 - Middle
    0x7E, // 01111110 - Lower body
    0x3C, // 00111100 - Bottom curve
    0x18  // 00011000 - Base
};
#endif
```

### Sprite Instance Definitions

**Static Sprite Instances:**

```c
// Define the individual sprite frames
const Sprite snake_head_frame1 = {
    .bitmap = snake_head_bitmap,
    .width = SPRITE_SIZE,
    .height = SPRITE_SIZE
};

const Sprite snake_head_frame2 = {
    .bitmap = snake_head_tongue_bitmap,
    .width = SPRITE_SIZE,
    .height = SPRITE_SIZE
};

const Sprite snake_body_sprite = {
    .bitmap = snake_body_bitmap,
    .width = SPRITE_SIZE,
    .height = SPRITE_SIZE
};

const Sprite food_sprite = {
    .bitmap = food_bitmap,
    .width = SPRITE_SIZE,
    .height = SPRITE_SIZE
};
```

**Animation Frame Array:**

```c
// Array of animation frames for snake head
const Sprite snake_head_frames[] = {
    snake_head_frame1,    // Normal head
    snake_head_frame2     // Head with tongue out
};
```

**Animated Sprite Instance:**

```c
// Animated snake head sprite with global scope
AnimatedSprite snake_head_animated = {
    .frames = snake_head_frames,
    .num_frames = 2,
    .current_frame = 0,
    .frame_delay = 500,     // 500ms between frames
    .last_update = 0
};
```

### Animation Management Implementation

**Animation Update in Game Loop:**

```c
// From snake_game.c - in the main update function
static void snake_update_dpad(DPAD_STATUS dpad_status) {
    // ... game logic ...

    // Update sprite animations independently of game movement timing
    animated_sprite_update(&snake_head_animated);
}
```

**Animation State Management:**

The animation system automatically handles:

- **Frame Cycling**: Transitions between normal and tongue-out frames
- **Timing Control**: 500ms delay provides pleasant animation speed
- **Continuous Loop**: Animation runs throughout gameplay
- **Integration**: Works seamlessly with sprite rotation system

### Memory Layout and Performance

**Static Memory Allocation:**

```c
// All sprite data is statically allocated
// Total memory footprint for Snake sprites:
// - 4 bitmap arrays (size varies by display type)
// - 4 Sprite structures (16 bytes each)
// - 1 AnimatedSprite structure (20 bytes)
// - 1 frame array (8 bytes)
// Total: ~100-200 bytes depending on display type
```

**Performance Characteristics:**

- **Zero Runtime Allocation**: All sprites defined at compile time
- **Efficient Access**: Direct pointer access to sprite data
- **Hardware Optimized**: Bitmap formats optimized for each display type
- **Minimal Processing**: Simple bit pattern rendering

### Integration with Game Systems

**Coordinate System Integration:**

- All sprites use SPRITE_SIZE dimensions for perfect grid alignment
- Coordinate system matches game logic positioning
- Rotation center calculations account for sprite dimensions

**Display System Integration:**

- Sprites automatically adapt to target display hardware
- Color rendering uses display-specific color constants
- Boundary checking handled by core sprite system

**Animation Timing Integration:**

- Animation updates use same timing system as game logic
- Independent timing allows animation at different rates than movement
- Smooth visual feedback independent of game speed changes

This implementation demonstrates how game-specific sprite modules provide complete visual systems while maintaining consistency with the overall sprite architecture.

## Core Data Structures Implementation

### Snake State Structure

```c
typedef struct {
    coord_t head_x, head_y;          // Snake head position
    uint8_t direction;               // Current movement direction (DPAD_DIR_*)
    uint8_t length;                  // Current snake length (1-63)
    Position body[64];               // Body segments array
} SnakeState;
```

**Design Rationale:**

- Fixed-size body array prevents dynamic allocation
- 64-segment maximum provides reasonable upper bound
- Separate head coordinates for efficient access
- Direction stored as enum for validation

### Game Data Structure

```c
typedef struct {
    SnakeState snake;                // Snake entity state
    Position food;                   // Current food position
} SnakeGameData;

// Static game instance
SnakeGameData snake_data = {
    .snake = {
        .head_x = 0,
        .head_y = 0,
        .direction = DPAD_DIR_RIGHT,
        .length = DEFAULT_LIVES,  // Initialize with 1
        .body = {{0}}
    },
    .food = {
        .x = 0,
        .y = 0
    }
};
```

## GameEngine Integration Implementation

### GameEngine Instance Declaration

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
        .lives = 1,                  // Single life game
        .paused = false,
        .game_over = false,
        .is_reset = false
    },
    .is_d_pad_game = true           // Uses D-pad input
};
```

### Function Implementation Details

**Initialization Function:**

```c
static void snake_init(void) {
    SnakeGameData* data = (SnakeGameData*)snake_game_engine.game_data;

    // Initialize snake at screen center, moving right
    snake_helper_init_snake(&data->snake,
                           DISPLAY_WIDTH / 2,
                           DISPLAY_HEIGHT / 2,
                           DPAD_DIR_RIGHT);

    // Place initial food at fixed position
    data->food.x = 16;
    data->food.y = 16;

    // Reset dirty rectangle tracking for rendering optimization
    first_render = true;
    previous_head_x = data->snake.head_x;
    previous_head_y = data->snake.head_y;
    previous_tail_x = data->snake.body[0].x;
    previous_tail_y = data->snake.body[0].y;
    previous_food_x = data->food.x;
    previous_food_y = data->food.y;
    previous_length = data->snake.length;
    previous_score = 0;
    previous_lives = DEFAULT_LIVES;

    // Initialize timing
    last_move_time = get_current_ms();
}
```

## Core Game Logic Implementation

### Update Cycle Implementation

The heart of the Snake game lies in its update function, which handles input, timing, and game state changes:

```c
static void snake_update_dpad(DPAD_STATUS dpad_status) {
    SnakeGameData* data = (SnakeGameData*)snake_game_engine.game_data;
    uint32_t current_time = get_current_ms();

    // Handle direction changes with validation
    handle_direction_change(data, dpad_status);

    // Calculate dynamic speed based on current score
    uint16_t current_speed = snake_helper_calculate_speed(snake_game_engine.base_state.score);

    // Time-based movement system
    if (current_time - last_move_time >= current_speed) {
        // Store previous positions for rendering optimization
        previous_head_x = data->snake.head_x;
        previous_head_y = data->snake.head_y;
        if (data->snake.length > 0) {
            previous_tail_x = data->snake.body[data->snake.length - 1].x;
            previous_tail_y = data->snake.body[data->snake.length - 1].y;
        }

        // Execute snake movement
        snake_helper_move_snake(&data->snake);

        // Process game events
        handle_food_collision(data);
        handle_collision(data);

        // Update timing for next cycle
        last_move_time = current_time;
    }

    // Update sprite animations independently of game logic
    animated_sprite_update(&snake_head_animated);
}
```

### Input Handling Implementation

**Direction Change Processing:**

```c
static void handle_direction_change(SnakeGameData* data, DPAD_STATUS dpad_status) {
    // Only process new input to prevent repeat processing
    if (!dpad_status.is_new) return;

    // Apply direction change with validation through helper
    snake_helper_apply_direction_change(&data->snake, dpad_status.direction);
}
```

**Direction Validation (in helper):**

```c
void snake_helper_apply_direction_change(SnakeState* snake, uint8_t new_direction) {
    if(snake_helper_is_valid_direction_change(snake->direction, new_direction)){
        snake->direction = new_direction;
    }
}

bool snake_helper_is_valid_direction_change(uint8_t current_direction, uint8_t new_direction) {
    switch (new_direction) {
    case DPAD_DIR_RIGHT:
        return (current_direction != DPAD_DIR_LEFT);   // Can't reverse directly
    case DPAD_DIR_LEFT:
        return (current_direction != DPAD_DIR_RIGHT);
    case DPAD_DIR_UP:
        return (current_direction != DPAD_DIR_DOWN);
    case DPAD_DIR_DOWN:
        return (current_direction != DPAD_DIR_UP);
    default:
        return false;  // Invalid direction
    }
}
```

### Collision Detection Implementation

**Food Collision System:**

```c
static void handle_food_collision(SnakeGameData* data) {
    if (snake_helper_check_food_collision(&data->snake, &data->food)) {
        // Grow snake by one segment
        snake_helper_grow_snake(&data->snake);

        // Increase score
        snake_game_engine.base_state.score += 10;

        // Spawn new food at valid location
        snake_helper_spawn_food(&data->food, &data->snake);
    }
}
```

**Self-Collision Detection:**

```c
static void handle_collision(SnakeGameData* data) {
    if (snake_helper_check_self_collision(&data->snake)) {
        if (snake_game_engine.base_state.lives > 0) {
            snake_game_engine.base_state.lives--;

            if (snake_game_engine.base_state.lives == 0) {
                // Game over condition
                snake_game_engine.base_state.game_over = true;
            } else {
                // Reset game state (not used in single-life Snake, but handles multiple lives)
                display_fill_rectangle(
                    BORDER_OFFSET,
                    GAME_AREA_TOP,
                    DISPLAY_WIDTH - BORDER_OFFSET,
                    DISPLAY_HEIGHT - BORDER_OFFSET,
                    DISPLAY_BLACK
                );
                snake_init();
            }
        }
    }
}
```

## Helper Functions Implementation

### Movement Algorithm Implementation

**Core Movement Function:**

```c
void snake_helper_move_snake(SnakeState* snake) {
    coord_t prev_x = snake->head_x;
    coord_t prev_y = snake->head_y;

    // Move head based on current direction
    switch(snake->direction) {
        case DPAD_DIR_RIGHT: snake->head_x += SPRITE_SIZE; break;
        case DPAD_DIR_LEFT:  snake->head_x -= SPRITE_SIZE; break;
        case DPAD_DIR_UP:    snake->head_y -= SPRITE_SIZE; break;
        case DPAD_DIR_DOWN:  snake->head_y += SPRITE_SIZE; break;
    }

    // Apply screen wrapping
    snake_helper_wrap_coordinates(&snake->head_x, &snake->head_y);

    // Update body segments - each follows the previous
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

**Screen Wrapping Implementation:**

```c
void snake_helper_wrap_coordinates(coord_t* x, coord_t* y) {
    // Handle X wrapping with proper underflow check
    if (*x >= DISPLAY_WIDTH - BORDER_OFFSET) {
        *x = BORDER_OFFSET;  // Wrap to left side
    }
    else if (*x <= BORDER_OFFSET || *x > DISPLAY_WIDTH) {  // Catches underflow
        *x = DISPLAY_WIDTH - SPRITE_SIZE - BORDER_OFFSET;  // Wrap to right side
    }

    // Handle Y wrapping
    if (*y >= DISPLAY_HEIGHT - BORDER_OFFSET) {
        *y = GAME_AREA_TOP;  // Wrap to top
    }
    else if (*y <= GAME_AREA_TOP || *y > DISPLAY_HEIGHT) {  // Catches underflow
        *y = DISPLAY_HEIGHT - SPRITE_SIZE - BORDER_OFFSET;  // Wrap to bottom
    }
}
```

### Collision Detection Implementation

**Self-Collision Algorithm:**

```c
bool snake_helper_check_self_collision(SnakeState* snake) {
    // Start from index 1 to skip first body segment (directly behind head)
    for (uint8_t i = 1; i < snake->length; i++) {
        coord_t body_x = snake->body[i].x;
        coord_t body_y = snake->body[i].y;

        // Apply wrapping to body segment for accurate comparison
        snake_helper_wrap_coordinates(&body_x, &body_y);

        // Check for overlap using sprite-size threshold
        if (abs(snake->head_x - body_x) < SPRITE_SIZE &&
            abs(snake->head_y - body_y) < SPRITE_SIZE) {
            return true;  // Collision detected
        }
    }
    return false;  // No collision
}
```

**Food Collision Detection:**

```c
bool snake_helper_check_food_collision(SnakeState* snake, const Position* food) {
    coord_t food_x = food->x;
    coord_t food_y = food->y;

    // Apply wrapping to food position
    snake_helper_wrap_coordinates(&food_x, &food_y);

    // Check for overlap
    return (abs(snake->head_x - food_x) < SPRITE_SIZE &&
            abs(snake->head_y - food_y) < SPRITE_SIZE);
}
```

### Snake Growth Implementation

```c
void snake_helper_grow_snake(SnakeState* snake) {
    if (snake->length < 63) {  // Prevent array overflow
        snake->length++;

        // New segment takes position of previous tail
        // This creates smooth growth behavior
        snake->body[snake->length - 1].x = snake->body[snake->length - 2].x;
        snake->body[snake->length - 1].y = snake->body[snake->length - 2].y;
    }
    // If at maximum length, still award points but don't grow
}
```

### Food Spawning Algorithm Implementation

```c
void snake_helper_spawn_food(Position* food, const SnakeState* snake) {
    bool valid_position = false;
    int attempts = 0;
    const int max_attempts = 100;  // Prevent infinite loop

    while (!valid_position && attempts < max_attempts) {
        // Generate random position within game boundaries
        food->x = BORDER_OFFSET +
            (get_random() % (DISPLAY_WIDTH - 2 * BORDER_OFFSET - SPRITE_SIZE));
        food->y = GAME_AREA_TOP +
            (get_random() % (DISPLAY_HEIGHT - GAME_AREA_TOP - BORDER_OFFSET - SPRITE_SIZE));

        // Check collision with snake head
        if (snake_helper_positions_overlap(food->x, food->y, snake->head_x, snake->head_y)) {
            attempts++;
            continue;
        }

        // Check collision with snake body
        valid_position = true;
        for (uint8_t i = 0; i < snake->length; i++) {
            if (snake_helper_positions_overlap(food->x, food->y,
                                             snake->body[i].x, snake->body[i].y)) {
                valid_position = false;
                break;
            }
        }
        attempts++;
    }

    // Fallback to safe location if no valid position found
    if (!valid_position) {
        food->x = BORDER_OFFSET + SPRITE_SIZE;
        food->y = GAME_AREA_TOP + SPRITE_SIZE;
    }
}
```

**Position Overlap Utility:**

```c
bool snake_helper_positions_overlap(coord_t x1, coord_t y1, coord_t x2, coord_t y2) {
    return (abs(x1 - x2) < SPRITE_SIZE && abs(y1 - y2) < SPRITE_SIZE);
}
```

### Snake Rendering Implementation

```c
// From snake_game_helpers.c
void snake_helper_draw_snake(const SnakeState* snake) {
    // Calculate rotation angle based on movement direction
    uint16_t rotation = 0;
    switch (snake->direction) {
    case DPAD_DIR_RIGHT: rotation = 0;   break;
    case DPAD_DIR_DOWN:  rotation = 90;  break;
    case DPAD_DIR_LEFT:  rotation = 180; break;
    case DPAD_DIR_UP:    rotation = 270; break;
    }

    // Draw animated snake head with directional rotation
    sprite_draw_rotated(&snake_head_animated.frames[snake_head_animated.current_frame],
        snake->head_x, snake->head_y, rotation, DISPLAY_WHITE);

    // Draw snake body segments using static sprite
    for (uint8_t i = 0; i < snake->length; i++) {
        sprite_draw(&snake_body_sprite, snake->body[i].x, snake->body[i].y, DISPLAY_WHITE);
    }
}

void snake_helper_draw_food(const Position* food) {
    sprite_draw(&food_sprite, food->x, food->y, DISPLAY_WHITE);
}
```

## Game Mechanics Implementation

### Dynamic Speed System

```c
uint16_t snake_helper_calculate_speed(uint32_t score) {
    // Reduce speed by 20ms for every 20 points scored
    uint16_t speed_reduction = (score / 20) * 20;

    // Ensure minimum speed of 200ms for playability
    return (SNAKE_SPEED > speed_reduction) ? SNAKE_SPEED - speed_reduction : 200;
}
```

**Speed Progression Example:**

- Score 0-19: 500ms (initial speed)
- Score 20-39: 480ms
- Score 40-59: 460ms
- Score 300+: 200ms (maximum speed)

### Snake Initialization Implementation

```c
void snake_helper_init_snake(SnakeState* snake, coord_t start_x, coord_t start_y, uint8_t start_direction) {
    snake->head_x = start_x;
    snake->head_y = start_y;
    snake->direction = start_direction;
    snake->length = 1;

    // Initialize first body segment behind the head based on direction
    switch (start_direction) {
    case DPAD_DIR_RIGHT:
        snake->body[0].x = start_x - SPRITE_SIZE;  // Behind head
        snake->body[0].y = start_y;
        break;
    case DPAD_DIR_LEFT:
        snake->body[0].x = start_x + SPRITE_SIZE;
        snake->body[0].y = start_y;
        break;
    case DPAD_DIR_UP:
        snake->body[0].x = start_x;
        snake->body[0].y = start_y + SPRITE_SIZE;
        break;
    case DPAD_DIR_DOWN:
        snake->body[0].x = start_x;
        snake->body[0].y = start_y - SPRITE_SIZE;
        break;
    default:
        // Default to right direction setup
        snake->body[0].x = start_x - SPRITE_SIZE;
        snake->body[0].y = start_y;
        break;
    }

    // Clear remaining body segments
    for (uint8_t i = 1; i < 64; i++) {
        snake->body[i].x = 0;
        snake->body[i].y = 0;
    }
}
```

## Rendering Optimization Implementation

### Dirty Rectangle Tracking System

The Snake game implements sophisticated rendering optimization using static variables to track previous positions:

```c
// Dirty rectangle optimization variables
static coord_t previous_head_x = 0, previous_head_y = 0;
static coord_t previous_tail_x = 0, previous_tail_y = 0;
static coord_t previous_food_x = 0, previous_food_y = 0;
static uint8_t previous_length = 0;
static uint32_t previous_score = 0;
static uint8_t previous_lives = 0;
static bool first_render = true;
```

### Selective Position Clearing

**Head Position Clearing:**

```c
static void clear_previous_head_position(SnakeGameData* data) {
    // Skip if head didn't move
    if (previous_head_x == data->snake.head_x && previous_head_y == data->snake.head_y) {
        return;
    }

    // Only clear if position not occupied by body segment
    bool is_occupied = false;
    for (uint8_t i = 0; i < data->snake.length; i++) {
        if (previous_head_x == data->snake.body[i].x &&
            previous_head_y == data->snake.body[i].y) {
            is_occupied = true;
            break;
        }
    }

    if (!is_occupied) {
        // Check if position is safely away from borders
        if (previous_head_x > BORDER_OFFSET &&
            previous_head_x < DISPLAY_WIDTH - BORDER_OFFSET - SPRITE_SIZE &&
            previous_head_y > GAME_AREA_TOP &&
            previous_head_y < DISPLAY_HEIGHT - BORDER_OFFSET - SPRITE_SIZE) {
            // Safe to clear with standard method
            display_clear_region(previous_head_x, previous_head_y, SPRITE_SIZE, SPRITE_SIZE);
        } else {
            // Near border - use border-aware clearing
            clear_and_redraw_border_if_needed(previous_head_x, previous_head_y);
        }
    }
}
```

**Tail Position Clearing:**

```c
static void clear_previous_tail_position(SnakeGameData* data) {
    // Only clear if snake didn't grow and tail position is valid
    if (previous_length != data->snake.length ||
        (previous_tail_x == 0 && previous_tail_y == 0)) {
        return;
    }

    // Check if previous tail position is part of current snake
    bool is_part_of_snake = false;

    // Check against head
    if (previous_tail_x == data->snake.head_x && previous_tail_y == data->snake.head_y) {
        is_part_of_snake = true;
    } else {
        // Check against body segments
        for (uint8_t i = 0; i < data->snake.length; i++) {
            if (previous_tail_x == data->snake.body[i].x &&
                previous_tail_y == data->snake.body[i].y) {
                is_part_of_snake = true;
                break;
            }
        }
    }

    if (!is_part_of_snake) {
        // Check for safe clearing with buffer
        if (previous_tail_x > BORDER_OFFSET + 1 &&
            previous_tail_x < DISPLAY_WIDTH - BORDER_OFFSET - SPRITE_SIZE - 1 &&
            previous_tail_y > GAME_AREA_TOP + 1 &&
            previous_tail_y < DISPLAY_HEIGHT - BORDER_OFFSET - SPRITE_SIZE - 1) {
            // Clear with buffer for smooth appearance
            display_clear_region(
                previous_tail_x - 1,
                previous_tail_y - 1,
                SPRITE_SIZE + 2,
                SPRITE_SIZE + 2
            );
        } else {
            // Near border - use special handling
            clear_and_redraw_border_if_needed(previous_tail_x, previous_tail_y);
        }
    }
}
```

### Border Management Implementation

```c
static void clear_and_redraw_border_if_needed(coord_t x, coord_t y) {
    // Determine if position is near any border
    bool near_border = (x <= BORDER_OFFSET + SPRITE_SIZE ||
                       x >= DISPLAY_WIDTH - BORDER_OFFSET - SPRITE_SIZE - 1 ||
                       y <= GAME_AREA_TOP + SPRITE_SIZE ||
                       y >= DISPLAY_HEIGHT - BORDER_OFFSET - SPRITE_SIZE - 1);

    // Clear the region
    display_clear_region(x, y, SPRITE_SIZE, SPRITE_SIZE);

    // Redraw border if position was near border
    if (near_border) {
        display_draw_border_at(1, STATUS_START_Y, 3, 3);
    }
}
```

### Main Render Function Implementation

```c
static void snake_render(void) {
    SnakeGameData* data = (SnakeGameData*)snake_game_engine.game_data;

    // Initialize display on first render
    if (first_render) {
        // Draw game border
        display_draw_border_at(1, STATUS_START_Y, 3, 3);
        first_render = false;
    }

    // Clear previous positions selectively
    clear_previous_head_position(data);
    clear_previous_tail_position(data);
    clear_previous_food_position(data);

    // Draw current game elements
    draw_snake_and_food(data);

    // Update tracking variables for next frame
    previous_length = data->snake.length;
}
```

### Sprite Rendering Implementation

**Snake Drawing with Rotation:**

```c
void snake_helper_draw_snake(const SnakeState* snake) {
    // Calculate rotation angle based on direction
    uint16_t rotation = 0;
    switch (snake->direction) {
    case DPAD_DIR_RIGHT: rotation = 0;   break;
    case DPAD_DIR_DOWN:  rotation = 90;  break;
    case DPAD_DIR_LEFT:  rotation = 180; break;
    case DPAD_DIR_UP:    rotation = 270; break;
    }

    // Draw animated snake head with proper rotation
    sprite_draw_rotated(&snake_head_animated.frames[snake_head_animated.current_frame],
        snake->head_x, snake->head_y, rotation, DISPLAY_WHITE);

    // Draw body segments
    for (uint8_t i = 0; i < snake->length; i++) {
        sprite_draw(&snake_body_sprite, snake->body[i].x, snake->body[i].y, DISPLAY_WHITE);
    }
}
```

**Combined Drawing Function:**

```c
static void draw_snake_and_food(SnakeGameData* data) {
    // Draw snake using helper function
    snake_helper_draw_snake(&data->snake);

    // Draw food using helper function
    snake_helper_draw_food(&data->food);

    // Periodically redraw border for long-term stability
```
