# UI System

PyRC features a responsive and modular terminal-based user interface (TUI) built using the Python `curses` library. This page provides an overview of its architecture and key components.

For details on UI-related commands, see the [Command System](Command-System.md) documentation. For information on how views are managed, refer to the `ClientViewManager` section in [Core Components](Core-Components.md).

## Overview

The UI system is designed to:

- Provide a clean, navigable interface for IRC interaction.
- Support features like split-screen views with independent scrolling.
- Adapt to different terminal sizes.
- Offer color-coded messages and status indicators.
- Handle user input efficiently in an asynchronous environment.

## Key Architectural Principles

- **Asynchronous Updates**: All UI updates are designed to be non-blocking, integrating with PyRC's `asyncio` core.
- **Modularity**: The UI is decomposed into specialized components, each responsible for a specific part of the interface. This improves separation of concerns and maintainability, as highlighted in the "Decomposed UI System" architectural improvement.
- **Centralized Orchestration**: The `UIManager` coordinates these components, while `ClientViewManager` handles view-specific logic like split-screen layouts and active context switching.

## Core UI Components

The UI system is primarily managed by `UIManager`, which orchestrates several specialized renderer and manager classes. These are typically found in `pyrc_core/ui/` and `pyrc_core/client/` directories.

1.  **`UIManager`**:

    - **Role**: Acts as the primary orchestrator for all UI components and refresh cycles.
    - **Responsibilities**:
      - Coordinating updates and refreshes for all UI elements.
      - Managing overall UI layout and drawing cycles.
      - Delegating rendering tasks to specialized renderer components.
      - Interfacing with `ClientViewManager` for view-related logic.
    - _Found in_: `pyrc_core/client/ui_manager.py`

2.  **`ClientViewManager`**:

    - **Role**: Manages UI-specific logic related to different views (e.g., single pane, top/bottom split), active context switching, and associated event handling.
    - **Responsibilities**:
      - Maintaining the state of available views.
      - Tracking the currently focused context (channel, query, status window).
      - Orchestrating UI updates when the active context changes.
      - Handling user commands related to window navigation and view manipulation (e.g., `/split`, `/nextwindow`).
    - _Found in_: `pyrc_core/client/client_view_manager.py`

3.  **`CursesManager`**:

    - **Role**: Handles low-level Curses initialization, teardown, and basic terminal interactions.
    - **Responsibilities**:
      - Initializing the `curses` screen and color pairs.
      - Properly closing `curses` on client shutdown.
      - Providing a safe wrapper for `curses` operations.
    - _Found in_: `pyrc_core/client/curses_manager.py`

4.  **`WindowLayoutManager`**:

    - **Role**: Calculates and manages the layout, sizing, and positioning of all UI windows.
    - **Responsibilities**:
      - Determining dimensions for the message panel, sidebar, status bar, and input line based on terminal size and split-screen state.
      - Creating and managing `curses` window objects.
    - _Found in_: `pyrc_core/client/window_layout_manager.py`

5.  **Renderer Components**:
    These components are dedicated to rendering specific parts of the terminal UI:

    - **`MessagePanelRenderer`**: Displays chat messages, notices, and other events for the active context(s). Handles message formatting, color-coding, and scrolling.
      - _Found in_: `pyrc_core/client/message_panel_renderer.py`
    - **`SidebarPanelRenderer`**: Renders the sidebar, which typically includes the list of users in the current channel (nicklist) and potentially other information like channel modes or server status. Handles scrolling of the user list.
      - _Found in_: `pyrc_core/client/sidebar_panel_renderer.py`
    - **`StatusBarRenderer`**: Displays status information such as the current server, nickname, active window, time, and unread message indicators.
      - _Found in_: `pyrc_core/client/status_bar_renderer.py`
    - **`InputLineRenderer`**: Manages the input prompt where users type messages and commands. Handles text entry, cursor movement, and tab completion feedback.
      - _Found in_: `pyrc_core/client/input_line_renderer.py`

6.  **`InputHandler`**:

    - **Role**: Processes user input from the keyboard.
    - **Responsibilities**:
      - Capturing key presses asynchronously (using `asyncio.to_thread` for blocking `getch`).
      - Translating key presses into actions, commands, or text input.
      - Managing the input buffer and cursor position.
      - Implementing features like tab completion and input history (if available).
    - _Found in_: `pyrc_core/client/input_handler.py`

7.  **`SafeCursesUtils` / `CursesUtils`**:
    - **Role**: Provides utility functions for safe and common `curses` drawing operations.
    - **Responsibilities**:
      - Wrapping `curses` calls to handle exceptions or boundary conditions.
      - Providing helper functions for adding text with attributes, clearing windows, etc.
    - _Found in_: `pyrc_core/client/curses_utils.py`

## UI Flow and Interaction

- The `IRCClient_Logic` initializes the `UIManager` (if not in headless mode).
- The `UIManager` sets up the Curses environment via `CursesManager` and creates window layouts using `WindowLayoutManager`.
- User input is captured by `InputHandler` and processed. Commands are sent to `CommandHandler`, while text is typically managed by `InputLineRenderer`.
- Events from the network (e.g., new messages) or state changes (`StateManager`) trigger UI updates.
- `StateChangeUIHandler` might be involved in listening to state changes and queueing UI updates.
- The various renderer components draw their respective parts of the screen during UI refresh cycles orchestrated by `UIManager`.
- `ClientViewManager` handles requests to switch active windows/contexts or change view modes (e.g., split screen).

This modular design allows for easier maintenance and future enhancements to specific parts of the UI without impacting the entire system.
