## Driver Abstraction Layer Challenges

This page discusses the challenges faced when designing and implementating various modules in the driver abstraction layer.

- [Display Driver](#display-driver)

### Display Driver

#### LCD Backlight On with No Content

I was unable to run a simple _Hello World_ program using [Afiskon's ILI9341](https://github.com/afiskon/stm32-ili9341) firmware out-of-the-box. The ILI9341 TFT LCD just showed a blank screen with background light turned ON.

**Solution**:
Thanks to a discussion with members of `#projects-advice` channel in [Embedded Engineering - Amulius](https://discord.gg/Ksz6fmxz), I replaced SPI polling with SPI DMA. With this, the LCD rendered data.

#### Refresh Rate Issue

The core problem across the main menu and games involved inefficient refresh handling that led to display artifacts, flickering, and poor performance, particularly when sprites moved, menus were navigated, or game states changed.

**Key Issues**:

- Full screen refreshes occurring too frequently
- Borders getting erased and not properly redrawn
- Display artifacts appearing during sprite movement in Snake
- Menu navigation causing unnecessary screen refreshes
- Game resuming from pause without properly redrawing the border

**Solution**:

1. Game Engine Module

   - Added state tracking to detect changes in game pause/resume (a local boolean flag in game_engine_render function)
   - Implemented border redrawing when resuming from pause
   - Added throttling to prevent overly frequent updates
   - Added conditional screen clearing only when necessary

2. Snake Game:

   - Refactored snake_render code into specialized functions for easier maintenance
   - Implemented intelligent "dirty rectangle" optimization to redraw only changed areas
   - Added buffer zones when clearing sprites near borders
   - Added periodic border redrawing to catch edge cases
   - Adjusted status area clearing to avoid erasing the border

3. Game Management and Menu System (`oled.c`):

   - Added input throttling to prevent excessive menu refreshes (50ms / 20Hz rate)
   - Implemented selective redrawing for menu items rather than full screen refreshes
   - Modified navigation handlers to only trigger full redraws when scrolling
   - Added specific cursor position updates instead of redrawing the entire menu
