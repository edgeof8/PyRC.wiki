# PyRC Architecture

## Architecture Overview

PyRC is built with a modular, event-driven architecture that separates concerns and promotes maintainability. The application follows these key architectural principles:

- **Asynchronous by Design**: Built on Python's asyncio for high concurrency
- **Event-Driven**: Components communicate through a centralized event system
- **Modular**: Features are organized into independent, reusable components
- **Extensible**: Plugin system for adding new functionality

> **Note:** PyRC's architecture is designed to be both powerful for advanced users and approachable for those new to IRC clients.

## Core Components

PyRC is composed of several key components that work together:

- **IRC Client Logic**

  - The main application logic that orchestrates all other components. Handles the IRC protocol state and user interactions.
  - `pyrc_core/client/irc_client_logic.py`

- **Network Handler**

  - Manages network connections, including connection, reconnection, and message I/O.
  - `pyrc_core/network_handler.py`

- **State Manager**

  - Manages application state in a thread-safe manner, with persistence and validation.
  - `pyrc_core/state_manager.py`

- **Event Manager**
  - Handles event dispatching between components and to scripts.
  - `pyrc_core/event_manager.py`

## Event System

PyRC's event system enables loose coupling between components. Events are used for all significant state changes and user interactions.

#### Key Events

| Event                      | Description                                | Data                                                       |
| -------------------------- | ------------------------------------------ | ---------------------------------------------------------- |
| `CONNECTION_STATE_CHANGED` | Triggered when connection state changes    | `{"state": 'CONNECTED'\|'DISCONNECTED', ...}`              |
| `MESSAGE_RECEIVED`         | When a message is received from the server | `{"from": 'nick', "target": '#channel', "message": '...'}` |
| `MESSAGE_SENT`             | When the user sends a message              | `{"target": '#channel', "message": '...'}`                 |

> **Note:** All event handlers should be asynchronous to avoid blocking the main event loop.

## State Management

PyRC uses a centralized state management system to maintain application state in a predictable way.

#### State Structure

```python
{
    'connection': {
        'state': 'CONNECTED',
        'server': 'irc.example.com',
        'nick': 'mynick'
    },
    'channels': {
        '#python': {
            'users': ['user1', 'user2'],
            'topic': 'Python programming',
            'unread': 0
        }
    },
    'settings': {
        'notifications': True,
        'theme': 'dark'
    }
}
```

#### State Updates

State updates are performed through the StateManager, which provides methods like:

- `set(key, value)` - Update a state value
- `get(key, default=None)` - Retrieve a state value
- `subscribe(callback, keys=None)` - Subscribe to state changes

## Network Layer

The network layer handles all IRC protocol communication with the server.

#### Key Features

- Asynchronous I/O using asyncio
- Automatic reconnection with exponential backoff
- Message queuing and rate limiting
- SSL/TLS support
- SASL authentication

#### Connection Lifecycle

1. DNS resolution
2. TCP connection
3. TLS handshake (if enabled)
4. CAP negotiation
5. SASL authentication (if configured)
6. User registration
7. Normal operation

> **Tip:** The network layer automatically handles ping/pong to keep the connection alive.
