## Multiplayer Snake Game Design

This document details the design of the multiplayer Snake game implementation for the handheld console, demonstrating the 4-file multiplayer game architecture pattern with client-server networking and state synchronization.

### Game Overview

The Multiplayer Snake game is a competitive real-time implementation where two players compete to achieve the highest score while avoiding collisions. The game demonstrates advanced embedded gaming concepts including network communication, server state reconciliation, movement simulation, and multiplayer rendering optimization.

#### Core Game Rules

<!-- To Do: Update game rules when game is fully ready  -->

1. **Two-Player Competition**: Simultaneous gameplay with Player 1 and Player 2
2. **Shared Game Area**: Both players operate in the same toroidal game space
3. **Individual Scoring**: Each player earns points for consuming food
4. **Target Score Victory**: First player to reach target score wins
5. **Collision System**: Players can collide with themselves or each other
6. **Server Authority**: All game state changes are validated by the server
7. **Real-time Synchronization**: Client state continuously synchronized with server

#### Victory Conditions

<!-- To Do: Update when game is fully ready  -->

- **Target Score Achievement**: First player to reach the configured target score
- **Last Player Standing**: Survive when opponent collides
- **Score Comparison**: Higher score wins if both players collide simultaneously

### Architecture Design

#### 4-File Multiplayer Pattern Implementation

The Multiplayer Snake game follows the layered 4-file architecture pattern for separation of concerns:

```
Multiplayer Snake Architecture:
├── mp_snake_main.h/.c       # GameEngine integration & orchestration
├── mp_snake_core.h/.c       # Pure game logic & state management
├── mp_snake_network.h/.c    # Network communication & message parsing
└── mp_snake_render.h/.c     # Multiplayer rendering & UI
```

#### Data Structure Design

**Core Multiplayer Game State:**

```c
typedef struct {
    // Server-authoritative state
    char session_id[7];
    char local_player_client_id[7];

    SnakeState player1;
    SnakeState player2;
    Position server_food;
    uint32_t server_scores[2];
    bool players_alive[2];

    // Game configuration
    MultiplayerPlayerId local_player_id;
    MultiplayerPlayerId opponent_player_id;
    uint32_t target_score;
    MultiplayerGamePhase phase;
    MultiplayerGameResult winner;

    // Network timing
    uint32_t last_server_update_time;
    uint32_t last_input_send_time;
    uint32_t game_start_time;

    // Connection status
    bool connected_to_server;
    bool opponent_connected;
} MultiplayerSnakeGameData;
```

**Game Phase Management:**

```c
typedef enum {
    MP_PHASE_WAITING,       // Waiting for second player
    MP_PHASE_PLAYING,       // Game in progress
    MP_PHASE_ENDED          // Game finished
} MultiplayerGamePhase;
```

**Player Identification System:**

```c
typedef enum {
    MP_PLAYER_1 = 1,
    MP_PLAYER_2 = 2
} MultiplayerPlayerId;
```

### Client-Server Architecture Design

#### Server Authority Model

**Server Responsibilities:**

- Authoritative game state management for both players
- Movement validation and collision detection
- Food spawning and scoring logic
- Game timing and phase transitions
- State synchronization broadcasts

**Client Responsibilities:**

- Input capture and transmission to server
- Local movement simulation for responsiveness
- Server state reconciliation
- Rendering and user interface
- Connection management

#### Game Specfic Network Communication Design

**Message Types:**

```c
// Client → Server Messages
- player_action: Input commands (direction changes)
- game_event: Player ready signals and configuration

// Server → Client Messages
- player_update: Authoritative game state updates
- game_event: Game events (collisions, food consumption)
- game_state: Complete state synchronization
```

**Communication Flow:**

1. **Client Input**: Player actions sent immediately to server
2. **Server Processing**: Server validates and applies actions
3. **State Broadcasting**: Server sends updated state to all clients
4. **Client Reconciliation**: Clients reconcile local state with server
5. **Local Simulation**: Clients simulate movement between server updates

#### State Synchronization Strategy

**Reconciliation Process:**

1. **Comparison Phase**: Compare local state with received server state
2. **Discrepancy Detection**: Identify differences in player positions, scores, and status
3. **Authority Resolution**: Server state takes precedence over local predictions
4. **State Application**: Apply authoritative server state to local game
5. **Optimization**: Track reconciliation frequency for network optimization

### 4-File Layered Architecture Detailed Design

#### Main File Design (`mp_snake_main.h/.c`)

**Design Responsibilities:**

- **GameEngine Integration**: Implements standard GameEngine interface
- **Module Orchestration**: Coordinates core, network, and render modules
- **Public API**: Provides external interface for game controller
- **Lifecycle Management**: Handles initialization, update, render, and cleanup cycles
- **Communication Processing**: Manages serial communication message handling

**Key Design Patterns:**

- **Facade Pattern**: Simplifies interaction with complex multiplayer subsystems
- **Mediator Pattern**: Coordinates communication between specialized modules
- **State Machine**: Manages game phases and transitions

#### Core File Design (`mp_snake_core.h/.c`)

**Design Responsibilities:**

- **Pure Game Logic**: Movement algorithms, collision detection, scoring
- **State Management**: Dual-player state tracking and validation
- **Movement Simulation**: Local movement prediction between server updates
- **Server Reconciliation**: State comparison and authority resolution
- **Event Handling**: Processing game events from server

**Design Characteristics:**

- **Network Independent**: No direct network communication dependencies
- **Deterministic Logic**: Predictable game behavior for simulation
- **Helper Integration**: Leverages shared snake game helper functions
- **State Encapsulation**: Centralized access to multiplayer game state

#### Network File Design (`mp_snake_network.h/.c`)

**Design Responsibilities:**

- **Parsing Game Events**: Interpreting server responses and state updates
- **Callback Management**: Handling asynchronous network events

**Message Design Patterns:**

- **Input Messaging**: Direction changes with player identification
- **State Updates**: Complete game state synchronization
- **Event Messaging**: Discrete game events (collisions, scoring)
- **Metadata Inclusion**: Timing and sequence information for synchronization

#### Render File Design (`mp_snake_render.h/.c`)

**Design Responsibilities:**

- **Multiplayer Visualization**: Dual-player snake rendering with differentiation
- **Phase-Specific Rendering**: Different displays for waiting, playing, and ended phases
- **Connection Status**: Displays visual feedback for network connectivity
- **Performance Optimization**: Dirty rectangle tracking for multiple entities
- **UI Coordination**: Score display, player identification, and status information

**Rendering Strategies:**

- **Player Differentiation**: Visual distinction between local and opponent players
- **Status Integration**: Connection and game phase status display
- **Optimization**: Multi-entity dirty rectangle clearing
- **Responsive Feedback**: Immediate visual response to local inputs

### Movement Simulation Design

#### Server-Authoritative Movement System

**Simulation Strategy:**

- **Server Authority**: All authoritative movement controlled by server
- **Local Visual Simulation**: Both players move locally for visual smoothness between server updates
- **No State Prediction**: Client never predicts game state changes locally
- **Server Synchronization**: Continuous reconciliation with authoritative server state
- **Visual Responsiveness**: Smooth visual feedback while maintaining server authority

**Simulation Control:**

- **Start/Stop Management**: Enable simulation during active gameplay only
- **Phase Coordination**: Align simulation with game phase transitions
- **Server Reconciliation**: Apply server state when discrepancies detected

#### Input Handling Strategy

**Input Flow Design:**

1. **Local Capture**: D-pad input captured by main module
2. **Validation**: Core module validates direction change legality
3. **Network Transmission**: Valid inputs sent immediately to server
4. **Server Processing**: Server applies direction changes to authoritative game state
5. **Local Simulation**: Client continues moving players based on last known directions
6. **State Reconciliation**: Server periodically sends updated scores, lengths, alive status, and food position

**Server-First Approach:**

- **Continuous Visual Movement**: Sprites move immediately based on current server-confirmed directions
- **Server State Authority**: All game logic (scoring, collisions, food) controlled by server
- **Smooth Visual Feedback**: Local movement simulation provides immediate visual responsiveness

### Sprite System Integration Design

#### Multiplayer Sprite Strategy

**Sprite Module Integration:**

- **Shared Sprites**: Utilizes `snake_sprite.h/.c` for consistency with single-player
<!-- To Do: Color coded player differentiation -->
- **Player Differentiation**: Visual distinction between Player 1 and Player 2
- **State-Based Rendering**: Different sprite rendering based on player alive/dead status
- **Animation Coordination**: Synchronized sprite animations across players

**Rendering Coordination:**

- **Helper Integration**: Render module uses `snake_helper_draw_snake()` for both players
- **Position Tracking**: Separate dirty rectangle tracking for each player
- **Food Rendering**: Shared food sprite rendering using `snake_helper_draw_food()`

#### Visual Differentiation Strategy

**Player Identification:**

- **Current Implementation**: Both players use same sprite set
- **Position Strategy**: Different starting positions for visual separation

### Network Protocol Design

#### Message Format Strategy

**Input Messages:**

```c
// player_action message format
metadata: "player:1,time:1234567"
game_data: "direction:2"
```

**State Update Messages:**

```c
// player_update message format
game_data: "p1:len:3,alive:1;p2:len:2,alive:1;food:x:45,y:67;scores:10,5"
```

**Event Messages:**

```c
// game_event message format
game_data: "{"event":"food_eaten","playerId":1,"newFoodX":23,"newFoodY":45}"
```

#### Coordinate Conversion Strategy

**Server-Client Mapping:**

- **Server Coordinates**: 8-pixel grid units for network efficiency
- **Device Coordinates**: Actual pixel coordinates (8 pixel sprites)
- **Conversion Function**: `mp_snake_server_to_device_coord()` for consistent mapping
- **Position Accuracy**: Maintains visual precision across different display hardware

### Integration Points

#### GameEngine Integration

- **Initialization**: Setup of all multiplayer subsystems
- **Update Cycle**: Coordinated input processing and state updates
- **Rendering**: Orchestrated multi-module rendering pipeline
- **Cleanup**: Proper resource management and state reset

#### Serial Communication Integration

**Callback Registration:**

- **Game Data Callbacks**: Registration for server state updates
- **Connection Callbacks**: Monitoring of network connectivity
- **Status Callbacks**: System status change notifications
- **Command Callbacks**: Server command processing

#### Helper Function Integration

**Shared Algorithm Usage:**

- **Movement Logic**: Utilizes `snake_helper_move_snake()` for both players
- **Collision Detection**: Shared collision algorithms for consistency
- **Coordinate Management**: Screen wrapping and boundary handling
- **Rendering Functions**: Consistent sprite drawing across game modes
