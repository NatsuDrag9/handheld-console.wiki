### System Initilialization Module

This module initializes the core system peripherals to run the application which includes the clock, HAL and various the console peripherals which interact with the user.

```mermaid
flowchart TD
    subgraph "System Initialization"
        A[System_Init] --> B[HAL_Init]
        B --> C[console_peripherals_init]
        C --> D[display_init]
        C --> E[joystick_init]
        C --> F[d_pad_init]
        C --> G[push_button_init]
        C --> H[audio_init]
        C --> I[serial_comm_init]
    end
```

#### Core System Configuration

The [System_Init](https://github.com/NatsuDrag9/handheld-console/blob/main/Core/Src/System/system_conf.c) function configures essential hardware peripherals:

- **Clock Configuration (`SystemClock_Config`)**: Sets up system clock domains and PLL for optimal performance
- **FPU Initialization (`fpu_init`)**: Enables hardware floating-point unit for mathematical operations
- **GPIO Initialization (`MX_GPIO_Init`)**: Configures all general-purpose I/O pins for the console
- **DMA Initialization (`MX_DMA_Init`)**: Sets up Direct Memory Access for efficient data transfers

- **Communication Peripherals**:

  - USART2 (`MX_USART2_UART_Init`): Debug/programming interface
  - USART3 (`MX_USART3_UART_Init`): ESP32 WiFi module communication
  - SPI1 (`MX_SPI1_Init`): High-speed serial interface for display communication

- **Analog/Digital Interfaces**:

  - ADC1 (`MX_ADC1_Init)`: Analog-to-digital converter for joystick position sensing
  - DAC (`MX_DAC_Init`): Digital-to-analog converter for audio output

- **Timer Configuration**:

  - TIM6 (`MX_TIM6_Init`): System tick timer for time-based operations
  - TIM4 (`MX_TIM4_Init`): PWM generation for audio/display control

**Error Handling Strategy**:
The system implements a fail-safe error handling mechanism

**Note**: This initialization uses STM32CubeMX auto-generated code with standard HAL functions. Implementation details are handled by STM32 HAL libraries.
