## Driver Abstraction Layer Implementation

This page describes the implementation for each of the modules mentioned in [Driver Abstraction Layer](Driver-Abstraction-Layer.md):

- [Display Module](#display-driver-implementation)
- [Joystick Module](#joystick-driver-implementation)
- [Push Button Module](#push-button-driver-with-d-pad-implementation)
- [UART Module](#uart-driver-implementation)
- [Audio Module](#audio-driver-implementation)

### Display Driver Implementation

The implementation of the unified API design discussed in [Display Driver](Driver-Abstraction-Layer-Design#display-driver) is explained here. The driver leverages existing third-party code (Afiskon's SSD1306 and ILI9341 drivers) while adding abstraction and performance optimizations appropriate for the handheld game console application.

#### Header Interface

The public interface defines the common functions for both display types:

```c
// Display driver interface
void display_init(void);
void display_clear(void);
void display_update(void);
void display_set_cursor(coord_t x, coord_t y);
void display_write_string(char* str, FontDef font, DisplayColor color);
void display_draw_pixel(coord_t x, coord_t y, DisplayColor color);
// ...plus other basic drawing functions
```

#### Adapter Pattern Implementation

The driver uses simple conditional compilation to route calls to the appropriate third-party driver:

```c
void display_init(void) {
#ifdef DISPLAY_MODULE_OLED
    ssd1306_Init();
#elif DISPLAY_MODULE_LCD
    ILI9341_Init();
    reset_dirty_region();
#endif
}

void display_clear(void) {
#ifdef DISPLAY_MODULE_OLED
    ssd1306_Fill(Black);
    ssd1306_UpdateScreen();
#elif DISPLAY_MODULE_LCD
    ILI9341_FillScreen(ILI9341_BLACK);
    reset_dirty_region();
#endif
}
```

#### Key Improvements to Third-Party Code

Two main optimizations were added to the existing third-party code:

1. **Added DMA Support for LCD**: Modified the original polling-based SPI transfers to use DMA:

```c
// Original code by Afiskon used polling:
static void ILI9341_WriteData(uint8_t* buff, size_t buff_size) {
    HAL_GPIO_WritePin(ILI9341_DC_GPIO_Port, ILI9341_DC_Pin, GPIO_PIN_SET);
    // split data in small chunks because HAL can't send more then 64K at once
    while(buff_size > 0) {
        uint16_t chunk_size = buff_size > 32768 ? 32768 : buff_size;
        HAL_SPI_Transmit(&ILI9341_SPI_PORT, buff, chunk_size, HAL_MAX_DELAY);
        buff += chunk_size;
        buff_size -= chunk_size;
    }
}

// My modified version uses DMA:
static void ILI9341_WriteData(uint8_t* buff, size_t buff_size) {
    HAL_GPIO_WritePin(ILI9341_DC_GPIO_Port, ILI9341_DC_Pin, GPIO_PIN_SET);
    HAL_GPIO_WritePin(ILI9341_CS_GPIO_Port, ILI9341_CS_Pin, GPIO_PIN_RESET);

    while (buff_size > 0) {
        uint16_t chunk_size = buff_size > 32768 ? 32768 : buff_size;
        ili9341_dma_done = false;
        HAL_SPI_Transmit_DMA(&ILI9341_SPI_PORT, buff, chunk_size);
        while (!ili9341_dma_done);
        buff += chunk_size;
        buff_size -= chunk_size;
    }
}
```

2. **Added Dirty Rectangle Tracking**: Implemented basic region tracking for LCD updates:

```c
// Dirty rectangle tracking variables
static bool dirty_flag = false;
static coord_t dirty_min_x = DISPLAY_WIDTH;
static coord_t dirty_min_y = DISPLAY_HEIGHT;
static coord_t dirty_max_x = 0;
static coord_t dirty_max_y = 0;

// Update function for tracking changed regions
static void update_dirty_region(coord_t x1, coord_t y1, coord_t x2, coord_t y2) {
    // Ensure coordinates are in ascending order
    if (x2 < x1) { coord_t temp = x1; x1 = x2; x2 = temp; }
    if (y2 < y1) { coord_t temp = y1; y1 = y2; y2 = temp; }

    // Update the dirty region bounds
    if (x1 < dirty_min_x) dirty_min_x = x1;
    if (y1 < dirty_min_y) dirty_min_y = y1;
    if (x2 > dirty_max_x) dirty_max_x = x2;
    if (y2 > dirty_max_y) dirty_max_y = y2;

    dirty_flag = true;
}
```

#### Simple Display Type Abstraction

The implementation uses basic type adaptation for different display sizes:

```c
#if defined(DISPLAY_MODULE_OLED)
#define DISPLAY_WIDTH    SSD1306_WIDTH
#define DISPLAY_HEIGHT   SSD1306_HEIGHT
typedef uint8_t coord_t;  // Small display uses 8-bit coordinates
#elif defined(DISPLAY_MODULE_LCD)
#define DISPLAY_WIDTH    ILI9341_WIDTH
#define DISPLAY_HEIGHT   ILI9341_HEIGHT
typedef uint16_t coord_t;  // Larger display needs 16-bit coordinates
#endif
```

#### Color Mapping

A simple enumeration maps the two-color system to display-specific formats:

```c
// Display colors
typedef enum {
    DISPLAY_BLACK = 0x00,
    DISPLAY_WHITE = 0x01
} DisplayColor;

#ifdef DISPLAY_MODULE_OLED
// Translate DisplayColor to SSD1306_COLOR
static SSD1306_COLOR translate_color(DisplayColor color) {
    return (color == DISPLAY_BLACK) ? Black : White;
}
#endif

#ifdef DISPLAY_MODULE_LCD
// In implementation functions
uint16_t ili_color = (color == DISPLAY_BLACK) ? ILI9341_BLACK : ILI9341_WHITE;
uint16_t bg_color = (color == DISPLAY_BLACK) ? ILI9341_WHITE : ILI9341_BLACK;
#endif
```

### Joystick Driver Implementation

The implementation of the [Joystick Driver](Driver-Abstraction-Layer-Design#joystick driver) is discussed here.

#### Driver Interface

```c
// Joystick driver hardware interface
void joystick_driver_init(void);
void joystick_driver_start_conversion(void);
uint8_t joystick_driver_read_button(void);
void joystick_driver_get_adc_values(uint16_t* x, uint16_t* y);

// Callback wrappers around HAL timer and ADC callabcks
void joystick_driver_tim_callback(TIM_HandleTypeDef *htim);
void joystick_driver_adc_callback(ADC_HandleTypeDef* hadc);
```

#### Joystick Input Data Structures

The driver defines structured types and constants to standardize input handling:

```c
/* Joystick status structure */
typedef struct {
    uint8_t direction;  // Current joystick direction
    uint8_t is_new;     // Flag for new input (debounced)
    uint8_t button;     // Button state
} JoystickStatus;

// X and Y axis thresholds
#define X_POS_THRES_LOW  1800  // Threshold for joystick left hold
#define X_POS_THRES_HIGH 2500  // Threshold for joystick right hold
#define Y_POS_THRES_LOW  1800  // Threshold for joystick bottom hold
#define Y_POS_THRES_HIGH 2500  // Threshold for joystick up hold

// X and Y direction indicators
#define X_DIR_LEFT    -1
#define X_DIR_RIGHT    1
#define X_DIR_CENTER   0
#define Y_DIR_UP       1
#define Y_DIR_DOWN    -1
#define Y_DIR_CENTER   0

// Joystick direction mapping
#define JS_DIR_LEFT_UP     1
#define JS_DIR_LEFT_DOWN   2
#define JS_DIR_LEFT        3
#define JS_DIR_RIGHT_UP    4
#define JS_DIR_RIGHT_DOWN  5
#define JS_DIR_RIGHT       6
#define JS_DIR_UP          7
#define JS_DIR_DOWN        8
#define JS_DIR_CENTERED    0
```

#### DMA-Based ADC Implementation

The driver uses Direct Memory Access (DMA) to efficiently capture analog values:

```c
// Private variables for hardware interaction
static volatile uint16_t adc_buf[2];  // Buffer to store X and Y values
static volatile uint8_t conversion_complete = 0;

void joystick_driver_start_conversion(void) {
    if(HAL_ADC_Start_DMA(&hadc1, (uint32_t*)adc_buf, 2) != HAL_OK) {
        Error_Handler();
    }
}

void joystick_driver_get_adc_values(uint16_t* x, uint16_t* y) {
    *x = adc_buf[1];  // X axis reading
    *y = adc_buf[0];  // Y axis reading
}
```

#### Direction Calculation

The raw ADC values are converted to directions using thresholds and mapping:

```c
// Simplified pseudocode based on implementation
void joystick_get_direction(void) {
    uint16_t x_val, y_val;
    joystick_driver_get_adc_values(&x_val, &y_val);

    // Determine X direction
    int8_t x_dir;
    if (x_val < X_POS_THRES_LOW) {
        x_dir = X_DIR_LEFT;
    } else if (x_val > X_POS_THRES_HIGH) {
        x_dir = X_DIR_RIGHT;
    } else {
        x_dir = X_DIR_CENTER;
    }

    // Determine Y direction
    int8_t y_dir;
    if (y_val < Y_POS_THRES_LOW) {
        y_dir = Y_DIR_DOWN;
    } else if (y_val > Y_POS_THRES_HIGH) {
        y_dir = Y_DIR_UP;
    } else {
        y_dir = Y_DIR_CENTER;
    }

    // Map to composite direction
    uint8_t direction = JS_DIR_CENTERED;
    if (x_dir == X_DIR_LEFT && y_dir == Y_DIR_UP) {
        direction = JS_DIR_LEFT_UP;
    } else if (x_dir == X_DIR_LEFT && y_dir == Y_DIR_DOWN) {
        direction = JS_DIR_LEFT_DOWN;
    }
    // Additional direction mappings...

    // Update status structure
    joystick_status.direction = direction;
    joystick_status.is_new = 1;
}
```

#### Timer-Triggered Sampling

To maintain consistent sampling without [blocking the main loop](Driver-Abstraction-Layer-Challenges#main-loop-sampling-limitations), the implementation uses a timer:

```c
void joystick_driver_tim_callback(TIM_HandleTypeDef *htim) {
    if (htim->Instance == TIM6 && conversion_complete) {
        conversion_complete = 0;
        joystick_driver_start_conversion();
    }
}

void joystick_driver_adc_callback(ADC_HandleTypeDef* hadc) {
    if(hadc->Instance == ADC1) {
        conversion_complete = 1;
        HAL_ADC_Stop_DMA(&hadc1);
    }
}
```

#### Initialization Sequence

The initialization configures both the ADC/DMA system and the timing mechanism:

```c
void joystick_driver_init(void) {
    // Start initial ADC conversion
    joystick_driver_start_conversion();

    // Start timers for sampling and debouncing
    if(HAL_TIM_Base_Start_IT(&htim6) != HAL_OK) {
        Error_Handler();
    }

    if(HAL_TIM_Base_Start_IT(&htim4) != HAL_OK) {
        Error_Handler();
    }
}
```

#### Button Reading Implementation

The button is read through direct GPIO access:

```c
uint8_t joystick_driver_read_button(void) {
    return !HAL_GPIO_ReadPin(JS_Button_GPIO_Port, JS_Button_Pin);
}
```

#### Testing Support

The implementation includes conditional compilation for testing:

```c
#ifndef UNITY_TEST
// Hardware-specific implementation
#else
// Test mock implementation
#endif
```

#### ADC Configuration

The ADC is configured with these key settings:

- **Dual Channel**: Captures both X and Y axes
- **Scan Conversion Mode**: Automatically scans both channels in sequence
- **DMA Continuous Requests**: Transfers data without CPU intervention
- **12-bit Resolution**: Provides precision for accurate direction detection

#### Timer Configuration

The sampling timer is configured to trigger at optimal intervals:

- **Frequency**: 100 Hz (10 ms period)
- **Clock Source**: APB1 (96 MHz)
- **Prescaler**: 96 (reduces clock to 1 MHz)
- **Counter Period**: 10,000 (creates 10 ms timing)

This implementation provides an efficient, non-blocking method to sample joystick input at a rate that balances responsiveness with system performance.

### Push Button Driver with D-Pad Implementation

The [Push Button Driver](Driver-Abstraction-Layer-Design#push-button-and-d-pad-driver-design) module implements two different input handling approaches: polling with debouncing for push buttons, and interrupt-driven for D-pad directional input.

#### Driver Interface

The driver layer provides simple hardware access functions:

```c
// Push button and D-pad hardware interface
uint8_t PB_Driver_ReadPin1(void);
uint8_t PB_Driver_ReadPin2(void);
uint8_t read_dpad_pin_left(void);
uint8_t read_dpad_pin_right(void);
uint8_t read_dpad_pin_up(void);
uint8_t read_dpad_pin_down(void);
uint32_t PB_Driver_GetTick(void);
```

#### Push Button Implementation

The driver provides a thin wrapper around the HAL GPIO functions:

```c
uint8_t PB_Driver_ReadPin1(void) {
    return (HAL_GPIO_ReadPin(PB_GPIO_Port, PB_1_Pin) == GPIO_PIN_SET) ? 1 : 0;
}

uint8_t PB_Driver_ReadPin2(void) {
    return (HAL_GPIO_ReadPin(PB_GPIO_Port, PB_2_Pin) == GPIO_PIN_SET) ? 1 : 0;
}

uint32_t PB_Driver_GetTick(void) {
    return HAL_GetTick();
}
```

These functions are then used by the button interface layer to implement debouncing and state tracking.

#### D-Pad Interrupt-Driven Implementation

The D-pad uses external GPIO interrupt for efficient detection:

```c
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin) {
    // Check if this is a D-pad button
    if(GPIO_Pin == D_PAD_Pin_Up ||
       GPIO_Pin == D_PAD_Pin_Down ||
       GPIO_Pin == D_PAD_Pin_Left ||
       GPIO_Pin == D_PAD_Pin_Right) {

        // Update D-pad status only when a button is pressed
        update_d_pad_status();
    }
}
```

The driver provides raw pin reading for each D-pad direction:

```c
uint8_t read_dpad_pin_left(void) {
    return (HAL_GPIO_ReadPin(D_PAD_GPIO_Port_2, D_PAD_Pin_Left) == GPIO_PIN_SET) ? 1 : 0;
}

uint8_t read_dpad_pin_right(void) {
    return (HAL_GPIO_ReadPin(D_PAD_GPIO_Port_1, D_PAD_Pin_Right) == GPIO_PIN_SET) ? 1 : 0;
}

uint8_t read_dpad_pin_up(void) {
    return (HAL_GPIO_ReadPin(D_PAD_GPIO_Port_1, D_PAD_Pin_Up) == GPIO_PIN_SET) ? 1 : 0;
}

uint8_t read_dpad_pin_down(void) {
    return (HAL_GPIO_ReadPin(D_PAD_GPIO_Port_1, D_PAD_Pin_Down) == GPIO_PIN_SET) ? 1 : 0;
}
```

D-pad state is updated by the interrupt callback and accessed through getter functions.

#### Test Support Implementation

The driver is designed for testability through conditional compilation:

```c
#ifndef UNITY_TEST
// Standard hardware implementations
#else
// Test implementations that can be mocked
static uint8_t mock_pin1_state = 0;
static uint8_t mock_pin2_state = 0;
static uint32_t mock_system_time = 0;

uint8_t PB_Driver_ReadPin1(void) {
    return mock_pin1_state;
}

uint8_t PB_Driver_ReadPin2(void) {
    return mock_pin2_state;
}

uint32_t PB_Driver_GetTick(void) {
    return mock_system_time;
}

// Test control functions
void test_set_pin1(uint8_t state) {
    mock_pin1_state = state;
}

void test_set_pin2(uint8_t state) {
    mock_pin2_state = state;
}

void test_set_time(uint32_t time) {
    mock_system_time = time;
}
#endif
```

<!-- This implementation provides:

1. **Hardware Abstraction**: Clean separation between hardware-specific code and application logic
2. **Different Input Strategies**: Polling for push buttons and interrupts for D-pad
3. **Efficient Processing**: Minimal CPU usage for D-pad through interrupt-driven approach
4. **Testability**: Mockable interfaces for unit testing -->

### UART Driver Implementation

The [UART Driver](Driver-Abstraction-Layer-Design#uart-driver-design) implements a comprehensive abstraction over the STM32 HAL UART functionality, providing clean interfaces for both blocking and interrupt-driven serial communication.

#### Driver Interface

The driver exposes a clear API through its header file:

```c
/* Function Prototypes */
UART_Status UART_Init(void);
UART_Status UART_SendByte(UART_Port port, uint8_t data);
UART_Status UART_SendBuffer(UART_Port port, uint8_t *pData, uint16_t size, uint32_t timeout);
UART_Status UART_SendString(UART_Port port, const char *str, uint32_t timeout);
UART_Status UART_ReceiveByte(UART_Port port, uint8_t *pData, uint32_t timeout);
UART_Status UART_ReceiveBuffer(UART_Port port, uint8_t *pData, uint16_t size, uint32_t timeout);
bool UART_IsDataAvailable(UART_Port port);
UART_Status UART_FlushRxBuffer(UART_Port port);
UART_Status UART_EnableRxInterrupt(UART_Port port);
UART_Status UART_DisableRxInterrupt(UART_Port port);
UART_Status UART_RegisterRxCallback(UART_Port port, void (*callback)(uint8_t));
```

#### Status and Port Enumerations

```c
/* UART Status Codes */
typedef enum {
    UART_OK = 0,
    UART_ERROR,
    UART_BUSY,
    UART_TIMEOUT
} UART_Status;

/* UART Port Selection */
typedef enum {
    UART_PORT_2 = 2,  // For ESP32 communication
    UART_PORT_3 = 3   // ST-Link Virtual COM port (reserved)
} UART_Port;
```

#### HAL Handle Management

The implementation maps logical port numbers to HAL handles:

```c
/* Helper function to get HAL UART handle based on port */
static UART_HandleTypeDef* UART_GetHandle(UART_Port port) {
    switch (port) {
        case UART_PORT_2:
            return &huart2;
        case UART_PORT_3:
            return &huart3;
        default:
            return NULL;
    }
}
```

#### Data Transmission Functions

The driver provides several options for sending data:

```c
/* Send a single byte */
UART_Status UART_SendByte(UART_Port port, uint8_t data) {
    UART_HandleTypeDef *huart = UART_GetHandle(port);

    if (huart == NULL) {
        return UART_ERROR;
    }

    if (HAL_UART_Transmit(huart, &data, 1, 100) != HAL_OK) {
        return UART_ERROR;
    }

    return UART_OK;
}

/* Send a buffer of data */
UART_Status UART_SendBuffer(UART_Port port, uint8_t *pData, uint16_t size, uint32_t timeout) {
    UART_HandleTypeDef *huart = UART_GetHandle(port);

    if (huart == NULL || pData == NULL || size == 0) {
        return UART_ERROR;
    }

    HAL_StatusTypeDef status = HAL_UART_Transmit(huart, pData, size, timeout);

    switch (status) {
        case HAL_OK:
            return UART_OK;
        case HAL_BUSY:
            return UART_BUSY;
        case HAL_TIMEOUT:
            return UART_TIMEOUT;
        default:
            return UART_ERROR;
    }
}

/* Send a null-terminated string */
UART_Status UART_SendString(UART_Port port, const char *str, uint32_t timeout) {
    if (str == NULL) {
        return UART_ERROR;
    }

    uint16_t length = strlen(str);
    return UART_SendBuffer(port, (uint8_t*)str, length, timeout);
}
```

#### Data Reception Functions

Both blocking and non-blocking reception methods are supported:

```c
/* Receive a single byte (blocking) */
UART_Status UART_ReceiveByte(UART_Port port, uint8_t *pData, uint32_t timeout) {
    UART_HandleTypeDef *huart = UART_GetHandle(port);

    if (huart == NULL || pData == NULL) {
        return UART_ERROR;
    }

    HAL_StatusTypeDef status = HAL_UART_Receive(huart, pData, 1, timeout);

    switch (status) {
        case HAL_OK:
            return UART_OK;
        case HAL_BUSY:
            return UART_BUSY;
        case HAL_TIMEOUT:
            return UART_TIMEOUT;
        default:
            return UART_ERROR;
    }
}

/* Check if data is available to read */
bool UART_IsDataAvailable(UART_Port port) {
    UART_HandleTypeDef *huart = UART_GetHandle(port);

    if (huart == NULL) {
        return false;
    }

    /* Check if RX register has data (RXNE flag is set) */
    if (port == UART_PORT_2) {
        return (USART2->SR & USART_SR_RXNE) != 0;
    } else if (port == UART_PORT_3) {
        return (USART3->SR & USART_SR_RXNE) != 0;
    }

    return false;
}
```

#### Interrupt-Driven Reception

The implementation includes support for interrupt-driven reception with callbacks:

```c
/* Private variables */
static void (*uart2_rx_callback)(uint8_t) = NULL;
static void (*uart3_rx_callback)(uint8_t) = NULL;
static uint8_t uart2_rx_buffer[1];
static uint8_t uart3_rx_buffer[1];

/* Enable UART receive interrupt */
UART_Status UART_EnableRxInterrupt(UART_Port port) {
    UART_HandleTypeDef *huart = UART_GetHandle(port);

    if (huart == NULL) {
        return UART_ERROR;
    }

    /* Start receiving in interrupt mode (1 byte at a time) */
    if (port == UART_PORT_2) {
        if (HAL_UART_Receive_IT(huart, uart2_rx_buffer, 1) != HAL_OK) {
            return UART_ERROR;
        }
    } else if (port == UART_PORT_3) {
        if (HAL_UART_Receive_IT(huart, uart3_rx_buffer, 1) != HAL_OK) {
            return UART_ERROR;
        }
    }

    return UART_OK;
}

/* Register callback function for UART receive */
UART_Status UART_RegisterRxCallback(UART_Port port, void (*callback)(uint8_t)) {
    if (port == UART_PORT_2) {
        uart2_rx_callback = callback;
    } else if (port == UART_PORT_3) {
        uart3_rx_callback = callback;
    } else {
        return UART_ERROR;
    }

    return UART_OK;
}
```

#### Interrupt Callback Implementation

The driver implements HAL callback functions to handle received data:

```c
/* HAL UART Rx Complete callback - implement in this file to automatically restart reception */
void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart) {
    /* Check which UART triggered the callback */
    if (huart->Instance == USART2) {
        /* Call user callback if registered */
        if (uart2_rx_callback != NULL) {
            uart2_rx_callback(uart2_rx_buffer[0]);
        }

        /* Restart reception in IT mode */
        HAL_UART_Receive_IT(huart, uart2_rx_buffer, 1);
    }
    else if (huart->Instance == USART3) {
        /* Call user callback if registered */
        if (uart3_rx_callback != NULL) {
            uart3_rx_callback(uart3_rx_buffer[0]);
        }

        /* Restart reception in IT mode */
        HAL_UART_Receive_IT(huart, uart3_rx_buffer, 1);
    }
}
```

#### Buffer Management Functions

Additional utility functions for buffer management:

```c
/* Flush the UART receive buffer */
UART_Status UART_FlushRxBuffer(UART_Port port) {
    UART_HandleTypeDef *huart = UART_GetHandle(port);

    if (huart == NULL) {
        return UART_ERROR;
    }

    /* Read and discard data until no more is available */
    uint8_t dummy;
    while (UART_IsDataAvailable(port)) {
        if (port == UART_PORT_2) {
            dummy = (uint8_t)(USART2->DR);
        } else if (port == UART_PORT_3) {
            dummy = (uint8_t)(USART3->DR);
        }
        /* Small delay to ensure stable reading */
        for (volatile int i = 0; i < 10; i++);
    }

    return UART_OK;
}
```

<!-- #### Implementation Features

1. **Robust Error Handling**:

   - Input parameter validation before HAL calls
   - Consistent status reporting across functions
   - HAL status translation to application-specific status

2. **Interrupt Management**:

   - Separate callback registration per UART port
   - Automatic reception restart in interrupt mode
   - Clear callback invocation pattern

3. **Buffer Management**:

   - Support for single-byte, buffer, and string transfers
   - Receive buffer flushing for synchronization
   - Single-byte buffers for interrupt-driven reception

4. **Modularity**:
   - Port abstraction via enumeration
   - Function pointers for callbacks
   - Consistent interface across functions -->

### Audio Driver Implementation

Audio driver implementation
