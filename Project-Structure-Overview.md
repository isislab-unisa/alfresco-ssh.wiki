![Static Badge](https://img.shields.io/badge/alfresco--ssh-%23B77350?style=for-the-badge)
![Project Structure Badge](https://img.shields.io/badge/Project_Structure-darkgreen?style=for-the-badge&logo=gitbook&logoColor=white&labelColor=black)

This project is organized into multiple files, each responsible for a key aspect of the application's functionality, supporting a web-based SSH terminal with secure credential handling and real-time communication.

### Application files

- **`main.py`**: Main entry point of the application: 
  - Sets up Flask and SocketIO.
  - Parses arguments.
  - Starts and shuts down the server.
- **`routes.py`**: Defines the HTTP routes for the API (see the [API page](API) for details).
- **`message_handlers.py`**: Handles Socket.IO events coming in from clients.
- **`message_senders.py`**: Sends SSH output to clients via Socket.IO.
- **`stores.py`**: Manages in-memory stores for credentials and SSH sessions.
- **`utils.py`**: Utility functions for JSON responses, SSH connection, and key handling.
  - `unused_utils.py`: Deprecated/unused utility code.

### Template files
- **`index.html`**: The HTML template file with the client terminal using xterm.js and Socket.IO.

### Model classes
- **`models/credentials.py`**: Defines the `Credentials` and `CredentialStore` classes.
- **`models/ssh_session.py`**: Defines the `SSHSession` and `SSHSessionStore` classes.

#### Credentials
```mermaid
classDiagram
class Credentials {
    +uuid: str
    +hostname: str
    +port: str
    +username: str
    +authentication_type: str
    +ssh_key: str | None
    +password: str | None
    +decrypt_hostname(): str
    +decrypt_port(): str
    +decrypt_username(): str
    +decrypt_ssh_key(): str | None
    +decrypt_password(): str | None
}

class CredentialStore {
    -store: dict
    -lock: threading.Lock
    +add_credentials(credentials: Credentials): Credentials
    +get_credentials(credentials_uuid: str): Credentials | None
    +remove_credentials(credentials_uuid: str): Credentials | None
    +list_credentials(): list
}


CredentialStore "1" *-- "many" Credentials : manages
```

#### SSH Sessions
```mermaid
classDiagram
class SSHSession {
    -flask_request_sid: str
    -client: SSHClient
    -channel: Channel
    +close(): void
}

class SSHSessionStore {
    -store: dict
    -lock: threading.Lock
    +add_session(session: SSHSession): SSHSession
    +get_session(flask_request_sid: str): SSHSession | None
    +remove_session(flask_request_sid: str): SSHSession | None
    +list_sessions(): list
}

SSHSessionStore "1" *-- "many" SSHSession : manages
```

