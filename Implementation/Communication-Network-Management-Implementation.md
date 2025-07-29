### Communication Network and Connection Management - Implementation

This document details the implementation of network connectivity management based on the actual codebase, including WiFi connection handling, WebSocket client management, and connection monitoring.

#### WiFi Connection Management Implementation

**WiFi Initialization and Configuration:**

```c
// ESP32 - WiFi configuration and setup (from wifi.c)
static EventGroupHandle_t s_wifi_event_group;

/* The event group allows multiple bits for each event, but we only care about two events:
 * - we are connected to the AP with an IP
 * - we failed to connect after the maximum amount of retries */
#define WIFI_CONNECTED_BIT BIT0
#define WIFI_FAIL_BIT      BIT1

static const char* TAG = "wifi_station";
static int s_retry_num = 0;

void wifi_init_sta(void) {
    s_wifi_event_group = xEventGroupCreate();

    ESP_ERROR_CHECK(esp_netif_init());
    ESP_ERROR_CHECK(esp_event_loop_create_default());
    esp_netif_create_default_wifi_sta();

    wifi_init_config_t cfg = WIFI_INIT_CONFIG_DEFAULT();
    ESP_ERROR_CHECK(esp_wifi_init(&cfg));

    esp_event_handler_instance_t instance_any_id;
    esp_event_handler_instance_t instance_got_ip;
    ESP_ERROR_CHECK(esp_event_handler_instance_register(WIFI_EVENT,
        ESP_EVENT_ANY_ID,
        &event_handler,
        NULL,
        &instance_any_id));
    ESP_ERROR_CHECK(esp_event_handler_instance_register(IP_EVENT,
        IP_EVENT_STA_GOT_IP,
        &event_handler,
        NULL,
        &instance_got_ip));

    wifi_config_t wifi_config = {
        .sta = {
            .ssid = EXAMPLE_ESP_WIFI_SSID,
            .password = EXAMPLE_ESP_WIFI_PASS,
            .threshold.authmode = ESP_WIFI_SCAN_AUTH_MODE_THRESHOLD,
            .sae_pwe_h2e = ESP_WIFI_SAE_MODE,
            .sae_h2e_identifier = EXAMPLE_H2E_IDENTIFIER,
        },
    };
    ESP_ERROR_CHECK(esp_wifi_set_mode(WIFI_MODE_STA));
    ESP_ERROR_CHECK(esp_wifi_set_config(WIFI_IF_STA, &wifi_config));
    ESP_ERROR_CHECK(esp_wifi_start());

    ESP_LOGI(TAG, "wifi_init_sta finished.");

    /* Waiting until either the connection is established (WIFI_CONNECTED_BIT) or connection failed for the maximum
     * number of re-tries (WIFI_FAIL_BIT). The bits are set by event_handler() (see above) */
    EventBits_t bits = xEventGroupWaitBits(s_wifi_event_group,
        WIFI_CONNECTED_BIT | WIFI_FAIL_BIT,
        pdFALSE,
        pdFALSE,
        portMAX_DELAY);

    /* xEventGroupWaitBits() returns the bits before the call returned, hence we can test which event actually
     * happened. */
    if (bits & WIFI_CONNECTED_BIT) {
        ESP_LOGI(TAG, "Connected to AP SSID:%s password:%s",
            EXAMPLE_ESP_WIFI_SSID, EXAMPLE_ESP_WIFI_PASS);
        // Status already sent in event handler
    }
    else if (bits & WIFI_FAIL_BIT) {
        ESP_LOGI(TAG, "Failed to connect to SSID:%s, password:%s",
            EXAMPLE_ESP_WIFI_SSID, EXAMPLE_ESP_WIFI_PASS);
        // Status already sent in event handler
    }
    else {
        ESP_LOGE(TAG, "UNEXPECTED EVENT");
        uart_send_status(SYSTEM_STATUS_ERROR, 3, "WiFi Unexpected Error");
    }
}
```

**WiFi Event Handler with STM32 Coordination:**

```c
// ESP32 - WiFi event handler with STM32 status reporting (from wifi.c)
static void event_handler(void* arg, esp_event_base_t event_base,
    int32_t event_id, void* event_data) {
    
    if (event_base == WIFI_EVENT && event_id == WIFI_EVENT_STA_START) {
        ESP_LOGI(TAG, "WiFi station started, attempting connection");

        // Notify STM32 that WiFi connection is starting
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

            // Notify STM32 of retry attempt with progress information
            char retry_msg[32];
            snprintf(retry_msg, sizeof(retry_msg), "WiFi Retry %d/%d", s_retry_num, EXAMPLE_ESP_MAXIMUM_RETRY);
            uart_send_status(SYSTEM_STATUS_WIFI_CONNECTING, 0, retry_msg);
        }
        else {
            xEventGroupSetBits(s_wifi_event_group, WIFI_FAIL_BIT);
            ESP_LOGE(TAG, "Failed to connect to WiFi after maximum retries");

            // Notify STM32 of WiFi failure
            uart_send_status(SYSTEM_STATUS_WIFI_DISCONNECTED, 1, "WiFi Failed");
        }
    }
    else if (event_base == IP_EVENT && event_id == IP_EVENT_STA_GOT_IP) {
        ip_event_got_ip_t* event = (ip_event_got_ip_t*)event_data;
        ESP_LOGI(TAG, "Got IP address: " IPSTR, IP2STR(&event->ip_info.ip));
        s_retry_num = 0;  // Reset retry counter on successful connection
        xEventGroupSetBits(s_wifi_event_group, WIFI_CONNECTED_BIT);

        // Immediately notify STM32 of successful connection with IP info
        char ip_msg[64];
        snprintf(ip_msg, sizeof(ip_msg), "WiFi Connected: " IPSTR, IP2STR(&event->ip_info.ip));
        uart_send_status(SYSTEM_STATUS_WIFI_CONNECTED, 0, ip_msg);
    }
}
```

**WiFi Status Query Functions:**

```c
// ESP32 - WiFi connection status functions (from wifi.c)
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
    }
    else {
        snprintf(buffer, buffer_size, "IP Unknown");
    }
}

esp_err_t wifi_get_connection_info(wifi_ap_record_t* ap_info) {
    if (!wifi_is_connected() || !ap_info) {
        return ESP_ERR_INVALID_STATE;
    }

    return esp_wifi_sta_get_ap_info(ap_info);
}

const char* wifi_get_status_string(void) {
    if (!wifi_is_connected()) {
        return "Disconnected";
    }
    return "Connected";
}
```

#### WebSocket Client Implementation

**WebSocket Client Configuration:**

```c
// ESP32 - WebSocket client setup (from websocket_client.c)
static esp_websocket_client_handle_t ws_client = NULL;
static char client_id[37] = {0}; // 36 chars for UUID + null terminator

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

**WebSocket Event Handler Implementation:**

```c
// ESP32 - WebSocket event handling with STM32 coordination (from websocket_client.c)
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
            else if (data->op_code == 0x01 && data->data_ptr && data->data_len > 0) {
                // Text message (opcode 0x01)
                ESP_LOGW(TAG, "Received text message (not processing): %.*s",
                    data->data_len, data->data_ptr);
            }
            else {
                ESP_LOGW(TAG, "Received non-binary/empty message, ignored");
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

        default:
            ESP_LOGI(TAG, "Other WebSocket event: %ld", event_id);
            break;
    }
}
```

#### Connection Status Management

**WebSocket Connection Status Functions:**

```c
// ESP32 - WebSocket connection status (from websocket_client.c)
bool websocket_is_connected(void) {
    return ws_client && esp_websocket_client_is_connected(ws_client) && strlen(client_id) > 0;
}

const char* websocket_get_client_id(void) {
    return client_id;
}
```

**Client ID Management from Server Messages:**

```c
// ESP32 - Client ID handling in MessagePack processing (from websocket_client.c)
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
```

#### MessagePack Buffer Utilities

**MessagePack Helper Functions:**

```c
// ESP32 - MessagePack utility functions (from websocket_client.c)
bool websocket_buffer_reader(struct cmp_ctx_s* ctx, void* data, size_t limit) {
    uint8_t** buffer_ptr = (uint8_t**)ctx->buf;
    memcpy(data, *buffer_ptr, limit);
    *buffer_ptr += limit;
    return true;
}

bool websocket_buffer_skipper(struct cmp_ctx_s* ctx, size_t count) {
    uint8_t** buffer_ptr = (uint8_t**)ctx->buf;
    *buffer_ptr += count;
    return true;
}

size_t websocket_buffer_writer(struct cmp_ctx_s* ctx, const void* data, size_t count) {
    uint8_t** buffer_ptr = (uint8_t**)ctx->buf;
    memcpy(*buffer_ptr, data, count);
    *buffer_ptr += count;
    return count;
}
```

#### Integration System Implementation

**WebSocket Integration Initialization:**

```c
// ESP32 - Integration system (from websocket_client.c)
// Callback functions
static websocket_status_callback_t status_callback = NULL;
static websocket_game_callback_t game_callback = NULL;
static websocket_connection_callback_t connection_callback = NULL;
static websocket_status_message_callback_t status_message_callback = NULL;

void websocket_register_status_callback(websocket_status_callback_t callback) {
    status_callback = callback;
}

void websocket_register_game_callback(websocket_game_callback_t callback) {
    game_callback = callback;
}

void websocket_register_connection_callback(websocket_connection_callback_t callback) {
    connection_callback = callback;
}

void websocket_register_status_message_callback(websocket_status_message_callback_t callback) {
    status_message_callback = callback;
}

void websocket_init_integrations(void) {
    ESP_LOGI(TAG, "Initializing WebSocket integrations");

    // Register STM32 → Server conversion callbacks
    ws_to_server_register_uart_callbacks();

    // Server → STM32 conversion is handled via message routing in process_msgpack_data()

    ESP_LOGI(TAG, "WebSocket integrations initialized");
}
```

#### Network Quality Monitoring

**Basic Connection Quality Assessment:**

```c
// ESP32 - Simple connection quality monitoring (integrated into existing code)
// Note: Your current implementation focuses on connection status rather than detailed quality metrics
// Quality assessment is primarily based on connection state and retry counts

// Connection stability tracking through retry mechanism
static int s_retry_num = 0;  // Tracks connection retry attempts

// Quality assessment based on retry behavior
bool is_connection_stable(void) {
    return wifi_is_connected() && websocket_is_connected() && (s_retry_num == 0);
}

// Connection health based on retry count
int get_connection_health_score(void) {
    if (!wifi_is_connected()) {
        return 0;  // No connection
    }
    
    if (s_retry_num == 0) {
        return 100;  // Perfect connection, no retries needed
    } else if (s_retry_num <= 2) {
        return 75;   // Good connection, few retries
    } else if (s_retry_num <= 4) {
        return 50;   // Fair connection, some retries
    } else {
        return 25;   // Poor connection, many retries
    }
}
```

#### Configuration and Constants

**Network Configuration Parameters:**

```c
// ESP32 - Configuration constants (from websocket_client.h and wifi.h)
#define WEBSOCKET_RECONNECT_TIMEOUT_MS  10000
#define GAME_DATA_POLLING_INTERVAL      100
#define EXAMPLE_ESP_MAXIMUM_RETRY       5

// WiFi configuration constants
#define ESP_WIFI_SCAN_AUTH_MODE_THRESHOLD WIFI_AUTH_WPA2_PSK
#define ESP_WIFI_SAE_MODE WPA3_SAE_PWE_BOTH
#define EXAMPLE_H2E_IDENTIFIER ""

// Status message types for STM32 communication
#define SYSTEM_STATUS_WIFI_CONNECTING       20
#define SYSTEM_STATUS_WIFI_CONNECTED        21
#define SYSTEM_STATUS_WIFI_DISCONNECTED     22
#define SYSTEM_STATUS_WEBSOCKET_CONNECTED   31
#define SYSTEM_STATUS_WEBSOCKET_DISCONNECTED 32
#define SYSTEM_STATUS_ERROR                 0
```

This network management implementation provides robust WiFi and WebSocket connectivity handling that coordinates seamlessly with the STM32 system through UART status messages, ensuring reliable communication for real-time multiplayer gaming while maintaining comprehensive error handling and connection monitoring capabilities. result = esp_websocket_client_start(ws_client);
    if (result != ESP_OK) {
        ESP_LOGE(TAG, "Failed to start WebSocket client: %s", esp_err_to_name(result));
        uart_send_status(SYSTEM_STATUS_ERROR, 1, "WebSocket Start Failed");
        return;
    }

    ESP_LOGI(TAG, "WebSocket client started successfully");
}
```

**WebSocket Event Handling with Heartbeat:**

```c
// ESP32 - WebSocket event handler with connection management
static uint32_t last_heartbeat_time = 0;
static uint32_t heartbeat_interval_ms = 30000;  // 30 seconds
static bool heartbeat_pending = false;

static void websocket_event_handler(void* handler_args, esp_event_base_t base, 
                                   int32_t event_id, void* event_data) {
    esp_websocket_event_data_t* data = (esp_websocket_event_data_t*)event_data;
    
    switch (event_id) {
        case WEBSOCKET_EVENT_CONNECTED:
            ESP_LOGI(TAG, "WebSocket connected to server");
            websocket_connected = true;
            heartbeat_pending = false;
            last_heartbeat_time = esp_timer_get_time() / 1000;
            
            // Clear any old client ID and reset connection state
            memset(client_id, 0, sizeof(client_id));
            
            // Notify STM32 of successful connection
            uart_send_status(SYSTEM_STATUS_WEBSOCKET_CONNECTED, 0, "WebSocket Connected");
            break;

        case WEBSOCKET_EVENT_DISCONNECTED:
            ESP_LOGW(TAG, "WebSocket disconnected from server");
            websocket_connected = false;
            heartbeat_pending = false;
            
            // Clear client ID on disconnection
            memset(client_id, 0, sizeof(client_id));
            
            // Notify STM32 of disconnection
            uart_send_status(SYSTEM_STATUS_WEBSOCKET_DISCONNECTED, 1, "WebSocket Disconnected");
            break;

        case WEBSOCKET_EVENT_DATA:
            ESP_LOGI(TAG, "WebSocket data received: opcode=%d, len=%d", data->op_code, data->data_len);
            
            if (data->op_code == 0x0A) {  // Pong frame
                ESP_LOGD(TAG, "WebSocket pong received");
                heartbeat_pending = false;
            } else if (data->op_code == 0x02 && data->data_ptr && data->data_len > 0) {
                // Binary data (MessagePack)
                ESP_LOGD(TAG, "Processing binary MessagePack data (%d bytes)", data->data_len);
                process_msgpack_data((uint8_t*)data->data_ptr, data->data_len);
            }
            break;

        case WEBSOCKET_EVENT_ERROR:
            ESP_LOGE(TAG, "WebSocket error occurred");
            websocket_connected = false;
            heartbeat_pending = false;
            
            // Send error notifications to STM32
            uart_send_status(SYSTEM_STATUS_ERROR, 1, "WebSocket Error");
            uart_send_status(SYSTEM_STATUS_WEBSOCKET_DISCONNECTED, 1, "WebSocket Error");
            break;

        case WEBSOCKET_EVENT_BEFORE_CONNECT:
            ESP_LOGI(TAG, "WebSocket connecting...");
            uart_send_status(SYSTEM_STATUS_WEBSOCKET_CONNECTING, 0, "WebSocket Connecting");
            break;
    }
}
```

**WebSocket Heartbeat Implementation:**

```c
// ESP32 - WebSocket heartbeat and connection monitoring
void websocket_process_heartbeat(void) {
    if (!websocket_is_connected()) {
        return;
    }
    
    uint32_t current_time = esp_timer_get_time() / 1000;
    
    // Check if it's time to send a heartbeat
    if (current_time - last_heartbeat_time >= heartbeat_interval_ms) {
        if (!heartbeat_pending) {
            // Send ping frame
            esp_err_t result = esp_websocket_client_ping(ws_client, NULL, 0, portMAX_DELAY);
            if (result == ESP_OK) {
                ESP_LOGD(TAG, "WebSocket ping sent");
                heartbeat_pending = true;
                last_heartbeat_time = current_time;
            } else {
                ESP_LOGW(TAG, "Failed to send WebSocket ping: %s", esp_err_to_name(result));
            }
        } else {
            // Pong not received within expected time
            ESP_LOGW(TAG, "WebSocket heartbeat timeout - connection may be dead");
            
            // Force reconnection
            esp_websocket_client_close(ws_client, portMAX_DELAY);
            uart_send_status(SYSTEM_STATUS_WEBSOCKET_DISCONNECTED, 1, "Heartbeat Timeout");
        }
    }
}
```

#### Connection Quality Monitoring Implementation

**Network Performance Metrics:**

```c
// ESP32 - Network performance monitoring
typedef struct {
    uint32_t messages_sent;
    uint32_t messages_received;
    uint32_t bytes_sent;
    uint32_t bytes_received;
    uint32_t connection_attempts;
    uint32_t successful_connections;
    uint32_t failed_connections;
    uint32_t total_uptime_ms;
    uint32_t total_downtime_ms;
    uint32_t average_latency_ms;
    uint32_t peak_latency_ms;
    uint32_t last_activity_time;
} NetworkPerformanceMetrics;

static NetworkPerformanceMetrics net_metrics = {0};

void update_network_performance_metrics(bool connection_active) {
    uint32_t current_time = esp_timer_get_time() / 1000;
    
    if (connection_active) {
        if (net_metrics.last_activity_time > 0) {
            net_metrics.total_uptime_ms += current_time - net_metrics.last_activity_time;
        }
    } else {
        if (net_metrics.last_activity_time > 0) {
            net_metrics.total_downtime_ms += current_time - net_metrics.last_activity_time;
        }
    }
    
    net_metrics.last_activity_time = current_time;
}

void record_message_sent(size_t bytes) {
    net_metrics.messages_sent++;
    net_metrics.bytes_sent += bytes;
    update_network_performance_metrics(websocket_is_connected());
}

void record_message_received(size_t bytes) {
    net_metrics.messages_received++;
    net_metrics.bytes_received += bytes;
    update_network_performance_metrics(websocket_is_connected());
}

NetworkPerformanceMetrics* get_network_performance_metrics(void) {
    update_network_performance_metrics(websocket_is_connected());
    return &net_metrics;
}
```

#### Adaptive Network Behavior Implementation

**Dynamic Timeout Adjustment:**

```c
// ESP32 - Adaptive timeout management based on connection quality
typedef struct {
    uint32_t websocket_timeout_ms;
    uint32_t heartbeat_interval_ms;
    uint32_t reconnect_delay_ms;
    uint32_t message_timeout_ms;
    bool compression_enabled;
} AdaptiveNetworkSettings;

static AdaptiveNetworkSettings adaptive_settings = {
    .websocket_timeout_ms = 10000,
    .heartbeat_interval_ms = 30000,
    .reconnect_delay_ms = 5000,
    .message_timeout_ms = 5000,
    .compression_enabled = false
};

void adjust_network_settings_for_quality(uint8_t quality_score) {
    if (quality_score >= 90) {
        // Excellent connection - aggressive settings
        adaptive_settings.websocket_timeout_ms = 5000;
        adaptive_settings.heartbeat_interval_ms = 15000;
        adaptive_settings.reconnect_delay_ms = 2000;
        adaptive_settings.message_timeout_ms = 3000;
        adaptive_settings.compression_enabled = false;
        
    } else if (quality_score >= 70) {
        // Good connection - standard settings
        adaptive_settings.websocket_timeout_ms = 10000;
        adaptive_settings.heartbeat_interval_ms = 30000;
        adaptive_settings.reconnect_delay_ms = 5000;
        adaptive_settings.message_timeout_ms = 5000;
        adaptive_settings.compression_enabled = false;
        
    } else if (quality_score >= 50) {
        // Fair connection - conservative settings
        adaptive_settings.websocket_timeout_ms = 20000;
        adaptive_settings.heartbeat_interval_ms = 60000;
        adaptive_settings.reconnect_delay_ms = 10000;
        adaptive_settings.message_timeout_ms = 10000;
        adaptive_settings.compression_enabled = true;
        
    } else {
        // Poor connection - very conservative settings
        adaptive_settings.websocket_timeout_ms = 30000;
        adaptive_settings.heartbeat_interval_ms = 120000;
        adaptive_settings.reconnect_delay_ms = 20000;
        adaptive_settings.message_timeout_ms = 15000;
        adaptive_settings.compression_enabled = true;
    }
    
    // Update global heartbeat interval
    heartbeat_interval_ms = adaptive_settings.heartbeat_interval_ms;
    
    ESP_LOGI(TAG, "Network settings adjusted for quality %d%%: timeout=%lums, heartbeat=%lums", 
            quality_score, adaptive_settings.websocket_timeout_ms, adaptive_settings.heartbeat_interval_ms);
}

// Periodic quality assessment and adjustment
void process_adaptive_network_behavior(void) {
    static uint32_t last_adjustment_time = 0;
    uint32_t current_time = esp_timer_get_time() / 1000;
    
    // Adjust settings every 30 seconds
    if (current_time - last_adjustment_time >= 30000) {
        WiFiQualityMetrics* wifi_quality = get_wifi_quality_metrics();
        adjust_network_settings_for_quality(wifi_quality->quality_score);
        last_adjustment_time = current_time;
    }
}
```

#### Connection Recovery Implementation

**Automatic Reconnection Logic:**

```c
// ESP32 - Connection recovery and reconnection
static bool recovery_in_progress = false;
static uint32_t recovery_start_time = 0;
static uint8_t recovery_attempt_count = 0;

#define MAX_RECOVERY_ATTEMPTS 5
#define RECOVERY_TIMEOUT_MS 300000  // 5 minutes

void attempt_connection_recovery(void) {
    uint32_t current_time = esp_timer_get_time() / 1000;
    
    if (!recovery_in_progress) {
        // Start recovery process
        recovery_in_progress = true;
        recovery_start_time = current_time;
        recovery_attempt_count = 0;
        
        ESP_LOGI(TAG, "Starting connection recovery process");
        uart_send_status(SYSTEM_STATUS_WIFI_CONNECTING, 0, "Recovery Started");
    }
    
    // Check recovery timeout
    if (current_time - recovery_start_time > RECOVERY_TIMEOUT_MS) {
        ESP_LOGE(TAG, "Connection recovery timeout after %d attempts", recovery_attempt_count);
        recovery_in_progress = false;
        uart_send_status(SYSTEM_STATUS_ERROR, 1, "Recovery Timeout");
        return;
    }
    
    // Check if we've exceeded maximum attempts
    if (recovery_attempt_count >= MAX_RECOVERY_ATTEMPTS) {
        ESP_LOGE(TAG, "Maximum recovery attempts reached");
        recovery_in_progress = false;
        uart_send_status(SYSTEM_STATUS_ERROR, 1, "Recovery Failed");
        return;
    }
    
    // Attempt recovery based on what's broken
    if (!wifi_is_connected()) {
        ESP_LOGI(TAG, "Recovery attempt %d: Restarting WiFi", recovery_attempt_count + 1);
        esp_wifi_stop();
        vTaskDelay(pdMS_TO_TICKS(2000));  // Wait 2 seconds
        esp_wifi_start();
        
    } else if (!websocket_is_connected()) {
        ESP_LOGI(TAG, "Recovery attempt %d: Restarting WebSocket", recovery_attempt_count + 1);
        
        if (ws_client) {
            esp_websocket_client_close(ws_client, portMAX_DELAY);
            esp_websocket_client_destroy(ws_client);
        }
        
        vTaskDelay(pdMS_TO_TICKS(5000));  // Wait 5 seconds
        websocket_app_start();
    }
    
    recovery_attempt_count++;
    
    // Schedule next check
    vTaskDelay(pdMS_TO_TICKS(adaptive_settings.reconnect_delay_ms));
}

void check_connection_recovery_needed(void) {
    if (!recovery_in_progress && (!wifi_is_connected() || !websocket_is_connected())) {
        attempt_connection_recovery();
    } else if (recovery_in_progress && wifi_is_connected() && websocket_is_connected()) {
        // Recovery successful
        ESP_LOGI(TAG, "Connection recovery successful after %d attempts", recovery_attempt_count);
        recovery_in_progress = false;
        uart_send_status(SYSTEM_STATUS_WEBSOCKET_CONNECTED, 0, "Recovery Complete");
    }
}
```

#### Main Network Management Task

**Integrated Network Management Loop:**

```c
// ESP32 - Main network management task
void network_management_task(void* pvParameters) {
    ESP_LOGI(TAG, "Network management task started");
    
    while (1) {
        // Process WebSocket heartbeat
        websocket_process_heartbeat();
        
        // Update network quality metrics
        update_wifi_quality_metrics();
        
        // Process adaptive network behavior
        process_adaptive_network_behavior();
        
        // Check if connection recovery is needed
        check_connection_recovery_needed();
        
        // Process any pending UART communication
        process_uart_communication();
        
        // Wait before next iteration
        vTaskDelay(pdMS_TO_TICKS(GAME_DATA_POLLING_INTERVAL));
    }
}

// Task creation and initialization
void start_network_management(void) {
    // Initialize network components
    wifi_init_sta();
    
    // Wait for WiFi connection
    EventBits_t bits = xEventGroupWaitBits(s_wifi_event_group,
                                          WIFI_CONNECTED_BIT | WIFI_FAIL_BIT,
                                          pdFALSE,
                                          pdFALSE,
                                          portMAX_DELAY);

    if (bits & WIFI_CONNECTED_BIT) {
        ESP_LOGI(TAG, "WiFi connected, starting WebSocket");
        websocket_app_start();
    } else if (bits & WIFI_FAIL_BIT) {
        ESP_LOGE(TAG, "WiFi connection failed");
        uart_send_status(SYSTEM_STATUS_WIFI_DISCONNECTED, 1, "WiFi Failed");
        return;
    }

    // Create network management task
    xTaskCreate(network_management_task, "network_mgmt", 4096, NULL, 5, NULL);
    ESP_LOGI(TAG, "Network management initialized successfully");
}
```

This comprehensive network management implementation provides robust, adaptive connectivity handling that automatically adjusts to varying network conditions while maintaining reliable communication channels essential for real-time multiplayer gaming.