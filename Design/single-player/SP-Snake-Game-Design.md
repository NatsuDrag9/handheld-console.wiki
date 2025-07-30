# Single Player Snake Game Design

This document details the design of the classic Snake game implementation for the handheld console, demonstrating the single-player game architecture pattern and optimization strategies.

## Game Overview

The Snake game is a classic arcade-style game where the player controls a snake that moves continuously around the game area, eating food to grow longer while avoiding collisions with itself. The game demonstrates key embedded gaming concepts including real-time movement, collision detection, and progressive difficulty.

### Core Game Rules

1. **Movement**: Snake moves continuously in the current direction at a fixed interval
2. **Growth**: Snake grows by one segment when eating food
3. **Scoring**: Player earns 10 points per food item consumed
4. **Speed**: Game speed increases as score increases (every 20 points)
5. **Collision**: Game ends when snake collides with itself
6. **Lives**: Single life per game session
7. **Wrapping**: Snake wraps around screen edges (toroidal gameplay)

### Victory Conditions

- **Achievement Level**: Score of 100+ points displays "Well Played" message
- **Continuous Play**: No upper limit, game continues until collision

## Sprite System Design

The Snake game implements a dedicated sprite module (`snake_sprite.h/.c`) that provides all visual elements needed for the game, demonstrating the modular sprite architecture pattern used throughout the console.

### Snake-Specific Sprite Architecture

**Sprite Module Location**: `Sprites/snake_sprite.h/.c`

**Design Characteristics:**

- **Hardware Adaptation**: Conditional compilation for LCD (16x16) vs OLED (8x8) displays
- **Animation Support**: Multi-frame animated snake head with tongue animation
- **Visual Consistency**: Coordinated sprite design across all game elements
- **Memory Efficiency**: Static bitmap data with minimal runtime overhead

### Visual Element Design

**Snake Head Sprite Design:**

- **Animation Frames**: Two-frame animation (normal head + tongue out)
- **Directional Rendering**: Rotation support for movement direction indication
- **Visual Features**: Eye patterns for character appeal
- **Hardware Variants**: Optimized bitmap designs for each display type

**Snake Body Sprite Design:**

- **Uniform Appearance**: Consistent body segment visual across all segments
- **Static Rendering**: No animation needed for body segments
- **Grid Alignment**: Perfect SPRITE_SIZE alignment for smooth movement

**Food Sprite Design:**

- **Apple Shape**: Classic apple design for immediate recognition
- **High Contrast**: Optimized visibility against game background
- **Static Sprite**: No animation for food items

### Hardware Adaptation Strategy

**LCD Display Configuration (16x16 pixels):**

```c
#ifdef DISPLAY_MODULE_LCD
// More detailed sprites with higher resolution
// Smoother curves and more visual detail
// Larger eye features for snake head
```

**OLED Display Configuration (8x8 pixels):**

```c
#else
// Simplified but recognizable sprite designs
// Bold features for visibility at small size
// Optimized bit patterns for clarity
```

### Animation Design Strategy

**Snake Head Animation:**

- **Frame Count**: 2 frames for subtle tongue flicking effect
- **Timing**: 500ms between frames for pleasant animation speed
- **Loop Type**: Continuous loop during gameplay
- **Rotation Integration**: Animation frames work with all rotation angles

**Animation State Management:**

- **Global Instance**: Single animated sprite instance for snake head
- **Update Integration**: Animation timing independent of game movement
- **Frame Cycling**: Automatic frame progression through core sprite system

### Visual Consistency Guidelines

## Architecture Design

### Single Player Pattern Implementation

The Snake game follows the single-player architecture pattern with direct GameEngine integration:

```
Snake Game Architecture:
├── snake_game.h/.c          # Main game implementation
├── snake_game_helpers.h/.c  # Shared helper functions
└── game_types.h            # Common data structures
```

### Data Structure Design

**Core Game State:**

```c
typedef struct {
    SnakeState snake;  // Snake entity state
    Position food;     // Current food position
} SnakeGameData;
```

**Snake Entity Design:**

```c
typedef struct {
    coord_t head_x, head_y;     // Head position
    uint8_t direction;          // Current movement direction
    uint8_t length;             // Current snake length
    Position body[64];          // Body segments (max 64)
} SnakeState;
```

**Position System:**

```c
typedef struct {
    coord_t x;  // X coordinate
    coord_t y;  // Y coordinate
} Position;
```

## Game Engine Integration Design

### GameEngine Interface Implementation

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

### Function Responsibilities

**Initialization (`snake_init`):**

- Initialize snake at screen center moving right
- Place initial food at fixed position
- Reset all game state variables
- Initialize rendering optimization tracking

**Update (`snake_update_dpad`):**

- Process player input for direction changes
- Handle time-based snake movement
- Process collision detection
- Update game score and state

**Rendering (`snake_render`):**

- Implement dirty rectangle optimization
- Clear previous positions selectively
- Draw current snake and food positions
- Maintain screen border integrity

**Cleanup (`snake_cleanup`):**

- Reset all game state to initial values
- Clear rendering optimization variables
- Prepare for next game session

## Movement System Design

### Direction-Based Movement

**Movement Algorithm:**

1. Move head one sprite-size unit in current direction
2. Apply screen wrapping if necessary
3. Update body segments to follow head position
4. Each segment moves to the previous segment's old position

**Direction Validation:**

- Prevent direct reversal (can't go from RIGHT to LEFT immediately)
- Allow perpendicular direction changes at any time
- Input validation prevents invalid states

**Screen Wrapping Logic:**

- X-axis: Wrap at screen borders with border offset consideration
- Y-axis: Wrap at game area boundaries (below status bar)
- Handle coordinate underflow for unsigned integer safety

### Timing System Design

**Dynamic Speed Calculation:**

```
Initial Speed: 500ms between moves
Speed Reduction: 20ms faster every 20 points
Minimum Speed: 200ms (maximum difficulty)
```

**Implementation Formula:**

```c
speed_reduction = (score / 20) * 20;
current_speed = max(SNAKE_SPEED - speed_reduction, 200);
```

## Collision Detection Design

### Self-Collision Algorithm

**Detection Method:**

1. Compare snake head position with each body segment
2. Use sprite-size threshold for overlap detection
3. Skip first body segment (immediately behind head)
4. Account for screen wrapping in comparisons

**Collision Response:**

1. Reduce lives by 1
2. If lives > 0: Clear game area and reinitialize
3. If lives = 0: Set `game_over` flag for cleanup

### Food Collision System

**Detection Method:**

- Compare snake head position with food position
- Use sprite-size overlap threshold
- Account for screen wrapping coordinates

**Collision Response:**

1. Increase score by 10 points
2. Grow snake by one segment
3. Spawn new food at valid location
4. Update speed based on new score

## Food Spawning Algorithm Design

### Valid Position Generation

**Algorithm Steps:**

1. Generate random position within game boundaries
2. Check against snake head position
3. Check against all snake body segments
4. Retry up to 100 attempts for valid position
5. Fallback to safe default position if needed

**Boundary Constraints:**

- X: Between border_offset and (screen_width - border_offset - sprite_size)
- Y: Between game_area_top and (screen_height - border_offset - sprite_size)

**Collision Avoidance:**

- Use helper function to check position overlap
- Prevent food spawning on any part of snake
- Ensure minimum distance from snake segments

## Rendering Optimization Design

### Dirty Rectangle Strategy

The Snake game implements rendering optimization to minimize display updates and maintain smooth performance on embedded hardware.

**Optimization Principles:**

1. **Track Previous Positions**: Store entity positions from previous frame
2. **Selective Clearing**: Only clear screen areas that actually changed
3. **Border Preservation**: Maintain screen border integrity without full redraws
4. **Minimal Updates**: Avoid unnecessary display operations

### Position Tracking System

**Static Variables for Optimization:**

```c
static coord_t previous_head_x, previous_head_y;     // Snake head tracking
static coord_t previous_tail_x, previous_tail_y;     // Snake tail tracking
static coord_t previous_food_x, previous_food_y;     // Food position tracking
static uint8_t previous_length;                      // Snake length tracking
static bool first_render;                            // Initial render flag
```

**Tracking Strategy:**

- Store positions before movement calculations
- Compare previous vs current positions
- Only process rendering for changed elements
- Handle edge cases (growth, wrapping, collisions)

### Selective Clearing Algorithm

**Head Position Clearing:**

1. Check if head actually moved
2. Verify position not occupied by body segment
3. Clear with appropriate method based on border proximity
4. Preserve border elements when necessary

**Tail Position Clearing:**

1. Only clear when snake didn't grow (length unchanged)
2. Check if previous tail position is part of current snake
3. Apply buffer clearing for positions away from borders
4. Use border-aware clearing for edge positions

**Food Position Clearing:**

1. Clear previous food position when food moves
2. Handle border proximity with appropriate clearing method
3. Skip clearing if food position unchanged

### Border Management Strategy

**Border Preservation Logic:**

- Detect when clearing operations occur near screen borders
- Automatically redraw affected border sections
- Maintain visual integrity without full screen refreshes
- Periodic border refresh for long-term stability

## Helper Functions Integration Design

### Movement Helpers

**Core Movement Functions:**

- `snake_helper_move_snake()`: Primary movement algorithm
- `snake_helper_wrap_coordinates()`: Screen boundary wrapping
- `snake_helper_apply_direction_change()`: Input validation and application

**Design Benefits:**

- Reusable across single/multiplayer implementations
- Testable in isolation
- Hardware-independent algorithms
- Consistent behavior

### Collision Detection Helpers

**Collision Functions:**

- `snake_helper_check_self_collision()`: Snake body collision detection
- `snake_helper_check_food_collision()`: Food consumption detection
- `snake_helper_positions_overlap()`: Generic position overlap checking

**Algorithm Design:**

- Sprite-size based overlap detection
- Screen wrapping coordinate handling
- Threshold-based collision tolerance
- Performance-optimized comparison loops

### Game Logic Helpers

**State Management Functions:**

- `snake_helper_init_snake()`: Snake initialization with direction
- `snake_helper_grow_snake()`: Snake growth management
- `snake_helper_is_valid_direction_change()`: Input validation
- `snake_helper_calculate_speed()`: Dynamic speed calculation

**Utility Functions:**

- `snake_helper_spawn_food()`: Food placement algorithm
- `snake_helper_copy_snake_state()`: State duplication
- `snake_helper_draw_snake()`: Sprite rendering
- `snake_helper_draw_food()`: Food rendering

## Input Handling Design

### Direction Change System

**Input Processing Flow:**

1. Receive D-pad status from input system
2. Check if input is new (prevent repeat processing)
3. Validate direction change using helper function
4. Apply validated direction change to snake state

**Validation Rules:**

- RIGHT ↔ LEFT: Invalid (direct reversal)
- UP ↔ DOWN: Invalid (direct reversal)
- All perpendicular changes: Valid
- Same direction: Ignored (no state change)

**Timing Considerations:**

- Direction changes are immediate (no delay)
- Movement timing remains constant
- Input responsiveness prioritized over movement frequency

### Input Debouncing Strategy

**Hardware Integration:**

- Leverage system-level input debouncing
- Process only `is_new` flag from DPAD_STATUS
- Prevent input spam and erratic behavior
- Maintain consistent game feel

## Visual Design System

### Sprite Integration

**Snake Head Rendering:**

- Animated sprite with rotation based on direction
- Direction-specific rotation angles:
  - RIGHT: 0° (default)
  - DOWN: 90°
  - LEFT: 180°
  - UP: 270°
- Animation frame cycling for visual appeal

**Snake Body Rendering:**

- Consistent body sprite for all segments
- Static rendering (no rotation needed)
- Uniform visual appearance

**Food Rendering:**

- Dedicated food sprite
- Static positioning
- High contrast for visibility

### Display Layout Design

**Screen Organization:**

```
┌─────────────────────────────┐
│ Status Area (Score/Lives)   │ ← STATUS_START_Y
├─────────────────────────────┤ ← GAME_AREA_TOP
│                             │
│                             │
│        Game Area            │
│     (Snake Movement)        │ ← BORDER
│                             │
│                             │
├─────────────────────────────┤
│        Border               │
└─────────────────────────────┘
```

**Coordinate System:**

- Origin: Top-left corner (0,0)
- X-axis: Left to right
- Y-axis: Top to bottom
- Sprite-size units for movement
- Border offset for game boundaries

## Performance Optimization Design

### Memory Management Strategy

**Static Allocation Design:**

- All game data statically allocated
- No dynamic memory allocation
- Predictable memory footprint
- Stack-based temporary variables only

**Memory Layout:**

```c
// Static game data (340 bytes approximate)
static SnakeGameData snake_data;

// Static optimization variables (< 50 bytes)
static coord_t previous_positions[8];
static timing variables;
static flags and counters;
```

### Rendering Performance

**Frame Rate Optimization:**

- Target consistent frame rate
- Minimize display updates through dirty rectangles
- Selective clearing reduces display operations
- Border preservation prevents full screen redraws

**Display Operation Minimization:**

- Clear only changed regions
- Skip redundant drawing operations
- Batch related display updates
- Optimize for embedded display controllers

### Computational Efficiency

**Algorithm Optimization:**

- O(n) collision detection where n = snake length
- Constant-time direction validation
- Efficient random number generation for food placement
- Minimal floating-point operations

**Loop Optimization:**

- Minimize nested loops
- Early termination conditions
- Cache-friendly memory access patterns
- Avoid unnecessary calculations in tight loops

## Error Handling and Recovery Design

### State Validation

**Game State Integrity:**

- Boundary checking for all coordinates
- Snake length validation (1-63 segments)
- Direction value validation
- Score and lives range checking

**Recovery Strategies:**

- Reset to safe state on validation failure
- Graceful degradation for minor errors
- User notification for critical failures
- Debug logging for development

### Edge Case Handling

**Boundary Conditions:**

- Coordinate underflow protection (unsigned integers)
- Maximum snake length handling (63 segments)
- Food spawning failure recovery
- Display boundary edge cases

**Collision Edge Cases:**

- Simultaneous food and self-collision
- Wrapping coordinate collision detection
- Growth during collision scenarios
- Rendering edge cases near borders

## Game Balance Design

### Progressive Difficulty

**Speed Progression:**

- Initial comfortable speed (500ms)
- Gradual acceleration every 20 points
- Reasonable minimum speed (200ms)
- Maintains playability at high scores

**Scoring System:**

- Fixed 10 points per food item
- Linear progression encourages continued play
- Achievement threshold at 100 points
- No score decay or time pressure

### Playability Considerations

**User Experience:**

- Immediate input response
- Predictable snake behavior
- Clear visual feedback
- Consistent game rules

**Accessibility:**

- High contrast visuals
- Large sprite sizes for visibility
- Simple control scheme (4 directions)
- Clear game over conditions

## Integration Points

### Menu System Integration

**Game Selection:**

- Listed in single-player games menu
- Descriptive name and brief explanation
- Quick access through menu navigation
- Return to menu on game completion

### Display Manager Integration

**Screen Management:**

- Coordinate with display manager for rendering
- Respect display boundaries and status areas
- Integrate with border drawing system
- Handle display-specific optimizations

### Sprite Integration Points

**Helper Function Integration:**

- `snake_helper_draw_snake()`: Uses both animated head and static body sprites
- `snake_helper_draw_food()`: Uses static food sprite
- Rotation support for directional snake head rendering

**Game Loop Integration:**

- Animation updates in main game update cycle
- Sprite rendering through helper function calls
- Consistent sprite coordinate system with game logic

**Memory Layout Design:**

- **Static Allocation**: All sprite data statically allocated
- **Const Data**: Bitmap data stored in program memory
- **Minimal Runtime**: No dynamic sprite allocation or deallocation

### Audio System Integration

**Sound Effect Opportunities:**

- Food consumption sounds
- Direction change feedback
- Game over audio cues
- Achievement sound for high scores

<!-- To Do: Add testing later here or in a separate doc related to testing -->
<!-- ## Testing and Validation Design

### Unit Testing Strategy

**Helper Function Testing:**

- Movement algorithm validation
- Collision detection accuracy
- Coordinate wrapping correctness
- Input validation testing

**Integration Testing:**

- Game engine interface compliance
- Display system integration
- Input system integration
- Menu system integration

### Performance Testing

**Metrics to Monitor:**

- Frame rate consistency under load
- Memory usage stability
- Input response latency
- Display update efficiency

**Stress Testing Scenarios:**

- Maximum snake length (near 63 segments)
- Rapid direction changes
- Extended gameplay sessions
- Edge case collision scenarios -->
