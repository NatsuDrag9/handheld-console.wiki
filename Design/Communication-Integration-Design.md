### Communication Integration and Application Interface - Design

The Communication Integration subsystem defines how the communication layer interfaces with other system modules, providing clean APIs, event-driven notifications, and seamless integration with the game engine, menu system, and user interface components.

#### Integration Architecture Overview

The integration layer provides abstraction between communication internals and application components:

```mermaid
flowchart TD
    subgraph "Application Components"
        A1[Game Engine]
        A2[Menu System]
        A3[Error Display System]
        A4[Status Bar]
    end
    
    subgraph "Communication Integration Layer"
        B1[serial_comm API]
        B2[Event Dispatcher]
        B3[Status Manager]
        B4[Error Handler]
    end
    
    subgraph "Communication Core"
        C1[Protocol Layer]
        C2[Network Layer]
        C3[State Management]
    end
    
    A1 --> B1
    A2 --> B3
    A3 --> B4
    A4 --> B3
    
    B1 --> C1
    B2 --> C1
    B3 --> C3
    B4 --> C2
    
    C1 --> B2
    C2 --> B4
    C3 --> B3
    
    style B1 fill:#e1f5fe
    style B2 fill:#fff3e0
    style B3 fill:#e8f5e8
    style B4 fill:#ffcdd2
```

#### Game Engine Integration

**Network Error Integration:**

```mermaid
sequenceDiagram
    participant Game as Game Engine
    participant NetError as game_engine_network
    participant Comm as serial_comm
    participant ESP32 as ESP32 Module
    
    Note over Game,ESP32: Normal Game Operation
    Game->>Game: Game loop running
    Game->>NetError: game_engine_network_check_errors()
    NetError->>Comm: serial_comm_has_network_error()
    Comm->>NetError: false (no error)
    NetError->>Game: Continue normal operation
    
    Note over Game,ESP32: Network Error Detection
    ESP32-->>Comm: WIFI_DISCONNECTED status
    Comm->>Comm: Set network_error_displayed = true
    Game->>NetError: game_engine_network_check_errors()
    NetError->>Comm: serial_comm_has_network_error()
    Comm->>NetError: true (error detected)
    NetError->>Game: Start error timeout timer
    
    Note over Game,ESP32: Error Display and Recovery
    Game->>NetError: game_engine_network_render_error()
    NetError->>Comm: serial_comm_get_error_message()
    Comm->>NetError: "Lost WiFi Connection"
    NetError->>Game: Display error message
    NetError->>NetError: Check timeout (3 seconds)
    NetError->>Game: return_to_main_menu = true
```

**Game Data Transmission Integration:**

```c
// Game engine network interface
typedef struct {
    // Network status functions
    bool (*is_network_ready)(void);
    bool (*has_network_error)(void);
    const char* (*get_error_message)(void);
    
    // Game data transmission
    bool (*send_player_move)(const char* move_data);
    bool (*send_game_state)(const char* state_data);
    bool (*send_game_event)(const char* event_type, const char* event_data);
    
    // Player management
    bool (*get_player_assignment)(int* player_id, char* session_id, size_t session_size);
    bool (*has_opponent_connected)(void);
    int (*get_opponent_player_id)(void);
    
    // Callback registration
    void (*register_move_callback)(game_move_received_callback_t callback);
    void (*register_state_callback)(game_state_received_callback_t callback);
    void (*register_event_callback)(game_event_received_callback_t callback);
} GameNetworkInterface;
```

#### Menu System Integration

**WiFi Status Integration:**

```mermaid
flowchart TD
    A[Menu System] --> B[Check WiFi Status]
    B --> C{WiFi Available?}
    
    C -->|Yes| D[Enable Multiplayer Option]
    C -->|No| E[Disable Multiplayer Option]
    
    D --> F[Show WiFi Indicator: Connected]
    E --> G[Show WiFi Indicator: Disconnected]
    
    F --> H[Allow Multiplayer Selection]
    G --> I[Show Error on Multiplayer Select]
    
    H --> J{User Selects Multiplayer?}
    J -->|Yes| K[Navigate to Multiplayer Menu]
    J -->|No| L[Stay in Current Menu]
    
    I --> M[Display WiFi Error Message]
    M --> N[Return to Main Menu]
    
    style D fill:#e8f5e8
    style E fill:#ffcdd2
    style K fill:#e1f5fe
    style M fill:#fff3e0
```

**Menu WiFi Status API:**

```c
// Menu system communication interface
typedef struct {
    bool wifi_connected;
    int signal_strength;        // -100 to 0 dBm
    char network_name[32];
    char ip_address[16];
    bool multiplayer_available;
    uint32_t connection_time;
} MenuWiFiStatus;

// Menu system functions
bool menu_system_is_wifi_available(void);
MenuWiFiStatus menu_system_get_wifi_status(void);
bool menu_system_can_access_multiplayer(void);
void menu_system_register_wifi_callback(wifi_status_change_callback_t callback);
```

#### Event-Driven Communication

**Event System Architecture:**

```mermaid
flowchart TD
    A[Communication Events] --> B[Event Dispatcher]
    
    B --> C[WiFi Events]
    B --> D[Connection Events]
    B --> E[Game Data Events]
    B --> F[Error Events]
    
    C --> C1[wifi_connected<br/>wifi_disconnected<br/>signal_strength_changed]
    D --> D1[websocket_connected<br/>websocket_disconnected<br/>player_joined]
    E --> E1[game_data_received<br/>opponent_move<br/>game_state_sync]
    F --> F1[network_error<br/>timeout_error<br/>protocol_error]
    
    C1 --> G[Menu System Callbacks]
    D1 --> H[Game Engine Callbacks]
    E1 --> I[Game Logic Callbacks]
    F1 --> J[Error Handler Callbacks]
    
    style B fill:#e1f5fe
    style G fill:#e8f5e8
    style H fill:#e8f5e8
    style I fill:#fff3e0
    style J fill:#ffcdd2
```

**Event Registration and Dispatch:**

```c
typedef enum {
    COMM_EVENT_WIFI_CONNECTED,
    COMM_EVENT_WIFI_DISCONNECTED,
    COMM_EVENT_WEBSOCKET_CONNECTED,
    COMM_EVENT_WEBSOCKET_DISCONNECTED,
    COMM_EVENT_GAME_DATA_RECEIVED,
    COMM_EVENT_PLAYER_JOINED,
    COMM_EVENT_PLAYER_LEFT,
    COMM_EVENT_NETWORK_ERROR,
    COMM_EVENT_COUNT
} CommunicationEventType;

typedef struct {
    CommunicationEventType event_type;
    void* event_data;
    size_t data_size;
    uint32_t timestamp;
} CommunicationEvent;

typedef void (*communication_event_callback_t)(const CommunicationEvent* event);

// Event system API
void communication_register_event_callback(CommunicationEventType event_type,
                                          communication_event_callback_t callback);
void communication_unregister_event_callback(CommunicationEventType event_type,
                                            communication_event_callback_t callback);
void communication_dispatch_event(CommunicationEventType event_type,
                                 void* event_data, size_t data_size);
```

#### Error Display Integration

**Error Display Coordination:**

```mermaid
sequenceDiagram
    participant Comm as Communication Layer
    participant Error as Error Handler
    participant Display as Display Manager
    participant UI as User Interface
    
    Note over Comm,UI: Error Detection
    Comm->>Error: Network error detected
    Error->>Error: Classify error type
    Error->>Display: Request error display area
    Display->>Error: Display area reserved
    
    Note over Comm,UI: Error Message Display
    Error->>Display: show_error_message("Lost WiFi Connection")
    Display->>UI: Render error overlay
    UI->>UI: Show error with user instructions
    
    Note over Comm,UI: Error Recovery
    Comm->>Error: Network recovered
    Error->>Display: clear_error_message()
    Display->>UI: Remove error overlay
    UI->>UI: Resume normal display
    
    Note over Comm,UI: Timeout Handling
    Error->>Error: Error timeout (3 seconds)
    Error->>UI: Force return to main menu
    UI->>UI: Navigate to main menu
    Error->>Display: clear_error_message()
```

**Error Display API:**

```c
typedef enum {
    ERROR_DISPLAY_OVERLAY,      // Overlay on current screen
    ERROR_DISPLAY_MODAL,        // Modal dialog
    ERROR_DISPLAY_STATUS_BAR,   // Status bar notification
    ERROR_DISPLAY_FULL_SCREEN   // Full screen error
} ErrorDisplayType;

typedef struct {
    char message[64];
    char details[128];
    ErrorDisplayType display_type;
    uint32_t display_duration_ms;
    bool user_dismissible;
    bool auto_dismiss;
} ErrorDisplayInfo;

// Error display functions
void error_display_show(const ErrorDisplayInfo* error_info);
void error_display_update(const char* message);
void error_display_clear(void);
bool error_display_is_active(void);
```

#### Status Bar Integration

**Real-Time Status Updates:**

```mermaid
flowchart TD
    A[Communication Status] --> B[Status Aggregator]
    
    B --> C[WiFi Status<br/>Signal strength<br/>Connection state]
    B --> D[Network Status<br/>WebSocket state<br/>Latency info]
    B --> E[Game Status<br/>Player count<br/>Session state]
    
    C --> F[WiFi Icon Update]
    D --> G[Network Icon Update]
    E --> H[Multiplayer Icon Update]
    
    F --> I[Status Bar Renderer]
    G --> I
    H --> I
    
    I --> J[Display Manager]
    J --> K[Update Status Bar Area]
    
    style B fill:#e1f5fe
    style I fill:#e8f5e8
    style K fill:#fff3e0
```

**Status Bar API:**

```c
typedef struct {
    bool wifi_connected;
    int wifi_signal_strength;   // 0-4 bars
    bool websocket_connected;
    uint32_t network_latency_ms;
    bool multiplayer_active;
    int player_count;
    char session_status[16];    // "waiting", "active", "ended"
} CommunicationStatusInfo;

// Status bar integration
void status_bar_update_communication_status(const CommunicationStatusInfo* status);
void status_bar_set_communication_callback(communication_status_callback_t callback);
CommunicationStatusInfo status_bar_get_communication_status(void);
```

#### Performance Integration

**Resource Management Coordination:**

```c
typedef struct {
    uint32_t max_message_queue_size;
    uint32_t max_callback_execution_time_ms;
    uint32_t max_memory_usage_bytes;
    bool priority_mode_enabled;
    uint8_t cpu_usage_limit_percent;
} CommunicationResourceLimits;

// Performance monitoring
typedef struct {
    uint32_t messages_per_second;
    uint32_t average_callback_time_ms;
    uint32_t current_memory_usage;
    uint8_t current_cpu_usage;
    uint32_t queue_depth;
} CommunicationPerformanceMetrics;

// Resource management API
void communication_set_resource_limits(const CommunicationResourceLimits* limits);
CommunicationPerformanceMetrics communication_get_performance_metrics(void);
bool communication_is_resource_constrained(void);
void communication_enter_low_power_mode(void);
void communication_exit_low_power_mode(void);
```

#### Testing and Debug Integration

**Debug Interface:**

```c
typedef struct {
    bool debug_mode_enabled;
    bool log_all_messages;
    bool simulate_network_errors;
    uint32_t artificial_latency_ms;
    float packet_loss_percentage;
    bool verbose_state_logging;
} CommunicationDebugConfig;

// Debug API
void communication_enable_debug_mode(const CommunicationDebugConfig* config);
void communication_disable_debug_mode(void);
void communication_inject_test_message(const char* message_data);
void communication_simulate_network_error(CommunicationEventType error_type);
void communication_dump_internal_state(char* buffer, size_t buffer_size);
```

**Integration Testing Support:**

```mermaid
flowchart TD
    A[Integration Test Suite] --> B[Mock Communication Layer]
    
    B --> C[Simulate Network Events]
    B --> D[Inject Test Messages]
    B --> E[Control Error Conditions]
    
    C --> F[Test Game Engine Response]
    D --> G[Test Menu System Response]
    E --> H[Test Error Recovery]
    
    F --> I[Validate Game Behavior]
    G --> J[Validate Menu Updates]
    H --> K[Validate Error Handling]
    
    I --> L[Integration Test Results]
    J --> L
    K --> L
    
    style B fill:#e1f5fe
    style L fill:#e8f5e8
```

This comprehensive integration design ensures seamless cooperation between the communication layer and all other system components while maintaining clean interfaces, efficient performance, and robust error handling throughout the gaming console system.