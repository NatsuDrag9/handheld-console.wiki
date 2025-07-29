### Communication Protocol Specification - Implementation

This document details the implementation of the communication protocols used throughout the distributed system, including UART binary framing, WebSocket MessagePack encoding, and the translation mechanisms between different protocol layers.

#### UART Binary Protocol Implementation

**Message Structure Implementation:**

```c
// STM32 & ESP32 - Shared message structure
#pragma pack(push, 1)
typedef struct {
    uint8_t start_byte;     // 0xAA - Start delimiter
    uint8_t msg_type;       // Message type from enum
    uint8_t length;         // Data length (0-250)
    uint8_t data[250];      // Payload data
    uint8_t checksum;       // XOR checksum
    uint8_t end_byte;       // 0x55 - End delimiter
} uart_message_t;
#pragma pack(pop)

// Protocol constants
#define MSG_START_BYTE 0xAA
#define MSG_END_BYTE   0x55
#define MAX_PAYLOAD_SIZE 250
```

**Checksum Calculation Implementation:**

```c
// STM32 - Efficient XOR checksum calculation
uint8_t hardware_serial_calculate_checksum(const uart_message_t* msg) {
    uint8_t checksum = 0;
    const uint8_t* data = (const uint8_t*)msg;
    
    // Calculate for all bytes except checksum and end_byte (last 2 bytes)
    size_t total_length = sizeof(uart_message_t);
    for (size_t i = 0; i < total_length - 2; i++) {
        checksum ^= data[i];
    }
    
    return checksum;
}

// ESP32 - Matching checksum implementation
uint8_t calculate_checksum(const uart_message_t* msg) {
    uint8_t checksum = 0;
    const uint8_t* ptr = (const uint8_t*)msg;
    
    // Same algorithm ensures consistency
    for (size_t i = 0; i < sizeof(uart_message_t) - 2; i++) {
        checksum ^= ptr[i];
    }
    
    return checksum;
}
```

**Message Validation Implementation:**

```c
// STM32 - Comprehensive message validation
bool hardware_serial_validate_message(const uart_message_t* msg) {
    // Check start and end bytes
    if (msg->start_byte != MSG_START_BYTE || msg->end_byte != MSG_END_BYTE) {
        DEBUG_PRINTF(false, "Invalid delimiters: start=0x%02X, end=0x%02X\r\n",
            msg->start_byte, msg->end_byte);
        return false;
    }

    // Check message type range
    if (msg->msg_type < MSG_TYPE_DATA || msg->msg_type > MSG_TILE_SIZE_VALIDATION) {
        DEBUG_PRINTF(false, "Invalid message type: 0x%02X\r\n", msg->msg_type);
        return false;
    }

    // Check payload length
    if (msg->length > MAX_PAYLOAD_SIZE) {
        DEBUG_PRINTF(false, "Invalid message length: %d\r\n", msg->length);
        return false;
    }

    // Verify checksum
    uint8_t calculated_checksum = hardware_serial_calculate_checksum(msg);
    if (msg->checksum != calculated_checksum) {
        DEBUG_PRINTF(false, "Checksum mismatch: expected=0x%02X, calculated=0x%02X\r\n",
            msg->checksum, calculated_checksum);
        return false;
    }

    return true;
}
```

#### Message Type Implementations

**Game Data Message Implementation:**

```c
// STM32 & ESP32 - Game data structure
#pragma pack(push, 1)
typedef struct {
    char data_type[16];     // "player_move", "game_state", etc.
    char game_data[64];     // JSON string or custom format
    char metadata[32];      // Additional info like player_id, timestamp
    uint32_t sequence_num;  // For ordering/deduplication
} uart_game_data_t;
#pragma pack(pop)

// STM32 - Game data transmission
UART_Status protocol_send_game_data(const char* data_type, const char* game_data, const char* metadata) {
    uart_game_data_t payload;
    memset(&payload, 0, sizeof(payload));
    
    // Safe string copying with bounds checking
    strncpy(payload.data_type, data_type, sizeof(payload.data_type) - 1);
    payload.data_type[sizeof(payload.data_type) - 1] = '\0';
    
    strncpy(payload.game_data, game_data, sizeof(payload.game_data) - 1);
    payload.game_data[sizeof(payload.game_data) - 1] = '\0';
    
    if (metadata) {
        strncpy(payload.metadata, metadata, sizeof(payload.metadata) - 1);
        payload.metadata[sizeof(payload.metadata) - 1] = '\0';
    }
    
    // Add sequence number for message ordering
    static uint32_t sequence_counter = 0;
    payload.sequence_num =