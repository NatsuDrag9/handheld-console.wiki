### Communication State Management - Design

The Communication State Management system coordinates complex state transitions across the distributed STM32-ESP32 architecture. It ensures both microcontrollers maintain synchronized understanding of connection status, game readiness, and error conditions.

#### Distributed State Architecture

The state management system spans multiple state machines working in coordination:

```mermaid
flowchart TD
    subgraph "STM32 State Management"
        A1[Protocol State Machine]
        A2[Application State Tracking]
        A3[Error State Management]
    end
    
    subgraph "ESP32 State Management"
        B1[WiFi Connection State]
        B2[WebSocket State]
        B3[Game Session State]
    end
    
    subgraph "Shared State Synchronization"
        C1[Status Message Exchange]
        C2[State Validation]
        C3[Error Propagation]
    end
    
    A1 <--> C1
    A2 <--> C1
    A3 <--> C3
    
    B1 <--> C1
    B2 <--> C1
    B3 <--> C1
    
    C1 --> C2
    C2 --> C3
    
    style C1 fill:#e1f5fe
    style C2 fill:#fff3e0
    style C3 fill:#ffcdd2
```

#### STM32 Protocol State Machine

The STM32 maintains a comprehensive protocol state machine that tracks the overall system readiness:

```mermaid
stateDiagram-v2
    [*] --> INIT
    
    INIT --> ESP32_READY : ESP32_STARTED received
    ESP32_READY --> WIFI_CONNECTING : WiFi connection initiated
    WIFI_CONNECTING --> WIFI_CONNECTED : WIFI_CONNECTED status
    WIFI_CONNECTING --> ERROR : WIFI_DISCONNECTED status
    
    WIFI_CONNECTED --> WEBSOCKET_CONNECTING : WebSocket initiated
    WEBSOCKET_CONNECTING --> WEBSOCKET_CONNECTED : WEBSOCKET_CONNECTED status
    WEBSOCKET_CONNECTING --> ERROR : Connection failed
    
    WEBSOCKET_CONNECTED --> GAME_READY : Game session setup
    GAME_READY --> GAME_ACTIVE : Players ready
    GAME_ACTIVE --> GAME_READY : Game ended
    GAME_READY --> WEBSOCKET_CONNECTED : Session timeout
    
    WIFI_CONNECTED --> ERROR : WiFi lost
    WEBSOCKET_CONNECTED --> ERROR : WebSocket lost
    GAME_READY --> ERROR : Connection error
    GAME_ACTIVE --> ERROR : Network failure
    
    ERROR --> INIT : Reset/Recovery
    ERROR --> WIFI_CONNECTING : WiFi retry
    ERROR --> WEBSOCKET_CONNECTING : WebSocket retry
    
    note right of ERROR
        Error state includes:
        - Connection timeouts
        - Network failures  
        - Protocol errors
        - System errors
    end note
```

**State Transition Logic:**

```c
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
```

#### ESP32 Multi-Layer State Management

The ESP32 manages multiple concurrent state machines:

**WiFi State Machine:**

```mermaid
stateDiagram-v2
    [*] --> WIFI_INIT
    WIFI_INIT --> WIFI_SCANNING : Start connection
    WIFI_SCANNING --> WIFI_CONNECTING : Network found
    WIFI_CONNECTING --> WIFI_CONNECTED : IP acquired
    WIFI_CONNECTING --> WIFI_RETRY : Connection failed
    WIFI_RETRY --> WIFI_CONNECTING : Retry attempt
    WIFI_RETRY --> WIFI_FAILED : Max retries exceeded
    WIFI_CONNECTED --> WIFI_DISCONNECTED : Connection lost
    WIFI_DISCONNECTED --> WIFI_RETRY : Auto reconnect
    WIFI_FAILED --> WIFI_INIT : Manual reset
    
    note right of WIFI_RETRY
        Exponential backoff:
        - Attempt 1: 1s delay
        - Attempt 2: 2s delay
        - Attempt 3: 4s delay
        - Max attempts: 5
    end note
```

**WebSocket State Machine:**

```mermaid
stateDiagram-v2
    [*] --> WS_INIT
    WS_INIT --> WS_CONNECTING : WiFi ready
    WS_CONNECTING --> WS_CONNECTED : Handshake complete
    WS_CONNECTING --> WS_FAILED : Connection failed
    WS_CONNECTED --> WS_DISCONNECTED : Connection lost
    WS_DISCONNECTED --> WS_CONNECTING : Auto reconnect
    WS_FAILED --> WS_INIT : Reset
    
    WS_CONNECTED --> WS_GAME_READY : Game session setup
    WS_GAME_READY --> WS_GAME_ACTIVE : Game started
    WS_GAME_ACTIVE --> WS_GAME_READY : Game ended
    WS_GAME_READY --> WS_CONNECTED : Session ended
```

#### State Synchronization Protocol

**Status Message Flow:**

```mermaid
sequenceDiagram
    participant STM32 as STM32 Protocol
    participant ESP32 as ESP32 Manager
    participant WiFi as WiFi Stack
    participant WS as WebSocket Client
    
    Note over STM32,WS: Initialization Sequence
    STM32->>ESP32: STM32_READY status
    ESP32->>STM32: ESP32_STARTED status
    STM32->>STM32: Transition to ESP32_READY
    
    Note over STM32,WS: WiFi Connection
    ESP32->>WiFi: Initialize connection
    WiFi->>ESP32: Connection progress
    ESP32->>STM32: WIFI_CONNECTING status
    STM32->>STM32: Transition to WIFI_CONNECTING
    WiFi->>ESP32: IP address acquired
    ESP32->>STM32: WIFI_CONNECTED status
    STM32->>STM32: Transition to WIFI_CONNECTED
    
    Note over STM32,WS: WebSocket Setup
    ESP32->>WS: Initialize WebSocket
    WS->>ESP32: Connection established
    ESP32->>STM32: WEBSOCKET_CONNECTED status
    STM32->>STM32: Transition to WEBSOCKET_CONNECTED
    
    Note over STM32,WS: Error Propagation
    WiFi-->>ESP32: Connection lost
    ESP32->>STM32: WIFI_DISCONNECTED status
    STM32->>STM32: Transition to ERROR state
```

#### Error State Management

**Error Detection and Classification:**

```mermaid
flowchart TD
    A[Error Detected] --> B{Error Source?}
    
    B -->|WiFi Layer| C[WiFi Error Classification]
    B -->|WebSocket Layer| D[WebSocket Error Classification]  
    B -->|Protocol Layer| E[Protocol Error Classification]
    B -->|Application Layer| F[Application Error Classification]
    
    C --> C1[Signal Loss: Retry]
    C --> C2[Authentication: Config Error]
    C --> C3[DHCP Failure: Network Issue]
    
    D --> D1[Server Unreachable: Retry]
    D --> D2[Handshake Failure: Protocol Issue]
    D --> D3[Timeout: Network Congestion]
    
    E --> E1[Checksum Error: Retransmit]
    E --> E2[Frame Error: Resync]
    E --> E3[Buffer Overflow: Flow Control]
    
    F --> F1[Game Session Error: Reset]
    F --> F2[User Request: Return to Menu]
    
    C1 --> G[Error Recovery Strategy]
    C2 --> H[Error Notification]
    C3 --> G
    D1 --> G
    D2 --> H
    D3 --> G
    E1 --> I[Local Recovery]
    E2 --> I
    E3 --> I
    F1 --> G
    F2 --> J[Graceful Shutdown]
    
    style G fill:#fff3e0
    style H fill:#ffcdd2
    style I fill:#e8f5e8
    style J fill:#e1f5fe
```

**Error Recovery State Machine:**

```mermaid
stateDiagram-v2
    [*] --> NORMAL_OPERATION
    
    NORMAL_OPERATION --> ERROR_DETECTED : Error occurs
    ERROR_DETECTED --> ERROR_ANALYSIS : Classify error
    
    ERROR_ANALYSIS --> IMMEDIATE_RETRY : Transient error
    ERROR_ANALYSIS --> DELAYED_RETRY : Temporary error
    ERROR_ANALYSIS --> USER_NOTIFICATION : Persistent error
    ERROR_ANALYSIS --> SYSTEM_RESET : Critical error
    
    IMMEDIATE_RETRY --> NORMAL_OPERATION : Success
    IMMEDIATE_RETRY --> DELAYED_RETRY : Failed quickly
    
    DELAYED_RETRY --> NORMAL_OPERATION : Success
    DELAYED_RETRY --> USER_NOTIFICATION : Max retries
    
    USER_NOTIFICATION --> MANUAL_RECOVERY : User action
    USER_NOTIFICATION --> TIMEOUT_RECOVERY : Auto timeout
    
    MANUAL_RECOVERY --> NORMAL_OPERATION : Recovery success
    TIMEOUT_RECOVERY --> SYSTEM_RESET : Give up
    
    SYSTEM_RESET --> [*] : Complete restart
```

#### State Persistence and Recovery

**State Backup Strategy:**

```c
typedef struct {
    ProtocolState current_state;
    ProtocolState previous_state;
    uint32_t state_entry_time;