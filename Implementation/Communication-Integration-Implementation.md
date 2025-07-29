### Communication Integration and Application Interface - Implementation

This document details the implementation of integration interfaces between the communication layer and other system components, based on the actual codebase architecture and integration patterns.

#### Game Engine Integration Implementation

**Network Error Checking Implementation:**

```c
// STM32 - Game Engine Network Interface (from game_engine_network.c)
bool game_engine_network_has_error(void) {
    return serial_comm_has_network_error();
}

const char* game_engine_network_get_error_message(void) {
    return serial_comm_get_error_message();
}

void game_engine_network_check_errors(GameEngine* engine) {
    static uint32_t last_network_error_check = 0;
    uint32_t current_time = get_current_ms();
    
    // Throttle checks to every 1000ms for performance
    if (current_time - last_network_error_check < NETWORK_ERROR_CHECK_INTERVAL_MS) {
        return;
    }
    last_network_error_check = current_time;
    
    // Check for network errors via communication layer
    if (serial_comm_has_network_error()) {
        if (!network_error_displayed) {
            network_error_displayed = true;
            network_error_start_time = current_time;
        } else {
            // Check if error timeout has been reached
            uint32_t error_duration = current_time - network_error_start_time;
            if (error_duration >= NETWORK_ERROR_EXIT_DELAY_MS) {
                engine->return_to_main_menu = true;
            }
        }
    } else {
        // Clear error state when connection is restored
        if (network_error_displayed) {
            clear_network_error_display();
        }
    }
}

void game_engine_network_render_error(void) {
    if (game_engine_network_has_error()) {
        const char* error_msg = game_engine_network_get_error_message();
        if (error_msg) {
            // Display error message on game screen
            display_manager_show_centered_message((char*)error_msg, DISPLAY_HEIGHT / 2);
        }
    }
}
```

**Game Data Transmission Integration:**

```c
// STM32 - Game engine data transmission wrapper
bool game_engine_network_send_player_move(const char* move_data) {
    if (!serial_comm_is_websocket_connected()) {
        return false;
    }
    
    UART_Status result = serial_comm_send_game_data("player_move", move_data, "player_1");
    return (result == UART_OK);
}

bool game_engine_network_send_game_state(const char* state_data) {
    if (!serial_comm_is_websocket_connected()) {
        return false;
    }
    
    UART_Status result = serial_comm_send_game_data("game_state", state_data, "sync");
    return (result == UART_OK);
}
```

#### Menu System Integration Implementation

**WiFi Status Integration:**

```c
// STM32 - Menu system WiFi interface (from menu_system.c)
bool menu_system_is_wifi_available(void) {
    return serial_comm_is_wifi_connected();
}

bool menu_system_can_access_multiplayer(void) {
    // Require both WiFi and WebSocket connections for multiplayer
    return serial_comm_is_wifi_connected() && serial_comm_is_websocket_connected();
}

bool menu_system_navigate_to_multiplayer(MenuState* menu_state) {
    if (!menu_state) return false;
    
    // Check network connectivity before allowing multiplayer access
    if (!serial_comm_is_wifi_connected()) {
        return false;  // Game controller will handle error display
    }
    
    // Setup multiplayer menu items
    MenuItem* items;
    uint8_t count;
    menu_system_get_multiplayer_menu(&items, &count);
    menu_system_init(menu_state, items, count);
    
    return true;
}
```

**Menu Status Display Integration:**

```c
// STM32 - Menu status display (integrated into menu rendering)
void menu_system_render_network_status(void) {
    // Display WiFi status indicator
    if (serial_comm_is_wifi_connected()) {
        display_manager_draw_wifi_icon(DISPLAY_WIDTH - 20, 5, true);
    } else {
        display_manager_draw_wifi_icon(DISPLAY_WIDTH - 20, 5, false);
    }
    
    // Display multiplayer availability
    if (serial_comm_is_websocket_connected()) {
        display_manager_draw_multiplayer_icon(DISPLAY_WIDTH - 40, 5, true);
    } else {
        display_manager_draw_multiplayer_icon(DISPLAY_WIDTH - 40, 5, false);
    }
}
```

#### Serial Communication Core