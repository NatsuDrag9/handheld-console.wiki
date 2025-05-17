## Driver Abstraction Layer Implementation

This page describes the implementation for each of the modules mentioned in [Driver Abstraction Layer](Driver-Abstraction-Layer.md):

- [Display Module](#display-driver-implementation)
- [Joystick Module](#joystick-driver)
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

Joystick driver implementation

### Push Button Driver with D-Pad Implementation

Push button driver implementation

### UART Driver Implementation

UART driver implementation

### Audio Driver Implementation

Audio driver implementation
