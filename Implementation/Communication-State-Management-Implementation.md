### Communication State Management - Implementation

This document details the implementation of distributed state management across the STM32-ESP32 communication system, including state machine logic, synchronization mechanisms, and error recovery algorithms.

#### STM32 Protocol State Machine Implementation

**State Management Data Structures:**

```c
// STM32 - Protocol state definitions
typedef enum {
    PROTO_STATE_INIT,
    PROTO_STATE_ESP32_READY,
    PROTO_STATE_WIFI_CONNECTING,
    PROTO_STATE_WIFI_CONNECTED,
    PROTO_STATE_WEBSOCKET_CONNECTING,
    PROTO_STATE_WEBSOCKET_CONNECTED,
    PROTO_STATE_GAME_READY,
    PROTO_STATE_GAME_ACTIVE,
    PROTO_STATE_ERROR
} ProtocolState;

// Static state variables
static ProtocolState current_state = PROTO_STATE_INIT;
static ProtocolState previous_state = PROTO_STATE_INIT;
static uint32_t state_entry_time = 0;
static uint32_t last_activity_time = 0;
static uint32_t last_heartbeat_time = 0;

// Connection status flags
static bool is_esp32_ready = false;
static bool is_wifi_connected = false;
static bool is_websocket_connected = false;
static volatile bool ui_needs_status_update = false;
```

**State Transition Implementation:**

```c
// STM32 - Main state transition handler
static void handle_esp32_status(const uart_status_t* status) {
    DEBUG_PRINTF(false, "PROTO: ESP32 Status: %d, Error: %d, Msg: %.32s\r\n",
        status->system_status, status->error_code, status->status_message);

    ProtocolState old_state = current_state;

    switch (status->system_status) {
        case SYSTEM_STATUS_ESP32_STARTED:
            if (current_state == PROTO_STATE_INIT) {
                transition_to_state(PROTO_STATE_ESP32_READY);
                is_esp32_ready = true;
                clear_connection_error();
                DEBUG_PRINTF(false, "PROTO: ESP32 started and ready\r\n");
            }
            break;

        case SYSTEM_STATUS_ESP32_READY:
            transition_to_state(PROTO_STATE_ESP32_READY);
            is_esp32_ready = true;
            clear_connection_error();
            DEBUG_PRINTF(false, "PROTO: ESP32 initialization complete\r\n");
            protocol_send_ack();
            break;

        case SYSTEM_STATUS_WIFI_CONNECTING:
            if (current_state == PROTO_STATE_ESP32_READY) {
                transition_to_state(PROTO_STATE_WIFI_CONNECTING);
                clear_connection_error();
                DEBUG_PRINTF(false, "PROTO: ESP32 WiFi connecting\r\n");
            }
            break;

        case SYSTEM_STATUS_WIFI_CONNECTED:
            transition_to_state(PROTO_STATE_WIFI_CONNECTED);
            is_wifi_connected = true;
            clear_connection_error();
            DEBUG_PRINTF(false, "PROTO: ESP32 WiFi connected successfully\r\n");
            ui_needs_status_update = true;
            break;

        case SYSTEM_STATUS_WIFI_DISCONNECTED:
            DEBUG_PRINTF(false, "PROTO: WiFi disconnected: reason=%d, message=%s\r\n",
                status->error_code, status->status_message);
            handle_connection_error("WiFi disconnected", "Lost WiFi Connection");
            break;

        case SYSTEM_STATUS_WEBSOCKET_CONNECTING:
            if (current_state == PROTO_STATE_WIFI_CONNECTED) {
                transition_to_state(PROTO_STATE_WEBSOCKET_CONNECTING);
                DEBUG_PRINTF(false, "PROTO: ESP32 WebSocket connecting\r\n");
            }
            break;

        case SYSTEM_STATUS_WEBSOCKET_CONNECTED:
            transition_to_state(PROTO_STATE_WEBSOCKET_CONNECTED);
            is_websocket_connected = true;
            clear_connection_error();
            DEBUG_PRINTF(false, "PROTO: ESP32 WebSocket connected successfully\r\n");
            break;

        case SYSTEM_STATUS_WEBSOCKET_DISCONNECTED:
            DEBUG_PRINTF(false, "PROTO: WebSocket disconnected: error=%d, message=%s\r\n",
                status->error_code, status->status_message);
            handle_connection_error("WebSocket disconnected", "Lost WiFi Connection");
            break;

        case SYSTEM_STATUS_GAME_READY:
            transition_to_state(PROTO_STATE_GAME_READY);
            clear_connection_error();
            DEBUG_PRINTF(false, "PROTO: ESP32 game session ready\r\n");
            protocol_send_status(SYSTEM_STATUS_STM32_GAME_READY, 0, "STM32_GAME_READY");
            break;

        case SYSTEM_STATUS_GAME_ACTIVE:
            if (current_state == PROTO_STATE_GAME_READY) {
                transition_to_state(PROTO_STATE_GAME_ACTIVE);
                DEBUG_PRINTF(false, "PROTO: Game session active\r\n");
            }
            break;

        case SYSTEM_STATUS_GAME_ENDED:
            if (current_state == PROTO_STATE_GAME_ACTIVE) {
                transition_to_state(PROTO_STATE_WEBSOCKET_CONNECTED);
                DEBUG_PRINTF(false, "PROTO: Game session ended\r\n");
            }
            break;

        case SYSTEM_STATUS_ERROR:
            DEBUG_PRINTF(false, "PROTO: ESP32 general error: code=%d, message=%s\r\n",
                status->error_code, status->status_message);
            handle_connection_error("ESP32 system error", "Connection Error");
            break;
    }

    // Log state transition if changed
    if (old_state != current_state) {
        DEBUG_PRINTF(false, "PROTO: State transition: %d -> %d\r\n", old_state, current_state);
    }

    // Always notify callback system
    callbacks_handle_status(status);
}

// State transition helper function
static void transition_to_state(ProtocolState new_state) {
    if (current_state != new_state) {
        previous_state = current_state;
        current_state = new_state;
        state_entry_time = get_current_ms();
        
        // Log transition for debugging
        log_state_transition(previous_state, current_state, 0, "ESP32 status");
    }
}
```

#### ESP32 State Management Implementation

**WiFi State Machine Implementation:**

```c
// ESP32 - WiFi state variables
static int s_retry_num = 0;
static EventGroupHandle_t s_wifi_event_group;

#define WIFI_CONNECTED_BIT BIT0
#define WIFI_FAIL_BIT      BIT1

// WiFi event handler with state management
static void wifi_event_handler(void* arg, esp_event_base_t event_base,
                               int32_t event_id, void* event_data) {
    
    if (event_base == WIFI_EVENT && event_id == WIFI_EVENT_STA_START) {
        ESP_LOGI(TAG, "WiFi station started, attempting connection");
        
        // Notify STM32 of connection attempt
        uart_send_status(SYSTEM_STATUS_WIFI_CONNECTING, 0, "WiFi Connecting");
        esp_wifi_connect();
    }
    else if (event_base == WIFI_EVENT && event_id == WIFI_EVENT_STA_DISCONNECTED) {
        wifi_event_sta_disconnected_t* event = (wifi_event_sta_disconnected_t*)event_data;
        ESP_LOGI(TAG, "WiFi disconnected, reason: %d", event->reason);

        if (s_retry_num < EXAMPLE_ESP_MAXIMUM_RETRY) {
            esp_wifi_connect();
            s_retry_num++;
            ESP_LOGI(TAG, "Retry %d/%d to connect to the AP", s_retry_num, EXAMPLE_ESP_MAXIMUM_RETRY);

            // Notify STM32 of retry attempt with progress
            char retry_msg[32];
            snprintf(retry_msg, sizeof(retry_msg), "WiFi Retry %d/%d", 
                    s_retry_num, EXAMPLE_ESP_MAXIMUM_RETRY);
            uart_send_status(SYSTEM_STATUS_WIFI_CONNECTING, 0, retry_msg);
        } else {
            xEventGroupSetBits(s_wifi_event_group, WIFI_FAIL_BIT);
            ESP_LOGE(TAG, "Failed to connect to WiFi after maximum retries");

            // Notify STM32 of final failure
            uart_send_status(SYSTEM_STATUS_WIFI_DISCONNECTED, 1, "WiFi Failed");
        }
    }
    else if (event_base == IP_EVENT && event_id == IP_EVENT_STA_GOT_IP) {
        ip_event_got_ip_t* event = (ip_event_got_ip_t*)event_data;
        ESP_LOGI(TAG, "Got IP address: " IPSTR, IP2STR(&event->ip_info.ip));
        
        s_retry_num = 0;  // Reset retry counter on success
        xEventGroupSetBits(s_wifi_event_group, WIFI_CONNECTED_BIT);

        // Notify STM32 of successful connection with IP details
        char ip_msg[64];
        snprintf(ip_msg, sizeof(ip_msg), "WiFi Connected: " IPSTR, 
                IP2STR(&event->ip_info.ip));
        uart_send_status(SYSTEM_STATUS_WIFI_CONNECTED, 0, ip_msg);
    }
}

// WiFi status query functions
bool wifi_is_connected(void) {
    if (s_wifi_event_group == NULL) {
        return false;
    }
    EventBits_t bits = xEventGroupGetBits(s_wifi_event_group);
    return (bits & WIFI_CONNECTED_BIT) != 0;
}

void wifi_get_ip_string(char* buffer, size_t buffer_size) {
    if (!buffer || buffer_size == 0) {
        return;
    }

    if (!wifi_is_connected()) {
        snprintf(buffer, buffer_size, "Not Connected");
        return;
    }

    esp_netif_ip_info_t ip_info;
    esp_netif_t* netif = esp_netif_get_handle_from_ifkey("WIFI_STA_DEF");

    if (netif && esp_netif_get_ip_info(netif, &ip_info) == ESP_OK) {
        snprintf(buffer, buffer_size, IPSTR, IP2STR(&ip_info.ip));
    } else {
        snprintf(buffer, buffer_size, "IP Unknown");
    }
}
```

**WebSocket State Management Implementation:**

```c
// ESP32 - WebSocket state variables
static esp_websocket_client_handle_t ws_client = NULL;
static char client_id[37] = {0};  // 36 chars for UUID + null terminator
static bool websocket_connected = false;

// WebSocket event handler with state transitions
static void websocket_event_handler(void* handler_args, esp_event_base_t base, 
                                   int32_t event_id, void* event_data) {
    esp_websocket_event_data_t* data = (esp_websocket_event_data_t*)event_data;
    
    switch (event_id) {
        case WEBSOCKET_EVENT_CONNECTED:
            ESP_LOGI(TAG, "WEBSOCKET_EVENT_CONNECTED");
            websocket_connected = true;
            
            // Clear any old client ID
            memset(client_id, 0, sizeof(client_id));
            
            // Send connection status to STM32
            uart_send_status(SYSTEM_STATUS_WEBSOCKET_CONNECTED, 0, "WebSocket Connected");
            break;

        case WEBSOCKET_EVENT_DISCONNECTED:
            ESP_LOGI(TAG, "WEBSOCKET_EVENT_DISCONNECTED");
            websocket_connected = false;
            
            // Clear client ID on disconnection
            memset(client_id, 0, sizeof(client_id));
            
            // Send disconnection status to STM32
            uart_send_status(SYSTEM_STATUS_WEBSOCKET_DISCONNECTED, 1, "WebSocket Disconnected");
            break;

        case WEBSOCKET_EVENT_DATA:
            ESP_LOGI(TAG, "WEBSOCKET_EVENT_DATA");
            ESP_LOGI(TAG, "Received opcode=%d, data_len=%d", data->op_code, data->data_len);

            // Process binary MessagePack data
            if (data->op_code == 0x02 && data->data_ptr && data->data_len > 0) {
                process_msgpack_data((uint8_t*)data->data_ptr, data->data_len);
            }
            break;

        case WEBSOCKET_EVENT_ERROR:
            ESP_LOGE(TAG, "WEBSOCKET_EVENT_ERROR");
            websocket_connected = false;
            
            // Send error status to STM32
            uart_send_status(SYSTEM_STATUS_ERROR, 1, "WebSocket Error");
            uart_send_status(SYSTEM_STATUS_WEBSOCKET_DISCONNECTED, 1, "WebSocket Error");
            break;
    }
}

// WebSocket connection status functions
bool websocket_is_connected(void) {
    return ws_client && esp_websocket_client_is_connected(ws_client) && 
           websocket_connected && strlen(client_id) > 0;
}

const char* websocket_get_client_id(void) {
    return client_id;
}
```

#### Error State Management Implementation

**STM32 Error Handling:**

```c
// STM32 - Error state variables
static bool network_error_displayed = false;
static uint32_t network_error_start_time = 0;
static uint32_t last_error_display_time = 0;
static const uint32_t ERROR_DISPLAY_COOLDOWN_MS = 5000;

// Error handling implementation
static void handle_connection_error(const char* debug_message, const char* user_message) {
    DEBUG_PRINTF(false, "PROTO: Connection Error: %s\r\n", debug_message);

    uint32_t current_time = get_current_ms();
    
    // Prevent error spam with cooldown mechanism
    if (!network_error_displayed ||
        (current_time - last_error_display_time) > ERROR_DISPLAY_COOLDOWN_MS) {

        show_user_error_message(user_message);
        network_error_displayed = true;
        last_error_display_time = current_time;
        DEBUG_PRINTF(false, "PROTO: Connection lost - will exit game\r\n");
    }

    // Update connection state flags
    is_wifi_connected = false;
    is_websocket_connected = false;
    
    // Transition to error state
    transition_to_state(PROTO_STATE_ERROR);
    ui_needs_status_update = true;
}

static void clear_connection_error(void) {
    if (network_error_displayed) {
        display_manager_clear_screen();
        display_manager_update();
        network_error_displayed = false;
        DEBUG_PRINTF(false, "PROTO: Connection error cleared\r\n");
    }
}

static void show_user_error_message(const char* message) {
    display_manager_show_centered_message((char*)message, DISPLAY_HEIGHT / 2);
    DEBUG_PRINTF(false, "PROTO: User Error Message: %s\r\n", message);
}
```

#### State Synchronization Implementation

**State Update Throttling:**

```c
// STM32 - State update optimization
#define STATE_UPDATE_THROTTLE_MS        100   // Minimum time between updates
#define STATE_SYNC_INTERVAL_MS         1000   // Periodic state synchronization
#define ERROR_STATE_TIMEOUT_MS         3000   // Maximum time in error state

static uint32_t last_state_update = 0;
static ProtocolState pending_state = PROTO_STATE_INIT;

bool should_update_state(ProtocolState new_state) {
    uint32_t current_time = get_current_ms();
    
    // Allow updates if sufficient time has passed
    if (current_time - last_state_update >= STATE_UPDATE_THROTTLE_MS) {
        last_state_update = current_time;
        return true;
    }
    
    // Critical state changes bypass throttling
    if (new_state == PROTO_STATE_ERROR || current_state == PROTO_STATE_ERROR) {
        last_state_update = current_time;
        return true;
    }
    
    // Queue non-critical updates
    pending_state = new_state;
    return false;
}

void process_pending_state_updates(void) {
    if (pending_state != PROTO_STATE_INIT && 
        should_update_state(pending_state)) {
        transition_to_state(pending_state);
        pending_state = PROTO_STATE_INIT;
    }
}
```

**Cross-System State Validation:**

```c
// STM32 - State consistency checking
typedef struct {
    ProtocolState protocol_state;
    bool wifi_connected;
    bool websocket_connected;
    bool esp32_ready;
    uint32_t timestamp;
} StateSnapshot;

static StateSnapshot last_validated_state = {0};

bool validate_state_consistency(void) {
    StateSnapshot current_snapshot = {
        .protocol_state = current_state,
        .wifi_connected = is_wifi_connected,
        .websocket_connected = is_websocket_connected,
        .esp32_ready = is_esp32_ready,
        .timestamp = get_current_ms()
    };
    
    // Check for logical inconsistencies
    bool consistent = true;
    
    // WebSocket can't be connected without WiFi
    if (current_snapshot.websocket_connected && !current_snapshot.wifi_connected) {
        DEBUG_PRINTF(false, "STATE: Inconsistency - WebSocket connected but WiFi not connected\r\n");
        consistent = false;
    }
    
    // Protocol state should match connection flags
    if (current_snapshot.protocol_state == PROTO_STATE_WIFI_CONNECTED && 
        !current_snapshot.wifi_connected) {
        DEBUG_PRINTF(false, "STATE: Inconsistency - Protocol state says WiFi connected but flag is false\r\n");
        consistent = false;
    }
    
    if (current_snapshot.protocol_state == PROTO_STATE_WEBSOCKET_CONNECTED &&
        !current_snapshot.websocket_connected) {
        DEBUG_PRINTF(false, "STATE: Inconsistency - Protocol state says WebSocket connected but flag is false\r\n");
        consistent = false;
    }
    
    // Update last validated state if consistent
    if (consistent) {
        last_validated_state = current_snapshot;
    }
    
    return consistent;
}
```

#### State Persistence and Recovery

**State Context Management:**

```c
// STM32 - State context for recovery
typedef struct {
    ProtocolState current_state;
    ProtocolState previous_state;
    uint32_t state_entry_time;
    uint32_t last_activity_time;
    uint8_t retry_count;
    bool recovery_in_progress;
    char last_error_message[64];
} StateContext;

static StateContext state_context = {0};

void save_state_context(void) {
    state_context.current_state = current_state;
    state_context.previous_state = previous_state;
    state_context.state_entry_time = state_entry_time;
    state_context.last_activity_time = last_activity_time;
    // Don't modify retry_count or recovery_in_progress here
}

bool restore_state_context(void) {
    // Only restore if we have a valid previous state
    if (state_context.previous_state != PROTO_STATE_INIT &&
        state_context.previous_state != PROTO_STATE_ERROR) {
        
        DEBUG_PRINTF(false, "STATE: Attempting to restore state %d\r\n", 
                    state_context.previous_state);
        
        transition_to_state(state_context.previous_state);
        return true;
    }
    
    return false;
}
```

**State Recovery Algorithm:**

```c
// STM32 - State recovery implementation
void attempt_state_recovery(void) {
    uint32_t current_time = get_current_ms();
    
    if (current_state == PROTO_STATE_ERROR) {
        // Check if we should attempt recovery
        uint32_t error_duration = current_time - state_entry_time;
        
        if (error_duration >= ERROR_STATE_TIMEOUT_MS) {
            DEBUG_PRINTF(false, "STATE: Error timeout reached, attempting recovery\r\n");
            
            state_context.retry_count++;
            
            if (state_context.retry_count < MAX_RECOVERY_ATTEMPTS) {
                // Attempt to restore previous state
                if (restore_state_context()) {
                    state_context.recovery_in_progress = true;
                    DEBUG_PRINTF(false, "STATE: Recovery attempt %d\r\n", 
                                state_context.retry_count);
                } else {
                    // Fallback to initialization
                    transition_to_state(PROTO_STATE_INIT);
                    DEBUG_PRINTF(false, "STATE: Recovery fallback to init\r\n");
                }
            } else {
                // Give up recovery, reset everything
                DEBUG_PRINTF(false, "STATE: Recovery failed, performing full reset\r\n");
                protocol_reset();
            }
        }
    } else if (state_context.recovery_in_progress) {
        // Check if recovery was successful
        if (validate_state_consistency()) {
            state_context.recovery_in_progress = false;
            state_context.retry_count = 0;
            DEBUG_PRINTF(false, "STATE: Recovery successful\r\n");
        }
    }
}

#define MAX_RECOVERY_ATTEMPTS 3
```

#### State Machine Debugging Implementation

**State Transition Logging:**

```c
// STM32 - State transition debugging
typedef struct {
    ProtocolState from_state;
    ProtocolState to_state;
    uint32_t timestamp;
    uint32_t trigger_event;
    char debug_info[32];
} StateTransitionLog;

#define STATE_LOG_SIZE 16
static StateTransitionLog state_history[STATE_LOG_SIZE];
static uint8_t state_log_index = 0;

void log_state_transition(ProtocolState from, ProtocolState to, 
                         uint32_t event, const char* info) {
    StateTransitionLog* entry = &state_history[state_log_index];
    
    entry->from_state = from;
    entry->to_state = to;
    entry->timestamp = get_current_ms();
    entry->trigger_event = event;
    
    if (info) {
        strncpy(entry->debug_info, info, sizeof(entry->debug_info) - 1);
        entry->debug_info[sizeof(entry->debug_info) - 1] = '\0';
    } else {
        entry->debug_info[0] = '\0';
    }
    
    state_log_index = (state_log_index + 1) % STATE_LOG_SIZE;
    
    DEBUG_PRINTF(false, "STATE: Transition %d->%d at %lu (%s)\r\n", 
                from, to, entry->timestamp, info ? info : "");
}

void dump_state_history(void) {
    DEBUG_PRINTF(false, "=== State Transition History ===\r\n");
    
    for (int i = 0; i < STATE_LOG_SIZE; i++) {
        int idx = (state_log_index + i) % STATE_LOG_SIZE;
        StateTransitionLog* entry = &state_history[idx];
        
        if (entry->timestamp > 0) {
            DEBUG_PRINTF(false, "%d: %d->%d at %lu (event:%lu) %s\r\n",
                        i, entry->from_state, entry->to_state,
                        entry->timestamp, entry->trigger_event, entry->debug_info);
        }
    }
    
    DEBUG_PRINTF(false, "=== End State History ===\r\n");
}
```

#### Public State Interface Implementation

**State Query Functions:**

```c
// STM32 - Public state interface
ProtocolState protocol_get_state(void) {
    return current_state;
}

bool protocol_is_esp32_ready(void) {
    return is_esp32_ready;
}

bool protocol_is_wifi_connected(void) {
    return is_wifi_connected;
}

bool protocol_is_websocket_connected(void) {
    return is_websocket_connected;
}

bool protocol_needs_ui_update(void) {
    return ui_needs_status_update;
}

void protocol_clear_ui_update_flag(void) {
    ui_needs_status_update = false;
}

// Enhanced error handling functions
bool protocol_has_network_error(void) {
    return network_error_displayed || (current_state == PROTO_STATE_ERROR);
}

void protocol_clear_network_error(void) {
    clear_connection_error();
}

const char* protocol_get_error_message(void) {
    if (network_error_displayed) {
        return "Lost WiFi Connection";
    }
    return NULL;
}
```

This comprehensive state management implementation ensures reliable coordination between the distributed components while providing robust error recovery and debugging capabilities essential for maintaining system stability across varying network conditions.