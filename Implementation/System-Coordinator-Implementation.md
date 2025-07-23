### System Coordinator and Application Entry Point - Implementation

#### Module Structure

The System Coordinator is implemented through three interconnected C modules:

```c
// Application Layer
console_ui.h/.c     // High-level API and main interface
game_controller.h/.c // Application state management and coordination

// UI Abstraction Layer
menu_system.h/.c    // Menu logic and hierarchical navigation
```

#### Core Data Structures

**Application State Management:**

```c
typedef enum {
    APP_STATE_WELCOME,
    APP_STATE_MENU,
    APP_STATE_GAME_ACTIVE,
    APP_STATE_GAME_OVER,
    APP_STATE_ERROR
} AppState;

// Private state variables in game_controller.c
static AppState current_app_state = APP_STATE_WELCOME;
static MenuState main_menu;
static ScreenType current_game_screen = SCREEN_MENU;
static ScreenType current_error_screen = SCREEN_ERROR;
```

**Menu System Architecture:**

```c
typedef struct {
    MenuItem items[MAX_MENU_ITEMS];
    uint8_t item_count;
    uint8_t current_selection;
    uint8_t scroll_position;
    bool needs_full_refresh;
    MenuType current_menu_type;  // Track which menu we're in
    MenuType previous_menu_type; // For back navigation
} MenuState;

typedef struct {
    char* title;
    uint8_t selected;
    ScreenType screen;
    uint8_t is_game;      // 1 if this is a game, 0 if menu navigation
    GameMode game_mode;   // Single player or multiplayer
} MenuItem;
```

**Screen Type Enumeration:**

```c
typedef enum {
    SCREEN_WELCOME,
    SCREEN_MENU,

    // Single player games
    SCREEN_GAME_SNAKE,
    SCREEN_GAME_PACMAN,
    SCREEN_GAME_3,
    SCREEN_GAME_4,
    SCREEN_GAME_5,

    // Multiplayer games
    SCREEN_MP_GAME_SNAKE,
    SCREEN_MP_GAME_PACMAN,
    SCREEN_MP_GAME_3,
    SCREEN_MP_GAME_4,
    SCREEN_MP_GAME_5,

    // Special screens
    SCREEN_GAMEPLAY_SELECTION,
    SCREEN_WIFI_ERROR,
    SCREEN_MENU_ERROR,
    SCREEN_ERROR
} ScreenType;
```

#### Console UI Implementation

The console UI module provides the main API facade:

```c
void console_ui_show_screen(ScreenType screen) {
    switch (screen) {
        case SCREEN_WELCOME:
            game_controller_show_welcome_screen();
            break;

        case SCREEN_MENU:
            game_controller_show_menu();
            break;

        /* Single Player Games */
        case SCREEN_GAME_SNAKE:
            game_controller_start_game(SCREEN_GAME_SNAKE);
            break;

        /* Multiplayer Games */
        case SCREEN_MP_GAME_SNAKE:
            game_controller_start_game(SCREEN_MP_GAME_SNAKE);
            break;

        /* Error Handling */
        case SCREEN_WIFI_ERROR:
            game_controller_set_state(APP_STATE_ERROR);
            break;

        default:
            game_controller_return_to_menu();
            break;
    }
}
```

**Main Loop Integration:**

```c
// Called from main.c main loop
void console_ui_handle_input(JoystickStatus js_status) {
    game_controller_handle_input(js_status);
}

void console_ui_run_game(void) {
    game_controller_update();
}

bool console_ui_is_game_active(void) {
    return game_controller_is_game_active();
}
```

#### Game Controller Implementation

**State Management:**

```c
void game_controller_handle_input(JoystickStatus js_status) {
    switch (current_app_state) {
        case APP_STATE_WELCOME:
            handle_welcome_input(js_status);
            break;

        case APP_STATE_MENU:
            game_controller_handle_menu_input(js_status);
            break;

        case APP_STATE_GAME_ACTIVE:
            game_controller_handle_game_input(js_status);
            break;

        case APP_STATE_GAME_OVER:
            game_controller_return_to_menu();
            break;

        case APP_STATE_ERROR:
            handle_error_input();
            break;

        default:
            game_controller_return_to_menu();
            break;
    }
}
```

**Input Priority System:**

```c
void game_controller_handle_menu_input(JoystickStatus js_status) {
    uint32_t current_time = get_current_ms();

    // Throttle menu updates to avoid too frequent refreshes
    if (current_time - last_menu_refresh_time < MENU_REFRESH_THROTTLE) {
        return;
    }

    // Check push button 2 for back navigation (highest priority)
    uint8_t pb2_state = pb2_get_state();
    if (pb2_state) {
        game_controller_handle_back_navigation();
        last_menu_refresh_time = current_time;
        return;
    }

    // Check push button 1 for selection
    uint8_t pb1_state = pb1_get_state();
    if (pb1_state) {
        handle_menu_selection();
        last_menu_refresh_time = current_time;
        return;
    }

    // Then check joystick button
    if (js_status.is_new && js_status.button) {
        handle_menu_selection();
        last_menu_refresh_time = current_time;
        return;
    }

    // Handle D-pad navigation if it has new input
    uint8_t dpad_nav = convert_dpad_to_menu_nav();
    if (dpad_nav != MENU_NAV_NONE) {
        handle_menu_navigation(dpad_nav);
        last_menu_refresh_time = current_time;
        return;
    }

    // Handle joystick navigation if it has new input
    if (js_status.is_new) {
        uint8_t js_nav = convert_joystick_to_menu_nav(js_status);
        if (js_nav != MENU_NAV_NONE) {
            handle_menu_navigation(js_nav);
            last_menu_refresh_time = current_time;
        }
    }
}
```

**Game Lifecycle Management:**

```c
void game_controller_run_game_loop(void) {
    uint32_t current_time = get_current_ms();

    if (current_time - last_frame_time >= FRAME_RATE) {
        GameEngine* current_engine = game_controller_get_current_game_engine();

        if (current_engine) {
            // Handle button-triggered actions (reset, return to menu)
            if (!handle_game_button_actions(current_engine)) {
                last_frame_time = current_time;
                return;
            }

            // Regular game processing
            process_game_loop(current_engine);

            // Handle game over condition
            if (!handle_game_over(current_engine)) {
                last_frame_time = current_time;
                return;
            }
        }

        last_frame_time = current_time;
    }
}

static void process_game_loop(GameEngine* engine) {
    void* controller_data;

    if (engine->is_d_pad_game) {
        DPAD_STATUS dpad_status = d_pad_get_status();
        controller_data = &dpad_status;
    } else {
        JoystickStatus js_status = joystick_get_status();
        controller_data = &js_status;
    }

    // Update game state with the appropriate controller data
    game_engine_update(engine, controller_data);

    // Render the game
    game_engine_render(engine);
}
```

**Game Engine Resolution:**

```c
GameEngine* game_controller_get_current_game_engine(void) {
    switch (current_game_screen) {
        case SCREEN_GAME_SNAKE:
            return &snake_game_engine;
        case SCREEN_GAME_PACMAN:
            return &pacman_game_engine;
        case SCREEN_MP_GAME_SNAKE:
            return &mp_snake_game_engine;
        case SCREEN_MP_GAME_PACMAN:
            return NULL;  // Not yet implemented
        // Add other games as they become available
        default:
            return NULL;
    }
}
```

**Error State Management:**

```c
static void handle_error_input() {
    // Pressing PB2 in error state returns to main menu
    if (pb2_get_state()) {
        DEBUG_PRINTF(false, "Error state: Input detected, returning to main menu\r\n");
        game_controller_return_to_menu();
    }
}

static void game_controller_show_error_screen(ScreenType error_screen) {
    current_error_screen = error_screen;
    current_app_state = APP_STATE_ERROR;
    error_start_time = get_current_ms();

    game_controller_render_error_screen();
}

static void game_controller_render_error_screen(void) {
    switch (current_error_screen) {
        case SCREEN_WIFI_ERROR:
            display_manager_show_wifi_error();
            break;
        case SCREEN_MENU_ERROR:
            display_manager_show_error_message("Menu Unavailable");
            break;
        case SCREEN_ERROR:
        default:
            display_manager_show_error_message("System Error");
            break;
    }
}
```

#### Menu System Implementation

**Hierarchical Menu Data:**

```c
static MenuItem main_menu[] = {
    {"Single Player", 0, SCREEN_MENU, 0, GAME_MODE_SINGLE_PLAYER},
    {"Multi Player", 0, SCREEN_MENU, 0, GAME_MODE_MULTIPLAYER}
};

static MenuItem single_player_menu[] = {
    {"Snake Game", 0, SCREEN_GAME_SNAKE, 1, GAME_MODE_SINGLE_PLAYER},
    {"Pacman Game", 0, SCREEN_GAME_PACMAN, 1, GAME_MODE_SINGLE_PLAYER},
    {"Game 3", 0, SCREEN_GAME_3, 1, GAME_MODE_SINGLE_PLAYER},
    {"Game 4", 0, SCREEN_GAME_4, 1, GAME_MODE_SINGLE_PLAYER},
    {"Game 5", 0, SCREEN_GAME_5, 1, GAME_MODE_SINGLE_PLAYER}
};

static MenuItem multiplayer_menu[] = {
    {"Snake Game", 0, SCREEN_MP_GAME_SNAKE, 1, GAME_MODE_MULTIPLAYER},
    {"Pacman Game", 0, SCREEN_MP_GAME_PACMAN, 1, GAME_MODE_MULTIPLAYER},
    {"Game 3", 0, SCREEN_MP_GAME_3, 1, GAME_MODE_MULTIPLAYER},
    {"Game 4", 0, SCREEN_MP_GAME_4, 1, GAME_MODE_MULTIPLAYER},
    {"Game 5", 0, SCREEN_MP_GAME_5, 1, GAME_MODE_MULTIPLAYER}
};
```

**Navigation Implementation:**

```c
bool menu_system_handle_navigation(MenuState* menu_state, MenuNavigation direction) {
    if (!menu_state || menu_state->item_count == 0) {
        return false;
    }

    uint8_t old_scroll_position = menu_state->scroll_position;
    bool changed = false;

    switch (direction) {
        case MENU_NAV_UP:
            changed = handle_navigation_up(menu_state);
            break;
        case MENU_NAV_DOWN:
            changed = handle_navigation_down(menu_state);
            break;
        case MENU_NAV_SELECT:
            menu_system_mark_selected_item(menu_state);
            return true;
        case MENU_NAV_BACK:
            menu_system_navigate_back(menu_state);
            return true;
        default:
            return false;
    }

    // Determine if we need a full refresh
    if (old_scroll_position != menu_state->scroll_position) {
        menu_state->needs_full_refresh = true;
    } else if (changed) {
        menu_state->needs_full_refresh = false;
    }

    return changed;
}
```

**WiFi-Aware Multiplayer Navigation:**

```c
bool menu_system_navigate_to_multiplayer(MenuState* menu_state) {
    if (!menu_state) return false;

    // Check WiFi connection first - return false if not connected
    if (!serial_comm_is_wifi_connected()) {
        return false;
    }

    menu_state->previous_menu_type = menu_state->current_menu_type;
    menu_state->current_menu_type = MENU_TYPE_MULTIPLAYER;

    MenuItem* items;
    uint8_t count;
    menu_system_get_multiplayer_menu(&items, &count);
    menu_system_init(menu_state, items, count);
    menu_state->current_menu_type = MENU_TYPE_MULTIPLAYER;
    menu_state->previous_menu_type = MENU_TYPE_MAIN;

    return true;
}
```

**Rendering Optimization:**

```c
bool menu_system_render_partial_update(const MenuState* menu_state, uint8_t old_selection) {
    if (!menu_state) {
        return false;
    }

    // Update the changed items only if both are visible
    update_selection_display(menu_state, old_selection);

    // Update scrollbar
    uint8_t visible_count = display_manager_get_visible_items_count();
    if (menu_state->item_count > visible_count) {
        display_manager_draw_scrollbar(menu_state->item_count, visible_count,
                                     menu_state->scroll_position);
    }

    display_manager_update();
}

static void update_selection_display(const MenuState* menu_state, uint8_t old_selection) {
    // Check if old selection is visible and update it
    if (menu_system_is_item_visible(menu_state, old_selection)) {
        uint8_t old_pos = menu_system_get_visible_position(menu_state, old_selection);
        display_manager_clear_menu_item_area(old_pos);
        display_manager_draw_menu_item(menu_state->items[old_selection].title, old_pos, false);
    }

    // Check if new selection is visible and update it
    if (menu_system_is_item_visible(menu_state, menu_state->current_selection)) {
        uint8_t new_pos = menu_system_get_visible_position(menu_state, menu_state->current_selection);
        display_manager_clear_menu_item_area(new_pos);
        display_manager_draw_menu_item(menu_state->items[menu_state->current_selection].title,
                                     new_pos, true);
    }
}
```

#### Performance Optimizations

**Input Throttling:**

```c
#define MENU_REFRESH_THROTTLE      100   // Throttle menu updates to 100ms

// In game_controller_handle_menu_input()
if (current_time - last_menu_refresh_time < MENU_REFRESH_THROTTLE) {
    return;
}
```

**Status Bar Updates:**

```c
#define STATUS_BAR_UPDATE_INTERVAL 1000  // Update status bar every 1 sec

void game_controller_update(void) {
    uint32_t current_time = get_current_ms();

    // Update status bar periodically
    if (current_time - last_status_update_time > STATUS_BAR_UPDATE_INTERVAL) {
        game_controller_update_status_bar();
        last_status_update_time = current_time;
    }

    // Run game loop if in game state
    if (current_app_state == APP_STATE_GAME_ACTIVE) {
        game_controller_run_game_loop();
    }
}
```

**Memory Management:**

- **Static Allocation**: All menu data and state variables use static allocation
- **No Dynamic Memory**: No malloc/free operations for embedded system reliability
- **Fixed Size Arrays**: `MAX_MENU_ITEMS = 5` prevents buffer overflows

#### Integration with Main Loop

```c
// main.c main loop integration
while (1) {
    if (console_ui_is_game_active()) {
        console_ui_run_game();
        add_delay(1);  // Control game speed
    } else {
        JoystickStatus js_status = joystick_get_status();
        console_ui_handle_input(js_status);
    }
}
```

This implementation provides a robust, efficient system coordinator that handles all aspects of the gaming console operation while maintaining clean separation of concerns and optimal performance for embedded systems.
