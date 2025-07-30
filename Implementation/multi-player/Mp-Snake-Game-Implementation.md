## Multiplayer Snake Game Implementation

This document provides a detailed walkthrough of the Multiplayer Snake game implementation, demonstrating the practical application of the 4-file multiplayer layered architecture with client-server synchronization and real-time gameplay.

### Implementation Overview

The Multiplayer Snake game implementation consists of:

- **Main Module**: `mp_snake_main.c/.h` - GameEngine integration and orchestration
- **Core Module**: `mp_snake_core.c/.h` - Pure game logic and state management
- **Network Module**: `mp_snake_network.c/.h` - Communication and message parsing
- **Render Module**: `mp_snake_render.c/.h` - Multiplayer rendering and optimization
- **Shared Resources**: Snake game helpers and sprite system integration

### Core Data Structures Implementation

#### Multiplayer Game State Structure

```c
typedef struct {
    // Server-authoritative state (received from server)
    char session_id[7];
    char local_player_client_id[7];

    SnakeState player1;
    SnakeState player2;
    Position server_food;
    uint32_t server_scores[2];          // [player1_score, player2_score]
    bool players_alive[2];              // [player1_alive, player2_alive]

    // Game configuration
    MultiplayerPlayerId local_player_id;    // 1 or 2
    MultiplayerPlayerId opponent_player_id; // 1 or 2
    uint32_t target_score;                  // Score needed to win
    MultiplayerGamePhase phase;
    MultiplayerGameResult winner;

    // Timing
    uint32_t last_server_update_time;
    uint32_t last_input_send_time;
    uint32_t game_start_time;

    // Connection status
    bool connected_to_server;
    bool opponent_connected;
} MultiplayerSnakeGameData;

// Static global instance
MultiplayerSnakeGameData mp_snake_data = { 0 };
```

#### Server State Reconciliation Structure

```c
typedef struct {
    uint8_t player1_length;
    uint8_t player2_length;
    bool player1_alive;
    bool player2_alive;
    uint32_t player1_score;
    uint32_t player2_score;
    Position food_position;
    bool valid;
} TempServerState;
```

### GameEngine Integration Implementation

#### GameEngine Instance Declaration

```c
GameEngine mp_snake_game_engine = {
    .init = mp_snake_init_game_engine,
    .render = mp_snake_render_internal,
    .cleanup = mp_snake_cleanup_internal,
    .show_game_over_message = mp_snake_show_game_over_message_internal,
    .update_func = {
        .update_dpad = mp_snake_update_dpad_internal
    },
    .game_data = &mp_snake_data,
    .base_state = {
        .score = 0,
        .lives = 1,        // Multiplayer typically has single life
        .paused = false,
        .game_over = false,
        .is_reset = false
    },
    .is_d_pad_game = true
};
```

#### Main Module Implementation (`mp_snake_main.c`)

**Initialization Function:**

```c
static void mp_snake_init_game_engine(void) {
    DEBUG_PRINTF(false, "Multiplayer snake initializing for Player %d\r\n", mp_snake_data.local_player_id);

    // 1. Load local player data and send ready message
    mp_snake_load_local_player_data();

    // 2. Initialize core game logic with loaded player ID
    mp_snake_core_init(mp_snake_data.local_player_id, mp_snake_data.target_score);

    // 3. Try to load opponent data (may not be available yet)
    mp_snake_load_opponent_data();

    // 4. Initialize rendering
    mp_snake_render_init();

    // 5. Register network callbacks
    serial_comm_register_game_data_callback(mp_snake_on_game_data_received);
    serial_comm_register_connection_message_callback(mp_snake_on_connection_received);
    serial_comm_register_status_callback(on_status_received_in_game);
    serial_comm_register_command_callback(on_command_received);

    is_initialized = true;
}
```

**Update Cycle Implementation:**

```c
void mp_snake_update_dpad(DPAD_STATUS dpad_status) {
    if (!is_initialized || mp_snake_data.phase != MP_PHASE_PLAYING) return;
    if (!mp_snake_data.players_alive[mp_snake_data.local_player_id - 1]) return;

    // Send input to server without local prediction
    if (dpad_status.is_new && mp_snake_can_change_direction(dpad_status.direction)) {
        mp_snake_send_input_to_server(dpad_status.direction);
        DEBUG_PRINTF(false, "Input sent to server: direction=%d\r\n", dpad_status.direction);
    }

    // Update movement simulation for responsiveness
    mp_snake_move_all_players_locally();
}
```

**Render Orchestration:**

```c
void mp_snake_render(void) {
    if (!is_initialized) return;

    // Process any pending communication first
    mp_snake_process_communication();

    // Gather all data for renderer
    MultiplayerGamePhase game_phase = mp_snake_data.phase;
    uint8_t player_count;
    SnakeState* players = mp_snake_get_all_players(&player_count);
    Position* food = mp_snake_get_food();
    GameStats game_stats = mp_snake_get_game_stats();
    ProtocolState connection_status = serial_comm_get_state();
    bool is_spectator = false;

    // Call renderer with all data
    mp_snake_render_game(
        game_phase,
        players,
        player_count,
        food,
        &game_stats,
        connection_status,
        mp_snake_data.local_player_id,
        is_spectator
    );
}
```

### Core Game Logic Implementation (`mp_snake_core.c`)

#### State Management Implementation

**Initialization:**

```c
void mp_snake_core_init(MultiplayerPlayerId player_id, uint32_t target_score) {
    // Reset all state
    memset(&mp_snake_data, 0, sizeof(MultiplayerSnakeGameData));

    mp_snake_data.local_player_id = player_id;
    mp_snake_data.target_score = target_score;
    mp_snake_data.phase = MP_PHASE_WAITING;
    mp_snake_data.winner = MP_RESULT_ONGOING;

    // Initialize both players using helper functions
    coord_t start_x = DISPLAY_WIDTH / 2;
    coord_t start_y = DISPLAY_HEIGHT / 2;

    // Player 1 starts on left side, Player 2 on right side
    snake_helper_init_snake(&mp_snake_data.player1,
        start_x - 32, start_y, DPAD_DIR_RIGHT);
    snake_helper_init_snake(&mp_snake_data.player2,
        start_x + 32, start_y, DPAD_DIR_LEFT);

    // Initialize food position
    mp_snake_data.server_food.x = start_x;
    mp_snake_data.server_food.y = start_y - 32;

    // Set both players as alive initially
    mp_snake_data.players_alive[0] = true;
    mp_snake_data.players_alive[1] = true;
}
```

#### Movement Simulation Implementation

**Local Movement Simulation:**

```c
void mp_snake_move_all_players_locally(void) {
    if (!movement_simulation_active || mp_snake_data.phase != MP_PHASE_PLAYING) {
        return;
    }

    uint32_t current_time = get_current_ms();
    if (current_time - last_movement_time < MOVEMENT_INTERVAL_MS) {
        return; // Not time to move yet
    }

    // Move all players
    if (mp_snake_data.players_alive[0]) {
        snake_helper_move_snake(&mp_snake_data.player1);
        snake_helper_wrap_coordinates(&mp_snake_data.player1.head_x,
            &mp_snake_data.player1.head_y);
    }

    if (mp_snake_data.players_alive[1]) {
        snake_helper_move_snake(&mp_snake_data.player2);
        snake_helper_wrap_coordinates(&mp_snake_data.player2.head_x,
            &mp_snake_data.player2.head_y);
    }

    last_movement_time = current_time;
}
```

#### Server State Reconciliation Implementation

**Reconciliation Process:**

```c
void mp_snake_reconcile_with_server(const TempServerState* server_state) {
    if (!server_state || !server_state->valid) return;

    bool discrepancies_found = false;

    // Player 1 reconciliation with detailed logging
    if (mp_snake_data.player1.length != server_state->player1_length) {
        DEBUG_PRINTF(false, "[RECONCILIATION] P1 length mismatch: local=%d, server=%d\r\n",
            mp_snake_data.player1.length, server_state->player1_length);
        discrepancies_found = true;
    }

    if (mp_snake_data.players_alive[0] != server_state->player1_alive) {
        DEBUG_PRINTF(false, "[RECONCILIATION] P1 alive status mismatch: local=%d, server=%d\r\n",
            mp_snake_data.players_alive[0], server_state->player1_alive);
        discrepancies_found = true;
    }

    // Similar checks for Player 2 and food position...

    if (discrepancies_found) {
        DEBUG_PRINTF(false, "[RECONCILIATION] Discrepancies found - server state will be applied\r\n");
    }

    // Apply server state after reconciliation
    mp_snake_apply_server_state(server_state);
    mp_snake_data.last_server_update_time = get_current_ms();
}
```

#### Game Event Handling Implementation

**Event Processing:**

```c
void mp_snake_handle_game_event(const char* event_data) {
    if (!event_data) return;

    if (strstr(event_data, "\"event\":\"direction_changed\"")) {
        // Parse player ID and direction
        const char* player_pos = strstr(event_data, "\"playerId\":");
        uint8_t player = atoi(player_pos + 11);

        const char* dir_pos = strstr(event_data, "\"direction\":");
        uint8_t direction = atoi(dir_pos + 12);

        // Apply direction change to appropriate player
        if (player == MP_PLAYER_1) {
            mp_snake_data.player1.direction = direction;
        } else if (player == MP_PLAYER_2) {
            mp_snake_data.player2.direction = direction;
        }
    }
    else if (strstr(event_data, "\"event\":\"food_eaten\"")) {
        // Handle food consumption and new food spawning
        const char* player_pos = strstr(event_data, "\"playerId\":");
        uint8_t player = atoi(player_pos + 11);

        mp_snake_handle_food_eaten((MultiplayerPlayerId)player);

        // Parse new food position with coordinate conversion
        const char* food_x_pos = strstr(event_data, "\"newFoodX\":");
        const char* food_y_pos = strstr(event_data, "\"newFoodY\":");
        if (food_x_pos && food_y_pos) {
            coord_t server_x = atoi(food_x_pos + 11);
            coord_t server_y = atoi(food_y_pos + 11);

            // Convert server coordinates to device coordinates
            mp_snake_data.server_food.x = mp_snake_server_to_device_coord(server_x);
            mp_snake_data.server_food.y = mp_snake_server_to_device_coord(server_y);
        }
    }
}
```

### Network Communication Implementation (`mp_snake_network.c`)

#### Message Sending Implementation

**Input Transmission:**

```c
void mp_snake_send_input_to_server(uint8_t direction) {
    char metadata[32];
    snprintf(metadata, sizeof(metadata), "player:%d,time:%lu",
        mp_snake_data.local_player_id, get_current_ms());

    char game_data[64];
    snprintf(game_data, sizeof(game_data), "direction:%d", direction);

    UART_Status status = serial_comm_send_game_data("player_action", game_data, metadata);
    if (status == UART_OK) {
        DEBUG_PRINTF(false, "Network: Sent input to server: direction=%d\r\n", direction);
    }
}
```

**Player Ready Signal:**

```c
void mp_snake_send_player_ready(void) {
    char metadata[32];
    snprintf(metadata, sizeof(metadata), "player:%d", mp_snake_data.local_player_id);

    char game_data[64];
    snprintf(game_data, sizeof(game_data), "target_score:%lu", mp_snake_data.target_score);

    UART_Status status = serial_comm_send_game_data("game_event", game_data, metadata);
}
```

#### Message Parsing Implementation

**Player Update Parsing:**

```c
bool mp_snake_parse_player_update(const char* game_data) {
    if (!game_data) return false;

    // Reset temporary state for reconciliation
    memset(&temp_server_state, 0, sizeof(TempServerState));
    temp_server_state.valid = false;

    // Parse player 1 data
    const char* p1_data = strstr(game_data, "p1:");
    if (p1_data) {
        const char* p1_end = strstr(p1_data, ";");
        if (p1_end) {
            char p1_section[64];
            size_t len = p1_end - p1_data;
            strncpy(p1_section, p1_data, len);
            p1_section[len] = '\0';

            temp_server_state.player1_length = mp_snake_parse_single_value(p1_section, "len");
            temp_server_state.player1_alive = (mp_snake_parse_single_value(p1_section, "alive") == 1);
        }
    }

    // Parse food data with coordinate conversion
    const char* food_data = strstr(game_data, "food:");
    if (food_data) {
        coord_t server_x, server_y;
        mp_snake_parse_coordinate_pair(food_data, &server_x, &server_y);

        // Convert server coordinates to device coordinates
        temp_server_state.food_position.x = mp_snake_server_to_device_coord(server_x);
        temp_server_state.food_position.y = mp_snake_server_to_device_coord(server_y);
    }

    temp_server_state.valid = true;

    // Perform reconciliation with comparison before applying changes
    mp_snake_reconcile_with_server(&temp_server_state);
    return true;
}
```

#### Network Callback Implementation

**Game Data Callback:**

```c
void mp_snake_on_game_data_received(const uart_game_data_t* game_data) {
    if (!game_data) return;

    // Route based on data type
    if (strcmp(game_data->data_type, "player_update") == 0) {
        mp_snake_parse_player_update(game_data->game_data);
    }
    else if (strcmp(game_data->data_type, "game_event") == 0) {
        mp_snake_parse_game_event(game_data->game_data);
    }
    else if (strcmp(game_data->data_type, "game_state") == 0) {
        mp_snake_parse_game_state(game_data->game_data);
    }
}
```

### Multiplayer Rendering Implementation (`mp_snake_render.c`)

#### Phase-Based Rendering Implementation

**Main Render Function:**

```c
void mp_snake_render_game(
    MultiplayerGamePhase game_phase,
    SnakeState* players,
    uint8_t player_count,
    Position* food,
    GameStats* game_stats,
    ProtocolState connection_status,
    uint8_t local_player_id,
    bool is_spectator
) {
    // Route to appropriate phase renderer
    switch (game_phase) {
        case MP_PHASE_WAITING:
            render_waiting_screen(connection_status, local_player_id);
            break;
        case MP_PHASE_PLAYING:
            render_gameplay(players, player_count, food, game_stats, local_player_id);
            break;
        case MP_PHASE_ENDED:
            render_gameplay(players, player_count, food, game_stats, local_player_id);
            break;
    }
}
```

**Waiting Screen Implementation:**

```c
static void render_waiting_screen(ProtocolState connection_status, uint8_t local_player_id) {
    if (first_render) {
        display_clear();
        first_render = false;
    }

    // Show connection status
    const char* status_text = "";
    switch (connection_status) {
        case PROTO_STATE_WIFI_CONNECTING:
            status_text = "Connecting to WiFi...";
            break;
        case PROTO_STATE_WEBSOCKET_CONNECTING:
            status_text = "Connecting to Server...";
            break;
        case PROTO_STATE_WEBSOCKET_CONNECTED:
            status_text = "Waiting for opponent...";
            break;
        case PROTO_STATE_ERROR:
            status_text = "Connection Error";
            break;
    }

    display_manager_show_centered_message((char*)status_text, DISPLAY_HEIGHT/2 - 10);

    char player_text[32];
    snprintf(player_text, sizeof(player_text), "You are Player %d", local_player_id);
    display_manager_show_centered_message(player_text, DISPLAY_HEIGHT/2 + 5);
}
```

**Gameplay Rendering Implementation:**

```c
static void render_gameplay(SnakeState* players, uint8_t player_count, Position* food,
                           GameStats* game_stats, uint8_t local_player_id) {
    render_game_area(players, player_count, food, game_stats, local_player_id);
    render_multiplayer_ui(game_stats, local_player_id);
}

static void render_game_area(SnakeState* players, uint8_t player_count, Position* food,
                           GameStats* game_stats, uint8_t local_player_id) {
    if (first_render) {
        display_draw_border_at(1, STATUS_START_Y, 3, 3);
        reset_render_tracking(players, player_count, food);
        first_render = false;
    }

    // Clear previous positions using multiplayer optimization
    clear_previous_positions(players, player_count, food);

    // Draw all players with shared sprite system
    for (uint8_t i = 0; i < player_count; i++) {
        MultiplayerPlayerId player_id = (i == 0) ? MP_PLAYER_1 : MP_PLAYER_2;
        bool is_alive = (player_id == MP_PLAYER_1) ?
                       (game_stats->p1_lives > 0) : (game_stats->p2_lives > 0);

        if (is_alive) {
            // Use shared snake helper function for consistent rendering
            snake_helper_draw_snake(&players[i]);
        }
    }

    // Draw shared food using helper function
    snake_helper_draw_food(food);

    // Periodically redraw border
    if (get_current_ms() % 1000 == 0) {
        display_draw_border_at(1, STATUS_START_Y, 3, 3);
    }
}
```

#### Multiplayer UI Implementation

**Status Display:**

```c
static void render_multiplayer_ui(GameStats* game_stats, uint8_t local_player_id) {
    // Clear status area
    display_fill_rectangle(2, 2, DISPLAY_WIDTH - 2, STATUS_START_Y - 1, DISPLAY_BLACK);

    // Draw scores for both players
    char score_text[64];
    snprintf(score_text, sizeof(score_text), "P1:%lu P2:%lu Target:%lu",
             game_stats->p1_score, game_stats->p2_score, game_stats->target_score);

    display_set_cursor(2, 2);
    display_write_string(score_text, Font_7x10, DISPLAY_WHITE);

    // Draw player identification
    char status_text[64];
    if (local_player_id == MP_PLAYER_1) {
        strcpy(status_text, "You: P1 (Green)");
    } else {
        strcpy(status_text, "You: P2 (Blue)");
    }

    display_set_cursor(2, 12);
    display_write_string(status_text, Font_7x10, DISPLAY_WHITE);
}
```

#### Rendering Optimization Implementation

**Multi-Entity Dirty Rectangle Clearing:**

```c
static void clear_previous_positions(SnakeState* players, uint8_t player_count, Position* food) {
    // Clear previous player 1 head if it moved
    if (player_count > 0 &&
        (previous_local_head_x != players[0].head_x || previous_local_head_y != players[0].head_y)) {

        // Check if previous position is not occupied by any snake
        bool is_occupied = false;
        for (uint8_t p = 0; p < player_count; p++) {
            for (uint8_t i = 0; i < players[p].length; i++) {
                if (previous_local_head_x == players[p].body[i].x &&
                    previous_local_head_y == players[p].body[i].y) {
                    is_occupied = true;
                    break;
                }
            }
            if (is_occupied) break;
        }

        if (!is_occupied) {
            display_clear_region(previous_local_head_x, previous_local_head_y,
                                SPRITE_SIZE, SPRITE_SIZE);
        }
    }

    // Similar clearing logic for player 2 and food...

    // Update tracking variables for next frame
    if (player_count > 0) {
        previous_local_head_x = players[0].head_x;
        previous_local_head_y = players[0].head_y;
    }
    if (player_count > 1) {
        previous_opponent_head_x = players[1].head_x;
        previous_opponent_head_y = players[1].head_y;
    }
    previous_food_x = food->x;
    previous_food_y = food->y;
}
```

### Sprite System Integration

#### Shared Sprite Usage

The multiplayer implementation leverages the same sprite system as the single-player game for consistency:

**Sprite Module Integration:**

```c
// Uses snake_sprite.h/.c for all visual elements
#include "Sprites/snake_sprite.h"

// Rendering both players with shared sprites
void snake_helper_draw_snake(const SnakeState* snake) {
    // Same implementation as single-player
    uint16_t rotation = 0;
    switch (snake->direction) {
    case DPAD_DIR_RIGHT: rotation = 0;   break;
    case DPAD_DIR_DOWN:  rotation = 90;  break;
    case DPAD_DIR_LEFT:  rotation = 180; break;
    case DPAD_DIR_UP:    rotation = 270; break;
    }

    sprite_draw_rotated(&snake_head_animated.frames[snake_head_animated.current_frame],
        snake->head_x, snake->head_y, rotation, DISPLAY_WHITE);

    for (uint8_t i = 0; i < snake->length; i++) {
        sprite_draw(&snake_body_sprite, snake->body[i].x, snake->body[i].y, DISPLAY_WHITE);
    }
}

void snake_helper_draw_food(const Position* food) {
    sprite_draw(&food_sprite, food->x, food->y, DISPLAY_WHITE);
}
```

**Animation Management:**

```c
// Animation updates handled in main module
static void mp_snake_update_dpad_internal(DPAD_STATUS dpad_status) {
    mp_snake_update_dpad(dpad_status);

    // Update sprite animations independently of game logic
    animated_sprite_update(&snake_head_animated);
}
```

### Coordinate Conversion Implementation - Server-Client Coordinate Mapping

**Conversion Function:**

```c
// From snake_game_helpers.c
coord_t mp_snake_server_to_device_coord(coord_t server_coord) {
    // Server uses 8-pixel units, device uses actual pixel coordinates
    return server_coord * MP_DEVICE_TILE_SIZE;
}
```

**Usage in Network Parsing:**

```c
// Convert server coordinates to device coordinates in network module
if (food_x_pos && food_y_pos) {
    coord_t server_x = atoi(food_x_pos + 11);
    coord_t server_y = atoi(food_y_pos + 11);

    // Convert server coordinates to device coordinates
    mp_snake_data.server_food.x = mp_snake_server_to_device_coord(server_x);
    mp_snake_data.server_food.y = mp_snake_server_to_device_coord(server_y);

    DEBUG_PRINTF(false, "New food: server(%d,%d) -> device(%d,%d)\r\n",
        server_x, server_y, mp_snake_data.server_food.x, mp_snake_data.server_food.y);
}
```

### Game Over Implementation

#### Result Determination and Display

**Game Over Message Function:**

```c
static void mp_snake_show_game_over_message_internal(void) {
    GameStats game_stats = mp_snake_get_game_stats();
    char result_message[64];
    uint32_t final_score = 0;

    // Determine winner and construct message
    if (game_stats.p1_score > game_stats.p2_score) {
        if (mp_snake_data.local_player_id == MP_PLAYER_1) {
            strcpy(result_message, "YOU WIN!");
            final_score = game_stats.p1_score;
        } else {
            strcpy(result_message, "PLAYER 1 WINS");
            final_score = game_stats.p1_score;
        }
    }
    else if (game_stats.p2_score > game_stats.p1_score) {
        if (mp_snake_data.local_player_id == MP_PLAYER_2) {
            strcpy(result_message, "YOU WIN!");
            final_score = game_stats.p2_score;
        } else {
            strcpy(result_message, "PLAYER 2 WINS");
            final_score = game_stats.p2_score;
        }
    }
    else {
        strcpy(result_message, "DRAW!");
        final_score = game_stats.p1_score; // Both scores are equal
    }

    // Use display manager's function
    display_manager_show_game_over_message(result_message, final_score);
}
```

#### Connection Status Management

**Status Callback Implementation:**

```c
static void on_status_received_in_game(const uart_status_t* status) {
    switch (status->system_status) {
    case SYSTEM_STATUS_OPPONENT_DISCONNECTED:
        mp_snake_data.opponent_connected = false;
        DEBUG_PRINTF(false, "Opponent disconnected\r\n");
        break;

    case SYSTEM_STATUS_WEBSOCKET_CONNECTED:
        mp_snake_data.connected_to_server = true;
        break;

    case SYSTEM_STATUS_SESSION_TIMEOUT:
    case SYSTEM_STATUS_WEBSOCKET_DISCONNECTED:
    case SYSTEM_STATUS_WIFI_DISCONNECTED:
    case SYSTEM_STATUS_ERROR:
        mp_snake_game_engine.base_state.game_over = true;
        mp_snake_data.connected_to_server = false;
        mp_snake_data.opponent_connected = false;
        break;
    }
}
```

#### Command Processing Implementation

**Game Command Handling:**

```c
static void on_command_received(const uart_command_t* command) {
    if (strcmp(command->command, "game_start") == 0) {
        mp_snake_handle_game_start();
        DEBUG_PRINTF(false, "Game started!\r\n");
    }
    else if (strcmp(command->command, "game_end") == 0) {
        mp_snake_handle_game_end(MP_RESULT_ONGOING);
        mp_snake_game_engine.base_state.game_over = true;
    }
    else if (strcmp(command->command, "restart") == 0) {
        // Reset game state
        mp_snake_core_init(mp_snake_data.local_player_id, mp_snake_data.target_score);
        mp_snake_game_engine.base_state.game_over = false;
    }
}
```

### Performance Optimization Implementation

#### Memory Management

**Static Allocation Pattern:**

```c
// All major data structures are statically allocated
MultiplayerSnakeGameData mp_snake_data = { 0 };
static TempServerState temp_server_state = {0};

// Rendering optimization variables
static coord_t previous_local_head_x = 0, previous_local_head_y = 0;
static coord_t previous_opponent_head_x = 0, previous_opponent_head_y = 0;
static bool first_render = true;
```

#### Rendering Performance

**Border Redraw Timing:**

```c
// Periodically redraw border to ensure it's intact
if (get_current_ms() % 1000 == 0) {
    display_draw_border_at(1, STATUS_START_Y, 3, 3);
}
```

### Integration Patterns

#### Helper Function Reuse

The multiplayer implementation demonstrates excellent code reuse by leveraging the same helper functions used in single-player:

```c
// Movement using shared helpers
snake_helper_move_snake(&mp_snake_data.player1);
snake_helper_move_snake(&mp_snake_data.player2);

// Collision detection using shared helpers
snake_helper_wrap_coordinates(&mp_snake_data.player1.head_x, &mp_snake_data.player1.head_y);

// Rendering using shared helpers
snake_helper_draw_snake(&players[i]);
snake_helper_draw_food(food);

// Initialization using shared helpers
snake_helper_init_snake(&mp_snake_data.player1, start_x - 32, start_y, DPAD_DIR_RIGHT);
```

#### Serial Communication Integration

**Callback Registration Pattern:**

```c
// Register all necessary callbacks during initialization
serial_comm_register_game_data_callback(mp_snake_on_game_data_received);
serial_comm_register_connection_message_callback(mp_snake_on_connection_received);
serial_comm_register_status_callback(on_status_received_in_game);
serial_comm_register_command_callback(on_command_received);
```
