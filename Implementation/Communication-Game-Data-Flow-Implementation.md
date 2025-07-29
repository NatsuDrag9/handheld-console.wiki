### Communication Game Data Flow and Multiplayer - Implementation

This document details the implementation of real-time game data exchange, multiplayer session management, and performance optimizations based on the actual codebase architecture.

#### Real-Time Game Data Transmission Implementation

**STM32 Game Data Interface:**

```c
// STM32 - Game data transmission API (from serial_comm.c)
UART_Status serial_comm_send_game_data(const char* data_type, const char* game_data, const char* metadata) {
    if (!data_type || !game_data) {
        DEBUG_PRINTF(false, "COMM: Invalid game data parameters\r\n");
        return UART_ERROR;
    }

    if (!is_websocket_connected) {
        DEBUG_PRINTF(false, "COMM: Cannot send game data - WebSocket not connected\r\n");
        return UART_NOT_CONNECTED;
    }

    DEBUG_PRINTF(false, "COMM: Sending game data: type='%s', data='%s', metadata='%s'\r\n",
        data_type, game_data, metadata ? metadata : "");

    return protocol_send_game_data(data_type, game_data, metadata);
}
```

**ESP32 Game Data Processing from STM32:**

```c
// ESP32 - Game data processing from UART (from uart_comm.c)
static void handle_game_data_message(const uart_message_t* msg) {
    if (msg->length < sizeof(uart_game_data_t)) {
        ESP_LOGE(TAG, "Game data message too short: %d bytes", msg->length);
        return;
    }

    const uart_game_data_t* game_data = (const uart_game_data_t*)msg->data;
    
    ESP_LOGI(TAG, "Game data from STM32: type='%.15s', data='%.63s', metadata='%.31s'",
             game_data->data_type, game_data->game_data, game_data->metadata);

    // Forward to WebSocket server
    ws_to_server_send_game_data(game_data->data_type, game_data->game_data, game_data->metadata);
}
```

#### WebSocket MessagePack Game Data Transmission

**ESP32 to Server Game Data Conversion:**

```c
// ESP32 - Convert STM32 game data to WebSocket MessagePack (from websocket_client_to_server.c)
void ws_to_server_send_game_data(const char* data_type, const char* game_data, const char* metadata) {
    if (!websocket_is_connected()) {
        ESP_LOGW(TAG, "WebSocket not connected, dropping game data");
        return;
    }
    
    // Prepare MessagePack buffer
    uint8_t buffer[512];
    uint8_t* buffer_ptr = buffer;
    
    cmp_ctx_t cmp;
    cmp_init(&cmp, &buffer_ptr, NULL, NULL, websocket_buffer_writer);
    
    // Create MessagePack map with 4 fields
    if (!cmp_write_map(&cmp, 4)) {
        ESP_LOGE(TAG, "Failed to write MessagePack map header");
        return;
    }
    
    // Write type field
    cmp_write_str(&cmp, "type", 4);
    cmp_write_str(&cmp, WS_MSG_TYPE_GAME_DATA_MESSAGE, strlen(WS_MSG_TYPE_GAME_DATA_MESSAGE));
    
    // Write data_type field
    cmp_write_str(&cmp, "data_type", 9);
    cmp_write_str(&cmp, data_type, strlen(data_type));
    
    // Write data field
    cmp_write_str(&cmp, "data", 4);
    cmp_write_str(&cmp, game_data, strlen(game_data));
    
    // Write metadata field
    cmp_write_str(&cmp, "metadata", 8);
    cmp_write_str(&cmp, metadata ? metadata : "", metadata ? strlen(metadata) : 0);
    
    // Send binary MessagePack data
    size_t data_len = buffer_ptr - buffer;
    esp_err_t result = esp_websocket_client_send_bin(ws_client, (char*)buffer, data_len, portMAX_DELAY);
    
    if (result == ESP_OK) {
        ESP_LOGI(TAG, "Game data sent successfully (%zu bytes)", data_len);
    } else {
        ESP_LOGE(TAG, "Failed to send game data: %s", esp_err_to_name(result));
    }
}
```

#### Server to STM32 Game Data Processing

**MessagePack Parsing Implementation:**

```c
// ESP32 - MessagePack parsing for game data (from websocket_client.c)
static void process_msgpack_data(const uint8_t* data, size_t len) {
    ESP_LOGI(TAG, "Processing MessagePack data (%zu bytes)", len);

    if (len == 0) {
        ESP_LOGE(TAG, "Empty MessagePack data");
        return;
    }

    // Clear the parse data structure
    memset(&g_parse_data, 0, sizeof(g_parse_data));

    // Initialize CMP context with data buffer
    const uint8_t* buffer_ptr = data;
    cmp_ctx_t cmp;
    cmp_init(&cmp, (void*)&buffer_ptr, websocket_buffer_reader,
        websocket_buffer_skipper, websocket_buffer_writer);

    // Read the MessagePack object (expecting a map)
    cmp_object_t obj;
    if (!cmp_read_object(&cmp, &obj)) {
        ESP_LOGE(TAG, "Failed to read MessagePack object: %s", cmp_strerror(&cmp));
        return;
    }

    if (!cmp_object_is_map(&obj)) {
        ESP_LOGE(TAG, "Expected MessagePack map but got type %d", obj.type);
        return;
    }

    uint32_t map_size;
    if (!cmp_object_as_map(&obj, &map_size)) {
        ESP_LOGE(TAG, "Failed to get MessagePack map size: %s", cmp_strerror(&cmp));
        return;
    }

    ESP_LOGI(TAG, "Processing MessagePack map with %" PRIu32 " entries", map_size);

    // Parse each key-value pair
    for (uint32_t i = 0; i < map_size; i++) {
        // Read key
        cmp_object_t key_obj;
        if (!cmp_read_object(&cmp, &key_obj) || !cmp_object_is_str(&key_obj)) {
            ESP_LOGE(TAG, "Invalid key at position %" PRIu32, i);
            continue;
        }

        char key[32] = {0};
        uint32_t key_len;
        cmp_object_as_str(&key_obj, &key_len);
        if (key_len >= sizeof(key)) {
            ESP_LOGE(TAG, "Key too long at position %" PRIu32, i);
            continue;
        }
        cmp_object_to_str(&cmp, &key_obj, key, sizeof(key));

        // Read value
        cmp_object_t value_obj;
        if (!cmp_read_object(&cmp, &value_obj)) {
            ESP_LOGE(TAG, "Failed to read value for key '%s'", key);
            continue;
        }

        // Process known keys
        if (strcmp(key, "type") == 0 && cmp_object_is_str(&value_obj)) {
            cmp_object_to_str(&cmp, &value_obj, g_parse_data.type_str, sizeof(g_parse_data.type_str));
            g_parse_data.found_type = true;
        }
        else if (strcmp(key, "data_type") == 0 && cmp_object_is_str(&value_obj)) {
            cmp_object_to_str(&cmp, &value_obj, g_parse_data.data_type, sizeof(g_parse_data.data_type));
        }
        else if (strcmp(key, "data") == 0 && cmp_object_is_str(&value_obj)) {
            cmp_object_to_str(&cmp, &value_obj, g_parse_data.game_data, sizeof(g_parse_data.game_data));
        }
        // ... handle other known keys
    }

    // Route parsed message to STM32 conversion
    if (g_parse_data.found_type) {
        ws_to_stm32_process_server_message(g_parse_data.type_str, g_parse_data.message_id, g_parse_data.message_text,
            g_parse_data.data_type, g_parse_data.game_data, g_parse_data.metadata,
            g_parse_data.status_type, g_parse_data.command, g_parse_data.command_data,
            g_parse_data.session_id, g_parse_data.player_id, g_parse_data.status_data);
    }
}
```

#### Multiplayer Session Management

**Player Assignment Processing:**

```c
// ESP32 - Special handling for player assignment data (from websocket_client.c)
// Handle string-based data for ESP32 clients (player_assignment and opponent_connected)
if (strcmp(g_parse_data.status_type, "player_assignment") == 0 || 
    strcmp(g_parse_data.status_type, "opponent_connected") == 0) {
    
    // Data is in template string format: "playerId: X, sessionId: Y, playerCount: Z, color: W"
    // Parse the string to extract individual components
    int parsed_player_id = 1;
    char parsed_session_id[32] = {0};
    int parsed_player_count = 1;
    char parsed_color[16] = "blue";

    // Parse the comma-separated string
    char* data_copy = strdup(g_parse_data.game_data);  // Heap allocation
    if (data_copy) {
        char* token = strtok(data_copy, ",");
        while (token != NULL) {
            // Remove leading/trailing whitespace
            while (*token == ' ') token++;
            char* end = token + strlen(token) - 1;
            while (end > token && *end == ' ') *end-- = '\0';

            if (strncmp(token, "playerId:", 9) == 0) {
                parsed_player_id = atoi(token + 10); // Skip "playerId: "
                ESP_LOGI(TAG, "Parsed playerId: %d", parsed_player_id);
            }
            else if (strncmp(token, "sessionId:", 10) == 0) {
                strncpy(parsed_session_id, token + 11, sizeof(parsed_session_id) - 1);
                parsed_session_id[sizeof(parsed_session_id) - 1] = '\0';
                ESP_LOGI(TAG, "Parsed sessionId: '%s'", parsed_session_id);
            }
            else if (strncmp(token, "playerCount:", 12) == 0) {
                parsed_player_count = atoi(token + 13);
                ESP_LOGI(TAG, "Parsed playerCount: %d", parsed_player_count);
            }
            else if (strncmp(token, "color:", 6) == 0) {
                strncpy(parsed_color, token + 7, sizeof(parsed_color) - 1);
                parsed_color[sizeof(parsed_color) - 1] = '\0';
                ESP_LOGI(TAG, "Parsed color: '%s'", parsed_color);
            }

            token = strtok(NULL, ",");
        }
        free(data_copy);

        // Format the parsed data for STM32 (colon-separated format)
        snprintf(g_parse_data.status_data, sizeof(g_parse_data.status_data), "%d:%s:%d:%s",
            parsed_player_id, parsed_session_id, parsed_player_count, parsed_color);
        ESP_LOGI(TAG, "Formatted player assignment data: '%s'", g_parse_data.status_data);
    }
}
```

**STM32 Player Assignment Handling:**

```c
// STM32 - Player assignment processing (from serial_comm_callbacks.c)
static void handle_player_assignment(const uart_status_t* status) {
    DEBUG_PRINTF(false, "CALLBACKS: Player Assignment: %s\r\n", status->status_message);

    // Parse the colon-separated format: "player_id:session_id:player_count:color"
    char* status_copy = strdup(status->status_message);
    if (status_copy) {
        char* player_id_str = strtok(status_copy, ":");
        char* session_id_str = strtok(NULL, ":");
        char* player_count_str = strtok(NULL, ":");
        char* color_str = strtok(NULL, ":");

        if (player_id_str && session_id_str && player_count_str && color_str) {
            stored_player_assignment.player_id = atoi(player_id_str);
            strncpy(stored_player_assignment.session_id, session_id_str, 
                   sizeof(stored_player_assignment.session_id) - 1);
            stored_player_assignment.player_count = atoi(player_count_str);
            strncpy(stored_player_assignment.color, color_str, 
                   sizeof(stored_player_assignment.color) - 1);

            stored_player_assignment.is_valid = true;

            DEBUG_PRINTF(false, "CALLBACKS: Parsed Player Assignment - ID: %d, Session: %s, Count: %d, Color: %s\r\n",
                stored_player_assignment.player_id,
                stored_player_assignment.session_id,
                stored_player_assignment.player_count,
                stored_player_assignment.color);
        }

        free(status_copy);
    }
}
```

#### Connection Management Integration

**Client ID Management:**

```c
// ESP32 - Client ID handling (from websocket_client.c)
static char client_id[37] = {0}; // 36 chars for UUID + null terminator

// Handle connection messages to set client ID
if (strcmp(g_parse_data.type_str, "connection") == 0) {
    if (g_parse_data.found_id) {
        strncpy(client_id, g_parse_data.message_id, sizeof(client_id) - 1);
        client_id[sizeof(client_id) - 1] = '\0';
        ESP_LOGI(TAG, "Successfully set client ID: %s", client_id);

        // Notify status callback about connection
        if (status_callback) {
            status_callback(true, client_id);
        }

        // Notify connection callback
        if (connection_callback) {
            connection_callback(g_parse_data.message_id, g_parse_data.message_text);
        }
    }
}

bool websocket_is_connected(void) {
    return ws_client && esp_websocket_client_is_connected(ws_client) && strlen(client_id) > 0;
}

const char* websocket_get_client_id(void) {
    return client_id;
}
```

#### WebSocket Event Handling

**Connection State Management:**

```c
// ESP32 - WebSocket event handler (from websocket_client.c)
static void websocket_event_handler(void* handler_args, esp_event_base_t base, 
                                   int32_t event_id, void* event_data) {
    esp_websocket_event_data_t* data = (esp_websocket_event_data_t*)event_data;
    
    switch (event_id) {
        case WEBSOCKET_EVENT_CONNECTED:
            ESP_LOGI(TAG, "WEBSOCKET_EVENT_CONNECTED");
            
            // Clear any old client ID
            memset(client_id, 0, sizeof(client_id));

            // Send connection status to STM32
            uart_send_status(SYSTEM_STATUS_WEBSOCKET_CONNECTED, 0, "WebSocket Connected...");
            break;

        case WEBSOCKET_EVENT_DISCONNECTED:
            ESP_LOGI(TAG, "WEBSOCKET_EVENT_DISCONNECTED");
            
            // Clear client ID on disconnection
            memset(client_id, 0, sizeof(client_id));

            // Notify status callback about disconnection
            if (status_callback) {
                status_callback(false, "");
            }

            // Send status to STM32
            uart_send_status(SYSTEM_STATUS_WEBSOCKET_DISCONNECTED, 1, "WebSocket Disconnected");
            break;

        case WEBSOCKET_EVENT_DATA:
            ESP_LOGI(TAG, "WEBSOCKET_EVENT_DATA");
            ESP_LOGI(TAG, "Received opcode=%d, data_len=%d", data->op_code, data->data_len);

            // Check for binary message (opcode 0x02)
            if (data->op_code == 0x02 && data->data_ptr && data->data_len > 0) {
                ESP_LOGI(TAG, "Received binary data, len=%d", data->data_len);
                // Process the MessagePack data
                process_msgpack_data((uint8_t*)data->data_ptr, data->data_len);
            }
            break;

        case WEBSOCKET_EVENT_ERROR:
            ESP_LOGE(TAG, "WEBSOCKET_EVENT_ERROR");

            // Notify status callback about error
            if (status_callback) {
                status_callback(false, "");
            }

            // Send status to STM32
            uart_send_status(SYSTEM_STATUS_ERROR, 1, "Error when connecting to websocket");
            uart_send_status(SYSTEM_STATUS_WEBSOCKET_DISCONNECTED, 1, "WebSocket Disconnected");
            break;
    }
}
```

#### Main Communication Loop

**ESP32 WebSocket Main Loop:**

```c
// ESP32 - Main WebSocket communication loop (from websocket_client.c)
void websocket_app_main(void) {
    ESP_LOGI(TAG, "Starting WebSocket client...");

    // Wait for WiFi connection to be established
    vTaskDelay(pdMS_TO_TICKS(2000));

    // Configure websocket client
    esp_websocket_client_config_t websocket_cfg = {
        .uri = WEBSOCKET_URI,
        .disable_auto_reconnect = false,
        .reconnect_timeout_ms = WEBSOCKET_RECONNECT_TIMEOUT_MS,
        .network_timeout_ms = 10000,
    };

    // Initialize the WebSocket client
    ESP_LOGI(TAG, "Initializing WebSocket client to %s", WEBSOCKET_URI);
    ws_client = esp_websocket_client_init(&websocket_cfg);
    if (ws_client == NULL) {
        ESP_LOGE(TAG, "Failed to initialize WebSocket client");
        return;
    }

    // Register event handler
    ESP_LOGI(TAG, "Registering WebSocket event handler");
    esp_websocket_register_events(ws_client, WEBSOCKET_EVENT_ANY, websocket_event_handler, (void*)ws_client);

    // Start the websocket client
    ESP_LOGI(TAG, "Starting WebSocket client");
    esp_err_t err = esp_websocket_client_start(ws_client);
    if (err != ESP_OK) {
        ESP_LOGE(TAG, "Failed to start WebSocket client: %s", esp_err_to_name(err));
        esp_websocket_client_destroy(ws_client);
        return;
    }

    ESP_LOGI(TAG, "WebSocket client started successfully");

    // Initialize integration modules
    websocket_init_integrations();

    // Main communication loop - handle bidirectional data flow
    while (1) {
        // Check WebSocket connection status
        if (esp_websocket_client_is_connected(ws_client)) {
            if (strlen(client_id) > 0) {
                // Connection is fully established
                // TODO: Add periodic heartbeat or other maintenance tasks here
            }
            else {
                ESP_LOGW(TAG, "Connected but no client ID yet, waiting...");
            }
        }
        else {
            ESP_LOGW(TAG, "WebSocket not connected");
        }

        // Wait before next check
        vTaskDelay(pdMS_TO_TICKS(GAME_DATA_POLLING_INTERVAL));
    }
}
```

#### Integration System

**WebSocket Integration Initialization:**

```c
// ESP32 - Integration system setup (from websocket_client.c)
void websocket_init_integrations(void) {
    ESP_LOGI(TAG, "Initializing WebSocket integrations");

    // Register STM32 → Server conversion callbacks
    ws_to_server_register_uart_callbacks();

    // Server → STM32 conversion is handled via message routing in process_msgpack_data()

    ESP_LOGI(TAG, "WebSocket integrations initialized");
}
```

This implementation provides a robust foundation for real-time multiplayer gaming communication, handling the complex message routing between STM32 embedded systems, ESP32 network processing, and web-based game servers while maintaining data integrity and providing comprehensive error handling throughout the communication pipeline.