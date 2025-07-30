# Games Design

The handheld console implements a dual-category gaming system supporting both single-player offline games and multiplayer networked games. Some of the games are only d-pad controlled (like the Snake Game) while others are joystick controlled for better player experience. This document outlines the architectural patterns, design principles, and implementation strategies for both game categories.

## Game Engine Integration

All games integrate with the console through the unified GameEngine interface:

```c
typedef struct {
    void (*init)(void);
    void (*render)(void);
    void (*cleanup)(void);
    GameUpdateFunctions update_func;
    void (*show_game_over_message)(void);
    void* game_data;
    GameBaseState base_state;
    bool is_d_pad_game;
} GameEngine;
```

This interface ensures consistent integration patterns while allowing game-specific customization through the `game_data` pointer and specialized update functions.

## Sprite System Architecture

The console provides a unified sprite rendering system that supports both static and animated sprites across all games. The sprite system is designed to be hardware-independent and provides a consistent interface for all game implementations.

### Design Philosophy

The sprite system follows these core principles:

- **Hardware Abstraction**: Automatic scaling and positioning based on display capabilities
- **Modular Design**: Each game implements its own sprite module for game-specific visual elements
- **Animation Support**: Frame-based animation system with timing control
- **Transformation Support**: Built-in rotation and scaling capabilities
- **Consistent Interface**: Unified API across all game implementations

### Sprite System Components

**Core Sprite System (`Sprites/sprite.h/.c`)**:

- Basic sprite rendering functions
- Animation timing and frame management
- Transformation operations (rotation, scaling)
- Hardware adaptation macros

**Game-Specific Sprite Modules (`Sprites/<game>_sprite.h/.c`)**:

- Game-specific sprite definitions and bitmap data
- Hardware-adaptive sprite implementations
- Animated sprite instances for each game
- Game-specific sprite utilities

### Integration Architecture

Each game follows a consistent pattern for sprite integration:

1. **Sprite Module**: Defines all sprites needed for the game
2. **Helper Integration**: Helper functions use sprites for rendering
3. **Game Logic**: Main game coordinates sprite updates and animations
4. **Display Adaptation**: Sprites automatically adapt to different display hardware

This modular approach ensures that sprite management remains organized while providing maximum flexibility for individual games.

## Single Player Games Design

### Architecture Pattern

Single player games follow a straightforward implementation pattern optimized for immediate response and local state management.

**Design Characteristics:**

- **Direct Implementation**: Monolithic game logic with helper function support
- **Immediate Response**: Direct input handling with instant visual feedback
- **Local State**: All game state managed locally without external dependencies
- **Offline Operation**: No network requirements or connectivity dependencies
- **Sprite Integration**: Uses game-specific sprite modules for visual elements

**File Structure:**

```
.
└── Game_Engine/
    └── Games/
        └── Single_Player/
            └──<game>_game.h/.c     # Main game implementation
```

**State Management Pattern:**

```c
typedef struct {
    SnakeState snake;                // Snake entity state
    Position food;                   // Food position
} SnakeGameData;
```

**Key Design Principles:**

- **Simple State Management**: Direct manipulation of game state
- **Performance Optimized**: Dirty rectangle rendering and selective updates
- **Helper Integration**: Leverage shared algorithms for common operations
- **Memory Efficient**: Static allocation with fixed-size data structures

**Example**: See [Snake Game Design](Sp-Snake-Game-Design)

## Multiplayer Games Design

### Architecture Pattern

Multiplayer games use a sophisticated 4-file modular architecture for separation of concerns and network synchronization.

**Design Characteristics:**

- **Client-Server Model**: Authoritative server with local client prediction
- **Modular Structure**: Clear separation between logic, networking, and rendering
- **State Synchronization**: Coordinated state management across multiple players
- **Network Resilience**: Error handling and recovery mechanisms

**File Structure:**

```
Multi_Player/<Game>/
├── <game>_main.h/.c      # Game engine integration & lifecycle
├── <game>_core.h/.c      # Core game logic & state management
├── <game>_network.h/.c   # Network protocol & synchronization
└── <game>_render.h/.c    # Rendering pipeline & visual effects
```

### 4-File Architecture Detail

**Main File (`<game>_main.h/.c`):**

- GameEngine interface implementation
- Game lifecycle management (init, cleanup, game over)
- Integration with core game logic and network systems
- Input handling and routing

**Core File (`<game>_core.h/.c`):**

- Pure game logic implementation
- Game rule validation and enforcement
- Local state management
- AI algorithms (if applicable)

**Network File (`<game>_network.h/.c`):**

- Network protocol message handling
- State synchronization with server
- Error detection and recovery
- Message parsing and generation

**Render File (`<game>_render.h/.c`):**

- Rendering pipeline implementation
- Interpolation between network updates
- Predictive rendering for responsiveness
- Visual effects and animations using game's AnimatedSprite instances

### State Management Design

```c
typedef struct {
    // Local player state - immediate updates
    LocalGameState local_state;

    // Authoritative server state - network synchronized
    NetworkGameState network_state;

    // Rendering optimization data
    RenderState render_state;

    // Synchronization tracking
    uint32_t last_network_update;
    bool state_needs_reconciliation;
    uint16_t prediction_frame;
} MultiplayerGameData;
```

### Network Protocol Design

**Message Types:**

```c
typedef enum {
    MSG_PLAYER_JOIN,        // Player joining game session
    MSG_PLAYER_INPUT,       // Player input commands
    MSG_GAME_STATE_UPDATE,  // Authoritative state updates
    MSG_GAME_EVENT,         // Game events (scoring, collisions)
    MSG_PLAYER_DISCONNECT   // Player leaving session
} NetworkMessageType;
```

**Communication Flow:**

1. **Client → Server**: Player inputs and actions
2. **Server → Clients**: Authoritative game state updates
3. **Server → Clients**: Game events and notifications
4. **Bidirectional**: Connection management and heartbeats

### Client-Server Architecture

**Server Responsibilities:**

- Authoritative game state management
- Player action validation and processing
- Game rule enforcement
- State synchronization broadcasts
- Session management and matchmaking

**Client Responsibilities:**

- Local input handling and validation
- Optimistic state prediction
- Server state reconciliation
- Rendering and user interface
- Network error handling

**Examples from Snake Game**: Competitive snake game with collision detection

## Helper Functions Architecture

### Design Philosophy

Each game has its own set of helper functions which implement shared game mechanics and utilities that can be reused across both single-player and multiplayer implementations.

**Location**: `Game_Engine/Games/Helpers/`

**Design Principles:**

- **Stateless Operations**: Functions operate only on passed parameters
- **Hardware Independent**: No direct hardware or display dependencies
- **Pure Game Logic**: Focus on algorithms and game mechanics
- **Maximum Reusability**: Usable in both single and multiplayer contexts
- **Easy Testing**: Simple to unit test in isolation

## Rendering Strategy

### Single Player Rendering

**Direct Rendering Approach:**

- Immediate sprite drawing with hardware acceleration
- Game-specific optimization techniques to minimize display updates
- Selective clearing of changed areas only
- Each game implements its own optimized rendering logic
- Consistent sprite operations through dedicated sprite modules

### Multiplayer Rendering

**Advanced Rendering Pipeline:**

- **Interpolation**: Smooth movement between network state updates
- **Prediction**: Local state prediction for immediate input response
- **Server Reconciliation**: State correction when authoritative updates from server arrive
- **Priority Rendering**: Critical game elements rendered first
- **Animation Synchronization**: Coordinated animated sprites across network clients

### Sprite System Integration

**Game-Specific Sprite Modules:**

- Each game implements its own sprite module (e.g., `snake_sprite.h/.c`)
- Hardware-adaptive sprite definitions for different display configurations
- Centralized sprite management for each game's visual elements
- Consistent animation timing and visual effects within each game

**Cross-Game Consistency:**

- Unified sprite rendering interface across all games
- Consistent animation timing through core sprite system
- Standardized coordinate systems and positioning
- Hardware-adaptive scaling for different display configurations

## Game Development Guidelines

### Adding New Single Player Games

1. **Create Game Data Structure**: Define game-specific state and entities
2. **Implement GameEngine Interface**: Initialize all required function pointers
3. **Design Sprite Assets**: Create game-specific sprite module following established patterns
4. **Utilize Helper Functions**: Leverage existing algorithms where possible
5. **Integrate Sprite System**: Use dedicated sprite module for all rendering operations
6. **Optimize Rendering**: Implement dirty rectangle tracking with sprite-based updates
7. **Add Proper Cleanup**: Ensure complete state reset on game end

### Adding New Multiplayer Games

1. **Design 4-File Structure**: Plan separation of concerns across files
2. **Define Network Protocol**: Specify message types and data formats
3. **Create Sprite Assets**: Design game-specific sprite module for multiplayer visual elements
4. **Implement State Synchronization**: Handle client-server communication
5. **Create Rendering Pipeline**: Add interpolation and prediction using sprite transformations
6. **Integrate Animation System**: Use game's AnimatedSprite instances for dynamic visual elements
7. **Add Error Handling**: Implement comprehensive network error recovery
8. **Test Network Edge Cases**: Validate behavior under various network conditions

<!-- To Do: Add Testing and Debugging if required cause I may follow the same pattern across the application -->

## Game-Specific Design Details

For detailed design of each game:

- [Snake Game Design](Sp-Snake-Game-Design) - Complete single player snake game walkthrough
- [Multiplayer Snake Game Design](Mp-Snake-Game-Design) - Network-enabled multiplayer snake game
<!-- - [Additional games as implemented...] -->
