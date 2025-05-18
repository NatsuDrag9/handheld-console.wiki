### Driver Abstraction Layer Design

The application layer communicates with the HAL and the 3rd party display firmware through this abstraction layer. The key feature of this layer is its easy testability. It contains drivers for:

- [Display Module](#display-driver)
- [Joystick Module](#joystick-driver)
- [Push Button Module](#push-button-and-d-pad-driver-design) - includes D-Pad
- [UART Module](#uart-driver-design) - used in serial communication
- [Audio Module](#audio-driver)

#### Display Driver

This module provides a hardware-independent interface for rendering graphics and text. It abstracts away the specific implementation details of two display technologies ([SSD1306 OLED](https://www.amazon.in/Robodo-D1286466-Display-Module-Arduino/dp/B073Q33R81?th=1) / [ILI9341 TFT LCD](https://robu.in/product/2-8-inch-spi-screen-module-tft-interface-240-x-320-without-touch/)) and presents a unified API for higher modules.

**Key Features:**

- **Optimization**: Modify [Afiskon's ILI9341](https://github.com/afiskon/stm32-ili9341) firmware to improve LCD's performance
- **Simplicity**: Provide a clean, easy-to-use interface for game development
- **Configurability**: Allow compile-time selection of display module via preprocessor definitions

**Display Driver Architecture:**

```mermaid
flowchart TD
    subgraph "Application Layer"
        Menu[Menu System]
        Game[Game Engine]
    end

    subgraph "Driver Abstraction Layer"
        DisplayAbs[Display Driver Interface]
    end

    subgraph "3rd Party Drivers"
        OLED[SSD1306 Driver]
        LCD[ILI9341 Driver]
    end

    subgraph "Hardware Layer"
        SPI[SPI/HAL]
        GPIO[GPIO/HAL]
    end

    Menu --> DisplayAbs
    Game --> DisplayAbs
    DisplayAbs -->|#ifdef DISPLAY_MODULE_OLED| OLED
    DisplayAbs -->|#ifdef DISPLAY_MODULE_LCD| LCD
    OLED --> SPI
    OLED --> GPIO
    LCD --> SPI
    LCD --> GPIO
```

**Display Update Strategy:**

```mermaid
flowchart LR
    subgraph "Standard Rendering"
        A[Clear Screen] --> B[Draw All Elements]
        B --> C[Update Display]
    end

    subgraph "Dirty Rectangle Optimization"
        D[Identify Changed Areas] --> E[Clear Only Changed Regions]
        E --> F[Redraw Only Changed Elements]
        F --> G[Update Display]
    end

    subgraph "Conditions for Full Refresh"
        H[State Changes] --> I[Pause/Unpause]
        H --> J[Game Over]
        H --> K[Reset Game]
        H --> L[Menu Transition]
    end
```

**Core Interface Functions**:

- Basic drawing operations (pixels, lines, rectangles)
- Text display with support for different fonts
- Screen clearing and update functions
- Bitmap display for simple sprites

**Display Selection Strategy**:

- Compile-time configuration with preprocessor definitions
- Different coordinate data types based on display resolution
- Simple color mapping between logical and hardware-specific formats

**LCD Performance Improvements**:

- Dirty Rectangle Tracking for LCD display to minimize refresh operations.
- Modified ILI9341 driver to use DMA instead of polling for better performance
- Created simple UI helpers to center text and border drawing for basic UI elements
- Replace original pixel-by-pixel approach with a buffer-based approach for efficient area filling

The reason for the first two points is due to the challenges mentioned in [display driver challenges](Driver-Abstraction-Layer-Challenges#display-driver).

#### Joystick Driver

The Joystick Driver module provides hardware abstraction for the [analog joystick](https://www.amazon.in/Dual-Axis-Joystick-Module-Arduino-Devices/dp/B00WFDJS26), converting raw ADC readings into directional information that games can easily be consumed.

**Key Features:**

- Provide a clean interface for detecting joystick movement direction
- Abstract the hardware-specific ADC and GPIO operations
- Support testing through a hardware-independent architecture
- Optimize sampling to ensure responsive controls

**Joystick Driver Architecture:**

```mermaid
flowchart TD
    subgraph "Application Layer"
        Game[Game Engine]
    end

    subgraph "Interface Layer"
        Joystick[Joystick Interface]
    end

    subgraph "Driver Abstraction Layer"
        JSDriver[Joystick Driver]
    end

    subgraph "Hardware Layer"
        ADC[ADC/DMA]
        GPIO[GPIO]
        TIM[Timer]
    end

    Game --> Joystick
    Joystick --> JSDriver
    JSDriver --> ADC
    JSDriver --> GPIO
    JSDriver --> TIM
```

**ADC Sampling Strategy:**

The joystick driver uses a timer-triggered sampling approach to efficiently read analog values:

```mermaid
sequenceDiagram
    participant TIM as Timer (100 Hz)
    participant ADC as ADC Controller
    participant DMA as DMA Controller
    participant MEM as Memory Buffer
    participant APP as Application

    Note over TIM,ADC: Sampling Loop
    TIM->>ADC: Trigger Conversion
    ADC->>DMA: Start Transfer
    DMA->>MEM: Store X/Y Values
    ADC->>ADC: Conversion Complete
    ADC->>DMA: Stop Transfer
    Note over APP: Independent access
    APP->>MEM: Read latest values
```

**Design Considerations:**

1. **Hardware Efficiency:**

   - DMA-based ADC conversion minimizes CPU overhead
   - Timer-triggered sampling ensures consistent reading frequency
   - Dual-channel configuration captures X and Y axes simultaneously

2. **Timing Optimization:**

   - 100 Hz sampling rate (10 ms period) chosen as optimal balance
   - Fast enough for responsive controls
   - Slow enough to prevent excessive processing

**Note** - The reason for this optimization technique was to address the [slow sampling](Driver-Abstraction-Layer-Challenges#main-loop-sampling-limitations) rate issue.

3. **Button Handling:**

   - Digital input processed separately from analog values
   - Debouncing handled at hardware level for reliability

4. **Testing Support:**
   - Conditional compilation for test mocks
   - Interface designed for independent unit testing

#### Push Button and D-Pad Driver Design

The Push Button and D-Pad Driver module provides hardware abstraction for physical input devices, detecting button game management button (pause / resume, restart) presses and D-Pad input. The design employs different approaches for push buttons and D-pad based on their usage patterns.

**Key Features:**

- Provide a clean hardware abstraction layer for physical inputs
- Separate hardware-specific code from input processing logic
- Enable straightforward unit testing through mockable interfaces different input types

**Driver Architecture:**

```mermaid
flowchart TD
    subgraph "Interface Layer"
        PB[Push Button Module]
        DP[D-Pad Module]
    end

    subgraph "Driver Layer"
        PBD[Push Button Driver]
        DPC[D-Pad Callbacks]
    end

    subgraph "Hardware Layer"
        GPIO[GPIO HAL]
        EXTI[External Interrupts]
    end

    PB --> PBD
    DP --> PBD
    DP --> DPC

    PBD --> GPIO
    DPC --> EXTI
    EXTI --> GPIO
```

**Hardware Access Strategies:**

```mermaid
flowchart LR
    subgraph "Push Button Driver"
        A1[GPIO Read Functions] --> A2[Time Access Function]
    end

    subgraph "D-Pad Driver"
        B1[GPIO Read Functions] --> B2[Interrupt Callback]
    end
```

**Design Considerations:**

1. **Thin Wrapper Approach**:

   - Minimal code between application and HAL functions
   - Direct one-to-one mapping of driver functions to hardware operations
   - No logic processing or state management at the driver level

2. **Interrupt Handling**:

   - External interrupt callback for D-pad input detection
   - Input interpretation and processing happens in higher layers, not in the drive

3. **Testability Focus**:
   - Easy replacement with test doubles
   - Conditional compilation for test implementations

#### UART Driver Design

The UART Driver module provides a hardware abstraction layer for asynchronous serial communication with external devices like the ESP32 WiFi module. This driver is designed to abstract the STM32 HAL UART functions while providing enhanced functionality and error handling.

**Key Features:**

- A consistent interface for different UART peripherals / ports
- Support both blocking and interrupt-driven operation
- Enable flexible callback registration for received data
- Provide robust error handling and status reporting

**UART Driver Architecture:**

```mermaid
flowchart TD
    subgraph "Communication Layer"
        Serial[Serial Comm Module]
    end

    subgraph "Driver Layer"
        UARTD[UART Driver]
    end

    subgraph "Hardware Layer"
        HALC[HAL UART]
        INTF[Interrupts]
    end

    Serial --> UARTD
    UARTD --> HALC
    UARTD --> INTF
```

**Communication Patterns:**

```mermaid
flowchart LR
    subgraph "Blocking Operations"
        BS[Send Request] --> BW[Wait for Completion]
        BW --> BC[Check Status]
    end

    subgraph "Interrupt-Driven Operations"
        IS[Register Callback] --> IE[Enable Interrupt]
        IE --> IR[Receive Data]
        IR --> IC[Callback Invocation]
        IC --> IR
    end
```

**Status Reporting:**

```mermaid
stateDiagram-v2
    [*] --> Operation

    Operation --> Success: UART_OK
    Operation --> Error: UART_ERROR
    Operation --> Busy: UART_BUSY
    Operation --> Timeout: UART_TIMEOUT

    Success --> [*]
    Error --> [*]
    Busy --> [*]
    Timeout --> [*]
```

**Design Considerations:**

1. **Port Abstraction**:

   - Enumerated port selection (UART_PORT_2, UART_PORT_3)
   - Helper function to map port to HAL handle
   - Consistent interface across different UART peripherals

2. **Status Reporting**:

   - Custom status enum mapped from HAL status
   - Consistent error reporting regardless of operation
   - Clear distinction between error types (error, busy, timeout)

3. **Flexible Communication Modes**:

   - Support for both blocking and interrupt-driven operations
   - Automatic interrupt mode management
   - Callback registration for received data handling

4. **Data Transfer Options**:

   - Single byte transfer functions for simple operations
   - Buffer-based functions for larger data transfers
   - String-specific function for convenience

5. **Interrupt Management**:
   - Clean callback registration mechanism
   - Automatic restart of reception for continuous monitoring
   - Support for separate callbacks per UART port

#### Audio Driver

Audio driver description
