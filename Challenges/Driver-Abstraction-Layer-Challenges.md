## Driver Abstraction Layer Challenges

This page discusses the challenges faced when designing and implementating various modules in the driver abstraction layer.

- [Display Driver](#display-driver)
- [Joystick Driver](#joystick-driver)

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

### Joystick Driver

#### Main Loop Sampling Limitations

**Problem:**
Initially, I implemented joystick position sampling directly in the main loop through the `joystick_get_direction()` function. This approach created several issues:

1. **Inconsistent sampling rates**: The main loop execution time varied based on game state and other processing, resulting in irregular joystick sampling
2. **CPU usage inefficiency**: Repeatedly polling the joystick state consumed CPU resources that could be better utilized elsewhere

The main loop implementation looked like this:

```c
while (1) {
    // Other processing

    // Poll joystick - problematic approach
    joystick_get_direction();

    // Display updates and game logic

    // Delay for display refresh
    add_delay(10);
}
```

**Solution:**
I redesigned the joystick input system to use timer-triggered sampling:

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

This timer-based implementation:

1. **Decoupled input from main loop**: Used Timer 6 to trigger ADC conversions at a regular rate
2. **Used DMA for efficiency**: Leveraged DMA to transfer ADC values without CPU intervention
3. **Implemented callback coordination**: Used the `conversion_complete` flag to coordinate between ADC completion and timer triggering

The benefits of this approach included:

- Consistent sampling rate independent of main loop timing
- More responsive controls with predictable input latency
- Reduced CPU overhead by leveraging hardware peripherals
- Clear separation of input sampling from game processing logic
