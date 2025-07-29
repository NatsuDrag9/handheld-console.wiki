### Communication Protocol Specification - Design

The Communication Protocol Specification defines the message formats, encoding schemes, and validation mechanisms used throughout the distributed communication system. The protocol bridges STM32 embedded constraints with modern web infrastructure requirements.

#### Protocol Stack Overview

The communication system implements a multi-layer protocol stack:

```mermaid
flowchart TD
    subgraph "STM32 Side"
        A1[Game Application Messages]
        A2[UART Binary Protocol]
        A3[Hardware Framing]
        A4[Physical UART]
    end
    
    subgraph "ESP32 Side"
        B1[UART Binary Protocol]
        B2[Protocol Translation Layer]
        B3[WebSocket MessagePack]
        B4[WiFi/TCP Transport]
    end
    
    subgraph "Server Side"
        C1[WebSocket MessagePack]
        C2[Game Server Logic]
        C3[Web Client Distribution]
    end
    
    A1 --> A2
    A2 --> A3
    A3 --> A4
    A4 -.->|UART| B1
    
    B1 --> B2
    B2 --> B3
    B3 --> B4
    B4 -.->|WiFi| C1
    
    C1 --> C2
    C2 --> C3
    
    style A2 fill:#e8f5e8
    style B2 fill:#fff3e0
    style C1 fill:#e1f5fe
```

#### UART Binary Protocol (STM32 ↔ ESP32)

**Message Frame Structure:**

```mermaid
flowchart LR
    subgraph "Message Frame (255 bytes total)"
        A[Start Byte<br/>0xAA<br/>1 byte] --> B[Message Type<br/>enum<br/>1 byte]
        B --> C[Length<br/>payload size<br/>1 byte]
        C --> D[Payload<br/>message data<br/>0-250 bytes]
        D --> E[Checksum<br/>XOR checksum<br/>1 byte]
        E --> F[End Byte<br/>0x55<br/>1 byte]
    end
    
    style A fill:#ffcdd2
    style F fill:#ffcdd2
    style E fill:#fff3e0
```

**Message Type Enumeration:**

```c
typedef enum {
    MSG_TYPE_DATA = 0x01,           // Game data messages
    MSG_TYPE_COMMAND = 0x02,        // Control commands
    MSG_TYPE_STATUS = 0x03,         // Status updates
    MSG_TYPE_CONNECTION = 0x04,     // Connection management
    MSG_TYPE_ACK = 0x05,            // Acknowledgments
    MSG_TYPE_NACK = 0x06,           // Negative acknowledgments
    MSG_TYPE_HEARTBEAT = 0x07,      // Keep-alive messages
    MSG_TYPE_CHAT = 0x08,           // Chat messages
    MSG_TILE_SIZE_VALIDATION = 0x09 // Game-specific validation
} MessageType;
```

**Checksum Algorithm:**

```mermaid
flowchart TD
    A[Start with checksum = 0] --> B[For each byte except checksum and end_byte]
    B --> C[checksum = checksum XOR byte]
    C --> D{More bytes?}
    D -->|Yes| B
    D -->|No| E[Return final checksum]
    
    style E fill:#e8f5e8
```

#### Payload Data Structures

**Game Data Message:**

```c
typedef struct {
    char data_type[16];     // "player_move", "game_state", etc.
    char game_data[64];     // JSON string or custom format
    char metadata[32];      // Player ID, timestamp, etc.
    uint32_t sequence_num;  // For ordering/deduplication
} uart_game_data_t;
```

**Status Message:**

```c
typedef struct {
    uint8_t system_status;  // Status code from shared enum
    uint8_t error_code;     // Error details if any
    char status_message[32]; // Human-readable description
} uart_status_t;
```

**Connection Message:**

```c
typedef struct {
    char client_id[7];      // Server-generated 6-char ID + null
    char message[64];       // Connection acknowledgment text
    uint32_t timestamp;     // Message timestamp
} uart_connection_message_t;
```

#### Shared Status Code System

**Status Type Hierarchy:**

```mermaid
flowchart TD
    A[System Status Codes] --> B[Initialization States<br/>10-19]
    A --> C[WiFi States<br/>20-29]
    A --> D[WebSocket States<br/>30-39]
    A --> E[Game Session States<br/>40-49]
    A --> F[Player States<br/>50-59]
    A --> G[STM32 States<br/>60-69]
    
    B --> B1[ESP32_STARTED: 10<br/>ESP32_READY: 11]
    C --> C1[WIFI_CONNECTING: 20<br/>WIFI_CONNECTED: 21<br/>WIFI_DISCONNECTED: 22]
    D --> D1[WEBSOCKET_CONNECTING: 30<br/>WEBSOCKET_CONNECTED: 31<br/>WEBSOCKET_DISCONNECTED: 32]
    E --> E1[GAME_READY: 40<br/>GAME_ACTIVE: 41<br/>GAME_ENDED: 42]
    F --> F1[PLAYER_ASSIGNMENT: 52<br/>OPPONENT_CONNECTED: 51<br/>OPPONENT_DISCONNECTED: 50]
    G --> G1[STM32_READY: 60<br/>STM32_GAME_READY: 61]
```

**Status Code Benefits:**
- **Hierarchical Organization**: Related states grouped by ranges
- **Cross-Platform Consistency**: Same codes used by STM32 and ESP32
- **Extensibility**: Room for future states within each category
- **Debugging**: Clear state identification in logs

#### WebSocket MessagePack Protocol (ESP32 ↔ Server)

**MessagePack Encoding:**

```mermaid
flowchart TD
    A[Game Data Message] --> B[MessagePack Map Creation]
    B --> C[Add 'type' field]
    C --> D[Add 'data_type' field]
    D --> E[Add 'data' field]
    E --> F[Add 'metadata' field]
    F --> G[Binary MessagePack Output]
    
    subgraph "MessagePack Map Structure"
        H["type": "game_data_message"]
        I["data_type": "player_move"]  
        J["data": "x:5,y:3,dir:up"]
        K["metadata": "player_1"]
    end
    
    G --> L[WebSocket Binary Frame]
    
    style G fill:#e1f5fe
```

**Server Message Types:**

```c
#define WS_MSG_TYPE_CONNECTION              "connection"
#define WS_MSG_TYPE_TILE_SIZE_VALIDATION    "tile_size_validation"
#define WS_MSG_TYPE_GAME_DATA_MESSAGE       "game_data_message"
#define WS_MSG_TYPE_CHAT_MESSAGE            "chat_message"
#define WS_MSG_TYPE_COMMAND                 "command"
```

#### Protocol Translation Logic

**STM32 to Server Translation:**

```mermaid
sequenceDiagram
    participant STM32 as STM32 Game
    participant ESP32UART as ESP32 UART Handler
    participant ESP32WS as ESP32 WebSocket
    participant Server as Game Server
    
    STM32->>ESP32UART: UART Binary Message<br/>[0xAA][0x01][size][game_data][checksum][0x55]
    ESP32UART->>ESP32UART: Validate checksum & frame
    ESP32UART->>ESP32WS: Parsed game_data_t struct
    ESP32WS->>ESP32WS: Convert to MessagePack map
    ESP32WS->>Server: WebSocket Binary Frame<br/>{type: "game_data_message", data: "..."}
```

**Server to STM32 Translation:**

```mermaid
sequenceDiagram
    participant Server as Game Server
    participant ESP32WS as ESP32 WebSocket
    participant ESP32UART as ESP32 UART Handler
    participant STM32 as STM32 Game
    
    Server->>ESP32WS: MessagePack Binary<br/>{type: "status", status: "player_assignment", data: "..."}
    ESP32WS->>ESP32WS: Parse MessagePack fields
    ESP32WS->>ESP32UART: Converted status_t struct
    ESP32UART->>ESP32UART: Assemble UART frame with checksum
    ESP32UART->>STM32: UART Binary Message<br/>[0xAA][0x03][size][status_data][checksum][0x55]
```

#### Validation and Error Detection

**Multi-Layer Validation:**

```mermaid
flowchart TD
    A[Message Received] --> B{Frame Validation}
    B -->|Fail| C[Discard Message]
    B -->|Pass| D{Checksum Validation}
    D -->|Fail| E[Log Parse Error]
    D -->|Pass| F{Type Validation}
    F -->|Fail| G[Log Invalid Type]
    F -->|Pass| H{Length Validation}
    H -->|Fail| I[Log Length Error]
    H -->|Pass| J{Payload Validation}
    J -->|Fail| K[Log Payload Error]
    J -->|Pass| L[Accept Message]
    
    style C fill:#ffcdd2
    style E fill:#ffcdd2
    style G fill:#ffcdd2
    style I fill:#ffcdd2
    style K fill:#ffcdd2
    style L fill:#e8f5e8
```

**Error Recovery Strategies:**

1. **Frame Errors**: Re-synchronize on next start byte
2. **Checksum Errors**: Request retransmission (if applicable)
3. **Type Errors**: Log and continue with next message
4. **Timeout Errors**: Implement exponential backoff
5. **Connection Errors**: Trigger reconnection sequence

#### Protocol Configuration

**Timing Parameters:**

```c
#define UART_TIMEOUT_MS                 1000    // UART operation timeout
#define WEBSOCKET_RECONNECT_TIMEOUT_MS  10000   // WebSocket reconnection delay
#define HEARTBEAT_INTERVAL_MS           30000   // Keep-alive interval
#define GAME_DATA_POLLING_INTERVAL      100     // ESP32 processing loop
```

**Buffer Sizing:**

```c
#define MAX_PAYLOAD_SIZE                250     // UART message payload limit
#define UART_RX_BUFFER_SIZE            1024     // ESP32 UART receive buffer
#define MESSAGE_QUEUE_SIZE              20      // STM32 message queue depth
```

#### Protocol Extensibility

**Future Message Types:**
- Reserved type ranges for different categories
- Extensible payload structures with version fields
- Backward compatibility through optional fields

**Protocol Versioning:**
- Version information in connection handshake
- Capability negotiation for optional features
- Graceful degradation for version mismatches

This protocol specification provides a robust foundation for reliable communication across the distributed gaming system while maintaining the flexibility needed for future enhancements and optimizations.