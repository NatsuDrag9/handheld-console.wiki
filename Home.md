Welcome to the handheld-console wiki!

# Introduction

The Handheld Console, coupled with [Multiplayer Arcade](https://github.com/NatsuDrag9/multiplayer-arcade), provides a fun cross-platform multiplayer gaming experience. This is a portable retro-gaming console that allows users to connect and play with opponents in real-time over the same WiFi network. Programmed in C, the device is powered by STM32F413ZH and uses ESP32 WROOM to connect to WiFi access points.

Here, you'll find detailed documentation on the software architecture, design, and hardware implementation helping players, developers, and recruiters/employers understand and work with the project.

## Key Features

- Real-time multiplayer gaming over WiFi
- Portable retro-gaming console design
- STM32F413ZH microcontroller with ESP32 WiFi
- Cross-platform compatibility with web-based games
- Multiple classic games included

## Getting Started

- **Players**: Check out the [Player Guide](Players.md) for setup instructions
- **Developers**: View the [Developer Documentation](Developers.md) for technical details
- **Recruiters**: See the [Project Overview](Recruiters.md) for a high-level summary

# Credits and References

This project uses Afiskon's STM32 display drivers - [ILI9341](https://github.com/afiskon/stm32-ili9341) and [SSD1306](https://github.com/afiskon/stm32-ssd1306). For this project, I modified the ILI9341 display driver to use DMA for data transfer instead of polling during SPI transmission, improving performance and reducing CPU load.

This project was inspired by [Harishankar](https://github.com/codetiger) and [Ashish Patil](https://github.com/code2k13)'s [Game Tiger](https://github.com/codetiger/GameTiger) console.

# Credits And References

This project uses Afiskon's STM32 display drivers - [ILI9341](https://github.com/afiskon/stm32-ili9341) and [SSD1306](https://github.com/afiskon/stm32-ssd1306). For my project, I modified the ILI9341 display driver to use DMA to transfer data instead of polling during SPI transmission.

Valuable help from members of `#projects-advice` channel in [Embedded Engineering - Amulius](https://discord.gg/Ksz6fmxz) discord server.

Finally, this project was inspired by [Harishankar](https://github.com/codetiger) and [Ashish Patil](https://github.com/code2k13)'s [Game Tiger](https://github.com/codetiger/GameTiger).

<!--
Wiki pages and sections

1. Home Page
    - Introduction:
        - Introduce the purpose of this guide
        - A brief description about the project
        - Inspired by GameTigerConsole
        - Links to other pages based on reader category -- players, developers and recruiters / potential employers
        - Link to the https://github.com/NatsuDrag9/multiplayer-arcade/wiki
        - Any note
    - Credits and References

2. Developers
    - A short introduction page describing what the purpose of Developers chapter (a guide) and its pages

    Add table of contents at the top of each page mentioned below
    - Hardware setup description
        - Board -- STM32
        - Peripherals:
            - Buttons -- Pause / Resume, STOP, D-PAD, Joystick
            - Multimedia -- Audio jack, Speaker, LCD
            - Misc -- USB interface to charge and flash
            - Power -- Batteries, Power module pcb, BMS
            - WiFi shield -- ESP32 node mcu
        - At some point later, create two categories of components - one in the final pcb and one used in prototype
        - When PCB is ready, create a good documentation of PCB here
    - Software
        - Architecture -- Need to create this in PPT
        - Design -- Write a short intro about this page.
            Don't forget to add a link to implementation of the corresponding module
            - main.c (System Coordinator):
                - Initializes peripherals
                - Handles the main game loop
                - Switches between menu and game modes
                - Manages WiFi communication triggers
            - Game Engine Module (game_engine.h/.c):
                - Holds function pointers for game-specific logic
                - Maintains base game state (score, lives, paused, etc.)
                - Handles countdown and game exit signals
                - Games chosen
            - Display & Menu System (oled_show_screen(), oled_menu_handle_input()):
                - Manages transitions between welcome, menu, and game screens
                - Provides visual feedback and selection logic
            - Input System
                - Reads and debounces joystick and D-pad input
                - Wraps input into structs (JoystickStatus, DPAD_STATUS) and routes them to game logic
            - Audio System
                - Plays sounds based on user or game actions
                - Uses pre-defined tones or effects
            - WiFi Communication Module (need to change this I am not using AT commands. Instead, I've switched to ESP-IDF and esp_web_socket)
                - Uses AT commands over UART to communicate with ESP32
                - Manages states (AT_STATE_IDLE, WAITING_CWLAP, etc.)
                - Periodically scans for networks and processes responses
            - Sprite layer -- Why was it required and how did it help me?
            - Driver Abstraction Layer -- An abstraction layer over HAL and 3rd party firmware to ensure testability. The game engine core logic uses this layer to interact with the hardware
            - Bootloader/Updater (write after implementing) - Allows firmware or game updates via USB/WiFi
            - Utilities - Logs, helpers, etc.
            - Debugging (for PCB) -- To Do
        - Implementation:
            - Game Engine
            - Menu System
            - Inputs and debouncing
            - Audio System -- jack + speaker
            - WiFi communication module -- espressif, ESP-IDF and esp32 script
            - Driver abstraction layer (I'm adding whatever came to my mind at this point. Choose what's actually done)
                - Display -- Mention about 3rd party firmware used, modifications done to it by me with reasoning and the abstraction layer that I created over it, reason to drop double-buffering and choosing dirty-rectangle
                - Audio
                - WiFi
                - Joystick
                - D-Pad
                - Power
            - Sprite layer -- implementation details
            - Multiplayer logic -- Just mention that game state processing will be handled by web-socket server pc.
        - Testing -- Unit testing using UNITY
3. Recruiters
    - TLDR
        - Technologies used in web-app and handheld console:
            - Web-App
                - Frontend
                    - NextJS due to its
                    - UI style
                    - Reusable components and Modular design
                - Backend
                    - web socket server
                    - http server
                - Deployment
                    -
    - Project Overview
    - Architecture
        - Core embedded -- A short description about the handheld console architecture. Paste the image of Handheld Console Architecture flow
        - Embedded + Fullstack -- A short description about full stack architecture. Paste the image of communication -- web-socket and web server server-client interaction where web-app and handheld console are clients. Game state computed on server
    - Challenges Faced - Pick 3-4 most difficult challenges from web-app wiki and handheld console wiki together

4. Challenges Faced
    - Software -- Mention all the challenges
        - Architectural changes
        - Design chnages (especially the phase during LCD, audio and WiFi (from AT commands to ))
        - Testing challenges
        -
    - PCB design and hardware (To Do)


-->

<!-- Architecture description -- No Game state machine

Sequence:
1. Configure system peripherals (GPIO, UART, FPU, DMA, etc)
2. Configure console peripherals
3. Display welcome screen
4. Call oled_menu_handle_input() to poll for joystick input during menu navigation - not sure whether to include this in architecture
4. Display main menu to select games
5. Based on selected game, start game loop
6. Initialize selected game's game engine struct

Game Loop:
1. Start game loop
2.




-->

<!-- Web-app
1. Home Page
    - Introduction:
        - Introduce the purpose of this guide
        - A brief description about the project
        - Extention to TetrisMultiplayer project
        - Links to other pages based on reader category -- players, developers and recruiters / potential employers
        - Link to https://github.com/NatsuDrag9/handheld-console/wiki
        - Any note
    - Credits and References
2. Developers
    - Software
        - Architecture
        - Design
        - Testing
    - Testing

3. Recruiters
    - TLDR
        - Technologies used in web-app and handheld console:
            - Web-App
                - Frontend
                    - NextJS due to its
                    - UI style
                    - Reusable components and Modular design
                - Backend
                    - web socket server
                    - http server
                - Deployment
                    -
    - Project Overview
    - Architecture
        - Core embedded -- A short description about the handheld console architecture. Paste the image of Handheld Console Architecture flow
        - Embedded + Fullstack -- A short description about full stack architecture. Paste the image of communication -- web-socket and web server server-client interaction where web-app and handheld console are clients. Game state computed on server
    - Challenges Faced - Pick 3-4 most difficult challenges from web-app wiki and handheld console wiki together

4. Challenges Faced
 -->
