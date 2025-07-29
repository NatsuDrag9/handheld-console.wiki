### Communication Network and Connection Management - Design

The Network and Connection Management subsystem handles all aspects of network connectivity, from initial WiFi association through WebSocket communication with game servers. This system ensures reliable, performant network communication while providing graceful degradation during network issues.

#### Network Architecture Overview

The network management system implements a layered approach to connectivity:

```mermaid
flowchart TD
    subgraph "Application Layer"
        A1[Game Data Requests]
        A2[Status Monitoring]
        A3[Error Handling]
    end
    
    subgraph "Connection Management Layer"
        B1[Connection Orchestrator]
        B2[Retry Logic]
        B3[Quality Monitoring]
    end
    
    subgraph "Protocol Layer"
        C1[WebSocket Client]
        C2[WiFi Manager]
        C3[TCP/IP Stack]
    end
    
    subgraph "Physical Layer"
        D1[WiFi Radio]
        D2[Network Infrastructure]
    end
    
    A1 --> B1
    A2 --> B1
    A3 --> B2
    
    B1 --> C1
    B2 --> C2
    B3 --> C1
    
    C1 --> C3
    C2 --> C3
    C3 --> D1
    D1 --> D2
    
    style B1 fill:#e1f5fe
    style C2 fill:#fff3e0
    style D2 fill:#f3e5f5
```

#### WiFi Connection Management

**WiFi State Machine with Retry Logic:**

```mermaid
stateDiagram-v2
    [*] --> WIFI_INIT
    
    WIFI_INIT --> WIFI_SCAN : Start connection
    WIFI_SCAN --> WIFI_FOUND : Network discovered
    WIFI_SCAN --> WIFI_NOT_FOUND : Scan timeout
    
    WIFI_FOUND --> WIFI_CONNECTING : Begin association
    WIFI_CONNECTING --> WIFI_AUTHENTICATING : Association success
    WIFI_CONNECTING --> WIFI_RETRY : Association failed
    
    WIFI_AUTHENTICATING --> WIFI_DHCP : Authentication success
    WIFI_AUTHENTICATING --> WIFI_AUTH_FAILED : Authentication failed
    
    WIFI_DHCP --> WIFI_CONNECTED : IP address acquired
    WIFI_DHCP --> WIFI_DHCP_FAILED : DHCP timeout
    
    WIFI_CONNECTED --> WIFI_MONITORING : Connection established
    WIFI_MONITORING --> WIFI_DISCONNECTED : Connection lost
    WIFI_MONITORING --> WIFI_CONNECTED : Connection stable
    
    WIFI_NOT_FOUND --> WIFI_RETRY : Retry scan
    WIFI_RETRY --> WIFI_SCAN : Backoff complete
    WIFI_RETRY --> WIFI_FAILED : Max retries exceeded
    
    WIFI_AUTH_FAILED --> WIFI_CONFIG_ERROR : Credential issue
    WIFI_DHCP_FAILED --> WIFI_RETRY : Network issue
    
    WIFI_DISCONNECTED --> WIFI_RECONNECT : Auto reconnection
    WIFI_RECONNECT --> WIFI_CONNECTING : Attempt reconnection
    WIFI_RECONNECT --> WIFI_FAILED : Reconnection failed
    
    WIFI_FAILED --> WIFI_INIT : Manual reset
    WIFI_CONFIG_ERROR --> WIFI_INIT : Configuration update
    
    note right of WIFI_RETRY
        Exponential Backoff:
        - Attempt 1: 1 second
        - Attempt 2: 2 seconds  
        - Attempt 3: 4 seconds
        - Attempt 4: 8 seconds
        - Attempt 5: 16 seconds
        - Max: 5 attempts
    end note
```

**WiFi Quality Monitoring:**

```mermaid
flowchart TD
    A[WiFi Connection Active] --> B[Monitor Signal Strength]
    B --> C[Monitor Connection Stability]
    C --> D[Monitor Data Rate]
    D --> E[Calculate Quality Score]
    
    E --> F{Quality Score?}
    F -->|> 80%| G[Excellent Connection]
    F -->|60-80%| H[Good Connection]
    F -->|40-60%| I[Fair Connection]
    F -->|20-40%| J[Poor Connection]
    F -->|< 20%| K[Critical Connection]
    
    G --> L[Normal Operation]
    H --> L
    I --> M[Enable Adaptive Mode]
    J --> N[Reduce Data Rate]
    K --> O[Prepare for Disconnection]
    
    M --> P[Adjust Timeouts]
    N --> Q[Buffer More Data]
    O --> R[Preemptive Error Handling]
    
    style G fill:#e8f5e8
    style H fill:#e8f5e8
    style I fill:#fff3e0
    style J fill:#ffcdd2
    style K fill:#ffcdd2
```

#### WebSocket Connection Management

**WebSocket Lifecycle Management:**

```mermaid
sequenceDiagram
    participant App as Application
    participant WSMgr as WebSocket Manager
    participant WSClient as WebSocket Client
    participant Server as Game Server
    
    Note over App,Server: Connection Establishment
    App->>WSMgr: Request connection
    WSMgr->>WSClient: Initialize client
    WSClient->>Server: WebSocket handshake
    Server->>WSClient: Handshake response
    WSClient->>WSMgr: Connection established
    WSMgr->>App: Ready for communication
    
    Note over App,Server: Normal Operation
    App->>WSMgr: Send game data
    WSMgr->>WSClient: Queue message
    WSClient->>Server: MessagePack data
    Server->>WSClient: Response data
    WSClient->>WSMgr: Parsed response
    WSMgr->>App: Deliver message
    
    Note over App,Server: Connection Monitoring
    WSMgr->>WSClient: Send heartbeat
    WSClient->>Server: Ping message
    Server->>WSClient: Pong response
    WSClient->>WSMgr: Connection healthy
    
    Note over App,Server: Error Recovery
    Server-->>WSClient: Connection lost
    WSClient->>WSMgr: Connection error
    WSMgr->>WSMgr: Initiate reconnection
    WSMgr->>WSClient: Reconnect attempt
    WSClient->>Server: New connection
    Server->>WSClient: Reconnection success
    WSClient->>WSMgr: Connection restored
    WSMgr->>App: Service resumed
```

**WebSocket Error Classification:**

```mermaid
flowchart TD
    A[WebSocket Error] --> B{Error Type?}
    
    B -->|Connection Refused| C[Server Unavailable]
    B -->|Timeout| D[Network Congestion]
    B -->|Authentication Failed| E[Credential Issue]
    B -->|Protocol Error| F[Version Mismatch]
    B -->|Unexpected Closure| G[Connection Lost]
    
    C --> H[Exponential Backoff Retry]
    D --> I[Adaptive Timeout Adjustment]
    E --> J[Request New Credentials]
    F --> K[Protocol Negotiation]
    G --> L[Immediate Reconnection]
    
    H --> M[Schedule Retry]
    I --> N[Increase Timeout Values]
    J --> O[Notify Configuration Error]
    K --> P[Fallback Protocol]
    L --> Q[Resume Connection]
    
    style C fill:#ffcdd2
    style E fill:#ffcdd2
    style F fill:#fff3e0
    style G fill:#fff3e0
```

#### Connection Orchestration

**Multi-Layer Connection Coordination:**

```mermaid
stateDiagram-v2
    [*] --> DISCONNECTED
    
    DISCONNECTED --> WIFI_INIT : Start connection
    WIFI_INIT --> WIFI_CONNECTING : WiFi manager active
    WIFI_CONNECTING --> WIFI_READY : WiFi connected
    WIFI_CONNECTING --> CONNECTION_FAILED : WiFi failed
    
    WIFI_READY --> WS_INIT : WiFi stable
    WS_INIT --> WS_CONNECTING : WebSocket connecting
    WS_CONNECTING --> FULLY_CONNECTED : WebSocket ready
    WS_CONNECTING --> WS_FAILED : WebSocket failed
    
    FULLY_CONNECTED --> GAME_READY : All systems ready
    GAME_READY --> GAME_ACTIVE : Game session started
    GAME_ACTIVE --> GAME_READY : Game session ended
    
    GAME_ACTIVE --> CONNECTION_DEGRADED : Quality issues
    CONNECTION_DEGRADED --> GAME_ACTIVE : Quality restored
    CONNECTION_DEGRADED --> CONNECTION_FAILED : Quality critical
    
    WS_FAILED --> WIFI_READY : Retry WebSocket
    CONNECTION_FAILED --> DISCONNECTED : Complete failure
    FULLY_CONNECTED --> WIFI_READY : WebSocket lost
    WIFI_READY --> WIFI_CONNECTING : WiFi lost
    
    note right of CONNECTION_DEGRADED
        Degraded mode:
        - Reduce update frequency
        - Buffer critical data
        - Warn user of issues
        - Prepare for disconnection
    end note
```

#### Adaptive Network Behavior

**Quality-Based Adaptation:**

```c
typedef struct {
    int signal_strength_dbm;     // WiFi signal strength
    uint32_t latency_ms;         // Round-trip time
    uint32_t packet_loss_pct;    // Packet loss percentage
    uint32_t throughput_kbps;    // Current throughput
    uint8_t connection_score;    // Overall quality (0-100)
} NetworkQualityMetrics;

typedef struct {
    uint32_t heartbeat_interval; // Heartbeat frequency
    uint32_t message_timeout;    // Message timeout values
    uint32_t retry_count;        // Number of retries
    uint32_t buffer_size;        // Send buffer size
    bool compression_enabled;    // Data compression
} AdaptiveSettings;
```

**Adaptive Algorithm:**

```mermaid
flowchart TD
    A[Measure Network Quality] --> B[Calculate Quality Score]
    B --> C{Quality Score?}
    
    C -->|90-100| D[Optimal Settings]
    C -->|70-89| E[Standard Settings]
    C -->|50-69| F[Conservative Settings]
    C -->|30-49| G[Degraded Settings]
    C -->|< 30| H[Minimal Settings]
    
    D --> D1[Fast heartbeat: 10s<br/>Short timeout: 5s<br/>Low retry: 2x<br/>Small buffer<br/>No compression]
    
    E --> E1[Normal heartbeat: 30s<br/>Standard timeout: 10s<br/>Normal retry: 3x<br/>Medium buffer<br/>Optional compression]
    
    F --> F1[Slow heartbeat: 60s<br/>Long timeout: 20s<br/>More retry: 5x<br/>Large buffer<br/>Enable compression]
    
    G --> G1[Very slow heartbeat: 120s<br/>Very long timeout: 30s<br/>Max retry: 8x<br/>Max buffer<br/>Force compression]
    
    H --> H1[Minimal heartbeat: 300s<br/>Extended timeout: 60s<br/>Max retry: 10x<br/>Max buffer<br/>Aggressive compression]
    
    style D1 fill:#e8f5e8
    style E1 fill:#e8f5e8
    style F1 fill:#fff3e0
    style G1 fill:#ffcdd2
    style H1 fill:#ffcdd2
```

#### Connection Security and Validation

**Connection Validation Pipeline:**

```mermaid
flowchart TD
    A[Connection Established] --> B[Validate SSL/TLS]
    B --> C[Verify Server Certificate]
    C --> D[Check Protocol Version]
    D --> E[Authenticate Client]
    E --> F[Negotiate Capabilities]
    F --> G[Establish Session]
    
    B --> B1{SSL Valid?}
    B1 -->|No| H[Security Error]
    B1 -->|Yes| C
    
    C --> C1{Cert Valid?}
    C1 -->|No| I[Certificate Error]
    C1 -->|Yes| D
    
    D --> D1{Version OK?}
    D1 -->|No| J[Protocol Error]
    D1 -->|Yes| E
    
    E --> E1{Auth OK?}
    E1 -->|No| K[Authentication Error]
    E1 -->|Yes| F
    
    G --> L[Ready for Game Data]
    
    H --> M[Abort Connection]
    I --> M
    J --> N[Try Legacy Protocol]
    K --> O[Request New Credentials]
    
    style L fill:#e8f5e8
    style M fill:#ffcdd2
    style N fill:#fff3e0
    style O fill:#fff3e0
```

#### Performance Optimization

**Connection Pooling and Reuse:**

```c
typedef struct {
    esp_websocket_client_handle_t client;
    char server_url[128];
    uint32_t last_used_time;
    bool is_active;
    uint32_t message_count;
    NetworkQualityMetrics quality;
} ConnectionContext;

#define MAX_CONNECTIONS 3
static ConnectionContext connection_pool[MAX_CONNECTIONS];
```

**Message Prioritization:**

```mermaid
flowchart TD
    A[Outgoing Message] --> B{Message Type?}
    
    B -->|Critical Control| C[Priority Queue 1<br/>Immediate Send]
    B -->|Game Data| D[Priority Queue 2<br/>Batch Send]
    B -->|Chat/Status| E[Priority Queue 3<br/>Best Effort]
    B -->|Heartbeat| F[Priority Queue 4<br/>Background]
    
    C --> G[Immediate Transmission]
    D --> H[Batch with Similar Messages]
    E --> I[Send When Bandwidth Available]
    F --> J[Send During Idle Periods]
    
    G --> K[Monitor ACK]
    H --> L[Optimize for Throughput]
    I --> M[Optimize for Efficiency]
    J --> N[Minimize Network Usage]
    
    style C fill:#ffcdd2
    style D fill:#e8f5e8
    style E fill:#fff3e0
    style F fill:#f5f5f5
```

#### Debugging and Monitoring

**Connection Analytics:**

```c
typedef struct {
    uint32_t connections_attempted;
    uint32_t connections_successful;
    uint32_t connections_failed;
    uint32_t reconnections_count;
    uint32_t total_uptime_ms;
    uint32_t total_downtime_ms;
    uint32_t messages_sent;
    uint32_t messages_received;
    uint32_t bytes_transmitted;
    uint32_t bytes_received;
    NetworkQualityMetrics avg_quality;
} ConnectionStatistics;
```

**Real-time Monitoring Dashboard:**

```mermaid
flowchart LR
    A[Connection Monitor] --> B[WiFi Status<br/>Signal: -45dBm<br/>Quality: 95%]
    A --> C[WebSocket Status<br/>Connected: Yes<br/>Latency: 15ms]
    A --> D[Data Flow<br/>Sent: 1.2KB/s<br/>Received: 0.8KB/s]
    A --> E[Error Counts<br/>Retries: 2<br/>Timeouts: 0]
    
    style B fill:#e8f5e8
    style C fill:#e8f5e8
    style D fill:#e1f5fe
    style E fill:#fff3e0
```

This comprehensive network and connection management system ensures reliable, efficient communication while adapting to varying network conditions and providing robust error recovery mechanisms essential for real-time multiplayer gaming.